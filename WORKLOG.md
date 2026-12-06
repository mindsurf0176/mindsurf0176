# 작업일지

## 2026-12-06 · GitHub 프로필을 《민서의 방》과 통일

**사용자 요청**
- GitHub 메인 페이지를 《민서의 방》과 같은 분위기로 개편하고, 한국어 소개와 대표 프로젝트 및 공개 저장소를 정리한다. 사이드바 웹사이트와 소개도 포트폴리오에 맞춘다.

**에이전트 판단**
- 포트폴리오의 방 이미지를 자르지 않고 라이트·다크 배너에 사용해 브라운관과 기타를 같은 화면에 남겼다. 본문과 방 입장 링크는 모바일 및 보조 기술에서도 읽을 수 있도록 텍스트로 배치했다.
- 좁은 화면에서 줄바꿈되도록 학력·스택은 문단, 저장소는 목록으로 배치했다. 기존 이미지 파일은 외부 링크를 깨뜨리지 않도록 유지했다.

**변경 파일**
- `README.md`, `assets/minseo-room-light.webp`, `assets/minseo-room-dark.webp`, `WORKLOG.md`

**확인**
- 운영 포트폴리오와 배너 원본의 SHA-256 일치, 라이트·다크 배너의 프레임 및 한글 시각 확인, 포트폴리오 한·영 링크와 AI TOP 100 링크 HTTP 200.

## 2026-12-06 · GitHub 프로필을 기존 워크벤치 버전(0c68d91)으로 복구

**사용자 요청**
- GitHub 메인 페이지를 개편 전 원래 상태로 되돌림.

**에이전트 판단**
- 강제 푸시로 공개 이력을 지우지 않고 `main`에서 `0c68d91`의 `README.md`를 복원하고 개편 때 추가한 배너 2종(`assets/minseo-room-light.webp`, `assets/minseo-room-dark.webp`)만 제거했다. 이유: 기존 `profile/minseo-room` 로컬 브랜치(`b051739`)에는 시안을 보존하면서 공개 기본 브랜치만 안전하게 원복하기 위함.
- 사이드바 Website·Bio는 기존에 변경되지 않았으므로 별도 되돌리기 없이 그대로 유지했다.

**변경 파일**
- `README.md`, `WORKLOG.md`
- 삭제: `assets/minseo-room-light.webp`, `assets/minseo-room-dark.webp`

**확인**
- `git diff 0c68d91 -- README.md assets/` 결과 차이 없음 확인.
