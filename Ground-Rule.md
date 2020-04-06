# todo-3
TODO 리스트 서비스 - 3팀

## Members
🔙BackEnd: Alex, Mocha
<br>
🍊FrontEnd: Ari
<br>
🙆🏻‍♀️iOS: Lena


## Commit Message 

### Form

```
[이슈 번호] 커밋 타입(대문자로 시작): 커밋 제목

- 커밋 내용 1
- 커밋 내용 2
  - 커밋 내용 2-1
  ...
```

### Type

|타입|설명|
|--|--|
|`Feat`|새로운 기능 추가
|`Fix`|버그 수정
|`Docs`|문서 작업, 수정
|`Refactor`|코드 리팩토링
|`Style`|코드 컨벤션 수정(함수/변수명 변경 포함)
|`Test`|테스트 코드 작성
|`Chore`|소스 코드를 건들지 않는 작업(빌드 업무 수정)

### Title

- **한글**로 작성
- **한 줄**로 작성
- **명령형**으로 작성

### Content

- 필요한 경우에만 작성
- 내용은 `-` 로 구분

## Branch

- Gitlab flow 사용
- `feature` 브랜치의 경우, `feature/클래스명/기능명` 으로 작성
- `hotfix`의 경우, `hotfix` 브랜치를 만들어서 `master` 에 `merge` 후, 정상작동 확인 후 `develop` 브랜치에도 `merge` 

## Issue

 

### Form

```
[클래스명] 이슈 제목
```
+클래스별 Label

### Feat 관련 큰 단위 이슈

- 이슈 내부 체크박스로 진행사항 관리
- 하나의 Issue 에 하나의 Pull Request 

### Fix / Refactor 관련 작은 단위 이슈

- 단위 별 이슈 생성 (체크박스 사용 X)
- 필요하면 즉시 이슈 작성

### Label 

- 타입별 라벨 부여

## Pull Request

- PR 내용에 `Fixed/Resolved 이슈 번호` 를 꼭 넣는다.

## Scrum & Review

### Scrum
☀️
- 언제: 오전 11시 30분
- 어디서: 슬랙에 공유. 진행상황 공유 및 Team 프로젝트 이슈 업데이트 (ex- [BE] 04/23 & 라벨 )
- 무엇을: 어제 회고, 오늘 컨디션, 오늘 목표 및 할 일 

🌝

- 언제: 오후 8시
- 어디서: 슬랙에 공유 및 깃허브 이슈 업데이트 슬랙에 공유. 
- 무엇을: 진행상황 공유 및 오전에 올렸던 각 Team 프로젝트 이슈에 진행상황 업데이트
