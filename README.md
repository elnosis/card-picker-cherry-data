# card-picker-cherry-data

카드 피커 체리 안드로이드 앱이 원격으로 내려받는 공개 정적 데이터입니다.

- `sms-rules.json` — 카드사 이용 안내 문자의 발신번호·키워드·파싱 정규식
- `benefits-manifest.json` — 혜택 데이터 버전과 파일 목록
- `card-benefits.csv` — 카드 상품 혜택 (제공=카드)
- `membership-benefits.csv` — 멤버십 혜택 (제공=멤버십사)
- `issuer-benefits.csv` — 카드사 혜택 (제공=카드사)
- `brand-benefits.csv` — 브랜드 혜택 (제공=브랜드)

GitHub Pages:
- https://elnosis.github.io/card-picker-cherry-data/sms-rules.json
- https://elnosis.github.io/card-picker-cherry-data/benefits-manifest.json
- https://elnosis.github.io/card-picker-cherry-data/card-benefits.csv
- https://elnosis.github.io/card-picker-cherry-data/membership-benefits.csv
- https://elnosis.github.io/card-picker-cherry-data/issuer-benefits.csv
- https://elnosis.github.io/card-picker-cherry-data/brand-benefits.csv

CSV는 앱의 카드 혜택 CSV와 같은 17열 형식이며, 파일마다 `제공` 값이 하나로 고정됩니다.

`card-benefits.csv`의 마지막 `연결 혜택` 열에는 그 카드에 함께 표시할 카드사·브랜드 혜택 상품을 적습니다(여러 개는 `|`로 구분).
앱은 이 열에 적힌 상품만 자동으로 연결하며, 앱 화면에서 따로 연결할 필요가 없습니다.
- `신세계이마트 삼성카드 SFC 2` → `SFC`
- `THE 1 스카이패스` → `아멕스 Platinum Elite`
- 국내 브랜드가 `BC카드`인 카드 → `페이북`
