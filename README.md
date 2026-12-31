# AI Content Lab

정적 HTML/CSS 블로그 (GitHub Pages). 빌드 과정 없는 모바일 퍼스트 구조입니다. 2026-12-31 v2 디자인으로 전환했습니다.

## 구조

- `index.html` — 홈 (v2 매거진: 히어로 + 허브 카드 3개 + 최근 업데이트)
- `ai/index.html` — AI · 실험실 노트 허브
- `ai/multi-ai-notion-protocol/index.html` — AI 첫 글 (멀티 AI 공용 규약 설계기)
- `gear/index.html` — GEAR · 실착 리뷰 허브 (전신 착장 · 옷 디테일 · 오프라인 스토어 3갈래, 상호 링킹 구조)
- `log/index.html` — LOG · 여행 저널 허브
- `log/ai-osaka-5-group-trip-guide/index.html` — LOG 첫 글 (AI로 5인 오사카 여행 준비하기)
- `about/index.html` — 작성자 소개 · 운영 원칙
- `privacy/index.html` — 개인정보처리방침 (GA4 쿠키 안내 포함)
- `contact/index.html` — 문의 안내 (GitHub Issues)
- `disclosure/index.html` — 경제적 이해관계·제휴 고지 정책
- `assets/style.css` — v2 공용 스타일 (Pretendard · 라이트/다크)
- `assets/*.webp` — 글 대표·본문 이미지 (WebP, EXIF 제거)
- `assets/og-home.png` — Open Graph 카드 이미지 (1200×630)
- `rss.xml`, `sitemap.xml`, `robots.txt`, `.nojekyll`

## 운영 원칙

- 직접 경험 데이터 기반, AI는 정리·구조화 보조
- 개인 식별 정보·연락처·계정 정보·내부 운영 정보 미기재
- 글 발행 전 비식별 게이트(`run_all_checks.py`) 통과 필수
- 제휴 링크가 있는 글은 제목 아래 본문 첫 부분에 경제적 이해관계 표시
- 글 수정 시 최종 업데이트일과 변경 이력 갱신
