# 🍳 냉장고 · 요리 레시피 — 독립 앱

`pokemon-quest` 폴더와 주소를 분리해, 안드로이드 크롬에서 **크롬 마크 없는 독립 앱(WebAPK)** 으로
설치되도록 만든 저장소입니다. 만든 요청: 임세연 님(2026-12-12).

- 라이브: https://seyeonac4-cell.github.io/cooking/
- 매니페스트 `id`·`start_url`·`scope`: 모두 `/cooking/`
- 서비스 워커: `sw.js` (범위 `/cooking/`, 껍데기만 캐시·네트워크 우선)
- 가족 동기화: Firebase `family-lim-7660/cooking` — 기존 냉장고·즐겨찾기 데이터 그대로 이어짐

## 파일

| 파일 | 역할 |
| --- | --- |
| `index.html` | 앱 본체(냉장고 재료 → 오늘 뭐 먹지, 45가지 집밥 4단계·타이머·유튜브) |
| `cooking-data.js` | 레시피·재료·치트시트 데이터 (원본: `pokemon-quest/cooking-data.js`) |
| `manifest.json` | PWA 매니페스트(`/cooking/` 기준) |
| `sw.js` | 오프라인 껍데기 캐시 + 설치 인식용 서비스 워커 |
| `pwa-install.js` | 화면 구석 「앱으로 설치」 알약 버튼 |
| `assets/cooking/` | 앱 아이콘 180·192·512·512(maskable) |

## 레시피 데이터 동기화

🔥 요새 핫한 인기 레시피는 `pokemon-quest/cooking-data.js`가 원본입니다. 정기 작업
「🍳 요새 핫한 인기 레시피 업데이트」(월·목 11시)가 그 파일을 갱신한 뒤 이 저장소의
`cooking-data.js`에도 같은 내용을 복사해 push합니다(같은 내용이면 push 생략).

## 설치

1. 안드로이드 **크롬**에서 https://seyeonac4-cell.github.io/cooking/ 열기
2. 오른쪽 위 `⋮` → **홈 화면에 추가** → **설치**
   (화면 구석의 「앱으로 설치」 버튼을 눌러도 됩니다)

한 번 열어 두면 인터넷이 없어도 앱이 열립니다(서비스 워커 캐시).
