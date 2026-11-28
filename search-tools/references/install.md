# 설치 & 확인

## 설치 확인
```bash
for t in rg ast-grep fd fzf; do command -v $t >/dev/null 2>&1 \
  && echo "✅ $t" || echo "❌ $t (brew install $t)"; done
```
도구가 없으면 먼저 설치하거나 rg/내장 Grep로 대체한다.

## 설치 방법
```bash
# macOS (Homebrew) — 한 번에
brew install ripgrep ast-grep fd fzf
```

| 도구 | macOS (brew) | Ubuntu/Debian (apt) | 기타 |
|------|--------------|---------------------|------|
| ripgrep | `brew install ripgrep` | `sudo apt install ripgrep` | `cargo install ripgrep` |
| ast-grep | `brew install ast-grep` | `cargo install ast-grep` | `npm i -g @ast-grep/cli` |
| fd | `brew install fd` | `sudo apt install fd-find` ⁽¹⁾ | `cargo install fd-find` |
| fzf | `brew install fzf` | `sudo apt install fzf` | `git clone .../fzf && ./install` |

⁽¹⁾ Ubuntu apt는 명령 이름이 `fdfind`. `ln -s $(which fdfind) ~/.local/bin/fd` 로 `fd` 별칭 권장.

## 관련/대안 도구 설치 (선택, `related-tools.md` 참고)
```bash
brew install ugrep bfs comby semgrep difftastic sd gron   # macOS
# Serena(MCP): https://github.com/oraios/serena  (uvx 등으로 MCP 서버 실행)
# probe:       https://github.com/probelabs/probe
```

