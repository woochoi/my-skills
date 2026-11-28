# fd — 파일 찾기 상세

`find`보다 빠르고 직관적. .gitignore 자동 무시.

```bash
# 이름/확장자
fd Controller                   # 이름에 Controller 포함
fd "^User.*\.java$"             # 정규식
fd -e yaml -e yml               # 여러 확장자
fd -g "*.test.ts"               # glob 패턴

# 필터
fd -t f config                  # 파일만 (-t d 디렉토리, -t l 심볼릭)
fd -H "\.env"                   # 숨김파일 포함
fd -I node_modules              # .gitignore 무시하고 검색
fd config --exclude target      # 특정 디렉토리 제외
fd -e java --changed-within 1d  # 최근 1일 변경된 파일
fd -e log --changed-before 30d  # 30일 이전 파일

# 찾은 파일에 명령 실행 (-x 개별, -X 일괄)
fd -e java -x wc -l             # Java 파일별 줄 수
fd -e tmp -X rm                 # tmp 파일 일괄 삭제
fd -e png -x convert {} {.}.webp  # {}=경로, {.}=확장자 제외
```

> 참고: Claude Code는 2.1.117+(2026-04) native 빌드에서 `Glob` 도구를 없애고 내장 `bfs`
> (너비우선 find)를 Bash로 호출한다. `--changed-within`, `-x/-X` 실행 등 fd 고유 기능이
> 필요할 때 직접 `fd`를 쓴다. (bfs 상세는 `related-tools.md`)
