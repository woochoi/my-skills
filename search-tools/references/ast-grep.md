# ast-grep — 코드 구조 검색 상세

텍스트가 아닌 AST(추상 구문 트리) 패턴 매칭. 내장 도구에 없는 핵심 기능.
메타변수: `$VAR`=단일 노드, `$$$ARGS`=여러 노드.

```bash
# 구조 찾기
ast-grep -p 'class $NAME' -l java                              # 모든 클래스
ast-grep -p 'public $RET $NAME($$$ARGS) { $$$BODY }' -l java   # public 메서드
ast-grep -p 'console.log($$$ARGS)' -l ts                       # 콘솔 로그 전부
ast-grep -p 'function $NAME($$$) { $$$ }' -l js                # 함수 선언

# 리팩토링 대상 탐색
ast-grep -p '@Deprecated' -l java              # deprecated 사용처
ast-grep -p '@Autowired' -l java               # @Autowired 위치 (필드/생성자 모두)
ast-grep -p 'if ($VAR == null)' -l java         # null 체크
ast-grep -p 'var $X = $Y' -l js                 # var → let/const 대상

# 코드 자동 치환 (--rewrite, -U 로 실제 적용)
# 주의: $A 는 단일 인자만 매칭 — console.log("user:", user) 같은 다중 인자는 $$$ARGS
ast-grep -p 'console.log($$$ARGS)' -r 'logger.debug($$$ARGS)' -l ts      # 미리보기
ast-grep -p 'console.log($$$ARGS)' -r 'logger.debug($$$ARGS)' -l ts -U   # 실제 수정
# 치환 후: 새 심볼(logger 등) import 는 자동 추가되지 않음 — 잔여 0건 확인 + import/컴파일 확인

# 언어 지정: -l java|ts|tsx|js|py|go|rust|c|cpp ...
```

## ⚠️ 함정: 어노테이션이 윗줄에 따로 있는 패턴

`@Autowired private $T $F;` 처럼 한 줄로 쓴 패턴은 `@Autowired`가 **다른 줄**이면
매칭되지 않는다(필드가 `local_variable_declaration`로 파싱됨). 필드 주입을 찾을 땐:

```bash
ast-grep -p '@Autowired' -l java        # 어노테이션 위치만 찾아 결과 확인
# 또는 rg 멀티라인:
rg -U -t java '@Autowired[ \t]*\n[ \t]*private' -n     # @Autowired 바로 아래 private 필드 (\s 대신 [ \t]+타입필터)
```

> 패턴 디버깅: `ast-grep -p '<패턴>' -l <lang> --debug-query` 로 파싱된 AST를 확인하면
> 왜 매칭이 안 되는지 알 수 있다.
