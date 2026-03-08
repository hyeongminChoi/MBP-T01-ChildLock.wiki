## 1.1 Use Case Diagram (시스템 기능 범위) 설명

<img width="1038" height="644" alt="usecase (2)" src="https://github.com/user-attachments/assets/ec7c0737-51fe-4e82-86e6-fdd5d4b98174" />

이 그림은 전자식 차일드락 시스템(Electronic Child Lock System, ECLS)이 제공하는 주요 기능과  
해당 기능에 참여하는 사용자 및 차량 시스템을 보여주는 **Use Case Diagram**이다.

가운데 사각형은 **전자식 차일드락 시스템(ECLS)** 의 기능 범위를 의미하며,  
사각형 내부에는 시스템이 수행하는 주요 기능(Use Case)이 정의되어 있다.  
사각형 외부의 액터(Actor)는 시스템과 상호작용하는 사용자 또는 차량 연동 시스템을 의미한다.

본 시스템의 주요 기능은 다음과 같다.

| Use Case | 설명 |
|---|---|
| UC-1 차일드락 상태 변경 | 운전자가 도어 패널의 차일드락 버튼을 조작하여 뒷좌석 차일드락 상태를 ON 또는 OFF로 변경 |
| UC-2 비상 상황 자동 해제 | 충돌 또는 에어백 전개와 같은 비상 상황이 발생하면 시스템이 자동으로 차일드락을 해제 |
| UC-3 차일드락 상태 표시 제공 | 현재 차일드락 상태를 도어 패널 LED 또는 클러스터/HMI를 통해 사용자에게 표시 |
| UC-4 시스템 개입 상황 알림 제공 | 안전 조건 또는 시스템 판단에 의해 기능이 제한되거나 자동 제어가 수행될 경우 사용자에게 알림 표시 |
| UC-5 차일드락 해제 조건 검증 | 차량 속도 및 후측방 위험 상태(RCTA)를 확인하여 차일드락 해제 가능 여부를 판단 |

이 시스템은 여러 차량 시스템과 연동하여 동작한다. 주요 액터는 다음과 같다.

| 액터 | 역할 |
|---|---|
| Driver | 운전석 차일드락 버튼을 조작하여 차일드락 상태 변경 요청 |
| Rear Door Module | 후석 도어의 차일드락 상태를 실제로 적용하고 도어 개방 제어 수행 |
| Crash / Airbag System | 충돌 또는 에어백 전개 이벤트를 전달하여 비상 자동 해제 기능을 트리거 |
| Door Panel | 차일드락 버튼 입력 및 LED 상태 표시 제공 |
| Cluster / HMI System | 차일드락 상태 및 시스템 알림 메시지를 사용자에게 표시 |
| RCTA System | 후측방 접근 위험 여부 정보를 제공 |
| Vehicle State System | 차량 주행 여부 및 차량 속도 정보를 제공 |

또한 Use Case 간에는 다음과 같은 관계가 존재한다.

- **UC-1 차일드락 상태 변경**은 상태 변경 이후 사용자에게 현재 상태를 알려주기 위해  
  **UC-3 차일드락 상태 표시 제공**을 포함(include)한다.
- **UC-2 비상 상황 자동 해제** 역시 상태 변경 결과를 표시하기 위해  
  **UC-3 차일드락 상태 표시 제공**을 포함(include)한다.
- 차일드락 해제 요청이 발생할 경우 시스템은 **UC-5 차일드락 해제 조건 검증**을 통해  
  차량 속도 및 후측방 위험 여부를 확인한다.
- 안전 조건에 의해 시스템이 자동 개입하는 경우 **UC-4 시스템 개입 상황 알림 제공**이 수행되어  
  사용자에게 차단 사유 또는 경고 메시지를 표시한다.

이와 같이 Use Case Diagram은 전자식 차일드락 시스템의 **기능 범위, 사용자 상호작용, 차량 시스템 연동 구조**를  
전체적으로 보여준다.

---

## 1.2 Usecase description

### 1.2.1 UC-1. 차일드락 상태 변경

| 구분 | 내용 |
|---|---|
| **UC-ID** | UC-1 |
| **UC 명** | 차일드락 상태 변경 |
| **Brief Description** | 운전자가 도어 패널의 차일드락 제어 버튼을 누르면 Door Panel은 버튼 입력 이벤트를 ECLS에 전달한다. ECLS는 현재 차일드락 상태를 확인한 후 차일드락을 설정하거나 해제한다. 해제 동작이 필요한 경우에는 UC-5 차일드락 해제 조건 검증을 수행하고, 검증 결과에 따라 차일드락 상태를 변경하거나 기존 상태를 유지한다. 변경된 상태는 ECLS 내부 상태값으로 저장되고 Rear Door Module에 전달되며, 최종 상태는 도어 패널의 차일드락 버튼 LED를 통해 운전자에게 표시된다. 또한 시동 OFF 상태, 전원 차단/복귀, 외부 모듈 반영 실패와 같은 상황에서는 시스템이 정의된 fail-safe 정책에 따라 상태를 유지하거나 표시를 재동기화한다. |
| **Primary Actor** | Driver |
| **Supporting Actor** | Door Panel, Rear Door Module, Vehicle State System, RCTA System |
| **Pre-condition** | 1. ECLS가 정상 동작 상태이다.<br>2. 차량 전원이 공급되고 있으며 차일드락 기능이 동작 가능한 상태이다.<br>3. Door Panel과 ECLS 간 버튼 입력 전달이 가능한 상태이다.<br>4. ECLS가 차량 주행 속도 정보와 후측방 위험 감지 정보를 수신할 수 있다. |
| **Trigger** | 운전자가 도어 패널의 차일드락 버튼을 누른다. |
| **Post-condition** | 1. 차일드락 상태가 ON 또는 OFF 상태로 결정된다.<br>2. 최종 차일드락 상태가 ECLS 내부 상태값으로 저장된다.<br>3. 최종 차일드락 상태가 Rear Door Module에 전달된다.<br>4. 도어 패널의 차일드락 버튼 LED가 현재 차일드락 상태와 일치하도록 표시된다.<br>5. 상태 변경이 제한되거나 외부 모듈 반영이 실패한 경우 기존 확정 상태를 유지하고 필요 시 경고 정보 또는 진단 정보를 제공한다. |
| **Main Success Scenario (MSS)** | 1. 운전자가 도어 패널의 차일드락 버튼을 누른다.<br>2. Door Panel은 버튼 입력 이벤트를 ECLS에 전달한다.<br>3. ECLS는 현재 차일드락 상태를 확인한다.<br>4. ECLS는 차일드락을 설정하거나 해제할지 결정한다.<br>5. 설정 동작인 경우 ECLS는 차일드락 상태를 ON으로 변경한다.<br>6. 해제 동작인 경우 ECLS는 UC-5 차일드락 해제 조건 검증을 수행한다.<br>7. UC-5의 검증 결과가 해제 가능인 경우 ECLS는 차일드락 상태를 OFF로 결정한다.<br>8. ECLS는 결정된 차일드락 상태를 Rear Door Module에 전달한다.<br>9. Rear Door Module 반영이 확인되면 ECLS는 해당 상태를 최종 상태로 내부에 저장한다.<br>10. ECLS는 UC-3을 포함하여 도어 패널의 차일드락 버튼 LED에 현재 차일드락 상태를 표시한다. |
| **Alternative Scenario** | **A1. 해제 조건 미충족**<br>• 운전자가 차일드락 해제를 시도한다.<br>• ECLS는 UC-5 차일드락 해제 조건 검증을 수행한다.<br>• UC-5의 검증 결과가 해제 불가로 반환된다.<br>• ECLS는 차일드락 상태를 변경하지 않고 기존 상태를 유지한다.<br>• ECLS는 UC-3을 통해 현재 상태를 다시 표시한다.<br>• ECLS는 UC-4를 통해 클러스터/HMI에 경고 정보를 표시하도록 요청한다.<br><br>**A2. 시동 OFF 상태에서 해제 제한**<br>• 차일드락이 ON 상태인 상태에서 차량 시동이 OFF 된다.<br>• 시동이 OFF 상태에서는 차일드락 해제 요청이 수행되지 않는다.<br>• 차일드락 버튼 LED는 일정 시간 후 소등될 수 있으나 실제 차일드락 상태는 유지된다.<br>• 운전자가 차일드락을 해제하려면 차량 전원을 ACC 또는 ON 상태로 전환한 후 버튼을 다시 눌러야 한다.<br><br>**A3. 배터리 분리/방전 후 전원 복귀 시 표시 재동기화**<br>• 차일드락이 ON 상태에서 배터리 분리 또는 방전으로 시스템 전원이 차단된다.<br>• 전원 차단으로 인해 도어 패널의 차일드락 버튼 LED 표시가 소등될 수 있다.<br>• 이후 전원이 다시 공급되면 버튼 LED 표시 상태와 실제 차일드락 상태가 일치하지 않을 수 있다.<br>• 운전자가 차일드락 버튼을 누르면 시스템은 현재 차일드락 상태를 기준으로 버튼 LED 표시를 다시 동기화한다. |
| **Exception Scenario** | **E1. Rear Door Module 반영 실패**<br>• ECLS가 최종 차일드락 상태를 Rear Door Module에 전달하였으나 ACK를 수신하지 못하거나 상태 반영 실패가 감지된다.<br>• ECLS는 상태 변경을 확정하지 않고 기존 확정 상태를 유지한다.<br>• ECLS는 UC-4를 통해 클러스터/HMI에 오류 또는 반영 실패 정보를 표시하도록 요청한다.<br>• ECLS는 해당 상황을 진단 로그로 기록한다. |
| **Include / Extend 관계** | Include: UC-3 차일드락 상태 표시 제공, UC-5 차일드락 해제 조건 검증<br>Extend 성격의 후속 처리: UC-4 시스템 개입 상황 알림 제공 |

---

### 1.2.2 UC-2. 비상 상황 자동 해제

| 구분 | 내용 |
|---|---|
| UC-ID | UC-2 |
| UC 명 | 비상 상황 자동 해제 |
| Brief Description | 차량 충돌이 감지되거나 에어백 전개 신호가 발생하면, ECLS는 비상 상황으로 판단하고 후석 탑승자의 신속한 탈출을 위해 차일드락을 자동으로 해제한다. 변경된 상태는 ECLS 내부 상태값으로 저장되고 Rear Door Module에 전달되며, 이후 UC-3를 통해 차일드락 해제 상태를 표시하고 UC-4를 통해 운전자 직접 조작이 아닌 자동 해제 상황을 클러스터/HMI에 알린다. 또한 비상 신호를 수신할 수 없는 경우에는 자동 해제를 수행하지 않고 현재 상태를 유지하며, 시스템은 해당 통신 이상을 경고 및 진단 정보로 처리한다. |
| Primary Actor | 없음 |
| Supporting Actor | Crash Detection System / Airbag Control Unit, Rear Door Module, Cluster / HMI System |
| Pre-condition | 1. ECLS가 정상 동작 상태이다.<br>2. 현재 차일드락 상태가 ECLS에 저장되어 있다.<br>3. ECLS가 Crash Detection System 또는 Airbag Control Unit으로부터 비상 상황 신호를 수신할 수 있다. |
| Trigger | 차량 충돌 감지 신호 또는 에어백 전개 신호가 발생한다. |
| Post-condition | 1. 차일드락 상태가 OFF 상태로 변경되거나 기존 OFF 상태가 유지된다.<br>2. 현재 차일드락 상태가 ECLS 내부 상태값으로 저장된다.<br>3. 현재 차일드락 상태가 Rear Door Module에 전달된다.<br>4. UC-3를 통해 현재 차일드락 상태가 표시된다.<br>5. UC-4를 통해 운전자 직접 조작이 아닌 자동 해제 상황이 클러스터/HMI에 표시된다.<br>6. 비상 신호 수신 실패 등 자동 해제를 수행할 수 없는 경우 현재 상태를 유지하고 시스템 이상 정보가 기록되거나 표시될 수 있다. |
| Main Success Scenario (MSS) | 1. Crash Detection System 또는 Airbag Control Unit에서 차량 충돌 감지 신호 또는 에어백 전개 신호가 발생한다.<br>2. ECLS는 비상 상황 신호를 수신한다.<br>3. ECLS는 현재 차일드락 상태를 확인한다.<br>4. ECLS는 차일드락 상태를 OFF로 변경한다.<br>5. ECLS는 변경된 차일드락 상태를 내부 상태값으로 저장한다.<br>6. ECLS는 변경된 상태를 Rear Door Module에 전달한다.<br>7. ECLS는 UC-3를 포함하여 차일드락 해제 상태를 표시한다.<br>8. ECLS는 UC-4를 통해 비상 상황에 의해 차일드락이 자동 해제되었음을 클러스터/HMI에 알린다. |
| Alternative Scenario | A1. 차일드락 이미 해제 상태<br>1. ECLS는 비상 상황 신호를 수신한다.<br>2. ECLS는 현재 차일드락 상태가 이미 OFF 상태임을 확인한다.<br>3. ECLS는 추가 상태 변경 없이 UC를 종료한다. |
| Exception Scenario | E1. Crash/Airbag 통신 실패<br>• ECLS가 Crash Detection System 또는 Airbag Control Unit으로부터 비상 상황 신호를 수신하지 못하거나 통신 오류가 발생한다.<br>• ECLS는 비상 상황 여부를 판단할 수 없으므로 차일드락 자동 해제를 수행하지 않는다.<br>• ECLS는 현재 차일드락 상태를 유지한다.<br>• ECLS는 UC-4를 통해 클러스터/HMI에 비상 신호 통신 이상 또는 자동 해제 수행 불가에 대한 경고 정보를 표시하도록 요청한다.<br>• ECLS는 해당 상황을 진단 로그로 기록한다. |
| Include / Extend 관계 | Include: UC-3 차일드락 상태 표시 제공, UC-4 시스템 개입 상황 알림 제공 |

---

### 1.2.3 UC-3. 차일드락 상태 표시 제공

| 구분 | 내용 |
|---|---|
| UC-ID | UC-3 |
| UC 명 | 차일드락 상태 표시 제공 |
| Brief Description | ECLS는 현재 차일드락 상태에 따라 Door Panel에 LED 표시 제어 명령을 전달하여 운전자에게 차일드락 상태를 표시한다. 차일드락이 설정된 경우에는 LED 점등 명령을 전달하고, 해제된 경우에는 LED 소등 명령을 전달한다. |
| Primary Actor | Driver |
| Supporting Actor | Door Panel |
| Pre-condition | 1. ECLS가 정상 동작 상태이다.<br>2. 현재 차일드락 상태가 ECLS에 저장되어 있다.<br>3. ECLS와 Door Panel 간 표시 제어가 가능한 상태이다. |
| Trigger | UC-1 또는 UC-2 수행 과정에서 차일드락 상태 표시가 요청된다. |
| Post-condition | 1. Door Panel에 현재 차일드락 상태에 대응되는 LED 표시 제어 명령이 전달된다.<br>2. 운전자는 도어 패널의 차일드락 버튼 LED를 통해 현재 차일드락 상태를 확인할 수 있다. |
| Main Success Scenario (MSS) | 1. ECLS는 현재 차일드락 상태를 확인한다.<br>2. ECLS는 현재 상태에 대응되는 LED 표시 제어값을 결정한다.<br>3. 차일드락 상태가 ON인 경우, ECLS는 Door Panel에 LED 점등 명령을 전달한다.<br>4. 차일드락 상태가 OFF인 경우, ECLS는 Door Panel에 LED 소등 명령을 전달한다. |
| Exception Scenario | E1. Door Panel LED 표시 실패<br>• ECLS가 Door Panel에 LED 표시 제어 명령을 전달했으나 Door Panel에서 표시가 수행되지 않거나 응답이 없는 경우가 발생한다.<br>• ECLS는 Door Panel과의 표시 제어 실패로 판단한다.<br>• ECLS는 UC-4를 통해 클러스터/HMI에 "Door Panel 표시 오류" 경고와 함께 현재 차일드락 상태(ON/OFF)를 표시하도록 요청한다.<br>• 운전자는 클러스터/HMI를 통해 현재 차일드락 실제 상태를 확인할 수 있다.<br>• ECLS는 해당 상황을 진단 로그로 기록한다. |
| Include / Extend 관계 | UC-1 및 UC-2에 의해 Include됨 |

---

### 1.2.4 UC-4. 시스템 개입 상황 알림 제공

| 구분 | 내용 |
|---|---|
| UC-ID | UC-4 |
| UC 명 | 시스템 개입 상황 알림 제공 |
| Brief Description | ECLS는 운전자가 직접 제어하지 않은 차일드락 관련 상황이 발생하거나 차일드락 시스템 오류가 감지된 경우 해당 정보를 클러스터/HMI에 표시하여 운전자에게 알린다. 이러한 상황에는 비상 상황에 따른 자동 해제, 조건 미충족에 따른 상태 변경 거부, 또는 차일드락 시스템 오류가 포함된다. |
| Primary Actor | Driver |
| Supporting Actor | Cluster / HMI System |
| Pre-condition | 1. ECLS가 정상 동작 상태이다.<br>2. ECLS와 Cluster/HMI System 간 표시 정보 전달이 가능한 상태이다. |
| Trigger | 차일드락 관련 시스템 개입 상황 또는 시스템 오류가 발생한다. |
| Post-condition | 1. 해당 상황에 대한 알림 메시지가 Cluster/HMI에 표시된다.<br>2. 운전자는 시스템 개입 상황 또는 차일드락 시스템 오류를 인지할 수 있다. |
| Main Success Scenario (MSS) | 1. 차일드락 관련 시스템 개입 상황 또는 시스템 오류가 발생한다.<br>2. ECLS는 해당 상황의 원인 및 상태 정보를 확인한다.<br>3. ECLS는 상황에 대응하는 알림 메시지를 결정한다.<br>4. ECLS는 Cluster/HMI System에 알림 메시지를 전달한다.<br>5. Cluster/HMI System은 운전자에게 해당 알림을 표시한다. |
| Alternative Scenario | 없음 |
| Exception Scenario | E1. Cluster / HMI 표시 실패<br>• ECLS가 Cluster/HMI System에 알림 메시지를 전달했으나 표시가 수행되지 않거나 응답이 없는 경우가 발생한다.<br>• ECLS는 클러스터 표시 실패로 판단한다.<br>• 차일드락 제어 기능은 정상적으로 유지된다.<br>• ECLS는 해당 상황을 진단 로그로 기록한다. |
| Include / Extend 관계 | UC-1, UC-5 수행 과정에서 extend, UC-2 과정에서 include될 수 있음 |

---

### 1.2.5 UC-5. 차일드락 해제 조건 검증

| 구분 | 내용 |
|---|---|
| UC-ID | UC-5 |
| UC 명 | 차일드락 해제 조건 검증 |
| Brief Description | 차일드락 해제 요청이 발생하면 ECLS는 차량 주행 속도와 후측방 위험 감지 상태를 확인하여 차일드락 해제가 가능한지 판단한다. 차량 속도가 3 km/h 이하이고 후측방 위험이 감지되지 않은 경우 해제 가능으로 판단하며, 그렇지 않은 경우 해제 불가로 판단하여 결과를 UC-1에 반환한다. 또한 차량 상태 정보 또는 후측방 위험 감지 정보를 정상적으로 수신할 수 없는 경우에는 fail-safe 정책에 따라 해제 불가로 판단한다. |
| Primary Actor | 없음 |
| Supporting Actor | Vehicle State System, RCTA System |
| Pre-condition | 1. ECLS가 정상 동작 상태이다.<br>2. 차일드락 해제 요청이 발생하였다.<br>3. ECLS가 차량 주행 속도 정보와 후측방 위험 감지 정보를 수신할 수 있다. |
| Trigger | UC-1 차일드락 상태 변경 과정에서 차일드락 해제 요청이 발생한다. |
| Post-condition | 1. 차일드락 해제 가능 여부가 결정된다.<br>2. 검증 결과(해제 가능 또는 해제 불가)가 UC-1에 반환된다.<br>3. 입력 정보 수신 불가 시에도 fail-safe 정책에 따라 해제 가능 여부가 결정된다. |
| Main Success Scenario (MSS) | 1. UC-1에서 차일드락 해제 요청이 발생한다.<br>2. ECLS는 Vehicle State System으로부터 차량 주행 속도 정보를 확인한다.<br>3. ECLS는 RCTA System으로부터 후측방 위험 감지 상태를 확인한다.<br>4. 차량 속도가 3 km/h 이하이고 후측방 위험이 감지되지 않은 경우 ECLS는 차일드락 해제가 가능하다고 판단한다.<br>5. ECLS는 해제 가능 결과를 UC-1에 반환한다. |
| Alternative Scenario | A1. 해제 조건 미충족<br>1. ECLS는 차량 주행 속도 정보를 확인한다.<br>2. ECLS는 후측방 위험 감지 상태를 확인한다.<br>3. 차량 속도가 3 km/h를 초과하거나 후측방 위험이 감지된 경우 ECLS는 차일드락 해제가 불가능하다고 판단한다.<br>4. ECLS는 해제 불가 결과를 UC-1에 반환한다. |
| Exception Scenario | E1. RCTA 상태 정보 수신 불가<br>• ECLS가 RCTA System으로부터 후측방 위험 감지 상태를 수신하지 못하거나 통신 오류가 발생한다.<br>• ECLS는 후측방 위험 여부를 판단할 수 없으므로 fail-safe 정책을 적용한다.<br>• ECLS는 후측방 위험 상태를 위험 존재로 간주하고 차일드락 해제가 불가능하다고 판단한다.<br>• ECLS는 해제 불가 결과를 UC-1에 반환한다.<br><br>E2. 차량 상태 정보 수신 불가<br>• ECLS가 Vehicle State System으로부터 차량 주행 속도 정보를 수신하지 못하거나 통신 오류가 발생한다.<br>• ECLS는 차량 주행 상태를 판단할 수 없으므로 fail-safe 정책을 적용한다.<br>• ECLS는 차량이 주행 중일 수 있다고 간주하고 차일드락 해제가 불가능하다고 판단한다.<br>• ECLS는 해제 불가 결과를 UC-1에 반환한다. |
| Include / Extend 관계 | UC-1에 의해 Include됨 |

---

# 2. Sequence Diagram(상세 시나리오까지)

## 2.1 UC-1. 차일드락 상태 변경

<img width="1040" height="896" alt="SQ1" src="https://github.com/user-attachments/assets/38596f2d-0307-48dc-b0d0-5cbfc4a257f2" />
<img width="1037" height="682" alt="SQ2E1" src="https://github.com/user-attachments/assets/fd778aab-31bc-4ac6-be9f-7622c49ec613" />

### 2.1.1 개요

운전자가 도어 패널의 차일드락 버튼을 누르면 시스템은 현재 차일드락 상태를 확인한 뒤  
잠금 설정(OFF → ON) 또는 잠금 해제(ON → OFF) 요청으로 판단한다.

잠금 해제 요청의 경우 **안전 조건 검증(UC-5)** 을 수행하고,  
검증 결과에 따라 상태 변경 또는 상태 유지가 수행된다.

---

### 2.1.2 참여 요소

#### Actors
* **Driver**

#### System Components
* **Door Panel Interface** *(boundary)*
* **ChildLockController** *(control)*
* **ChildLockValidator** *(control)*
* **ChildLockState** *(entity)*
* **Rear Door Module Interface** *(boundary)*
* **Cluster / HMI System** *(boundary)*
* **Diagnostic Log** *(database)*

---

### 2.1.3 Preconditions

* 차량 전원이 ON이며 시스템이 정상 동작 중이다.
* 차일드락 상태는 **ChildLockState**에 저장되어 있으며 ON 또는 OFF 상태이다.
* **Door Panel Interface** 및 **Rear Door Module Interface**가 정상 동작 중이다.
* **ChildLockValidator**는 해제 조건 검증을 수행할 수 있는 상태이다.
* **Cluster / HMI System**은 시스템 알림을 표시할 수 있는 상태이다.

---

### 2.1.4 Trigger

Driver가 도어 패널의 차일드락 버튼을 누른다.

---

### 2.1.5 Main Flow

아래 단계 번호는 **시퀀스 다이어그램 메시지 흐름과 대응된다.**

1. **Driver → Door Panel Interface**  
   `pressChildLockButton()`

2. **Door Panel Interface → ChildLockController**  
   `sendButtonEvent()`

3. **ChildLockController → ChildLockState**  
   `getState()`

4. **ChildLockState → ChildLockController**  
   현재 차일드락 상태를 반환한다.

5. ChildLockController는 현재 상태가 **OFF**임을 확인하고  
   잠금 설정 요청으로 판단한다.

6. **ChildLockController → Rear Door Module Interface**  
   `applyChildLockState(ON)`

7. **Rear Door Module Interface → ChildLockController**  
   상태 반영 성공 결과 `stateApplied`를 반환한다.

8. **ChildLockController → ChildLockState**  
   `setState(ON)`

9. **ChildLockState → ChildLockController**  
   상태 저장 완료 결과 `stateUpdated`를 반환한다.

10. **ChildLockController → Door Panel Interface**  
    **UC-3 차일드락 상태 표시**를 수행한다.

---

### 2.1.6 Alternative Scenario

#### Alternative Scenario 1 — 잠금 해제 요청

Step 4에서 현재 상태가 **ON**인 경우 다음 흐름으로 진행된다.

A1-1. **ChildLockController → ChildLockValidator**  
`validateUnlock()`

A1-2. **ChildLockValidator → ChildLockController**  
검증 결과 `validationResult`를 반환한다.

---

#### Alternative Scenario 2 — 해제 가능

Alternative Scenario 1 이후, 검증 결과가 **해제 가능**인 경우 다음 흐름으로 진행된다.

A2-1. **ChildLockController → Rear Door Module Interface**  
`applyChildLockState(OFF)`

A2-2. **Rear Door Module Interface → ChildLockController**  
상태 반영 성공 결과 `stateApplied`를 반환한다.

A2-3. **ChildLockController → ChildLockState**  
`setState(OFF)`

A2-4. **ChildLockState → ChildLockController**  
상태 저장 완료 결과 `stateUpdated`를 반환한다.

A2-5. **ChildLockController → Door Panel Interface**  
**UC-3 차일드락 상태 표시**를 수행한다.

---

#### Alternative Scenario 3 — 해제 불가

Alternative Scenario 1 이후, 검증 결과가 **해제 불가**인 경우 다음 흐름으로 진행된다.

A3-1. ChildLockController는 차일드락 상태를 변경하지 않고 기존 상태를 유지한다.

A3-2. **ChildLockController → Door Panel Interface**  
UC-3 차일드락 상태 표시를 수행한다.

A3-3. **ChildLockController → Cluster / HMI System**  
UC-4 시스템 개입 상황 알림을 제공한다.

---

### 2.1.7 Exception Scenario

#### Exception Scenario 1 — Rear Door Module 반영 실패

차일드락 상태 변경 요청 후 **Rear Door Module 반영이 실패하거나 ACK를 수신하지 못한 경우** 다음 흐름으로 진행된다.

E1-1. **ChildLockController → ChildLockState**  
`getState()`를 통해 현재 확정 상태를 확인한다.

E1-2. ChildLockController는 요청된 변경 상태를 결정한다.

E1-3. **ChildLockController → Rear Door Module Interface**  
`applyChildLockState(targetState)`를 전송한다.

E1-4. 다음 중 하나가 발생한다.

* Rear Door Module Interface가 반영 실패 응답 `applyFailed`를 반환한다.
* ACK가 수신되지 않아 **timeout**이 발생한다.

E1-5. ChildLockController는 상태 변경을 확정하지 않고 기존 차일드락 상태를 유지한다.

E1-6. **ChildLockController → Cluster / HMI System**  
UC-4를 통해 다음 내용을 포함한 반영 실패 알림을 제공한다.

* 차일드락 상태 변경 실패
* 기존 상태 유지
* 운전자 확인 요청

E1-7. **ChildLockController → Diagnostic Log**  
반영 실패 또는 ACK 미수신 상황을 **진단 로그에 기록한다.**

---

### 2.1.8 Postconditions

* 차일드락 상태가 **ON 또는 OFF** 상태로 결정된다.
* 상태 변경이 성공한 경우 변경된 상태는 **Rear Door Module**에 반영되고 **ChildLockState**에 저장된다.
* 도어 패널 LED는 현재 차일드락 상태와 일치하도록 표시된다.
* 해제 불가 상황에서는 클러스터에 **시스템 개입 또는 경고 메시지**가 표시된다.
* Rear Door Module 반영 실패 또는 ACK 미수신 시에는 기존 상태가 유지되며,  
  **클러스터 알림과 진단 로그 기록이 수행된다.**

---

## 2.2 UC-2. 비상 상황 자동 해제

<img width="1376" height="622" alt="SQ2" src="https://github.com/user-attachments/assets/d0392504-6f2d-4294-be5d-12ac66d30d00" />

### 2.2.1 개요

차량 충돌 감지 신호 또는 에어백 전개 신호가 발생하면  
Crash Signal Interface는 해당 이벤트를 **ChildLockController**에 전달한다.

ChildLockController는 현재 차일드락 상태를 확인한 뒤  
차일드락이 **ON 상태인 경우 이를 자동으로 OFF로 변경**하고 후석 도어 모듈에 반영한다.

이후 **UC-3 차일드락 상태 표시 제공**을 통해 차일드락 해제 상태를 표시하고,  
**UC-4 시스템 개입 상황 알림 제공**을 통해 비상 상황에 따른 자동 해제 사실을 운전자에게 알린다.

---

### 2.2.2 참여 요소

#### Actors
* **Crash Detection System / Airbag Control Unit**
* **Cluster / HMI System**

#### System Components
* **Crash Signal Interface** *(boundary)*
* **ChildLockController** *(control)*
* **ChildLockState** *(entity)*
* **Rear Door Module Interface** *(boundary)*
* **Door Panel Interface** *(boundary)*

---

### 2.2.3 Preconditions (사전 조건)

* 차량 전원이 ON이며 시스템이 정상 동작 가능한 상태이다.
* 차일드락 시스템(ECLS)이 동작 중이다.
* 현재 차일드락 상태가 **ChildLockState**에 저장되어 있다.
* **Crash Detection System 또는 Airbag Control Unit**으로부터 비상 상황 신호를 수신할 수 있다.
* **Rear Door Module Interface 및 Door Panel Interface**가 정상 동작 중이다.

---

### 2.2.4 Trigger (트리거)

Crash Detection System 또는 Airbag Control Unit에서  
**충돌 감지 신호 또는 에어백 전개 신호가 발생한다.**

---

### 2.2.5 Main Flow (기본 흐름)

아래 단계 번호는 **시퀀스 다이어그램 메시지 흐름과 대응된다.**

1. **Crash Detection System / Airbag Control Unit → Crash Signal Interface**  
   `crashDetected()`

2. **Crash Signal Interface → ChildLockController**  
   `emergencyUnlockRequest()`

3. **ChildLockController → ChildLockState**  
   `getState()`

4. **ChildLockState → ChildLockController**  
   현재 차일드락 상태 반환

5. ChildLockController는 현재 차일드락 상태가 **ON임을 확인한다.**

6. **ChildLockController → ChildLockState**  
   `setState(OFF)`

7. **ChildLockState → ChildLockController**  
   상태 변경 완료 반환

8. **ChildLockController → Rear Door Module Interface**  
   `applyChildLockState(OFF)`

9. **Rear Door Module Interface → ChildLockController**  
   상태 반영 완료 반환

10. ChildLockController는 **UC-3 차일드락 상태 표시 제공**을 참조하여  
    도어 패널 LED에 **해제 상태 표시**를 요청한다.

11. ChildLockController는 **UC-4 시스템 개입 상황 알림 제공**을 참조하여  
    **비상 상황에 의해 차일드락이 자동 해제되었음을 Cluster / HMI System에 표시**하도록 요청한다.

---

### 2.2.6 Alternative Scenario

#### Alternative Scenario 1 — 차일드락이 이미 OFF 상태인 경우

Step 4에서 현재 차일드락 상태가 **OFF인 경우** 다음 흐름으로 진행된다.

A1-1. ChildLockController는 차일드락이 **이미 해제 상태임을 확인한다.**

A1-2. ChildLockController는 **추가 상태 변경을 수행하지 않는다.**

A1-3. UC-2 수행을 종료한다.

---

### 2.2.7 Postconditions (사후 조건)

* 차일드락이 **ON 상태였던 경우 OFF 상태로 자동 변경된다.**
* 변경된 차일드락 상태가 **Rear Door Module에 반영된다.**
* 도어 패널 LED는 **차일드락 해제 상태와 일치하도록 표시된다.**
* 비상 상황에 의해 자동 해제되었음이 **Cluster / HMI System에 표시된다.**
* 차일드락이 이미 **OFF 상태였던 경우 추가 상태 변경 없이 기존 상태가 유지된다.**

---

## 2.3 UC-3. 차일드락 상태 표시 제공

<img width="511" height="440" alt="SQ3" src="https://github.com/user-attachments/assets/a996db81-0fa8-4273-b02b-1efb9d1f3cc7" />
<img width="779" height="614" alt="SQ3E1" src="https://github.com/user-attachments/assets/8e087e59-2a8a-4f48-9181-6938c78e3a79" />

### 2.3.1 개요

ChildLockController는 현재 차일드락 상태를 확인한 뒤  
해당 상태에 대응되는 **LED 제어 명령을 Door Panel Interface에 전달한다.**

Door Panel Interface는 차일드락이 **ON 상태이면 LED를 점등**하고  
**OFF 상태이면 LED를 소등**하여 운전자가 현재 차일드락 상태를 확인할 수 있도록 한다.

---

### 2.3.2 참여 요소

#### Actors
* **Driver**

#### System Components
* **ChildLockController** *(control)*
* **ChildLockState** *(entity)*
* **Door Panel Interface** *(boundary)*

---

### 2.3.3 Preconditions (사전 조건)

* 차량 전원이 ON이며 시스템이 정상 동작 가능한 상태이다.
* 현재 차일드락 상태가 **ChildLockState**에 저장되어 있다.
* **Door Panel Interface**가 정상 동작 중이다.

---

### 2.3.4 Trigger (트리거)

* **UC-1 또는 UC-2 수행 과정에서 차일드락 상태 표시가 요청된다.**

---

### 2.3.5 Main Flow (기본 흐름)

아래 단계 번호는 **시퀀스 다이어그램 메시지 흐름과 대응된다.**

1. **ChildLockController → ChildLockState**  
   `getState()`

2. **ChildLockState → ChildLockController**  
   현재 차일드락 상태 `childLockState` 반환

3. ChildLockController는 현재 차일드락 상태가 **ON임을 확인한다.**

4. **ChildLockController → Door Panel Interface**  
   `turnOnLED()`

5. **Door Panel Interface → ChildLockController**  
   `LEDOn` (LED 점등 완료)

6. Door Panel Interface는 **도어 패널 LED를 점등하여 운전자가 차일드락 ON 상태를 확인할 수 있도록 한다.**

---

### 2.3.6 Alternative Scenario

#### Alternative Scenario 1 — 차일드락 OFF 상태

Step 2에서 현재 차일드락 상태가 **OFF인 경우** 다음 흐름으로 진행된다.

A1-1. ChildLockController는 현재 차일드락 상태가 **OFF임을 확인한다.**

A1-2. **ChildLockController → Door Panel Interface**  
`turnOffLED()`

A1-3. **Door Panel Interface → ChildLockController**  
`LEDOff` (LED 소등 완료)

A1-4. Door Panel Interface는 **도어 패널 LED를 소등하여 운전자가 차일드락 OFF 상태를 확인할 수 있도록 한다.**

---

### 2.3.7 Exception Scenario

#### E1 — Door Panel LED 표시 실패

Door Panel Interface가 **LED 표시 제어 명령을 정상적으로 수행하지 못한 경우** 다음 흐름으로 진행된다.

E1-1. **ChildLockController → ChildLockState**  
`getState()`

E1-2. **ChildLockState → ChildLockController**  
현재 차일드락 상태 `childLockState` 반환

E1-3. **ChildLockController → Door Panel Interface**  
`turnOnLED()` 또는 `turnOffLED()` 명령 전달

E1-4. 다음 중 하나가 발생한다.

* Door Panel Interface가 **표시 실패 응답 `displayFailed`**을 반환한다.
* Door Panel Interface로부터 **응답이 수신되지 않아 timeout이 발생한다.**

E1-5. **ChildLockController → Cluster / HMI System**  
UC-4 시스템 개입 상황 알림 제공  
(내용: Door Panel 표시 오류, 현재 차일드락 상태 표시, 운전자 확인 요청)

E1-6. **ChildLockController → Diagnostic Log**  
`writeDisplayFailureLog()`  
LED 표시 실패 상황을 **진단 로그에 기록한다.**

---

### 2.3.8 Postconditions (사후 조건)

* 현재 차일드락 상태에 대응되는 **LED 제어 명령이 Door Panel Interface에 전달된다.**
* Door Panel LED가 정상 동작하는 경우 **운전자는 차일드락 상태를 확인할 수 있다.**
* 표시 실패가 발생한 경우 **시스템은 클러스터에 오류 정보를 표시하고 진단 로그를 기록한다.**

---

## 2.4 UC-4. 시스템 개입 상황 알림 제공

<img width="574" height="455" alt="SQ4" src="https://github.com/user-attachments/assets/0855f2b3-c4ef-427d-9ee5-8031970e8a8b" />
<img width="621" height="445" alt="SQ4E1" src="https://github.com/user-attachments/assets/29ec03a6-8f7f-495e-9efc-3f570810c262" />

### 2.4.1 개요

ChildLockController는 차일드락 관련 **시스템 개입 상황 또는 시스템 오류가 발생하면**,  
해당 상황에 맞는 알림 메시지를 **Cluster / HMI Interface**에 전달한다.

Cluster / HMI Interface는 전달받은 메시지를 표시하여  
운전자가 **상태 변경 거부, 비상 자동 해제, 또는 시스템 오류 상황을 인지할 수 있도록 한다.**

---

### 2.4.2 참여 요소

#### Actors
* **Driver**

#### System Components
* **ChildLockController** *(control)*
* **Cluster / HMI Interface** *(boundary)*
* **Diagnostic Log** *(database, 예외 시나리오에서 사용)*

---

### 2.4.3 Preconditions (사전 조건)

* 차량 전원이 ON이며 시스템이 정상 동작 가능한 상태이다.
* **ChildLockController**와 **Cluster / HMI Interface**가 정상 동작 중이다.
* 차일드락 관련 시스템 개입 상황 또는 시스템 오류가 발생하였다.

---

### 2.4.4 Trigger (트리거)

* 차일드락 상태 변경 거부
* 비상 상황에 따른 자동 해제
* 차일드락 시스템 오류 발생

---

### 2.4.5 Main Flow (기본 흐름)

아래 단계 번호는 **시퀀스 다이어그램 메시지 흐름과 대응된다.**

1. ChildLockController는 **발생한 상황의 종류를 확인한다.**

2. 다음 세 가지 경우 중 하나로 진행된다.

#### 경우 1 — 상태 변경 거부

2-1. **ChildLockController → Cluster / HMI Interface**  
`displayWarning("Unlock denied")`

2-2. **Cluster / HMI Interface → ChildLockController**  
`warningDisplayed`  
경고 메시지 표시 완료를 반환한다.

2-3. Cluster / HMI Interface는 **상태 변경 거부 메시지를 표시하여 운전자가 해제 불가 상황을 인지할 수 있도록 한다.**

---

#### 경우 2 — 비상 자동 해제

2-4. **ChildLockController → Cluster / HMI Interface**  
`displayInfo("Child lock released automatically")`

2-5. **Cluster / HMI Interface → ChildLockController**  
`infoDisplayed`  
정보 메시지 표시 완료를 반환한다.

2-6. Cluster / HMI Interface는 **자동 해제 안내 메시지를 표시하여 운전자가 비상 자동 해제 상황을 인지할 수 있도록 한다.**

---

#### 경우 3 — 시스템 오류

2-7. **ChildLockController → Cluster / HMI Interface**  
`displayFault("Child lock fault")`

2-8. **Cluster / HMI Interface → ChildLockController**  
`faultDisplayed`  
고장 메시지 표시 완료를 반환한다.

2-9. Cluster / HMI Interface는 **차일드락 시스템 오류 메시지를 표시하여 운전자가 시스템 이상 상황을 인지할 수 있도록 한다.**

---

### 2.4.6 Alternative Scenario

#### Alternative Scenario 1 — 상태 변경 거부

시스템이 차일드락 해제 요청을 허용할 수 없는 경우 다음 흐름으로 진행된다.

A1-1. **ChildLockController → Cluster / HMI Interface**  
`displayWarning("Unlock denied")`

A1-2. **Cluster / HMI Interface → ChildLockController**  
`warningDisplayed`

A1-3. Cluster / HMI Interface는 **해제 불가 경고 메시지를 표시한다.**

---

#### Alternative Scenario 2 — 비상 자동 해제

비상 상황에 의해 차일드락이 자동으로 해제된 경우 다음 흐름으로 진행된다.

A2-1. **ChildLockController → Cluster / HMI Interface**  
`displayInfo("Child lock released automatically")`

A2-2. **Cluster / HMI Interface → ChildLockController**  
`infoDisplayed`

A2-3. Cluster / HMI Interface는 **자동 해제 안내 메시지를 표시한다.**

---

#### Alternative Scenario 3 — 시스템 오류

차일드락 시스템 오류가 발생한 경우 다음 흐름으로 진행된다.

A3-1. **ChildLockController → Cluster / HMI Interface**  
`displayFault("Child lock fault")`

A3-2. **Cluster / HMI Interface → ChildLockController**  
`faultDisplayed`

A3-3. Cluster / HMI Interface는 **차일드락 시스템 오류 메시지를 표시한다.**

---

### 2.4.7 Exception Scenario

#### E1 — Cluster / HMI 표시 실패

Cluster / HMI Interface가 **알림 메시지를 정상적으로 표시하지 못한 경우** 다음 흐름으로 진행된다.

E1-1. **ChildLockController → Cluster / HMI Interface**  
`displayInterventionMessage(message)`

E1-2. 다음 중 하나가 발생한다.

* **Cluster / HMI Interface → ChildLockController**  
  `displayFailed`  
  표시 실패 응답 반환

* 또는 ChildLockController가 응답을 수신하지 못하여  
  `timeoutDetected()` 수행

E1-3. ChildLockController는 **차일드락 제어 기능을 정상적으로 유지한다.**

E1-4. **ChildLockController → Diagnostic Log**  
`writeDisplayFailureLog()`  
표시 실패 상황을 **진단 로그에 기록한다.**

---

### 2.4.8 Postconditions (사후 조건)

* 발생한 시스템 개입 상황 또는 오류에 대응되는 메시지가 **Cluster / HMI Interface에 표시된다.**
* 운전자는 클러스터/HMI를 통해 **상태 변경 거부, 비상 자동 해제, 또는 시스템 오류 상황을 인지할 수 있다.**
* 표시 실패가 발생한 경우 **차일드락 제어 기능은 정상적으로 유지되며**, 해당 상황이 **진단 로그에 기록된다.**

---

## 2.5 UC-5. 차일드락 해제 조건 검증

<img width="616" height="469" alt="SQ5" src="https://github.com/user-attachments/assets/58e6485f-94d8-4071-8950-f5bae8043e61" />
<img width="616" height="567" alt="SQ5E1" src="https://github.com/user-attachments/assets/3933e030-4416-4496-ad9d-350ced83126c" />
<img width="505" height="508" alt="SQ5E2" src="https://github.com/user-attachments/assets/2c08ac9f-b828-4676-8e45-be062ec47648" />

### 2.5.1 개요

ChildLockController가 차일드락 해제 요청을 처리하는 과정에서  
**ChildLockValidator에 해제 가능 여부 검증을 요청한다.**

ChildLockValidator는 **차량 주행 속도와 후측방 위험 감지 상태를 확인한 뒤**,  
설정된 안전 조건을 만족하는 경우 **해제 가능 결과를 반환**한다.

조건을 만족하지 않거나 필요한 정보를 정상적으로 수신하지 못한 경우  
**fail-safe 정책에 따라 차일드락 해제를 불가로 판단하여 결과를 반환한다.**

---

### 2.5.2 참여 요소

#### Actors
* **Vehicle State System**
* **RCTA System**

#### System Components
* **ChildLockController** *(control)*
* **ChildLockValidator** *(control)*

---

### 2.5.3 Preconditions (사전 조건)

* 차량 전원이 ON이며 시스템이 정상 동작 가능한 상태이다.
* **ChildLockController**가 차일드락 해제 요청을 처리 중이다.
* **ChildLockValidator**가 차량 상태 검증을 수행할 수 있는 상태이다.
* **Vehicle State System**으로부터 차량 주행 속도 정보를 수신할 수 있다.
* **RCTA System**으로부터 후측방 위험 감지 상태 정보를 수신할 수 있다.

---

### 2.5.4 Trigger (트리거)

* ChildLockController가 차일드락 해제 요청을 처리하는 과정에서  
  **해제 조건 검증이 필요하다고 판단한다.**

---

### 2.5.5 Main Flow (기본 흐름)

아래 단계 번호는 **시퀀스 다이어그램 메시지 흐름과 대응된다.**

1. **ChildLockController → ChildLockValidator**  
   `validateUnlock()` 요청 전달

2. **ChildLockValidator → Vehicle State System**  
   `requestVehicleSpeed()`를 통해 차량 주행 속도 정보 요청

3. **Vehicle State System → ChildLockValidator**  
   현재 차량 속도 `vehicleSpeed` 반환

4. **ChildLockValidator → RCTA System**  
   `requestRearSideRisk()`를 통해 후측방 위험 감지 상태 요청

5. **RCTA System → ChildLockValidator**  
   후측방 위험 감지 상태 `rearSideRisk` 반환

6. ChildLockValidator는 반환된 **차량 속도와 후측방 위험 감지 상태를 기반으로  
   차일드락 해제 가능 여부를 판단한다.**

---

### 2.5.6 Alternative Scenario

#### Alternative Scenario 1 — 해제 가능

Step 6에서 다음 조건이 **모두 만족되는 경우 해제 가능으로 판단한다.**

* 차량 속도 ≤ **3 km/h**
* 후측방 위험 감지 상태 = **FALSE**

A1-1. **ChildLockValidator → ChildLockController**  
`unlockAllowed` 결과 반환

---

#### Alternative Scenario 2 — 해제 불가

Step 6에서 다음 조건 중 **하나라도 만족하는 경우 해제 불가로 판단한다.**

* 차량 속도 > **3 km/h**
* 후측방 위험 감지 상태 = **TRUE**

A2-1. **ChildLockValidator → ChildLockController**  
`unlockDenied` 결과 반환

---

### 2.5.7 Exception Scenario

#### E1 — RCTA 상태 정보 수신 불가

RCTA System으로부터 **후측방 위험 감지 상태를 정상적으로 수신하지 못한 경우**  
다음 흐름으로 진행된다.

E1-1. **ChildLockController → ChildLockValidator**  
`validateUnlock()` 요청 전달

E1-2. **ChildLockValidator → Vehicle State System**  
`requestVehicleSpeed()` 요청

E1-3. **Vehicle State System → ChildLockValidator**  
현재 차량 속도 `vehicleSpeed` 반환

E1-4. **ChildLockValidator → RCTA System**  
`requestRearSideRisk()` 요청

E1-5. 다음 중 하나 발생

* **RCTA System → ChildLockValidator**  
  `communicationError` 반환

* 또는 ChildLockValidator가 응답을 수신하지 못하여  
  `timeoutDetected()` 수행

E1-6. ChildLockValidator는 **fail-safe 정책 적용**

`applyFailSafe()`

E1-7. ChildLockValidator는 차일드락을 해제하지 않고  
현재 잠금 상태를 유지한다.

`keepChildLockON()`

E1-8. **ChildLockValidator → ChildLockController**  
`unlockDenied` 결과 반환

---

#### E2 — 차량 상태 정보 수신 불가

Vehicle State System으로부터 **차량 주행 속도 정보를 정상적으로 수신하지 못한 경우**  
다음 흐름으로 진행된다.

E2-1. **ChildLockController → ChildLockValidator**  
`validateUnlock()` 요청 전달

E2-2. **ChildLockValidator → Vehicle State System**  
`requestVehicleSpeed()` 요청

E2-3. 다음 중 하나 발생

* **Vehicle State System → ChildLockValidator**  
  `communicationError` 반환

* 또는 ChildLockValidator가 응답을 수신하지 못하여  
  `timeoutDetected()` 수행

E2-4. ChildLockValidator는 **fail-safe 정책 적용**

`applyFailSafe()`

E2-5. ChildLockValidator는 차일드락을 해제하지 않고  
현재 잠금 상태를 유지한다.

`keepChildLockON()`

E2-6. **ChildLockValidator → ChildLockController**  
`unlockDenied` 결과 반환

---

### 2.5.8 Postconditions (사후 조건)

* 차일드락 해제 가능 여부(`unlockAllowed` 또는 `unlockDenied`)가  
  **ChildLockController에 반환된다.**

* ChildLockController는 반환된 결과를 기반으로  
  **차일드락 상태 변경 여부를 결정한다.**

* 해제 가능인 경우 **차일드락 상태 변경(OFF)** 이 수행될 수 있다.

* 해제 불가인 경우 **차일드락 상태는 유지된다.**

* 입력 정보 수신 불가 상황에서는 **fail-safe 정책에 따라 차일드락 해제가 불가로 판단된다.**

---

# 3. State Diagram

<img width="1229" height="766" alt="state" src="https://github.com/user-attachments/assets/ac3eb538-afa1-43fd-8dce-a1def724a954" />

---

## 3.1 State Diagram (차일드락 시스템 상태) 설명

이 그림은 전자식 차일드락 시스템(ECLS)을 **상태 관점(State-based view)** 에서 표현한 다이어그램이다.  
즉, 시스템이 현재 어떤 차일드락 상태에 있으며, 어떤 이벤트와 조건에 의해 다음 상태로 전이되는지를 보여준다.

본 상태 다이어그램에서 시스템의 주요 상태는 다음과 같다.

| 상태 | 설명 |
|---|---|
| 차일드락 해제 (OFF) | 차일드락이 해제된 기본 상태로, 후석 내부 손잡이를 통한 개방이 허용될 수 있는 상태 |
| 차일드락 설정 (ON) | 차일드락이 설정된 상태로, 후석 내부 손잡이를 통한 개방이 제한되는 상태 |
| 해제 조건 검증 | 운전자가 차일드락 OFF를 요청한 경우, 차량 속도와 후측방 위험 여부를 확인하여 해제 가능 여부를 판단하는 중간 상태 |
| 비상 자동 해제 | 충돌 감지 또는 에어백 전개와 같은 비상 상황에서 차일드락을 자동 해제하기 위한 상태 |

초기 상태에서는 시스템이 **차일드락 해제(OFF)** 상태로 진입한다.  
운전자가 버튼을 눌러 차일드락 ON을 요청하면 시스템은 **차일드락 설정(ON)** 상태로 전이한다.

차일드락이 ON 상태인 경우, 운전자가 차일드락 OFF를 요청하면 시스템은 바로 OFF로 전환하지 않고  
먼저 **해제 조건 검증** 상태로 이동한다.  
이 상태에서 차량 주행 속도와 후측방 위험 감지 상태를 확인한 뒤 다음과 같이 전이한다.

- **해제 조건 만족**  
  - 차량 속도 ≤ 3 km/h  
  - 후측방 위험 없음  
  → 차일드락 해제(OFF) 상태로 전이

- **해제 조건 불만족**  
  - 차량 속도 > 3 km/h  
  - 또는 후측방 위험 감지  
  → 차일드락 설정(ON) 상태를 유지

또한 차일드락이 ON 상태인 동안 충돌 감지 또는 에어백 전개 신호와 같은 **비상 상황**이 발생하면  
시스템은 **비상 자동 해제** 상태로 전이한다.  
이후 자동 해제를 수행하여 차일드락을 OFF로 변경하고, 최종적으로 **차일드락 해제(OFF)** 상태로 복귀한다.

이와 같이 State Diagram은 전자식 차일드락 시스템이  
**운전자 입력, 안전 조건 검증, 비상 상황 처리**에 따라 어떻게 상태를 전이하는지를 보여준다.  
특히 UC-1(차일드락 상태 변경), UC-2(비상 상황 자동 해제), UC-5(차일드락 해제 조건 검증)의 동작 흐름을  
상태 전이 관점에서 통합적으로 표현한다.
