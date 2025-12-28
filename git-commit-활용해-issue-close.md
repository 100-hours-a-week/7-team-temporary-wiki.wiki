## 참고 - git commit 활용해 wiki issue close 하기

### 1. MOLIP 프로젝트를 프로젝트로 지정 한 뒤 Spring-Backlog 칸반 보드 issue 생성

![image.png](attachment:f165c30b-c21d-4a9a-813f-e8691ce63449:image.png)

### 2. Commit 메시지에 issue 번호 등록 → 자동으로 커밋을 등록한 issue와 연결

![image.png](attachment:7dd9b316-c7f5-4df2-84ad-6b6bfeeb50f8:image.png)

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

![image.png](attachment:ae6795f2-5b3f-4c93-8614-b8b5af86c202:image.png)

다음과 같이 종료할 issue를 지정하고, Wiki Repo에 PR을 올린다.

이후 Merge를 진행하면

![image.png](attachment:702eb87e-38a8-4f7b-a7d4-a6607bd555f7:image.png)

![image.png](attachment:9fe95749-e372-4b21-ab0a-e83904bd276d:image.png)

다음과 같이 issue가 자동으로 종료된다.