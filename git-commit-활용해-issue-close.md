### 1. MOLIP 프로젝트를 프로젝트로 지정 한 뒤 Spring-Backlog 칸반 보드 issue 생성

<img width="1211" height="526" alt="image" src="https://github.com/user-attachments/assets/5757b3ce-735b-44b7-a7f4-4df97d3814aa" />

### 2. Commit 메시지에 issue 번호 등록 → 자동으로 커밋을 등록한 issue와 연결

<img width="1011" height="566" alt="image (1)" src="https://github.com/user-attachments/assets/ef6a6602-b975-4248-98b9-870887134c1d" />

```java
git commit -m "feat : #10/issue 테스트"
```

### 3. ipull Request를 작성하기 위해 기능 구현이 완료된 브랜치를 push

```java
git push origin feat/#10/issue-test
```

### 4. PR와 issue 연결 후 close

issue 키워드는 다음 키워드와 함께 커밋 메시지를 작성하면 issue가 자동으로 종료된다.

- close
- closes
- closed
- fix
- fixes
- fixed
- resolve
- resolves
- resolved

<img width="1022" height="462" alt="image (2)" src="https://github.com/user-attachments/assets/28fb76e8-6d33-4dee-82c0-54a6bca8545b" />

다음과 같이 종료할 issue를 지정하고, Wiki Repo에 PR을 올린다.

이후 Merge를 진행하면

<img width="1049" height="503" alt="image (3)" src="https://github.com/user-attachments/assets/5c90790f-ca80-45fd-8c83-7122db25c352" />

<img width="407" height="288" alt="image (4)" src="https://github.com/user-attachments/assets/d61271c5-8cfe-4348-b993-d654df895516" />

다음과 같이 issue가 자동으로 종료된다.