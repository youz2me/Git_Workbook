# Week 1 - Git 기초 정리

## Git이란?
코드의 변경 이력을 추적하고 관리하는 버전 관리 시스템. 협업할 때 필수!

### 왜 쓰는가?
- 파일 변경 이력을 시간순으로 기록 → 언제든 과거로 돌아갈 수 있음
- 여러 명이 동시에 작업 가능 (충돌 관리)
- GitHub 같은 원격 저장소로 코드 공유

---

## Git의 3가지 영역

### 1. Working Directory
내가 실제로 작업하는 폴더. 파일을 수정하면 여기에 변경사항이 생김.

### 2. Staging Area
커밋할 파일을 선택적으로 올려두는 임시 공간. `git add`로 파일을 여기에 추가함.

### 3. Repository (Local)
커밋된 변경사항이 저장되는 곳. `git commit`으로 기록을 남김.

---

## 기본 명령어

```bash
# 초기 설정
git init                    # Git 저장소 초기화
git clone <url>             # 원격 저장소 복제

# 파일 추적
git status                  # 현재 상태 확인
git add <파일명>            # 스테이징 영역에 추가
git add .                   # 모든 변경사항 추가

# 커밋
git commit -m "메시지"      # 커밋 생성

# 원격 저장소
git push                    # 원격 저장소에 업로드
git pull                    # 원격 저장소에서 다운로드

# 로그 확인
git log                     # 커밋 기록 보기
git log --oneline           # 한 줄로 간단히 보기
```

---

## Branch (브랜치)

### 브랜치란?
독립적인 작업 공간. 메인 코드를 건드리지 않고 새로운 기능을 개발할 수 있음.

### 브랜치 명령어
```bash
git branch                  # 브랜치 목록 보기
git branch <이름>           # 새 브랜치 생성
git checkout <이름>         # 브랜치 이동
git checkout -b <이름>      # 생성 + 이동
git switch -c <이름>        # 생성 + 이동 (최신 방법)

# 병합
git merge <브랜치명>        # 현재 브랜치에 다른 브랜치 병합
```

---

## .gitignore

특정 파일을 Git 추적에서 제외하고 싶을 때 사용.

**사용법:**
1. 프로젝트 루트에 `.gitignore` 파일 생성
2. 제외할 파일/폴더 작성

**예시:**
```
# 특정 파일
secret.txt

# 특정 폴더
node_modules/
__pycache__/

# 확장자로 제외
*.log
*.env
```

---

## HEAD란?
현재 브랜치의 최신 커밋을 가리키는 포인터. "지금 내가 어디 있는지" 알려주는 표시.

---

## GitHub 협업 플로우

### Issue
- 작업할 내용, 버그, 기능 요청 등을 기록
- Assignees, Labels로 관리

### Pull Request (PR)
- 내 작업(브랜치)을 main 브랜치에 합치고 싶을 때 요청
- 코드 리뷰 받고 → 승인되면 → Merge

**기본 플로우:**
1. Issue 생성
2. 브랜치 생성해서 작업
3. 커밋 & 푸시
4. PR 올림
5. 리뷰 & 머지

---

## 정리
Git = 코드 타임머신 + 협업 도구  
GitHub = Git을 웹에서 쉽게 쓸 수 있게 해주는 플랫폼