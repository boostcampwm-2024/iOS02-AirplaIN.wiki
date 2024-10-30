### 접두사

```
- feature: 기능 추가
- fix: 버그 수정
- refactor: 코드 품질 개선, 네이밍 수정
- docs: 문서작업
- style: 주석, 띄어쓰기 등 코드 변경이 없는 경우
- chore: 프로젝트 구조 변경, 패키지 관리 등
```

- 브랜치와 커밋은 소문자, 이슈와 PR은 대문자로 시작

### 브랜치

- https://techblog.woowahan.com/2553/
    - 을 따르되 release에서는 사소한 버그 fix만 하고 큰 기능 수정은 develop에서 브랜치 파서 수정하자
- 접두사/이슈번호-기능
    - ex. `feature/50-LoginView`
- 이슈에서 브랜치 생성하기..

### 이슈

- [접두사] 기능
    - `[Feature] LoginView 구현`
- 이슈 템플릿
    
    ```markdown
    ## 📋 Description
    - 이슈 Story 설명
    
    ## 📝 Todo
    - [ ] Task1
    - [ ] Task2
    
    ## 🐜 Etc
    기타 등등 및 참고한 내용 
    
    ```
    

### PR

- PR 올리고 Slack에 링크 올리기
    - 확인한 사람은 체크 이모지(✅) 달아주기
    - 코드 리뷰는 3시간 내로 달아주기 (00시 ~ 09시 제외)
- PR은 모두 리뷰하기
    - PR은 2명 이상 어푸루부 시 머지 !!
- PR은 셀프 머지 후 해당 브랜치 삭제
- [접두사] 기능
    - `[Feature] LoginView 구현`
- PR 템플릿
    
    ```markdown
    ## 🌁 Background
    <!-- 해당 PR을 작성하게 된 이유를 적어주세요. -->
    
    ## 📱 Screenshot
    <!-- 스크린샷이나 동영상을 첨부해주세요. -->
    | iPhone SE3 | iPhone 13 mini | iPhone 16 Pro |
    |--------|--------|--------|
    | 사진 | 사진 | 사진 |
    
    ## 👩‍💻 Contents
    <!-- 작업 내용을 적어주세요 -->
    
    ## ✅ Testing
    <!-- 테스트 방법을 적어주세요 -->
    - 테스트 목적과 상황
    
    - 시나리오 진행에 필요한 값
    
    - 시나리오 진행에 필요한 조건
    
    - 시나리오 완료 시 보장하는 결과
    
    ## 📝 Review Note
    <!-- PR과정에서 든 생각이나 개선할 내용이 있다면 적어주세요. -->
    
    ## 📣 Related Issue
    <!-- 관련 이슈를 적어주세요. -->
    - close #
    
    ## 📬 Reference
    <!-- 참고한 코드의 출처를 작성해주세요 -->
    
    ```
    

### 커밋

- 접두사: 기능(#이슈번호)
    - `feature: LoginView 구현(#50)`