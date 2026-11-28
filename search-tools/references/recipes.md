# 실전 레시피 — 도구 조합 & 대화 예시

## 실전 시나리오 (도구 조합)
```bash
# 1) 특정 API 엔드포인트 추적: 라우트 정의 → 호출부
rg "GetMapping|PostMapping" -A 3 --type java   # 정의 위치
rg "/api/members" --type java                  # 사용처

# 2) 리팩토링: 필드 인젝션 전수 조사 후 교차 확인
rg -U -t java '@Autowired[ \t]*\n[ \t]*private' -n   # 필드 주입 위치(멀티라인, \s 금지·타입필터)
ast-grep -p '@Autowired' -l java                # 어노테이션 위치 교차 확인

# 3) 미사용/위험 코드 찾기
ast-grep -p '@Deprecated' -l java              # deprecated 정의
rg "deprecatedMethod\(" --type java            # 그 호출처
rg "console.log" -l --type ts | wc -l          # 남은 디버그 로그 개수

# 4) 대화형 탐색: 검색 → 선택 → 편집
rg --line-number "TODO" | fzf --delimiter ':' \
  --preview 'bat --color=always {1} -H {2}'    # 선택
vim "$(fd -t f | fzf --preview 'bat --color=always {}')"

# 5) 일괄 변환: 찾기 → 치환 미리보기 → 적용 → 검증
rg "oldApi" -l --type ts                        # 영향 파일 확인
ast-grep -p 'oldApi($$$ARGS)' -r 'newApi($$$ARGS)' -l ts     # 미리보기 ($A 는 단일 인자만!)
ast-grep -p 'oldApi($$$ARGS)' -r 'newApi($$$ARGS)' -l ts -U  # 적용
rg "oldApi" --type ts                           # 잔여 0건 확인 (+ import/컴파일 확인)

# 6) 최근 변경 + 키워드 (디버깅 시작점 좁히기)
fd -e java --changed-within 2d | xargs rg "Exception" -l
```

## 대화 예시 (Claude Code 채팅)
사용자의 자연어 요청 → Claude가 실제로 실행하는 명령.

### ripgrep
> **User:** 프로젝트에서 `memberRepository` 쓰는 곳 다 찾아줘
> **Claude:** rg로 검색하겠습니다.
> ```bash
> rg "memberRepository" --type java -n
> ```

> **User:** TODO랑 FIXME 주석 전부 모아줘
> **Claude:**
> ```bash
> rg "TODO|FIXME" -n --stats
> ```

### ast-grep
> **User:** `@Autowired` 필드 인젝션 쓰는 데 찾아서 리팩토링하고 싶어
> **Claude:** 어노테이션이 윗줄에 따로 있어 한 줄 패턴은 안 잡힙니다. rg 멀티라인으로 필드 주입을 찾고 ast-grep으로 교차 확인하겠습니다.
> ```bash
> rg -U -t java '@Autowired[ \t]*\n[ \t]*private' -n     # 필드 주입 위치
> ast-grep -p '@Autowired' -l java         # 전체 @Autowired 교차 확인
> ```

> **User:** ts 파일의 `console.log`를 전부 `logger.debug`로 바꿔줘
> **Claude:** 다중 인자 호출도 잡히도록 `$$$ARGS` 패턴으로 미리보기 후 적용하겠습니다.
> ```bash
> ast-grep -p 'console.log($$$ARGS)' -r 'logger.debug($$$ARGS)' -l ts      # 미리보기
> ast-grep -p 'console.log($$$ARGS)' -r 'logger.debug($$$ARGS)' -l ts -U   # 적용
> rg "console.log" --type ts    # 잔여 0건 확인; logger import 누락 여부도 확인
> ```

### fd
> **User:** `application.yml` 파일 어디 있어?
> **Claude:**
> ```bash
> fd application.yml
> ```

> **User:** 최근 하루 안에 바뀐 자바 파일만 보여줘
> **Claude:**
> ```bash
> fd -e java --changed-within 1d
> ```

### fzf
> **User:** 파일 하나 골라서 열고 싶어
> **Claude:** 대화형으로 선택하시죠.
> ```bash
> vim "$(fd -t f | fzf --preview 'bat --color=always {}')"
> ```

> **User:** 최근 커밋 중에 골라서 내용 보고 싶어
> **Claude:**
> ```bash
> git log --oneline | fzf --preview 'git show {1}'
> ```
