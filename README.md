# 부기증권 (BNK 금융DT 아카데미 2차 프로젝트)

종목 순위, 실시간 호가, 매수·매도, 보유 ETF 조회를 담은 Flutter 증권 앱입니다. 1차 프로젝트로 만든 퇴직연금·증권 웹 플랫폼의 Spring Boot 서버를 앱에서도 쓸 수 있게 넓혔습니다.

- 기간: 2025.12.11 ~ 2026.01.05
- 인원: 5명
- 원본 저장소: [JinIleSon/BNK-The-Second-Main-Project](https://github.com/JinIleSon/BNK-The-Second-Main-Project)

> 이 저장소는 팀 저장소를 포크한 것입니다. 아래 "맡은 기능"은 강민철이 작업한 부분입니다.

## 화면

| 종목 순위 | 실시간 호가 | 내 종목보기 |
|:---:|:---:|:---:|
| <img src="docs/images/discovery.jpg" width="230" alt="종목 순위 화면"> | <img src="docs/images/hoga.jpg" width="230" alt="실시간 호가 화면"> | <img src="docs/images/home.jpg" width="230" alt="보유 ETF 화면"> |

프로젝트 코드를 예시 데이터로 실행해 캡처했습니다. 표시된 시세는 실제 값이 아닙니다.

## 맡은 기능

팀원이 만든 화면을 서버의 실제 데이터와 연결했습니다.

| 기능 | 한 일 | 주요 코드 |
|---|---|---|
| 로그인·마이페이지 | 로그인, 세션 연장, 아이디·비밀번호 찾기, 마이페이지 API를 서버에 추가하고 앱에서 호출하는 코드 작성 | [UsersApiController](BNKFirst/src/main/java/kr/co/bnkfirst/controller/UsersApiController.java), [MypageApiController](BNKFirst/src/main/java/kr/co/bnkfirst/controller/MypageApiController.java), [member_api.dart](bnkproject/lib/api/member_api.dart), [mypage_api.dart](bnkproject/lib/api/mypage_api.dart) |
| 종목 순위 | 순위 API를 연결하고 1.5초마다 자동 갱신 | [StockApiController](BNKFirst/src/main/java/kr/co/bnkfirst/controller/StockApiController.java), [stock_rank_api.dart](bnkproject/lib/api/stock_rank_api.dart), [discovery_page.dart](bnkproject/lib/screens/discovery/discovery_page.dart) |
| 실시간 호가 | WebSocket으로 받은 값을 10단계 호가와 현재가로 표시 | [hoga_ws_api.dart](bnkproject/lib/api/hoga_ws_api.dart), [order_book.dart](bnkproject/lib/models/order_book.dart) |
| 매수·매도 | 주문 화면에 매수·매도 API 연결 | [stock_buy_page.dart](bnkproject/lib/screens/stock_detail/stock_buy_page.dart), [stock_sell_page.dart](bnkproject/lib/screens/stock_detail/stock_sell_page.dart) |
| 보유 ETF | 보유 목록을 불러와 평가금액과 수익률 계산 | [home_tab.dart](bnkproject/lib/screens/home/home_tab.dart) |

### 신경 쓴 점

- **겹치는 요청 막기**: 순위를 1.5초마다 새로 받되, 앞선 요청이 끝나지 않았으면 이번 차례는 건너뜁니다. 화면을 나가면 반복도 멈춥니다.
- **따로 오는 메시지 합치기**: 호가와 현재가 정보는 서로 다른 메시지(`0D`, `0A`)로 들어옵니다. 마지막 값을 각각 보관했다가 하나로 합쳐 화면에 보냅니다.
- **중복 주문 막기**: 주문을 처리하는 동안 버튼을 막고, 실패하면 이유를 보여 줍니다.
- **빈 화면 없애기**: 보유 ETF는 로그인 전, 불러오는 중, 실패, 보유 없음 상태를 나눠 보여 줍니다.

## 팀 전체 기능

위 기능 외에 회원가입과 얼굴 인증, 커뮤니티, 은퇴 여행 목표 설계, STO, 지도 기반 일일 미션, 미니 게임, 알림이 있습니다.

## 구조

```mermaid
flowchart LR
    A[증권사 시세 API] --> B[Spring Boot 서버]
    D[(Oracle)] <--> B
    B -- "REST API" --> C[Flutter 앱]
    B -- "WebSocket /ws/hoga" --> C
```

| 폴더 | 내용 |
|---|---|
| `bnkproject/` | Flutter 앱 |
| `BNKFirst/` | Spring Boot 서버 |
| `game_template/` | Flutter 게임 템플릿 |

## 기술 스택

- **앱**: Flutter, Dart, http, web_socket_channel, provider
- **서버**: Java 17, Spring Boot 3.5, MyBatis, JPA, WebSocket
- **DB**: Oracle

## 실행 방법

### 1. 서버

Java 17과 Oracle이 필요합니다. DB 접속 정보는 `BNKFirst/src/main/resources/application.yml`의 `local` 항목을 자신의 환경에 맞게 고칩니다. 테이블 생성 SQL은 저장소에 들어 있지 않습니다.

아래 값은 환경 변수로 넣습니다. 외부 API 키는 각 서비스에서 직접 발급받아야 합니다.

| 용도 | 환경 변수 |
|---|---|
| 로그인 토큰 | `JWT_ISSUER`, `JWT_SECRET` |
| 시세 | `KIWOOM_APPKEY`, `KIWOOM_SECRET`, `DBSEC_API_KEY`, `DBSEC_API_SECRET` |
| 환율·금융 API | `KOREAEXIM_API_KEY`, `KFTC_API_KEY` |
| 메일·문자 인증 | `MAIL_USERNAME`, `MAIL_PASSWORD`, `SOLAPI_API_KEY`, `SOLAPI_API_SECRET`, `SOLAPI_NUMBER` |

```bash
cd BNKFirst
./gradlew bootRun
```

서버 주소는 `http://localhost:8080/BNK`입니다.

### 2. 앱

Dart 3.9.2 이상이 포함된 Flutter가 필요합니다. 서버를 먼저 켜고 Android 에뮬레이터에서 실행합니다.

```bash
cd bnkproject
flutter pub get
flutter run
```

서버 주소가 에뮬레이터용(`10.0.2.2:8080`)으로 코드에 적혀 있습니다. 실제 휴대폰에서 실행하려면 `bnkproject/lib`에서 이 주소를 찾아 PC의 주소로 바꿔야 합니다.

## 한계와 개선할 점

- 교육 과정 프로젝트로 스토어에는 출시하지 않았습니다.
- 주문 화면의 사용자와 계좌는 시연용 고정값입니다. 로그인한 사용자의 계좌와 연결해야 합니다.
- 서버 주소가 여러 파일에 흩어져 있어 한곳에서 관리하도록 바꿔야 합니다.
- 호가 연결이 끊겼을 때 자동으로 다시 연결하는 기능이 없습니다.
