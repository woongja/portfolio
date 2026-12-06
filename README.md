# woongjae-portfolio

이웅재 포트폴리오 · https://woongjae.vercel.app/

AI/ML 엔지니어 포지셔닝 (모델 연구 → 실서비스 배포). 한국어 기본, 영어 토글 지원.

## 구조
- `src/index.template.html` — 페이지 본문 + 기본 CSS (테마 자리표시자 포함)
- `src/themes/*.css` — 테마별 덮어쓰기 CSS (첫 줄 `/* @fonts <Google Fonts URL> */`)
  - `clay.css` 클레이모피즘 (기본)
  - `brutal.css` 뉴브루탈리즘
- `build.js` — 템플릿 + 테마를 합쳐 `index.html` 생성
- `index.html` — 빌드 결과물 (커밋된 복사본은 기본 테마)

## 섹션 순서
Home → About → DNA Multi-LoRA → 실시간 AI 추론 서비스 → 멀티모달 AI 통합 플랫폼 → FLEX → SAFE → ResearchOS → 학부 프로젝트 → Awards → Publications → Contact

논문 목록(Publications)은 프로젝트 뒤에 배치되어 있다.

## 언어 (KR / EN)
- 기본값: 한국어 (`ko`)
- 네비게이션 우측 `KR | EN` 토글로 전환, 선택은 `localStorage`(`wj-lang`)에 저장
- URL 파라미터 `?lang=en` / `?lang=ko` 로도 지정 가능
- 번역은 `src/index.template.html` 하단 `<script>` 안의 `I18N` 사전 + 각 요소의 `data-i18n` 속성으로 관리한다. 새 문구를 추가할 때는 HTML에 `data-i18n="key"`를 붙이고 사전에 `ko`/`en` 값을 함께 넣을 것.

## 테마 바꾸기
- 로컬: `node build.js` (기본 clay) 또는 `THEME=brutal node build.js`
  - Windows PowerShell: `$env:THEME="brutal"; node build.js`
- Vercel: Project → Settings → Environment Variables 에 `THEME` = `brutal` 또는 `clay` 추가 후 Redeploy.
  변수가 없으면 clay 로 빌드됩니다.

## 내용 수정
본문/문구는 `src/index.template.html` 에서 고치고 `node build.js` 를 실행하세요. (`index.html` 을 직접 고치면 다음 빌드 때 덮어써집니다.)
