### 참고용 cs 질문 모음집
https://hoons-dev.tistory.com/95



### 민주 질문 모음

<details>
  <summary>internal 인터럽트인 fault, trap, abort의 설명, 그리고 각 실행 방식의 차이를 설명하세요.</summary>

  fault는 실행 중인 명령에서 문제가 발생하지만 복구가 가능한 예외로, 처리 후 해당 명령어를 다시 실행합니다. 대표 예시는 page fault입니다.

  trap은 의도적으로 발생시키거나 처리 후 다음 명령어로 넘어가는 예외로, 대표 예시는 system call입니다.

  abort는 심각한 오류로 인해 발생하며, 처리 후 정상적으로 복귀하지 못하는 예외입니다.

  <img width="592" height="264" alt="image" src="https://github.com/user-attachments/assets/087811a9-854d-464d-b3a8-a15c8bc9be0c" />

</details>

<details>
  <summary>virtual memory에 대해 설명하세요.</summary>

  virtual memory는 각 프로세스에 독립적인 가상 주소 공간을 제공하고, 필요한 부분만 물리 메모리(RAM)에 적재하여 실행할 수 있게 하는 메모리 관리 기법입니다. 이를 통해 프로그램은 실제 물리 메모리보다 큰 주소 공간을 사용하는 것처럼 동작할 수 있습니다.

  또한 당장 필요하지 않은 페이지는 디스크에 두고, 필요한 시점에만 RAM으로 가져오는 방식으로 메모리를 효율적으로 사용할 수 있습니다. 그 결과 여러 프로그램을 동시에 실행하기 쉬워지고, 프로세스 간 메모리 보호도 가능해집니다.

</details>

<details>
  <summary>커널과 쉘의 차이에 대해 설명하세요.</summary>

  커널은 운영체제의 핵심 부분으로, CPU 스케줄링, 메모리 관리, 입출력 관리, 파일 시스템 관리 등 시스템 자원 관리를 담당합니다. 하드웨어와 운영체제 기능 사이에서 직접 자원을 제어하는 역할을 합니다.

  쉘은 사용자가 운영체제와 상호작용할 수 있도록 해주는 명령어 기반 인터페이스입니다. 사용자가 입력한 명령을 해석하여 커널에 전달하며, bash나 csh 같은 종류가 있습니다. 즉, 사용자와 운영체제 사이의 창구 역할을 합니다.

</details>

<details>
  <summary>시스템 콜에 대해 설명하세요.</summary>

  시스템 콜은 사용자 프로그램이 운영체제의 커널 기능을 사용하기 위해 요청하는 인터페이스입니다.

  사용자 모드에서는 하드웨어나 주요 시스템 자원에 직접 접근할 수 없기 때문에, 파일 입출력, 프로세스 생성, 메모리 관리, 장치 제어와 같은 작업이 필요할 때 시스템 콜을 통해 커널에 서비스를 요청합니다.

  이때 CPU는 사용자 모드에서 커널 모드로 전환되어 커널이 해당 작업을 수행하고, 처리가 끝나면 다시 사용자 모드로 돌아갑니다.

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
  <summary>mode bit의 동작 방식에 대해서 기기 제어와 함께 설명해주세요.</summary>

- 답변: 
<pre>
User program
↓
system call
↓
CPU mode bit 1 → 0
↓
Kernel mode
↓
커널 코드 실행
↓
권한 검사 (permission check)
↓
허용 → 카메라 드라이버 → 장치 제어
거부 → 에러 반환
</pre>
시스템 콜을 호출하면 CPU는 user mode에서 kernel mode로 전환되어 mode bit이 1에서 0으로 바뀝니다. 하지만 kernel mode에 진입했다고 해서 바로 장치를 사용할 수 있는 것은 아닙니다. 커널 내부에서 권한 검사와 보안 정책이 적용되고, 그 검사를 통과한 경우에만 카메라 같은 장치에 접근할 수 있습니다.

</details>

<details>
  <summary>장치의 권한 검사는 어떻게 이루어 지나요?</summary>

- 답변: 장치 접근 권한은 단일 방식이 아니라 OS의 여러 보안 메커니즘을 통해 결정된다.

Linux에서는 대부분의 장치를 파일로 표현합니다.

<pre>
/dev/video0
/dev/input/event0
/dev/sda

ls -l /dev/video0

crw-rw---- 1 root video ...
</pre>

사용자가 video 그룹이면 접근 가능

Android / iOS 같은 시스템에서는 앱 권한 시스템이 추가됩니다.

<pre>
Program
↓
Camera API
↓
Permission check
↓
User approval
↓
Camera access
</pre>

윈도우

<pre>
Program
↓
Camera API (Media Foundation / WinRT API)
↓
System Call
↓
Kernel Mode
↓
Privacy Permission Check (OS 설정)
↓
Access Token + Security Descriptor 검사
↓
Camera Driver
↓
Camera Hardware Access
</pre>

</details>

<details>
  <summary>공간 지역성은 배열의 모든 값을 다 캐싱해두는건가요?</summary>

- 답변: CPU 캐시는 메모리를 캐시 라인(cache line)이라는 일정 크기의 블록 단위로 가져옵니다.
예를 들어 어떤 배열의 한 원소를 읽으면 그 원소만 가져오는 것이 아니라 그 주변에 있는 연속된 메모리 영역을 함께 캐시에 로드합니다.

그래서 배열을 순차적으로 접근할 경우 이미 같은 캐시 라인에 들어와 있는 데이터가 많기 때문에 추가적인 메모리 접근 없이 빠르게 읽을 수 있습니다.
이처럼 접근한 데이터 주변의 메모리를 함께 가져오는 특성을 공간 지역성(spatial locality)이라고 합니다.

다만 캐시 크기는 제한되어 있기 때문에 배열 전체가 아니라 필요한 블록 단위로만 캐시에 올라갑니다.

CPU는 메모리를 **주소 기준 거리**가 아니라 **캐시 라인 크기 기준**으로 가져옵니다.
대부분의 현대 CPU에서 **cache line 크기는 약 64 bytes**입니다.
즉 CPU가 어떤 메모리 주소를 읽으면 **그 주소가 포함된 64 bytes 범위 전체가 캐시에 로드됩니다.**

</details>

### 태형 질문 모음

<details>
  <summary>펌웨어란?</summary>

- 답변: 펌웨어는 하드웨어 장치에 내장된 소프트웨어로, 하드웨어를 직접 제어하고 동작시키는 저수준(low-level) 프로그램으로
일반 소프트웨어(앱, OS)와 하드웨어 사이의 중간 계층에 위치하며, 장치가 켜지는 순간부터 기본 동작을 담당합니다. ROM, 플래시 메모리 등 비휘발성 저장소에 저장되어 전원이 꺼져도 유지됨
예시로는 BIOS, 스마트폰 부트로더 등이 있다.

--------------------------------------------------------------------------------------------------------------------
BIOS:
Basic Input/Output System의 약자로, PC/노트북의 메인보드에 내장된 펌웨어입니다.
컴퓨터 전원을 켜면 가장 먼저 실행됨
CPU, RAM, 저장장치 등 하드웨어가 정상인지 자가 진단 (POST)
Windows/Linux 같은 운영체제를 찾아서 실행시킴

스마트폰 부트로더 (Bootloader) :
스마트폰에서 BIOS와 동일한 역할을 하는 펌웨어입니다.
전원 버튼을 누르면 가장 먼저 실행됨
하드웨어 초기화 후 Android/iOS를 메모리에 올려서 실행
허가되지 않은 OS나 소프트웨어가 실행되지 않도록 보안 검증

</details>

<details>
  <summary>Redis 란 어떤것인지 왜 빠른것인지</summary>

- 답변: 메모리에 데이터를 저장하는 초고속 데이터 저장소로
일반 DB는 SSD/HDD에서 저장하고 읽어서 응답하지만 Redis는 RAM에서 저장하고 읽어서 응답하여 빠름
그렇기 때문에 Redis 데이터는 기본적으로 휘발성을 가짐

Redis 데이터 유지 기간
기본값 - 영구 유지 (서버 꺼지기 전까지)
별도 설정 없으면 서버가 꺼지거나 재시작될 때까지 유지

TTL 설정 - 시간 지정 가능
TTL(Time To Live) 로 만료 시간을 직접 지정
 
영구 저장 옵션 - RDB / AOF
서버가 꺼져도 데이터를 유지하고 싶으면 디스크에 백업하는 옵션을 켤 수 있음
RDB일정 주기로 스냅샷 찍어서 저장
AOF모든 명령어를 로그로 기록

</details>

<details>
  <summary>쿠키의  same site 옵션에 종류와 설명</summary>

- 답변: Strict: 같은사이트 요청에만 쿠키를 전송하며 가장 안전하지만 외부 링크 클릭으로 이동시 로그인이 풀릴수 있음

Lax: 같은 사이트 + 단순이동(GET)은 허용 현재 대부분의 브라우저 기본값'

None: 모든요청에 쿠키를 전홍 서드파티 서비스(광고, 결제 등)에서 주로 사용 단 Secure 옵션 필수 (HTTPS에서만 동작하게) 

--------------------------------------------------------------------------------------------------------------------

SameSite : CSRF(크로스 사이트 요청 위조) 공격을 막기 위한 옵션
 
CSRF (Cross-Site Request Forgery) : 사용자 모르게 다른 사이트에서 요청을 위조해서 보내는 공격


</details>

---