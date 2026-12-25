# claude-line-channel

Claude Code を LINE とつなぐチャネルプラグインを、K.D.C Planning が中身を確認したうえで版を固定して配布するためのマーケットプレイスです。

## 元にしたもの

- 元のリポジトリ: [leepoweii/claude-code-channel-line](https://github.com/leepoweii/claude-code-channel-line)（MIT License）
- 固定した版: commit `2b8554ebb55d5a721a6973aa635d103267bce09a`（2026-03-22）
- `plugins/line/` の中身は、この版から一切変更していません。ライセンスは `plugins/line/LICENSE` を参照してください。

## 確認日と確認内容（2026-12-25）

- 外部への送信先が LINE Messaging API と Cloudflare のクイックトンネルだけであること
- チャネルシークレットとアクセストークンがローカル（`~/.claude/channels/line/.env`、権限 600）にだけ保存されること
- Webhook の署名検証と、許可リストによるアクセス制御が働いていること
- 起動時の処理が依存パッケージのインストール（`bun.lock` で版固定）だけであること

元のリポジトリが更新されても、ここの中身は自動では変わりません。更新するときは、改めて中身を確認してから差し替えます。

## 使い方

Claude Code の入力欄で:

```
/plugin marketplace add kdcplanning/claude-line-channel
/plugin install line@kdcplanning
/line:configure token
```

起動:

```
claude --dangerously-load-development-channels plugin:line@kdcplanning
```
