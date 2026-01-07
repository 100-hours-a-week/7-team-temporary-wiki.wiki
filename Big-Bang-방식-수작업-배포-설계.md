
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
<h3>2.4.1. 프론트엔드 예상 실행시간</h3>
<ul>
<li>git fetch/checkout/pull: 5초</li>
<li>npm ci: 30초</li>
<li>npm run build: 15초</li>
<li>합계: 50초</li>
</ul>
<h3>2.4.2. 백엔드 예상 실행시간</h3>
<ul>
<li>git fetch/checkout/pull: 5초</li>
<li>chmod +x ./gradlew : 0초</li>
<li>./gradlew clean build -x test
<ul>
<li>캐시/의존성 웜(warm): 30–180초</li>
<li>콜드(cold, 의존성 다시 받는 날): -5분</li>
</ul>
</li>
<li>JAR 복사/권한: 5-15초</li>
<li>systemd reload/restart: 5-20초</li>
<li>healthcheck: 1-5초</li>
<li>합계
<ul>
<li>웜기준: 46–225초 (약 0.8–3.8분)</li>
<li>콜드 기준: 46–225초 (약 0.8–3.8분)</li>
</ul>
</li>
</ul>
<h3>2.4.3. AI 예상 실행시간</h3>
<ul>
<li>git fetch/checkout/pull: 5초</li>
<li>venv 생성(이미 있으면 0) : <strong>0–20초</strong></li>
<li>pip install -r requirements.txt
<ul>
<li>이미 설치 된거 많으면 10-60초</li>
<li>설치할거 많으면 1-4분</li>
</ul>
</li>
<li>systemd reload/restart: 5-20초</li>
<li>healthcheck: 1-5초</li>
<li>합계:
<ul>
<li>이미 requirements.txt에 이미 설치된게 많으면: 10-60초</li>
<li>requirements.txt에 설치할게 많으면 1-4분</li>
</ul>
</li>
</ul>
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
<ul>
<li>DAU = 30명</li>
<li>평균 활성 사용자 = 1명</li>
<li>피크시간 활성 사용자 = 15명</li>
</ul>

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

<h3><strong>2.6.1. 절차</strong></h3>
<ol>
<li>Git Repository 기준 배포 대상 커밋 확정</li>
<li>환경변수, 설정파일 점검</li>
<li>서버상태점검</li>
<li>ssh 접속</li>
<li>프로젝트 pull</li>
<li>프로젝트 build</li>
<li>기존서비스 중지</li>
<li>pm2로 신규 빌드 파일 실행</li>
<li>pm2 로그 확인</li>
<li>health check 확인</li>
<li>배포된 기능 테스트 수행</li>
</ol>
<h3>2.6.2. 배포 스크립트</h3>
<p><a href="http://fe.sh">**fe.sh</a>**</p>
<pre><code class="language-jsx">#!/bin/bash
set -e

# ========= 설정 =========
REPO_URL=&quot;&lt;https://github.com/100-hours-a-week/7-team-temporary-fe&gt;&quot;
APP_DIR=&quot;/srv/molip/frontend&quot;
BRANCH=&quot;main&quot;

PM2_ECOSYSTEM=&quot;ecosystem.config.js&quot;
# =======================

# 1)프로젝트 클론/업데이트
if [ -d &quot;$APP_DIR/.git&quot; ]; then
  cd &quot;$APP_DIR&quot;
  git fetch origin
  git checkout &quot;$BRANCH&quot;
  git pull origin &quot;$BRANCH&quot;
else
  sudo mkdir -p &quot;$(dirname &quot;$APP_DIR&quot;)&quot;
  sudo chown -R &quot;$USER:$USER&quot; &quot;$(dirname &quot;$APP_DIR&quot;)&quot;
  git clone &quot;$REPO_URL&quot; &quot;$APP_DIR&quot;
  cd &quot;$APP_DIR&quot;
  git checkout &quot;$BRANCH&quot;
fi

# 2) 의존성 설치 &amp; 빌드 
if [ -f package-lock.json ]; then
  npm ci
else
  npm install
fi
npm run build

# ) PM2 기동/리로드
pm2 startOrReload &quot;$PM2_ECOSYSTEM&quot;
pm2 save

echo &quot;[FE/PM2] 완료: PM2로 프론트 실행 중&quot;
</code></pre>
<p><a href="http://be.sh">**be.sh</a>**</p>
<pre><code class="language-jsx">#!/bin/bash
set -e

# ========= 설정 =========
REPO_URL=&quot;&lt;https://github.com/100-hours-a-week/7-team-temporary-be&gt;&quot;
APP_DIR=&quot;/srv/molip/backend&quot;
BRANCH=&quot;main&quot;

SERVICE_NAME=&quot;molip-backend&quot;
APP_JAR=&quot;/srv/molip/backend/app.jar&quot;     # 고정 경로로 복사해서 systemd가 이걸 실행

# 헬스체크 URL (네 앱에 맞게 수정)
HEALTHCHECK_URL=&quot;&lt;http://127.0.0.1:8080/api/health&gt;&quot;
# =======================
  
# 1) 프로젝트 클론/업데이트 
if [ -d &quot;$APP_DIR/.git&quot; ]; then
  cd &quot;$APP_DIR&quot;
  git fetch origin
  git checkout &quot;$BRANCH&quot;
  git pull origin &quot;$BRANCH&quot;
else
  sudo mkdir -p &quot;$(dirname &quot;$APP_DIR&quot;)&quot;
  sudo chown -R &quot;$USER:$USER&quot; &quot;$(dirname &quot;$APP_DIR&quot;)&quot;
  git clone &quot;$REPO_URL&quot; &quot;$APP_DIR&quot;
  cd &quot;$APP_DIR&quot;
  git checkout &quot;$BRANCH&quot;
fi

# 2) 빌드 (Gradle Wrapper)
chmod +x ./gradlew
./gradlew clean build -x test

# 3) JAR 배포 
JAR_PATH=&quot;$(ls -1 build/libs/*.jar | head -n 1)&quot;
if [ -z &quot;$JAR_PATH&quot; ]; then
  echo &quot;JAR 파일을 찾지 못했어: build/libs/*.jar&quot;
  exit 1
fi

sudo mkdir -p &quot;$(dirname &quot;$APP_JAR&quot;)&quot;
sudo cp &quot;$JAR_PATH&quot; &quot;$APP_JAR&quot;
sudo chown root:root &quot;$APP_JAR&quot;
sudo chmod 644 &quot;$APP_JAR&quot;

# 4) systemd 서비스 생성/갱신
SERVICE_FILE=&quot;/etc/systemd/system/${SERVICE_NAME}.service&quot;
sudo tee &quot;$SERVICE_FILE&quot; &gt;/dev/null &lt;&lt;EOF
[Unit]
Description=MOLIP Spring Boot Backend
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=$(dirname &quot;$APP_JAR&quot;)
ExecStart=/usr/bin/java -jar ${APP_JAR}
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF

# 5) 서비스 재시작 
sudo systemctl daemon-reload
sudo systemctl enable &quot;$SERVICE_NAME&quot;
sudo systemctl restart &quot;$SERVICE_NAME&quot;

# 6) 헬스체크 
curl -fsS &quot;$HEALTHCHECK_URL&quot; &gt;/dev/null
echo &quot;[BE] 완료: Backend 배포 및 기동 성공&quot;
</code></pre>
<p><strong><a href="http://ai.sh">ai.sh</a></strong></p>
<pre><code class="language-jsx"># AI.sh
# ========= 설정 =========
REPO_URL=&quot;&lt;https://github.com/100-hours-a-week/7-team-temporary-ai&gt;&quot;
APP_DIR=&quot;/srv/molip/ai&quot;
BRANCH=&quot;main&quot;

SERVICE_NAME=&quot;molip-ai&quot;
VENV_DIR=&quot;/srv/molip/ai/.venv&quot;

# FastAPI 엔트리포인트 (예: main:app)
APP_MODULE=&quot;main:app&quot;
PORT=&quot;8000&quot;

HEALTHCHECK_URL=&quot;&lt;http://127.0.0.1&gt;:${PORT}/health&quot;
# =======================

# 1) 프로젝트 클론/업데이트 
if [ -d &quot;$APP_DIR/.git&quot; ]; then
  cd &quot;$APP_DIR&quot;
  git fetch origin
  git checkout &quot;$BRANCH&quot;
  git pull origin &quot;$BRANCH&quot;
else
  sudo mkdir -p &quot;$(dirname &quot;$APP_DIR&quot;)&quot;
  sudo chown -R &quot;$USER:$USER&quot; &quot;$(dirname &quot;$APP_DIR&quot;)&quot;
  git clone &quot;$REPO_URL&quot; &quot;$APP_DIR&quot;
  cd &quot;$APP_DIR&quot;
  git checkout &quot;$BRANCH&quot;
fi

# 2) 가상환경 생성 &amp; 의존성 설치
if [ ! -d &quot;$VENV_DIR&quot; ]; then
  python3 -m venv &quot;$VENV_DIR&quot;
fi

&quot;$VENV_DIR/bin/pip&quot; install -U pip
if [ -f requirements.txt ]; then
  &quot;$VENV_DIR/bin/pip&quot; install -r requirements.txt
else
  # requirements.txt 없으면 최소 실행 패키지
  &quot;$VENV_DIR/bin/pip&quot; install fastapi uvicorn
fi

# 4) systemd 서비스 생성/갱신 
SERVICE_FILE=&quot;/etc/systemd/system/${SERVICE_NAME}.service&quot;
sudo tee &quot;$SERVICE_FILE&quot; &gt;/dev/null &lt;&lt;EOF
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

echo &quot;===== [AI] 5) 서비스 재시작 =====&quot;
sudo systemctl daemon-reload
sudo systemctl enable &quot;$SERVICE_NAME&quot;
sudo systemctl restart &quot;$SERVICE_NAME&quot;

echo &quot;===== [AI] 6) 헬스체크 =====&quot;
curl -fsS &quot;$HEALTHCHECK_URL&quot; &gt;/dev/null
echo &quot;[AI] 완료: AI 서버 배포 및 기동 성공&quot;
</code></pre>
<h1>3. 롤백 시행 기준</h1>
<ul>
<li>서버가 안 뜰 때</li>
</ul>
<h2>3.1. 롤백 시나리오 &amp; 소요시간</h2>
<ol>
<li>db마이그레이션 롤백(30분-1시간)</li>
<li>롤백 지점 커밋 확인(30초)</li>
<li>해당 커밋 pull 및 재빌드(1분)</li>
<li>기존 서비스 중지(30초)</li>
<li>pm2로 롤백파일 실행(1분)</li>
<li>pm2 로그 확인(30초)</li>
<li>헬스체크 확인(30초)</li>
</ol>
<h2>3.2. 롤백시 실행 명령어</h2>
<pre><code class="language-java"># 코드 반영
git fetch origin
git checkout &lt;해당커밋지점&gt;

# 빌드
npm install &amp;&amp; npm run build

# 전체 서비스 중지
pm2 stop all

# 전체프로세스 재시작
pm2 start ecosystem.config.js
pm2 save

# 로그 확인
pm2 logs

# 헬스체크
curl &lt;https://domain/api/health&gt;
</code></pre>
<h1>4. 체크리스트</h1>
<p>수작업시 발생하는 인적오류를 최소화하기위해 공통된 체크리스트를 기반으로 배포를 진행하여 담당자가 바뀌더라도 안정적인 배포시스템을 유지한다.</p>
<h2><strong>4.2. 배포전 체크리스트</strong></h2>
<ul>
<li>[ ]  CI 빌드 및 테스트 성공 여부 확인</li>
<li>[ ]  DB 마이그레이션 필요 여부 점검</li>
</ul>
<h2><strong>4.3. 배포진행 체크리스트</strong></h2>
<ul>
<li>[ ]  배포 브랜치 확인</li>
<li>[ ]  새로운 코드 git pull 여부</li>
<li>[ ]  서버상태확인</li>
<li>[ ]  기존 서버 중지</li>
<li>[ ]  신규 빌드 및 실행</li>
<li>[ ]  배포후 서버 활성상태 확인</li>
<li>[ ]  헬스체크</li>
</ul>
<h2><strong>4.4. 에러 발생시 대응방안 체크리스트</strong></h2>
<ul>
<li>[ ]  에러로그 확인</li>
<li>[ ]  설정파일, 환경변수 재점검</li>
<li>[ ]  실행중인 포트 확인</li>
<li>[ ]  필요시 이전상태로 롤백</li>
<li>[ ]  배포 이슈 기록 및 공유</li>
</ul>
<h2><strong>4.5. 롤백 상황 발생시 체크리스트</strong></h2>
<ul>
<li>[ ]  데이터베이스 마이그레이션 복구</li>
<li>[ ]  롤백대상 커밋 확인 및 pull</li>
<li>[ ]  기존서비스 중지</li>
<li>[ ]  해당 커밋 재빌드 및 재배포</li>
<li>[ ]  로그확인</li>
<li>[ ]  헬스체크 확인</li>
</ul>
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


<p>Nginx 선정이유 : Caddy가 속도가 빠르고 간편하지만, 학습해보지않은 스택이므로 MVP의 빠른배포를 위해서 사용경험이 있고, 익숙한 Nginx를 선택</p>
<h1>7. 빅뱅배포 선정 이유</h1>
<ul>
<li><strong>MVP 단계 우선순위:</strong> 고가용성/무중단에 비용·복잡도를 투자하기보다 빠르고 단순하게 출시/운영하는 것이 핵심
<ul>
<li>시장 반응을 빨리 보고, 이후 실시간성 요구를 판단해 개선 예정</li>
</ul>
</li>
<li><strong>팀 규모 제약:</strong> DevOps 전담이 없는 2인 개발 → 운영 복잡도 최소화 필요
<ul>
<li>배포 과정을 눈으로 확인 가능, 문제 파악/제어가 빠름</li>
</ul>
</li>
<li><strong>V1 서비스 특성:</strong> CRUD 중심 + 실시간 요구 낮음 → 다운타임 리스크가 상대적으로 낮음
<ul>
<li>데이터 일관성은 중요하지만 고가용성의 우선순위는 낮음</li>
<li>트랜잭션 단위가 단순</li>
<li>사용자가 10분의 중단을 감내할 수 있는 수준이라고 가정</li>
</ul>
</li>
<li><strong>휴먼에러는 스크립트로 통제 가능</strong>
<ul>
<li>배포 프로세스를 스크립트로 표준화하여 “사람이 실수할 여지”를 최소화</li>
<li>순서 강제(빌드→중지→기동), 실패 즉시 종료, 헬스체크 통과 여부로 배포 성공 판정</li>
<li>배포 커밋/시간 기록으로 장애 시 원인 추적 및 롤백 판단을 단순화</li>
</ul>
</li>
<li><strong>다운타임 리스크 대응방안</strong>
<ul>
<li>새벽 활동 유저/타임존 유저에게는 큰 리스크 → 이탈 가능성 증가</li>
<li>서비스 점검중 공지 + 페이지로 보완가능</li>
<li>배포전 특정기능(ai배치프로그램) 비활성화</li>
</ul>
</li>
</ul>
<h1>8. 빅뱅 배포 방식 한계점</h1>
<ul>
<li><strong>가용성 손실 누적</strong>
<ul>
<li>1회 배포 약 5분 중단, 일 0.5~1회 배포 → 사용자 증가 시 체감 영향 증가</li>
<li>하루 1회 배포시 일일서비스 가용성 손실: 0.14%</li>
<li>현재는 규모가 적지만, 사용자 증가시 체감영향이 증가할것으로 예상</li>
</ul>
</li>
<li><strong>버전 업그레이드 시 리스크 확대</strong>
<ul>
<li>V2(채팅/WebSocket), V3(웹캠/WebRTC)처럼 실시간 기능 추가 시 다운타임 영향 급증</li>
</ul>
</li>
<li><strong>협업/개발 난이도 증가</strong>
<ul>
<li>동시 배포 시 충돌/누락</li>
<li>테스트 부족 → 핫픽스 증가, 프로덕션 버그 증가</li>
<li>마이그레이션 시간 예측/롤백 SQL 준비 부족 → 데이터 정합성 깨짐</li>
<li>배포 실패시 복구시간 증가 = 중단시간 증가</li>
</ul>
</li>
</ul>
<!-- notionvc: 85ec9eb2-2abf-43a1-b1d4-b2105dbe426d -->### **2.6.1. 절차**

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

### 2.6.2. 배포 스크립트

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

## **4.5. 롤백 상황 발생시 체크리스트**

- [ ]  데이터베이스 마이그레이션 복구
- [ ]  롤백대상 커밋 확인 및 pull
- [ ]  기존서비스 중지
- [ ]  해당 커밋 재빌드 및 재배포
- [ ]  로그확인
- [ ]  헬스체크 확인

# 5. 빅뱅배포 도입 배경 및 한계 분석

## 5.1. 목표

벤치마킹 : 열품타

규모 및 목표: 카테부 내부의 150명 대상 MVP출시

트래픽 : 낮음(거의 없음수준)

버젼별 아키텍쳐 요구사항

| 버전 | 기능 | 특징 |
| --- | --- | --- |
| **V1** | - 로그인<br>- 회원가입<br>- 플래너 배치(AI)<br>- 플래너 관리<br>- Task 생성 및 관리<br>- 알림<br>- 프로필 관리<br>- 내정보 관리 | - 실시간성이 낮음<br>- 개인 중심의 기능<br>- 복잡한 실시간 통신 없음<br>- AI를 통한 배치 프로그램 가동(*) |
| **V2** | - 다자간 채팅 (WebSocket)<br>- 실시간 메시지 송수신<br>- 알림과 연계된 실시간 서비스 | - 실시간성이 요구되는 작업 발생<br>- 소켓 서버 추가됨<br>- 대량의 메시지 관리 |
| **V3** | - 다자간 웹캠 (WebRTC)<br>- 방당 최대 20명<br>- 최대 N개의 독서실 유지 | - WebRTC 추가<br>- 미디어 서버 추가<br>- 방당 20명, 최대 N개의 실시간 통신 처리<br>- 채팅보다 더 높은 실시간성 |

## **5.2. 서비스 특성별 사용자수 분석**

| 종류 | MAU 대비 DAU 전환률 |
| --- | --- |
| SNS | 30~50% |
| 게임 | 20~50% |
| 이커머스 | 10~20% 미만 |
| 습관형 앱 | 20~30% |
| 디지털 캘린더 | 20~30% |
- 참고
    
    https://clevertap.com/blog/dau-vs-mau-app-stickiness-metrics/?utm_source=chatgpt.com
    
    https://medium.com/design-bootcamp/benchmark-dau-mau-ratios-for-b2b-saas-products-46a89247c866
    

## **5.3. 유사 서비스 사용자 수 분석**

| 종류 | MAU 대비 DAU 전환률 |
| --- | --- |
| 열품타 | 25%~30% |
| 노션 | 30~35% |
| 듀오링고 | 20~30% |
| 구글 캘린더 | 20% ~ 30% |
- 생산성앱 / 습관형앱 평균 DAU/MAU 전환률 25~30%
- 전체 성인의 70%가 생활 관리를 위해 디지털 캘린더에 의존
- 해당 규모로 MAU, DAU가정하여 활성 사용자 분석
- 참고
    
    https://www.thepmrepo.com/articles/how-duolingo-gamified-monthly-active-users-lessons-in-habit-formation
    

## **5.3. MOLIP 서비스 예상 트래픽 산정**

- 부트캠프 교육자 중 10명중 3명은 블레이버스 사용을 안한다고 가정(70% MAU전환 가정)
- MOLIP은 열품타 서비스와 유사함(DAU/MAU = 25%로 가정)
- 일정관리앱 하루 평균 사용시간: 10~20분 / 혹은 짧게 여러번
- 주로 아침(출퇴근시간), 저녁(마무리시간)에 일정 정리를 위해 트래픽 몰림

| 목표 | 150명 |
| --- | --- |
| MAU전환 | 105명 |
| DAU/MAU | 25% |
| DAU | 26명~32명 |
| 평균 동접자 | 약 1명 |
| 피크 타임 | 약 15명 |

### **5.3.1. MOLIP 서비스 트래픽 패턴**

- v1은 일정관리 기능만 있음
- 채팅/웹캠 기능 없으므로 장시간 체류x

| 하루 평균 활성 사용자 | 약 30명 |
| --- | --- |
| 사용자 1명당 접속횟수 | 5~10회 짧게 |
| 접속 목적 | 일정 확인
오늘 할 일 체크
집중 기록 시작/종료 |
| 1회 평균 세션길이 | 3~7분 |
| 1인 1일 총 사용시간 | 최대 30분 미만 |
| 특징 | 조회 중심
일부 쓰기 작업
DB부하가 낮음 |

### **5.3.2. 트래픽 유형별 분류**

| 트래픽 종류 | 비율 | 이유 |
| --- | --- | --- |
| Read | 약 70~80% | 일정 목록 조회
오늘 할일 조회
완료 여부 확인 |
| Write | 약 20~30% | 일정 추가/삭제
집중시작/종료
체크상태 변경 |

### 5.3.3. QPS예측

| 1인 1세션당 api호출 횟수 | 5~10회 |
| --- | --- |
| 하루 총 api호출 횟수 | 26명 *3세션 *10호출 = 약 500회/일 |
| 평균 QPS | 500 / 8640 = 0.06 QPS |
| 피크시간대 QPS | *10 가정시 0.06QPS |

### **5.3.4. 사용 기술 및 최소 스펙 기준**

| 종류 | RAM |
| --- | --- |
| Spring | 1.5GB |
| Next.js | 0.5GB |
| Fast api | 0.15GB |
| Mysql | 0.5GB |
| Nginx | 0.3GB |
| OS | 0.2GB |
| 총합 | 3.15GB |

### **5.3.4. 예상 트래픽에 따른 필요 스펙 산정**

- CPU : 2vCPU
- RAM : 4GB (운영 안정성과 여유분(캐시/버퍼/로그/스파이크)을 고려)
- 기간 : 3개월
- 사용자수 : 30명 이상

| 비교군 | AWS t3.medium | GCP e2-medium | Azure B2s | Naver SSD Standard |
| --- | --- | --- | --- | --- |
| RAM | 4GB | 4GB | 4GB | 4GB |
| CPU | 2vCPU | 2vCPU | 2vCPU | 2vCPU |
| 금액(시간당) | $0.052 | $0.043 | $0.052 | ₩117원 |
| 금액(월/730h) | 약 ₩54,900 | 약 ₩45,400 | 약 ₩54,900 | 약 ₩84000 |
| 장점 | 익숙한 환경
→ 개발속도 증가
→ 운영 리스크 적음 | 무료 크레딧 지원
비용 효율적
aws와 유사한 환경 | 무료 크레딧 지원 
Microsoft 생태게 와 결합이 강하다 | 국내 컴플라이언스 대응에 유리하다 |
| 단점 | GCP 보다 비쌈 | e2 계열은 “shared vCPU”라 지속적인 CPU 부하 워크로드에서 체감이 달라질 수 있음 | 플랫폼 학습 과금 구조 복잡 | 높은 비용, 레퍼런스 부족, 비글로벌 |
- 선정한 서버: AWS EC2 t3.medium
- 트레이드 오프 : aws는 익숙하지만 비쌈 vs GCP는 무료크레딧+비용효율적이지만 사용경험 적음
- 선정 이유 : GCP보다 비용이 더 비싸지만, aws를 사용하여 빠른 배포와 향후 확장성을 고려하는것이 gcp의 신규 플랫폼 학습보다 더 중요하다고 판단.

**향후 아키텍쳐 변경 계획**

- 활성 사용자 증가량에 따른 아키텍쳐 변화시점 예측
- 변경 시점 : 부트캠프 외 일반 사용자 유입 시작 시점

| 단계 | 기준(서버스펙에따라 맥시멈계산) | 변경내용 |
| --- | --- | --- |
| 1단계 | DAU 100명 이상
피크시간대 활성사용자 10~20명
피크시간대 응답지연, 배포시 불안정 | 서버 수평확장
ALB도입
 |
| 2단계 | DAU 300~500명 이상
피크시간대 활성사용자 50명
피크시간대 부하집중, 배포리스크 증가 | 캐시 도입
비동기처리 |
| 3단계 |  |  |

# 6. 웹서버 비교 및 Nginx선정이유

| **후보** | **핵심 포지션** | **강점(왜 쓰나)** |  **추천 시나리오** | **운영 난이도** |
| --- | --- | --- | --- | --- |
| **Apache HTTP Server** | 전통 웹서버 + 리버스 프록시 가능 | 모듈 생태계 풍부, 기능 다양(레거시 친화) | 이미 Apache 기반 운영/레거시 연동이 많을 때 | 중 |
| **Nginx** | 웹서버 + 고성능 Reverse Proxy | 가볍고 빠름, 정적 파일 서빙 강함, 리버스 프록시/로드밸런싱 보편적 | **단일/소수 서버에서 FE/BE 경로 분기(/ → Next, /api → Spring) + SSL 종료** | 중(표준) |
| **HAProxy** | 로드밸런서/프록시 특화 | 고성능, 신뢰성, 헬스체크/로드밸런싱 강함 | 트래픽 많고 LB/헬스체크 중심으로 깔끔하게 가져가고 싶을 때(정적은 CDN/별도) | 중~상 |
| **Traefik** | 클라우드 네이티브 프록시/Ingress | Docker/K8s 서비스 자동 발견, 라우팅 자동화, Let’s Encrypt 자동화 | **Docker Compose/K8s로 운영**하면서 서비스가 늘거나 스케일링할 때 | 중~상 |
| **Caddy** | 간편 웹서버 + Reverse Proxy | 설정 쉬움, 자동 SSL(HTTPS) “바로 됨”, 운영 편함 | “설정 최소 + HTTPS 빨리”가 목표인 소~중규모 운영, 개인/팀 프로젝트에 특히 편함 | 하~중 |

Nginx 선정이유 : Caddy가 속도가 빠르고 간편하지만, 학습해보지않은 스택이므로 MVP의 빠른배포를 위해서 사용경험이 있고, 익숙한 Nginx를 선택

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