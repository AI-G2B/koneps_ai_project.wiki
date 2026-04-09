<html><head></head><body><h1> 브랜치 전략 · 커밋 메시지 · PR 작성 컨벤션</h1>
<hr>
<h2>1. 브랜치 전략 (Git-flow 기반)</h2>
<h3>주요 브랜치 구조</h3>

브랜치 | 역할 | 직접 Push | 병합 조건
-- | -- | -- | --
main | 최종 배포 버전 | ❌ 금지 | PR + 2명 Approve
develop | 팀 통합 개발 브랜치 | ❌ 금지 | PR + 1명 Approve
feature/* | 기능 개발 | ✅ 본인 작업 | develop으로 PR
fix/* | 버그 수정 | ✅ 본인 작업 | develop으로 PR
hotfix/* | 긴급 버그 수정 | ✅ 본인 작업 | main + develop으로 PR
release/* | 배포 준비 | ✅ 본인 작업 | main + develop으로 PR


<h3>커밋 메시지 규칙 상세</h3>
<ul>
<li>태그 첫 글자는 <strong>대문자</strong></li>
<li>태그와 내용 사이 <strong>콜론 + 공백</strong> (<code>: </code>)</li>
<li>내용은 <strong>현재형 동사</strong> 또는 <strong>명사형</strong>으로 작성</li>
<li>이슈번호는 <strong>마지막</strong>에 <code>(#번호)</code> 형식으로 반드시 포함</li>
<li><strong>50자 이내</strong> 요약 권고</li>
</ul>
<p>✅ 올바른 예:</p>
<pre><code>Feat: proposal_outlines 테이블 DDL 추가 (#10)
Fix: 정정 공고 중복 수집 방지 로직 수정 (#17)
Chore: .gitignore .env 항목 추가 (#2)
</code></pre>
<p>❌ 잘못된 예:</p>
<pre><code>기능 추가함               # 태그 없음, 이슈번호 없음
feat: 뭔가 고침           # 소문자, 내용 불명확
Feat 공고 수집 추가       # 콜론 없음
</code></pre>
<hr>
<h2>4. PR 및 병합 절차</h2>
<h3>전체 흐름</h3>
<pre><code>① 이슈 생성 → Assignee 지정 → Projects 연결
        ↓
② 이슈에서 브랜치 생성 (feature/이슈번호-작업내용)
        ↓
③ 로컬 체크아웃 후 작업
   git checkout feature/12-claude-api-integration
        ↓
④ 커밋 &amp; Push
   git add .
   git commit -m "Feat: Claude API 15대 항목 추출 구현 (#12)"
   git push origin feature/12-claude-api-integration
        ↓
⑤ GitHub에서 PR 생성 (base: develop)
   → PR 템플릿 작성
   → Reviewers 지정
        ↓
⑥ 코드 리뷰 → 수정 반영 → Approve
   (develop: 1명 이상 / main: 2명 이상)
        ↓
⑦ Merge (Squash and merge 권장)
        ↓
⑧ 작업 브랜치 삭제 (GitHub + 로컬)
        ↓
⑨ Issue 자동 Close 확인
</code></pre>
<h3>PR 작성 템플릿</h3>
<pre><code class="language-markdown">## 📌 관련 이슈
closes #이슈번호

## 🔧 작업 내용
- [ ] 구현 항목 1
- [ ] 구현 항목 2

## ✅ 체크리스트
- [ ] 코드 컨벤션을 준수했습니다
- [ ] 셀프 리뷰를 완료했습니다
- [ ] 복잡한 로직에 주석을 달았습니다
- [ ] README / 환경변수가 변경된 경우 업데이트했습니다

## 📷 스크린샷 (선택)
</code></pre>
<hr>
<h2>5. 실전 예시 — 기능 개발 흐름</h2>
<blockquote>
<p><strong>시나리오</strong>: Claude API를 연동하여 입찰 공고에서 15대 핵심 항목을 추출하는 기능 개발</p>
</blockquote>
<h3>Step 1. 이슈 생성</h3>
<pre><code>제목: [Feat] Claude API 15대 항목 추출 기능 구현
Assignee: 강현묵
Labels: feature, ai
Projects: 최강제곱 - 나라장터 AI → Todo
→ 이슈번호 #12 생성됨
</code></pre>
<h3>Step 2. 브랜치 생성 및 체크아웃</h3>
<pre><code class="language-bash">git checkout develop
git pull origin develop
git checkout -b feature/12-claude-api-integration
</code></pre>
<h3>Step 3. 작업 및 커밋</h3>
<pre><code class="language-bash"># 작업 완료 후
git add backend/services/analyzer.py
git commit -m "Feat: Claude API 15대 항목 추출 함수 구현 (#12)"

git add backend/db/crud.py
git commit -m "Feat: 분석 결과 캐싱 CRUD 함수 추가 (#12)"

git push origin feature/12-claude-api-integration
</code></pre>
<h3>Step 4. PR 생성</h3>
<pre><code>제목: [Feat] Claude API 15대 항목 추출 구현 (#12)
base: develop ← compare: feature/12-claude-api-integration
Reviewers: 강주현, 최서원

본문:
## 📌 관련 이슈
closes #12

## 🔧 작업 내용
- [x] Claude API 프롬프트 설계
- [x] 15대 항목 JSON 파싱 로직
- [x] 분석 결과 DB 캐싱 적용

## ✅ 체크리스트
- [x] 코드 컨벤션 준수
- [x] 셀프 리뷰 완료
- [x] 프롬프트 주석 작성
</code></pre>
<h3>Step 5. 리뷰 → Merge → 정리</h3>
<pre><code class="language-bash"># Approve 받은 후 GitHub에서 Merge
# 로컬 브랜치 정리
git checkout develop
git pull origin develop
git branch -d feature/12-claude-api-integration
</code></pre></body></html>