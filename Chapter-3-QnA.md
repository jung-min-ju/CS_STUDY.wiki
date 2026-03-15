### 참고용 cs 질문 모음집
https://hoons-dev.tistory.com/95



### 민주 질문 모음

<details>
  <summary> internal 인터럽트인 fault, trap, abort의 설명, 그리고 각 실행 방식의 차이를 설명하세요. </summary>
fault는 실행 중인 명령에서 문제가 발생하지만 복구가 가능한 예외로, 처리 후 해당 명령어를 다시 실행합니다. 대표 예시는 page fault입니다.

trap은 의도적으로 발생시키거나 처리 후 다음 명령어로 넘어가는 예외로, 대표 예시는 system call입니다.

abort는 심각한 오류로 인해 발생하며, 처리 후 정상적으로 복귀하지 못하는 예외입니다.
<img width="592" height="264" alt="image" src="https://github.com/user-attachments/assets/087811a9-854d-464d-b3a8-a15c8bc9be0c" />

</details>

<details>
  <summary>질문 내용 작성</summary>

- 답변: 여기에 답변 내용을 정리합니다.

</details>

<details>
  <summary>질문 내용 작성</summary>

- 답변: 여기에 답변 내용을 정리합니다.

</details>

### 해민 질문 모음

<details>
  <summary>운영체제에서 기아(Starvation)란 무엇인가?</summary>

- 답변: 기아는 특정 프로세스가 CPU나 자원을 계속 할당받지 못해 오랫동안 실행되지 못하는 상태를 말한다. 주로 우선순위 스케줄링에서 낮은 우선순위 프로세스가 계속 밀릴 때 발생한다. 이를 해결하기 위해 에이징(Aging) 기법을 사용하여 오래 기다린 프로세스의 우선순위를 점차 높일 수 있다.

</details>

<details>
  <summary>프로세스와 스레드의 차이점은?</summary>

- 답변: 프로세스는 운영체제가 관리하는 독립적인 실행 단위로 각각 별도의 메모리 공간을 가진다. 반면 스레드는 프로세스 내부에서 실행되는 흐름 단위로 코드, 데이터, 힙 영역을 공유한다. 대신 각 스레드는 독립적인 스택과 실행 흐름을 가진다.

</details>

<details>
  <summary>문맥교환(Context Switching)이란 무엇인가?</summary>

- 답변: 문맥교환은 CPU가 현재 실행 중인 프로세스의 상태를 저장하고 다른 프로세스를 실행하도록 전환하는 과정이다. 이때 프로그램 카운터, 레지스터 등의 실행 상태 정보가 저장되고 복원된다. 멀티태스킹을 위해 필요하지만 수행 과정에서 오버헤드가 발생한다.

</details>

<details>
  <summary>데드락(Deadlock)이란 무엇이며 발생 조건은 무엇인가?</summary>

- 답변: 데드락은 두 개 이상의 프로세스가 서로 자원을 점유한 상태에서 상대방이 가진 자원을 기다리며 무한히 대기하는 상태를 의미한다. 발생 조건은 상호 배제(Mutual Exclusion), 점유와 대기(Hold and Wait), 비선점(No Preemption), 순환 대기(Circular Wait) 네 가지가 동시에 만족될 때이다.

</details>

### 재완 질문 모음

<details>
  <summary>질문 내용 작성</summary>

- 답변: 여기에 답변 내용을 정리합니다.

</details>

<details>
  <summary>질문 내용 작성</summary>

- 답변: 여기에 답변 내용을 정리합니다.

</details>

<details>
  <summary>질문 내용 작성</summary>

- 답변: 여기에 답변 내용을 정리합니다.

</details>

### 태형 질문 모음

<details>
  <summary>펌웨어란?</summary>

- 답변: 펌웨어는 하드웨어 장치에 내장된 소프트웨어로, 하드웨어를 직접 제어하고 동작시키는 저수준(low-level) 프로그램으로
일반 소프트웨어(앱, OS)와 하드웨어 사이의 중간 계층에 위치하며, 장치가 켜지는 순간부터 기본 동작을 담당합니다. ROM, 플래시 메모리 등 비휘발성 저장소에 저장되어 전원이 꺼져도 유지됨
예시로는 BIOS, 스마트폰 부트로더 등이 있다.

--답변 용어설명--
BIOS
Basic Input/Output System의 약자로, PC/노트북의 메인보드에 내장된 펌웨어입니다.
컴퓨터 전원을 켜면 가장 먼저 실행됨
CPU, RAM, 저장장치 등 하드웨어가 정상인지 자가 진단 (POST)
Windows/Linux 같은 운영체제를 찾아서 실행시킴

스마트폰 부트로더 (Bootloader)
스마트폰에서 BIOS와 동일한 역할을 하는 펌웨어입니다.
전원 버튼을 누르면 가장 먼저 실행됨
하드웨어 초기화 후 Android/iOS를 메모리에 올려서 실행
허가되지 않은 OS나 소프트웨어가 실행되지 않도록 보안 검증

</details>

<details>
  <summary>질문 내용 작성</summary>

- 답변: 여기에 답변 내용을 정리합니다.

</details>

<details>
  <summary>질문 내용 작성</summary>

- 답변: 여기에 답변 내용을 정리합니다.

</details>

---