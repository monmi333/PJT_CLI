# 📅 Day 1 — 전원 관리(`pmset`) & 파일 필터링(`ls`, `grep`)

> **학습일**: 2026-12-02  
> **오늘의 실습**: 맥북 덮개를 닫아도 절전 모드로 들어가지 않게 설정하고, 원하는 파일만 필터링해서 조회하기

---

## 1. 오늘의 명령어 사전

| 명령어 / 기호 | 풀네임 (Full Name) | 뜻과 역할 | 실사용빈도 |
| :--- | :--- | :--- | :---: |
| **`pmset`** | **P**ower **M**anagement **Set**tings | macOS 전원·절전 설정 조회 및 변경 | ⭐⭐⭐ (맥 관리 시) |
| **`-g`** | **G**et | 설정 변경 없이 현재 상태만 조회 | ⭐⭐⭐⭐ |
| **`sudo`** | **S**uper**u**ser **Do** | 시스템 핵심 설정 변경을 위한 관리자 권한 실행 | ⭐⭐⭐⭐⭐ (필수) |
| **`-a`** | **A**ll | 배터리/충전 등 모든 전원 모드에 일괄 적용 | ⭐⭐⭐ |
| **`\|`** | **Pipe** (파이프) | 앞 명령어의 출력 결과를 뒤 명령어의 입력으로 전달 | ⭐⭐⭐⭐⭐ (필수) |
| **`grep`** | **G**lobal **R**egular **E**xpression **P**rint | 출력 내용 중 특정 단어가 포함된 줄만 추출(필터링) | ⭐⭐⭐⭐⭐ (필수) |
| **`ls`** | **L**i**s**t | 현재 폴더 내 파일 및 디렉토리 목록 출력 | ⭐⭐⭐⭐⭐ (필수) |
| **`-la`** | **l**ong + **a**ll | 숨김 파일(`a`) 포함 상세 정보(`l`)까지 모두 출력 | ⭐⭐⭐⭐⭐ (필수) |

---

## 2. 직접 따라 해본 실습 명령어

```bash
# 1. 현재 절전 비활성화 상태 조회 (0: 절전 켜짐 / 1: 절전 꺼짐)
pmset -g | grep SleepDisabled

# 2. 덮개 닫아도 절전 안 되게 끄기 (녹화/작업 시)
sudo pmset -a disablesleep 1

# 3. 작업 완료 후 반드시 원상복구 (배터리/발열 보호)
sudo pmset -a disablesleep 0

# 4. 특정 폴더에서 html 파일만 골라서 보기
ls -la ~/Antigravity/01_Projects/pokara | grep html
```

---

## 3. Git 초기 설정 & 원격 저장소 연결 (오늘 직접 겪은 실전)

| 명령어 / 옵션 | 풀네임 (Full Name) | 뜻과 역할 | 실사용빈도 |
| :--- | :--- | :--- | :---: |
| **`git init`** | **Git Init**ialize | 현재 폴더를 Git 버전 관리 저장소로 초기화 | ⭐⭐⭐ (최초 1회) |
| **`git add .`** | **Git Add** (All) | 현재 폴더의 모든 변경 파일을 스테이징(업로드 대기열)에 담기 | ⭐⭐⭐⭐⭐ (매일) |
| **`git commit -m`** | **Git Commit** (**M**essage) | 대기열에 담긴 파일들을 설명 메모(`-m`)와 함께 로컬에 저장 | ⭐⭐⭐⭐⭐ (매일) |
| **`git remote add`** | **Git Remote Add** | 로컬 저장소에 원격(GitHub) 주소 별명(`origin`)을 새로 등록 | ⭐⭐⭐ (최초 1회) |
| **`git remote set-url`** | **Git Remote Set URL** | 이미 등록된 원격 주소(`origin`)를 새 주소로 수정 | ⭐⭐⭐ (수정 시) |
| **`git remote -v`** | **Git Remote** (**V**erbose) | 현재 연결된 원격 저장소 주소를 자세히 확인 | ⭐⭐⭐⭐ |
| **`git push -u`** | **Git Push** (**U**pstream) | 로컬 커밋을 GitHub로 전송 (`-u`는 최초 1회 기본 연결 기억) | ⭐⭐⭐⭐⭐ (매일) |

### 💡 오늘 겪은 트러블슈팅 기록
* **상황**: `git remote add origin https://github.com/본인아이디/PJT_CLI.git`을 먼저 실행한 뒤, 뒤늦게 실제 아이디(`monmi333`)로 `git remote add origin ...`을 다시 실행함.
* **에러**: `error: remote origin already exists.` + `Repository not found.`
* **원인**: `add`는 이미 `origin`이라는 이름이 있으면 덮어쓰지 않고 막기 때문에, 기존 잘못된 주소(`본인아이디`)가 그대로 남아 `push`가 실패함.
* **해결**: `git remote set-url origin https://github.com/monmi333/PJT_CLI.git` 으로 기존 `origin` 주소를 덮어써서 해결!

