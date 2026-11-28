# ripgrep (rg) — 텍스트 검색 상세

.gitignore 자동 무시, 멀티코어, 유니코드 지원. `grep` 대체.

```bash
# 기본
rg "검색어"                       # 현재 디렉토리 전체
rg "검색어" --type java           # Java 파일만 (-t java)
rg "검색어" -g "*.{ts,tsx}"       # glob 패턴 한정
rg "검색어" src/ config/          # 특정 경로만

# 옵션 조합
rg "todo" -i                      # 대소문자 무시
rg "password" -i --hidden         # 숨김파일 포함
rg "Exception" -C 3               # 전후 3줄 컨텍스트 (-A/-B 도 가능)
rg -w "id"                        # 단어 단위 매칭 (idle 제외)
rg -F "a.b.c()"                   # 정규식 아닌 고정 문자열

# 정규식
rg "get(User|Member)ById"         # OR 분기
rg "TODO|FIXME|HACK"              # 여러 키워드
rg "func\s+\w+\("                 # 함수 정의 패턴

# 멀티라인 (-U): 여러 줄에 걸친 패턴
rg -U -t java '@Autowired[ \t]*\n[ \t]*private' -n   # 어노테이션+다음줄 필드 (\s 금지: 개행 겹쳐 백트래킹)

# 출력 제어
rg -l "memberRepository"          # 매칭된 파일명만
rg -c "import"                    # 파일별 매칭 횟수
rg --files-without-match "@Test"  # 패턴이 없는 파일
rg "v\d+" -o                      # 매칭 부분만 출력
rg "deprecated" --stats           # 통계 요약

# 치환 미리보기 (실제 수정 X, 출력만)
rg "oldName" -r "newName"
```

> 참고: Claude Code는 2.1.117+(2026-04) native 빌드에서 내장 검색을 ripgrep→`ugrep`으로
> 교체했다(`Grep` 도구 제거, Bash로 호출). 단순 검색은 내장 ugrep로 충분하며, `.gitignore`
> 자동 무시·`-U`·`--stats` 등이 필요할 때 직접 `rg`를 쓴다. (ugrep 상세는 `related-tools.md`)
