# R5 | CAM2 불량 다이 자동 마킹

고정 카메라 영상의 원판 기준 마크로 자세를 계산하고, 대상 다이의 좌표를 플로터 G54 좌표로 변환합니다. 펜이 그린 자국은 마킹 전후 이미지의 차이를 사용해 검증합니다.

| 모듈 | 역할 |
| --- | --- |
| [`cam2/align_test.py`](cam2/align_test.py) | PySide6 기반 CAM2 모니터, 좌표 보정과 마킹 조작 화면 |
| [`cam2/engine.py`](cam2/engine.py) · [`cam2/aligned_mark.py`](cam2/aligned_mark.py) | 좌표와 작업 범위 확인, 마킹 실행과 결과 검증 |
| [`cam2/r1_link.py`](cam2/r1_link.py) · [`cam2/software_stop.py`](cam2/software_stop.py) | MQTT 레시피·정지 확인·마킹 요청 처리와 소프트웨어 정지 |
| [`r5/geometry.py`](r5/geometry.py) · [`r5/vision.py`](r5/vision.py) | 기준점 인식, 좌표 변환, 마킹 전후 자국 판정 |
| [`r5/plotter.py`](r5/plotter.py) | 가상 플로터와 FluidNC 시리얼 연결 |
| [`tests/`](tests/) · [`samples/`](samples/) | 동작 테스트와 웨이퍼 모형 샘플 |
| [`simulator/index.html`](simulator/index.html) | 브라우저에서 확인할 수 있는 3D 배치 시뮬레이터 |

## 실행과 확인

[가상 시험](../README.md#가상-시험)에서 환경을 준비한 뒤 `marking/` 폴더에서 CAM2 앱을 실행합니다. 합성 영상과 가상 플로터를 사용하는 모드로 화면을 살펴볼 수 있습니다.

```powershell
.\.venv\Scripts\python.exe cam2\align_test.py
```

실제 장비를 연결할 때는 카메라, 플로터 원점, 펜 높이, G54 작업 좌표를 현장에서 확인하고 해당 장비의 보정 프로필을 준비합니다. [팀 원본의 CAM2 자동 마킹 사용법](https://github.com/smlee11-hash/Moble-Final-Team-Project/blob/1eb43ea5b7023cb9400539a74d31a35dc779a819/marking/docs/CAM2_자동마킹_사용법.md)
