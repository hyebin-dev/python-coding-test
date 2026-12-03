# python-coding-test

Coding Test Hub 2.0 — 직접 작성한 코딩테스트 풀이와 학습 기록.

## 플랫폼 및 저장 경로

| 플랫폼 | 문제 파일 예시 | 시작 템플릿 |
| --- | --- | --- |
| Codetree | \`codetree/novice-low/CT_slug.py\` | \`templates/codetree_template.py\` |
| Baekjoon | \`baekjoon/bronze/BOJ_번호_문제명.py\` | \`templates/baekjoon_template.py\` |
| SWEA | \`swea/d1/SWEA_번호_문제명.py\` | \`templates/swea_template.py\` |
| Programmers | \`programmers/lv0/PG_번호_문제명.py\` | \`templates/programmers_template.py\` |
| LeetCode | \`leetcode/easy/LC_번호_문제명.py\` | \`templates/leetcode_template.py\` |

코드트리는 공식 URL slug를 소문자 하이픈 원문 그대로 사용합니다. 나머지는 플랫폼 공식 문제 번호를 사용합니다. 난이도를 모르면 unsorted(백준은 unrated)를 사용합니다. 기존 문제 파일·템플릿·notes를 보존합니다. SQL은 프로그래머스·LeetCode만 지원합니다.

## 풀이 및 자동 업로드

1. 플랫폼별 템플릿을 문제 경로로 복사하고 실제 문제 ID, 제목, 난이도, URL, 풀이 날짜를 작성합니다.
2. 작성 중에는 \`[Result]: PENDING\` 상태를 유지합니다.
3. 실제 플랫폼 채점을 통과했을 때만 첫 25줄에 아래처럼 정확한 문제 ID와 AC 표시를 넣어 저장합니다.

\`\`\`python
# [Problem ID]: PG_123456
# [Result]: AC
\`\`\`

4. 로컬 자동 업로드 프로그램이 켜져 있으면 60초 주기로 새 파일을 검사하고 마지막 수정 후 최소 10초가 지난 파일만 처리합니다. 허용 경로/확장자·메타데이터·중복 ID·민감정보 패턴·Git 상태를 확인합니다.
5. 새 문제 파일 하나만 커밋하며, 원격과 로컬 HEAD가 같은 main 브랜치일 때에만 정상 Push합니다. 이미 커밋된 파일의 수정, 수동 스테이징 파일, 설치 전에 존재한 미변경 파일은 자동 처리하지 않습니다.
6. Notion은 GitHub에 실제 올라간 파일과 메타데이터를 기준으로 요청 시 동기화합니다. 채점·소요 시간·풀이 방식 등 미확인 값은 추정하지 않습니다.

자동 업로드가 정답을 판정하는 것은 아닙니다. AC 표시는 사용자가 실제 채점 통과를 확인했다는 뜻입니다. 공개 저장소에는 본인이 작성한 코드만 올리고 개인정보·인증키·문제 전문·유료 해설을 넣지 마세요. 민감정보 패턴 검사에 모든 비밀값이 걸리는 것은 아닙니다.

## 커밋 규칙

- 신규 문제 1개 = 커밋 1개: \`solve(pg): lv1 PG_123456 [cote-auto]\`
- 수동 개선: \`refactor(pg): PG_123456 improve solution\`
- 관리: \`notes: ...\`, \`templates: ...\`, \`docs: ...\`, \`chore: ...\`

## 학습 자료

- notes/patterns.md: 재사용 패턴
- notes/mistakes.md: 실수 원인 및 방지 규칙
- notes/checklist.md: 제출 전 점검
- notes/templates-changelog.md: 템플릿 변경 기록
- templates/: 기존 템플릿과 플랫폼별 신규 템플릿

중복 기준: 플랫폼 + 언어 + 문제 ID. 동일 문제를 같은 언어로 다시 풀면 기존 기록을 갱신합니다. 기존 풀이를 수정할 때는 직접 검토 후 커밋합니다.
