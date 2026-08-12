# Enterprise Operations Portal

Vue 3와 TypeScript를 기반으로 제작하는 기업용 업무 운영 시스템 포트폴리오입니다.

병원 건강검진 시스템과 글로벌 보증 업무 시스템 등 사내 업무 시스템 구축 경험을 바탕으로, 복잡한 업무 흐름과 데이터 관리 화면을 공개 가능한 형태로 재구성합니다.

> 실제 기업의 서비스, 디자인, 데이터 및 내부 코드를 사용하지 않은 개인 포트폴리오 프로젝트입니다.

## Project Goals

- 기업용 업무 시스템에 적합한 UI 구조 설계
- 목록 조회부터 승인·완료까지 이어지는 업무 흐름 구현
- 재사용 가능한 컴포넌트와 일관된 스타일 시스템 구성
- 반응형 화면 및 웹 접근성 고려
- Vue 3 Composition API와 TypeScript 활용

## Planned Features

- 사용자 로그인
- 권한별 메뉴와 화면 접근 제어
- 업무 현황 대시보드
- 업무 접수 및 상세 조회
- 검색, 필터, 정렬, 페이지네이션
- 등록 및 수정 폼
- 입력값 유효성 검사
- 담당자 배정
- 승인 및 반려 처리
- 상태 변경 이력
- 모달, 토스트, 로딩 및 빈 화면
- 반응형 레이아웃

## Tech Stack

- Vue 3
- TypeScript
- Vite
- Vue Router
- Pinia
- Sass (SCSS)

## Project Structure

```text
src/
├── assets/
├── components/
├── layouts/
├── router/
├── stores/
├── styles/
├── types/
├── views/
├── App.vue
└── main.ts
```

프로젝트 구조는 개발 과정에서 변경될 수 있습니다.

## Getting Started

```bash
npm install
npm run dev
```

프로덕션 빌드:

```bash
npm run build
```

## Development Status

현재 프로젝트 초기 환경을 구성하고 있습니다.

- [x] Vue 3 + TypeScript + Vite 설정
- [x] Vue Router 설치
- [x] Pinia 설치
- [x] Sass 설치
- [ ] 화면 및 사용자 흐름 설계
- [ ] 공통 레이아웃 구현
- [ ] 업무 목록 및 상세 화면 구현
- [ ] 등록·수정 폼 구현
- [ ] 배포

## Author

- GitHub: [akarisoho](https://github.com/akarisoho)

# Vue 3 + TypeScript + Vite

This template should help get you started developing with Vue 3 and TypeScript in Vite. The template uses Vue 3 `<script setup>` SFCs, check out the [script setup docs](https://v3.vuejs.org/api/sfc-script-setup.html#sfc-script-setup) to learn more.

Learn more about the recommended Project Setup and IDE Support in the [Vue Docs TypeScript Guide](https://vuejs.org/guide/typescript/overview.html#project-setup).
