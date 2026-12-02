---
title: "Fuzzing the Physical Space: Physics-Aware Testing of Black-Box Industrial Control Systems 논문 리뷰"
date: 2026-11-26 00:00:00 +0900
categories: [research]
tags: [ICS, Fuzzing, Fuzzer, Industrial Control Systems, 논문 리뷰]
---

## 1. 기존 연구에 대한 한계

&nbsp;&nbsp;ICS(Industrial Control System)라고 불리는 산업 제어 시스템이란 발전소, 화학 공장, 수처리 시설 등에서 온도, 압력, 전압, 유량 같은 물리적 상태를 제어하는 시스템이다. ICS 내에서는 보안을 달성하기에 조금 어려울 수 있다. 그 이유는 첫째, 컨트롤러 내부에 접근해야 하는 방식이 한계가 있다. 여기서 컨트롤러는 센서로부터 전달받은 정보를 바탕으로 펌프, 밸브 등의 장비가 어떻게 작동해야 하는지 결정하고 제어하는 장치다. 기존 연구 중 일부는 컨트롤러의 소스 코드나 펌웨어를 확인할 수 있다고 가정하지만 **실제 산업 현장에서는 내부를 확인하거나 수정하기가 어려울 수 있기 때문**이다. 둘째, 잘못된 입력이나 비정상적인 입력을 찾는 방식에도 한계가 있다. 일부 Black-box 테스트(내부 구조나 코드를 모르는 상태에서 입력을 넣고 출력이나 동작을 관찰하며 시스템을 테스트하는 방식)는 잘못된 입력, 설정 오류 등을 찾는 데 집중한다. 하지만 ICS에서는 **입력값 자체가 정상 범위에 있더라도 여러 명령이 시간에 걸쳐 누적되면서 물리적으로 위험한 결과**를 만들 수 있다.

&nbsp;&nbsp;두 번째 이유의 예시를 화학 공장으로 들어보자. 화학 반응기의 압력이 안전 한계 <i>P</i><sub>max</sub>를 넘지 않도록 컨트롤러가 제어하는 상황이다. 공격자가 컨트롤러의 내부 설정을 바꾸거나 안전장치를 직접 해제할 수는 없지만 운영자가 사용할 수 있는 정상적인 명령을 입력할 수는 있다. 공격자가 처음에는 압력 설정값 등을 조금씩 조정한다. 이런 조정은 정상적인 명령으로 보일 수 있다. 하지만 시간이 지나면서 반응기의 물리적 상태가 특정 명령에 민감해지는 상황이 발생할 수 있다. 이후 생산량을 높이고 폐기물 배출량을 줄이라는 등의 명령이 결합하면 압력이 급격히 상승해 안전 한계를 넘어버릴 수도 있고, 이는 곧 물리적 사고로 이어질 수도 있다.

## 2. 핵심 아이디어

&nbsp;&nbsp;연구자들은 컨트롤러 내부를 확인하지 않고도 물리적 보안 취약점을 탐색할 수 있는 **ICFlux(Physics-Aware Fuzzing 체계)**를 제안했다. 여기서 **[Fuzzing](https://bean-cmd418.github.io/bug-bounty/tech-docs/2026/12/02/fuzzing-and-fuzzer.html)**이란 다양한 입력을 반복적으로 넣어 시스템의 예상하지 못한 동작이나 취약점을 찾아내는 테스트 기법이다. ICFlux는 탐색할 물리적 공간을 구성하고 위험 상태를 향해 탐색하는 순서로 나타난다. 자세한 순서는 다음과 같다.

* (1) **인과관계(CDC)** 추출: 정상적인 운영 명령을 조금씩 바꾸고, 그에 따른 물리적 변수들의 변화를 관찰해 변수 사이의 인과관계와 영향의 정도를 제약 조건으로 추출한다.
* (2) **인과 진화 그래프(CEG)** 생성: 물리 모델과 앞에서 추출한 인과관계를 이용해, 위험한 상태에 도달하기 전에 어떤 상태들이 있었을지 역으로 추정한다.
* (3) **인과 구획(Causal Compartments)** 생성: 추정한 상태들을 위험 상태까지의 시간적 거리와 물리적 조건에 따라 구획으로 나눈다. 결과적으로는 물리적으로 가능한 상태와 인과관계를 반영해 탐색 범위를 제한한 공간인 **CPSS(Constrained Physical State Space)**가 만들어진다.
* (4) 현재 물리 상태를 확인하고 위험 상태에 가까워질 수 있는 목표와 진행 방향을 결정한다.
* (5) 결정된 방향에 따라 명령을 변형하고, 필요하면 이벤트를 발생시키거나 새로운 상태에서 탐색을 다시 시작한다.
* (6) 명령 이후 물리 상태가 어떻게 변했는지 확인하고 다음 탐색 방향을 조정하며 반복한다.

---

<div style="border: 1px solid #aeb8c2; overflow: hidden;">
<table style="width: 100%; border-collapse: collapse; border: 1px solid #aeb8c2;">
  <thead>
    <tr style="background-color: #f2f5f8;">
      <th style="border: 1px solid #aeb8c2; padding: 9px; text-align: center;"><strong>용어</strong></th>
      <th style="border: 1px solid #aeb8c2; padding: 9px;"><strong>역할</strong></th>
      <th style="border: 1px solid #aeb8c2; padding: 9px;"><strong>내용</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #aeb8c2; padding: 9px; text-align: center;"><strong>CDC</strong></td>
      <td style="border: 1px solid #aeb8c2; padding: 9px;">인과관계 추출</td>
      <td style="border: 1px solid #aeb8c2; padding: 9px;">명령을 바꾸면 어떤 물리적 변화가 발생하는지 파악</td>
    </tr>
    <tr>
      <td style="border: 1px solid #aeb8c2; padding: 9px; text-align: center;"><strong>CEG</strong></td>
      <td style="border: 1px solid #aeb8c2; padding: 9px;">인과관계 그래프 구성</td>
      <td style="border: 1px solid #aeb8c2; padding: 9px;">위험 상태에 도달하기까지의 과정을 역으로 추적</td>
    </tr>
    <tr>
      <td style="border: 1px solid #aeb8c2; padding: 9px; text-align: center;"><strong>CPSS</strong></td>
      <td style="border: 1px solid #aeb8c2; padding: 9px;">탐색 공간 구성</td>
      <td style="border: 1px solid #aeb8c2; padding: 9px;">물리적으로 가능한 상태들을 정리하고 탐색 범위를 제한</td>
    </tr>
  </tbody>
</table>
</div>

## 3. 실험 결과와 성과
&nbsp;&nbsp;연구진은 ICSFlux를 6개 산업 분야의 11개 제어 장치에 적용했다. 화학 공장, 수처리 시설, 담수화 시스템, 전력망, UAV(무인 항공기) 등을 테스트 환경으로 설정했다. <br>
&nbsp;&nbsp;ICSFlux는 취약한 것으로 확인된 20개의 위반 조건을 모두 재현했고, 테스트한 6개의 산업 분야와 11개의 모든 제어 장치에서 보안 취약점을 발견했다. 최초로 보안 취약점을 발견하기까지 **약 60분**이 걸렸다. 기존 퍼징 기법인 RVFuzzer와 ICSFuzz를 ICSFlux와 비교한 결과, RVFuzzer은 최초로 보안 취약점을 발견하기까지 **약 12시간**이 걸렸고, ICSFuzz는 **약 21시간**이 걸렸다. 추가로 CSFuzz 데이터셋을 활용한 비교실험에서는 8개의 제어 장치 중 ICSFlux가 8개 모두에서 위반 조건을 발견했다. 반면 RVFuzzer는 4개, ICSFuzz는 1개를 발견했다. 이는 ICSFlux가 인과관계와 물리적 상태 공간의 구획을 활용해서 탐색 범위를 줄였기 때문이다. 그에 따라 물리적 상태 탐색 공간을 평균 약 64% 감소시켰고, fuzzing 처리량을 평균 1.6배 향상했다. <br>
&nbsp;&nbsp;연구진들이 발견한 문제들은 단순한 프로그램 오류나 충돌 등이 아니었다. 화학 공장의 경우 반응기 압력 상승으로 폭발 위험을 초래할 수 있는 문제를, 수처리 시설의 경우 탱크의 수위 이상이나 공정 중단을 유발할 수 있는 문제를 발견했다. 담수화 시설의 경우 수질과 제품의 품질을 저하하는 문제를 발견했으며, UAV의 경우 고도 손실이나 비행 제어 불안정으로 이어질 수 있는 문제를 발견했다. 전력망의 경우 부하 차단을 유발하는 문제를 발견했다. 연구진은 프로그램이 정상적으로 실행되더라도 실제 물리적 공정에서는 위험한 결과가 발생할 수 있음을 보여주었다. 

## 4. 한계점 및 아쉬운 점
&nbsp;&nbsp;논문에서 언급한 한계점으로는 첫 번째, **물리 모델과 안전 제약 조건이 필요하다**는 점이다. ICSFlux는 이를 입력으로 사용하기 때문에 이 정보가 없거나 실제 시스템과 크게 다르면 탐색의 정확도와 효율성이 떨어질 수 있다. 논문에서도 모델이 불완전하면 일부 취약점을 놓치거나 탐색 효율이 떨어질 수 있다고 언급한다. <br>
&nbsp;&nbsp;두 번째, **실제 물리 환경과 시뮬레이터 사이에는 차이가 있다**는 점이다. 실험에서는 소프트웨어 기반 시뮬레이터를 활용했는데, 시뮬레이터는 현실에서의 물리적 동작을 완벽하게 재현하지 못할 수 있다. 따라서 실제 산업 현장에서도 동일한 결과가 나타나는지 별도로 검증할 필요가 있다. 시뮬레이션에서의 취약점이 실제 장비에서도 동일하게 나타나는지 확인해야 한다.


## 5. 내가 배우고 느낀 점과 앞으로의 확장 가능성
&nbsp;&nbsp;물리 보안이나 ICS에 최근 흥미가 생겨 관련 논문을 찾아보았다. 직접적인 공격이 아닌 미세한 조정만이 있어도 시스템 자체가 위험해진다는 게 신기하게 다가왔다. 이것이 마치 바위에 물을 몇 년 동안 쫄쫄 흘려보내면 몇 년 후엔 바위에 균열이 생긴다는 것과 비슷했다. 내 인생도 이와 마찬가지 아닐까? 미세 튜닝을 이용해서 취약점을 파고든다는 점이 정말 신기했다. 꼭 취약점을 발견하는 방법이 해킹과 같은 공격 기법만 있는 것은 아님을 깨닫게 되었다. <br>
&nbsp;&nbsp;논문을 처음 읽기 시작했을 때는 `Fuzzing`이나 `Fuzzer`라는 단어의 개념도 이해를 못 했던 상태였다. 개념을 의미적으론 이해했으나 그게 왜 쓰이는지, 쓰이면 왜 좋은지에 대해서는 이해가 부족했었다. 하지만 과제를 진행하면서 `Fuzzing`과 `Fuzzer`에 대해 알아보았고, 아주 쉽고 간단한 예제지만 fuzzing을 직접 해보았더니 논문이 확실히 더 이해가 잘 되기 시작했다. 보안을 공부함에 있어서는 개념에 대해서 아주 쉬운 예제라도 직접 해보고 경험해 보는 것이 보안에 대해 더 쉽게 다가갈 수 있는 길이 아닌가 싶다. 이를 명심하며 공부해 나가야겠다.

&nbsp;&nbsp;하드웨어 보안에 관해 이외에도 어떤 위협이 존재하는지 궁금해져서 찾아보았다. **Fault Injection**으로 전압이나 클럭 등의 변화를 이용해 하드웨어의 정상적인 연산을 방해하는 기법이 존재함을 알게 됐다. 또, **Hardware Trojan**은 하드웨어의 설계나 제조 과정에서부터 의도적으로 숨겨진 악성 기능을 삽입하는 기법이라는 것도 알게 됐다. 이와 관련한 논문도 읽어보고 싶어서 찾아보았고 **[HAMLOCK: HArdware-Model LOgically Combined attacK](https://www.usenix.org/conference/usenixsecurity26/presentation/amgain)**이라는 논문을 발견했다. 하드웨어에도 트로이 목마가 존재한다는 게 굉장히 흥미롭게 다가와서 한번 읽어보고 싶다. <br>
&nbsp;&nbsp;이번엔 산업 제어 시스템(ICS)만 살펴봤는데 드론이나 로봇처럼 물리적 동작과 소프트웨어가 연결된 시스템에도 이와 비슷한 접근을 적용할 수 있는지 궁금해졌다. <br>
&nbsp;&nbsp;만약 내가 연구나 프로젝트로 발전시킨다면 물탱크와 펌프를 가정한 간단한 제어 시스템을 통해 fuzzing을 해보고 싶다. 수위 센서와 펌프 제어 명령을 입력으로 설정하고 정상적인 동작 범위 안에서 센서값과 제어 명령을 조금씩 변경한다. 시간에 따른 수위 변화를 관찰하며 물리적으로 위험한 수위에 도달하는 입력 조합을 탐색한다. 또, 일반적인 무작위 퍼징과 물리적 제약 조건을 고려해 fuzzing한 결과를 비교해보고 싶다. 


## 6. 참고 자료

<div style="border: 1px solid #d5deea; padding: 12px 14px; margin: 8px 0;">
<table style="width: 100%; border-collapse: collapse;">
  <thead>
    <tr>
      <th style="padding: 8px; text-align: left;">자료</th>
      <th style="padding: 8px; text-align: left;">링크</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 8px;">Fuzzing the Physical Space: Physics-Aware Testing of Black-Box Industrial Control Systems</td>
      <td style="padding: 8px;"><a href="https://doi.org/10.1109/SP63933.2026.00178">논문 링크</a></td>
    </tr>
    <tr>
      <td style="padding: 8px;">What is SCADA?</td>
      <td style="padding: 8px;"><a href="https://www.branif.com/perspectives/what-is-scada">자료 링크</a></td>
    </tr>
    <tr>
      <td style="padding: 8px;">Fuzzing과 Fuzzer 알아보기</td>
      <td style="padding: 8px;"><a href="https://bean-cmd418.github.io/bug-bounty/tech-docs/2026/12/02/fuzzing-and-fuzzer.html">블로그 글</a></td>
    </tr>
  </tbody>
</table>
</div>
