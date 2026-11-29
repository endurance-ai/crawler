# kiko.ai 상품 크롤러

kiko.ai의 패션 검색·추천에 쓰는 상품 카탈로그를 구축한다. Fashion Genome의 브랜드 목록에 공식몰 정보를 보강하고, 브랜드 공식몰과 편집숍에서 판매처별 상품을 수집한다.

## 카탈로그 규모

2026년 10월 4일 14:29 KST 기준 운영 DB 집계다. 상품은 판매처별 상품 URL 단위로 세고, 브랜드와 판매처는 적재된 상품에 연결된 값에서 중복을 제거했다.

| 수집 상품 | 이 중 판매 중으로 표시된 상품 | 연결된 브랜드 | 판매처 |
| ---: | ---: | ---: | ---: |
| **277,003개** | **192,064개** | **2,220개** | **772곳** |

## 개발 환경과 사용 기술

| 영역 | 사용 기술 |
| --- | --- |
| 개발·검증 | Node.js 22 이상, TypeScript(ESM), tsx, pnpm 10.33.2. `pnpm typecheck`로 타입을 검사하고 `pnpm test`로 Node.js 테스트를 실행한다. |
| 수집 | 상품 API는 Node.js의 `fetch`로 호출하고, 브라우저 렌더링이 필요한 판매처는 Playwright로 읽는다. |
| 저장 | Supabase JS 클라이언트와 PostgREST로 공유 PostgreSQL에 적재한다. [DB 스키마](https://github.com/endurance-ai/kiko.ai-app/tree/dev/database/migrations) |
| 검색 데이터 | 로컬 Qwen3-VL로 상품 속성을 추출하고 FashionSigLIP으로 이미지 임베딩을 만든다. |
| 운영 | 연구실 Linux 서버의 systemd 타이머가 가격·재고 갱신, 신상품 후보 처리, 카탈로그 생성을 실행한다. [배치 설정](deploy/systemd/lab/) |

로컬에서 등록된 판매처와 수집 엔진을 확인하려면 다음 명령을 실행한다. DB 접속 정보 없이 조회할 수 있다.

```bash
pnpm install --frozen-lockfile
pnpm crawl --list
```

## 상품 크롤러의 수집·갱신과 검색 데이터 생성

공식몰과 편집숍의 상품을 수집해 검색 카탈로그를 만든다. 새 상품은 상세 정보를 검증한 뒤 이미지 속성과 검색 벡터를 생성한다. 이미 등록된 상품은 판매처 목록에서 가격·재고 변화를 추적한다.

```mermaid
flowchart TD
    A["① 상품 수집<br/>온보딩·직접 수집·재수집"] --> B["② 경로별 수집 QC"]
    B -->|검증한 상품 파일| C["③ 상품 QC·적재"]
    R["판매처 목록 갱신"] -->|기존 상품 확인| U["기존 상품의 가격·재고 갱신"]
    R -->|기존 상품 누락| F["목록 완전성 판단·상세 재확인"]
    F -->|재고 판정 가능| U
    R -->|새 상품 발견| Q["신상품 후보 큐"]
    Q -->|기존 브랜드와 일치| C
    C -->|신규 등록·주요 정보 변경| I["④ 대표 이미지 선정·판매처 연결"]
    I --> V["⑤ 상품 속성 추출"]
    V --> E["⑥ 이미지 임베딩"]
    E --> K["⑦ 산출물 QC"]
```

### ①–③ 수집과 품질 검사(QC)

**온보딩과 이력 기반 재수집**은 같은 수집 배치를 쓴다. 새 공식몰은 플랫폼과 한국 판매 여부를 확인해 Cafe24·Shopify 자동 수집 대상을 고른다. 기존 판매처는 수집 이력이 오래된 곳부터 다시 읽는다. 중복을 제거한 뒤 상품이 없거나 거의 모든 가격이 누락된 판매처는 적재에서 제외한다.

**직접 수집**은 판매처 구조에 맞춰 상품을 읽는다. Shopify·Uniqlo는 상품 API, Cafe24는 카테고리 페이지, Imweb·Sixshop은 상점 위젯 데이터, ZARA·Farfetch는 전용 브라우저 엔진을 쓴다. 검증한 상품은 파일로 저장한 뒤 별도로 적재한다. 다중 브랜드 편집숍은 기본적으로 온보딩 경로를 쓴다. 지정한 판매처를 품절 상품까지 재수집할 때는 이번 실행에서 새 파일을 얻었는지 확인하고 적재 전 검사를 거친다. [직접 수집][direct] · [지정 재수집][recollect]

**상품 QC**는 개별 상품의 가격·이미지·카테고리·성별 근거를 검사한다. 공식몰은 등록된 브랜드명을 쓰고 편집숍은 상품에 표시된 브랜드를 기존 브랜드와 대조한다. 분류가 불명확하면 로컬 모델로 보강한 뒤 검증을 통과한 상품만 URL 기준으로 적재한다. 온보딩 배치는 적재 후에도 비표준 카테고리를 한 번 더 점검한다. [온보딩 배치][onboard] · [상품 검증][import]

### 정기 갱신의 세 가지 분기

일괄 갱신은 목록에서 새 상품도 찾고, 순환 갱신은 기존 상품을 확인한다. 안정적인 목록을 제공하지 않는 판매처 중 구조화 데이터 갱신 대상으로 설정된 곳은 저장된 상품 URL을 직접 방문한다. [목록 갱신][refresh]

| 목록 대조 결과 | 다음 동작 |
| --- | --- |
| 기존 상품을 확인함 | 변경된 가격·재고와 마지막 확인 시각을 반영한다. 가격·재고만 바뀌면 여기서 끝난다. |
| 기존 상품이 보이지 않음 | 목록을 오류 없이 끝까지 읽고 기존 상품 확인율이 기준(기본 70%) 이상일 때만 누락을 근거로 품절 처리한다. 부분 수집은 이어서 진행하며, 지원 판매처는 미확인 상품의 상세 페이지에서도 재고를 확인한다. |
| 새 상품을 발견함 | 후보 큐에서 기존 브랜드 하나와 일치하면 상세 정보를 검증해 **③ 상품 QC·적재**로 합류한다. 브랜드가 불분명하면 보류하고, 일시 오류는 재시도하며 적재 기준 미달은 제외한다. |

### ④–⑦ 적재한 상품을 검색 데이터로 변환

| 단계 | 입력과 결과 |
| --- | --- |
| **④ 대표 이미지 선정·판매처 연결** | 대표 이미지를 고르고 카탈로그 상품에 판매처별 가격·재고를 연결한다. 대표 이미지가 바뀌면 이전 이미지의 속성과 임베딩을 무효화해 다시 생성한다. |
| **⑤ 상품 속성 추출** | Qwen3-VL이 대표 이미지에서 색상·패턴·핏을 읽어 검색용 설명과 구조화된 속성(`product_features`)을 만든다. |
| **⑥ 이미지 임베딩** | FashionSigLIP이 대표 이미지 자체를 벡터(`product_embeddings`)로 변환한다. 시각적으로 비슷한 상품을 찾을 때 쓰는 값이다. |
| **⑦ 산출물 QC** | 대표 이미지 선정 기록, 판매처 판매 정보, 대표 색상, 임베딩이 모두 있는지 확인한다. 한 단계에서 오류가 나도 다음 단계를 시도하고, 필수 결과가 빠진 상품은 재시도한다. |

판매처 간 동일 상품 매칭은 산출물 확인 후 별도로 수행한다. 기본 설정에서는 매칭 후보만 산출한다. [카탈로그 처리 순서][catalog] · [이미지 임베딩][embedding]

**별도 수집 결과**로 리뷰와 편집숍 진열 순위가 있다. 리뷰 수집을 켜면 수집에 성공한 리뷰 묶음으로만 기존 리뷰를 교체한다. 지원 편집숍은 카테고리별 진열 순서를 따로 저장하고, What100 순위 배치는 서로 다른 상품 100개를 모두 확인했을 때만 이전 순위를 교체한다. [편집숍 순위 수집][rank]

### 운영에서 확인한 결과

- 목록에 가격이 없어 **42개 판매처의 품절 감지**까지 막힌 사례가 있었다. 가격 누락과 목록 수집 실패를 따로 판정하도록 바꿔, 가격을 읽지 못해도 확인한 재고를 갱신할 수 있게 했다. [갱신 판정 근거][decision]
- 2026년 8월 1일 연구실 서버 이전 후 첫 배치에서 381개 판매처 중 237개를 처리했다. 이 시점에 최근 7일 이내 갱신된 재고 상품 비율은 이전 전 **85.1%에서 93.4%로** 올랐다. [측정 기록][measurement]

브랜드 메타데이터 이관, 가격·이미지·분류 보정, 수집기 점검 등 운영 도구의 진입점은 [명령 목록][commands]과 [도구 디렉터리][tools]에서 확인할 수 있다.

[onboard]: https://github.com/endurance-ai/crawler/blob/68496908325e6e35c5711caf7e01dd8a578fcaa0/tools/onboard-batch.sh
[direct]: https://github.com/endurance-ai/crawler/blob/68496908325e6e35c5711caf7e01dd8a578fcaa0/src/crawl.ts
[recollect]: https://github.com/endurance-ai/crawler/blob/68496908325e6e35c5711caf7e01dd8a578fcaa0/tools/recollect-batch.sh
[refresh]: https://github.com/endurance-ai/crawler/blob/68496908325e6e35c5711caf7e01dd8a578fcaa0/src/refresh-listing.ts
[rank]: https://github.com/endurance-ai/crawler/blob/68496908325e6e35c5711caf7e01dd8a578fcaa0/docs/edit-shop-listings.md
[commands]: https://github.com/endurance-ai/crawler/blob/68496908325e6e35c5711caf7e01dd8a578fcaa0/package.json
[tools]: https://github.com/endurance-ai/crawler/tree/68496908325e6e35c5711caf7e01dd8a578fcaa0/tools
[import]: https://github.com/endurance-ai/crawler/blob/68496908325e6e35c5711caf7e01dd8a578fcaa0/src/lib/prepare-product-for-import.ts
[catalog]: https://github.com/endurance-ai/crawler/blob/68496908325e6e35c5711caf7e01dd8a578fcaa0/src/catalog-pipeline.ts
[embedding]: https://github.com/endurance-ai/ai-server/blob/d8bc9d917f9270bc614255acecd252f618d9a865/scripts/embed_batch_devapp.py
[decision]: https://github.com/endurance-ai/crawler/blob/68496908325e6e35c5711caf7e01dd8a578fcaa0/src/lib/crawl-outcome.ts
[measurement]: https://github.com/endurance-ai/crawler/blob/68496908325e6e35c5711caf7e01dd8a578fcaa0/deploy/lab-server-migration.md#L123-L145

[수집 흐름 원문](docs/crawler-data-flow.md) · [PR #143](https://github.com/endurance-ai/crawler/pull/143)
