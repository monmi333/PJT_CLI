# ⌨️ PJT_CLI — 하루 1개 실무 CLI 명령어 학습 & 포트폴리오

> **목표**: 매일 1개씩 실무에서 자주 쓰는 macOS / Linux CLI 명령어를 직접 실행하며 익히고, 원리(풀네임·옵션·파이프)를 기록해 나가는 **1일 1실습 학습 저장소**입니다.

---

## 📅 누적 학습 기록표

| 일차 | 날짜 | 주제 / 핵심 명령어 | 실사용빈도 | 학습 노트 |
| :---: | :---: | :--- | :---: | :--- |
| **Day 1** | 2026-12-02 | `pmset`, `ls`, `grep`, `sudo`, `\|` | ⭐⭐⭐⭐⭐ | [day01_pmset_ls_grep.md](./days/day01_pmset_ls_grep.md) |
| **Day 2** | 2026-12-03 | `uptime`, `timedatectl`, `nginx`, `curl`, `awk` | ⭐⭐⭐⭐⭐ | [day02_system_nginx_log.md](./days/day02_system_nginx_log.md) |

---

## 🚀 GitHub 포트폴리오 업로드 & 매일 기록하는 방법 (초간단 가이드)

### 1. 최초 1회: 내 GitHub 저장소와 연결하기
1. [GitHub](https://github.com) 로그인 ➔ 우측 상단 **`+` ➔ `New repository`** 클릭
2. Repository name에 **`PJT_CLI`** 입력 후 **`Create repository`** 클릭
3. 화면에 나오는 주소(`https://github.com/본인아이디/PJT_CLI.git`)를 복사해 터미널에서 실행:
   ```bash
   cd ~/Antigravity/01_Projects/PJT_CLI
   git branch -M main
   git remote add origin https://github.com/본인아이디/PJT_CLI.git
   git push -u origin main
   ```

### 2. 매일 1개 공부한 뒤 올리는 3줄 루틴 (복붙용)
```bash
cd ~/Antigravity/01_Projects/PJT_CLI
git add .
git commit -m "docs: Day 2 CLI 학습 기록 추가"
git push
```
