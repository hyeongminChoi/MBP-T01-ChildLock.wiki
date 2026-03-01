# 1. Usecase Diagram

<img width="1083" height="761" alt="image" src="https://github.com/user-attachments/assets/b6c9e6f5-273c-4837-b144-a4949e70875f" />

## 1.1 Use Case Diagram (시스템 기능 범위) 설명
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

## 1.2 Usecase description

### 1.2.1 UC-1. 차일드 락 상태 변경(ON/OFF)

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

---

### 1.2.2 UC-2. 내부 도어 개방 요청 처리(뒷좌석 실내 손잡이)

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

---

### 1.2.3 UC-6. 충돌/에어백 전개 시 차일드 락 자동 해제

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

---

# 2. Sequence Diagram(상세 시나리오까지)

## 2.1 UC-1. 차일드 락 설정/해제

<img width="1247" height="999" alt="uc1-childlock_onoff drawio" src="https://github.com/user-attachments/assets/094b4549-afdc-4334-9478-f721fc6790df" />

---

### 2.1.1 개요

운전자가 운전석의 차일드락 제어 버튼(ON/OFF)을 조작하면, ECLSController가 현재 차량 상태 및 후측방 위험 여부를 확인한 뒤 후석 도어 차일드락 상태를 변경하고, 그 결과를 도어 모듈과 클러스터에 반영·표시한다.
차일드락은 차량 후석 전체에 대해 단일 상태로 관리되며, 내부 손잡이 개방 가능 여부를 제어한다.

---

### 2.1.2 참여 요소

#### Actors
* **Driver**

#### System Components
* **Driver Button Interface** *(boundary)*
* **ECLSController** *(control)*
* **Vehicle State Interface** *(boundary)*
* **RCTA Interface** *(boundary)*
* **ChildLockState** *(entity)*
* **Rear Door Interface** *(boundary)*
* **Cluster Interface** *(boundary)*

---

### 2.1.3 Preconditions (사전 조건)
* 차량 전원이 ON이며 시스템 동작 가능 상태이다.
* 차일드락 ECU 및 도어 모듈이 정상 동작 중이다.
* 클러스터 및 도어 패널 LED 표시 장치가 정상이다.
* 차량 속도 정보(Vehicle Speed)가 수신 가능한 상태이다.
* 후측방 위험 감지 시스템(RCTA) 상태 정보가 수신 가능한 상태이다.

---

### 2.1.4 Trigger (트리거)
운전자가 운전석의 차일드락 버튼을 조작하여 상태 변경(ON 또는 OFF)을 요청한다.

---

### 2.1.5 Main Flow (기본 흐름)
아래 단계 번호는 시퀀스 다이어그램의 메시지 번호와 1:1로 매칭된다.

1. **Driver → Driver Button Interface**
   `ChildLockButtonPressed(command: ON | OFF)`
2. **Driver Button Interface → ECLSController**
   `onButtonEvent(command)`
3. **ECLSController → Vehicle State Interface**
   `getVehicleState()`
4. **Vehicle State Interface → ECLSController**
   `vehicleState{speedKmh}` 반환
5. **ECLSController → RCTA Interface**
   `getRearApproachStatus()`
6. **RCTA Interface → ECLSController**
   `rctaStatus` 반환
7. **ECLSController → ChildLockState**
   `getChildLockState()`
8. **ChildLockState → ECLSController**
   현재 상태 `ON | OFF` 반환
9. **ECLSController → ChildLockState**
   `setChildLockState(command)`
   *(단, 아래 Exception Scenario 조건에 해당하는 경우 수행되지 않음)*
10. **ChildLockState → ECLSController**
    ACK 반환
11. **ECLSController → Rear Door Interface**
    `applyChildLockStateToAllDoors(newState)`
12. **Rear Door Interface → ECLSController**
    ACK 반환
13. **ECLSController → Cluster Interface**
    `Display("차일드락 : ON | OFF")`
14. **Cluster Interface → ECLSController**
    `displayed` 반환

---

### 2.1.6 Alternative / Exception Scenario

#### Alternative Scenario 1 — 동일 상태 재요청
Step 8에서 반환된 현재 상태와 요청 `command`가 동일한 경우, 상태 변경은 수행하지 않고 현재 상태만 클러스터에 재표시한 후 종료한다.

---

#### Exception Scenario 1 — 주행 중 해제 요청 차단
Step 4에서 `speedKmh > 3` 이고 `command = OFF` 인 경우:
* 차일드락 상태는 ON을 유지한다. *(State self-loop)*
* `Display("주행 중 - 차일드락 해제 불가")` 안내 표시 후 종료한다.

---

#### Exception Scenario 2 — 후측방 위험 감지 시 해제 요청 무시
Step 6에서 `rctaStatus = Active` 이고 `command = OFF` 인 경우:
* 차일드락 상태는 ON을 유지한다. *(State self-loop)*
* `Display("후측방 위험 - 차일드락 해제 불가")` 안내 표시 후 종료한다.

---

#### Exception Scenario 3 — 후측방 감지 불가 시 해제 요청 차단
Step 6에서 `rctaStatus = Invalid` 이고 `command = OFF` 인 경우:
* 차일드락 상태는 ON을 유지한다. *(State self-loop)*
* `Display("후측방 감지 불가 - 차일드락 해제 불가")` 안내 표시 후 종료한다.

---

#### Exception Scenario 4 — 도어 모듈 통신/제어 오류
Step 11~12에서 Rear Door Interface로부터 오류 응답을 수신한 경우:
* `Display("도어 모듈 오류 - 차일드락 적용 실패")` 경고 표시
* 진단 로그 기록

---

#### Exception Scenario 5 — 클러스터 표시 불가
Step 13~14에서 Cluster Interface 응답이 없거나 오류 발생 시:
* 차일드락 상태 변경은 유지한다.
* 클러스터 표시 실패에 대한 진단 로그를 기록한다.

---

### 2.1.7 Postconditions (사후 조건)
* 차량 후석 **ChildLockState**가 요청된 `command`에 따라 `ON` 또는 `OFF`로 설정된다.
* 변경된 차일드락 상태가 모든 후석 도어 모듈에 반영된다.
* 클러스터에 현재 차일드락 상태가 표시된다.
* 안전 조건(속도, RCTA) 미충족 시 상태 변경 없이 유지되며, 차단 사유가 클러스터에 표시된다.

---

## 2.2 UC-2 내부 도어 개방 요청 처리(내부 손잡이)
<img width="847" height="758" alt="화면 캡처 2026-02-22 193948" src="https://github.com/user-attachments/assets/63d88a66-f2b4-45e8-b909-61aada052d50" />

### 2.2.1 개요
본 Use Case는 후석 승객의 내부 손잡이 개방 요청에 대해 전자식 차일드락(ECLS)이 센서 이벤트 및 차량 비상 상태를 고려하여 도어 개방을 허용하거나 차단하는 과정을 정의한다. 좌·우 도어 구분은 적용하지 않으며(No L/R), 에어백 전개 시에는 구조 지원을 위해 차일드락을 해제한다.

### 2.2.2 참여 요소 (Sequence Diagram 기준 명칭 통일)
- Actor
  - Rear Passenger
  - Vehicle Sensors
- Interface
  - Rear Door Interface
  - Vehicle State Interface
  - Cluster Interface
- Controller
  - ECLSController
- Entity
  - ChildLockState

### 2.2.3 Preconditions (사전 조건)
- ECLSController 및 ChildLockState가 정상 동작 상태이다.
- Vehicle Sensors 이벤트가 Vehicle State Interface를 통해 전달 가능하다.
- Rear Door Interface는 내부 손잡이 입력을 수신할 수 있다.

### 2.2.4 Trigger (트리거)
- 후측 장애물 접근 감지
- 에어백 전개 감지
- 내부 손잡이 조작

### 2.2.5 Main Flow (기본 흐름)
1. 후측 장애물 접근이 감지되면 ChildLock을 ON으로 설정하고 도어패널에 ON/OFF 상태를 표시한다.
2. 에어백 전개 시 Emergency 상태를 설정하고 ChildLock을 OFF로 해제하며 클러스터에 Emergency를 표시한다.
3. 내부 손잡이 개방 요청 시 Emergency 상태를 우선 확인한다.
4. Emergency 상태인 경우 차일드락을 무시하고 도어 개방을 허용한다.
5. Emergency가 아닌 경우 ChildLock 상태에 따라 도어 개방을 허용하거나 차단한다.

### 2.2.6 Postconditions (사후 조건)
- Emergency 상태에서는 도어 개방이 허용되고 클러스터에 Emergency가 표시된다.
- 일반 상태에서는 ChildLock ON/OFF에 따라 도어 개방이 허용 또는 차단되며 도어패널에는 ON/OFF 상태만 표시된다.

## 2.3 UC-6. 충돌/에어백 전개 시 자동 해제(구조 지원)

<img width="1075" height="539" alt="image" src="https://github.com/user-attachments/assets/8d7b4b3a-5798-4e57-8543-79213a0afe2d" />

### 2.3.1 개요
충돌(Collision) 또는 에어백 전개(AirbagDeployed) 상황에서 후석 차일드락(실내 개방 차단)을 **자동으로 해제(OFF)** 하고, **실내 오픈을 override로 허용**하여 탑승자 탈출 및 구조를 지원한다.  
또한 클러스터에 비상 상태를 표시하여 사용자/구조자의 인지를 돕는다.

---

### 2.3.2 참여 요소(Sequence Diagram 기준 명칭 통일)
Actors
- **Rear Passenger**
- **Vehicle Sensors**

System Components
- **Rear Door Interface** (boundary)
- **ECLSController** (control)
- **Vehicle State Interface** (boundary)
- **ChildLockState** (entity)
- **Cluster Interface** (boundary)

---

### 2.3.3 Preconditions (사전 조건)
- 차일드락 시스템(ECLS)이 동작 중이며, `ChildLockState`는 **ON 또는 OFF** 상태일 수 있다.
- `Vehicle Sensors`가 충돌/에어백 전개 이벤트를 감지할 수 있고, 해당 이벤트가 `Vehicle State Interface`로 전달 가능하다.

---

### 2.3.4 Trigger (트리거)
- `Vehicle Sensors`가 **Collision / AirbagDeployed** 이벤트를 감지하여 시스템에 전달한다.

---

### 2.3.5 Main Flow (기본 흐름)
> 아래 단계 번호는 시퀀스 다이어그램의 메시지 번호와 1:1로 매칭된다.

1. **Vehicle Sensors → Vehicle State Interface**  
   `CrashOrAirbagEvent(Collision / AirbagDeployed)` 전달

2. **Vehicle State Interface → ECLSController**  
   `onCrashOrAirbagEvent()`로 사고 이벤트 통지

3. **ECLSController → ChildLockState**  
   `getChildLockAll()`로 현재 차일드락 상태 조회

4. **ChildLockState → ECLSController**  
   현재 상태 `ON/OFF` 반환

5. **ECLSController → ChildLockState**  
   구조 지원을 위해 `setChildLockAll(OFF)` 강제 해제 요청

6. **ChildLockState → ECLSController**  
   해제 처리 완료 `ACK` 반환

7. **ECLSController → Rear Door Interface**  
   `AllowInnerOpen(override)` 요청 (실내 오픈 우회 허용)

8. **Rear Door Interface → ECLSController**  
   적용 완료 `ACK` 반환

9. **ECLSController → Cluster Interface**  
   `Display("비상 - 실내 개방 허용")` 표시 요청

10. **Cluster Interface → ECLSController**  
   표시 완료 `displayed` 반환

11. **Rear Passenger → Rear Door Interface**  
   탑승자 `InnerOpenRequest()` 수행

12. **Rear Door Interface → Rear Passenger**  
   `DoorOpensAllowed` 반환 (실내 오픈 허용)

---

### 2.3.6 Postconditions (사후 조건)
- `ChildLockState`가 **OFF**로 설정된다.
- 비상 상황에서 `Rear Door Interface`는 실내 오픈을 **override 허용 상태**로 처리한다.
- `Cluster Interface`에 **"비상 - 실내 개방 허용"** 상태/경고가 표시된다.

## 2.4 UC-7. 후측방 위험 시 해제 요청 무시/보류(안전 하차 방지)

<img width="940" height="790" alt="UC7" src="https://github.com/user-attachments/assets/cf6db30d-6d85-4ccc-ada6-ceb4969ec388" />
<img width="938" height="796" alt="RCTALOSS" src="https://github.com/user-attachments/assets/fa94911b-5cf8-4b55-8a64-ec1f275f61f1" />

---

### 2.4.1 개요

뒷좌석 승객이 실내 손잡이로 도어 개방을 시도하면, ECLSController는 RCTA 기반 후측방 위험 여부를 확인한 뒤 위험 상황에서는 도어 개방 요청을 무시/보류하여 차단한다.
후측방 위험이 없을 경우에는 현재 차일드락 상태(ON/OFF)에 따라 실내 개방을 허용하거나 차단한다.
또한 RCTA 신호 유실/감지 불가 상황에서는 RCTA Interface에서 fail-safe로 rearSideDanger=TRUE 처리하여 도어 개방을 차단하고, 그 사유를 클러스터에 표시한다.

---

### 2.4.2 참여 요소

#### Actors
* **Rear Passenger**

#### System Components
* **Rear Door Interface** *(boundary)*
* **ECLSController** *(control)*
* **RCTA Interface** *(boundary)*
* **ChildLockState** *(entity)*
* **Cluster Interface** *(boundary)*

---

### 2.4.3 Preconditions (사전 조건)
* 차량 전원이 ON이며 시스템 동작 가능 상태이다.
* 차일드락 시스템(ECLS)이 동작 중이며, `ChildLockState`는 **ON 또는 OFF** 상태일 수 있다.
* 후측방 위험 감지 시스템(RCTA) 상태 정보가 수신 가능한 상태이다.  
  *(단, 수신 불가/유실 시 RCTA Interface는 fail-safe 정책을 적용할 수 있다.)*
* Rear Door Interface 및 Cluster Interface는 정상 동작 중이다.

---

### 2.4.4 Trigger (트리거)
Rear Passenger가 뒷좌석 실내 손잡이를 당겨 도어 개방을 요청한다.

---

### 2.4.5 Main Flow (기본 흐름)
아래 단계 번호는 시퀀스 다이어그램의 메시지 번호와 1:1로 매칭된다.

1. **Rear Passenger → Rear Door Interface**  
   `pullInsideHandle()`

2. **Rear Door Interface → ECLSController**  
   `openRequest()`

3. **ECLSController → RCTA Interface**  
   `getRearSideDanger()`

4. **RCTA Interface → ECLSController**  
   `rearSideDanger(TRUE | FALSE)` 반환

5. **[rearSideDanger == TRUE] ECLSController → Rear Door Interface**  
   `blockOpen()` *(해제/개방 요청 무시/보류)*

6. **Rear Door Interface → Rear Passenger**  
   `blocked` 반환

7. **ECLSController → Cluster Interface**  
   `displayWarning("Rear-side danger detected. Door opening blocked.")`

---

### 2.4.6 Alternative / Exception Scenario

#### Alternative Scenario 1 — 후측방 위험 없음 + 차일드락 ON 상태
Step 4에서 `rearSideDanger = FALSE` 인 경우, ECLSController는 차일드락 상태를 확인한다.  
Step 5~7은 아래 흐름으로 대체된다.

A1-1. **ECLSController → ChildLockState**  
`getChildLock()`

A1-2. **ChildLockState → ECLSController**  
`childLock(ON | OFF)` 반환

A1-3. **[childLock == ON] ECLSController → Rear Door Interface**  
`blockOpen()`

A1-4. **Rear Door Interface → Rear Passenger**  
`blocked` 반환

A1-5. **ECLSController → Cluster Interface**  
`displayInfo("차일드락 ON 상태. 도어 개방 차단")`

---

#### Alternative Scenario 2 — 후측방 위험 없음 + 차일드락 OFF 상태
Alternative Scenario 1의 Step A1-2에서 `childLock == OFF` 인 경우:

A2-1. **ECLSController → Rear Door Interface**  
`allowOpen()`

A2-2. **Rear Door Interface → Rear Passenger**  
`allowed` 반환

A2-3. **ECLSController → Cluster Interface**  
`displayInfo("Safe to open.")`

---

#### Exception Scenario 1 — RCTA 신호 유실/감지 불가 시 Fail-safe 차단
Step 3에서 RCTA 신호 유실/timeout/감지 불가가 발생한 경우, `RCTA Interface`는 fail-safe 정책을 적용한다.

E1-1. **[RCTA signal lost / timeout detected in RCTA] RCTA Interface**  
`rearSideDanger := TRUE`로 처리 *(fail-safe)*

E1-2. **RCTA Interface → ECLSController**  
`rearSideDanger(TRUE)` 반환

E1-3. 이후 흐름은 Main Flow Step 5~7과 동일하게 수행된다(도어 개방 차단).

E1-4. *(필요 시)* **ECLSController → Cluster Interface**  
`displayFault("RCTA signal lost. Door opening blocked.")`

---

### 2.4.7 Postconditions (사후 조건)
* `rearSideDanger == TRUE` 또는 RCTA fail-safe가 적용된 경우, 도어 개방 요청은 차단된다(`blockOpen()`, `blocked`).
* `rearSideDanger == FALSE`인 경우, `ChildLockState`에 따라 도어 개방 허용 여부가 결정된다.  
  - `childLock == ON`이면 차단  
  - `childLock == OFF`이면 허용
* 클러스터에 현재 차단/허용 사유가 표시된다.

# 3. State Diagram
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
