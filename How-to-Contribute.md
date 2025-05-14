## Branch Strategy
![image](https://github.com/user-attachments/assets/fd16d4a7-7ac6-49c4-819b-1e30803511e1)

빠른 기간 내 개발이 목표이므로 MVP 기간 동안 Github Flow로 진행한다. [관련 링크](https://velog.io/@gmlstjq123/Git-Flow-VS-Github-Flow)

### Branch Type
|타입|설명|
|---|---|
|main|제품 배포, 공통 작업 (template, github actions, ...)|
|feat|기능 개발, 리팩터링, 성능 개선 작업|
|fix|버그 수정 작업|
|release|배포대상 `feat` 가 모이는 브랜치|

### Branch Format
`branch-type/#issue-id`    
`release/#yyyymmdd`

### Work Flow 
![Image](https://github.com/user-attachments/assets/b2eb9964-855e-42b9-851e-d7feef6d420f)
---

## Commit Strategy
> Angular js Commit Convention을 기반 [관련 링크](https://gist.github.com/stephenparish/9941e89d80e2bc58a153)

### Commit Type
|타입|설명|
|---|---|
|feat|새로운 기능 추가 작업 시|
|fix|버그 해결 작업 시|
|docs|문서 작업 시|
|refactor|코드 품질을 위해 개선 작업 시|
|perf|성능 개선 작업 시|
|test|누락된 테스트 추가 작업 시|
|chore|위에서 언급되지 않은 작업 시|

### Commit Format
```
<subject> - Required
commit-type: subject (#issue-id)

<body> - Required
* description1
* description2

<footer> - Optional
* changeLog1
* changeLog2
```

커밋 메세지 제한은 아래 규칙을 지킵니다. (angular js convention 과 다른 부분)
1. issue number를 제외한 제목은 50자를 초과하지 않는다.
2. body 및 footer는 한줄 당 72자를 초과하지 않는다.
3. body 의 주요 작업 내역은 `* A 테스트`와 같이 리스트로 표현한다.
4. footer 에는 자유 양식으로 최대한 변경 사항에 대해 작성하고 근거를 작성한다.

---

## Contribution Rules

1) 작업에 대한 브랜치를 생성
2) 작업 내역에 대해 commit
3) 작업이 완료된 브랜치는 push
4) 해당 브랜치 Pull Request 생성
5) 팀원이 코드 리뷰
  5-1) 수정 사항이 있을 경우 `2번`부터 다시
6) main에 merge
7) 작업한 브랜치 제거

### Example

> 회원가입 기능 구현 이슈 작업

```
$ git checkout -b feat/#1

... 작업

$ git commit -am "feat: 사용자 회원가입 기능 구현 (#1)" -m "

* 회원가입 로직 구현
* 회원가입 단위 테스트
* 회원가입 문서화

주요 변경 사항 없음.
"
$ git push origin feat/#1

... PR 생성

... 코드 리뷰

$ git branch -D feat/#1
$ git push origin --delete feat/#1
```

### ref
- https://yozm.wishket.com/magazine/detail/1558/ (브랜치 전략 수