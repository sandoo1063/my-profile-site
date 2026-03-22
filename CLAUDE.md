# 김두산 프로필 사이트 - 개발 가이드

## 프로젝트 개요

단일 HTML 파일 기반의 개인 프로필/포트폴리오 사이트. 빌드 도구나 패키지 매니저 없이, 모든 의존성을 CDN으로 로드합니다.

---

## 실행 방법

### 로컬 개발
```bash
# 브라우저에서 직접 파일 열기
open index.html  # macOS
# 또는 윈도우에서: 파일 탐색기에서 index.html을 브라우저로 끌어다놓기
# 또는 VSCode에서: Live Server 확장 사용
```

### 의존성
- **Tailwind CSS** — `https://cdn.tailwindcss.com` (CDN)
- **Google Fonts (Noto Sans KR)** — `https://fonts.googleapis.com` (CDN)
- 추가 설치 불필요

---

## 파일 구조

```
my-profile-site/
├── index.html              # 유일한 소스 파일 (HTML + CSS + JS 모두 포함)
├── CLAUDE.md              # 이 파일
└── (기타 정적 리소스 없음)
```

### index.html 구성
```
<head>
  <!-- Meta 정보 + CDN 링크 -->
  <style>
    /* 커스텀 CSS */
  </style>
</head>
<body>
  <!-- HTML 마크업 -->
  <script>
    /* JavaScript 로직 */
  </script>
</body>
```

---

## 페이지 섹션 맵

| 섹션 | HTML ID | 스타일 | 비고 |
|------|---------|--------|------|
| **Navbar** | (없음) | `fixed`, `z-50` | 스크롤 시 배경색 변경 + 모바일 메뉴 |
| **Hero** | (없음) | `full-screen`, `.hero-bg` | 진입 섹션, 배경 그래디언트 |
| **About** | `#about` | 2-column 그리드 | 프로필 + 역량 박스 |
| **Skills** | `#skills` | 3-column 그리드 | 기술 스택 카드 + 진행률 바 |
| **Projects** | `#projects` | 3-column 그리드 | 프로젝트 카드, 모달 연결 |
| **Contact** | `#contact` | 중앙 정렬 | 연락처 정보 |
| **Footer** | (없음) | 저작권 | 간단한 푸터 |
| **Modal** | `#projectModal` | `fixed`, `z-1000` | JS로 제어, 모달 창 |

---

## 프로젝트 카드 추가/수정

### 1. HTML 카드 추가 (시각적 표시)

`#projects` 섹션 내 기존 카드를 복사하고 수정:

```html
<!-- Project Card Template -->
<div class="fade-in project-card bg-slate-800 rounded-lg overflow-hidden" style="animation-delay: 0.3s;">
    <div class="gradient-placeholder h-48"></div>
    <!-- 또는 gradient-placeholder-2, gradient-placeholder-3 사용 -->
    <div class="p-6">
        <h3 class="text-xl font-bold mb-2">프로젝트 제목</h3>
        <p class="text-gray-400 text-sm mb-4 line-clamp-2">
            간단한 설명 (2줄 제한)
        </p>
        <div class="flex flex-wrap gap-2 mb-4">
            <span class="bg-emerald-500 text-white text-xs px-3 py-1 rounded-full">태그1</span>
            <span class="bg-green-600 text-white text-xs px-3 py-1 rounded-full">태그2</span>
        </div>
        <button data-modal="4" class="text-emerald-400 hover:text-emerald-300 text-sm font-semibold cursor-pointer">
            자세히 보기 →
        </button>
    </div>
</div>
```

**주의사항:**
- `data-modal="4"` 번호를 기억해두기 (다음 단계에서 필요)
- 배경 그래디언트 클래스: `.gradient-placeholder` / `.gradient-placeholder-2` / `.gradient-placeholder-3` 선택

### 2. 모달 데이터 추가

`<script>` 블록의 `projectData` 배열에 항목 추가:

```javascript
const projectData = [
    // ... 기존 항목들 ...
    {
        id: 4,                          // 카드의 data-modal="4"와 일치
        title: '새 프로젝트 제목',
        description: '프로젝트에 대한 자세한 설명. 모달에서 보이는 텍스트.',
        tags: ['태그1', '태그2', '태그3'],
        gradientClass: 'gradient-placeholder'  // 또는 -2, -3
    }
];
```

**중요:** 카드의 `data-modal` 속성과 배열의 `id` 필드가 정확히 일치해야 모달이 열립니다.

---

## 커스텀 CSS 클래스

### 레이아웃 클래스
- `.navbar` — 고정 내비게이션 바
- `.navbar.scrolled` — 스크롤 후 배경색 변경
- `.hero-bg` — Hero 섹션 배경 (그래디언트)

### 카드 & 애니메이션
- `.project-card` — 프로젝트 카드 (호버 시 상승 효과)
- `.fade-in` — 스크롤 진입 시 서서히 나타나는 애니메이션
  - `animation-delay: 0.1s;` 등으로 연쇄 애니메이션 가능

### 그래디언트 (프로젝트 이미지 플레이스홀더)
```css
.gradient-placeholder   /* 에메랄드 그래디언트 #10b981 → #059669 */
.gradient-placeholder-2 /* 티알 그래디언트 #14b8a6 → #0d9488 */
.gradient-placeholder-3 /* 라임 그래디언트 #34d399 → #10b981 */
```

### 모달
- `.modal` — 모달 배경 (검은색 50% 투명도)
- `.modal.active` — 모달 표시 (display: flex)
- `.modal-content` — 모달 콘텐츠 박스 (슬레이트 그래디언트)

### 내비게이션
- `.nav-link` — 내비게이션 링크
- `.nav-link.active` — 현재 섹션 링크 (에메랄드 텍스트 + 밑줄)

### 모바일 메뉴
- `.mobile-menu` — 모바일 메뉴 컨테이너 (max-height 0으로 숨김)
- `.mobile-menu.open` — 메뉴 표시 (max-height: 300px)

---

## JavaScript 주요 함수

### `openModal(id)`
```javascript
function openModal(id) {
    // projectData 배열에서 id 찾기
    // 모달 제목, 설명, 태그, 이미지 업데이트
    // #projectModal에 .active 추가 (표시)
    // body.modal-open 추가 (스크롤 잠금)
}
```
**사용:** `<button data-modal="1" ...>` 클릭 시 자동 호출

### `closeModal()`
```javascript
function closeModal() {
    // #projectModal에서 .active 제거 (숨김)
    // body.modal-open 제거 (스크롤 복원)
}
```
**호출 트리거:**
- 모달 닫기 버튼 (✕) 클릭
- 모달 배경 클릭
- ESC 키 누르기

### `updateActiveLink()`
```javascript
function updateActiveLink() {
    // 스크롤 위치 기반으로 현재 섹션 판단
    // .nav-link에서 .active 클래스 추가/제거
}
```
**실행:** 페이지 로드 + 스크롤 이벤트 발생 시

### 기타 함수
- **Navbar 스크롤 효과** — 50px 이상 스크롤 시 `.navbar.scrolled` 추가
- **모바일 메뉴 토글** — 햄버거 버튼 클릭 시 `.mobile-menu.open` 토글
- **Fade-in 애니메이션** — IntersectionObserver로 요소가 화면 진입 시 `animationPlayState: 'running'` 설정

---

## 스타일 수정 팁

### 배경색 변경
```css
.hero-bg {
    background: linear-gradient(135deg, #0f172a 0%, #064e3b 100%);
}
```
색상값을 변경하여 Hero 섹션 배경 커스텀 가능

### 호버 효과 변경
```css
.project-card:hover {
    transform: translateY(-8px);  /* 상승 거리 조정 */
    @apply shadow-xl;             /* shadow 강도 조정 */
}
```

### 텍스트 색상
- 주색상: `text-emerald-400`, `bg-emerald-500` (에메랄드)
- 보조색: `text-gray-300`, `bg-slate-800` (회색/슬레이트)

---

## 내비게이션 링크 추가

새로운 섹션을 추가할 경우:

1. **섹션 HTML 추가:**
   ```html
   <section id="newsection" class="max-w-6xl mx-auto px-4 py-20">
       ...
   </section>
   ```

2. **내비게이션 링크 추가:**
   ```html
   <!-- Desktop Menu -->
   <a href="#newsection" class="nav-link">새 섹션</a>

   <!-- Mobile Menu -->
   <a href="#newsection" class="nav-link">새 섹션</a>
   ```

3. **자동으로 `updateActiveLink()` 함수가 활성화/비활성화 처리**

---

## 검증 및 테스트

### 1. 기본 표시 확인
- [ ] 브라우저에서 index.html 열기
- [ ] 각 섹션이 정상적으로 표시되는가?
- [ ] 텍스트와 이미지가 제대로 로드되는가?

### 2. 네비게이션 확인
- [ ] 내비게이션 링크 클릭 시 해당 섹션으로 스크롤
- [ ] 스크롤 시 활성 링크가 변경되는가?
- [ ] 모바일 메뉴 (햄버거) 토글 동작

### 3. 모달 확인
- [ ] "자세히 보기" 버튼 클릭 시 모달 열기
- [ ] 모달 내용이 올바르게 표시되는가?
- [ ] 닫기 버튼 (✕) / 배경 클릭 / ESC 키로 닫기 동작

### 4. 반응형 확인
- [ ] 데스크톱 (1200px+) — 3-column 레이아웃
- [ ] 태블릿 (768px+) — 2-column 레이아웃
- [ ] 모바일 (<768px) — 1-column + 햄버거 메뉴

### 5. CDN 의존성
- [ ] 인터넷 연결 없이도 페이지 구조는 보이는가? (Tailwind는 온라인 필수)
- [ ] 브라우저 개발자 도구 → Network 탭에서 CDN 요청 확인

---

## 주의사항

1. **Tailwind CSS는 CDN 로드** — 오프라인 환경에서는 스타일이 적용되지 않습니다
2. **모달 ID 중복** — `projectData`의 `id`와 `data-modal` 속성이 정확히 일치해야 함
3. **animation-delay 관리** — 여러 카드에 연쇄 애니메이션을 주려면 `style="animation-delay: 0.1s;"` 등을 추가

---

## 커밋 메시지 가이드

프로젝트 변경 시 다음 패턴을 따릅니다:

- **신규 프로젝트 추가:** `feat: add new project card - {project title}`
- **텍스트/정보 수정:** `docs: update {section name} content`
- **스타일 변경:** `style: adjust {component} colors/animations`
- **버그 수정:** `fix: {issue description}`

예시:
```
feat: add new project card - 브랜드 구축 워크숍

- 모달 데이터 추가
- 프로젝트 카드 HTML 추가
- 그래디언트 플레이스홀더 적용
```

---

**작성일:** 2026-03-14
**마지막 수정:** 2026-03-14
