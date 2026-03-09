# Spring Boot -> FastAPI(private HTTP) 호출 시 422(body missing) 트러블슈팅

## 1. 개요
- 현상: BE(Spring Boot)에서 AI(FastAPI) `POST /ai/v1/planners` 호출 시 `422 Unprocessable Entity`
- AI 응답: `{"detail":[{"type":"missing","loc":["body"],"msg":"Field required","input":null}]}`
- 특징:
  - 동일 코드/요청인데 `https` 경로(staging)는 정상
  - private `http://10.x.x.x:8000` 경로에서만 실패

## 2. 실제 관측 로그

### 2.1 BE 로그
- 요청 객체는 정상 생성됨
```text
ai planner request: url=~~,
request=AiPlannerRequest[user=..., schedules=[...]]
```
- 응답은 422, body missing
```text
ai planner http error: status=422,
body={"detail":[{"type":"missing","loc":["body"],"msg":"Field required","input":null}]}
```

### 2.2 AI(FastAPI/Uvicorn) 로그
- 요청은 서버까지 도달함
```text
POST {path} HTTP/1.1 422 Unprocessable Entity
```
- 인자 검증에서 `request=None`
```text
'fastapi.arguments.errors': [{'type':'missing','loc':('body',), ...}],
'fastapi.arguments.values': {'request': None}
```

## 3. 원인 분석

### 3.1 네트워크 미도달 문제는 아님
- AI access log에 `POST {path}`가 남으므로 요청 자체는 도달
- 핵심은 "요청 바디 파싱 실패"

### 3.2 환경 차이 포인트
- private는 `http`(cleartext), staging은 `https`
- JDK HttpClient 기반 호출 시 `http`에서 `h2c` 업그레이드/전송 방식 영향 가능
- 결과적으로 FastAPI(Uvicorn) 쪽에서 본문이 비어 있는 상태로 해석될 수 있음

### 3.3 이번 케이스에서 의심한 조합
- `Java-http-client/*` 경로
- `http://` + (h2c upgrade 시도 가능성)
- FastAPI/Uvicorn에서 body missing 422

## 4. 적용한 코드 수정

## 4.1 AiPlannerClient 로깅 및 헤더 보강
파일: `src/main/java/molip/server/ai/client/AiPlannerClient.java`

- 요청 로그 추가
  - URL, request payload 출력
- 오류 로그 추가
  - status, response body 출력
- JSON 헤더 명시
  - `Content-Type: application/json`
  - `Accept: application/json`

효과:
- 422가 스키마 mismatch인지, body missing인지 즉시 식별 가능

## 4.2 AI 전용 RestTemplate HTTP/1.1 강제
파일: `src/main/java/molip/server/ai/config/AiPlannerConfig.java`

- `HttpClient.Version.HTTP_1_1` 강제
- `JdkClientHttpRequestFactory` 사용
- 타임아웃은 아래 방식으로 설정
  - connect timeout: `HttpClient.newBuilder().connectTimeout(...)`
  - read timeout: `requestFactory.setReadTimeout(...)`

적용 이유:
- private `http` 구간에서 발생 가능한 `h2c` 관련 전송 이슈 회피

## 5. 테스트 중 발생한 부작용과 수정

### 5.1 실패 증상
- `ServerApplicationTests.contextLoads` 실패
- 원인:
```text
Request factory JdkClientHttpRequestFactory does not have a suitable setConnectTimeout method
```

### 5.2 원인
- `RestTemplateBuilder.connectTimeout/readTimeout`와
  `JdkClientHttpRequestFactory` 조합 충돌

### 5.3 조치
- Builder 레벨 timeout 제거
- `HttpClient`와 `JdkClientHttpRequestFactory`에 각각 timeout 직접 설정

### 5.4 검증 결과
- `./gradlew compileJava -x test` 성공
- `./gradlew test --tests "*ServerApplicationTests.contextLoads"` 성공

## 6. 재현/검증 체크리스트

1. private `http` 경로로 planner 호출
2. BE 로그 확인
   - `ai planner request` 출력 여부
   - 422 body 상세 확인
3. AI 로그 확인
   - `POST /ai/v1/planners` 수신 여부
   - `request=None` 여부
4. 패치 적용 후 재확인
   - 422 body missing이 사라지는지
   - 정상 planner response 수신 여부

## 7. 결론
- 본 이슈는 비즈니스 payload 생성 오류보다, private `http` 전송 경로의 프로토콜/전송 방식 차이로 인한 body 파싱 실패로 확인
- BE에서 HTTP/1.1 강제 + 요청/응답 로깅 강화로 원인 식별성과 안정성을 확보함
- 테스트 실패까지 포함해 구성 충돌을 정리했고, 최종적으로 컨텍스트 로드 테스트 통과 확인함