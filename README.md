<a href="https://minseo.dev/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/minseo-room-dark.webp">
    <img src="./assets/minseo-room-light.webp" width="880" alt="《민서의 방》 들어가기 — 낡은 브라운관 모니터, 벽의 포스터와 분홍 기타가 있는 방">
  </picture>
</a>

<p align="right">
  <a href="https://minseo.dev/">민서의 방 들어가기 →</a> ·
  <a href="https://minseo.dev/profile/">프로필</a> ·
  <a href="https://minseo.dev/profile/en/" lang="en">English</a> ·
  <a href="mailto:mindsurf0176@gmail.com">이메일</a>
</p>

## 이민서 · 소프트웨어 개발자

안녕하세요, 개발자 이민서입니다. 필요한 도구나 웹 서비스를 처음부터 끝까지 직접 만들어 보는 걸 좋아합니다.

최근에는 AI 에이전트 실행 도구, 거래 원장, 지원사업 매칭 백엔드처럼 데이터 정합성과 예외 처리가 중요한 작업을 주로 했습니다. 동작을 감으로 넘기지 않고 테스트와 코드로 확인하는 편입니다.

**학력 · 활동** — 한국기술교육대학교 컴퓨터공학부 (2022.03 편입) · [AI TOP 100 CAMPUS](https://aitop100.org/) 본선 진출 (2026.04)

**기술 스택** — Python, TypeScript, JavaScript · Node.js, REST API, AWS Lambda · DynamoDB, Redis

## 주요 프로젝트

### 01 · [Crew Unified ↗](https://github.com/mindsurf0176/crew-unified)

AI 에이전트 실행 도구 · `2026.11–12`

에이전트의 도구 실행과 대화 저장·취소·복구 흐름을 맡았습니다. 요약 요청을 취소해도 쓰기 잠금을 유지하고, 저장 응답이 유실되면 원본과 요약본을 함께 남기도록 고친 뒤 회귀 테스트 18건을 붙였습니다.

### 02 · 폴리엠

투자 거래 원장 · `2026.10`

최대 200건의 거래를 묶어 복원하는 기능을 구현했습니다. 한 건이라도 재정정되거나 삭제된 충돌이 있으면 전체를 바꾸지 않도록 막고 복원 직전 이력까지 남겼습니다. 복원 테스트 17건을 추가해 전체 384건 통과를 확인했습니다.

### 03 · Findy

청년 지원사업 매칭 · 백엔드 · `2026.11–12`

모델이 뽑은 공고 조건·인용·기준일을 원문과 대조한 뒤, 검증된 규칙으로 브라우저에서 지원 자격을 판정하는 구조를 만들었습니다. AWS 규칙 API 응답을 검증하고 앱 로그에 요청 경로 원문이 남지 않도록 정리했습니다.

## [《민서의 방》 ↗](https://minseo.dev/)

브라운관 속 AI 비서 포로포와 대화하고, 방 안의 단서를 모으는 웹 추리 게임입니다.

- **대화와 게임 상태:** 공유된 단서만 모델에 전달하고, 채팅 응답이 문 열림 같은 게임 상태를 직접 바꾸지 못하도록 분리했습니다.
- **방 안의 근거 검색:** 관찰 기록으로 답할 수 있는 질문만 검색하고, 사진이나 기록에 없는 내용은 검색 결과를 비웁니다.
- **운영과 소리:** Redis Lua로 요청 한도를 관리하고, 응답이 안 올 때는 로컬 대화로 전환합니다. 브라운관 노이즈와 클릭·타건 소리는 Web Audio로 구현했습니다.

## 공개 저장소

- [Crew Unified](https://github.com/mindsurf0176/crew-unified) · **Python** · 여러 AI 에이전트를 공통 규칙으로 실행하는 도구
- [EditStyle](https://github.com/mindsurf0176/editstyle) · **Python** · 영상 편집 스타일을 AI 스킬과 MCP에서 재사용하는 도구
- [WaveGuard](https://github.com/mindsurf0176/waveguard) · **HTML** · Wi-Fi CSI 기록과 파형을 살펴보는 오프라인 데모
- [DeskPet](https://github.com/mindsurf0176/deskpet) · **Swift** · 코딩 에이전트의 작업 상태에 반응하는 macOS 데스크톱 펫
- [PixelForge MCP](https://github.com/mindsurf0176/pixelforge-mcp) · **Python** · 일러스트를 공통 팔레트의 픽셀 스프라이트로 변환하는 MCP 서버

<p align="right"><a href="https://minseo.dev/profile/">프로필 전체 보기 →</a></p>
