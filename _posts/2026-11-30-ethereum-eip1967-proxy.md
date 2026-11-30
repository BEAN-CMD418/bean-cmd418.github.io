---
title: "ERC-1967과 프록시 패턴 알아보기"
date: 2026-11-30 00:00:00 +090
categories: [tech-docs]
tags: [이더리움, ERC-1967, USDC, 스마트 컨트랙트, 프록시 패턴]
---

&nbsp;&nbsp;ERC-20의 활용 사례인 USDC를 확인하다가 ERC-1967에 대해서도 간략하게 나와 있길래 이건 또 무엇인지 궁금해져서 알아보기로 했다.

## 목적과 핵심 내용

&nbsp;&nbsp;스마트 컨트랙트는 배포 후 수정하기가 어려워서 기존 컨트랙트를 그대로 유지하며 새로운 코드로 기능을 변경할 수 있도록 만들었다. 이것이 **프록시 패턴**이다.
사용자가 함수 실행을 요청하면 프록시 컨트랙트가 중계 역할을 하며 사용자 호출을 Implementation으로 전달한다.
Implementation에 주소가 저장되고 `delegatecall`을 이용해 함수 실행에 필요한 코드를 현재 실행 환경에서 불러오며 실행한다. 해당 호출을 이용하면 Implementation의 코드를 실행하면서도 프록시의 저장 공간(Storage)을 사용하게 된다. <br>

&nbsp;&nbsp;왜 이렇게 사용하는 걸까? 기존 Implementation A에 문제가 생겨 Implementation B로 교체한다고 가정해 보자. 기존 프록시 주소와 사용자 데이터는 그대로 유지하고 Implementation 주소만 A에서 B로 변경한다. 즉, 사용자에게 공개된 컨트랙트 주소와 기존 데이터를 유지하며 실제 실행 코드만 교체할 수 있으므로 프록시 패턴을 사용한다. 그렇다면 이 프록시 패턴을 그대로 사용하면 되지 않을까? 왜 ERC-1967을 도입한 걸까? <br>

&nbsp;&nbsp;기존 프록시 패턴에서는 프록시와 Implementation이 동일한 Storage 공간을 사용했다. ERC-1967은 **특정 Storage Slot을 표준화**했다. 따라서 프록시의 중요 정보가 실수로 덮어써지는 문제를 방지할 수 있게 되었다. 다음은 세 가지 주요 정보를 저장하는 위치를 정의한다. <br>
- **Logic Contract Address**: 프록시가 실제로 호출을 전달할 Implementation의 주소가 저장된다.
- **Beacon Contract Address**: 여러 프록시가 하나의 Implementation 주소를 공유할 수 있도록 해주는 컨트랙트인 **Beacon** 컨트랙트의 주소를 저장한다. Beacon이 관리하는 Implementation 주소를 변경하는 것만으로 여러 프록시가 사용하는 구현 코드를 한꺼번에 바꿀 수 있다는 장점이 있다.
- **Admin Address**: 프록시의 Implementation 주소를 변경할 수 있는 관리자 주소이다. 변경되면 `AdminChanged` 이벤트가 발생해 변경 사실을 기록한다. <br>

또한 서로 다른 프록시 구현 방식에서도 공통된 방법으로 프록시 정보를 확인할 수 있게 되었다.

&nbsp;&nbsp;그렇다면 왜 별도의 함수를 만들지 않고 Storage Slot을 사용할까? 바로 **함수 선택자 충돌** 문제 때문이다. 이더리움에서 함수 호출은 함수의 이름과 매개변수 유형을 바탕으로 생성된 4바이트의 함수 선택자를 사용한다. 그런데 프록시와 Implementation에 서로 다른 이름의 함수가 있더라도 함수 선택자가 우연히 같아질 수 있다. 이런 상황에서 프록시가 특정 함수를 직접 처리하도록 만들어져 있다면 Implementation에 있는 함수가 실행되지 않을 수 있다. 사용자가 함수를 호출하는데 프록시가 호출을 먼저 가로채 Implementation의 함수를 실행하지 않는다면 이로 인해 예상치 못한 결과가 발생하거나 이것이 악의적으로 이용될 수 있다. 따라서 ERC-1967은 공개 함수로 Implementation 주소를 노출하지 않고 정해진 Storage Slot을 통해 주소를 확인하도록 했다. 즉, 프록시 정보를 안전하고 일관된 위치에 저장하기 위해 만들어졌다.

## 실제 활용 사례: Etherscan, USDC 컨트랙트

&nbsp;&nbsp;어떤 사용자가 프록시 컨트랙트의 주소를 Etherscan에서 검색했을 때 실제 함수가 Implementation에 구현되어 있다면 사용자는 Implementation의 ABI(컨트랙트의 함수와 입력값, 반환값 등을 설명하는 인터페이스)를 이용해 컨트랙트에 상호작용해야 한다. 하지만 프록시마다 Implementation 주소를 저장하는 방식이 다르다면 블록 탐색기가 해당 주소를 알아내기 어렵다. 이때 ERC-1967을 적용하면 블록 탐색기가 프록시의 지정된 Storage Slot을 확인하고, Implementation 주소의 저장 여부를 확인해 컨트랙트 정보를 가져온다. 따라서 사용자가 프록시를 통해 Implementation의 함수를 확인하고 실행할 수 있도록 정보를 제공한다. <br>
&nbsp;&nbsp;USDC 컨트랙트([USDC Token](https://etherscan.io/token/0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48#code))도 실제 활용 사례로 들 수 있다.

## OpenZeppelin을 통한 ERC-1967 구현 코드

<h3><a href="https://docs.openzeppelin.com/contracts/5.x/api/proxy#erc1967utils" style="color: #000; text-decoration: none;">ERC1967Utils</a></h3>

&nbsp;&nbsp;ERC1967Utils는 ERC-1967에서 정의한 Storage Slot에 접근하고 값을 변경하기 위한 내부 함수를 제공하는 라이브러리이다.

```solidity
import "@openzeppelin/contracts/proxy/ERC1967/ERC1967Utils.sol";
```

- `getImplementation()`: 현재 Implementation 주소를 반환한다.
- `upgradeToAndCall()`: Implementation 주소를 변경하고, 필요한 경우 추가 초기화 함수를 실행한다.
- `getAdmin()`: 현재 Admin 주소를 반환한다.
- `changeAdmin()`: 프록시의 Admin 주소를 변경한다.
- `getBeacon()`: 현재 Beacon 주소를 반환한다.

<h3><a href="https://docs.openzeppelin.com/contracts/5.x/api/proxy#erc1967proxy" style="color: #000; text-decoration: none;">ERC1967Proxy</a></h3>

&nbsp;&nbsp;ERC1967Proxy는 ERC-1967에서 정의한 Storage Slot을 사용하며, 외부에서 전달된 함수 호출을 Implementation으로 전달하는 프록시 컨트랙트이다. 생성자에서 Implementation 주소와 초기화 데이터를 전달받으며, 초기화 데이터가 존재하면 `delegatecall`을 통해 Implementation의 함수를 실행한다.

```solidity
import "@openzeppelin/contracts/proxy/ERC1967/ERC1967Proxy.sol";
```

## 참고 자료

<div style="border: 1px solid #d5deea; padding: 12px 14px; margin: 8px 0;">
<ul>
<li><a href="https://eips.ethereum.org/EIPS/eip-1967">ERC-1967: Proxy Storage Slots</a></li>
<li><a href="https://etherscan.io/token/0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48#code">USDC Token</a></li>
<li><a href="https://docs.openzeppelin.com/contracts/5.x/api/proxy">OpenZeppelin Contracts 5.x – Proxy</a></li>
</ul>
</div>

