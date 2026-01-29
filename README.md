# Todo App (할 일 관리 앱)

단일 HTML 파일로 구현된 풀스택 Todo 애플리케이션입니다. 외부 의존성 없이 순수 HTML, CSS, JavaScript만으로 구현되었습니다.

## ✨ 최신 업데이트 (v2.0)

**동적 카테고리 시스템 추가!** 이제 사용자가 카테고리를 자유롭게 관리하고, 키워드 기반 자동 분류를 커스터마이징할 수 있습니다.

- 🎨 **카테고리 커스터마이징**: 색상, 이름, 키워드 자유 설정
- 🤖 **스마트 자동 분류**: 키워드 매칭 + 신뢰도 조정
- 🔄 **데이터 무결성**: 카테고리 변경 시 자동 마이그레이션
- ⚙️ **설정 UI**: 직관적인 2-탭 설정 모달

## 주요 기능

### 기본 기능
- **할 일 CRUD** - 생성, 읽기, 수정, 삭제
- **카테고리 분류** - 동적 카테고리 시스템
- **필터링** - 전체, 진행중, 완료됨
- **검색** - 실시간 검색 및 하이라이팅
- **정렬** - 최신순, 오래된순, 이름순

### 카테고리 관리 ⭐ NEW
- **동적 카테고리 시스템** - 사용자가 자유롭게 카테고리 추가/수정/삭제
- **커스터마이징** - 카테고리별 이름, 색상, 키워드 설정
- **자동 분류** - 키워드 기반 스마트 카테고리 감지
  - 신뢰도 임계값 조정 (1-5개)
  - 제안 표시 on/off 설정
- **데이터 무결성** - 카테고리 변경 시 기존 할 일 자동 업데이트
- **기본 카테고리 보호** - 핵심 카테고리 삭제 방지

### 대시보드
- **진행률 표시** - 원형 프로그레스 바
- **카테고리별 통계** - 각 카테고리별 완료율
- **오늘의 목표** - 당일 추가된 할 일 추적

### 사용자 경험
- **다크 모드** - 시스템 설정 연동 및 수동 전환
- **설정 모달** ⭐ NEW - 카테고리 관리 및 자동 분류 설정 UI
- **드래그 앤 드롭** - 할 일 순서 재정렬
- **실행 취소 (Undo)** - 최대 10개까지 되돌리기
- **중복 경고** - 유사한 할 일 추가 시 경고
- **격언 표시** - 상단에 동기부여 문구 표시
- **응원 메시지** - 마일스톤 달성 시 축하 모달
- **상대적 시간 표시** - "방금 전", "n분 전" 등

### 접근성 (Accessibility)
- **ARIA 레이블** - 스크린 리더 지원
- **키보드 단축키**
  - `Alt + N` - 새 할 일 입력
  - `Alt + F` - 검색
  - `Alt + D` - 다크모드 전환
  - `Alt + 1~4` - 필터 전환
  - `Alt + Z` - 실행 취소
- **스킵 링크** - 본문 바로가기
- **실시간 알림** - aria-live 영역

### 모바일 최적화
- **반응형 디자인** - 768px, 640px, 380px 브레이크포인트
- **터치 제스처** - 스와이프로 삭제/완료
- **터치 친화적 UI** - 최소 44x44px 터치 영역
- **Safe Area 지원** - 노치 디바이스 대응

### 데이터 관리
- **로컬 저장** - LocalStorage 자동 저장
- **JSON 내보내기** - 백업 파일 다운로드 (할 일 + 카테고리 설정 + 자동 분류 설정)
- **JSON 가져오기** - 병합 또는 대체 모드
- **전체 삭제** - 확인 후 삭제 (Undo 가능)

### 성능 최적화
- **Throttle/Debounce** - 이벤트 최적화
- **DocumentFragment** - 배치 DOM 업데이트
- **통계 캐싱** - 단일 루프 O(n) 계산
- **requestAnimationFrame** - 렌더링 최적화

### SEO
- **메타 태그** - Open Graph, Twitter Card
- **구조화된 데이터** - JSON-LD (WebApplication, FAQPage)
- **시맨틱 HTML** - 적절한 태그 사용

## 사용 방법

### 기본 사용
1. 사용 환경에 맞는 버전을 선택합니다:
   - 모바일/태블릿: `mobile_version/todo-app.html`
   - 데스크톱: `desktop_version/todo-app.html`
2. 선택한 파일을 브라우저에서 엽니다.
3. 할 일을 입력하고 카테고리를 선택한 후 추가합니다.
4. 체크박스로 완료 표시, 수정/삭제 버튼으로 관리합니다.

### 카테고리 관리
1. 헤더 우측 **⚙️ 설정** 버튼을 클릭합니다.
2. **카테고리 관리** 탭에서:
   - ➕ 새 카테고리 추가: 이름, 색상, 키워드 입력
   - ✏️ 편집: 기존 카테고리 수정 (이름 변경 시 기존 할 일 자동 업데이트)
   - 🗑️ 삭제: 카테고리 삭제 (기본 카테고리는 삭제 불가)
3. **자동 분류 설정** 탭에서:
   - 자동 분류 활성화/비활성화
   - 카테고리 제안 표시 on/off
   - 신뢰도 기준 조정 (1-5개)

### 데이터 가져오기/내보내기
1. **📤 내보내기**: 현재 데이터를 JSON 파일로 다운로드
2. **📥 가져오기**: JSON 파일 선택 후 병합 또는 대체 선택
   - 테스트용 샘플 데이터: `test-import-data.json` 사용

## 버전

이 프로젝트는 모바일과 데스크톱 두 가지 버전으로 제공됩니다.

### 📱 모바일 버전 (`mobile_version/todo-app.html`)
- **모바일 퍼스트 디자인** - 터치 제스처 및 모바일 최적화에 중점
- **터치 제스처** - 스와이프로 삭제/완료
- **반응형 UI** - 작은 화면에 최적화된 레이아웃
- **Safe Area 지원** - 노치 디바이스 대응
- **터치 친화적** - 최소 44x44px 터치 영역

### 💻 데스크톱 버전 (`desktop_version/todo-app.html`)
- **데스크톱 최적화** - 넓은 화면 활용 및 마우스 인터랙션에 중점
- **향상된 레이아웃** - 데스크톱 환경에 맞춤화된 UI
- **키보드 중심** - 단축키 및 키보드 네비게이션 강화

> **참고**: 두 버전 모두 동일한 핵심 기능을 제공하며, 각 플랫폼에 최적화된 사용자 경험을 제공합니다.

## 파일 구조

```
study-02/
├── mobile_version/
│   └── todo-app.html       # 모바일 최적화 버전
├── desktop_version/
│   └── todo-app.html       # 데스크톱 최적화 버전
├── test-import-data.json   # 가져오기 테스트용 샘플 데이터
├── CLAUDE.md              # Claude Code 프로젝트 가이드
├── README.md              # 프로젝트 설명
└── PROMPT.md              # 프롬프트 히스토리
```

## 브라우저 지원

- Chrome (권장)
- Firefox
- Safari
- Edge

## 기술 스택

- **HTML5** - 시맨틱 마크업
- **CSS3** - CSS 변수 (동적 카테고리 색상), Flexbox, Grid, 애니메이션
- **Vanilla JavaScript** - ES6+, LocalStorage API, File API
  - 동적 UI 생성 (카테고리 선택 박스, 필터 탭)
  - 키워드 기반 자동 분류 알고리즘
  - 데이터 마이그레이션 시스템

## 기술적 하이라이트

### 동적 카테고리 시스템
```javascript
// CSS 변수를 통한 동적 테마 생성
function updateCategoryCSSVariables(config) {
  config.categories.forEach(cat => {
    root.style.setProperty(`--category-${cat.id}`, cat.color);
    root.style.setProperty(`--category-${cat.id}-bg`, cat.colorBg);
  });
}
```

### 키워드 기반 자동 분류
```javascript
// 신뢰도 임계값을 고려한 카테고리 감지
function detectCategoryFromText(text) {
  const scores = {};
  for (const category of config.categories) {
    scores[category.name] = category.keywords.filter(
      keyword => text.toLowerCase().includes(keyword.toLowerCase())
    ).length;
  }
  return maxScore >= settings.confidenceThreshold ? detectedCategory : null;
}
```

### 데이터 마이그레이션
- 카테고리 이름 변경 시 모든 할 일 자동 업데이트
- 카테고리 삭제 시 할 일을 폴백 카테고리로 이동
- 버전 관리를 통한 호환성 유지

## 라이선스

MIT License
