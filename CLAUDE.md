# Created: 2026-05-26 11:32
# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 실행 방법

별도의 빌드 과정 없음. `shopping-list.html`을 브라우저에서 직접 열면 동작한다.

Playwright MCP로 자동 테스트할 때는 파일의 절대 경로를 브라우저에서 열어 진행한다.

## 아키텍처

단일 HTML 파일(`shopping-list.html`) 안에 CSS와 JavaScript가 모두 포함된 구조다.

**데이터 흐름:**
- 모든 상태는 Supabase `shopping_items` 테이블에 저장
- 모든 변경은 Supabase API 호출 → `loadItems()` → `render()` 순서로 끝남
- `render()`는 항상 전체 목록을 다시 그림 (DOM diffing 없음)

**Supabase 설정:**
- 프로젝트: `jwfogvqryrojuqpvfzqu` (ap-northeast-2)
- 테이블: `shopping_items` (id UUID, text, done boolean, created_at)
- RLS: 활성화 / anon 전체 허용 정책 적용

**주요 함수:**
- `loadItems()` — DB에서 전체 목록 조회 (created_at DESC)
- `addItem()` — INSERT 후 `loadItems()`
- `toggle(id)` — UPDATE done 후 `loadItems()`
- `remove(id)` — DELETE 후 `loadItems()`
- `clearDone()` — done=true 일괄 DELETE 후 `loadItems()`
- `escHtml(str)` — XSS 방지용 HTML 이스케이프
