# MiniFab | 웨이퍼 모형 자동 검사·분류 라인

**실시간 영상 분석으로 웨이퍼 모형의 불량을 찾고, 로봇으로 분류한 뒤 불량 다이에 자동으로 표시하는 최종 팀 프로젝트입니다.** 정상 원판은 팔레트에 적재해 AGV로 반출하고, 불량 원판은 보조 벨트에서 마킹한 뒤 별도로 수거합니다. 모블교육센터 융합 3기 2팀이 제작한 프로토타입입니다.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square)
![OpenCV](https://img.shields.io/badge/Vision-OpenCV-5C3EE8?style=flat-square)
![PySide6](https://img.shields.io/badge/GUI-PySide6-41CD52?style=flat-square)
![MQTT](https://img.shields.io/badge/Integration-MQTT-660066?style=flat-square)

[조영준의 구현 기여](#조영준의-구현-기여) · [하드웨어 구조](#하드웨어-구조) · [시연](#시연) · [가상 시험](#가상-시험)

## 조영준의 구현 기여

**R5 마킹 공정을 담당했습니다.** 마킹 카메라(CAM2)와 XY 플로터를 연동하고, 영상 속 불량 다이의 위치를 장비 작업 좌표로 변환해 펜으로 원을 그렸습니다. 마킹을 마치면 다시 촬영해 새 자국이 목표 다이에 남았는지 확인하도록 구현했습니다.

| 구현 영역 | 담당 내용 |
| --- | --- |
| CAM2·플로터 연동 | 보조 벨트에 도착한 원판을 CAM2로 촬영하고, 원판이 멈춘 것을 확인한 뒤 USB 시리얼로 XY 플로터에 명령을 보냈습니다. 펜의 하강·상승과 대기 위치 복귀를 제어했습니다. |
| 좌표 보정 | 기준 마크 3개로 원판의 위치와 방향을 구했습니다. 보정점 P1~P4와 중앙 확인점을 사용해 영상의 픽셀 좌표를 플로터의 G54 작업 좌표(mm)로 변환했습니다. 예정 원이 대상 다이나 보정 영역을 벗어나는 경우에는 이동 전에 중단했습니다. |
| 불량 다이 자동 마킹 | 라인 컨트롤러에서 MQTT로 레시피와 마킹 요청을 받고, 요청된 다이 위치에 지름 1.5 mm의 원을 그렸습니다. CAM2 단독 모드에서는 카메라 영상에서 불량을 찾고 마킹 목표를 계산합니다. |
| 마킹 결과 검증 | 펜이 복귀한 뒤 원판을 재촬영하고 새 원형 자국을 예정 위치와 비교했습니다. 결과를 라인 컨트롤러에 전달하고 예정 위치 이미지와 마킹 후 사진을 저장했습니다. |

### 마킹 장비와 좌표 보정

| 보조 벨트 위 고정부·플로터 · 발표 35쪽 | CAM2 좌표 보정 · 발표 36쪽 |
| :---: | :---: |
| <img src="docs/images/marking-station-camera.png" width="425" alt="보조 벨트 위 원판, 양쪽 서보 고정부, 펜을 장착한 플로터"> | <img src="docs/images/marking-coordinate-calibration.png" width="425" alt="CAM2 영상에서 보정점과 다이 좌표를 표시한 화면"> |

36쪽의 실행 화면에서는 보정점과 다이 좌표가 표시된 카메라 영상 영역을 발췌했습니다.

### D3 불량 다이 마킹 전후 · 발표 37쪽

| 예정 위치 | 마킹 후 실제 자국 |
| :---: | :---: |
| <img src="docs/images/marking-d3-plan.png" width="237" alt="D3 다이 위에 초록색으로 표시된 마킹 예정 위치"> | <img src="docs/images/marking-d3-result.png" width="237" alt="같은 D3 다이에 남은 빨간색 원형 펜 자국"> |

[CAM2 실행 코드](marking/cam2/align_test.py) · [좌표 보정](marking/r5/geometry.py) · [플로터 제어](marking/r5/plotter.py) · [자국 검증](marking/r5/vision.py) · [MQTT 연동](marking/cam2/r1_link.py)

## 하드웨어 구조

### 원판 공급·CAM1 검사 · 발표 17쪽

![원판 공급기에서 주 컨베이어를 거쳐 CAM1 차광 검사 구간으로 이동하는 구조](docs/images/hardware-feed-and-cam1.png)

### CAM3 위치 확인·로봇 분류 · 발표 18쪽

![CAM3 확인 후 로봇이 정상 원판을 팔레트에 적재하고 불량 원판을 보조 벨트로 옮기는 구조](docs/images/hardware-robot-and-sorting.png)

### 마킹·수거 구간 · 발표 19쪽

![ESP32, NEMA17 스텝 모터, 드라이버, 카메라 거치대, 리니어 레일, 컨베이어와 수납 트레이가 표기된 장비 구성도](docs/images/hardware-marking-station.png)

| 공정 | 사용 장비와 역할 |
| --- | --- |
| 공급·검사 | 공급기가 원판을 한 장씩 밀어냅니다. 주 컨베이어가 원판을 옮기는 동안 차광 구간의 CAM1이 원판 번호와 회로 패턴을 촬영합니다. |
| 위치 확인·분류 | CAM3가 원판의 위치와 방향을 측정합니다. 분류 로봇이 정상 원판은 팔레트에, 불량 원판은 보조 벨트에 놓습니다. |
| 원판 고정·마킹 | 보조 벨트가 정지하면 양쪽 서보가 원판을 고정합니다. 상단 CAM2가 좌표를 측정하고 NEMA17 스텝 모터와 리니어 레일을 사용하는 XY 플로터가 펜을 움직입니다. |
| 배출·반출 | 불량 원판은 별도 수거함에 모입니다. 정상 팔레트는 AGV가 반출합니다. |

## 시연

[![원판이 보조 벨트에서 멈추고 고정부가 닫히는 모습](demo/preview.gif)](demo/wafer-marking-demo.mp4)

팀 시연에서 **불량 원판 이송 → 고정 → CAM2 좌표 계산 → 펜 복귀와 배출** 구간을 발췌한 30초 영상입니다. [MP4 보기](demo/wafer-marking-demo.mp4)

## 시스템 흐름과 소스

```mermaid
flowchart LR
    Feed["원판 공급기 · 주 컨베이어"] --> Camera1["CAM1 · 불량 판정"]
    Camera1 --> Line["R1 라인 컨트롤러"]
    Line --> Sort["CAM3 · 분류 로봇"]
    Sort -->|OK| Pallet["정상 팔레트 · AGV"]
    Sort -->|NG| Aux["보조 벨트 정지 · 원판 고정"]
    Aux --> Mark["R5 · CAM2 좌표 계산"]
    Line <-->|"MQTT 마킹 요청 · 결과"| Mark
    Mark --> Plotter["XY 플로터 · 원형 마킹"]
    Plotter --> Verify["CAM2 · 자국 검증"]
    Verify --> Mark
    Verify --> Collect["불량 원판 수거"]
    Line --- Monitor["WPF 운영 화면 · MES"]
```

| 소스 | 내용 |
| --- | --- |
| [`marking/`](marking/) | 조영준이 담당한 R5 CAM2 앱, 마킹·검증 로직, 테스트와 시뮬레이터 |
| [`contracts/`](contracts/) | 라인 컨트롤러와 장비 간 공용 메시지와 예시 |
| [팀 프로젝트 전체 소스](https://github.com/smlee11-hash/Moble-Final-Team-Project) | 검사, 라인 컨트롤러, 펌웨어, 로봇, AGV, WPF, MES를 포함한 팀 구현 |

R5 코드는 [팀 저장소의 소스 스냅샷](https://github.com/smlee11-hash/Moble-Final-Team-Project/tree/1eb43ea5b7023cb9400539a74d31a35dc779a819/marking)을 바탕으로 정리했습니다.

## 가상 시험

Windows에서 Python 3.12를 준비하고 저장소 루트의 PowerShell에서 아래 명령을 실행합니다. 합성 영상과 가상 플로터를 사용해 좌표 계산과 마킹 결과 판정을 확인할 수 있습니다.

```powershell
Set-Location marking
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt "pytest>=8,<10"
.\.venv\Scripts\python.exe -m pytest tests
.\.venv\Scripts\python.exe cam2\align_test.py --self-test tmp/cam2-test
```

공개본에서 테스트 160개와 하위 테스트 21개를 통과했습니다. CAM2 가상 시험에서 좌표 보정, 원형 마킹, 펜 복귀, 자국 판정을 확인했습니다. 실물 운전은 위 팀 시연 영상에서 볼 수 있습니다.

[R5 실행 코드와 모듈 안내](marking/README.md) · [팀 원본의 장비 설정 및 현장 실행 절차](https://github.com/smlee11-hash/Moble-Final-Team-Project/blob/1eb43ea5b7023cb9400539a74d31a35dc779a819/marking/docs/CAM2_자동마킹_사용법.md)
