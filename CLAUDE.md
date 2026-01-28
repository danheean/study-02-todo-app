# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

단일 HTML 파일(`todo-app.html`)로 구현된 Todo 애플리케이션. 외부 의존성 없이 순수 HTML, CSS, JavaScript만 사용.

## Development

빌드 시스템이나 패키지 매니저 없음. 브라우저에서 `todo-app.html` 파일을 직접 열어 테스트.

```bash
open todo-app.html
```

## Architecture

### 단일 파일 구조 (`todo-app.html`)
파일 내부 구조:
1. **HTML head** (1-134줄): SEO 메타태그, JSON-LD 구조화 데이터
2. **CSS** (`<style>` 태그 내):
   - CSS 변수 (`:root`, `[data-theme="dark"]`)
   - 컴포넌트 스타일
   - 반응형 미디어쿼리 (768px, 640px, 380px)
   - 터치/스와이프 제스처 스타일
3. **HTML body**: 시맨틱 마크업, ARIA 속성
4. **JavaScript** (`<script>` 태그 내):
   - DOM 요소 캐싱
   - 유틸리티 함수 (throttle, rafThrottle, formatRelativeTime, levenshteinDistance)
   - 통계 캐시 시스템
   - 핵심 CRUD 함수 (addTodo, deleteTodo, toggleTodo, editTodo)
   - 렌더링 (renderTodos, updateStats, createTodoElement)
   - 이벤트 핸들러

### 데이터 저장
- LocalStorage 키: `todos`, `theme`, `sortOption`
- Todo 객체 구조: `{ id, text, category, completed, createdAt }`

### 주요 패턴
- **성능 최적화**: DocumentFragment 배치 렌더링, 통계 캐싱 (statsCache), requestAnimationFrame
- **접근성**: ARIA 레이블, aria-live 알림, 키보드 단축키 (Alt+N/F/D/1~4/Z)
- **모바일**: 터치 제스처 (스와이프 삭제/완료), 44px 최소 터치 영역

## Language

한국어 기반 프로젝트. 코드 주석, UI 텍스트, 커밋 메시지 모두 한국어 사용.
