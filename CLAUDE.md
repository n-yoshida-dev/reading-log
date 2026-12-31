@AGENTS.md

<!-- 決まりの正本は AGENTS.md（どの会社の AI も読む）。この下は Claude Code だけの決まり。無ければ何も書かない -->

## Claude Code だけの決まり

- カード番号・口座番号・残高は、機密の数字の見張り（ユーザーレベルのフック `~/.claude/hooks/sensitive-numbers-guard.sh`。本体は同じ場所の `sensitive-numbers-guard.py`）が機械的にブロックする。直し方の決まりは、作り手の非公開の置き場にある（このリポジトリのコピーは 2026-11-05 に外した）
- 安全フックとスキルは、Claude Code でだけ働く。ほかの AI は、`AGENTS.md` の決まりを自分で守る
