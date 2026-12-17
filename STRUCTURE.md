# STRUCTURE — rebeauty-sample (v0.1.0)

배포: https://rebeauty-sample.lgt3232.workers.dev/ (wrangler name rebeauty-sample)

## 파일
| 파일 | 내용 | 공개 |
|---|---|---|
| index.html | 단일 페이지(CSS · JS 인라인) | ✅ |
| rb-pretendard.woff2 | Pretendard 300–700 서브셋(화면 한글) | ✅ |
| rb-cormorant.woff2 · rb-cormorant-i.woff2 | Cormorant Garamond 300–600 정체 · 이탤릭(라틴) | ✅ |
| rb-hero.webp · rb-hero-m.webp | 히어로 1440×900 · 모바일 900×975 ← img/608180809_…(리셉션 · JADINI 사인) | ✅ |
| rb-skin.webp | No.01 1350×570 ← 589221253_… 가운데(글자 없는 목 · 어깨) | ✅ |
| rb-oil.webp | No.02 1080×510 ← 629245603_… 윗부분(오일 드롭퍼) | ✅ |
| rb-brow.webp | No.03 1080×640 ← 622072157_… 윗부분(1:1 브로우바) | ✅ |
| rb-room.webp | Private Room 1080×640 ← 619982817_… 윗부분(1인 룸 · 샤워실) | ✅ |
| rb-desk.webp | Visit 1080×780 ← 635396043_… 윗부분(리셉션 다른 각도) | ✅ |
| og-rb.jpg · favicon-rb.png | 공유 1200×630(리셉션) · 「Re」 이탤릭 로즈 180² | ✅ |
| wrangler.toml · .assetsignore | 배포 설정(뼈대 assetsignore 복사) | ❌ |
| img/ · CHANGELOG · STRUCTURE | 원본 사진 · _원문.md · 문서 | ❌ |

## 페이지 순서
헤더(sticky 흰 · 이탤릭 「Re beauty」 + WAXING & AESTHETIC · 영문 메뉴 6 + 카카오톡 예약 / 1080 미만 섹션 링크 4 · 높이 480 이하면 숨김) → 히어로(사진 전면 + 흰 그라데이션 · 라벨 · h1 Re beauty · 상호 · Only 1:1… · 카톡 · 전화) → #about(2열 · 영문 제목 + 원문) → #signature(사진 띠 3 · No.01 왼쪽 글 · No.02 오른쪽 글 · No.03 왼쪽 글 · 모바일은 사진 위 → 아래 그라데이션 → 글) → #price(3열 · 브라질리언 / 페이스 / 스파 · 스킨 + 기준 안내 · 블로그 링크) → #room(사진 띠 · 오른쪽 글 · 사실 4줄) → #academy(연분홍 · 제목 + 버튼 | i–iv 목록) → #visit(주소 · 정보 6줄 | 리셉션 사진 + 지도 좌표 37.2671133,127.027664) → 푸터 → 모바일 하단 바

## 토큰
--paper #FFF · --mist #F7F5F5 · --blush #F8EEEC · --line #E6E3E3 · --ink #1E1E1E · --body #3C3C3C · --mute #626262 · --red #A8433A · 모서리 0 · --head 72(1080 미만 120)
