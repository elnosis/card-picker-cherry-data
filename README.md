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

## CSV 열

CSV는 앱의 카드 혜택 CSV와 같은 형식이며, 파일마다 `제공` 값이 하나로 고정됩니다.

- `card-benefits.csv` — 18열 (`카드명,실적,혜택명,할인유형,할인율또는금액,한도,통합 한도,옵션,발급처,국내 브랜드,글로벌 브랜드,제공,기간,실적산정기간,등급,대상업체,연결 혜택,실적미포함`)
- `membership-benefits.csv` — 16열 (카드 상품과 같고 `연결 혜택` 열이 없음)
- `issuer-benefits.csv` · `brand-benefits.csv` — 13열 (`카드명,실적,혜택명,할인유형,할인율또는금액,한도,통합 한도,옵션,제공,기간,실적산정기간,등급,대상업체`)

카드사·브랜드 혜택 파일에는 `발급처`·`국내 브랜드`·`글로벌 브랜드` 열을 두지 않습니다.
카드명 자체가 카드사·브랜드 이름이라서, 그 열을 넣으면 앱의 내 카드 관리에서 `페이북 [BC카드] [BC카드]`처럼
라벨이 두 번 붙습니다. 카드사·브랜드 혜택은 `card-benefits.csv`의 `연결 혜택` 열로만 연결합니다.

## 연결 혜택

`card-benefits.csv`의 `연결 혜택` 열에는 그 카드에 함께 표시할 카드사·브랜드 혜택 상품을 적습니다(여러 개는 `|`로 구분).
앱은 이 열에 적힌 상품만 자동으로 연결하며, 앱 화면에서 따로 연결할 필요가 없습니다.
- `신세계이마트 삼성카드 SFC 2` → `SFC`
- `THE 1 스카이패스` → `아멕스 Platinum Elite`
- 국내 브랜드가 `BC카드`인 `MG 더나은 체크카드` → `페이북`

## 실적미포함

`card-benefits.csv`의 마지막 `실적미포함` 열은 그 혜택으로 결제한 이용 금액이 전월 실적에서 빠지는지를 적습니다.
- `예` — 이용 금액 전체가 실적에서 제외 (예: `모니모카드` 전체, `신세계이마트 삼성카드 SFC 2`의 `대중교통 할인`·`이동통신 자동결제 할인`)
- `일부` — 가맹점에 따라 제외 (예: `롯데마트 삼성카드`의 `아파트 관리비·통신요금 할인` — 관리비는 제외, 통신요금은 포함)
- `아니오` — 실적에 포함 (그 외 모든 혜택)

앱은 이 값을 읽어, `카드 이용 내역 상세`의 `혜택 사용 내역에 등록하기`로 혜택을 등록할 때 그 이용 내역의 `실적 미포함`을 자동으로 맞춥니다.

## 페이북 / 페이북 VIP

`brand-benefits.csv`에서 페이북을 일반(`페이북`)과 프리미엄(`페이북 VIP`)으로 나눠 둡니다.
VIP 여부는 카드 상품 자체의 속성이므로 `등급` 열을 쓰지 않고, `card-benefits.csv`의 `연결 혜택`에 적어 구분합니다.
- 일반 BC카드 → `페이북`
- VIP BC카드 → `페이북|페이북 VIP`
