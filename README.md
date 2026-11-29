# kiko.ai 상품 크롤러

패션 브랜드 공식몰과 편집숍에서 상품을 수집해 kiko.ai 검색 카탈로그를 만든다. 새 상품은 브랜드·가격·분류·이미지를 검증한 뒤 공유 PostgreSQL에 적재한다. 이후에는 판매처 목록에서 가격과 재고를 갱신하고, 처음 발견한 상품은 후보 큐에서 따로 검증한다.

대표 이미지 선정, 상품 속성 추출, 이미지 임베딩과 품질 검사(QC)까지의 실행 순서는 [상품 수집·갱신과 검색 데이터 생성](docs/crawler-data-flow.md)에 정리되어 있다.

## 로컬에서 시작하기

Node.js 22 이상과 pnpm 10.33.2를 사용한다. 저장소 루트에서 다음 두 명령을 실행하면 등록된 판매처의 키, 엔진 유형, 활성 상태를 확인할 수 있다. 목록 조회는 DB 접속 정보 없이 실행할 수 있다.

```bash
pnpm install --frozen-lockfile
pnpm crawl --list
```

Playwright 기반 판매처를 수집할 때는 `pnpm exec playwright install chromium`으로 브라우저를 설치한다. ZARA·Farfetch의 기본 Chrome 채널을 사용할 때는 `pnpm exec playwright install chrome`으로 준비한다.

## 작업별 진입점

아래 `KEY`에는 목록에서 확인한 판매처 키를 넣는다.

| 작업 | 명령 | 결과 |
| --- | --- | --- |
| 판매처 점검 | `pnpm crawl --probe=KEY` | 대상 사이트에 접속해 상품 목록이나 API 응답 구조를 확인한다. |
| 상품 직접 수집 | `pnpm crawl --site=KEY` | 검증한 상품을 `data/KEY-products.json`에 저장한다. DB 연결이 설정되어 있으면 수집 상태와 실행 이력도 기록할 수 있다. |
| 상품 적재 | `pnpm import:products --site=KEY` | 해당 파일을 읽어 상품 URL을 기준으로 공유 DB의 상품을 추가하거나 갱신한다. |
| 가격·재고 갱신 | `pnpm refresh --site=KEY` | 확인한 기존 상품을 갱신하고 새 상품을 후보 큐에 넣는다. |
| 신상품 후보 처리 | `pnpm refresh:candidates --platform=KEY` | 기존 브랜드와 일치하는 후보를 검증해 적재한다. |

상품 적재와 후보 처리에는 PostgREST 접속 정보(`DB_URL`, `DB_TOKEN`)와 로컬 Qwen이 필요하다. 로컬 접속 정보는 `.env.local`에 두고, 적재 전 `pnpm smoke:qwen`으로 모델 응답을 확인한다. [Qwen 연결 설정](docs/qwen-local.md)

## 개발과 운영

판매처 설정은 [플랫폼 레지스트리](src/configs/platforms.ts), 수집 진입점은 [src/crawl.ts](src/crawl.ts)에 있다. 사이트별 차이는 설정과 [파서](src/lib/parsers/)에서 관리한다. 변경 후에는 타입 검사와 테스트를 실행한다.

```bash
pnpm typecheck
pnpm test
```

| 찾는 내용 | 문서·코드 |
| --- | --- |
| 판매처 추가와 브랜드 온보딩 | [플랫폼 추가](docs/add-platform.md) · [신규 브랜드 선정](tools/daily-onboard.sh) · [일괄 수집·적재](tools/onboard-batch.sh) |
| 가격 판정과 정기 갱신 | [가격 수집 기준](docs/pricing-operations.md) · [순환 갱신](docs/refresh-rolling.md) · [연구실 서버 배치 설정](deploy/systemd/lab/) |
| 검색 카탈로그와 편집숍 진열 순서 | [카탈로그 배치](src/catalog-pipeline.ts) · [편집숍 순위 수집](docs/edit-shop-listings.md) |
| 연동 저장소 | [kiko.ai-app의 공유 DB 스키마](https://github.com/endurance-ai/kiko.ai-app/tree/dev/database/migrations) · [ai-server의 이미지 임베딩 배치](https://github.com/endurance-ai/ai-server/blob/dev/scripts/embed_batch_devapp.py) |
