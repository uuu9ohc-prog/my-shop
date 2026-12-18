# [손뜬 스튜디오]

한줄소개: 고객 맞춤 커스텀을 중심 웹 사이트 구현
구성: 손뜬 스튜디오라는 가상의 사이트는 자신의 취향에 맞는 커스텀 뜨개인형을 주제로 한다. 때문에 인테리어나 인형의 색상 선택을 목표로 하는 10~30대 여성을 주 소비자로 설계했다. 아기자기하고 사이트를 들어오자마자 인테리어에 도움이 되는 예시 사진들로 시선을 잡게 해 직접 커스텀을 해서 그 이미지를 저장하고 SNS로 공유 가능하게 만들었다.

## 1. 링크

## 🔗 프로젝트 링크

- [Live Demo](https://uuu9ohc-prog.github.io/my-shop/)
- [GitHub](https://github.com/uuu9ohc-prog/my-shop)
- [Figma Design](https://www.figma.com/design/glKnPfdLDyPU6fjBcxhi4d/%EC%86%90%EB%9C%AC-%EC%8A%A4%ED%8A%9C%EB%94%94%EC%98%A4?node-id=0-1&t=oJ9bmwOLks3Cmur6-1) 


## 2. 프로젝트 정보

- **제작 기간**: 2026.11.12 ~ 2026.11.17 (5일)
- **담당 역할**: 개인 프로젝트 (기여도 100%)
- **담당 범위**: Figma 개선 디자인 → 바이브코딩 구현 → GitHub Pages 배포


## 3. 사용 기술

- **React, Vite**: 컴포넌트 기반으로 화면을 구성하고 빠르게 개발하기 위해 사용
- **GitHub Pages**: 완성된 웹사이트를 무료로 배포하고 공유하기 위해 사용
- **Figma**: 와이드 프레임을 기반으로 화면을 설계하고 UI 디자인을 개선
- **Claude**: 레퍼런스와 Figma 디자인을 바탕으로 바이브코딩을 통해 웹 화면을 구현하고 수정


## 4. 주요 기능

- **상품 카테고리 & 그리드 진열**: 대표 핸드메이드 상품을 한눈에 볼 수 있는 메인 레이아웃
- **모바일·데스크탑 반응형 레이아웃**: 다양한 디바이스 환경에 최적화된 UX 구현
- **직관적인 상품 상세 & 바로가기**: 자주 찾는 상품 및 카테고리에 빠르게 접근할 수 있는 메뉴 구조


## 5. 트러블슈팅

### 이슈 1: [이미지의 컬러마스크가 제대로 구현되지 않은 문제]

- **문제**: [인형의 컬러선택 후 화면으로 보여져야 하나 서로의 영역을 침범하여 보여짐]
- **원인**: [클로드가 컬러마스크 처리하기에 이미지의 컬러영역이 명확하지 않음]
- **해결**: [기존 이미지를 전부 삭제 후 새롭게 컬러가 덧씌워진 이미지로 교체. 이후 조금더 명확한 범위 내로 컬러마스크 작동]


## 6. AI 활용 방식

- **맡긴 일**: [Figma 화면을 React 컴포넌트로 구현]
- **핵심 프롬프트**: "[Convert the provided Figma design into reusable React components using JavaScript (JSX).

Requirements:
- Use JavaScript, not TypeScript.
- Use React functional components.
- Use CSS for styling.
- Match the Figma layout, colors, typography, and spacing as closely as possible.
- Make the design responsive.]"


## 7. 회고

- **배운 점**: [와이드 프레임과 색상선택 단계설정 등은 사이트에 들어올 연령대와 목적에 맞게 설정해야 한다는 점을 염두해 두고 적용하는 방법을 선택하여 구현했다.]
- **아쉬운 점**: [처음부터 데스크탑 전용으로 만든 사이트인 만큼 모바일로 할 시 이미지가 너무 크게 보이는 점이 아쉽다. 다음번에는 모바일과 데스크탑, 모바일 전체를 포용하는 사이트를 구성하고 직접 실행해 보고자 한다. ]

