# 챕터엑스 세일 캘린더

챕터엑스 입점 플랫폼(무신사 · 29CM · KREAM · 롯데온 · 에이블리 · 롯데백화점몰)의 기획전·세일 일정을 한 달력에 모은 정적 웹앱입니다. 로맨티누어 세일 캘린더(`../sale-calendar/`)와 같은 구조입니다.

- 주소: https://jeewon914.github.io/JW/chapterx-sale-calendar/
- `index.html` — 캘린더 페이지 (월간 / 세로 / 목록 보기)
- `events.json` — 행사 데이터(기준 데이터). 행사 추가·수정, 시작일 실측 결과(`verified`, `verifiedNote`, `best`)는 이 파일을 고쳐 커밋합니다.
- `config.js` — Supabase URL·anon key를 넣으면 폰에서 직접 추가·수정 가능 (비워 두면 읽기 전용)

## events.json 항목
`id, platform, name, start, end, kind(main|spot), confirmed, cond, coupon, couponNote, cats{표시용 카테고리: 할인율}, best{상의·하의·아우터·가방·고글·잡화: 체감 할인율 %}, memo, verified(실측일), verifiedNote, updatedAt`

공개 저장소이므로 원가·재고·매출 수치는 넣지 않습니다.

## 실측용 브랜드 페이지
- 무신사: https://www.musinsa.com/brand/chapterx?gf=A
- 29CM: https://www.29cm.co.kr/store/brand/91577?brandId=91577&page=1
- 에이블리: https://mobile.a-bly.com/markets/105679
- 롯데온: https://www.lotteon.com/p/display/seller/sellerShop/SLO1000000222561
