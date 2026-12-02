---
title: "Fuzzing과 Fuzzer 알아보기"
date: 2026-12-02 00:30:00 +0900
categories: [bug-bounty, tech-docs]
tags: [Fuzzing, Fuzzer, AFL++]
---

&nbsp;&nbsp;논문을 읽으며 Fuzzing과 Fuzzer라는 단어를 꽤 본 듯하다. 근데 이것이 무엇인지 개념이 잘 잡히지 않았다. 따라서 이에 대해 조금 더 꼼꼼하게 알아보려고 한다.

## Fuzzing이란?

&nbsp;&nbsp;먼저 fuzzing이란 프로그램에 비정상적이거나 예상 밖의 입력을 대량으로 해서 크래시, 메모리 오류, 보안 취약점과 같은 버그를 찾는 데 이용되는 테스트 기법이다. 사람 대신 기계를 이용해 작동시킬 수 있다. 먼저 정상적인 파일인 시드(seed)를 입력한다. 이후, 이 시드의 비트를 뒤집거나, 바이트를 삽입하거나, 파일 조각을 섞어서 새 입력을 만든다. 이 과정을 **변이**라고 한다. 변이된 입력으로 프로그램을 실행하고, 실행 중 크래시나 타임아웃이 나면 기록한다. 이 과정을 반복하고 관찰하면서 특이점은 없는지 살핀다.

## Fuzzing의 종류

| 분류 기준 | 종류 | 설명 |
|---|---|---|
| 입력 생성 방식 | Mutation-based | 기존의 정상 입력값을 변형해 테스트 |
|  | Generation-based | 입력값의 구조나 규칙을 새롭게 정의하고 이에 맞춰 테스트 입력 생성 |
| 타깃 정보 활용 | Black-box | 내부를 모른 채 입출력만 확인 |
|  | Grey-box | 프로그램 전체 소스 코드는 모르지만, 코드 실행 정보를 활용 |
|  | White-box | 심볼릭/프로그램의 소스 코드나 내부 구조를 알고 이를 활용 |
| 입력값 탐색 | Random Fuzzing | 무작위 입력값을 생성하여 테스트 |
|  | Evolutionary Fuzzing | 이전 테스트 결과를 바탕으로 입력값을 반복적으로 변형해 테스트 |
|  | Differential Fuzzing | 동일한 입력을 여러 프로그램에 넣고 결과의 차이를 비교 |
|  | Coverage-guided Fuzzing | 코드 커버리지를 확인하고 새로운 실행 경로를 탐색 |

## 다양한 Fuzzer와 각각의 차이점

* **AFL++**: 프로그램에 여러 입력값을 넣어 보면서 오류가 발생하는지 확인한다. 입력값을 조금씩 바꾸고, 이전에 실행되지 않았던 코드 부분이 실행되면 해당 입력값을 바탕으로 새로운 테스트를 진행한다.
* **libFuzzer**: 프로그램 전체보다는 **특정한 함수나 라이브러리**를 집중적으로 테스트한다. 프로그램 내부에서 입력값을 전달하고 실행 결과를 확인하며, 다양한 상황에서 오류가 발생하는지 살펴본다.
* **OSS-Fuzz**: **오픈소스 프로그램**을 대상으로 지속적인 fuzzing을 지원한다. 여러 fuzzing 도구를 이용해 프로그램을 반복적으로 테스트하고, 발견한 오류를 개발자가 확인할 수 있도록 만든다.
* **Syzkaller**: 운영체제의 중요한 부분인 **커널**을 테스트하는 fuzzer이다. 프로그램이 운영체제에 기능을 요청할 때 사용하는 시스템 콜을 다양하게 조합해서 전달하고, 커널에서 오류가 발생하는지 확인한다.

| Fuzzer | 주요 대상 | 주요 특징 |
|---|---|---|
| AFL++ | C/C++ 프로그램 등 | 커버리지 기반, 변이 중심 |
| libFuzzer | 라이브러리, 함수 | 프로그램 내부에서 직접 테스트 |
| OSS-Fuzz | 오픈소스 프로젝트 | 지속적인 fuzzing 환경 제공 |
| Syzkaller | 운영체제 커널 | 시스템 콜 기반 테스트 |

## AFL++ 이용해서 실습해 보기


&nbsp;&nbsp;Windows PowerShell을 이용해 WSL 환경을 구성하고 Ubuntu를 설치했다. 이후 Ubuntu 환경에서 AFL++을 설치했다. 앞서 살펴본 것과 같이 AFL++은 C와 C++에서 fuzzing을 할 수 있기에 C 파일을 만들었다.

![C 파일 작성](/assets/images/posts/fuzzing-and-fuzzer/01_cfile.png)
&nbsp;&nbsp;입력값의 길이가 8바이트를 초과하면 `abort()`를 호출해서 비정상적으로 종료하도록 만들었다. C에서 `abort()` 함수는 `SIGABRT` 시그널을 발생시켜 프로그램을 비정상적으로 종료시키는 역할을 한다.

![seed 생성 및 실행](/assets/images/posts/fuzzing-and-fuzzer/02_seed.png)
&nbsp;&nbsp;Fuzzing을 진행하기 이전 fuzzing에 사용할 초기 입력 데이터인 seed를 생성했다. `hello`가 5byte라서 `Input length: 5`로 코드에 맞춰서 잘 출력되었다.

![AFL++ fuzzing 실행](/assets/images/posts/fuzzing-and-fuzzer/03_realfuzzing.png)
&nbsp;&nbsp;AFL++ fuzzing을 실행했다. seed 입력을 기반으로 수행했고, 입력 변형을 통해 크래시를 탐색했다.

![Fuzzing 결과](/assets/images/posts/fuzzing-and-fuzzer/04_fuzzingresult.png)
&nbsp;&nbsp;AFL++가 `SIGABRT`(6)를 발생시키는 크래시 입력을 발견해 저장한 결과이다. fuzzing 시작 이후 약 480ms에 발견했다.

![xxd로 확인한 크래시 입력 데이터](/assets/images/posts/fuzzing-and-fuzzer/05_xxdoutput.png)
&nbsp;&nbsp;`xxd` 명령어를 사용해 AFL++가 저장한 크래시 입력 데이터를 확인했다. 이를 통해 내가 초기에 입력한 값인 `hello`를 변형해 크래시를 유발하는 입력 데이터가 만들어졌음을 확인할 수 있었다.

&nbsp;&nbsp;Fuzzing을 실제로 해보면서 개념에 대해 조금 더 잘 이해한 것 같다. Windows Powershell을 이용해 이런 작업이 가능하다니 신기했다.
