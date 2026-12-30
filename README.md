# VisionOfVision Navigation

시각장애인 AI 비서 앱의 기획에 참여하고 **React Native 보행 길찾기**와 **Flask·MySQL 즐겨찾기 API**를 맡았습니다. 사용자가 목적지를 말하면 보행 경로를 안내하고, 도착하면 해당 장소를 즐겨찾기로 등록할 수 있도록 화면을 연결했습니다.

2025.04–2025.10 · 5인 팀 · 한이음 드림업 중간 우수 프로젝트 선정

[기능 시연](https://gwakry.github.io/#visionofvision) · [길찾기 구현과 데이터 구조](docs/navigation-implementation.md) · [즐겨찾기 API 변경 내역](docs/favorites-api-improvements.md)

<p align="center">
  <img src="./docs/images/navigation-search.png" alt="목적지 음성 검색" width="30%">
  <img src="./docs/images/navigation-route-map.png" alt="보행자 경로 지도" width="30%">
  <img src="./docs/images/navigation-guidance.png" alt="보행 중 길안내" width="30%">
</p>

## 사용자가 말하지 않았는데 검색이 시작된 이유

목적지 입력 버튼을 누르고 기다리기만 해도 검색이 시작됐습니다. 기기에서 녹음 시작과 인식 결과 로그를 대조하니 **앱이 방금 읽어 준 안내 문장**이 검색어로 들어왔습니다.

[음성 입력 처리](frontend/screens/navigation/NavigationScreen.js#L71-L116)에서 안내 음성(TTS)을 호출한 시점부터 1.2초 뒤에 음성 인식(STT)을 활성화하고, 그 전에 도착한 인식 결과는 무시했습니다. 사용한 기기에서 침묵하면 검색이 시작되지 않고, 청취가 시작된 뒤 장소를 말하면 검색되는 것을 확인했습니다.

**1.2초는 고정된 지연 시간입니다.** 안내가 끝나는 시점을 확인하지 않기 때문에 기기에 따라 안내와 음성 입력이 다시 겹칠 수 있습니다.

## 보행 안내와 즐겨찾기

- [경로 재탐색](frontend/hooks/navigation/useNavigationGuide.js#L124-L156)에서는 같은 안내 지점까지의 거리가 직전보다 30m 넘게 늘면 현재 GPS 위치에서 TMAP에 경로를 다시 요청합니다. [YOLO 감지 결과](frontend/screens/navigation/YoloDanger.js)는 음성과 진동으로 전달했습니다.
- [도착 화면](frontend/screens/navigation/GuideScreen.js#L46-L106)에서 기기별 즐겨찾기 목록과 목적지 주소를 비교합니다. ‘예’를 누르면 **주소와 좌표를 등록 화면에 전달**합니다. 이 단계에서 자동으로 저장되지는 않습니다.
- [즐겨찾기 API](backend/favorites/favorites.py#L104-L157)는 `device_id`로 목록을 구분하고 수정·삭제할 때 `favorite_id`도 확인합니다. 기기 ID로 사용자를 인증하지는 않습니다.

**등록 안내의 한계**

목록을 불러오지 못한 경우와 일치하는 주소가 없는 경우 모두 `false`를 반환합니다. 이미 저장된 장소에도 등록 안내가 다시 뜰 수 있습니다. 공개 코드에는 실제 DB의 고유 키 정의가 없어 동일 주소 중복 저장 방지 여부는 확인할 수 없습니다.

## 공개 코드와 검증 범위

팀 프로젝트에서 맡은 코드만 발췌했습니다. 일부 공통 모듈과 앱 진입점이 빠져 있어 전체 앱을 단독 실행할 수 없습니다. DB 설정은 AWS SSM Parameter Store에서 읽으며, [공개 워크플로](.github/workflows/deploy.yml)는 수동으로 EC2 소스만 갱신합니다.

2026년 10월에 POST·PUT 응답을 요청 기기의 목록으로 제한하고 [쓰기 실패 시 롤백과 자원 정리](backend/favorites/favorites.py#L49-L67)를 보완했습니다. 당시 [API 테스트](tests/test_favorites.py)는 AWS와 DB를 모의 객체로 대체했습니다. 실제 MySQL·모바일 앱·EC2를 연결한 통합 검증은 진행하지 않았습니다.
