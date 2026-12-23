# SkinLog 시스템 아키텍처

> 원본: [SkinLog - 프로젝트 기획 및 기술 설계](https://app.notion.com/p/4291730a723b8165b514c00949b38217)  
> 상태: 기획·설계 초안. 제안 사항과 확정되지 않은 항목은 구현 전 검증이 필요합니다.

## 3. 기술 스택 제안

| 영역 | 기술 | 선택 이유 |
| --- | --- | --- |
| 모바일 | Flutter / Dart | Android와 iOS를 하나의 코드베이스로 개발 |
| 백엔드 | Java 21, Spring Boot 3.x | 기존 Java/Spring 학습 경험 활용 및 포트폴리오 적합성 |
| 인증 | Spring Security, JWT | API 인증 및 접근 제어 |
| ORM | Spring Data JPA / Hibernate | 도메인 중심 데이터 접근 |
| DB | PostgreSQL | 관계형 데이터와 JSONB 지원 |
| AI 연동 | OpenAI API, Spring AI 또는 OpenAI Java SDK | 음식 정보 추출 및 설명 생성 |
| 이미지 | AWS S3 | 제품 및 사용자 이미지 저장 |
| API 문서 | Swagger / OpenAPI | API 명세 및 테스트 |
| 테스트 | JUnit 5, Mockito | 서비스·도메인 단위 테스트 |
| 배포 | Docker, AWS | 재현 가능한 실행 환경 및 배포 |

### 아키텍처 방향

### 시스템 아키텍처 구성도

아래는 현재 제안한 기술 스택을 기준으로 한 논리 아키텍처입니다. 초기에는 Spring Boot 애플리케이션 하나 안에서 도메인 모듈을 분리하고, 외부 AI·파일 저장소만 외부 연동으로 둡니다.

```mermaid
flowchart TB
    U[사용자]
    subgraph CLIENT[Mobile Client]
      APP[Flutter App<br/>Android / iOS]
    end
    subgraph CLOUD[AWS 또는 배포 환경]
      API[Spring Boot REST API<br/>/api/v1]
      SEC[Spring Security<br/>JWT 인증·인가]
      subgraph MODULES[Modular Monolith - Domain Modules]
        USER[User Module]
        FOOD[Food & AI Analysis Module]
        SKIN[Skincare Module]
        CAL[Calendar & Record Module]
        COMM[Community Module]
        MARKET[Market Module]
      end
      DB[(PostgreSQL)]
      S3[(Object Storage<br/>AWS S3)]
    end
    AI[External AI API<br/>OpenAI]
    U --> APP
    APP -->|HTTPS / JSON| API
    API --> SEC
    SEC --> USER
    SEC --> FOOD
    SEC --> SKIN
    SEC --> CAL
    SEC --> COMM
    SEC --> MARKET
    USER --> DB
    FOOD --> DB
    SKIN --> DB
    CAL --> DB
    COMM --> DB
    MARKET --> DB
    FOOD -->|음식 정보 추출·설명 요청| AI
    SKIN -->|이미지 업로드·조회| S3
    APP -->|Presigned URL 방식 검토| S3
```

#### 주요 요청 흐름

1. Flutter 앱이 HTTPS로 Spring Boot API를 호출합니다.
2. Spring Security가 JWT를 검증하고 사용자 권한을 확인합니다.
3. 요청을 해당 도메인 모듈(User, Food, Skincare, Calendar 등)로 전달합니다.
4. 각 모듈은 PostgreSQL을 통해 데이터를 조회·저장합니다.
5. 음식 분석 모듈은 필요한 경우 외부 AI API를 호출하되, 최종 위험도 점수는 서버의 규칙 엔진에서 계산합니다.
6. 이미지 파일은 애플리케이션 DB에 직접 저장하지 않고 S3 같은 객체 스토리지에 저장합니다.

<b>설계 원칙:</b> 모듈 간에는 명확한 서비스 인터페이스를 사용하고, 초기에는 하나의 애플리케이션·배포 단위로 운영합니다. 트래픽이나 독립 배포 필요성이 생기면 특정 모듈의 분리를 검토합니다.

초기에는 MSA보다 <b>모듈형 모놀리식(Modular Monolith)</b> 구조를 권장합니다. 1인 개발에서 배포·운영 복잡도를 줄이면서 도메인 경계를 분리할 수 있습니다.

예상 패키지 구조:

```javascript
com.skinlog
├── global
│   ├── config
│   ├── security
│   ├── exception
│   ├── response
│   └── util
├── domain
│   ├── user
│   ├── food
│   │   └── ai
│   ├── skincare
│   ├── calendar
│   ├── community
│   └── market
└── SkinLogApplication.java
```