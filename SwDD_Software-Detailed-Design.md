## UC-1 차일드락 상태 변경

### 기능 목록

| 기능 ID | 기능명 | 설명 |
|---|---|---|
| F1 | 차일드락 상태 변경 요청 수신 | 도어 패널로부터 차일드락 상태 변경 요청 이벤트를 수신한다. |
| F2 | 현재 차일드락 상태 조회 | 현재 차일드락이 ON인지 OFF인지 조회한다. |
| F3 | 상태 변경 방향 결정 | 현재 상태를 기준으로 설정 요청인지 해제 요청인지 판단한다. |
| F4 | 차일드락 설정 처리 | 현재 OFF 상태라면 ON으로 변경할 목표 상태를 결정한다. |
| F5 | 차일드락 해제 조건 검증 요청 | 현재 ON 상태라면 UC-5를 호출하여 해제 가능 여부를 검증 요청한다. |
| F6 | 차일드락 해제 처리 | 해제 가능일 때 OFF로 변경할 목표 상태를 결정한다. |
| F7 | 차일드락 상태 유지 처리 | 해제 불가일 때 기존 ON 상태를 유지하도록 결정한다. |
| F8 | 시스템 개입 알림 요청 | 차일드락 해제가 불가한 경우 UC-4를 호출하여 시스템 개입 상황 알림을 요청한다. |
| F9 | Rear Door Module 상태 반영 요청 | 결정된 차일드락 상태를 후석 도어 모듈에 적용 요청한다. |
| F10 | Rear Door Module 반영 결과 확인 | Rear Door Module로부터 ACK 수신 여부와 상태 반영 성공 여부를 확인한다. |
| F11 | 차일드락 상태 저장 | 상태 반영이 성공한 경우 최종 확정된 차일드락 상태를 내부 상태값에 저장한다. |
| F12 | 차일드락 상태 표시 요청 | 최종 확정된 차일드락 상태를 도어 패널 LED에 표시하도록 UC-3을 호출한다. |
| F13 | 반영 실패 예외 처리 | Rear Door Module 반영 실패 또는 ACK 미수신 시 기존 상태를 유지하고 오류를 처리한다. |

### Function 정의

| 기능 ID | Function Name | 설명 | Input | Output |
|---|---|---|---|---|
| F1 | `receiveChildLockToggleRequest()` | 도어 패널로부터 차일드락 상태 변경 요청 이벤트를 수신한다. | `toggleRequest : bool` - 차일드락 상태 변경 요청 여부 | `requestReceived : bool` - 요청 수신 여부 |
| F2 | `getCurrentChildLockState()` | 현재 차일드락이 ON인지 OFF인지 조회한다. | 없음 | `currentState : ChildLockState` - 현재 차일드락 상태 |
| F3 | `determineChildLockAction()` | 현재 상태를 기준으로 설정 요청인지 해제 요청인지 판단한다. | `currentState : ChildLockState` - 현재 차일드락 상태 | `targetAction : ChildLockAction` - 수행할 동작 |
| F4 | `setChildLockOn()` | 현재 OFF 상태라면 차일드락을 ON으로 설정할 목표 상태를 결정한다. | 없음 | `targetState : ChildLockState` - 설정 대상 상태 |
| F5 | `validateChildLockReleaseCondition()` | 현재 ON 상태라면 UC-5를 호출하여 해제 가능 여부를 검증하고 그 결과를 수신한다. | 없음 | `releaseAllowed : bool` - 해제 가능 여부 |
| F6 | `setChildLockOff()` | 검증 결과 해제 가능일 때 차일드락을 OFF로 변경할 목표 상태를 결정한다. | 없음 | `targetState : ChildLockState` - 설정 대상 상태 |
| F7 | `keepCurrentChildLockState()` | 검증 결과 해제 불가일 때 기존 상태를 유지할 목표 상태를 결정한다. | `currentState : ChildLockState` - 현재 차일드락 상태 | `targetState : ChildLockState` - 유지할 상태 |
| F8 | `requestUnlockRejectedNotification()` | 차일드락 해제가 불가한 경우 UC-4를 호출하여 시스템 개입 상황 알림을 요청한다. | `currentState : ChildLockState` - 현재 차일드락 상태 | `notificationRequested : bool` - 알림 요청 여부 |
| F9 | `applyChildLockStateToRearDoorModule()` | 결정된 차일드락 상태를 후석 도어 모듈에 적용 요청한다. | `targetState : ChildLockState` - 적용할 차일드락 상태 | `applyRequestSent : bool` - 적용 요청 송신 여부 |
| F10 | `checkRearDoorModuleAck()` | Rear Door Module로부터 ACK 수신 여부와 상태 반영 성공 여부를 확인한다. | 없음 | `ackReceived : bool` - ACK 수신 여부<br>`applySuccess : bool` - 상태 반영 성공 여부 |
| F11 | `saveChildLockState()` | 상태 반영이 성공한 경우 최종 확정된 차일드락 상태를 내부 상태값에 저장한다. | `finalState : ChildLockState` - 최종 확정 상태 | `saveSuccess : bool` - 저장 성공 여부 |
| F12 | `requestChildLockLedStatusDisplay()` | 최종 확정된 차일드락 상태를 운전자가 확인할 수 있도록 UC-3을 호출하여 LED 표시를 요청한다. | `finalState : ChildLockState` - 표시할 차일드락 상태 | `displayRequestSent : bool` - LED 표시 요청 송신 여부 |
| F13 | `handleRearDoorApplyFailure()` | Rear Door Module 반영 실패 또는 ACK 미수신 시 차일드락 상태를 변경 전 상태로 유지하고 해당 오류를 처리한다. | `previousState : ChildLockState` - 변경 전 상태<br>`ackReceived : bool` - ACK 수신 여부 | `restoredState : ChildLockState` - 복구 또는 유지된 상태<br>`errorHandled : bool` - 오류 처리 완료 여부 |

### enum 타입 정의

#### `ChildLockState`
- `ON`
- `OFF`

#### `ChildLockAction`
- `LOCK`
- `UNLOCK`

### Flow Chart

<img width="618" height="990" alt="uc1-flowchart" src="https://github.com/user-attachments/assets/606fc105-0896-4f4a-8fa2-a516673b9403" />

---

# UC-2. 비상 상황 자동 해제

> **기준 문서:** SwRS v2 | **작성자:** 권승회 | **작성일:** 2026-03-08

---

## 기능 목록

| 기능 ID | 기능명 | 설명 |
|---|---|---|
| F1 | 비상 해제 요청 수신 | Crash Signal Interface로부터 비상 상황 자동 해제 요청 이벤트를 수신한다. |
| F2 | 현재 차일드락 상태 조회 | 현재 차일드락이 ON인지 OFF인지 조회한다. |
| F3 | 차일드락 상태 변경 여부 결정 | 현재 상태를 기준으로 상태 변경이 필요한지 판단한다. |
| F4 | 차일드락 강제 해제 처리 | 현재 ON 상태라면 OFF로 변경할 목표 상태를 결정한다. |
| F5 | Rear Door Module 상태 반영 요청 | 결정된 차일드락 상태(OFF)를 후석 도어 모듈에 적용 요청한다. |
| F6 | Rear Door Module 반영 결과 확인 | Rear Door Module로부터 ACK 수신 여부와 상태 반영 성공 여부를 확인한다. |
| F7 | 차일드락 상태 저장 | 상태 반영이 성공한 경우 최종 확정된 차일드락 상태를 내부 상태값에 저장한다. |
| F8 | 차일드락 상태 표시 요청 | 최종 확정된 차일드락 상태를 도어 패널 LED에 표시하도록 UC-3을 호출한다. |
| F9 | 비상 해제 알림 요청 | 비상 상황에 의해 차일드락이 자동 해제되었음을 클러스터/HMI에 표시하도록 UC-4를 호출한다. |
| F10 | 반영 실패 예외 처리 | Rear Door Module 반영 실패 또는 ACK 미수신 시 오류를 처리한다. |

---

## Function 정의

| 기능 ID | Function Name | 설명 | Input | Output |
|---|---|---|---|---|
| F1 | `receiveEmergencyUnlockRequest()` | Crash Signal Interface로부터 비상 상황 자동 해제 요청 이벤트를 수신한다. | `crashSignal : int` - 비상 이벤트 신호 (1 = 발생) | `requestReceived : bool` - 요청 수신 여부 |
| F2 | `getCurrentChildLockState()` | 현재 차일드락이 ON인지 OFF인지 조회한다. | 없음 | `currentState : ChildLockState` - 현재 차일드락 상태 |
| F3 | `determineEmergencyAction()` | 현재 상태를 기준으로 상태 변경이 필요한지 판단한다. | `currentState : ChildLockState` - 현재 차일드락 상태 | `actionNeeded : bool` - 상태 변경 필요 여부 |
| F4 | `setChildLockOff()` | 현재 ON 상태라면 차일드락을 OFF로 강제 해제할 목표 상태를 결정한다. | 없음 | `targetState : ChildLockState` - 설정 대상 상태 |
| F5 | `applyChildLockStateToRearDoorModule()` | 결정된 차일드락 상태(OFF)를 후석 도어 모듈에 적용 요청한다. | `targetState : ChildLockState` - 적용할 차일드락 상태 | `applyRequestSent : bool` - 적용 요청 송신 여부 |
| F6 | `checkRearDoorModuleAck()` | Rear Door Module로부터 ACK 수신 여부와 상태 반영 성공 여부를 확인한다. | 없음 | `ackReceived : bool` - ACK 수신 여부<br>`applySuccess : bool` - 상태 반영 성공 여부 |
| F7 | `saveChildLockState()` | 상태 반영이 성공한 경우 최종 확정된 차일드락 상태를 내부 상태값에 저장한다. | `finalState : ChildLockState` - 최종 확정 상태 | `saveSuccess : bool` - 저장 성공 여부 |
| F8 | `requestChildLockLedStatusDisplay()` | 최종 확정된 차일드락 상태를 운전자가 확인할 수 있도록 UC-3을 호출하여 LED 표시를 요청한다. | `finalState : ChildLockState` - 표시할 차일드락 상태 | `displayRequestSent : bool` - LED 표시 요청 송신 여부 |
| F9 | `requestEmergencyUnlockNotification()` | 비상 상황에 의해 차일드락이 자동 해제되었음을 클러스터/HMI에 표시하도록 UC-4를 호출한다. | `finalState : ChildLockState` - 현재 차일드락 상태 | `notificationRequested : bool` - 알림 요청 여부 |
| F10 | `handleRearDoorApplyFailure()` | Rear Door Module 반영 실패 또는 ACK 미수신 시 차일드락 상태를 변경 전 상태로 유지하고 해당 오류를 처리한다. | `previousState : ChildLockState` - 변경 전 상태<br>`ackReceived : bool` - ACK 수신 여부 | `restoredState : ChildLockState` - 복구 또는 유지된 상태<br>`errorHandled : bool` - 오류 처리 완료 여부 |

---

## enum 타입 정의

### `ChildLockState`
- `ON`
- `OFF`

### Flowchart

<img width="466" height="792" alt="UC_2 drawio" src="https://github.com/user-attachments/assets/5534276c-3392-4dc3-9eb8-b973ec532796" />

---

## UC-3 차일드락 상태 표시(운전석 도어패널LED)

### 기능 목록

| 기능 ID | 기능명 | 설명 |
|---|---|---|
| F1 | 상태 표시 요청 수신 | UC-1 또는 UC-2로부터 차일드락 상태 표시 요청을 수신한다. |
| F2 | LED 제어 명령 결정 | 수신한 차일드락 상태에 따라 도어 패널에 송신할 LED ON/OFF 명령을 결정한다. |
| F3 | LED 제어 명령 송신 | 결정된 LED ON/OFF 명령을 도어 패널에 송신한다. |
| F4 | 표시 반영 결과 확인 | 도어 패널로부터 ACK 수신 여부와 LED 표시 반영 성공 여부를 확인한다. |
| F5 | 표시 실패 예외 처리 | ACK 미수신, timeout 또는 표시 실패 시 오류를 처리한다. |

### Function 정의

| 기능 ID | Function Name | 설명 | Input | Output |
|---|---|---|---|---|
| F1 | `receiveChildLockStatusDisplayRequest()` | UC-1 또는 UC-2로부터 차일드락 상태 표시 요청을 수신한다. | `displayState : ChildLockState` - 표시할 차일드락 상태 | `requestReceived : bool` - 요청 수신 여부 |
| F2 | `determineLedCommand()` | 수신한 차일드락 상태에 따라 LED ON/OFF 명령을 결정한다. | `displayState : ChildLockState` - 표시할 차일드락 상태 | `ledCommand : LedCommand` - LED 제어 명령 |
| F3 | `sendLedCommandToDoorPanel()` | 결정된 LED ON/OFF 명령을 도어 패널에 송신한다. | `ledCommand : LedCommand` - 송신할 LED 제어 명령 | `commandSent : bool` - 명령 송신 여부 |
| F4 | `checkDoorPanelLedAck()` | 도어 패널로부터 ACK 수신 여부와 LED 표시 반영 성공 여부를 확인한다. | 없음 | `ackReceived : bool` - ACK 수신 여부<br>`displaySuccess : bool` - 표시 반영 성공 여부 |
| F5 | `handleLedDisplayFailure()` | ACK 미수신, timeout 또는 표시 실패 시 오류를 처리한다. | `displayState : ChildLockState` - 표시 대상 상태<br>`ackReceived : bool` - ACK 수신 여부 | `errorHandled : bool` - 오류 처리 완료 여부 |

### enum 타입 정의

#### `ChildLockState`
- `ON`
- `OFF`

#### `LedCommand`
- `LEDON`
- `LEDOFF`

### Flow Chart

<img width="366" height="521" alt="uc3-flowchart" src="https://github.com/user-attachments/assets/f822d92b-e8b2-4201-bcbe-c0dd150b6cfa" />

---

# UC-4. 시스템 개입 상황 알림 제공

> **기준 문서:** SwRS v2 | **작성자:** 권승회 | **작성일:** 2026-03-08

---

## 기능 목록

| 기능 ID | 기능명 | 설명 |
|---|---|---|
| F1 | 시스템 개입 알림 요청 수신 | ChildLockController로부터 시스템 개입 상황 알림 요청을 수신한다. |
| F2 | 알림 유형 결정 | 발생한 상황의 종류(상태 변경 거부 / 비상 자동 해제 / 시스템 오류)를 확인하여 알림 유형을 결정한다. |
| F3 | 경고 메시지 송신 | 상태 변경 거부 상황에서 클러스터/HMI에 경고 메시지를 송신한다. |
| F4 | 안내 메시지 송신 | 비상 자동 해제 상황에서 클러스터/HMI에 안내 메시지를 송신한다. |
| F5 | 오류 메시지 송신 | 시스템 오류 상황에서 클러스터/HMI에 오류 메시지를 송신한다. |
| F6 | 표시 반영 결과 확인 | 클러스터/HMI로부터 ACK 수신 여부와 메시지 표시 성공 여부를 확인한다. |
| F7 | 표시 실패 예외 처리 | ACK 미수신, timeout 또는 표시 실패 시 차일드락 제어 기능을 유지하고 진단 로그에 기록한다. |

---

## Function 정의

| 기능 ID | Function Name | 설명 | Input | Output |
|---|---|---|---|---|
| F1 | `receiveInterventionNotificationRequest()` | ChildLockController로부터 시스템 개입 상황 알림 요청을 수신한다. | `interventionType : InterventionType` - 시스템 개입 상황 유형 | `requestReceived : bool` - 요청 수신 여부 |
| F2 | `determineNotificationType()` | 발생한 상황의 종류를 확인하여 전송할 알림 유형을 결정한다. | `interventionType : InterventionType` - 시스템 개입 상황 유형 | `notificationType : NotificationType` - 알림 유형 |
| F3 | `displayWarning()` | 상태 변경 거부 상황에서 클러스터/HMI에 경고 메시지를 송신한다. | `message : char*` - 표시할 경고 메시지 | `commandSent : bool` - 메시지 송신 여부 |
| F4 | `displayInfo()` | 비상 자동 해제 상황에서 클러스터/HMI에 안내 메시지를 송신한다. | `message : char*` - 표시할 안내 메시지 | `commandSent : bool` - 메시지 송신 여부 |
| F5 | `displayFault()` | 시스템 오류 상황에서 클러스터/HMI에 오류 메시지를 송신한다. | `message : char*` - 표시할 오류 메시지 | `commandSent : bool` - 메시지 송신 여부 |
| F6 | `checkClusterHmiAck()` | 클러스터/HMI로부터 ACK 수신 여부와 메시지 표시 성공 여부를 확인한다. | 없음 | `ackReceived : bool` - ACK 수신 여부<br>`displaySuccess : bool` - 메시지 표시 성공 여부 |
| F7 | `handleClusterDisplayFailure()` | ACK 미수신, timeout 또는 표시 실패 시 차일드락 제어 기능을 유지하고 진단 로그에 기록한다. | `ackReceived : bool` - ACK 수신 여부 | `errorHandled : bool` - 오류 처리 완료 여부 |

---

## enum 타입 정의

### `InterventionType`
- `UNLOCK_DENIED`
- `EMERGENCY_AUTO_UNLOCK`
- `SYSTEM_FAULT`

### `NotificationType`
- `WARNING`
- `INFO`
- `FAULT`

### Flowchart

<img width="653" height="571" alt="UC_4 drawio" src="https://github.com/user-attachments/assets/c7fb9653-3619-4745-a8bc-951b3b1591d7" />

---

## UC-5 차일드락 해제 조건 검증 (염시후)

---

### 기능 목록

| 기능 ID | 기능명 | 설명 |
|--------|--------|------|
| F1 | 해제 조건 검증 요청 수신 | ChildLockController로부터 차일드락 해제 조건 검증 요청을 수신한다. |
| F2 | 차량 속도 정보 요청 | Vehicle State System에 현재 차량 속도 정보를 요청한다. |
| F3 | 후측방 위험 감지 상태 요청 | RCTA System에 후측방 위험 감지 상태 정보를 요청한다. |
| F4 | 해제 가능 여부 판단 | 차량 속도와 후측방 위험 감지 상태를 기반으로 차일드락 해제 가능 여부를 판단한다. |
| F5 | 통신 오류 처리 및 Fail-safe 적용 | 차량 속도 정보 또는 RCTA 정보 수신 실패 시 fail-safe 정책을 적용하여 차일드락 해제를 불가로 판단한다. |
| F6 | 해제 가능 여부 결과 반환 | 차일드락 해제 가능 여부 판단 결과를 ChildLockController에 반환한다. |

---

### Function 정의

| 기능 ID | Function Name | 설명 | Input | Output |
|--------|---------------|------|-------|--------|
| F1 | validateUnlockRequest() | ChildLockController로부터 차일드락 해제 조건 검증 요청을 수신한다. | 없음 | validationRequested : bool – 해제 조건 검증 요청 수신 여부 |
| F2 | requestVehicleSpeed() | Vehicle State System에 현재 차량 속도 정보를 요청한다. | 없음 | vehicleSpeed : float – 현재 차량 속도 값 |
| F3 | requestRearSideRisk() | RCTA System에 후측방 위험 감지 상태 정보를 요청한다. | 없음 | rearSideRisk : bool – 후측방 위험 감지 여부 |
| F4 | determineUnlockCondition() | 차량 속도와 후측방 위험 감지 상태를 기반으로 차일드락 해제 가능 여부를 판단한다. | vehicleSpeed : float – 현재 차량 속도 값 <br> rearSideRisk : bool – 후측방 위험 감지 여부 | unlockResult : UnlockResult – 차일드락 해제 가능 여부 판단 결과 |
| F5 | handleCommunicationFailure() | 차량 속도 정보 또는 RCTA 정보 수신 실패 시 fail-safe 정책을 적용하고 해제 불가 상태를 설정한다. | communicationStatus : bool – 통신 정상 여부 | failSafeApplied : bool – fail-safe 정책 적용 여부 |
| F6 | returnUnlockResult() | 차일드락 해제 가능 여부 판단 결과를 ChildLockController에 반환한다. | unlockResult : UnlockResult – 차일드락 해제 가능 여부 판단 결과 | resultSent : bool – 판단 결과 반환 완료 여부 |

---

### enum 타입 정의

#### UnlockResult

### Flow chart
<img width="837" height="677" alt="image" src="https://github.com/user-attachments/assets/b7bac53d-ebed-422f-b4d5-71e117acc2e2" />
