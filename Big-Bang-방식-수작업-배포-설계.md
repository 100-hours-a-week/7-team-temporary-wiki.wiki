
# 1. 빅뱅배포 아키텍쳐 이미지
<img width="700" height="544" alt="스크린샷 2026-01-06 오후 1 06 10" src="https://github.com/user-attachments/assets/79b3ceff-2459-48e3-a0d3-0692c91709d8" />

## 1.1. 배포전후 단계별 상태

구분 | Frontend | Backend | DB | AI | 서비스 상태
-- | -- | -- | -- | -- | --
배포전 | RUNNING(V1) | RUNNING(V1) | RUNNING | RUNNING | 정상
배포중 | DOWN(X) | DOWN(X) | RUNNING | DOWN(X) | 전체기능 장애
배포후 | RUNNING(V2) | RUNNING(V2) | RUNNING | RUNNING(V2) | 정상

<h1>2. 배포 절차와 설명서</h1>
<h2>2.1. 담당자</h2>
<ul>
<li>담당: 클라우드 개발자(Roy, Colie)</li>
<li>역할: 배포대상 커밋 확정, 배포 프로세스 수행, 서비스 정상동작 검증</li>
</ul>
<h2>2.2. 배포시행 기준</h2>
<ul>
<li><strong>운영서버</strong>
<ul>
<li><strong>배포 트리거:</strong> 버전 단위 개발 완료 / 기능 단위 개발 완료 / 버그 수정 후</li>
<li><strong>사전 조건:</strong> 스테이징 환경에서 기본 기능 검증 완료</li>
<li><strong>빈도 정책:</strong> 일일 배포 1회 이내
<ul>
<li>사소한 수정은 묶어서 배포</li>
<li>긴급 장애 수정 외 잦은 배포 지양</li>
</ul>
</li>
<li><strong>배포 시간:</strong> 새벽 3시-4시
<ul>
<li>Molip 데일리 플래너의 하루 기준이 00시~24시라서, 사용자는 주로 아침/저녁/일정 생성·수정 시점에 집중 접속</li>
<li>배포가 해당 시간대와 겹치면 일정 조회/배치/알림 등에서 오류 가능성이 커짐</li>
<li>00시~06시는 보통 수면 시간으로 처리되며, AI 배치 프로그램에서도 수면 시간으로 배정되는 경우가 많음</li>
<li>V1 기준 실시간 기능(채팅/웹캠)이 없고, 일시적 중단의 영향이 상대적으로 작음</li>
</ul>
</li>
</ul>
</li>
<li><strong>개발/스테이징서버</strong>
<ul>
<li><strong>배포 트리거:</strong> 기능 단위 개발 완료 / 자잘한 오류 수정 후</li>
<li><strong>사전 조건:</strong> 테스트 빌드 정상 성공</li>
<li><strong>운영 방식:</strong> 개발자 필요 시 수시 배포 가능</li>
</ul>
</li>
</ul>
<h2>2.3. 사용도구</h2>
<ul>
<li>git, ssh, nginx</li>
<li>spring, react, mysql, fastAPI</li>
<li>firebase, S3, route53</li>
</ul>
<h2>2.4. 예상 소요 시간</h2>
<ul>
<li>1일 평균 배포 횟수: 0.5-1회</li>
</ul>

## 2.4.1. 프론트엔드 예상 실행시간

| 단계 | 작업 내용 | 예상 소요 시간 |
| --- | --- | --- |
| 1 | git fetch / checkout / pull | 5초 |
| 2 | npm ci | 30초 |
| 3 | npm run build | 15초 |
| **합계** |  | **50초** |

</ul>

## 2.4.2. 백엔드 예상 실행시간

| 단계 | 작업 내용 | 예상 소요 시간 |
| --- | --- | --- |
| 1 | git fetch / checkout / pull | 5초 |
| 2 | chmod +x ./gradlew | 0초 |
| 3 | ./gradlew clean build -x test (웜 캐시) | 30–180초 |
|  | ./gradlew clean build -x test (콜드 캐시) | 약 5분 |
| 4 | JAR 복사 및 권한 설정 | 5–15초 |
| 5 | systemd reload / restart | 5–20초 |
| 6 | health check | 1–5초 |
| **합계 (웜 기준)** |  | **46–225초 (약 0.8–3.8분)** |
| **합계 (콜드 기준)** |  | **316–345초 (약 5.3–5.8분)** |


## 2.4.3. AI 예상 실행시간

| 단계 | 작업 내용 | 예상 소요 시간 |
| --- | --- | --- |
| 1 | git fetch / checkout / pull | 5초 |
| 2 | venv 생성 (이미 존재 시 0) | 0–20초 |
| 3 | pip install -r requirements.txt (기설치 다수) | 10–60초 |
|  | pip install -r requirements.txt (설치 항목 다수) | 1–4분 |
| 4 | systemd reload / restart | 5–20초 |
| 5 | health check | 1–5초 |
| **합계 (기설치 다수)** |  | **10–60초** |
| **합계 (설치 항목 다수)** |  | **1–4분** |


<h2>2.5. 다운타임 계획</h2>
<ul>
<li>일정관리 서비스 특성상 특정시간대(일정추가를 위한 오전,저녁) 외에 트래픽이 적음</li>
<li>실시간 통신이 없으므로 일시적 중단이 서비스에 끼치는 영향이 적음</li>
</ul>
<h3><strong>2.5.1. 배포 빈도 및 월간 다운타임</strong></h3>

비고 | FE | BE | AI
-- | -- | -- | --
1회 다운타임 | 1분 | 4분 | 1분
하루 배포 횟수 | 1~2회 | 1~2회 | 1회
월 최대 다운타임 | 30분~1시간 | 2시간~4시간 | 30분

<h3><strong>2.5.2. 다운타임 실제 영향 분석</strong></h3>

DAU | 30명
-- | --
평균 활성 사용자 | 1명
피크시간 활성 사용자 | 15명
배포 시간 | 새벽 3~4시
평균 다운타임 영향 사용자 | 0~1명
최악의 경우 | 10명 내외


### 2.5.3. 다운타임 보완 계획

배포시간 통제 | 새벽 시간대 배포DAU 최소구간 활용
-- | --
사전 공지 | 배포 전 안내문구 노출(e.g. 시스템 점점 예정)
빠른 복구전략 | 오류시 이전버전 재기동(RTO 5분이내)

## 2.6. 배포 시나리오

### **2.6.1. 절차**

1. Git Repository 기준 배포 대상 커밋 확정
2. 환경변수, 설정파일 점검
3. 서버상태점검
4. ssh 접속
5. 프로젝트 pull
6. 프로젝트 build
7. 기존서비스 중지
8. pm2로 신규 빌드 파일 실행
9. pm2 로그 확인
10. health check 확인
11. 배포된 기능 테스트 수행

**[Frontend]**
```
#!/bin/bash
set -e

# ========= 설정 =========
REPO_URL="https://github.com/100-hours-a-week/7-team-temporary-fe"
APP_DIR="/srv/molip/frontend"
BRANCH="main"

PM2_ECOSYSTEM="ecosystem.config.js"
# =======================

# 1)프로젝트 클론/업데이트
if [ -d "$APP_DIR/.git" ]; then
  cd "$APP_DIR"
  git fetch origin
  git checkout "$BRANCH"
  git pull origin "$BRANCH"
else
  sudo mkdir -p "$(dirname "$APP_DIR")"
  sudo chown -R "$USER:$USER" "$(dirname "$APP_DIR")"
  git clone "$REPO_URL" "$APP_DIR"
  cd "$APP_DIR"
  git checkout "$BRANCH"
fi

# 2) 의존성 설치 & 빌드 
if [ -f package-lock.json ]; then
  npm ci
else
  npm install
fi
npm run build

# ) PM2 기동/리로드
pm2 startOrReload "$PM2_ECOSYSTEM"
pm2 save

echo "[FE/PM2] 완료: PM2로 프론트 실행 중"
```
**[Backend]**
```
#!/bin/bash
set -e

# ========= 설정 =========
REPO_URL="https://github.com/100-hours-a-week/7-team-temporary-be"
APP_DIR="/srv/molip/backend"
BRANCH="main"

SERVICE_NAME="molip-backend"
APP_JAR="/srv/molip/backend/app.jar"     # 고정 경로로 복사해서 systemd가 이걸 실행

# 헬스체크 URL (네 앱에 맞게 수정)
HEALTHCHECK_URL="http://127.0.0.1:8080/api/health"
# =======================
  
# 1) 프로젝트 클론/업데이트 
if [ -d "$APP_DIR/.git" ]; then
  cd "$APP_DIR"
  git fetch origin
  git checkout "$BRANCH"
  git pull origin "$BRANCH"
else
  sudo mkdir -p "$(dirname "$APP_DIR")"
  sudo chown -R "$USER:$USER" "$(dirname "$APP_DIR")"
  git clone "$REPO_URL" "$APP_DIR"
  cd "$APP_DIR"
  git checkout "$BRANCH"
fi

# 2) 빌드 (Gradle Wrapper)
chmod +x ./gradlew
./gradlew clean build -x test

# 3) JAR 배포 
JAR_PATH="$(ls -1 build/libs/*.jar | head -n 1)"
if [ -z "$JAR_PATH" ]; then
  echo "JAR 파일을 찾지 못했어: build/libs/*.jar"
  exit 1
fi

sudo mkdir -p "$(dirname "$APP_JAR")"
sudo cp "$JAR_PATH" "$APP_JAR"
sudo chown root:root "$APP_JAR"
sudo chmod 644 "$APP_JAR"

# 4) systemd 서비스 생성/갱신
SERVICE_FILE="/etc/systemd/system/${SERVICE_NAME}.service"
sudo tee "$SERVICE_FILE" >/dev/null <<EOF
[Unit]
Description=MOLIP Spring Boot Backend
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=$(dirname "$APP_JAR")
ExecStart=/usr/bin/java -jar ${APP_JAR}
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF

# 5) 서비스 재시작 
sudo systemctl daemon-reload
sudo systemctl enable "$SERVICE_NAME"
sudo systemctl restart "$SERVICE_NAME"

# 6) 헬스체크 
curl -fsS "$HEALTHCHECK_URL" >/dev/null
echo "[BE] 완료: Backend 배포 및 기동 성공"
```

**[AI]**
```
# AI.sh
# ========= 설정 =========
REPO_URL="https://github.com/100-hours-a-week/7-team-temporary-ai"
APP_DIR="/srv/molip/ai"
BRANCH="main"

SERVICE_NAME="molip-ai"
VENV_DIR="/srv/molip/ai/.venv"

# FastAPI 엔트리포인트 (예: main:app)
APP_MODULE="main:app"
PORT="8000"

HEALTHCHECK_URL="http://127.0.0.1:${PORT}/health"
# =======================


# 1) 프로젝트 클론/업데이트 
if [ -d "$APP_DIR/.git" ]; then
  cd "$APP_DIR"
  git fetch origin
  git checkout "$BRANCH"
  git pull origin "$BRANCH"
else
  sudo mkdir -p "$(dirname "$APP_DIR")"
  sudo chown -R "$USER:$USER" "$(dirname "$APP_DIR")"
  git clone "$REPO_URL" "$APP_DIR"
  cd "$APP_DIR"
  git checkout "$BRANCH"
fi

# 2) 가상환경 생성 & 의존성 설치
if [ ! -d "$VENV_DIR" ]; then
  python3 -m venv "$VENV_DIR"
fi

"$VENV_DIR/bin/pip" install -U pip
if [ -f requirements.txt ]; then
  "$VENV_DIR/bin/pip" install -r requirements.txt
else
  # requirements.txt 없으면 최소 실행 패키지
  "$VENV_DIR/bin/pip" install fastapi uvicorn
fi

# 4) systemd 서비스 생성/갱신 
SERVICE_FILE="/etc/systemd/system/${SERVICE_NAME}.service"
sudo tee "$SERVICE_FILE" >/dev/null <<EOF
[Unit]
Description=MOLIP FastAPI Service
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=${APP_DIR}
ExecStart=${VENV_DIR}/bin/uvicorn ${APP_MODULE} --host 0.0.0.0 --port ${PORT}
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF

echo "===== [AI] 5) 서비스 재시작 ====="
sudo systemctl daemon-reload
sudo systemctl enable "$SERVICE_NAME"
sudo systemctl restart "$SERVICE_NAME"

echo "===== [AI] 6) 헬스체크 ====="
curl -fsS "$HEALTHCHECK_URL" >/dev/null
echo "[AI] 완료: AI 서버 배포 및 기동 성공"
```
# 3. 롤백 절차와 설명

## 3.1 롤백 정책

### **3.1.1 롤백 / 완화조치 대상**

수동배포, 단일아키텍처, MVP 상태에서 정확한 수치 측정이 어려울 수 있으므로  
육안으로 확인 가능한 수준의 측정 기준을 선정한다.

| 조치 대상 | 이유 | 측정방법 |
| --- | --- | --- |
| 오류율 임계값 초과 | 기능이 실패하고 있음을 직접적으로 의미 | - 서버 로그 내 5xx 응답 증가<br>- 동일 API 에러 반복 발생<br>- 정상 대비 명확한 실패 빈도 증가 |
| 지연시간 증가 | 실패는 아니지만 사용자 경험이 붕괴되는 초기 신호 | - 주요 API 수동 호출(curl)<br>- 배포 전 대비 체감 지연 급증<br>- 응답이 지속적으로 1초 이상 소요 |
| 헬스체크 연속 3회 실패 | 시스템 생존 문제 | - 헬스체크 엔드포인트 실패<br>- 프로세스 비정상 종료<br>- DB 등 필수 의존성 연결 실패 |
| 핵심 비지니스 로직 오류 | 지표가 정상이어도 서비스는 실패한 상태 | - 핵심 사용자 시나리오 직접 수행<br>- 필수 플로우 실패 확인 |


### 3.1.2 복구 소요시간 및 그에 따른 조치

| 소요시간 | 상세 조건 | 조치 |
| --- | --- | --- |
| 10분 이내 해결 가능 |  | - Hotfix 또는 기능 비활성화 |
| 10분 이내 해결 불가능 | - 재배포 없이 문제 기능 비활성화 가능<br>- 기능 비활성화 후 오류율, 지연시간 정상 회복<br>- 데이터 무결성에 영향 없음<br>- 핵심 비즈니스 플로우 유지됨 | - 문제 기능 비활성화 상태로 운영 지속<br>- 후속 배포에서 수정 처리 |
|  | - 기능을 비활성화해도 오류, 지연 지속<br>- 데이터 손상 가능성 존재<br>- 기능 비활성화 자체가 재배포 요구<br>- 핵심 비즈니스 플로우 차단<br>- 사용자에게 잘못된 상태가 이미 노출됨 | - 즉시 애플리케이션 또는 데이터베이스 롤백 |

- **10분 기준 산정**
  - 인지: 2분
  - 상황 파악 / 가설 수립: 3분
  - 조치 실행 / 영향 차단: 5분

- 사람이 개입 가능한 최소한의 시간이라고 판단
- 우선순위는 **기능 비활성화 > 애플리케이션 롤백 > DB 롤백** 순으로 고려


### **3.1.3 (데이터베이스 변경시) DB복구 필요 여부 판단**

변경유형 | 기존데이터 영향 | DB복구 필요 여부 | 판단근거
-- | -- | -- | --
테이블 생성 | 없음 | X | 기존데이터 미변경
컬럼추가(nullable) | 없음 | X | 기존row 영향없음
인덱스 추가 | 제한적 | X | 조회성능 차이
인덱스 삭제 | 없음 | X | 조회성능 차이
컬럼 타입변경(확장) | 낮음 | 조건부 | 데이터 손실 없을경우
컬럼 타입 변경(축소) | 있음 | O | 데이터 손실 가능
컬럼 삭제 | 있음 | O | 기존데이터 영구손실
테이블 삭제 | 있음 | O | 기존데이터 영구손실
제약조건 추가 | 있음 | O | 기존데이터 무효 가능


## 3.2. 롤백 시나리오

### 3.2.1 애플리케이션 롤백

1. 롤백 대상 커밋 확인
2. 이전 커밋으로 코드 복원
3. 빌드
4. 기존 서비스 중지
5. 이전 버전 재기동
6. 로그 및 헬스체크 확인

### 3.2.2 (롤백x) 기능비활성화

1. 설정값 또는 플래그 변경
2. 기능 비활성화
3. 로그 및 지표 안정화 확인

### 3.2.3 애플리케이션 + DB 롤백

1. 서비스 중지
2. DB 백업 파일 확인
3. DB 복구 수행
4. 애플리케이션 이전 버전 배포
5. 신규 배포 이후 생성 데이터 후처리
6. 정합성 확인 및 헬스체크

## 3.3. 롤백시 실행 명령어
```bash
## FE 롤백 명령어

# 코드 롤백
cd /srv/molip/frontend
git fetch origin
git checkout <ROLLBACK_COMMIT>


# 의존성 설치
if [ -f package-lock.json ]; then
  npm ci
else
  npm install
fi
npm run build

# 서비스 재가동
pm2 stop all
pm2 start ecosystem.config.js
pm2 save

# 로그 확인
pm2 logs

# 헬스체크
curl http://127.0.0.1:8000/health
```

```bash
## BE 롤백 명령어

# 코드 롤백
cd /srv/molip/backend
git fetch origin
git checkout <ROLLBACK_COMMIT>

# 빌드
chmod +x ./gradlew
./gradlew clean build -x test

# JAR 교체
cp build/libs/*.jar /srv/molip/backend/app.jar
chmod 644 /srv/molip/backend/app.jar

# 재시작
systemctl daemon-reload
systemctl restart molip-backend

# 헬스체크
curl http://127.0.0.1:8000/health
```

```bash
## AI 롤백 명령어

# 코드 롤백
cd /srv/molip/ai
git fetch origin
git checkout <ROLLBACK_COMMIT>

# 의존성 재설치
/srv/molip/ai/.venv/bin/pip install -U pip
/srv/molip/ai/.venv/bin/pip install -r requirements.txt

# 서비스 재시작
systemctl daemon-reload
systemctl restart molip-ai

# 헬스체크
curl http://127.0.0.1:8000/health

```

# 4. 체크리스트

수작업시 발생하는 인적오류를 최소화하기위해 공통된 체크리스트를 기반으로 배포를 진행하여 담당자가 바뀌더라도 안정적인 배포시스템을 유지한다.

## **4.2. 배포전 체크리스트**

- [ ]  CI 빌드 및 테스트 성공 여부 확인
- [ ]  DB 마이그레이션 필요 여부 점검

## **4.3. 배포진행 체크리스트**

- [ ]  배포 브랜치 확인
- [ ]  새로운 코드 git pull 여부
- [ ]  서버상태확인
- [ ]  기존 서버 중지
- [ ]  신규 빌드 및 실행
- [ ]  배포후 서버 활성상태 확인
- [ ]  헬스체크

## **4.4. 에러 발생시 대응방안 체크리스트**

- [ ]  에러로그 확인
- [ ]  설정파일, 환경변수 재점검
- [ ]  실행중인 포트 확인
- [ ]  필요시 이전상태로 롤백
- [ ]  배포 이슈 기록 및 공유

## **4.5. 롤백 상황 체크리스트**

### **4.5.1. 데이터베이스 롤백 체크리스트**

- [ ]  백업 데이터 확인
- [ ]  DB복구 수행
- [ ]  신규배포후 생성된 데이터 후처리

### **4.5.2. 애플리케이션 롤백 체크리스트**

- [ ]  롤백 대상 커밋 확인
- [ ]  해당 커밋 pull
- [ ]  빌드
- [ ]  기존서비스 중지
- [ ]  구버젼 빌드파일 재배포
- [ ]  로그확인
- [ ]  헬스체크 확인

### **4.5.3 (롤백 하지 않을 경우) Hotfix 대응시 체크리스트**

- [ ]  문제 기능, 서비스 일시적 비활성화
- [ ]  Hotfix 적용
<h1>5. 빅뱅배포 도입 배경 및 한계 분석</h1>
<h2>5.1. 목표</h2>
<p>벤치마킹 : 열품타</p>
<p>규모 및 목표: 카테부 내부의 150명 대상 MVP출시</p>
<p>트래픽 : 낮음(거의 없음수준)</p>
<p>버젼별 아키텍쳐 요구사항</p>

버전 | 기능 | 특징
-- | -- | --
V1 | - 로그인<br>- 회원가입<br>- 플래너 배치(AI)<br>- 플래너 관리<br>- Task 생성 및 관리<br>- 알림<br>- 프로필 관리<br>- 내정보 관리 | - 실시간성이 낮음<br>- 개인 중심의 기능<br>- 복잡한 실시간 통신 없음<br>- AI를 통한 배치 프로그램 가동(*)
V2 | - 다자간 채팅 (WebSocket)<br>- 실시간 메시지 송수신<br>- 알림과 연계된 실시간 서비스 | - 실시간성이 요구되는 작업 발생<br>- 소켓 서버 추가됨<br>- 대량의 메시지 관리
V3 | - 다자간 웹캠 (WebRTC)<br>- 방당 최대 20명<br>- 최대 N개의 독서실 유지 | - WebRTC 추가<br>- 미디어 서버 추가<br>- 방당 20명, 최대 N개의 실시간 통신 처리<br>- 채팅보다 더 높은 실시간성


<h2><strong>5.2. 서비스 특성별 사용자수 분석</strong></h2>

종류 | MAU 대비 DAU 전환률
-- | --
SNS | 30~50%
게임 | 20~50%
이커머스 | 10~20% 미만
습관형 앱 | 20~30%
디지털 캘린더 | 20~30%

<h2><strong>5.3. 유사 서비스 사용자 수 분석</strong></h2>

종류 | MAU 대비 DAU 전환률
-- | --
열품타 | 25%~30%
노션 | 30~35%
듀오링고 | 20~30%
구글 캘린더 | 20% ~ 30%


<ul>
<li>생산성앱 / 습관형앱 평균 DAU/MAU 전환률 25~30%</li>
<li>전체 성인의 70%가 생활 관리를 위해 디지털 캘린더에 의존</li>
<li>해당 규모로 MAU, DAU가정하여 활성 사용자 분석</li>
</ul>
<h2><strong>5.4. MOLIP 서비스 예상 트래픽 산정</strong></h2>
<ul>
<li>부트캠프 교육자 중 10명중 3명은 블레이버스 사용을 안한다고 가정(70% MAU전환 가정)</li>
<li>MOLIP은 열품타 서비스와 유사함(DAU/MAU = 25%로 가정)</li>
<li>일정관리앱 하루 평균 사용시간: 10~20분 / 혹은 짧게 여러번</li>
<li>주로 아침(출퇴근시간), 저녁(마무리시간)에 일정 정리를 위해 트래픽 몰림</li>
</ul>

목표 | 150명
-- | --
MAU전환 | 105명
DAU/MAU | 25%
DAU | 26명~32명
평균 동접자 | 약 1명
피크 타임 | 약 15명

<h3><strong>5.4.1. MOLIP 서비스 트래픽 패턴</strong></h3>
<ul>
<li>v1은 일정관리 기능만 있음</li>
<li>채팅/웹캠 기능 없으므로 장시간 체류x</li>
</ul>


하루 평균 활성 사용자 | 약 30명
-- | --
사용자 1명당 접속횟수 | 5~10회 짧게
접속 목적 | 일정 확인오늘 할 일 체크집중 기록 시작/종료
1회 평균 세션길이 | 3~7분
1인 1일 총 사용시간 | 최대 30분 미만
특징 | 조회 중심일부 쓰기 작업DB부하가 낮음


<h3><strong>5.4.2. 트래픽 유형별 분류</strong></h3>

트래픽 종류 | 비율 | 이유
-- | -- | --
Read | 약 70~80% | 일정 목록 조회오늘 할일 조회완료 여부 확인
Write | 약 20~30% | 일정 추가/삭제집중시작/종료체크상태 변경

<h3><strong>5.4.3. QPS예측</strong></h3>

1인 1세션당 api호출 횟수 | 15~30회
-- | --
api 1개당 쿼리 | 3개
하루 총 쿼리 호출 횟수 | 26명 *3세션 *30호출  * 3쿼리 = 약 7020쿼리/일
평균 QPS | 7020쿼리 / 86400초 = 0.08125 QPS
피크시간대 QPS | *15 가정시 1.2185QPS


<h3><strong>5.4.4. 사용 기술 및 최소 스펙 기준</strong></h3>

종류 | RAM
-- | --
Spring | 0.45GB
Next.js | 0.2GB
Fast api | 0.15GB
Mysql | 0.5GB
Nginx | 0.05GB
OS | 0.2GB
총합 | 1.55GB

## 5.5. 피크 동시 처리 메모리

### 5.5.1. 가정

- 요청 하나 처리 하는데 20MB를 사용한다고 가정한다
- 피크 시간대 동시 접속자는 15명이다
- 1초에 15명이 동시에 API를 호출한다 (15 RPS)

### 5.5.2. 계산

요청 15개 사용되는 메모리:

$15 request\times0.02GB= 0.3GB$ 

시스템 유휴 + 사용되는 메모리 (총 사용 메모리): 

$1.55GB + 0.3GB =  1.85GB$

## 5.6 **예상 트래픽에 따른 필요 스펙 산정**

- CPU : 2vCPU
- RAM : 4GB (운영 안정성과 여유분(캐시/버퍼/로그/스파이크)을 고려)
- 기간 : 3개월
- 사용자수 : 30명 이상

### 5.6.1. 근거

- 피크 동시 처리 메모리: 1.85GB
- t3.small 사용시 제한
    - 피크 때 전체 메모리의 80% 이상을 소모한다
    - 동작은 가능하나 여유 메모리가 부족하다
    - 작은 이벤트(로그 증가, JVM 힙 변동, MySQL 버퍼, 캐시, 배포 시 빌드/설치 등)에도
        
        OOM/스왑/지연으로 UX가 저하될수 있다

<h2>5.7. 클라우드 서비스 선정</h2>


비교군 | AWS t3.medium | GCP e2-medium | Azure B2s | Naver SSD Standard
-- | -- | -- | -- | --
RAM | 4GB | 4GB | 4GB | 4GB
CPU | 2vCPU | 2vCPU | 2vCPU | 2vCPU
금액(시간당) | $0.052 | $0.043 | $0.052 | ₩117원
금액(월/730h) | 약 ₩54,900 | 약 ₩45,400 | 약 ₩54,900 | 약 ₩84000
장점 | 익숙한 환경→ 개발속도 증가→ 운영 리스크 적음 | 무료 크레딧 지원비용 효율적aws와 유사한 환경 | 무료 크레딧 지원 Microsoft 생태게 와 결합이 강하다 | 국내 컴플라이언스 대응에 유리하다
단점 | GCP 보다 비쌈 | e2 계열은 “shared vCPU”라 지속적인 CPU 부하 워크로드에서 체감이 달라질 수 있음 | 플랫폼 학습 과금 구조 복잡 | 높은 비용, 레퍼런스 부족, 비글로벌



<ul>
<li>선정한 서버: AWS EC2 t3.medium</li>
<li>트레이드 오프 : aws는 익숙하지만 비쌈 vs GCP는 무료크레딧+비용효율적이지만 사용경험 적음</li>
<li>선정 이유 : GCP보다 비용이 더 비싸지만, aws를 사용하여 빠른 배포와 향후 확장성을 고려하는것이 gcp의 신규 플랫폼 학습보다 더 중요하다고 판단.</li>
</ul>
<p><strong>향후 아키텍쳐 변경 계획</strong></p>
<ul>
<li>활성 사용자 증가량에 따른 아키텍쳐 변화시점 예측
<ul>
<li>빅뱅 배포에서 최대 활성 사용자 수는 82.5명으로 예상
<ul>
<li>근거: 안정적인 운영 환경을 위해 최대 메모리 사용률은 80%로 잡는다 (3.2GB)</li>
<li>유휴 상태를 제외하면 1.65 GB를 요청을 처리하는 데 사용할 수 있다</li>
<li>5.4.1 을 기반으로 요청 하나당 20mb 로 가정하여 계산 해보면
<ul>
<li>1.65/0.02 = 82.5명이 나온다</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>변경 시점 : 부트캠프 외 일반 사용자 유입 시작 시점</li>
</ul>

단계 | 기준(서버스펙에따라 맥시멈계산) | 변경내용
-- | -- | --
1단계 | DAU 100명 이상피크시간대 활성사용자 10~20명피크시간대 응답지연, 배포시 불안정 | 서버 수평확장ALB도입
2단계 | DAU 300~500명 이상피크시간대 활성사용자 50명피크시간대 부하집중, 배포리스크 증가 | 캐시 도입비동기처리
3단계 |   |  



<h1><strong>6. 웹서버 비교 및 Nginx선정이유</strong></h1>

후보 | 핵심 포지션 | 강점(왜 쓰나) | 추천 시나리오 | 운영 난이도
-- | -- | -- | -- | --
Apache HTTP Server | 전통 웹서버 + 리버스 프록시 가능 | 모듈 생태계 풍부, 기능 다양(레거시 친화) | 이미 Apache 기반 운영/레거시 연동이 많을 때 | 중
Nginx | 웹서버 + 고성능 Reverse Proxy | 가볍고 빠름, 정적 파일 서빙 강함, 리버스 프록시/로드밸런싱 보편적 | 단일/소수 서버에서 FE/BE 경로 분기(/ → Next, /api → Spring) + SSL 종료 | 중(표준)
HAProxy | 로드밸런서/프록시 특화 | 고성능, 신뢰성, 헬스체크/로드밸런싱 강함 | 트래픽 많고 LB/헬스체크 중심으로 깔끔하게 가져가고 싶을 때(정적은 CDN/별도) | 중~상
Traefik | 클라우드 네이티브 프록시/Ingress | Docker/K8s 서비스 자동 발견, 라우팅 자동화, Let’s Encrypt 자동화 | Docker Compose/K8s로 운영하면서 서비스가 늘거나 스케일링할 때 | 중~상
Caddy | 간편 웹서버 + Reverse Proxy | 설정 쉬움, 자동 SSL(HTTPS) “바로 됨”, 운영 편함 | “설정 최소 + HTTPS 빨리”가 목표인 소~중규모 운영, 개인/팀 프로젝트에 특히 편함 | 하~중


<p>Nginx 선정이유 : Caddy가 속도가 빠르고 간편하지만, 학습해보지않은 스택이므로 MVP의 빠른배포를 위해서 사용경험이 있고, 익숙한 Nginx를 선택</p>

# 7. 빅뱅배포 선정 이유

- **MVP 단계 우선순위:** 고가용성/무중단에 비용·복잡도를 투자하기보다 빠르고 단순하게 출시/운영하는 것이 핵심
    - 시장 반응을 빨리 보고, 이후 실시간성 요구를 판단해 개선 예정
- **팀 규모 제약:** DevOps 전담이 없는 2인 개발 → 운영 복잡도 최소화 필요
    - 배포 과정을 눈으로 확인 가능, 문제 파악/제어가 빠름
- **V1 서비스 특성:** CRUD 중심 + 실시간 요구 낮음 → 다운타임 리스크가 상대적으로 낮음
    - 데이터 일관성은 중요하지만 고가용성의 우선순위는 낮음
    - 트랜잭션 단위가 단순
    - 사용자가 10분의 중단을 감내할 수 있는 수준이라고 가정
- **휴먼에러는 스크립트로 통제 가능**
    - 배포 프로세스를 스크립트로 표준화하여 “사람이 실수할 여지”를 최소화
    - 순서 강제(빌드→중지→기동), 실패 즉시 종료, 헬스체크 통과 여부로 배포 성공 판정
    - 배포 커밋/시간 기록으로 장애 시 원인 추적 및 롤백 판단을 단순화
- **다운타임 리스크 대응방안**
    - 새벽 활동 유저/타임존 유저에게는 큰 리스크 → 이탈 가능성 증가
    - 서비스 점검중 공지 + 페이지로 보완가능
    - 배포전 특정기능(ai배치프로그램) 비활성화

# 8. 빅뱅 배포 방식 한계점

- **가용성 손실 누적**
    - 1회 배포 약 5분 중단, 일 0.5~1회 배포 → 사용자 증가 시 체감 영향 증가
    - 하루 1회 배포시 일일서비스 가용성 손실: 0.14%
    - 현재는 규모가 적지만, 사용자 증가시 체감영향이 증가할것으로 예상
- **버전 업그레이드 시 리스크 확대**
    - V2(채팅/WebSocket), V3(웹캠/WebRTC)처럼 실시간 기능 추가 시 다운타임 영향 급증
- **협업/개발 난이도 증가**
    - 동시 배포 시 충돌/누락
    - 테스트 부족 → 핫픽스 증가, 프로덕션 버그 증가
    - 마이그레이션 시간 예측/롤백 SQL 준비 부족 → 데이터 정합성 깨짐
    - 배포 실패시 복구시간 증가 = 중단시간 증가