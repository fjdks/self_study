# SkinLog 데이터베이스 ERD 및 데이터 모델

> 원본: [SkinLog - 프로젝트 기획 및 기술 설계](https://app.notion.com/p/4291730a723b8165b514c00949b38217)  
> 상태: 기획·설계 초안. 제안 사항과 확정되지 않은 항목은 구현 전 검증이 필요합니다.

## 5. 데이터베이스 ERD 초안

기존 28개 테이블에 성분표 이미지 관리용 food\_analysis\_images를 추가한 총 29개 테이블(6개 도메인) 설계 초안입니다. 실제 MVP 구현에서는 핵심 기록·분석 기능부터 만들고 커뮤니티와 마켓은 후순위로 확장하는 것을 권장합니다.

### 5.1 회원 도메인

| 테이블 | 주요 컬럼 및 역할 |
| --- | --- |
| users | id, email, password\_hash, nickname, role, status, created\_at, updated\_at |
| user\_skin\_profiles | id, user\_id(UNIQUE), skin\_type(사용자 최종 선택값), skin\_type\_source(MANUAL / AI\_CONFIRMED), concerns(JSONB), created\_at, updated\_at |
| skin\_type\_analyses | id, user\_id, image\_url, predicted\_skin\_type, confidence, model\_version, status, analyzed\_at, created\_at. AI 피부 타입 추정 이력 |
| skin\_type\_analysis\_consents | id, user\_id, consent\_version, consented\_at, revoked\_at. 피부 사진 분석 동의 이력 |
| refresh\_tokens | id, user\_id, token\_hash(UNIQUE), expires\_at, revoked\_at, created\_at |

### 5.2 식품 및 AI 분석 도메인

| 테이블 | 주요 컬럼 및 역할 |
| --- | --- |
| foods | id, name, category, description, source, created\_at, updated\_at. 브랜드·표준 제공량 컬럼 추가 검토 |
| food\_aliases | id, food\_id, alias. 음식 검색용 별칭 |
| ingredients | id, name(UNIQUE), category, description, created\_at |
| food\_ingredient\_mappings | id, food\_id, ingredient\_id, amount, unit. 음식과 성분 연결 |
| risk\_rule\_sets | id, version(UNIQUE), status, description, created\_at |
| risk\_rule\_items | id, rule\_set\_id, ingredient\_id, weight, description |
| food\_analyses | id, food\_id, rule\_set\_id, risk\_score, evidence\_level, status, model\_name, analysis\_version, description, analyzed\_at |
| food\_analysis\_ingredients | id, analysis\_id, ingredient\_id, detected, evidence\_level, confidence |
| food\_analysis\_requests | id, user\_id, analysis\_id, input\_name, created\_at. 사용자 분석 요청 이력 |
| food\_analysis\_sources | id, analysis\_id, source\_name, source\_url, source\_type, accessed\_at |

### 5.2.1 사용자 성분표 이미지 기반 음식 분석 확장

음식 분석은 두 가지 입력 경로를 지원합니다.

- <b>이미지 미첨부:</b> <code>foods</code>와 <code>food_ingredient_mappings</code>에 저장된 일반 음식의 대표 성분을 바탕으로 분석합니다.
- <b>성분표 이미지 첨부:</b> 사용자가 업로드한 실제 제품의 성분표를 우선 분석합니다. 브랜드별 제품 차이를 반영하기 위한 경로입니다.

성분표 이미지가 제공되면 이미지에서 확인한 제품별 성분 정보를 기본 음식 데이터보다 우선합니다. 이미지에서 확인되지 않은 함량이나 성분을 임의로 추정하지 않습니다. 기본 DB 정보를 보조적으로 사용한 경우에는 제품 이미지에서 확인한 정보와 기본 DB에서 가져온 정보를 출처별로 구분해 표시합니다. 이미지 판독에 실패하면 사용자에게 재업로드를 요청하거나 기본 음식 데이터로 분석할지 선택하도록 합니다.

#### 추가 테이블: food\_analysis\_images

사용자가 분석 요청에 첨부한 이미지와 OCR 처리 결과를 관리합니다. 이미지 파일 자체는 AWS S3에 저장하고 DB에는 객체 경로를 저장합니다.

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| id | BIGINT PK | 이미지 ID |
| request\_id | BIGINT FK | 연결된 분석 요청 ID |
| image\_url | TEXT | S3 객체 경로 |
| image\_type | VARCHAR(30) | INGREDIENT\_LIST / NUTRITION\_FACTS |
| ocr\_text | TEXT | OCR 원문 텍스트 |
| ocr\_status | VARCHAR(20) | PENDING / COMPLETED / FAILED |
| created\_at | TIMESTAMPTZ | 등록 시각 |

#### food\_analysis\_requests 확장

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| brand\_name | VARCHAR(100) | 브랜드명, 선택 입력 |
| product\_name | VARCHAR(200) | 제품명, 선택 입력 |
| has\_image | BOOLEAN | 이미지 첨부 여부 |
| request\_status | VARCHAR(30) | 요청 처리 상태 |

기존 컬럼인 <code>input_name</code>, <code>user_id</code>, <code>analysis_id</code>, <code>created_at</code>은 유지합니다.

#### food\_analysis\_ingredients 확장

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| source\_type | VARCHAR(30) | DEFAULT\_DB / USER\_IMAGE |
| amount | NUMERIC(10,2) | 확인된 함량 |
| unit | VARCHAR(20) | 함량 단위 |
| original\_name | VARCHAR(200) | 원문 성분 표기 |

기존 <code>detected</code>, <code>evidence_level</code>, <code>confidence</code> 컬럼은 유지합니다. <code>confidence</code>는 OCR/AI 성분 추출 신뢰도이며 여드름 발생 확률이 아닙니다.

#### 이미지 기반 분석 처리 흐름

1. 사용자가 음식명, 선택적 브랜드·제품명, 성분표 이미지를 입력합니다.
2. Spring Boot가 요청을 검증하고 <code>food_analysis_requests</code>를 생성합니다.
3. 이미지가 있으면 S3에 저장하고 <code>food_analysis_images</code>에 경로를 기록합니다.
4. OCR로 원문 텍스트를 추출하고 AI가 성분명·함량·단위를 구조화합니다.
5. 추출 결과를 기존 <code>ingredients</code>와 매칭하고 검증합니다.
6. 이미지에서 확인한 성분을 우선 분석에 사용합니다. 이미지가 없으면 일반 음식 DB의 대표 성분을 사용합니다.
7. 서버가 버전 관리되는 위험도 규칙을 적용하고 분석 결과 및 성분 출처를 저장합니다.

원재료명과 영양정보는 서로 다른 데이터입니다. 이미지 유형을 구분해 저장하고, 원재료명 이미지와 영양정보 이미지가 모두 제공되면 각각 추출한 정보를 통합하되 중복·상충 정보는 검증합니다. 확인되지 않은 값은 임의로 채우지 않습니다.

#### MVP 범위와 추후 확장

MVP에서는 분석 요청에 연결된 이미지와 OCR 결과를 저장하는 방식으로 시작합니다. 동일한 브랜드 제품의 분석 결과가 반복 축적되고 제품 식별 필요성이 커지면 별도 <code>food_products</code>, <code>food_product_ingredients</code> 테이블을 추가해 브랜드·제품별 성분 데이터를 재사용하는 방안을 검토합니다. 이 두 테이블은 현재 MVP 확정 테이블이 아니라 추후 확장 제안입니다.

### 5.3 스킨케어 도메인

| 테이블 | 주요 컬럼 및 역할 |
| --- | --- |
| skincare\_products | id, name, brand, category, description, image\_url, created\_at |
| skincare\_ingredients | id, name(UNIQUE), description |
| product\_ingredient\_mappings | id, product\_id, ingredient\_id, ingredient\_order |
| product\_reviews | id, user\_id, product\_id, spreadability\_rating, moisturizing\_rating, oiliness\_rating, irritation\_rating, overall\_rating, content, created\_at, updated\_at |

사용자당 제품별 리뷰를 하나만 허용한다면 <code>UNIQUE(user_id, product_id)</code>를 적용합니다.

### 5.4 캘린더 및 기록 도메인

| 테이블 | 주요 컬럼 및 역할 |
| --- | --- |
| daily\_records | id, user\_id, record\_date, memo, created\_at, updated\_at. 사용자·날짜별 대표 기록 |
| food\_intake\_records | id, daily\_record\_id, food\_id, analysis\_id, quantity, unit, meal\_type, risk\_score\_snapshot, consumed\_at, created\_at |
| skincare\_usage\_records | id, daily\_record\_id, product\_id, usage\_time, used\_at |
| skin\_condition\_records | id, daily\_record\_id(UNIQUE), acne\_level, oiliness\_level, irritation\_level, memo, created\_at, updated\_at |
| water\_intake\_records | id, daily\_record\_id, amount\_ml, consumed\_at, created\_at. 물을 마신 개별 이벤트 기록 |

<code>daily_records</code>는 <code>UNIQUE(user_id, record_date)</code>로 날짜별 중복 생성을 방지합니다.

### 5.5 피부 고민 및 커뮤니티 도메인

개인 피부 고민 기록과 커뮤니티 공개 게시글은 별도 테이블로 관리합니다. 개인 기록을 저장했다고 자동으로 공개되지 않으며, 사용자가 커뮤니티 게시를 명시적으로 선택한 경우에만 `posts`에 공개 게시글을 생성합니다. 두 데이터는 기본적으로 직접 연결하지 않아 개인 기록의 비공개 경계를 명확히 합니다.

| 테이블 | 주요 컬럼 및 역할 |
| --- | --- |
| skin\_concern\_records | id, user\_id, title, content, concern\_type, body\_area, severity, memo, recorded\_at, created\_at, updated\_at. 사용자 본인의 피부 고민 기록 |
| skin\_concern\_images | id, record\_id, image\_url, display\_order, created\_at. 개인 피부 고민 기록 사진 |
| posts | id, user\_id, title, content, category, status, created\_at, updated\_at. 커뮤니티 공개 게시글 |
| post\_images | id, post\_id, image\_url, display\_order, created\_at. 공개 게시글 첨부 사진 |
| comments | id, post\_id, user\_id, parent\_id, content, status, created\_at, updated\_at. parent\_id로 대댓글 표현 |
| post\_likes | id, post\_id, user\_id, created\_at. 게시글 공감, 게시글·사용자 조합 UNIQUE |
| comment\_likes | id, comment\_id, user\_id, created\_at. 댓글 도움 표시, 댓글·사용자 조합 UNIQUE |
| reports | id, reporter\_user\_id, post\_id(NULL 가능), comment\_id(NULL 가능), reason, detail, status, handled\_by(NULL 가능), created\_at, processed\_at. 게시글 또는 댓글 신고 |
| blocks | id, blocker\_user\_id, blocked\_user\_id, created\_at. 사용자 차단, 차단자·차단 대상 조합 UNIQUE |

#### 커뮤니티 데이터 설계 원칙

- `skin_concern_records`는 기본적으로 작성자 본인만 조회·수정·삭제할 수 있습니다. 공개 여부를 게시글 테이블의 단순 플래그로 처리하지 않습니다.
- 커뮤니티 공개를 선택하면 사용자가 공개할 내용을 확인한 후 별도의 `posts` 레코드로 생성합니다. 개인 기록의 메모나 사진이 동의 없이 복사·공개되지 않도록 공개 항목을 명시적으로 선택합니다.
- `skin_concern_images`와 `post_images`를 분리해 개인 사진과 공개 첨부 사진의 접근 권한을 분리합니다. 실제 파일은 S3에 저장하고 DB에는 객체 경로를 저장합니다.
- `comments.parent_id`는 같은 게시글에 속한 댓글만 부모로 지정할 수 있도록 서비스 계층에서 검증합니다. MVP에서는 댓글 1단계 + 대댓글 1단계로 제한하는 것을 권장합니다.
- `reports`는 게시글 또는 댓글 중 정확히 하나만 신고 대상으로 지정합니다. DB CHECK 제약조건으로 두 대상 컬럼 중 하나만 NOT NULL이 되도록 합니다.
- `blocks`는 자기 자신을 차단하지 못하도록 하고, 차단 관계는 피드·댓글 조회 및 상호작용 정책에 반영합니다.
- 삭제·숨김 처리는 신고 대응을 고려해 상태값을 활용하는 소프트 삭제를 우선 검토합니다. 실제 보존 기간과 운영 정책은 서비스 출시 전 확정합니다.
- 댓글의 “도움이 돼요”는 `comment_likes`로 관리하며, 게시글 공감과 별도로 집계합니다.

### 5.6 마켓 도메인

| 테이블 | 주요 컬럼 및 역할 |
| --- | --- |
| market\_products | id, name, brand, image\_url, category |
| product\_prices | id, market\_product\_id, seller\_name, price, collected\_at |
| purchase\_links | id, market\_product\_id, platform, url, is\_active |

## 6. 주요 ERD 관계

### ERD 관계도 (전체 도메인)

아래 다이어그램은 기존 28개 테이블의 핵심 PK/FK 관계를 표현하며, 음식 분석 이미지 확장 관계는 다음 보완 ERD에서 별도로 표시합니다. 컬럼 전체 정의와 타입은 PostgreSQL DDL 단계에서 확정합니다.

```mermaid
erDiagram
    users {
        bigint id PK
        varchar email UK
        varchar nickname UK
    }
    user_skin_profiles {
        bigint id PK
        bigint user_id FK,UK
    }
    refresh_tokens {
        bigint id PK
        bigint user_id FK
    }
    foods {
        bigint id PK
        varchar name
    }
    food_aliases {
        bigint id PK
        bigint food_id FK
        varchar alias
    }
    ingredients {
        bigint id PK
        varchar name UK
    }
    food_ingredient_mappings {
        bigint id PK
        bigint food_id FK
        bigint ingredient_id FK
    }
    risk_rule_sets {
        bigint id PK
        varchar version UK
    }
    risk_rule_items {
        bigint id PK
        bigint rule_set_id FK
        bigint ingredient_id FK
    }
    food_analyses {
        bigint id PK
        bigint food_id FK
        bigint rule_set_id FK
        smallint risk_score
    }
    food_analysis_ingredients {
        bigint id PK
        bigint analysis_id FK
        bigint ingredient_id FK
    }
    food_analysis_requests {
        bigint id PK
        bigint user_id FK
        bigint analysis_id FK
    }
    food_analysis_sources {
        bigint id PK
        bigint analysis_id FK
    }
    skincare_products {
        bigint id PK
        varchar name
        varchar brand
    }
    skincare_ingredients {
        bigint id PK
        varchar name UK
    }
    product_ingredient_mappings {
        bigint id PK
        bigint product_id FK
        bigint ingredient_id FK
    }
    product_reviews {
        bigint id PK
        bigint user_id FK
        bigint product_id FK
    }
    daily_records {
        bigint id PK
        bigint user_id FK
        date record_date
    }
    food_intake_records {
        bigint id PK
        bigint daily_record_id FK
        bigint food_id FK
        bigint analysis_id FK
    }
    skincare_usage_records {
        bigint id PK
        bigint daily_record_id FK
        bigint product_id FK
    }
    skin_condition_records {
        bigint id PK
        bigint daily_record_id FK,UK
    }
    water_intake_records {
        bigint id PK
        bigint daily_record_id FK
        integer amount_ml
        timestamptz consumed_at
    }
    skin_concern_records {
        bigint id PK
        bigint user_id FK
        varchar concern_type
        smallint severity
        timestamptz recorded_at
    }
    skin_concern_images {
        bigint id PK
        bigint record_id FK
        text image_url
    }
    posts {
        bigint id PK
        bigint user_id FK
        varchar title
        varchar category
        varchar status
    }
    post_images {
        bigint id PK
        bigint post_id FK
        text image_url
    }
    comments {
        bigint id PK
        bigint post_id FK
        bigint user_id FK
        bigint parent_id FK
        varchar status
    }
    post_likes {
        bigint id PK
        bigint post_id FK
        bigint user_id FK
    }
    comment_likes {
        bigint id PK
        bigint comment_id FK
        bigint user_id FK
    }
    reports {
        bigint id PK
        bigint reporter_user_id FK
        bigint post_id FK
        bigint comment_id FK
        varchar status
    }
    blocks {
        bigint id PK
        bigint blocker_user_id FK
        bigint blocked_user_id FK
    }
    market_products {
        bigint id PK
        varchar name
    }
    product_prices {
        bigint id PK
        bigint market_product_id FK
    }
    purchase_links {
        bigint id PK
        bigint market_product_id FK
    }

    users ||--o| user_skin_profiles : has
    users ||--o{ refresh_tokens : owns
    users ||--o{ food_analysis_requests : requests
    users ||--o{ product_reviews : writes
    users ||--o{ daily_records : records
    users ||--o{ posts : writes
    users ||--o{ comments : writes
    users ||--o{ post_likes : likes
    users ||--o{ reports : submits

    foods ||--o{ food_aliases : has
    foods ||--o{ food_ingredient_mappings : contains
    ingredients ||--o{ food_ingredient_mappings : mapped
    risk_rule_sets ||--o{ risk_rule_items : contains
    ingredients ||--o{ risk_rule_items : evaluated_by
    foods ||--o{ food_analyses : analyzed
    risk_rule_sets ||--o{ food_analyses : applied
    food_analyses ||--o{ food_analysis_ingredients : detects
    ingredients ||--o{ food_analysis_ingredients : identified
    food_analyses o|--o{ food_analysis_requests : result_for
    food_analyses ||--o{ food_analysis_sources : cites

    skincare_products ||--o{ product_ingredient_mappings : contains
    skincare_ingredients ||--o{ product_ingredient_mappings : mapped
    skincare_products ||--o{ product_reviews : receives

    daily_records ||--o{ food_intake_records : includes
    foods ||--o{ food_intake_records : consumed
    food_analyses o|--o{ food_intake_records : snapshot_source
    daily_records ||--o{ skincare_usage_records : includes
    skincare_products ||--o{ skincare_usage_records : used
    daily_records ||--o| skin_condition_records : tracks
    daily_records ||--o{ water_intake_records : logs

    users ||--o{ skin_concern_records : records
    skin_concern_records ||--o{ skin_concern_images : attaches
    posts ||--o{ post_images : attaches
    posts ||--o{ comments : has
    comments o|--o{ comments : parent_reply
    posts ||--o{ post_likes : receives
    comments ||--o{ comment_likes : receives
    posts ||--o{ reports : reported
    comments ||--o{ reports : reported
    users ||--o{ blocks : blocks
    users ||--o{ blocks : is_blocked

    market_products ||--o{ product_prices : has_price_history
    market_products ||--o{ purchase_links : has_links
```

#### ERD 해석 시 주의할 점

- <code>food_ingredient_mappings</code>와 <code>product_ingredient_mappings</code>는 음식·제품과 성분의 다대다 관계를 풀어주는 연결 테이블입니다.
- <code>food_analysis_requests.analysis_id</code>와 <code>food_intake_records.analysis_id</code>는 분석 결과가 아직 없을 수 있어 선택적 FK로 설계했습니다.
- <code>food_intake_records.risk_score_snapshot</code>은 분석 결과의 현재 점수를 단순 참조하는 대신, 섭취 기록 당시의 점수를 보존하기 위한 값입니다.
- <code>daily_records</code>는 사용자별 날짜당 한 건이며, 그 아래 여러 음식 섭취·스킨케어 사용 이벤트가 연결됩니다.
- <code>comments.parent_id</code>는 같은 comments 테이블을 참조해 대댓글 구조를 표현합니다.
- <code>skin_condition_records</code>는 하루에 한 건만 기록하도록 1:0..1 관계로 설계했습니다.
- users 1 : 0..1 user\_skin\_profiles
- users 1 : N refresh\_tokens
- foods 1 : N food\_aliases
- foods N : M ingredients (food\_ingredient\_mappings 경유)
- foods 1 : N food\_analyses
- food\_analyses 1 : N food\_analysis\_ingredients
- users 1 : N food\_analysis\_requests
- food\_analyses 1 : N food\_analysis\_sources
- risk\_rule\_sets 1 : N risk\_rule\_items
- skincare\_products 1 : N product\_reviews
- users 1 : N product\_reviews
- skincare\_products N : M skincare\_ingredients (product\_ingredient\_mappings 경유)
- users 1 : N daily\_records
- daily\_records 1 : N food\_intake\_records
- daily\_records 1 : N skincare\_usage\_records
- daily\_records 1 : 0..1 skin\_condition\_records
- users 1 : N posts, comments, post\_likes, reports
- posts 1 : N comments, post\_likes, reports
- comments는 parent\_id 자기 참조로 대댓글을 지원
- market\_products 1 : N product\_prices, purchase\_links

### 음식 분석 ERD 확장 관계

기존 전체 ERD에 아래 테이블과 관계를 추가합니다. 기존 28개 테이블에 <code>food_analysis_images</code>가 추가되어 현재 설계 초안은 총 29개 테이블입니다. <code>food_products</code>와 <code>food_product_ingredients</code>는 추후 확장 후보이며 현재 테이블 수에는 포함하지 않습니다.

```mermaid
erDiagram
    food_analysis_requests {
        bigint id PK
        bigint user_id FK
        bigint analysis_id FK
        varchar input_name
        varchar brand_name
        varchar product_name
        boolean has_image
        varchar request_status
    }
    food_analysis_images {
        bigint id PK
        bigint request_id FK
        text image_url
        varchar image_type
        text ocr_text
        varchar ocr_status
        timestamptz created_at
    }
    food_analysis_ingredients {
        bigint id PK
        bigint analysis_id FK
        bigint ingredient_id FK
        boolean detected
        varchar source_type
        numeric amount
        varchar unit
        varchar original_name
        numeric confidence
    }
    food_analysis_requests ||--o{ food_analysis_images : attaches
```

- <code>food_analysis_images.request_id</code>는 <code>food_analysis_requests.id</code>를 참조합니다.
- <code>food_analysis_ingredients.source_type</code>은 성분 정보의 출처를 <code>DEFAULT_DB</code> 또는 <code>USER_IMAGE</code>로 구분합니다.
- <code>food_analysis_images.image_type</code>은 원재료명 이미지와 영양정보 이미지를 구분합니다.
- 이미지 파일은 S3에 저장하고 DB에는 S3 객체 경로 및 OCR 처리 결과를 저장합니다.
- 성분표 이미지가 있으면 이미지에서 확인된 제품별 성분을 우선 사용합니다. 이미지에 없는 정보는 임의로 추정하지 않으며, 기본 DB 정보를 보조적으로 사용했다면 출처를 구분합니다.

#### 음식 분석 API 요청 방식 보완

<code>POST /foods/analyze</code>는 이미지 미첨부 요청과 이미지 첨부 요청을 모두 지원하도록 설계합니다. 이미지 첨부 시에는 <code>multipart/form-data</code> 업로드 또는 S3 Presigned URL 업로드 방식을 사용할 수 있습니다. 이미지 파일은 S3에 보관하고 분석 요청에는 이미지 메타데이터를 연결합니다. OCR 실패 시 기본 음식 분석으로 자동 대체하지 않고 사용자에게 재업로드 또는 기본 데이터 분석 선택을 안내합니다.

## 7. 주요 제약조건 및 인덱스

### 제약조건

- [users.email](http://users.email), users.nickname UNIQUE
- user\_skin\_profiles.user\_id UNIQUE
- food\_aliases(food\_id, alias) UNIQUE
- food\_ingredient\_mappings(food\_id, ingredient\_id) UNIQUE
- risk\_rule\_sets.version UNIQUE
- risk\_rule\_items(rule\_set\_id, ingredient\_id) UNIQUE
- food\_analyses.risk\_score는 NULL 또는 1\~10
- food\_analysis\_ingredients(analysis\_id, ingredient\_id) UNIQUE
- daily\_records(user\_id, record\_date) UNIQUE
- food\_intake\_records.quantity > 0
- food\_intake\_records.risk\_score\_snapshot은 NULL 또는 1\~10
- water\_intake\_records.amount\_ml > 0
- skin\_condition\_records.daily\_record\_id UNIQUE
- 각 제품 후기 평점은 1\~5
- post\_likes(post\_id, user\_id) UNIQUE
- comment\_likes(comment\_id, user\_id) UNIQUE
- blocks(blocker\_user\_id, blocked\_user\_id) UNIQUE, blocker\_user\_id <> blocked\_user\_id
- reports는 post\_id와 comment\_id 중 정확히 하나만 NOT NULL
- skin\_concern\_records.severity는 정의된 범위(예: 1~5)만 허용
- comments.parent\_id가 지정되면 부모 댓글과 자식 댓글의 post\_id가 같아야 함(서비스 계층 검증)

### 인덱스 제안

- users(email)
- foods(name), food\_aliases(alias)
- food\_analysis\_requests(user\_id, created\_at)
- daily\_records(user\_id, record\_date)
- food\_intake\_records(daily\_record\_id)
- water\_intake\_records(daily\_record\_id, consumed\_at)
- skincare\_usage\_records(daily\_record\_id)
- product\_reviews(product\_id, created\_at)
- posts(status, created\_at)
- posts(category, status, created\_at)
- comments(post\_id, created\_at)
- comments(parent\_id, created\_at)
- skin\_concern\_records(user\_id, recorded\_at)
- post\_likes(post\_id), comment\_likes(comment\_id)
- reports(status, created\_at)
- blocks(blocker\_user\_id), blocks(blocked\_user\_id)

PostgreSQL 기본 B-tree 인덱스를 우선 사용하고, 음식명 부분 검색이 필요해지면 pg\_trgm 도입을 검토합니다.