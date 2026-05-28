# 🤖 김비서 프로젝트 온보딩 가이드

프로젝트 설정부터 GitHub 배포까지의 전체 과정을 정리한 문서입니다. 다음에 동일한 방식으로 진행할 때 이 가이드를 참고하세요.

---

## 📋 프로젝트 개요

**프로젝트명:** AgentKim (김비서 - 스마트 업무 관리 시스템)  
**저장소:** https://github.com/ckrud1205-art/AgentKim  
**기능:** 업무 관리, 일정 관리, 매출 분석, 프로젝트 진행 추적

### 폴더 구조
```
워크숍-실습/
├── index.html                 # 메인 페이지
├── dashboard.html             # 업무 대시보드
├── meeting-result.html        # 회의록
├── chart.html                 # 매출 현황
├── report.html                # 사이트 분석
├── diagram.html               # 업무 프로세스 (5단계)
├── diagram.svg                # 프로세스 다이어그램 SVG
├── .env.local                 # 환경설정 (토큰 저장)
├── .gitignore                 # Git 무시 파일 설정
├── kim비서-데이터/            # 데이터 폴더
│   ├── 업무목록.csv           # 업무 목록 및 상태
│   ├── 주간일정.txt           # 주간 일정
│   ├── 매출데이터.csv         # 매출 데이터
│   ├── 프로젝트현황.csv       # 프로젝트 진행 현황
│   └── 회의록.txt             # 회의 기록
├── .claude/
│   ├── launch.json            # 서버 설정
│   ├── skills/
│   │   └── 김비서.md          # /김비서 슬래시 명령어
│   └── settings.local.json    # Claude Code 설정
└── 정리해줘/                  # 기타 파일 폴더
```

---

## 🎨 웹사이트 디자인 개선

### 1. 색상 및 투명도 최적화

**변경사항:**
- **카드/콘텐츠 배경 투명도:** `rgba(255, 255, 255, 0.1)` → `0.18`
  - 텍스트 가독성 향상
  - 적용 파일: 모든 HTML 페이지의 `.card`, `.content` 클래스

- **테마 토글 버튼:**
  - 배경 투명도: `0.1` → `0.2`
  - 폰트 크기: `18px` → `20px`
  - 그림자: `rgba(31, 38, 135, 0.1)` → `0.15`

- **네비게이션 메뉴:**
  - `.nav-menu` 배경: `0.08` → `0.15`
  - `.nav-item` 테두리: `0.2` → `0.35`
  - 다크모드 조정: `0.08` → `0.1`

### 2. 제목(h1) 스타일 개선

**변경사항:**
- 그래디언트 텍스트 → **흰색 단색**
- 텍스트 그림자 추가: `0 4px 15px rgba(0, 0, 0, 0.3)`
- 이모지 아이콘 분리 (별도 `<span>`)
- 이모지 폰트 크기: `48px`
- 이모지 드롭 섀도우: `drop-shadow(0 2px 4px rgba(0, 0, 0, 0.2))`

### 3. 적용 예시 (HTML 구조)

```html
<h1>
    <span class="emoji-icon">📊</span>
    <span>업무 대시보드</span>
</h1>
```

```css
.emoji-icon {
    font-size: 48px;
    filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.2));
}

h1 {
    font-size: 40px;
    font-weight: 700;
    color: white;
    text-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
}
```

---

## 📊 각 HTML 페이지 상세 가이드

### index.html (메인 페이지)
- **목적:** 프로젝트 소개 및 진입점
- **주요 요소:** 프로젝트 설명, 기능 소개, 대시보드 링크
- **데이터:** 정적 콘텐츠
- **업데이트:** 필요시 프로젝트 설명 문구 변경

### dashboard.html (업무 대시보드)
- **목적:** 업무 현황 한눈에 보기
- **섹션:**
  1. **할 일 목록** - 업무목록.csv 기반
  2. **이번 주 일정** - 주간일정.txt 기반
  3. **프로젝트 진행률** - 프로젝트현황.csv 기반
  4. **매출 요약** - 매출데이터.csv 기반

**업데이트 방법:**
```html
<!-- 업무 항목 추가 -->
<div class="todo-item high">
    <input type="checkbox">
    <div class="todo-content">
        <div class="todo-text">업무명</div>
        <div class="todo-meta">마감: YYYY-MM-DD | 상태: 진행중</div>
    </div>
</div>

<!-- 프로젝트 진행률 업데이트 -->
<div class="project-name">
    <span>프로젝트명</span>
    <span>XX%</span>
</div>
<div class="progress-bar">
    <div class="progress-fill" style="width: XX%;"></div>
</div>
```

### meeting-result.html (회의록)
- **목적:** 회의 내용 기록 및 조회
- **데이터 소스:** 회의록.txt

### chart.html (매출 현황)
- **목적:** 매출 데이터 시각화
- **데이터 소스:** 매출데이터.csv
- **차트 유형:** 매출액, 제품별, 지역별 분석

### report.html (사이트 분석)
- **목적:** 웹사이트 성과 분석 리포트

### diagram.html (업무 프로세스)
- **목적:** 5단계 프로젝트 진행 프로세스 시각화
- **5단계:**
  1. 🟥 기획 (Planning)
  2. 🟧 제작 (Development)
  3. 🟨 검토 (Review)
  4. 🟩 배포 (Deployment)
  5. 🟦 분석 (Analysis)

---

## ⚙️ /김비서 슬래시 명령어 설정

### 설정 파일 위치
`.claude/skills/김비서.md`

### 기능
`/김비서`를 입력하면 다음 작업을 자동으로 수행:

1. **데이터 수집**
   - `김비서-데이터/업무목록.csv` 읽기
   - `김비서-데이터/주간일정.txt` 읽기
   - `김비서-데이터/매출데이터.csv` 읽기
   - `김비서-데이터/프로젝트현황.csv` 읽기

2. **대시보드 업데이트**
   - dashboard.html 최신 데이터 반영
   - 프로젝트 진행률 갱신
   - 매출 데이터 분석

3. **업무 브리핑 생성**
   ```
   🤖 오늘의 업무 브리핑 (YYYY-MM-DD)
   
   🎯 최우선 업무 (1-3개)
   - [업무명]: [마감일], 담당자: [담당자]
   
   📅 오늘의 일정
   - [시간] [일정내용]
   
   📊 프로젝트 현황
   - [프로젝트명] ([진행률]%): [상태]
   
   💰 매출 현황
   - 최근 매출 추이 및 주요 제품
   
   ⚠️ 주의사항
   - 오늘/이번주 마감 업무
   ```

### 사용 방법
1. Claude Code에서 `/김비서` 입력
2. 자동으로 데이터 분석 및 브리핑 생성
3. 대시보드 업데이트 확인

---

## 🔐 환경 변수 설정

### .env.local 파일 생성 및 관리

**위치:** 프로젝트 루트 폴더

**내용:**
```
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxx
```
(실제 토큰 값 입력)

### 토큰 입력 절차

**1단계: 바탕화면에 token.txt 생성**
```bash
# 바탕화면에 token.txt 파일 만들기
```

**2단계: 토큰 입력**
- 메모장 또는 텍스트 편집기로 `token.txt` 열기
- GitHub 토큰 값 입력 (예: `ghp_xxxxxxxxxxxxx`)

**3단계: .env.local에 저장**
```bash
# 다음 명령어 실행 (또는 Claude Code에서 "token.txt 읽어서 .env.local에 저장")
cat ~/Desktop/token.txt | xargs -I {} sed -i 's/GITHUB_TOKEN=.*/GITHUB_TOKEN={}/' .env.local
```

### 보안 주의사항
- ✅ `.env.local`은 `.gitignore`에 등록되어 GitHub에 올라가지 않음
- ✅ `token.txt`는 바탕화면의 로컬 파일로 저장
- ⚠️ 토큰이 노출되지 않도록 주의
- 🔒 .gitignore에 다음이 포함되어 있는지 확인:
  ```
  .env.local
  .env
  node_modules/
  .DS_Store
  .claude/
  ```

---

## 🚀 GitHub 배포 가이드

### 초기 배포 (첫 번째)

**1단계: Git 초기화**
```bash
cd "프로젝트 폴더"
git init
```

**2단계: .gitignore 파일 생성**
```
.env.local
.env
node_modules/
.DS_Store
.claude/
```

**3단계: Git 사용자 정보 설정**
```bash
git config --global user.name "ckrud1205-art"
git config --global user.email "ckrud1205@example.com"
```

**4단계: 파일 추가 및 커밋**
```bash
git add -A
git commit -m "첫 배포"
```

**5단계: 원격 저장소 추가**
```bash
git remote add origin https://github.com/ckrud1205-art/AgentKim.git
git branch -M main
git push -u origin main
```

### 이후 업데이트 (변경 사항 푸시)

**변경 후 배포:**
```bash
# 1. 변경 사항 확인
git status

# 2. 변경 사항 추가
git add 변경된파일.html

# 3. 커밋
git commit -m "설명할 내용"

# 4. 푸시
git push origin main
```

**커밋 메시지 컨벤션:**
- `"기능 추가: 대시보드 새로운 섹션"` - 기능 추가
- `"수정: 배경 투명도 조정"` - 버그 수정
- `"스타일: 폰트 크기 변경"` - 스타일 개선
- `"문서: README 업데이트"` - 문서 수정

---

## 📝 데이터 파일 포맷

### 업무목록.csv
```csv
업무,우선순위,상태,담당자,마감일,카테고리
업무명,높음/보통/낮음,진행중/대기/완료,담당자명,YYYY-MM-DD,카테고리
```

### 주간일정.txt
```
========================================
  YYYY년 M월 D일 ~ D일 주간 일정
========================================

■ 요일 (M/D)
- HH:MM  일정명
```

### 매출데이터.csv
```csv
날짜,제품,카테고리,수량,단가,매출액,지역
YYYY-MM-DD,제품명,카테고리,수량,단가,매출액,지역명
```

### 프로젝트현황.csv
```csv
프로젝트명,진행률,상태,담당자,시작일,마감일,예산(만원),집행(만원)
프로젝트명,XX,진행중/준비중/마무리,담당자명,YYYY-MM-DD,YYYY-MM-DD,금액,금액
```

---

## 🌐 로컬 서버 실행

### 개발 서버 시작

**Python 사용:**
```bash
cd "프로젝트 폴더"
python -m http.server 8000
```

**Node.js 사용:**
```bash
cd "프로젝트 폴더"
npx http-server
```

**브라우저 접속:**
- Python: `http://localhost:8000`
- Node.js: `http://localhost:8080`

---

## 🎯 다크모드/라이트모드 토글

모든 HTML 페이지에 다크모드/라이트모드 토글이 있습니다.

**기능:**
- 우측 상단의 🌙/☀️ 버튼 클릭
- localStorage에 선택 사항 저장 (새로고침 후에도 유지)
- 모든 페이지에서 동일한 테마 유지

**CSS 예시:**
```css
/* 라이트 모드 */
body.light-mode {
    background: linear-gradient(...);
    color: #2c3e50;
}

/* 다크 모드 */
body.dark-mode {
    background: linear-gradient(...);
    color: #e0e0e0;
}
```

---

## ✅ 체크리스트 (새 프로젝트 시작 시)

- [ ] 프로젝트 폴더 생성
- [ ] HTML 페이지 파일 생성 (index, dashboard 등)
- [ ] 데이터 폴더 및 CSV/TXT 파일 생성
- [ ] .gitignore 파일 생성
- [ ] .env.local 파일 생성 (토큰 설정)
- [ ] .claude/skills/김비서.md 생성
- [ ] Git 초기화 및 첫 커밋
- [ ] GitHub 저장소 생성
- [ ] 원격 저장소 연결 및 푸시
- [ ] 로컬 서버 테스트

---

## 🔧 자주 하는 실수 및 해결법

### 1. `.env.local`이 GitHub에 올라간 경우
```bash
# 이미 올라간 경우 (위험!)
git rm --cached .env.local
git commit -m "Remove .env.local"
git push origin main

# 토큰 즉시 갱신 권장
```

### 2. 파일 인코딩 문제 (한글 폴더명)
- UTF-8 인코딩 사용
- Git 설정: `git config --global core.quotepath false`

### 3. CRLF vs LF 경고
```bash
# Windows에서 작업할 경우 (정상)
git config --global core.autocrlf true
```

### 4. 커밋 메시지 한글 입력 안 될 때
```bash
git config --global i18n.commitEncoding utf-8
git config --global i18n.logOutputEncoding utf-8
```

---

## 📚 참고 자료

- **GitHub 가이드:** https://github.com/ckrud1205-art/AgentKim
- **Claude Code 문서:** https://claude.com/claude-code
- **HTML/CSS 참고:** MDN Web Docs

---

## 📞 빠른 참고

| 작업 | 명령어/방법 |
|------|-----------|
| 대시보드 업데이트 | `/김비서` 입력 |
| 서버 실행 | `python -m http.server 8000` |
| Git 푸시 | `git push origin main` |
| 토큰 저장 | 바탕화면 token.txt → .env.local |
| 테마 전환 | 우측 상단 🌙/☀️ 클릭 |
| 데이터 분석 | 각 CSV 파일 수정 후 /김비서 실행 |

---

**마지막 업데이트:** 2026-05-28  
**버전:** 1.0  
**작성자:** Claude Code + 사용자
