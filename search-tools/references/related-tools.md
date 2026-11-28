# 관련/대안 검색 도구 (2025–2026 AI 에이전트 트렌드)

이 스킬의 4개(rg/ast-grep/fd/fzf) 외에, AI 에이전트 코드 검색에서 유행하거나 더 나은 도구.
필요할 때만 참고한다.

## 핵심: 에이전트 검색은 3계층
2026년 합의는 "grep 대체는 하나가 아니라 셋"이다. 좋은 에이전트는 셋 다 도구로 갖고
질의 성격에 따라 단계적으로 올라간다(escalate).

| 계층 | 무엇 | 도구 |
|------|------|------|
| Lexical (텍스트) | 정확한 문자열·정규식 | rg, ugrep, zoekt |
| Structural (구조) | 코드 모양(클래스/메서드/패턴) | ast-grep, comby, semgrep, tree-sitter |
| Semantic·Graph (심볼·관계) | "인증 관련 코드", go-to-def, find-references | LSP(Serena), probe, code property graph |

이 스킬은 lexical+structural을 커버한다. **semantic·graph 계층이 비어 있고, 거기가 가장 큰 보강 지점.**

## Lexical 대안
- **ugrep** — 퍼지 매칭, Google식 불리언 질의, 압축/아카이브(zip·tar) 내부 검색, GNU grep 호환.
  ⭐ **Claude Code 2.1.117(2026-04)부터 내장 검색이 ripgrep→ugrep으로 교체됨.**
  단점: `.gitignore` 존중이 기본 아님(rg가 이 점은 더 빠름). `brew install ugrep`
- **bfs** — 너비우선 `find` 대체. 더 안전·직관적. Claude Code에 내장됨. `brew install bfs`
- **zoekt / Moderne Trigrep** — **인덱스 기반** 트라이그램 검색. 대형 모노레포(10만+ 파일)에서
  rg보다 빠름(Trigrep ~13.5×) 및 토큰 효율적. 인덱싱 사전구축 필요.

## Structural 대안·보완
- **comby** — 언어 무관 구조 검색/치환. 코드 아닌 파일(JSON·MD)도 처리. ast-grep보다 범용이나
  AST 인식이 아니고 질의 표현력은 약함. 다국어 일괄 치환에 편함. `brew install comby`
- **semgrep** — AST+regex 결합, 패턴 문법 강력(타입·딥 표현식). **보안/SAST 룰** 중심,
  LLM 오토픽스 지원. 룰 기반 스캔이 필요할 때. `brew install semgrep`

## Semantic·Graph (스킬의 빈 계층 — 임팩트 최대)
- **Serena** (oraios/serena, MCP 서버) — **LSP 기반 심볼 네비게이션**: go-to-definition,
  find-references, 심볼 검색을 30+ 언어로 제공. 에이전트에 "IDE 지능"을 부여. 2026 인기 MCP.
  대형·복잡 코드베이스 이해에 강력. 텍스트 grep으로 못 하는 "정의/사용처 정확 추적"이 핵심.
- **probe** (probelabs/probe) — AI-native 코드 검색. ripgrep 속도 + tree-sitter AST로
  **온전한 코드 블록 단위** 반환. MCP 지원, LLM 입력에 최적화. 임베딩/인덱스 불필요.

## 유틸 (조합하면 좋음)
- **difftastic (difft)** — tree-sitter 기반 **구문 인식 diff**(포맷 변화 무시, 의미 변화만).
- **gron** — JSON을 한 줄씩 평탄화해 grep 가능하게. `gron data.json | rg key`
- **sd** — `sed` 대체. 직관적 문자열/정규식 치환.
- **skim (sk)** / **television (tv)** — Rust 기반 fzf 대안.
- **bat**(미리보기·하이라이트), **delta**(git diff), **eza**(ls 대체) — fzf와 궁합.

## ⚠️ 솔직한 한계 (벤치마크 근거)
- **임베딩 순수 의미검색 과신 금물.** CoREB(2026-05): 에이전트가 실제로 내보내는 *짧은 키워드
  질의*에서 대부분의 의미 모델이 nDCG@10 거의 0으로 붕괴. Sourcegraph Cody도 임베딩을 버리고
  코드 그래프 위 BM25F로 회귀.
- **"더 빠른 검색"보다 "더 나은 랭킹"**이 첫 질의 정확도에 더 중요.
- 결론: **하이브리드**(lexical+structural+심볼/LSP)가 정답. 임베딩은 최후 수단.

## 출처
- Code search for AI agents (3 modalities): https://zzet.org/gortex/grep-replacement-for-ai-agents/
- probe: https://github.com/probelabs/probe
- Serena: https://github.com/oraios/serena
- Moderne Trigrep: https://www.moderne.ai/blog/from-grep-to-moderne-trigrep-code-search-for-agents
- ast-grep tool comparison (comby/semgrep): https://ast-grep.github.io/advanced/tool-comparison.html
- Claude Code 2.1.117 → ugrep+bfs: https://github.com/anthropics/claude-agent-sdk-typescript/issues/301
