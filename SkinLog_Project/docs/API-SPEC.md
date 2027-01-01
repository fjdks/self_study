# SkinLog REST API 명세 초안

> 원본: [SkinLog - 프로젝트 기획 및 기술 설계](https://app.notion.com/p/4291730a723b8165b514c00949b38217)  
> 상태: 기획·설계 초안. 제안 사항과 확정되지 않은 항목은 구현 전 검증이 필요합니다.

## 8. API 설계 초안

### 공통 규칙

- Base URL: <code>/api/v1</code>
- 요청·응답: JSON
- 인증: Bearer JWT
- 날짜: <code>yyyy-MM-dd</code>
- 시간: ISO 8601
- 공통 응답 구조: <code>success / data / error</code>

### 인증 및 회원

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | /auth/signup | 회원가입 |
| POST | /auth/login | 로그인 |
| POST | /auth/refresh | 토큰 재발급 |
| POST | /auth/logout | 로그아웃 |
| GET | /users/me | 내 정보 조회 |
| PATCH | /users/me | 내 정보 수정 및 사용자가 선택한 피부 타입 저장 |
| POST | /users/me/skin-type-analysis | 피부 사진 업로드 및 AI 피부 타입 추정 요청 |
| GET | /users/me/skin-type-analysis/\{analysisId\} | AI 피부 타입 추정 결과 조회 |
| PATCH | /users/me/skin-type | 피부 타입 최종 선택값 등록·수정 |
| POST | /users/me/skin-type-analysis/consent | 피부 사진 분석 동의 등록 |
| DELETE | /users/me | 회원 탈퇴 |

### 음식 분석

| Method | Endpoint | 설명 |
| --- | --- | --- |
| GET | /foods/search | 음식 검색 |
| GET | /foods/\{foodId\} | 음식 상세 |
| POST | /foods/analyze | 음식 분석 요청 |
| GET | /foods/analyses/\{analysisId\} | 분석 결과 조회 |
| GET | /foods/analyses/history | 분석 이력 조회 |

### 스킨케어

| Method | Endpoint | 설명 |
| --- | --- | --- |
| GET | /skincare/products | 제품 검색·목록 |
| GET | /skincare/products/\{productId\} | 제품 상세 |
| POST | /skincare/products | 제품 등록 |
| POST | /skincare/products/\{productId\}/reviews | 후기 작성 |
| GET | /skincare/products/\{productId\}/reviews | 후기 목록 |
| PATCH | /skincare/products/\{productId\}/reviews/\{reviewId\} | 후기 수정 |
| DELETE | /skincare/products/\{productId\}/reviews/\{reviewId\} | 후기 삭제 |

### 캘린더 및 기록

| Method | Endpoint | 설명 |
| --- | --- | --- |
| GET | /calendar | 캘린더 요약 |
| GET | /calendar/\{date\} | 특정 날짜 기록 조회 |
| POST | /calendar/\{date\}/foods | 섭취 음식 기록 |
| DELETE | /calendar/\{date\}/foods/\{recordId\} | 음식 기록 삭제 |
| GET | /calendar/\{date\}/food-risk-summary | 해당 날짜 음식 위험도 종합 점수 및 음식별 내역 조회 |
| POST | /calendar/\{date\}/water | 물 섭취량 기록 추가 (amountMl) |
| GET | /calendar/\{date\}/water | 해당 날짜 수분 섭취 총량·목표 달성률·개별 기록 조회 |
| DELETE | /calendar/\{date\}/water/\{recordId\} | 물 섭취 기록 삭제 |
| POST | /calendar/\{date\}/skincare | 스킨케어 사용 기록 |
| DELETE | /calendar/\{date\}/skincare/\{recordId\} | 스킨케어 기록 삭제 |
| PUT | /calendar/\{date\}/skin-condition | 피부 상태 기록·수정 |
| GET | /calendar/statistics/weekly | 주간 통계 |
| GET | /calendar/statistics/monthly | 월간 통계 |

### 피부 고민 개인 기록

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | /skin-concerns | 개인 피부 고민 기록 생성 |
| GET | /skin-concerns | 내 피부 고민 기록 목록 |
| GET | /skin-concerns/{recordId} | 내 피부 고민 기록 상세 |
| PATCH | /skin-concerns/{recordId} | 내 피부 고민 기록 수정 |
| DELETE | /skin-concerns/{recordId} | 내 피부 고민 기록 삭제 |

개인 기록은 작성자 본인만 접근할 수 있습니다. 이미지 업로드는 S3 및 Presigned URL 방식을 재사용하는 방향으로 검토합니다. 커뮤니티 공개 게시글은 개인 기록과 별도 리소스로 생성하며, 공개할 내용과 사진을 사용자가 확인·선택해야 합니다.

### 커뮤니티

| Method | Endpoint | 설명 |
| --- | --- | --- |
| GET | /community/posts | 공개 게시글 목록·카테고리 필터·정렬·페이지네이션 |
| POST | /community/posts | 커뮤니티 게시글 작성 |
| GET | /community/posts/{postId} | 게시글 상세 조회 |
| PATCH | /community/posts/{postId} | 본인 게시글 수정 |
| DELETE | /community/posts/{postId} | 본인 게시글 삭제 |
| POST | /community/posts/{postId}/likes | 게시글 공감 |
| DELETE | /community/posts/{postId}/likes | 게시글 공감 취소 |
| GET | /community/posts/{postId}/comments | 댓글 및 대댓글 목록 |
| POST | /community/posts/{postId}/comments | 댓글 작성. 대댓글은 parentCommentId 선택 전달 |
| PATCH | /community/comments/{commentId} | 본인 댓글 수정 |
| DELETE | /community/comments/{commentId} | 본인 댓글 삭제 |
| POST | /community/comments/{commentId}/likes | 댓글 “도움이 돼요” 등록 |
| DELETE | /community/comments/{commentId}/likes | 댓글 “도움이 돼요” 취소 |
| POST | /community/reports | 게시글 또는 댓글 신고 |
| GET | /users/me/community/posts | 내가 작성한 커뮤니티 게시글 |
| GET | /users/me/community/comments | 내가 작성한 댓글 |
| POST | /users/me/blocks/{targetUserId} | 사용자 차단 |
| DELETE | /users/me/blocks/{targetUserId} | 사용자 차단 해제 |
| GET | /users/me/blocks | 내가 차단한 사용자 목록 |

신고 요청은 `targetType(POST / COMMENT)`, `targetId`, `reason`, 선택적 `detail`을 받습니다. 서버는 대상 리소스 존재 여부와 신고 권한을 검증합니다. 차단된 사용자의 게시글·댓글 노출 및 상호작용 정책은 조회 서비스에서 일관되게 적용합니다.

### 마켓

- 마켓: 상품 목록·상세, 가격 이력, 구매 링크 API

### 12.5 API 설계 제안

| Method | Endpoint | 설명 |
| --- | --- | --- |
| PUT | /calendar/\{date\}/sleep | 해당 날짜의 주 수면 기록 생성·수정 |
| GET | /calendar/\{date\}/sleep | 해당 날짜의 수면 기록 및 낮잠 조회 |
| POST | /calendar/\{date\}/sleep/naps | 낮잠 기록 추가 |
| PATCH | /calendar/\{date\}/sleep/naps/\{napId\} | 낮잠 기록 수정 |
| DELETE | /calendar/\{date\}/sleep/naps/\{napId\} | 낮잠 기록 삭제 |
| POST | /calendar/\{date\}/skin-symptoms | 피부 증상 기록 추가 |
| GET | /calendar/\{date\}/skin-symptoms | 해당 날짜의 피부 증상 기록 조회 |
| PATCH | /calendar/\{date\}/skin-symptoms/\{recordId\} | 피부 증상 기록 수정 |
| DELETE | /calendar/\{date\}/skin-symptoms/\{recordId\} | 피부 증상 기록 삭제 |

사진 업로드는 기존 이미지 저장 방식(S3 및 Presigned URL 등)을 재사용하는 방향으로 검토합니다. 날짜별 기록 조회 API(<code>GET /calendar/{date}</code>)에도 수면 및 피부 증상 요약을 포함하도록 응답 스키마를 확장할 수 있습니다.