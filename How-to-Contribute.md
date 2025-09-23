# Contributing Guide

GreenWiNit 백엔드 프로젝트에 기여하는 방법을 안내합니다.

## 📋 목차

- [브랜치 전략](#브랜치-전략)
- [커밋 전략](#커밋-전략)
- [기여 방법](#기여-방법)
- [코드 리뷰 프로세스](#코드-리뷰-프로세스)
- [개발 환경 설정](#개발-환경-설정)

---

## 🌿 브랜치 전략

![GitHub Flow](https://github.com/user-attachments/assets/fd16d4a7-7ac6-49c4-819b-1e30803511e1)

빠른 기간 내 개발이 목표이므로 MVP 기간 동안 **GitHub Flow**로 진행합니다.

> 📚 **참고**: [Git Flow vs GitHub Flow 비교](https://velog.io/@gmlstjq123/Git-Flow-VS-Github-Flow)

### 🏷️ 브랜치 타입

| 타입       | 설명                          | 사용 시기                          | 예시                              |
|------------|-------------------------------|-----------------------------------|-----------------------------------|
| **main**   | 제품 배포 브랜치              | 배포 가능한 코드                  | `main`                           |
| **feat**   | 기능 개발                     | 새로운 기능 개발 시               | `feat/user-authentication`       |
| **fix**    | 버그 수정                     | 버그나 오류 수정 시               | `fix/login-bug`                  |
| **hotfix** | 긴급 수정                     | 프로덕션 긴급 수정 시             | `hotfix/security-patch`          |
| **docs**   | 문서 작업                     | README, API 문서 등 작성 시       | `docs/update-api-docs`           |
| **refactor**| 리팩토링                   | 코드 품질 개선 시                | `refactor/code-optimization`     |
| **perf**   | 성능 개선                     | 성능 최적화 시                    | `perf/database-query-optimization`|
| **test**   | 테스트 코드                   | 누락된 테스트 추가 시             | `test/integration-tests`         |
| **chore**  | 유지보수                      | 설정 변경, 의존성 업데이트 등     | `chore/update-dependencies`      |

### 📝 브랜치 명명 규칙

```
{브랜치타입}/{설명}
```

**규칙:**
- **슬래시(`/`)로 구분**된 형식 사용
- **브랜치 타입은 소문자**로 작성
- **설명은 kebab-case**로 작성 (하이픈 사용)
- **가능한 한 구체적**으로 작성

**올바른 예시:**
- ✅ `feat/user-authentication`
- ✅ `fix/login-button-alignment`
- ✅ `hotfix/security-vulnerability`
- ✅ `docs/api-documentation-update`

**잘못된 예시:**
- ❌ `Feature/UserAuthentication` (대문자 사용)
- ❌ `fixlogin` (구분자 없음)
- ❌ `feat/user_auth` (underscore 사용)
- ❌ `feat/` (설명 없음)

---

## 📝 커밋 전략

Angular JS Commit Convention을 기반으로 한 규칙을 따릅니다.

> 📚 **참고**: [Angular JS Commit Convention](https://gist.github.com/stephenparish/9941e89d80e2bc58a153)

### 🔖 커밋 타입

| 타입       | 설명                          | 예시                              |
|------------|-------------------------------|-----------------------------------|
| **feat**   | 새로운 기능 추가              | 회원가입, 로그인 기능 등          |
| **fix**    | 버그 해결                     | 로그인 오류, UI 버그 등           |
| **docs**   | 문서 작업                     | README, API 문서 업데이트         |
| **refactor**| 코드 리팩토링                 | 함수 분리, 중복 코드 제거         |
| **perf**   | 성능 개선                     | 데이터베이스 쿼리 최적화         |
| **test**   | 테스트 코드                   | 단위 테스트, 통합 테스트 추가     |
| **chore**  | 유지보수 작업                 | 의존성 업데이트, 설정 변경        |

### 📋 커밋 메시지 형식

```
커밋타입: 간단한 설명 (#이슈번호)

* 상세한 설명 1
* 상세한 설명 2
* 상세한 설명 3

변경 사항에 대한 추가 설명 (선택사항)
이슈 링크나 참고 자료 (선택사항)
```

### 📏 커밋 메시지 규칙

1. **제목 (Required)**
   - 이슈 번호 제외 50자 이내
   - 첫 글자는 대문자로 시작
   - 끝에 마침표(.) 금지
   - `커밋타입: 설명` 형식

2. **본문 (Required)**
   - 한 줄 당 72자 이내
   - 무엇을 왜 변경했는지 설명
   - 주요 작업 내역은 `*`로 리스트 표현

3. **꼬리말 (Optional)**
   - 이슈 링크, 참고 자료 등
   - 자유 양식으로 작성

**올바른 예시:**
```bash
feat: 사용자 인증 기능 구현 (#123)

* JWT 토큰 기반 로그인 로직 구현
* 사용자 세션 관리 기능 추가
* 비밀번호 해싱 처리 개선

Close #123
관련 PR: #124
```

**잘못된 예시:**
```bash
# ❌ 너무 긴 제목
feat: This is a very long commit message that exceeds the 50 character limit for the subject line

# ❌ 제목에 마침표
fix: 로그인 버그 수정.

# ❌ 본문 없음
feat: 새로운 기능 추가
```

---

## 🤝 기여 방법

### 1단계: 작업 브랜치 생성
```bash
# 현재 브랜치 확인
$ git branch

# 새로운 기능 브랜치 생성
$ git checkout -b feat/user-authentication

# 또는 특정 이슈와 연결
$ git checkout -b feat/user-authentication-#123
```

### 2단계: 작업 진행 및 커밋
```bash
# 작업 진행
$ # ... 코드 수정 ...

# 변경사항 스테이징
$ git add .

# 커밋 (Husky가 자동으로 메시지 형식 검사)
$ git commit -m "feat: 사용자 인증 기능 구현 (#123)

* JWT 기반 로그인 로직 구현
* 사용자 세션 관리 추가
* 보안 강화 처리 적용

Close #123"
```

### 3단계: 원격 저장소에 푸시
```bash
# 브랜치 푸시 (Husky가 브랜치명 형식 검사)
$ git push origin feat/user-authentication

# 푸시 성공 시
✅ Branch name 'feat/user-authentication' is valid.
✅ Commit message format is valid.
```

### 4단계: Pull Request 생성

1. GitHub에서 **Compare & pull request** 버튼 클릭
2. PR 템플릿에 따라 작성
3. **Reviewers**와 **Assignees** 지정
4. **Labels** 설정 (예: `feature`, `bug`, `documentation`)

### 5단계: 코드 리뷰

- 팀원이 코드 리뷰 진행
- 요청된 수정사항 반영
- 모든 리뷰어가 승인하면 머지

### 6단계: 브랜치 정리
```bash
# 로컬 브랜치 삭제
$ git branch -d feat/user-authentication

# 원격 브랜치 삭제
$ git push origin --delete feat/user-authentication
```

---

## 🔍 코드 리뷰 프로세스

### 📋 리뷰 체크리스트

**코드 품질:**
- [ ] 코드 스타일 준수 (Checkstyle)
- [ ] 테스트 코드 작성/업데이트
- [ ] 문서 업데이트
- [ ] 보안 취약점 확인

**기능 확인:**
- [ ] 요구사항 충족
- [ ] 에러 처리 적절
- [ ] 성능 영향 고려
- [ ] 기존 기능과 호환성

### 💬 리뷰 코멘트 예시

**좋은 리뷰 코멘트:**
```markdown
❓ **질문**: 이 부분에서 null 체크가 필요한가요?

💡 **제안**: Optional을 사용하면 더 간결할 것 같습니다.

🐛 **버그**: 이 로직에서 NPE가 발생할 수 있습니다.

✅ **칭찬**: 테스트 케이스가 잘 작성되었습니다!
```

---

## 🛠️ 개발 환경 설정

### 필수 요구사항

- **Java 17** 이상
- **Gradle** 7.0 이상
- **Node.js** 16 이상 (Husky 사용을 위해)

### 🚀 빠른 시작

```bash
# 1. 프로젝트 클론
$ git clone <repository-url>
$ cd backend

# 2. 의존성 설치 (Husky 자동 설치)
$ npm install

# 3. 애플리케이션 실행
$ ./gradlew bootRun
```

### 🔧 Husky Git 훅 설정

이 프로젝트는 **Husky**를 사용하여 코드 품질을 자동으로 검사합니다.

#### 설정된 훅

**commit-msg 훅:** 커밋 메시지 형식 검사
```bash
# ✅ 허용되는 형식
feat: 새로운 기능 추가 (#123)
fix: 버그 수정 (#124)

# ❌ 거부되는 형식
새로운 기능 추가 (타입 없음)
feat: 새로운 기능 추가. (마침표 있음)
```

**pre-push 훅:** 브랜치명 형식 검사
```bash
# ✅ 허용되는 브랜치
feat/user-authentication
fix/login-bug
hotfix/security-patch

# ❌ 거부되는 브랜치
feature-user-auth (잘못된 구분자)
Feat/UserAuth (대문자 사용)
new-feature (타입 없음)
```

#### 훅 우회 방법

**긴급한 경우에만 사용하세요!**
```bash
# 커밋 훅 우회
$ git commit --no-verify -m "메시지"

# 푸시 훅 우회
$ git push --no-verify origin 브랜치명
```

---

## 📚 추가 자료

### 참고 링크
- [GitHub Flow 가이드](https://docs.github.com/en/get-started/quickstart/github-flow)
- [Angular JS Commit Convention](https://gist.github.com/stephenparish/9941e89d80e2bc58a153)
- [Husky 공식 문서](https://typicode.github.io/husky/)
- [Commitlint 규칙](https://commitlint.js.org/)

### 관련 문서
- [코딩 컨벤션](https://github.com/GreenWiNit/backend/wiki/Coding-Convention)
- [API 문서](https://github.com/GreenWiNit/backend/wiki/API-Documentation)

---

## 🤝 팀 기여자

| 이름     | 역할          | GitHub                           |
|----------|---------------|----------------------------------|
| 김지환   | Backend Lead  | [@jihwankim128](https://github.com/jihwankim128) |
| 최윤정   | Backend       | [@yunjeooong](https://github.com/yunjeooong)     |
| 김지호   | Backend       | [@JEEEEEEHO](https://github.com/JEEEEEEHO)       |

---

*문서 최종 수정일: 2025년 9월 23일*
*문의사항은 팀 리더에게 연락해주세요! 📧*