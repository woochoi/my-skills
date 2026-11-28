---
name: search-tools
description: >-
  Use when searching code or files from the shell — finding text patterns,
  locating files by name/extension, matching code structures (classes,
  methods, annotations), or doing structural rewrites (codemod, 일괄 치환,
  console.log 정리 등). grep/find/sed 명령을 쓰려 할 때, 리팩토링 대상이나
  Spring/Java 구조(@Service, @Transactional 등)를 찾을 때 트리거.
---

# 검색 도구 (Search Tools)

## Overview
셸에서 검색할 때 `grep`/`find` 대신 고성능 도구를 쓴다.
- 텍스트 → **rg** (ripgrep)
- 파일 → **fd**
- 코드 구조(클래스/메서드/어노테이션) → **ast-grep** ← 내장 도구에 없는 핵심
- 대화형 선택 → **fzf**

내장 검색: Claude Code 2.1.117+(2026-04) native(macOS/Linux) 빌드는 `Grep`/`Glob` 도구를
없애고 내장 `ugrep`+`bfs`를 Bash로 호출한다. 단순 검색은 그걸로 충분하고, 구조 검색·치환·
고급 옵션이 필요할 때 이 스킬의 도구를 직접 쓴다.

## 먼저 읽기 — 도구가 아니라 함정에서 깨진다
유능한 에이전트는 이미 `rg`/`fd`/`ast-grep`을 알아서 쓴다. 그래서 이 스킬의 실질 가치는
"grep 대신 rg"가 아니라 **아래 함정을 피하는 것**이다(실측으로 시간·정확도가 갈린 지점):
- **멀티라인에 `\s` 쓰지 마라** — `\s*\n\s*`는 앞뒤가 겹쳐 큰 트리에서 백트래킹으로 수 초+100MB.
  `[ \t]`로 쓰고 줄바꿈은 `\n` 하나가 전담. 그리고 `-t`/경로로 범위부터 좁혀라.
- **`--no-ignore`·`--hidden`를 습관적으로 붙이지 마라** — 멀티 GB·서브모듈 리포에서 `.git`까지
  스캔해 **사실상 멈춘다**(스톨). 정말 필요할 때만.
- **ast-grep 인자는 `$A`(단일)가 아니라 `$$$ARGS`(전체)** — 다중 인자 누락의 주범.
- **정확도는 "정의"에서 갈린다** — 필드 주입처럼 패턴 정의가 모호하면, 한 가지 패턴만 믿지 말고
  교차검증(예: 광역 매칭 − 메서드(`(` 포함) = 필드)으로 과소·과대 집계를 잡아라.
  **단, 단순 카운트는 과도분석 금지** — "몇 개냐"류는 `rg -c`면 끝이다. 정의 차이(예: 377 vs 419)에
  매달리지 말고, 어떤 기준으로 셌는지만 한 줄로 밝혀라(아래 함정).

자세한 내용·재현 수치는 아래 **⚠️ 자주 틀리는 함정** 절에 있다.

## 언제 사용하나
- `grep`/`find` 를 쓰려는 모든 순간
- 리팩토링 대상 탐색(@Deprecated, 필드 인젝션 등)
- 어노테이션/메서드 시그니처/클래스 구조 검색
- 파일명·확장자로 파일 위치 찾기

## Quick Reference
탐색 시작(파일 목록 파악)부터 `fd` 를 쓴다 — `find -type f` 대신 `fd -t f`.

| 작업 | 도구 | 예시 |
|------|------|------|
| 파일 목록(탐색 시작) | fd | `fd -t f` (= `find -type f` 대체) |
| 텍스트/문자열 검색 | rg | `rg "memberRepository" --type java` |
| 컨텍스트 포함 검색 | rg | `rg "Exception" -C 5 --type java` |
| 파일명만 출력 | rg | `rg -l "pattern"` |
| 멀티라인 패턴 | rg -U | `rg -U -t java '@Autowired[ \t]*\n[ \t]*private' -n` (타입필터+`[ \t]` 권장 — 아래 함정) |
| 클래스/메서드 구조 | ast-grep | `ast-grep -p 'class $NAME' -l java` |
| 어노테이션 | ast-grep | `ast-grep -p '@Transactional' -l java` |
| 코드 치환 | ast-grep | `ast-grep -p 'console.log($$$ARGS)' -r 'logger.debug($$$ARGS)' -l ts -U` |
| 파일 위치 | fd | `fd "application.yml"` / `fd -e java` |
| 필터(비대화형) | fzf | `rg --files \| fzf --filter "config"` |

## 도구 선택 원칙 (why 포함)
- `grep` 대신 **rg**: .gitignore 자동 존중, 수~수십 배 빠름, `--type`/멀티라인 지원.
- `find` 대신 **fd**: 같은 이유 + 직관적 문법. (단, 둘 다 **숨김 디렉토리 기본 제외** — 아래 함정 참조)
- `sed -i`/정규식 치환 대신 **ast-grep**: 문자열·주석 오매칭 없이 AST 단위로 안전하게 치환.
- 파일 검색이 아닌 파이프 필터링(`ps aux | grep x` 등)은 grep 그대로 써도 무방하다.

## ⚠️ 자주 틀리는 함정
- **ast-grep `$A` 는 단일 노드만 매칭** — `console.log("user:", user)` 같은 다중 인자는 누락.
  인자 전체는 `$$$ARGS` 를 쓴다.
- **멀티라인 어노테이션은 범위부터 좁히고 `\s` 대신 `[ \t]`**: `@Autowired private $T $F;`(한 줄) 패턴은
  어노테이션이 **다른 줄**이면 ast-grep로 못 잡는다. 필드 주입은
  `rg -U -t java '@Autowired[ \t]*\n[ \t]*private'` 로 검색한다. 두 가지가 중요하다 —
  ① **`\s` 금지**: `\s`는 개행을 포함하므로 `\s*\n\s*`의 앞뒤가 서로 겹쳐 모호해진다. 큰 트리에서
     백트래킹으로 느려지고 무관 파일까지 스캔한다(실측: 4.5GB에서 무필터 `\s`판 4.7s/104MB vs
     `[ \t]`+`-t java`판 0.98s/16MB). 줄바꿈은 패턴의 `\n` 하나가 전담하게 하라.
  ② **`-t`/경로로 범위 한정**: 광역 멀티라인을 전체 트리에 돌리기 전에 `fd`/`--type`으로 대상을
     먼저 좁힌다. 같은 줄 형태(`@Autowired private`)가 있는지도 교차 확인.
- **rg/fd 는 숨김 경로 기본 제외** — `.github/` 등 포함하려면 `rg --hidden` / `fd -H`.
- **`--no-ignore`·`--hidden` 남용은 대규모 리포에서 스톨**: rg가 빠른 이유는 기본적으로 `.gitignore`와
  `.git/`를 건너뛰기 때문이다. 정말 무시된/숨김 파일이 필요할 때만 붙인다. 멀티 GB·서브모듈 리포에서
  무심코 `--no-ignore --hidden`을 붙이면 `.git/` 객체(수 GB)까지 스캔해 **사실상 멈춘다**(실측: 4.5GB
  멀티-서브모듈에서 60초+ 미완료). "혹시 빠질까 봐" 방어적으로 붙이지 말고, 누락이 의심되면 기본
  검색 결과를 `-l`(파일 수)로만 빠르게 교차검증하라.
- **rg 는 무매칭 시 exit code 1** — `&&` 체인·스크립트에서 실패로 오인하지 말 것.
- **fzf 대화형은 에이전트(비TTY) 셸에서 hang** — 에이전트는 `--filter`(비대화) 만 사용.
  대화형(`--preview` 등)은 사용자 터미널 전용.
- **대량 매칭 출력 제한**: 컨텍스트 절약을 위해 `rg -m 5`(파일당), `--max-columns 200`, `-c`(개수만), `| head` 활용.
- **단순 카운트에 ast-grep 과도분석 금지**: "@Transactional 몇 개냐" 같은 집계는 `rg -c`/`rg -l | wc -l`로
  충분하다. ast-grep AST 정밀화(주석·import 제외, `@X` vs `@X(...)` 변형 구분)는 **그 구분이 답을 바꿀
  때만** 한다. raw 라인 수와 "실제 어노테이션 노드" 수가 몇 개 차이(예: 419 vs 377) 난다고 끝없이
  조정하지 말고, **어느 기준으로 셌는지(raw / import 제외 / AST 노드)를 한 줄로 명시**하면 그게 답이다.
- **치환 후 검증**: `ast-grep -U` 는 치환만 한다 — 새 심볼(예: `logger`)의 import 추가는 별도 작업.
  치환 후 `rg` 로 잔여 0건 확인 + import/컴파일 확인까지가 한 세트.
- **명령이 권한 거부되면**: 같은 명령 반복 대신 내장 Read/Edit 도구나 허용된 rg 형태로 우회한다.

## 상세 참고 (필요할 때만 읽기)
도구별 옵션·예제는 아래 파일을 참조한다.

| 파일 | 읽을 때 |
|------|---------|
| `references/ripgrep.md` | rg 옵션(정규식, 멀티라인 -U, 출력 제어, 치환 미리보기) 상세 |
| `references/ast-grep.md` | ast-grep 패턴 문법, 자동 치환(-U), 어노테이션 함정, --debug-query |
| `references/fd.md` | fd 필터(--changed-within, -t, -H/-I), 찾은 파일에 명령 실행(-x/-X) |
| `references/fzf.md` | fzf 대화형/비대화(--filter) 조합, git·프로세스 연동 |
| `references/recipes.md` | 도구 조합 시나리오 + 자연어 요청별 대화 예시 |
| `references/install.md` | 설치 방법(OS별) 및 설치 확인 스크립트 |
| `references/related-tools.md` | 이 4개 외 트렌드/대안 도구(ugrep·comby·semgrep·Serena·probe 등) + 3계층 모델 |
