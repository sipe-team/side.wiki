주차별 미팅로그입니다.

## 1~2주차 (24.11.05) - 킥오프
### 오픈소스 UI 컴포넌트 라이브러리 (ex. MUI 등)을 살펴보고 잘 작성했다고 생각하는 컴포넌트들을 조원들에게 소개해보자
참고하기 좋은 라이브러리들의 목록을 정리해 보았습니다.
- [vibe](https://github.com/mondaycom/vibe)
  - 프로젝트의 구조가 복잡하지 않고 코드가 간결하여 읽기 좋았습니다.
- shadcn/ui
  - 요즘 인기 있는 라이브러리입니다.
  - headless한 형태가 컴포넌트의 확장성을 보장해서 좋았습니다.
  - tailwind에 대한 의존성이 있는 부분은 조금 아쉬웠어요.
- 우아한 공방
  - 컴포넌트의 레이어를 분리하여 구현한 점이 인상적이었습니다.
- radix-ui
  - headless 컴포넌트의 시초격입니다.
  - 다형성을 가능하게 만들어주는 [Slot 컴포넌트](https://www.radix-ui.com/primitives/docs/utilities/slot)가 눈여겨 볼 만하다고 생각해요.
- 아틀라시안 디자인 컴포넌트
  - 다른 것 보다 문서화가 잘 되어있어서 좋았습니다.
- MUI
  - 지원하는 컴포넌트가 많아서 좋지만, styled-components의 의존성이 있어서 사용하는 입장에서 스타일 이슈를 해결하기 어려웠어요.
- [kuma UI](https://www.kuma-ui.com/)
  - css-in-js를 사용하면서도 zero runtime인 부분이 흥미로웠어요.

### 우리 디자인 시스템에 활용하고 싶은 스타일링 라이브러리 (ex. postcss, tailwind, css-in-js 등)을 골라보자
- SCSS, SASS, PostCSS, tailwind, css-in-js 등 많은 옵션이 있어요.
- 아직 누구나 납득할만한 정답이 없기 때문에, 최대한 적은 비용으로 사용이 가능한 css module 방식을 적용해보고 이후에 리팩토링을 진행해보아요.

### 사이프 디자인 시스템에게 멋진 이름을 지어주자! 이름 공모전~
- sds, sip-ui, synergy, ins8(인사이트), 초록(chorok) 등등
- 이름도 차차 결정해보기로..

### 킥오프 논의 정리
- 1차 미션의 끝 그림은 아마 사이프 홈페이지의 아토믹한 요소들을 디자인 시스템으로 전환하는 것으로 잡아보기로 했어요.
- 가능하다면 2주차까지 미션을 연장하여 호흡을 길게 가져가보려고 해요.
- 컴포넌트의 개발 과정은 `백로그에 존재하는 컴포넌트 선택` - `기능 명세 작성` - `테스트 시나리오 작성` - `컴포넌트 코드 구현` - `스토리 작성 혹은 유즈케이스를 보여주는 샘플 코드 구현` 의 순서를 따르는 것을 권장해요.
- 가능하다면 주당 1개 이상의 컴포넌트를 구현하는걸 목표로 잡아보았으면 좋겠어요.
- 주 단위로 목표 진행 상황을 공유하되, 1주는 슬랙에 쓰레드로 공유, 1주는 온/오프라인 미팅으로 논의가 필요한 안건을 이야기 나누는 시간으로 정했어요.

## 3주차
## 4주차
## 5주차
## 6주차

## 도움이 되는 정보들
* [사이프 디자인 시스템 디자인 가이드](https://sipe-team.notion.site/SIPE-SDS-Sipe-Design-System-131c0806127680bdbbc4e06d768ba6ff)
* [shadcn/ui 알아보기](https://sipe-team.slack.com/archives/C07TGN65UCE/p1730377756535279)
    * [shadcn/ui 해부글](https://sipe-team.slack.com/archives/C07TNRS061G/p1730769547212459?thread_ts=1730379667.535429&cid=C07TNRS061G)
* [디자인 시스템에 대한 아티클 (with. 케이스 스터디 모음)](https://sipe-team.slack.com/archives/C07TNRS061G/p1730425555437429)
* [아틀라시안, airbnb, bbc의 디자인 시스템](https://sipe-team.slack.com/archives/C07TNRS061G/p1730467970754559)
* [Button과 IconButton은 하나의 컴포넌트일까요, 별도 컴포넌트일까요?](https://sipe-team.slack.com/archives/C07TNRS061G/p1730702529449299)
* 정부 디자인 시스템 가이드
    * https://uiux.egovframe.go.kr/guide/index.html
    * https://github.com/KRDS-community/krds-react
    * https://github.com/uswds/uswds
    * https://github.com/GovTechSG/sgds-govtech-react/tree/v2