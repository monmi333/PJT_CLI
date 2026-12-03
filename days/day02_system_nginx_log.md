# 📅 Day 2 — 시스템 운영 기초(`uptime`, `timedatectl`), 웹서버(`nginx`) & 로그 파이프라인(`grep`, `awk`)

> **학습일**: 2026-12-03  
> **오늘의 실습**: 시스템 가동 시간·타임존(KST) 설정, Nginx 웹서버 배포 및 404 접근 로그 필터링·파싱하기

---

## 1. 오늘의 명령어 사전

| 명령어 / 옵션 | 풀네임 (Full Name) | 뜻과 역할 | 실사용빈도 |
| :--- | :--- | :--- | :---: |
| **`shutdown -h +120`** | **Shutdown** (**H**alt) | 지정한 시간(120분) 후 시스템 자동 종료 예약 | ⭐⭐⭐ (서버 관리 시) |
| **`whatis`** | **What is** | 명령어의 용도 및 man page 한 줄 요약 조회 | ⭐⭐⭐⭐ |
| **`uptime`** | **Up Time** | 현재 시각, 총 가동 시간, 접속자 수, 부하율(Load Average) 확인 | ⭐⭐⭐⭐⭐ (필수) |
| **`uptime -p`** | **Uptime** (**P**retty) | 가동 시간을 읽기 쉬운 형태(`up 2 hours...`)로 출력 | ⭐⭐⭐⭐ |
| **`uptime -s`** | **Uptime** (**S**ince) | 시스템이 최초로 부팅된 기준 일시(`YYYY-MM-DD HH:MM:SS`) 확인 | ⭐⭐⭐⭐ |
| **`date`** | **Date** | 호스트 시스템의 현재 일시 및 타임존 출력 | ⭐⭐⭐⭐⭐ (필수) |
| **`timedatectl`** | **Time Date Control** | systemd 기반 시스템 시간 및 타임존 조회·변경 | ⭐⭐⭐⭐ |
| **`dnf install -y`** | **D**a**n**di**f**ied YUM | RHEL/Fedora 계열 패키지 자동 설치 (`-y`: 묻지 않고 진행) | ⭐⭐⭐⭐ |
| **`systemctl`** | **System Control** | systemd 서비스(데몬) 시작·중지·상태 확인·부팅 시 자동 실행 | ⭐⭐⭐⭐⭐ (필수) |
| **`curl`** | **C**lient **URL** | 터미널에서 HTTP 요청을 보내 응답 확인 | ⭐⭐⭐⭐⭐ (필수) |
| **`cp`** | **C**o**p**y | 파일 또는 디렉토리 복사 (수정 전 백업 용도로 필수) | ⭐⭐⭐⭐⭐ (필수) |
| **`tail -f`** | **Tail** (**F**ollow) | 파일의 마지막 부분을 실시간으로 추적하며 출력 | ⭐⭐⭐⭐⭐ (필수) |
| **`awk`** | **A**ho, **W**einberger, **K**ernighan | 구분자(기본: 공백) 기준으로 행을 열(`$1`, `$7` 등) 단위로 분해·추출 | ⭐⭐⭐⭐⭐ (필수) |

---

## 2. 직접 따라 해본 실습 명령어

### 0) 전일 복습 & 예약 종료
```bash
# 1. 절전 상태 확인 및 제어 복습 (0: 절전 활성 / 1: 절전 비활성)
pmset -g | grep SleepDisabled
sudo pmset -a disablesleep 1
sudo pmset -a disablesleep 0

# 2. 120분(2시간) 후 시스템 자동 종료 예약
sudo shutdown -h +120
```

### 1) 시스템 가동 시간 & 부팅 시점 확인
```bash
whatis uptime
uptime
uptime -p
uptime -s
date
```

### 2) 서버 타임존 설정 및 동기화 (KST)
```bash
# 도움말 및 현재 타임존 확인
whatis date
whatis timedatectl
timedatectl

# 한국 표준시(Asia/Seoul, UTC+9)로 변경 및 검증
sudo timedatectl set-timezone Asia/Seoul
date
timedatectl
# (참고) 사용 가능한 전체 타임존 목록: timedatectl list-timezones
```

### 3) Nginx 웹서버 구축 및 웹 문서 배포
```bash
# 1. Nginx 설치 및 서비스 시작
sudo dnf install -y nginx
sudo systemctl start nginx
# (상태 확인: systemctl status nginx / 재부팅 시 자동 시작: sudo systemctl enable nginx)

# 2. 로컬 HTTP 응답 확인
curl http://localhost

# 3. 웹 루트 이동 및 원본 백업
cd /usr/share/nginx/html
sudo cp index.html index.html.bak

# 4. 인덱스 페이지 신규 작성 (서브셸을 통한 루트 권한 리다이렉션)
sudo bash -c 'echo "Hello world!" > /usr/share/nginx/html/index.html'

# 5. 변경된 응답 확인
curl http://localhost
```

### 4) 웹서버 404 접근 로그 필터링 및 파싱
```bash
# 1. 웹 서비스 구동 확인
sudo service nginx start

# 2. 존재하지 않는 경로 호출로 404 로그 인입
curl http://localhost/test
curl http://localhost/test1
curl http://localhost/test2

# 3. 전체 접근 로그 확인 (실시간 추적: sudo tail -f /var/log/nginx/access.log)
sudo cat /var/log/nginx/access.log

# 4. 404 상태 코드 행만 필터링한 뒤 7번째 컬럼(요청 URI)만 추출
sudo grep ' 404 ' /var/log/nginx/access.log | awk '{print $7}'
```

---

## 3. 핵심 인사이트 & 트러블슈팅 기록

### 💡 `sudo echo ... > file` 리다이렉션 권한 문제
* **상황**: `sudo echo "Hello world!" > /usr/share/nginx/html/index.html` 처럼 실행하면 `Permission denied` 에러가 발생함.
* **원인**: `sudo`는 `echo` 명령어에만 적용되고, `>` 리다이렉션 처리는 관리자 권한이 아닌 일반 사용자 셸에서 수행되기 때문.
* **해결**: `sudo bash -c 'echo "Hello world!" > /usr/share/nginx/html/index.html'` 처럼 **서브셸(`bash -c`)** 전체를 `sudo`로 실행해 쓰기 권한까지 루트로 승격시켜 해결!

### 💡 Windows(NAS) 환경 Git 연동 트러블슈팅 기록
1. **네트워크 드라이브(`N:\`) 소유권 차단 (`dubious ownership`)**
   * **에러**: `fatal: detected dubious ownership in repository at '//youpark/...'`
   * **해결**: `git config --global --add safe.directory '%(prefix)///youpark/homes/youpark/Antigravity/01_Projects/PJT_CLI'` 로 예외 등록.
2. **Git 사용자 정보 미등록 (`Author identity unknown`)**
   * **원인**: NAS 폴더는 같아도 `git config --global` 설정은 각 PC 로컬에 저장되므로 Windows에서 최초 1회 등록 필요.
   * **해결**: `git config --global user.name "monmi333"` 및 `user.email` 등록.
3. **기존 원격 저장소와 이력 불일치 (`rejected - non-fast-forward`)**
   * **원인**: GitHub에 이미 Day 1 커밋이 있는데 로컬에서 `git init`으로 새로 시작해 커밋 이력이 달라짐.
   * **해결**: 로컬의 미추적(`U`) 중복 파일(`day01_pmset_ls_grep.md`) 정리 후 `git pull origin main --allow-unrelated-histories`로 이력을 합치고 `git push -u origin main` 실행.

### 💡 CLI 생산성 & 로그 처리 3대 도구
* **`Tab` 자동완성**: 긴 경로(`/usr/share/nginx/html`) 입력 시 `Tab` 키로 오타 방지. 후보가 여러 개일 때는 `Tab`을 연속 2회 입력해 전체 목록 확인.
* **파이프 (`|`)**: 앞 명령어의 표준 출력(`stdout`)을 임시 파일 없이 뒤 명령어의 표준 입력(`stdin`)으로 바로 전달.
* **`grep`**: 대용량 로그에서 조건에 맞는 **행(line)**만 고속 필터링.
* **`awk`**: 공백/구분자 기준으로 행을 **열(field)** 단위로 분해해 `$7` 같은 원하는 컬럼만 추출.
