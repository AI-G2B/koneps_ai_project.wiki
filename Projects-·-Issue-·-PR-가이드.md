<html><head></head><body><h1> GitHub Projects · Issue · PR 사용 가이드</h1>
<hr>
<h2>1. GitHub Projects (Kanban 보드) 생성 방법</h2>
<h3>보드 생성 순서</h3>
<ol>
<li>저장소 상단 탭 <strong>Projects</strong> 클릭</li>
<li><strong>New project</strong> → <strong>Board</strong> 템플릿 선택</li>
<li>프로젝트명 입력: <code>최강제곱 - 나라장터 AI</code></li>
<li>아래 컬럼 구성으로 설정:</li>
</ol>

컬럼 | 설명
-- | --
📋 Todo | 작업 예정 이슈
🔄 In Progress | 현재 진행 중인 이슈
👀 In Review | PR 리뷰 대기 중
✅ Done | 완료된 이슈


<ol start="5">
<li><strong>Settings → Workflows</strong>에서 아래 자동화 설정:
<ul>
<li>Issue가 열리면 → <code>Todo</code>로 자동 이동</li>
<li>PR이 열리면 → <code>In Review</code>로 자동 이동</li>
<li>Issue/PR이 닫히면 → <code>Done</code>으로 자동 이동</li>
</ul>
</li>
</ol>
<hr>
<h2>2. Issue 생성 절차</h2>
<h3>Issue 작성 규칙</h3>
<ol>
<li>저장소 상단 <strong>Issues</strong> 탭 → <strong>New issue</strong> 클릭</li>
<li>템플릿 선택:
<ul>
<li>✨ <strong>Feature request</strong>: 새 기능 개발</li>
<li>🐛 <strong>Bug report</strong>: 버그 수정</li>
</ul>
</li>
</ol>
<h3>Feature 이슈 작성 예시</h3>
<pre><code class="language-markdown">## 개요
notices 테이블에 ISP/ISMP 여부를 구분하는 컬럼을 추가한다.

## 구현 항목
- [ ] is_isp_ismp BOOLEAN 컬럼 추가 (DDL 수정)
- [ ] CRUD 함수 반영
- [ ] 관련 API 엔드포인트 수정

## 완료 조건
- is_isp_ismp 값이 DB에 정상 저장됨
- 필터 조회 시 정확히 동작함
</code></pre>
<h3>Bug 이슈 작성 예시</h3>
<pre><code class="language-markdown">## 재현 방법
1. 입찰 마감일이 없는 공고 수집 시
2. 파싱 단계에서 NullPointerError 발생

## 예상 동작
마감일 없을 경우 NULL 저장

## 실제 동작
500 에러 반환

## 환경
- Python 3.11, FastAPI 0.110
</code></pre>
<h3>Assignee 지정</h3>
<ul>
<li>이슈 생성 후 오른쪽 <strong>Assignees</strong>에서 담당자 지정</li>
<li>본인이 작업할 이슈는 <strong>반드시 본인을 Assignee로 지정</strong></li>
</ul>
<h3>Sub-issue 활용</h3>
<p>큰 기능은 상위 이슈 아래 Sub-issue로 분리합니다:</p>
<pre><code>#10 [기능] AI 분석 파이프라인 구현
  ├── #11 Claude API 프롬프트 설계
  ├── #12 15대 항목 추출 로직 구현
  └── #13 분석 결과 DB 캐싱
</code></pre>
<h3>Issue Close 방법</h3>
<ul>
<li><strong>PR Merge 시 자동 Close</strong>: PR 본문에 <code>closes #이슈번호</code> 작성</li>
<li><strong>직접 Close</strong>: 작업이 더 이상 필요 없을 때 수동으로 Close 후 사유 코멘트 작성</li>
</ul>
<blockquote>
<p>⚠️ 이슈 해결 완료 시 반드시 Close합니다. 방치 금지!</p>
</blockquote>
<hr>
<h2>3. Issue 연동 기능</h2>
<h3>Projects 진행 상태 연결</h3>
<p>이슈 생성 후 오른쪽 <strong>Projects</strong> 항목에서 <code>최강제곱 - 나라장터 AI</code> 프로젝트에 연결합니다.<br>
작업 시작 시 칸반 상태를 <strong>Todo → In Progress</strong>로 직접 이동합니다.</p>
<h3>Issue에서 브랜치 생성 (권장)</h3>
<p>이슈 상세 페이지 오른쪽 <strong>Development</strong> → <strong>Create a branch</strong> 클릭</p>
<ul>
<li>브랜치명이 자동 생성되면 컨벤션에 맞게 수정합니다</li>
<li>형식: <code>feature/이슈번호-작업내용</code> (예: <code>feature/12-claude-api-integration</code>)</li>
</ul>
<blockquote>
<p>이 방법으로 브랜치를 만들면 이슈와 브랜치가 자동으로 연결됩니다.</p>
</blockquote>
<hr>
<h2>4. Pull Request 생성 절차</h2>
<h3>전체 흐름</h3>
<pre><code>① Issue 생성 및 Assignee 지정
        ↓
② Issue에서 브랜치 생성
        ↓
③ 로컬에서 작업 후 커밋 &amp; Push
        ↓
④ GitHub에서 PR 생성 (PR 템플릿 작성)
        ↓
⑤ 리뷰어 지정 → 코드 리뷰
        ↓
⑥ Approve 받은 후 Merge (develop 기준 1명, main 기준 2명)
        ↓
⑦ 브랜치 삭제 (반드시!)
        ↓
⑧ Issue 자동 Close 확인
</code></pre>
<h3>PR 생성 시 주의사항</h3>
<ul>
<li><strong>PR 제목</strong>: <code>[타입] 작업 내용 요약 (#이슈번호)</code><br>
예: <code>[Feat] Claude API 15대 항목 추출 구현 (#12)</code></li>
<li><strong>base 브랜치</strong>: 반드시 <code>develop</code>으로 설정 (main 직접 PR 금지)</li>
<li><strong>Reviewers</strong>: 팀원 전원 지정 권장</li>
<li><strong>PR 본문</strong>: 아래 템플릿 반드시 작성</li>
</ul>
<h3>PR 템플릿</h3>
<blockquote>
<p>📁 이 내용은 저장소의 <code>.github/PULL_REQUEST_TEMPLATE.md</code> 파일에 저장되어 있습니다.<br>
PR 생성 시 자동으로 아래 양식이 채워지므로 별도로 복사할 필요 없습니다.</p>
</blockquote>
<pre><code class="language-markdown">## 📌 관련 이슈
closes #이슈번호

## 🔧 작업 내용
- [ ] 구현 항목 1
- [ ] 구현 항목 2

## ✅ 체크리스트
- [ ] 코드 컨벤션을 준수했습니다
- [ ] 셀프 리뷰를 완료했습니다
- [ ] 관련 README/주석을 업데이트했습니다

## 📷 스크린샷 (선택)
</code></pre>
<h3>Merge 후 반드시 브랜치 삭제</h3>
<p>PR Merge 완료 후 GitHub에서 <strong>Delete branch</strong> 버튼을 눌러 작업 브랜치를 삭제합니다.<br>
로컬에서도 정리합니다:</p>
<pre><code class="language-bash">git checkout develop
git pull origin develop
git branch -d feature/12-claude-api-integration
</code></pre></body></html>