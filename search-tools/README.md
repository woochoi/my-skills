# search-tools 스킬 — eval 결과 기록

> `SKILL.md`의 품질을 검증한 평가(eval) 요약. 2026-06-09 수행.
> 스킬 본체는 `SKILL.md` 참고. 이 문서는 기록용이며 스킬 동작에는 영향 없음.

## 방법

- **테스트 3종** × **2구성**(with-skill / baseline=무스킬) = 6회 실행
- 각 케이스를 정답(ground truth) 대비 자동 채점. 어서션 3개/케이스:
  결과 정확도 2개 + 도구 준수(grep/find 대신 rg/fd/ast-grep) 1개
- 채점기는 COMMANDS.md의 **실제 명령(코드블록/백틱) 첫 토큰만** 검사 (산문·경로 오탐 방지)

| 테스트 | 내용 |
|--------|------|
| eval0 | `@Autowired` 필드 주입 위치 찾기 (생성자 주입 제외) |
| eval1 | yml 설정 파일 찾고 민감정보(password/secret) 검사 |
| eval2 | `console.log` → `logger.debug` 치환 (기존 logger.debug 보존) |

## 결과 (채점기 보정 후)

| 구성 | 통과율 | 시간 | 토큰 |
|------|--------|------|------|
| With Skill | **100%** (9/9) | ~74–81s | ~19–20k |
| Baseline (무스킬) | **67%** (6/9) | ~65s | ~14k |
| Δ | **+33%p** | +9~17s | +5~6k |

케이스별 (정확도는 양쪽 모두 100% 정답):

| 테스트 | 정확도 | 도구 준수 (with / baseline) |
|--------|--------|------------------------------|
| eval0 | ✅ 3곳, 생성자주입 제외 | rg+ast-grep ✅ / grep+find ❌ |
| eval1 | ✅ 파일2·시크릿3 | fd+rg ✅ / find+grep ❌ |
| eval2 | ✅ 3치환·기존보존 | ast-grep -U ✅ / grep+Edit 3회 ❌ |

## 분석

1. **정확도는 변별력 없음.** baseline(무스킬)도 grep/find로 3문제 전부 정답.
   +33%p 차이는 전적으로 **도구 준수** 항목에서 발생 — 즉 스킬의 측정된 효과는
   *결과 정확도 향상*이 아니라 **grep/find → rg/fd/ast-grep 도구 선택 전환**.
   (eval2는 with-skill이 `ast-grep -U` 1줄, baseline은 개별 Edit 3회 → 스킬이 더 간결)
2. **비용.** (상세 단일파일 버전 기준) 스킬 로드로 케이스당 +약 5k 토큰, +9초.
   → 아래 "경량화"에서 references 분리로 해결.
3. **n=1 한계.** 토큰/시간은 케이스당 단일 샘플이라 노이즈가 큼(신뢰 신호 아님).

## 적용된 수정 1 (iter1 → iter2): ast-grep 예제 버그

- 🐛 **버그**: 스킬 예제 `ast-grep -p '@Autowired private $TYPE $NAME;'` 는
  어노테이션이 **다른 줄**이면 0건 매칭(필드가 `local_variable_declaration`로 파싱).
  iter1에서 with-skill 에이전트들이 이 패턴에 2회 실패 후 rg로 폴백하며 스텝 낭비.
- ✅ **수정**: 멀티라인 `rg -U '@Autowired\s*\n\s*private'` + 단독 `ast-grep -p '@Autowired'`로
  교체하고 주의 노트 추가 (SKILL.md 4곳 반영).
- **결과**: iter2 eval0에서 깨진 패턴 시도 **0회**, 곧장 정답 경로로 진입. 통과율 100% 유지.

## 적용된 수정 2 (iter2 → iter3): references 분리 (경량화)

- **동기**: 분석 2번의 토큰 오버헤드. SKILL.md(~1,320단어)가 트리거마다 전부 로드됨.
- ✅ **수정**: 핵심만 SKILL.md(**413단어**)에 남기고 상세는 `references/`(6개 파일, 합 ~1,377단어)로
  분리해 **필요할 때만** 로드(progressive disclosure).

### iter3 결과 (경량 with-skill vs 상세 with-skill vs baseline) — 토큰

| 테스트 | baseline | 상세(iter2) | 경량(iter3) | 경량 vs 상세 |
|--------|----------|-------------|-------------|--------------|
| eval0 | 15,688 | 20,558 | 16,278 | −21% |
| eval1 | 13,615 | 20,930 | 14,413 | −31% |
| eval2 | 13,545 | 18,652 | 13,908 | −25% |
| **평균** | **14,283** | **20,047** | **14,866** | **−26%** |

- **토큰 −26%** (20k → 14.9k). baseline 대비 오버헤드가 **+40% → +4%로 급감.**
- **정확도 100% 유지** (3과제 전부 정답).
- **점진적 공개 작동 확인**: 두 에이전트가 COMMANDS.md에 *"references/ 는 불필요하여 읽지 않음"*
  명시 — 경량 SKILL.md(Quick Reference + 함정 노트)만으로 완료. 상세 reference는 더 복잡한 작업에서만 로드.

## 결론

스킬의 가치는 *토큰 절감*이 아니라 **도구 선택 전환(grep/find→rg/fd/ast-grep)과 구조 검색(ast-grep)**.
references 분리 후에는 baseline과 거의 동일한 토큰으로 그 이점을 제공한다.

---

# 일반 grep/find 대비 이득 (항목별)

일부는 eval 실측, 일부는 도구 특성. 과장 없이 정리.

## 한눈에 보기

| 항목 | grep/find | rg/fd/ast-grep | 이득 정도 |
|------|-----------|----------------|-----------|
| 하드웨어 활용 | 단일 코어 | 멀티코어 + SIMD | ⭐⭐⭐ (대형 저장소) |
| 속도 | 기준 | 대형에서 10–100배 | ⭐⭐⭐⭐ (규모 의존) |
| 토큰(AI) | 노이즈 많음 | 노이즈 적음 | ⭐⭐⭐⭐ (의외의 핵심) |
| 정확도 | 텍스트 한계 | 구조(AST) 매칭 | ⭐⭐⭐⭐⭐ (ast-grep) |
| AI 에이전트 적합성 | 보통 | 결정적·파싱가능·치환 | ⭐⭐⭐⭐ |

## 1. 하드웨어 성능
- `rg`/`fd`는 Rust 기반으로 **여러 코어를 병렬 사용**, SIMD·메모리맵 I/O 활용. `grep`/`find`는 기본 단일 스레드.
- 같은 CPU에서 더 많은 코어 활용 → 벽시계 시간 단축. 메모리는 비슷. **작은 디렉토리에선 체감 0**.

## 2. 속도
- 가속 원인: **① 병렬화 ② `.gitignore`/`.git`/`node_modules`/바이너리 자동 제외**(검색 대상 자체가 줄어듦).
- 대형 모노레포에서 `rg`가 `grep -r`보다 **10~100배** 흔히 빠름. `fd` > `find`.
- 솔직히: 이번 eval(파일 6개)에선 무의미. **속도 이득은 규모에 비례.**

## 3. 토큰 (AI 관점의 핵심)
- `grep -rn`은 `node_modules/`·`.git/`·빌드산출물·minified까지 뒤져 **쓰레기 매치**를 쏟아냄 → 에이전트가 읽으면 **토큰 낭비**.
- `rg`/`fd`는 기본 제외 → 출력이 깨끗 → 읽을 양 감소 → **토큰 절약**.
- `ast-grep`은 구조 매칭이라 주석/문자열 오탐 없음 → 결과가 짧고 정확 → 추가 절약.
- ⚠️ 반대 비용: **스킬 문서 로드 토큰**. references 분리로 baseline 대비 **+4%까지** 낮춤(상세판 +40%).

## 4. 정확도 (ast-grep가 결정적)
- `grep`은 **텍스트**만 봄 → 주석/문자열 가짜 매치, 줄바꿈 걸친 구조 누락(`@Autowired` 함정이 그 예).
- `ast-grep`은 **AST**를 봄 → "필드 주입만", "public 메서드만" 같은 **구조 한정**이 정확.
- 치환도 안전: `ast-grep -p '...' -r '...' -U`는 **문법 이해 치환**이라 `sed` 정규식보다 안전. (eval2: 스킬 1줄 vs grep+개별편집 3회)

## 5. AI 에이전트 적합성
- **결정적·스크립트 가능**: `rg --json`, `ast-grep --json`으로 기계 파싱 안정적.
- **내장 도구 보완**: Claude Code 내장 `Grep`/`Glob`은 이미 ripgrep 기반 → 단순 검색은 자동 이득. **ast-grep만 내장에 없는 진짜 추가 능력.**
- **일괄 리팩토링**: 구조 치환 1회 = 개별 Edit N회 → 스텝·토큰 절감.
- **드라이런**: `rg -r`(미리보기), `ast-grep`(`-U` 없으면 미리보기) → 적용 전 안전 확인.

## 6. 기타 추천 (조합)
- `rg --json` / `ast-grep scan`(커스텀 lint 규칙) — 자동화·CI
- `fd -x/-X` — 찾은 파일에 바로 명령 실행
- `bat`(미리보기), `delta`(diff), `sd`(sed 대체), `jq`/`yq`(JSON/YAML) — fzf와 궁합

## 정리: 언제 이득이고 언제 아닌가

**확실한 이득**
- 대형/지저분한 저장소 검색 (속도·토큰)
- 코드 **구조** 검색·**안전한 대량 치환** (ast-grep — 대체 불가)
- 깨끗한 출력으로 **에이전트 컨텍스트 절약**

**이득이 작거나 없음 (솔직히)**
- 파일 몇 개짜리 단순 텍스트 검색 — 내장 Grep로 충분, 속도 차이 체감 0
- `grep`은 어디에나 설치됨(POSIX). 최소 CI 이미지·낯선 서버에선 grep이 더 안전

**한 줄 결론**: 본질적 이득은 *"grep을 빠른 grep으로 바꾸는 것"*이 아니라
**① 큰 저장소에서 토큰·속도 절약 ② grep으로는 불가능한 구조 검색·안전 치환(ast-grep)**.
단순 검색만 하면 불필요, 구조 기반 작업을 자주 하면 본전 이상.

---

# 추천: 4개 외 트렌드/대안 도구 (2025–2026)

웹 리서치(2026-06) 기준. 상세는 `references/related-tools.md`.

## 에이전트 검색 = 3계층
2026년 합의: "grep 대체는 하나가 아니라 셋." 질의 성격에 따라 단계적으로 올라간다.

| 계층 | 무엇 | 도구 |
|------|------|------|
| Lexical (텍스트) | 정확한 문자열·정규식 | rg, **ugrep**, **zoekt** |
| Structural (구조) | 코드 모양 | ast-grep, **comby**, **semgrep** |
| Semantic·Graph (심볼·관계) | "인증 관련 코드", go-to-def/refs | **Serena(LSP)**, **probe** |

→ 이 스킬은 lexical+structural만 커버. **semantic·graph 계층이 가장 큰 보강 지점.**

## 추천 도구
- 🥇 **Serena** (oraios/serena, MCP) — LSP 기반 심볼 네비(go-to-def, find-references) 30+ 언어. 2026 인기 코딩 MCP. 에이전트에 IDE 지능 부여.
- 🥇 **probe** (probelabs/probe) — AI-native. ripgrep 속도 + tree-sitter AST로 코드 블록 단위 반환, MCP 지원.
- **ugrep** — 퍼지·불리언·압축파일 검색, GNU 호환. **Claude Code 2.1.117(2026-04)부터 내장 검색이 이걸로 교체.**
- **bfs** — `find` 대체(너비우선). Claude Code 내장.
- **zoekt / Moderne Trigrep** — 대형 모노레포 인덱스 검색(Trigrep ~13.5× rg, 토큰 효율적).
- **comby** — 언어 무관 구조 치환(코드 아닌 파일도). ast-grep 보완.
- **semgrep** — AST+regex, 보안/SAST 룰, LLM 오토픽스.
- **유틸**: difftastic(구문 diff), gron(JSON grep), sd(sed 대체), skim/television(fzf 대안).

## ⚠️ 주의 (벤치마크 근거)
- **임베딩 순수 의미검색 과신 금물**: CoREB(2026-05) — 에이전트가 쓰는 짧은 키워드 질의에 의미 모델 성능 거의 0. Sourcegraph Cody도 임베딩 폐기 → BM25F 회귀.
- **"빠른 검색"보다 "나은 랭킹"**이 첫 질의 정확도에 더 중요.
- 결론: **하이브리드**(lexical+structural+심볼/LSP)가 정답, 임베딩은 최후 수단.

## ‼️ 내장 검색 변경 (스킬 보정 반영)
Claude Code **2.1.117+(2026-04) native(macOS/Linux) 빌드는 `Grep`/`Glob` 도구를 제거**하고
내장 **`ugrep`+`bfs`**를 Bash로 호출한다(이전: ripgrep 기반). 출처: Anthropic 이슈 #301/#51921/#54394.

## 출처
- 3계층 모델: https://zzet.org/gortex/grep-replacement-for-ai-agents/
- probe: https://github.com/probelabs/probe · Serena: https://github.com/oraios/serena
- Trigrep: https://www.moderne.ai/blog/from-grep-to-moderne-trigrep-code-search-for-agents
- comby/semgrep 비교: https://ast-grep.github.io/advanced/tool-comparison.html
- Claude Code ugrep+bfs: https://github.com/anthropics/claude-agent-sdk-typescript/issues/301



두 가지 모두 완료했습니다.

  1. SKILL.md 권고 적용 — Quick Reference 상단에 "탐색 시작(파일 목록 파악)부터 fd 를 쓴다 — find -type f 대신 fd -t f" 안내문과 테이블 첫 행(파일 목록(탐색
  시작) | fd | fd -t f)을 추가했습니다. iteration-2에서 발견된 stray find 사용 재발 방지용입니다.
  2. 2026-06-11.md 최종 갱신 — 중간 시점 내용("재실행 진행 중")을 걷어내고 전체 작업 로그를 완결판으로 교체했습니다:
    - iteration-1 최종 6런 결과표 (100% vs 81%, +0.19)
    - 적용된 스킬 개선 6항목 (방금 추가한 fd 권고 포함)
    - iteration-2 결과표와 해석 (94% vs 100% 델타의 노이즈 설명, import·-H 질적 우위 증거)
    - 미적용 후속 권고 1건 명시: console-log eval에 "컴파일 가능(import 포함)" assertion 추가 — 다음 iteration에서 질적 차이를 지표화할 때 쓸 수 있습니다
    - 산출물 위치 안내 (벤치마크 2종, review.html 뷰어, _agg 미러 구조)

  이로써 분석 → eval → 개선 → 재검증 루프가 모두 마무리됐고, 기록도 최신 상태입니다. review.html을 열어 run 별 상세를 직접 확인해 보시고, 추가로 다듬을 부분이
  보이면 말씀해 주세요.


  review.html 열어서 보여줘

⏺ Bash(open
      /Users/woochoi/ai-workspace/.claude/skills/search-tools-workspace/review.html)
  ⎿  OK surface=surface:3 pane=pane:3 placement=split

⏺ review.html을 열었습니다. 뷰어에서 보실 수 있는 내용:

  - Benchmark 탭 — iteration-2 집계(개선판 94% vs 구버전 100%)와 토큰/시간 비교
  - eval 별 상세 — 3개 eval × new_skill/old_skill 각 런의 outputs(findings.md,
  summary.md, commands.md)와 grading.json 채점 근거
  - 이전 iteration 컨텍스트 — --previous-workspace로 iteration-1(스킬 vs 무스킬) 결과도
  함께 표시

  보실 때 핵심 포인트는 console-log eval입니다: new_skill 쪽 결과물에는 import { logger
  }가 들어가 있고(컴파일 가능), old_skill 쪽은 누락되어 있습니다 — 헤드라인 pass rate만
  보면 놓치는 차이입니다. yaml eval에서는 new_skill의 commands.md에서 첫 명령부터 fd
  -H를 쓴 것도 확인하실 수 있습니다.

  리뷰하시다가 채점이 과하거나 후하다고 느껴지는 항목, 또는 스킬에 더 반영하고 싶은
  부분이 있으면 말씀해 주세요.