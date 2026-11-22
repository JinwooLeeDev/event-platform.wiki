[[Home]] · [[작업 순서]] · [[Issue 작성 및 관리]]

# 🛠 Git 문제 해결

Git을 사용하다 자주 만나는 문제와 해결 방법을 정리합니다. 이 문서에서는 Issue `#12`, 브랜치 `f/12`를 예시로 씁니다.

명령을 실행하기 전에는 **현재 브랜치와 변경된 파일을 먼저 확인**합니다.

```bash
git status
git branch --show-current
```

> ⚠️ `git reset --hard`, `git push --force`, `git clean`은 되돌릴 수 없는 명령입니다. 아래 문서에서 쓰라고 한 상황이 아니면 팀과 상의 없이 실행하지 않습니다.

---

## 📑 목차

| 상황 | 바로가기 |
| --- | --- |
| 작업 중인 브랜치에 최신 `main`을 받고 싶다 | [1](#1-작업-중인-브랜치에-최신-main-병합하기) |
| 병합하다 충돌이 났다 | [2](#2-파일-충돌이-일어났다면) |
| Pull·브랜치 이동이 "로컬 변경 사항" 때문에 거절된다 | [3](#3-pull이나-브랜치-이동이-로컬-변경-사항-때문에-거절된다면) |
| Push가 `rejected`로 거절된다 | [4](#4-push가-rejected로-거절된다면) |
| 다른 컴퓨터에서 작업을 이어서 하고 싶다 | [5](#5-다른-컴퓨터에서-작업-브랜치를-이어받으려면) |
| 고친 파일을 처음 상태로 되돌리고 싶다 | [6](#6-수정한-파일을-main-상태로-되돌리려면) |
| 올리면 안 되는 파일을 `add`·Commit했다 | [7](#7-잘못된-파일을-add-했거나-commit했다면) |
| `main`에서 작업해 버렸다 | [8](#8-main-브랜치에서-작업해-버린-것을-뒤늦게-알았다면) |
| Commit 메시지를 잘못 썼다 | [9](#9-commit-메시지를-잘못-썼다면) |
| Windows에서 `unlink`·`unknown object type` 오류가 난다 | [10](#10-windows에서-git-gc-unlink-또는-unknown-object-type-오류가-난다면) |
| `gradlew.bat`이 실행되지 않는다 | [11](#11-gradlewbat이-실행되지-않는다면) |

---

## 1. 작업 중인 브랜치에 최신 main 병합하기

다른 팀원의 코드가 `main`에 Merge되었을 때, 내 브랜치에도 반영해 충돌을 미리 해결하는 절차입니다.

```bash
# 1. 현재 변경 상태 확인
git status --short

# 2. 남은 작업이 있으면 먼저 Commit
git add <파일 경로>
git commit -m "wip(user): 작업 중간 저장 (f/12)"

# 3. 원격 main 최신 정보 가져오기
git fetch origin

# 4. 원격 main을 현재 브랜치에 병합
git merge origin/main
```

충돌이 없으면 서버를 실행해 정상 동작을 확인한 뒤 Push합니다. 충돌이 나면 [2](#2-파일-충돌이-일어났다면)로 갑니다.

> `git switch main` → `git pull origin main` → `git switch f/12` → `git merge main` 순서로 해도 결과는 같습니다.

---

## 2. 파일 충돌이 일어났다면

먼저 충돌한 파일을 확인합니다.

```bash
git status
```

`both modified`로 표시된 파일을 열면 다음과 같은 표시가 있습니다.

```text
<<<<<<< HEAD
내 브랜치의 내용
=======
가져온 main의 내용
>>>>>>> origin/main
```

1. 두 내용을 비교해 최종적으로 쓸 코드만 남깁니다. **두 코드가 모두 필요한 경우가 많으니** 한쪽을 통째로 지우기 전에 확인합니다.
2. `<<<<<<<`, `=======`, `>>>>>>>` 표시를 모두 지웁니다.
3. 서버를 실행해 테스트합니다.
4. 충돌을 해결한 파일만 추가하고 Commit합니다.

```bash
git add src/main/java/.../RegistrationService.java
git commit -m "chore: main 병합 충돌 해결 (f/12)"
git push
```

- 어느 코드를 남길지 모르겠다면 **임의로 지우지 말고** 그 코드를 작성한 팀원에게 먼저 확인합니다.
- 다른 담당자의 파일에서 충돌을 해결했다면 PR 본문 맨 위에 적어 확인을 요청합니다.
- 병합을 처음부터 다시 하고 싶으면 아래 명령으로 병합 전 상태로 돌아갑니다.

```bash
git merge --abort
```

---

## 3. Pull이나 브랜치 이동이 "로컬 변경 사항" 때문에 거절된다면

```text
error: Your local changes to the following files would be overwritten by merge
error: Your local changes to the following files would be overwritten by checkout
```

아직 Commit하지 않은 수정이 있어서 Git이 덮어쓰기를 막은 것입니다.

**방법 1. 작업 내용을 Commit한다 (권장)**

```bash
git add <파일 경로>
git commit -m "wip(user): 작업 중간 저장 (f/12)"
git pull origin main        # 또는 git switch <브랜치>
```

**방법 2. 잠시 치워 두었다가 다시 꺼낸다**

```bash
git stash push -m "f/12 작업 중"
git pull origin main        # 또는 git switch <브랜치>
git stash pop
```

- `stash pop`에서 충돌이 나면 [2](#2-파일-충돌이-일어났다면)와 같은 방법으로 해결합니다.
- `git stash list`로 치워 둔 내용을 확인할 수 있습니다. 오래 쌓아 두지 않습니다.

---

## 4. Push가 rejected로 거절된다면

```text
! [rejected]  f/12 -> f/12 (fetch first)
! [rejected]  f/12 -> f/12 (non-fast-forward)
```

원격 브랜치에 내 컴퓨터에 없는 Commit이 있다는 뜻입니다 (다른 컴퓨터에서 Push했거나, GitHub 화면에서 파일을 고친 경우).

```bash
git pull origin f/12
# 충돌이 나면 2번처럼 해결
git push
```

- `git push --force`로 덮어쓰지 않습니다. 원격의 Commit이 사라집니다.
- `main`으로의 Push가 거절된다면 정상입니다. `main`에는 직접 Push하지 않고 PR로 반영합니다.

---

## 5. 다른 컴퓨터에서 작업 브랜치를 이어받으려면

먼저 기존 컴퓨터에서 작업 내용을 Commit하고 Push합니다.

```bash
git add <파일 경로>
git commit -m "wip(user): 작업 중간 저장 (f/12)"
git push -u origin f/12
```

다른 컴퓨터에서 원격 브랜치를 가져옵니다.

```bash
git fetch origin
git switch -c f/12 --track origin/f/12
```

그 컴퓨터에 `f/12` 브랜치가 이미 있다면 최신 내용만 받습니다.

```bash
git switch f/12
git pull origin f/12
```

- `.env`는 Git에 올라가지 않으므로 새 컴퓨터에서 `.env.example`을 복사해 다시 만듭니다.

---

## 6. 수정한 파일을 main 상태로 되돌리려면

먼저 되돌릴 내용을 확인합니다.

```bash
git diff -- src/main/java/.../UserService.java
```

문제가 없다면 그 파일만 로컬 `main`에 저장된 상태로 되돌립니다.

```bash
git restore --source=main -- src/main/java/.../UserService.java
```

마지막 Commit 상태로만 되돌리려면 `--source` 없이 씁니다.

```bash
git restore -- src/main/java/.../UserService.java
```

> 이 명령을 실행하면 그 파일의 **Commit하지 않은 수정 내용이 사라집니다.** 필요한 내용이 없는지 반드시 먼저 확인합니다.

브랜치 전체를 원격 `main`과 똑같이 만들어야 할 때만 아래 명령을 씁니다. Commit하지 않은 모든 수정이 사라집니다.

```bash
git fetch origin
git reset --hard origin/main
```

---

## 7. 잘못된 파일을 add 했거나 Commit했다면

### case: `git add`만 했고 아직 Commit 전

추가만 취소합니다. 파일 내용은 그대로 남습니다.

```bash
git restore --staged uploads/files/test.png
```

### case: Commit했고 저장소에서 지워야 할 때

파일을 저장소와 내 컴퓨터에서 모두 지우려면:

```bash
git rm debug-log.txt
git commit -m "chore: 잘못 추가한 파일 삭제 (f/12)"
git push
```

파일은 내 컴퓨터에 남겨 두고 저장소에서만 지우려면, 먼저 `.gitignore`에 추가한 뒤:

```bash
git rm --cached .env
git add .gitignore
git commit -m "chore: 환경 설정 파일 추적 제외 (f/12)"
git push
```

> 🚨 **비밀번호·API 키(`.env`, 결제 키, 메일 비밀번호)를 올렸다면** 파일 삭제만으로 끝내지 않습니다. 삭제해도 과거 Commit 기록에는 남아 있으므로 **해당 비밀번호와 키를 즉시 변경**하고 팀장에게 알립니다.

---

## 8. main 브랜치에서 작업해 버린 것을 뒤늦게 알았다면

### case: 아직 Commit 전

수정한 파일을 그대로 둔 채 작업 브랜치를 만듭니다. `git add`를 한 뒤라도 방법은 같습니다.

```bash
git switch -c f/12
```

수정 내용과 add 상태가 새 브랜치로 그대로 따라갑니다. 이어서 작업하면 됩니다.

### case: Commit 후, Push 전

잘못 만든 Commit을 작업 브랜치에 보존합니다.

```bash
git switch -c f/12
```

그다음 `main`을 원격 저장소와 같은 상태로 되돌립니다.

```bash
git switch main
git fetch origin
git reset --hard origin/main
```

> `reset --hard`를 실행하면 Commit하지 않은 수정 내용은 사라집니다. 실행 전에 `git status`로 남은 작업이 없는지 확인합니다.

### case: Push 후

이미 원격 `main`에 공유된 Commit이므로 **팀원에게 먼저 알립니다.** 강제 Push로 기록을 지우지 않고, 되돌리는 Commit을 추가합니다.

```bash
git switch main
git pull origin main
git revert <잘못된_커밋_ID>
git push origin main
```

이제 되돌린 `main`에서 작업 브랜치를 만들고, 기존 Commit의 작업 내용을 다시 적용합니다.

```bash
git switch -c f/12
git cherry-pick <잘못된_커밋_ID>
git push -u origin f/12
```

이후 작업 브랜치에서 테스트하고 Pull Request를 작성합니다.

> `main`에 보호 규칙이 걸려 있어 Push가 막힌다면, `revert` Commit도 별도 브랜치에서 PR로 올립니다.

---

## 9. Commit 메시지를 잘못 썼다면

### case: 아직 Push 전 (마지막 Commit)

```bash
git commit --amend -m "feat(user): 사용자 목록 조회 API 추가 (f/12)"
```

### case: 이미 Push했다면

메시지를 고치려고 강제 Push하지 않습니다. 다음 Commit부터 규칙에 맞게 쓰고, PR 본문에 설명을 남깁니다.

---

## 10. Windows에서 git gc unlink 또는 unknown object type 오류가 난다면

`git pull`·`git fetch` 중 다음과 같은 메시지가 나올 수 있습니다.

```text
Unlink of file '.git/objects/pack/pack-xxxx.idx' failed. Should I try again? (y/n)
error: unknown object type ...
```

IntelliJ, 백신, 탐색기 등이 `.git` 안의 파일을 잡고 있어 Git의 자동 정리(gc)가 파일을 지우지 못한 경우입니다.

1. `Should I try again?`에는 `n`을 입력해 넘어갑니다.
2. 저장소가 정상인지 확인합니다.

```bash
git fsck
```

3. 오류가 없다면 당분간 자동 정리를 끄고 가져옵니다.

```bash
git -c gc.auto=0 fetch origin
git -c gc.auto=0 pull origin main
```

4. IntelliJ를 끈 상태에서 나중에 정리를 실행합니다.

```bash
git gc
```

- `git fsck`에서 `missing`, `broken` 같은 오류가 나오면 작업 내용을 Push해 둔 뒤 저장소를 새로 Clone합니다.

---

## 11. gradlew.bat이 실행되지 않는다면

```text
Error: Could not find or load main class org.gradle.wrapper.GradleWrapperMain
```

`gradle/wrapper/gradle-wrapper.jar`가 없을 때 나는 오류입니다. 현재 저장소에는 `gradle-wrapper.properties`만 있고 `.jar`는 올라가 있지 않습니다 (`.gitignore`에는 올리도록 예외 처리되어 있음).

- **IntelliJ에서 실행합니다.** IntelliJ는 자체 Gradle로 빌드하므로 이 파일 없이도 실행됩니다 (오른쪽 `Gradle` 탭 → `Tasks` → `application` → `bootRun`, 또는 `EventPlatformApplication` 실행).
- 근본 해결: Gradle이 설치된 팀원이 `gradle wrapper`로 `gradle-wrapper.jar`를 만들어 `git add gradle/wrapper/gradle-wrapper.jar`로 PR을 올립니다. 그 뒤에는 모든 팀원이 `gradlew.bat bootRun`으로 실행할 수 있습니다.

---

## 📚 참고 문서

- [Git 공식 문서 (한국어)](https://git-scm.com/book/ko/v2)
- [[작업 순서]] — 브랜치 생성부터 Merge까지의 전체 흐름
