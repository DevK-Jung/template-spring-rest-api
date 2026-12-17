# Spring REST API Boilerplate

Spring Boot 4 기반 REST API 템플릿입니다. **공통 설정과 인프라 기능을 라이브러리 모듈로 만들어 두고, 앱마다 필요한 모듈만 골라 쓰는** Gradle 멀티모듈 구조입니다.
보안 기본 차단, 표준 에러 포맷(RFC 9457), Flyway 마이그레이션, 요청 추적, Testcontainers 통합 테스트를 기본으로 갖추고 있습니다.

## 기술 스택
| 분류 | 기술 |
|---|---|
| Language | Java 25 (LTS) |
| Framework | Spring Boot 4.1.3 (Spring Framework 7, Security 7, Hibernate 7, Jackson 3) |
| Architecture | Gradle 멀티모듈(apps + libs, AutoConfiguration), 앱 내부는 Spring Modulith 2.1 로 경계 검증 |
| Build | Gradle 9.9 (buildSrc 컨벤션 플러그인, 버전 카탈로그 `gradle/libs.versions.toml`), Spotless (palantir-java-format) |
| DB | MySQL 8.4, Spring Data JPA, Flyway |
| API Docs | springdoc-openapi 3.2 (Swagger UI) |
| Mapping | MapStruct 1.6, Lombok |
| HTTP Client | HTTP Interface (`@ImportHttpServices`) on RestClient |
| Test | JUnit 6, AssertJ, Mockito, MockMvcTester, Testcontainers 2 |
| Local Dev | Spring Boot Docker Compose 지원, P6Spy |

## 구조
```
apps/                         실행 가능한 앱 (각자 필요한 libs 만 의존)
├── api-sample                CRUD 참조 앱: common 3종 + infra 3종 모두 사용  ← 새 기능은 sample 패키지를 복사
└── minimal-sample            최소 앱: common:web 만 사용 (DB, 보안 없음)    ← 새 앱은 이걸 복사
libs/                         재사용 라이브러리 (의존성 추가만으로 AutoConfiguration 적용)
├── common/
│   ├── core                  ErrorCode, BusinessException, RequestId
│   ├── web                   ApiResponse, ProblemDetail 에러 처리, X-Request-Id 필터, OpenAPI
│   ├── security              기본 차단 보안 체인, 401/403 ProblemDetail
│   └── jpa                   BaseEntity, JPA Auditing, P6Spy 포매터
└── infra/
    ├── storage               FileStorage (로컬 디스크, path traversal 방어)
    ├── mail                  MailService (SMTP 미설정 시 로그만 남김)
    └── http-client           RestClient 공통 설정 (X-Request-Id 전파)
buildSrc/                     빌드 컨벤션 (java / library / app)
```

앱에서 모듈을 고르는 방법:
```groovy
// apps/<앱>/build.gradle
dependencies {
    implementation project(':libs:common:web')
    implementation project(':libs:common:security')
    implementation project(':libs:infra:storage')
}
```
라이브러리의 빈은 모두 `@ConditionalOnMissingBean` 이라, 앱에서 같은 타입의 빈(예: S3 `FileStorage`)을 정의하면 대체됩니다. 자세한 내용은 [docs/architecture.md](docs/architecture.md)를 참고하세요.

## 시작하기
### 요구사항
- JDK 21 이상 (Gradle 실행용. 컴파일용 JDK 25 는 Gradle toolchain 이 자동으로 내려받음)
- Docker (로컬 MySQL, 통합 테스트)

### 실행
```bash
# api-sample: compose.yaml 의 MySQL 을 자동 기동해서 실행 (기본 프로파일 local, 포트 8080)
./gradlew :apps:api-sample:bootRun

# api-sample: 또는 Testcontainers 로 일회용 MySQL 을 띄워 실행
./gradlew :apps:api-sample:bootTestRun

# minimal-sample: DB 없이 실행 (포트 8081)
./gradlew :apps:minimal-sample:bootRun
```
- Swagger UI: http://localhost:8080/swagger-ui.html (Authorize 에서 Basic 인증)
- Health: http://localhost:8080/actuator/health
- local 데모 계정: `user / user`(ROLE_USER), `admin / admin`(ROLE_ADMIN)

```bash
curl -u user:user -H 'Content-Type: application/json' \
     -d '{"name":"hello"}' http://localhost:8080/api/v1/samples
curl http://localhost:8081/api/v1/hello?name=kim
```

### 빌드 / 테스트
```bash
./gradlew build                      # 포맷 검사 + 모든 모듈 테스트 (완료 기준)
./gradlew :apps:api-sample:build     # 앱 하나 (의존하는 libs 포함)
./gradlew spotlessApply              # 포맷 자동 수정
```
Docker 가 없으면 `*IntegrationTest` 는 skip 됩니다(CI 에서는 실행됨).
## API 규약
**성공**: envelope
```json
{ "data": { "id": 1, "name": "hello" }, "requestId": "…", "timestamp": "2026-01-01T12:00:00+09:00" }
```
**에러**: RFC 9457 ProblemDetail (`application/problem+json`)
```json
{ "status": 404, "title": "Not Found", "detail": "샘플을 찾을 수 없습니다. (id=999)",
  "instance": "/api/v1/samples/999", "code": "SAMPLE_NOT_FOUND", "requestId": "…", "timestamp": "…" }
```
- 생성은 201 + `Location`, 삭제는 204, 목록은 `?page=0&size=20&sort=id,desc` 입니다.
- 모든 응답에 `X-Request-Id` 헤더가 붙고, 같은 값이 서버 로그에도 찍힙니다.
- 자세한 내용은 [docs/api-and-errors.md](docs/api-and-errors.md)를 참고하세요.

### 샘플 엔드포인트 (api-sample)
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/v1/samples/{id}` | 단건 조회 |
| GET | `/api/v1/samples` | 목록(페이징) |
| POST | `/api/v1/samples` | 생성 |
| PUT | `/api/v1/samples/{id}` | 수정 |
| DELETE | `/api/v1/samples/{id}` | 삭제 |
| POST | `/api/v1/files` | 파일 업로드 (multipart `file`) |
| GET | `/api/v1/files?key=…` | 파일 다운로드 |

## 보안
- `libs:common:security` 를 쓰는 앱은 기본 차단입니다. `app.security.public-paths`(Swagger, health 등)만 공개되고, `app.security.admin-paths`(기본 `/api/*/admin/**`)는 ROLE_ADMIN 이 필요합니다.
- STATELESS 이고, 401/403 도 ProblemDetail 로 응답합니다.
- 운영 인증(JWT 리소스 서버 등)은 앱에 `HttpSecurityCustomizer` 빈을 등록해서 붙입니다. [docs/security.md](docs/security.md)를 참고하세요.

## 주요 설정 (라이브러리별)
| 프로퍼티 | 설명 | 기본값 |
|---|---|---|
| `app.security.public-paths` | [security] 인증 없이 허용할 경로 | swagger, api-docs, health, info, error |
| `app.security.admin-paths` | [security] ROLE_ADMIN 경로 | `/api/*/admin/**` |
| `app.security.http-basic` | [security] HTTP Basic 사용 (local 데모용) | false (local: true) |
| `app.security.allowed-origins` | [security] CORS 허용 Origin | 없음 (local: http://localhost:3000) |
| `app.openapi.*` | [web] Swagger 문서 정보, 인증 방식(NONE/BASIC/BEARER) | |
| `app.storage.base-dir` | [storage] 로컬 파일 저장 루트 | `data/storage` |
| `app.mail.from` | [mail] 발신 주소 (`spring.mail.host` 를 설정하면 실제 발송) | `no-reply@example.com` |
| `spring.http.serviceclient.<group>.base-url` | [http-client] 외부 API base URL | |

### 운영(prod) 환경변수 (api-sample)
`SPRING_PROFILES_ACTIVE=prod`, `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `CORS_ALLOWED_ORIGINS`, `API_DOCS_ENABLED`(기본 false)

## 문서
| 문서 | 내용 |
|---|---|
| [CLAUDE.md](CLAUDE.md) | AI 에이전트(Claude Code) 작업 규칙 요약. 사람이 읽어도 좋은 핵심 규칙 |
| [docs/architecture.md](docs/architecture.md) | 모듈 구조, 요청 흐름, 설정 구조 |
| [docs/conventions.md](docs/conventions.md) | 패키지/네이밍 규칙, 새 기능 추가 절차 |
| [docs/api-and-errors.md](docs/api-and-errors.md) | 응답 포맷, 에러 코드 추가 방법 |
| [docs/persistence.md](docs/persistence.md) | JPA, Flyway, 트랜잭션 |
| [docs/security.md](docs/security.md) | 보안 정책, 인증 붙이기 |
| [docs/testing.md](docs/testing.md) | 테스트 전략 |
| [docs/review/2026-12-adversarial-review.md](docs/review/2026-12-adversarial-review.md) | 고도화 전 적대적 리뷰와 조치 내역 |
| [docs/harness/skills-plan.md](docs/harness/skills-plan.md) | Claude Code skills/hooks 구현 계획 |

## License
Apache License 2.0
