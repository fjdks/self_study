# SkinLog

여드름 및 피부 관리 기록을 돕는 개인 포트폴리오 프로젝트입니다.

## 프로젝트 소개

음식 섭취, 스킨케어 제품 사용, 피부 상태와 생활 습관을 기록하고, 여드름 관련 성분 정보를 바탕으로 음식·제품 정보를 분석할 수 있는 서비스를 구현합니다.

> 본 서비스는 의료 진단이나 치료를 제공하지 않으며, 기록과 참고 정보를 제공하는 것을 목표로 합니다.

## 기술 스택

| 영역 | 기술 |
|---|---|
| Mobile | Flutter, Dart |
| Backend | Java 21, Spring Boot 3.x |
| Security | Spring Security, JWT |
| ORM | Spring Data JPA |
| Database | PostgreSQL |
| AI 활용 | OCR 및 성분 정보 추출·구조화 보조 |

## 주요 기능

- 음식별 여드름 관련 위험 요인 분석
- 식사 및 수분 섭취 기록
- 스킨케어 루틴 및 제품 리뷰
- 피부 상태와 증상 기록
- 수면 습관 기록
- 캘린더 기반 기록 조회

## 저장소 구조

```text
SkinLog_Project/
├── README.md
├── .gitignore
├── docs/       # 기획 및 기술 설계 문서
├── design/     # Penpot 원본 및 디자인 미리보기
├── frontend/   # Flutter 앱
├── backend/    # Spring Boot API 서버
└── test/       # 테스트 관련 자료
```

## 개발 진행 현황

- [x] GitHub 저장소 내 프로젝트 디렉터리 생성
- [ ] 기획 문서 정리
- [ ] UI/UX 디자인 정리
- [ ] ERD 및 API 명세 확정
- [ ] Flutter 앱 구현
- [ ] Spring Boot 서버 구현
- [ ] 테스트 및 개선

## 문서 및 디자인

- [기획 및 설계 문서](docs/README.md)
- [디자인 자료](design/README.md)

## 개발 및 보안 원칙

- 주요 설계 결정과 변경 사항을 문서로 남깁니다.
- 기능 구현 단위로 커밋을 구분합니다.
- API 키, 비밀번호, JWT Secret 등 민감정보는 저장소에 커밋하지 않습니다.
- AI 분석 결과는 참고 정보로 제공하며 의학적 진단으로 표현하지 않습니다.
