# 검색엔진 등록 기록 (2026-12-03)

hanja.sunw.kr을 Google, 네이버, Daum, Bing에 등록했다. 소유 확인 수단은 커밋 `a5c9df0`으로 배포했다.

## 등록 결과

| 검색엔진 | 계정 | 소유 확인 | 사이트맵 | 수집·색인 요청 |
|---|---|---|---|---|
| Google Search Console | bryannam73@gmail.com | HTML 파일 (`public/google96e62222f1292824.html`) | `sitemap.xml` 제출, 상태 "성공", 페이지 22개 발견 | 홈 URL 검사: 이미 색인됨. 색인 생성 재요청 접수 |
| 네이버 서치어드바이저 | 네이버 계정 | HTML 파일 (`public/navera9ddd9fd312ee9275ac84372eb119d3c.html`) | `sitemap.xml` 제출 (26.12.03 11:13:18) | 홈(`/`) 웹 페이지 수집 요청 (26.12.03 11:14:21) |
| Daum 웹마스터도구 | PIN 코드 (사용자 보관) | `public/robots.txt` 끝의 `#DaumWebMasterTool:` 줄 | 수집 Seed URL(사이트맵)로 `https://hanja.sunw.kr/sitemap.xml` 등록 | 홈 문서 수집 요청 완료 |
| Bing Webmaster Tools | bryannam73@gmail.com (Google 로그인) | Search Console에서 가져오기 (별도 파일 없음) | GSC에서 `sitemap.xml` 가져옴, 상태 "Processing" | IndexNow로 대신함 |
| IndexNow (Bing·Yandex·네이버) | 키 `4e828a4d8a641ec6a64c8b45c419fdf8` | `public/4e828a4d8a641ec6a64c8b45c419fdf8.txt` | 해당 없음 | 사이트맵 URL 22개 제출, 두 창구 모두 200 응답 |

## 지우면 안 되는 파일

- `public/google96e62222f1292824.html`: 지우면 Google 소유 확인이 풀린다.
- `public/navera9ddd9fd312ee9275ac84372eb119d3c.html`: 지우면 네이버 소유 확인이 풀린다.
- `public/robots.txt`의 `#DaumWebMasterTool:` 줄: 지우면 Daum 인증이 풀린다.
- `public/4e828a4d8a641ec6a64c8b45c419fdf8.txt`: IndexNow 키 파일이다.

Cloudflare Pages는 `.html` 주소를 확장자 없는 주소로 308 이동시킨다. 이동한 주소는 200과 올바른 내용을 돌려준다. Google과 네이버 소유 확인은 이 상태에서 통과했다.

## 다시 확인할 날짜

| 날짜 | 확인할 것 |
|---|---|
| 2026-12-10 | Google "페이지" 보고서의 색인 수, Bing 사이트맵 상태(Processing에서 Success로), 네이버 수집 요청 결과 |
| 2026-12-17 | Daum 대시보드의 수집·색인 수, 네이버 리포트의 노출·클릭 |
| 2027-01-03 | 네 검색엔진에서 `site:hanja.sunw.kr` 검색 결과 수, Search Console 실적(노출·클릭·검색어) |

## 남은 일

- 페이지 내용을 크게 바꾸면 IndexNow로 바뀐 URL을 다시 제출한다.
- 회사 계정도 Search Console 소유자로 넣으려면 Search Console 설정 > 사용자 및 권한에서 추가한다.
