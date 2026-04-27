# Spring REST API Boilerplate

Spring Boot 기반의 멀티 모듈 REST API 보일러플레이트입니다. 실무에서 바로 활용 가능한 공통 구성 요소들을 모듈화하여 제공합니다.

## 기술 스택

| 분류 | 기술 |
|------|------|
| Framework | Spring Boot 3.4.1 |
| Language | Java 17 |
| Build | Gradle (Multi-Module) |
| Database | MySQL 8.0 |
| ORM | Spring Data JPA / Hibernate |
| Security | Spring Security 6 (Stateless) |
| API Docs | SpringDoc OpenAPI / Swagger UI |
| Mapping | MapStruct 1.6.3 |
| HTTP Client | RestClient, WebClient (WebFlux) |
| Email | JavaMailSender + Thymeleaf |
| SQL Logging | P6Spy |

---

## 모듈 구조

```
spring-rest-api-boiler-plate/
├── module-api/          # REST API 진입점 (bootable)
├── module-common/       # 공통 유틸리티 및 핵심 컴포넌트
└── module-infra/        # 인프라 모듈
    ├── email/           # 이메일 발송
    ├── file/            # 로컬 파일 스토리지
    └── http-client/     # HTTP 클라이언트 헬퍼
```

### module-api

REST API 서버의 진입점 모듈입니다. 아래 기능을 포함합니다.

- **CRUD 예제**: `SampleEntity` 기반의 완전한 CRUD API 구현체
- **Swagger 문서**: SpringDoc OpenAPI 자동 생성
- **Security**: Stateless JWT 대응 보안 설정 (CORS, CSRF 비활성화)
- **JPA Auditing**: `BaseEntity`를 통한 생성/수정 시각 및 사용자 자동 기록
- **SQL 로깅**: P6Spy 커스텀 포매터를 통한 쿼리 로그

### module-common

API 모듈에서 공통으로 사용하는 핵심 컴포넌트를 제공합니다.

- **ResponseWrapper**: 공통 API 응답 포맷 (record 기반)
- **GlobalExceptionHandler**: 전역 예외 처리
- **RequestContextInterceptor**: 요청마다 고유 ID(UUID) 할당
- **유틸리티**: `ReqContextUtils`, `ResponseUtils`, `IpUtils`, `UuidUtils`

### module-infra

외부 시스템 연동을 위한 인프라 모듈입니다.

| 서브 모듈 | 설명 |
|-----------|------|
| `file` | `StorageHelper` 인터페이스 + `LocalStorageHelper` 구현체 (업로드/다운로드/삭제) |
| `email` | `MailSender` 인터페이스 + `JavaEmailSender` 구현체 (HTML 메일, CC/BCC 지원) |
| `http-client` | `WebClientHelper`, `RestClientHelper`, HTTP Interface 예제 |

---

## API 응답 포맷

모든 API 응답은 아래 공통 포맷을 사용합니다.

```json
{
  "statusCode": "OK",
  "status": 200,
  "data": { },
  "timestamp": "2025-01-01 12:34:56:789",
  "requestId": "uuid-string"
}
```

---

## 샘플 API 엔드포인트

Base Path: `/api/v1/samples`

| Method | Path | 설명 |
|--------|------|------|
| `GET` | `/api/v1/samples/{id}` | 단건 조회 |
| `GET` | `/api/v1/samples` | 전체 조회 |
| `POST` | `/api/v1/samples` | 생성 (201 반환) |
| `PUT` | `/api/v1/samples/{id}` | 수정 |
| `DELETE` | `/api/v1/samples/{id}` | 삭제 |
| `POST` | `/api/v1/samples/upload` | 파일 업로드 (multipart/form-data) |
| `GET` | `/api/v1/samples/exception` | 예외 처리 테스트 |
| `GET` | `/api/v1/samples/custom/exception` | 커스텀 예외 테스트 |

> Admin 전용: `POST/PUT/DELETE /api/*/system/**` 경로는 관리자 권한 필요

---

## 시작하기

### 사전 요구사항

- Java 17
- Docker (로컬 MySQL 실행 시)

### 로컬 환경 실행

**1. MySQL 실행 (Docker)**

```bash
cd module-api/compose
docker compose -f test-db-docker-compose.yml up -d
```

| 항목 | 값 |
|------|-----|
| Host | localhost:33062 |
| Database | test_db |
| User | devuser / devpass123 |

**2. 애플리케이션 실행**

```bash
./gradlew :module-api:bootRun
```

기본 프로파일은 `local`이며, `application-local.yml` 설정을 사용합니다.

**3. API 문서 확인**

```
http://localhost:8080/swagger-ui.html
```

### 빌드

```bash
./gradlew build
```

---

## 주요 설정

### 보안 (Spring Security)

- 세션 비사용 (STATELESS)
- CSRF 비활성화
- CORS: `http://localhost:3000` 허용 (로컬 개발 환경)
- 공개 경로: `/actuator/**`, `/swagger-ui/**`, `/v3/api-docs/**`, `/error`

### 데이터베이스 감사 (JPA Auditing)

`BaseEntity`를 상속하면 아래 필드가 자동으로 관리됩니다.

| 필드 | 설명 |
|------|------|
| `regUserId` | 생성자 ID |
| `regDatetime` | 생성 일시 |
| `updaterId` | 수정자 ID |
| `updateDatetime` | 수정 일시 |

### SQL 로깅 (P6Spy)

로컬 개발 환경에서 모든 SQL 쿼리와 실행 시간을 포매팅하여 출력합니다.

---

## 디렉토리 구조 (상세)

```
module-api/src/main/java/com/kjung/boilerplate/moduleapi/
├── ModuleApiApplication.java
├── core/
│   ├── config/
│   │   ├── swagger/        # Swagger 설정
│   │   └── security/       # Spring Security 설정
│   ├── jpa/                # JPA Auditing 설정
│   ├── mapStruct/          # MapStruct 설정
│   ├── log/p6spy/          # P6Spy SQL 포매터
│   ├── exception/          # 커스텀 예외
│   └── base/               # BaseEntity, 공통 DTO
└── sample/                 # CRUD 예제 구현체
    ├── controller/
    ├── service/
    ├── entity/
    ├── dto/
    ├── mapStruct/
    └── repository/

module-common/src/main/java/com/kjung/boilerplate/modulecommon/
└── core/
    ├── response/           # ResponseWrapper (record)
    ├── exception/          # GlobalExceptionHandler, BaseException
    ├── interceptor/        # RequestContextInterceptor
    ├── vo/                 # ReqContextVo, ErrorVo
    ├── utils/              # 공통 유틸리티
    ├── config/             # WebMvcConfig
    ├── constants/          # RequestAttributeKey
    └── base/               # AbstractController
```

---

## License

Apache License 2.0
