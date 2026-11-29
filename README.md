# kiko.ai 상품 크롤러

패션 브랜드 공식몰과 편집숍에서 상품을 수집해 kiko.ai 검색 카탈로그를 만든다. 상품마다 **어느 브랜드의 상품인지**와 **어디서 얼마에 살 수 있는지**를 함께 기록하고, 대표 이미지로 색상·패턴·핏 검색과 유사 상품 검색을 지원한다.

## 브랜드와 판매처

브랜드 목록의 기초 자료는 Fashion Genome v2 엑셀의 `Brand_DB` 시트다. 여기서 브랜드명과 표준 표기, 스타일 분류, 출처 플랫폼을 공유 DB의 `brand_nodes`에 등록한다. 브랜드별 조사로 확인한 공식 홈페이지와 국가 정보를 여기에 보강한다. [브랜드 목록 적재](src/import-brand-nodes.ts) · [공식몰 정보 보강](src/import-brand-enrichment.ts)

| 수집 출처 | 상품을 브랜드에 연결하는 기준 |
| --- | --- |
| 브랜드 공식몰 | 등록된 공식몰 주소에서 쇼핑몰 유형과 한국 판매 여부를 확인한다. Cafe24·Shopify 공식몰은 자동 수집 대상으로 선정할 수 있다. 단일 브랜드 공식몰의 상품에는 판매처 설정에 등록된 브랜드명을 쓴다. |
| 편집숍 | 상품마다 표시된 브랜드명을 기존 브랜드 목록과 대조한다. 예를 들어 슬로우스테디클럽의 `GRAPHPAPER BASIC` 상품은 브랜드를 `Graphpaper`로 연결하고, 구매 URL·가격·재고는 슬로우스테디클럽의 판매 정보로 기록한다. |

## 상품 수집과 갱신

- **처음 수집할 때**는 판매처 구조에 맞춰 상품 목록과 상세 정보를 읽는다. 예를 들어 Shopify에서는 상품 API를, Cafe24에서는 카테고리 페이지를 사용한다. 직접 수집한 결과는 판매처별 파일(`data/<판매처 키>-products.json`)에 저장하고, 브랜드·가격·분류·이미지 검사를 통과한 상품을 구매 URL 기준으로 `products`에 적재한다.
- **정기 갱신할 때**는 판매처 목록을 기존 상품과 대조해 가격·재고를 갱신한다. 신상품도 탐색하는 배치에서는 기존 상품과 연결되지 않은 URL을 후보로 저장한다. 후보의 브랜드가 기존 목록에서 하나로 확인되면 상세 정보를 검증해 적재한다.
- **검색에 쓸 때**는 신규 상품이나 주요 정보가 바뀐 상품의 대표 이미지를 고른다. 여기서 상품 속성(`product_features`)과 유사도 검색용 이미지 임베딩을 만든다. 수집 경로별 분기부터 속성 추출·임베딩·최종 품질 검사(QC)까지의 순서는 [상품 수집·갱신과 검색 데이터 생성](docs/crawler-data-flow.md)에서 볼 수 있다.

## 실행 환경

| 구성 | 역할 |
| --- | --- |
| 크롤러 | Node.js 22 이상, TypeScript, pnpm 10.33.2. 판매처별로 HTTP 요청이나 Playwright 브라우저를 사용한다. |
| 연구실 서버 | systemd 타이머가 가격·재고 갱신, 신상품 후보 처리, 카탈로그 생성을 실행한다. 상품 분류와 이미지 속성 추출에는 로컬 Qwen을, 이미지 임베딩에는 ai-server의 FashionSigLIP 배치를 쓴다. [배치 설정](deploy/systemd/lab/) · [Qwen 연결](docs/qwen-local.md) · [임베딩 배치](https://github.com/endurance-ai/ai-server/blob/dev/scripts/embed_batch_devapp.py) |
| 공유 DB | 크롤러는 PostgREST를 통해 브랜드·상품·판매 정보를 PostgreSQL에 기록한다. 테이블과 관계는 kiko.ai-app에서 관리한다. [DB 스키마](https://github.com/endurance-ai/kiko.ai-app/tree/dev/database/migrations) |

로컬에서 아래 명령을 실행하면 DB 접속 정보 없이 판매처 키, 수집 엔진, 활성 여부를 확인할 수 있다.

```bash
pnpm install --frozen-lockfile
pnpm crawl --list
```

특정 판매처의 수집 방식을 확인하려면 목록에서 찾은 키로 [판매처 설정](src/configs/platforms.ts)을 조회한다. 새 판매처를 연결할 때는 [판매처 추가 가이드](docs/add-platform.md)를 따른다.
