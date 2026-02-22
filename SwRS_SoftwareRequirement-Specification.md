# Usecase Diagram

<img width="1083" height="761" alt="image" src="https://github.com/user-attachments/assets/b6c9e6f5-273c-4837-b144-a4949e70875f" />

## Use Case Diagram (시스템 기능 범위) 설명
이 그림은 전자식 차일드락 시스템이 어떤 기능을 제공하고, 누가 사용하는지를 보여주는 
Use Case Diagram입니다.
가운데 사각형이 차일드락 시스템이고, 왼쪽은 사람, 오른쪽은 연동되는 차량 시스템들입니
다.
먼저 운전자는 UC-1 차일드락 설정/해제 를 수행할 수 있습니다.
뒷좌석 승객은 UC-2 내부 손잡이를 통한 문 개방 요청을 하게 되지만, 차일드락 상태에 따라 
허용 또는 차단됩니다.
외부 사용자나 보호자는 UC-3 외부 손잡이를 통한 개방을 수행하며, 이는 차일드락과 무관
하게 허용됩니다.
시스템은 추가로 UC-4 상태 표시, UC-5 이상/고장 경고 표시를 통해 운전자에게 현재 상
태를 알려줍니다.
또한 차량 시스템과 연동된 기능으로 UC-6 충돌/에어백 전개 시 자동 해제, UC-7 후측방 
위험 시 해제 요청 무시가 있습니다

## Usecase description

| 구분 | 내용 |
|---|---|
| UC-1 | 차일드 락 상태 변경(ON/OFF) |
| Brief description | 운전자가 운전석 버튼을 통해 뒷좌석 차일드 락을 전자적으로 ON/OFF 제어 |
| Pre-condition | 차량이 시스템 동작 가능 상태<br>차일드 락 ECU 및 표시 장치 정상 |
| Post-condition | 차일드 락 상태가 명확히 반영 및 표시됨 |
| Trigger | 운전자가 차일드 락 버튼(좌/우/일괄, ON/OFF) 조작 |
| Main Success Scenario (MSS) | 1. 운전자가 차일드 락 제어 입력<br>2. 시스템이 차량/안전 상태 확인<br>3. 대상 도어의 차일드 락 상태 변경<br>4. 변경 상태 저장 및 도어 모듈 반영<br>5. LED/클러스터에 상태 표시 |
| Alternative Scenario 1 | 좌/우 개별 제어 또는 일괄 제어 가능 |
| Alternative Scenario 2 | 동일 상태 요청 시 상태 유지 후 표시 |
| Exception Scenario 1 | 후측방 위험 감지 시 해제 요청 무시 및 안내 표시 |
| Exception Scenario 2 | 표시 장치 오류 시 고장 경고 표시 |

구분 | 내용
-- | --
UC-2 | 내부 도어 개방 요청 처리(뒷좌석 실내 손잡이)
Brief description | 뒷좌석 승객의 실내 손잡이 오픈 요청 발생 시, 차일드 락 상태에 따라 도어 개방을 허용하거나 차단
Pre-condition | 차량이 도어 제어 가능 상태<br>컨트롤러 및 도어 모듈 정상<br>도어 패널 LED 정상(상태 표시)<br>클러스터 정상(오류/안내 문자 표시)
Post-condition | 필요 시 클러스터에 차단 사유 안내 표시
Trigger | 뒷좌석 승객이 실내 손잡이를 당겨 도어 오픈 시도
Main Success Scenario (MSS) | 1. 승객이 실내 손잡이 조작<br>2. 도어 모듈이 오픈 요청을 컨트롤러에 전달<br>3. 컨트롤러가 차일드 락 상태 확인<br>4. 차일드 락 OFF이면 도어 모듈에 개방 허용<br>5. 도어 모듈이 도어 개방 수행
Alternative Scenario 1 | 차일드 락 ON이면 → 개방 차단 후 클러스터에 “차일드 락 활성” 안내 문자 표시
Alternative Scenario 2 | 동일 요청이 반복될 경우(차단 상태 유지) → 상태 유지, 안내 표시만 수행
Exception Scenario 1 | 도어 모듈 제어/통신 오류로 허용·차단 적용 불가 → 클러스터에 오류 문자 경고 표시
Exception Scenario 2 | 클러스터 표시 불가 → 도어 제어는 수행하되 진단 로그 기록

구분 | 내용
-- | --
UC-6 | 충돌/에어백 전개 시 차일드 락 자동 해제
Brief description | 충돌/에어백 전개 등 비상 이벤트 발생 시, 구조/탈출을 위해 차일드 락을 자동 해제 하고 상태를 표시
Pre-condition | Crash ECU(에어백/충돌 ECU)가 비상 이벤트 전송 가능<br>컨트롤러가 비상 신호 수신 가능<br>도어 모듈 제어 가능<br>클러스터 정상(비상/오류 문자 표시)
Post-condition | 비상 상태 동안 뒷좌석 도어는 실내에서 열 수 있는 상태(차일드락 해제)<br>클러스터에 “EMERGENCY/자동 해제” 안내 표시
Trigger | Crash ECU가 충돌 감지/에어백 전개 이벤트를 컨트롤러로 통지
Main Success Scenario (MSS) | 1. Crash ECU가 비상 이벤트 전달<br>2. 컨트롤러가 비상 상태로 전환<br>3. 컨트롤러가 도어 모듈에 차일드 락 자동 해제(OFF) 명령 전송/반영<br>4. 클러스터에 비상/자동 해제 문자 표시
Alternative Scenario 1 | 비상 해제 조건 충족 시(선택) → 기존 차일드 락 상태로 복귀 및 표시 갱신
Alternative Scenario 2 | 좌/우 중 일부만 해제 성공 시 → 성공한 도어는 유지, 실패 도어는 오류 표시
Exception Scenario 1 | 도어 모듈 통신/제어 오류로 자동 해제 적용 불가 → 클러스터에 오류 문자 경고 표시
Exception Scenario 2 | 클러스터 표시 불가 → 기능은 유지하되 진단 로그 기록

# Sequence Diagram(상세 시나리오까지)

## UC-1 차일드 락 설정/해제

## UC-2 내부 도어 개방 요청 처리(내부 손잡이)

## UC-6 충돌/에어백 전개 시 자동 해제(구조지원)

<img width="1075" height="539" alt="image" src="https://github.com/user-attachments/assets/8d7b4b3a-5798-4e57-8543-79213a0afe2d" />

# State Diagram
<img width="1111" height="877" alt="image" src="https://github.com/user-attachments/assets/6f38c2e8-c778-48ac-a306-7d407344bcf5" />

State Diagram (차일드락 시스템 전체 상태) 설명
이 그림은 전자식 차일드락 시스템을 상태 관점에서 표현한 다이어그램입니다.
즉, 차일드락이 지금 어떤 모드로 동작 중인지를 한눈에 보여주는 그림입니다.
먼저 상태는 총 세 가지입니다.
기본 상태는 ChildLock_OFF로, 이 상태에서는 내부 손잡이와 외부 손잡이 모두 문 개방이 
허용됩니다.
운전자가 버튼을 눌러 차일드락을 켜면 BTN_ON 이벤트로 ChildLock_ON 상태로 전이됩니
다. 이 상태에서는 내부 손잡이는 차단, 외부 손잡이는 항상 허용됩니다.
여기서 중요한 부분은 해제 조건입니다.
운전자가 OFF 버튼을 눌렀을 때 후측방 위험이 없으면 정상적으로 OFF 상태로 돌아갑니다.
하지만 후측방 위험이 감지된 경우에는, 해제 요청을 무시하고 ON 상태를 유지합니다.
이 부분을 Self-loop로 표현했습니다.
마지막으로 충돌이나 에어백 전개가 발생하면,
현재 상태와 무관하게 Emergency_Release 상태로 이동합니다.
이 상태는 구조를 위해 강제로 차일드락을 해제한 상태이며,
이후 시스템이 리셋되면 다시 OFF 상태로 돌아갑니다
