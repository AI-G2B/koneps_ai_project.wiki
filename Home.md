<html><head></head><body><h1>AI 기반 나라장터 입찰 분석 플랫폼 - 팀 협업 가이드</h1>
<blockquote>
<p>팀 <strong>최강제곱</strong> | 협력기업 <strong>㈜넥스트아이앤아이</strong> | 중간발표 <strong>2026년 5월 초</strong></p>
</blockquote>
<hr>
<h2>Wiki 목차</h2>

문서 | 설명
-- | --
Home | 팀 협업 가이드 및 프로젝트 컨벤션 ← 현재 페이지
GitHub-Projects-and-Issue-PR-Guide | Projects · Issue · PR 사용 가이드
Branch-Commit-PR-Convention | 브랜치 전략 · 커밋 메시지 · PR 작성
AI-Common-Prompt | AI 도구 공통 프롬프트 (팀 컨벤션 기반)

</body></html># AI 기반 나라장터 입찰 분석 플랫폼 - 팀 협업 가이드

> 팀 **최강제곱** | 협력기업 **㈜넥스트아이앤아이** | 중간발표 **2026년 5월 초**

---

## Wiki 목차

| 문서 | 설명 |
|------|------|
| [[Home](https://github.com/AI-G2B/koneps_ai_project/wiki)] | 팀 협업 가이드 및 프로젝트 컨벤션 ← 현재 페이지 |
| [[GitHub-Projects-and-Issue-PR-Guide](https://github.com/AI-G2B/koneps_ai_project/wiki/Projects-%C2%B7-Issue-%C2%B7-PR-%EA%B0%80%EC%9D%B4%EB%93%9C)]| Projects · Issue · PR 사용 가이드 |
| [[Branch-Commit-PR-Convention](https://github.com/AI-G2B/koneps_ai_project/wiki/Git%E2%80%90flow-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EA%B5%AC%EC%A1%B0)] | 브랜치 전략 · 커밋 메시지 · PR 작성 |
| [[AI-Common-Prompt](https://github.com/AI-G2B/koneps_ai_project/wiki/AI-%EA%B3%B5%ED%86%B5-%ED%94%84%EB%A1%AC%ED%94%84%ED%8A%B8-(%ED%8C%80-%EC%BB%A8%EB%B2%A4%EC%85%98-%EA%B8%B0%EB%B0%98))] | AI 도구 공통 프롬프트 (팀 컨벤션 기반) |

---

## 코드 리뷰 및 브랜치 관리 원칙

### 전원 코드 기여 원칙
- 모든 팀원은 **직접 `main` / `develop`에 push하지 않습니다**
- 모든 코드 기여는 **PR(Pull Request)을 통해서만** 이루어집니다
- 각자 맡은 기능은 이슈 생성 → 브랜치 생성 → PR 순서로 진행합니다

### 브랜치 전략 준수
- `main` : 최종 배포 버전만 유지
- `develop` : 팀원 간 통합 개발 브랜치
- `feature/*`, `fix/*` 등 : 개인 작업 브랜치

> 자세한 브랜치 네이밍 규칙은 → [[Branch-Commit-PR-Convention](https://github.com/AI-G2B/koneps_ai_project/wiki/Git%E2%80%90flow-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EA%B5%AC%EC%A1%B0)]

### PR 기반 개발 원칙
- **최소 하루 1회** PR을 작성하는 것을 목표로 합니다
- PR 작성 시 반드시 **PR 템플릿**에 맞춰 작성합니다
- PR은 작업 완료 후 **당일 내** 생성합니다

### 상호 승인 제도
| 브랜치 | 필수 Approve 수 | 비고 |
|--------|----------------|------|
| `main` | **2명** | force push 금지 |
| `develop` | **1명** | force push 금지 |

- Approve 없이 Merge는 **절대 금지**
- 새 커밋이 push되면 기존 승인은 자동 해제됩니다 (Dismiss stale reviews)
- 리뷰 요청 후 **24시간 내** 응답을 권고합니다

---

## 커밋 및 문서화 규칙

### 커밋 메시지 컨벤션
커밋 메시지는 아래 형식을 **반드시** 준수합니다:

```
태그: 작업 내용 요약 (#이슈번호)
```

예시:
```
Feat: notices 테이블 is_isp_ismp 컬럼 추가 (#12)
Fix: 입찰 마감일 파싱 오류 수정 (#15)
Docs: README 로컬 실행 방법 업데이트 (#3)
```

> 전체 태그 종류 → [[Branch-Commit-PR-Convention](https://github.com/AI-G2B/koneps_ai_project/wiki/Git%E2%80%90flow-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EA%B5%AC%EC%A1%B0)]

### 코드 주석 활용
- **복잡한 로직**이나 **AI 프롬프트 구조**에는 반드시 주석을 작성합니다
- Claude API 호출부, DB 쿼리 최적화 부분은 특히 주석 필수입니다
- 주석은 **한국어**로 작성합니다

```python
# 동일 공고 재분석 방지: DB에 캐시된 결과가 있으면 Claude API 호출 생략
cached = crud.get_analysis_result(db, notice_id=notice.id)
if cached:
    return cached
```

### README 최신화
- 프로젝트 구조 변경, 새로운 환경변수 추가 시 **당일 README 업데이트**
- `requirements.txt` 패키지 추가/삭제 시 반드시 반영

---

## 📅 일일 스크럼 및 진행 관리

### 일일 업무 계획
매일 작업 시작 전 아래 항목을 팀 채널에 공유합니다:

```
📌 오늘 할 일
- [ ] 작업 내용 1 (#이슈번호)
- [ ] 작업 내용 2 (#이슈번호)

🚧 어제 완료한 일
- 작업 내용

⚠️ 블로킹 이슈
- 없음 / 내용
```

### 진행 상황 회고
- 주요 기능 완료 시 GitHub Projects 칸반 상태 즉시 업데이트
- 블로킹 이슈 발생 시 해당 Issue에 코멘트 남기고 팀원에게 공유

---

## 🛠️ 기술 스택 (Tech Stack)

| 분류 | 기술 |
|------|------|
| **백엔드** | Python 3.11+, FastAPI |
| **DB** | PostgreSQL 15+, pgvector |
| **AI** | Claude API (초기) → 로컬 sLLM (추후) |
| **문서 파싱** | pdfplumber, HWP → Word → PDF 변환 |
| **프론트엔드** | React, Tailwind CSS |
| **API 수집** | 나라장터 Open API, 웹 크롤링 |
| **버전 관리** | Git, GitHub |

---

## 👥 팀 구성

| 이름 | 역할 |
|------|------|
| 강주현 | DB 설계 · React 프론트엔드 |
| 강현묵 | AI 분석 (Claude API 연동) |
| 최서원 | 나라장터 API 수집 · FastAPI 백엔드 |