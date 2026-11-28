# fzf — 대화형 퍼지 검색 상세

파이프와 조합해 인터랙티브하게 선택. (대화형이라 비대화 스크립트에선 `--filter` 사용)

```bash
# 파일 선택 + 미리보기
fd -t f | fzf --preview 'bat --color=always {}'
vim "$(fzf)"                                     # 선택한 파일 열기

# 검색 결과에서 선택
rg --line-number . | fzf --delimiter ':' \
  --preview 'bat --color=always {1} -H {2}'      # 코드 한 줄 선택

# git 연동
git log --oneline | fzf --preview 'git show {1}' # 커밋 탐색
git branch | fzf | xargs git checkout            # 브랜치 전환

# 프로세스 종료
ps aux | fzf | awk '{print $2}' | xargs kill

# 비대화 모드 (스크립트/자동화)
printf "a\nb\nc\n" | fzf --filter "b"            # 매칭 결과만 출력
```
