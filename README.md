# 디그모리 · Digmori

작은 생명으로 넓은 세계를 탐험하는 채굴·건설 샌드박스 게임입니다. 자원을 캐고 도구를 제작하며 동굴과 던전을 탐험하고, 야생 생물을 길들여 함께 싸웁니다.

**[바로 플레이](https://byh-playground.github.io/bloom-digmori/)** · [소개 영상](https://byh-playground.github.io/bloom-digmori/#/showcase) · [BLOOM PLAYGROUND](https://byh-playground.github.io/bloom-world/playground/)

![디그모리 · Digmori 게임 화면](docs/digmori-desktop.png)

## 주요 특징

- 절차적으로 생성되는 지형과 동굴 탐험
- 자원 채집·건설·장비 제작
- 야생 생물 길들이기와 동료 성장
- 던전과 보스에 도전하는 모험

## 플레이 방법

PC에서는 WASD와 마우스, 모바일에서는 화면 조이스틱과 터치로 이동·탐험합니다. 블록을 채굴하고 배치하며 동료와 함께 전투합니다.

PC·모바일 브라우저에서 실행합니다.

## 로컬 실행

저장소 루트에서 다음 명령을 실행합니다.

```sh
npm ci
npm run dev
```

터미널에 표시된 주소를 브라우저에서 엽니다. 개발 서버는 원본 HTML과 모듈을 읽습니다. Pages는 GameKit 공통 빌드로 실행 파일을 묶고 로더와 실제 배포 경로를 검증한 뒤 게시합니다. `npm test`로 주요 플레이·카메라 흐름을 검증합니다.

## 관련 문서

- [게임 기획 초안](docs/game-design.md)
- [동료 리그 프리뷰](previews/unit-rig/README.md)
- [표현 구조](docs/presentation-integration.md)
- [개발 지침](AGENTS.md)
- [이전 README 기록](docs/readme-archive.md)
- [공통 개발 규칙](https://github.com/byh-playground/bloom-reference)
