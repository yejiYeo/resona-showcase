<p align="right"><a href="README.md">English</a> | <b>한국어</b></p>

<p align="center">
  <img src="assets/app-icon.png" width="96" alt="Resona 앱 아이콘" />
</p>

<h1 align="center">Resona</h1>

<p align="center">
  <b>내 말을 듣고, 듣는 사람처럼 반응하는 3D 캐릭터</b>
</p>

<p align="center">
  <a href="https://hello-resona.vercel.app"><b>▶ 웹사이트</b></a> ·
  <a href="https://youtu.be/m4W5PU3zmM0"><b>소개 영상</b></a> ·
  <a href="https://github.com/yejiYeo/resona-showcase/blob/main/assets/guide-ko.mp4"><b>사용 가이드 영상</b></a>
</p>

<p align="center">
  <a href="https://github.com/yejiYeo/resona-showcase/blob/main/assets/guide-ko.mp4"><img src="assets/guide-ko.png" width="560" alt="Resona 사용 가이드 영상 보기" /></a>
</p>

---

## 한눈에 보기

| | |
|---|---|
| **기간** | 2026.09.29 시작, 계속 개선 중 (1인 개발) |
| **형태** | 개인 포트폴리오 프로젝트 · 기획 · 설계 · 개발 · 배포 전부 |
| **플랫폼** | 웹(PC·모바일) · Android 앱 · Chrome 확장 |
| **스택** | Next.js 16 · React 19 · TypeScript · three.js / React Three Fiber · Google Gemini (분석 + Live 음성) · A2UI 1.0 · MCP · Vercel |
| **소스 코드** | 비공개 저장소입니다. 요청하시면 리뷰용으로 열람 권한을 드립니다. |

## 무엇을 만들었나

대부분의 "감정 아바타"는 **문장의 감정**을 따라 합니다. "시험에 떨어졌어"라고 쓰면 아바타도 슬퍼지는 식입니다.
Resona는 **그 말을 들은 상대방의 반응**을 보여 줍니다. 같은 말이라도 듣는 사람은 걱정하거나, 위로하거나, 놀랄 수 있습니다.

캐릭터는 표정만 바꾸지 않고, 실제로 **듣고 있는 사람처럼** 움직입니다.

- 내가 말하는 동안에는 눈을 맞추고, 한쪽 귀를 기울이고, 말이 끊기는 순간에 끄덕입니다.
- 이야기를 들으면 진짜 사람처럼 표정과 몸짓으로 반응합니다.
- 대화가 이어지지 않으면 지루한 표정을 짓거나 딴짓을 하기도 합니다.

## 주요 기능

| 기능 | 설명 |
|---|---|
| **텍스트 · 음성 입력** | 입력창에 쓰거나 마이크로 말하면, 대화의 흐름을 읽고 표정이 바뀝니다. |
| **AI와 라이브 음성 채팅** | 앱 안에서 AI와 음성으로 대화합니다. 캐릭터는 옆에서 나와 AI의 대화를 함께 듣고 반응합니다. |
| **ChatGPT와 함께 쓰기** | Chrome 확장을 설치하면 ChatGPT와 대화하는 동안 옆 패널의 Resona가 함께 듣고 반응합니다. *(이용약관 검토 전까지 개인·테스트용으로만 사용)* |
| **함께 하기** | 가위바위보, 밸런스 게임, 날씨, 대나무 숲을 버튼 하나로 엽니다. 열람 코드 없이 쓸 수 있습니다. |
| **음성 명령** | 라이브 채팅 중에 "가위바위보 하자", "캐릭터 바꿔 줘", "창 닫아 줘"처럼 말하면 앱이 실행합니다. |
| **대화에 맞춰 나오는 카드 (A2UI)** | 라이브 채팅 중에 대화 분위기 요약이나 캐릭터 선택 카드가 얼굴 옆에 나타납니다. |
| **캐릭터 4종 · 두 가지 모습** | 저마다 개성이 달라 같은 말에도 반응이 조금씩 다릅니다. 화면 위 스위치로 **캐릭터**(점토 인형)와 **인물**(사람 얼굴)을 바꿉니다. |
| **Android 앱** | 모바일에서도 앱으로 바로 쓸 수 있습니다. |
| **한국어 / English** | 화면과 음성 인식 언어를 함께 전환합니다. |

## 캐릭터

| <img src="assets/mascot-joy.png" width="180"/> | <img src="assets/mascot-rever.png" width="180"/> | <img src="assets/mascot-alex.png" width="180"/> | <img src="assets/mascot-harley.png" width="180"/> |
|:---:|:---:|:---:|:---:|
| <img src="assets/character-joy.png" width="180"/> | <img src="assets/character-rever.png" width="180"/> | <img src="assets/character-alex.png" width="180"/> | <img src="assets/character-harley.png" width="180"/> |
| **Joy**<br/>공감을 잘하고 반응이 빨라요 | **Rever**<br/>차분하고 절제된 반응 | **Alex**<br/>시크하고 힙한, 느긋한 리스너 | **Harley**<br/>카리스마 있고 유쾌하게 받아쳐요 |

위는 기본 모습인 캐릭터, 아래는 인물입니다. 캐릭터는 모델 파일 없이 Three.js의 기본 도형을 조합해 코드로 만들었습니다.
사람 얼굴 모델은 "인물"을 고를 때만 내려받습니다.

## 함께 하기: 게임, 날씨, 대나무 숲

| <img src="assets/home-ko.png" width="200" alt="첫 화면"/> | <img src="assets/rps-ko.png" width="200" alt="가위바위보"/> | <img src="assets/balance-ko.png" width="200" alt="밸런스 게임"/> | <img src="assets/bamboo-ko.png" width="200" alt="대나무 숲"/> |
|:---:|:---:|:---:|:---:|
| 첫 화면 | 가위바위보 | 밸런스 게임 | 대나무 숲 |

- **가위바위보** — 캐릭터가 낼 손은 AI가 아니라 코드가 무작위로 정합니다. 내 손을 보고 고르지 않으니 공정합니다. 이기면 신나 하고, 계속 지면 토라집니다.
- **밸런스 게임** — 둘 중 하나를 고르면 캐릭터가 자기 생각을 말해 줍니다.
- **날씨** — 지역의 날씨와 미세먼지 등급(국내 기준)을 알려 줍니다. 데이터는 Open-Meteo에서 받습니다.
- **대나무 숲** — 털어놓고 싶은 말을 한 줄씩 쌓아 두었다가 "날려 보내기"를 누르면 글이 날아가며 사라집니다. 쓰는 동안 캐릭터가 이야기 전체를 듣고 반응하고, Resona는 글을 저장하지 않습니다.

## A2UI: 대화가 화면을 만듭니다

[A2UI](https://a2ui.org)는 에이전트가 화면을 코드가 아닌 **데이터(JSON)** 로 보내고, 앱이 자기 컴포넌트로 그리게 하는 공개 규격입니다.
Resona는 A2UI 1.0을 두 곳에 씁니다.

<p align="center"><img src="assets/a2ui-cards.png" width="520" alt="A2UI로 그린 대화 분위기 카드와 캐릭터 선택 카드"/></p>
<p align="center"><sub>개발용 화면에서 예시 대화로 만든 대화 분위기 카드와 캐릭터 선택 카드</sub></p>

```mermaid
flowchart LR
  A[대화 한 차례] --> B[MCP 클라이언트]
  B -->|tools/call| C[Resona MCP 서버]
  C -->|A2UI 메시지| D[규격 검증]
  D --> E[얼굴 옆 카드]
  E -->|버튼 누름| B
```

- **라이브 채팅 카드** — 대화가 한 차례 끝나면 MCP 도구가 분위기 요약이나 캐릭터 선택 카드를 A2UI 메시지로 돌려줍니다. 카드의 버튼을 누르면 같은 길로 돌아가 앱에 반영됩니다.
- **함께 하기 카드** — 게임, 날씨, 대나무 숲 카드도 같은 A2UI 컴포넌트로 그립니다. 앱 안에서 만들기 때문에 서버가 필요 없습니다.
- **정해 둔 컴포넌트만** — Resona 전용 카탈로그에 있는 컴포넌트만 그리고, 규격에 맞지 않는 메시지나 허용하지 않은 동작은 거부합니다.
- **추가 AI 비용 없음** — 카드는 규칙과 템플릿으로 만들고, 카드를 만들려고 LLM을 따로 호출하지 않습니다. 음성 명령은 이미 연결된 Gemini Live의 함수 호출로 알아듣습니다.

## 신경 쓴 부분

- **듣는 사람의 입장에서 반응하기** — 말의 감정을 그대로 따라 하지 않고, 들은 사람이라면 어떤 표정을 지을지를 읽어 냅니다.
- **살아 있는 것처럼 보이기** — 같은 동작이 기계적으로 반복되지 않고, 가만히 있을 때도 자연스럽게 움직이도록 다듬었습니다.
- **대화를 방해하지 않는 반응 속도** — 대화가 오가는 중에도 표정이 늦거나 어색하게 끊기지 않도록 했습니다.
- **무료로, 끊기지 않게** — 비용 부담 없이 운영하면서, 문제가 생겨도 캐릭터는 계속 반응하도록 만들었습니다.
- **결제 없이 고급 기능 이용하기** — AI 라이브 채팅은 열람 코드를 요청하면, 운영자 승인 후 이메일로 받아 보실 수 있습니다.
- **어떤 대화든 같은 반응** — 대화 입력원(Gemini Live WebSocket, OpenAI Realtime WebRTC, Chrome 확장 postMessage)은 하나의 `ConversationSource` 인터페이스로 묶어, 캐릭터 쪽은 입력원이 무엇이든 같은 방식으로 반응합니다.
- **개인정보 존중** — 대화를 외부로 보내기 전에 먼저 동의를 받습니다.

## 이용해 보기

- **웹:** https://hello-resona.vercel.app — PC 또는 모바일 Chrome 권장 (마이크 사용 시 권한 허용)
- **AI 라이브 채팅:** 앱에서 "AI와 라이브 채팅" → 열람 코드를 요청하시면, 운영자 승인 후 이메일로 받아 보실 수 있습니다.
- **Android 앱 · 소스 코드 열람:** 필요하시면 연락 주세요.

## 연락

Yeji Yeo · yejiyeo@gmail.com
