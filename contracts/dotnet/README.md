# C# 공유 프로젝트

> 상태: 기준 · 담당: R1 우지훈 · 최종 수정: 2026-11-17

R1 라인 컨트롤러와 WPF가 함께 쓸 .NET 8 클래스 라이브러리입니다. [LineContracts.csproj](LineContracts.csproj)를 프로젝트 참조로 추가합니다.

- [LineMessages.cs](LineMessages.cs)에는 운전 요청·응답, 이전 요청 결과 조회, 운전 상태, 설비 상태, 프로그램 연결 상태, 활성 알람과 이벤트의 MQTT 타입이 있습니다.
- [LineMessageJson.cs](LineMessageJson.cs)에는 JSON 직렬화 옵션이 있습니다.
- 토픽과 실제 JSON 본문은 [메시지 규격과 예제](../messages/README.md)에서 확인합니다.

참고: [7단계 신호표 v0.3](https://github.com/smlee11-hash/Moble-Final-Team-Project/blob/1eb43ea5b7023cb9400539a74d31a35dc779a819/docs/7%EB%8B%A8%EA%B3%84_%EC%8B%A0%ED%98%B8%ED%91%9C_v0.3.md), [WPF 데이터 목록 v0.2](https://github.com/smlee11-hash/Moble-Final-Team-Project/blob/1eb43ea5b7023cb9400539a74d31a35dc779a819/wpf_hmi/docs/WPF_%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%AA%A9%EB%A1%9D_v0.2.md).
