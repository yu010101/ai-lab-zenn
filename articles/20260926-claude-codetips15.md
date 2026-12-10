---
title: "Claude Code実践Tips7選：フリーランスエンジニアの市場価値を上げる設定術"
emoji: "🤖"
type: "tech"
topics: ["ai", "freelance", "data", "engineer", "claudecode"]
published: true
---

Claude Code の設定で効くのは、CLAUDE.md を薄く保つこと、permissions と hooks で危ない操作を止めること、サブエージェントの報告を差分で確かめることの3つです。どれも `.claude/` ディレクトリに置くファイルだけで始められます。
新しいプロジェクトで Claude Code の設定を決めるときの確認表として使えます。

## 実務で使う設定とコマンド

### 1. CLAUDE.mdはプロジェクトごとに「薄く」書く

CLAUDE.md に何でも書き込むと、指示どうしがぶつかってAIの判断がぶれます。プロジェクト固有の決まりだけに絞ります。

```markdown
# CLAUDE.md

## コーディング規約
- テストは vitest。新規ロジックには必ずユニットテストを書く
- APIレスポンスの型は src/types/ に集約する（型の重複禁止）

## 禁止事項
- .env ファイルへの直接書き込み禁止
- main ブランチへの直接push禁止
```

「コメントは書くな」「YAGNI」のような汎用の決まりはグローバル設定の`~/.claude/CLAUDE.md`に寄せ、プロジェクト側には固有の制約だけを置きます。

### 2. permissionsとhooksで「事故る前に止める」

`--dangerously-skip-permissions`を常用する代わりに、settings.json の permissions と hooks を組み合わせます。

```json
{
  "permissions": {
    "allow": [
      "Bash(git status)",
      "Bash(git diff *)",
      "Bash(npm test)",
      "Bash(npm run build)"
    ],
    "deny": [
      "Bash(rm -rf *)",
      "Bash(git push --force*)",
      "Bash(git reset --hard*)"
    ]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "scripts/guard-dangerous-command.sh" }
        ]
      }
    ]
  }
}
```

`guard-dangerous-command.sh`は、渡されたコマンド文字列に本番DBへの接続文字列のような危ないパターンがあれば、非ゼロで終了して止めるだけの短いシェルスクリプトです。allow リストに書いたコマンドは許可の確認なしで実行されるので、git の操作やテストのたびに確認を求められなくなります。

### 3. サブエージェントで文脈を汚さない

大きめのリファクタや調査をメインのコンテキストでやると、すぐにウィンドウが埋まります。用途別のサブエージェントを`.claude/agents/`に置きます。

```markdown
---
name: code-reviewer
description: 変更差分のバグ・簡略化ポイントをレビューする。コミット前に必ず使う
tools: Read, Grep, Bash
---

あなたはシニアエンジニアとしてコードレビューを行う。
差分に対して正確性・再利用性・パフォーマンスの観点で指摘する。
```

調査は`Explore`エージェント、レビューは`code-reviewer`、実装はメインのループ、と分けると、メインのコンテキストに調査のログがたまりません。

### 4. カスタムスラッシュコマンドで定型作業を圧縮

デプロイ前チェックや週次レポートのような毎回同じ手順は、`.claude/commands/`に Markdown で置きます。

```markdown
---
description: デプロイ前の最終チェックを実行する
---

1. git status で未コミットの変更がないか確認
2. npm run build が通るか確認
3. .env に本番キーが紛れ込んでいないか確認
4. 問題なければユーザーにデプロイ実行の可否を確認する
```

`/deploy-check`と打つと、この手順を毎回同じ順で実行します。人がチェックリストを目で追うより漏れが減ります。

### 5. Plan Mode は着手前のずれを見つけるために使う

手順が3つ以上あるタスクは Plan Mode で始めると、実装の前にファイル構成のずれに気づけます。モノレポでどのパッケージを触るか曖昧なときに、計画の段階で間違いがわかれば手戻りが減ります。

### 6. モデル選択はタスクの重さで変える

Opus・Sonnet・Haiku の3系統を、タスクの重さで使い分けます。普段は Sonnet、設計判断が絡む重いタスクだけ`/model`で Opus に切り替え、単純な文字列置換や大量ファイルの機械的な変更は Haiku に回して費用を抑えます。Fast mode は Opus 系の出力を速くする機能でモデルを落とすわけではないので、精度はそのままで速さが欲しいときに使えます。

### 7. MCPサーバーで外部ツールを繋ぐ

ブラウザ操作が必要な確認には Playwright MCP を繋ぎます。

```bash
claude mcp add playwright -- npx @playwright/mcp@latest
```

追加後は`/mcp`で接続状態を確かめられます。UI の変更では実際にブラウザを操作して確認させると、コードは通ったのに画面が崩れている、という見落としが減ります。

## Claude Code設定チェックリスト

新規プロジェクトを立てるたびに、上から確かめます。

| # | チェック項目 | 目的 |
|---|---|---|
| 1 | CLAUDE.mdにプロジェクト固有ルールのみ記載したか | 指示のブレを防ぐ |
| 2 | settings.jsonにdenyリスト（rm -rf, force push等）を設定したか | 事故防止 |
| 3 | allowリストに日常コマンド（git status, npm test等）を追加したか | 確認の手間を減らす |
| 4 | 危険コマンド用のPreToolUse hookを用意したか | 二重の安全網 |
| 5 | レビュー用サブエージェントを用意したか | コンテキスト分離 |
| 6 | 定型作業をスラッシュコマンド化したか | 再現性の担保 |
| 7 | .envなど機密ファイルがcommit対象に入っていないか | 情報漏洩防止 |
| 8 | モデル選択の基準（軽作業/重作業）を決めたか | 費用を抑える |

## 避けたい運用

**permissions を全部 allow にする**
確認が面倒だからと allow を広げすぎると、想定外のディレクトリにファイルを大量に作られることがあります。allow リストは、よく使う安全なコマンドだけを名指しで許可するためのものです。

**CLAUDE.md に情報を詰め込む**
念のためとあらゆる決まりを書き込むと、指示どうしが矛盾し、AIがどちらを優先するか迷った出力を返すようになります。

**サブエージェントの報告をそのまま信じる**
サブエージェントの「完了しました」は意図の報告で、実行結果そのものではありません。重要な変更は、次の作業に進む前に差分を自分の目で見ます。

## フリーランスのキャリアに Claude Code を使う

### 自分の稼働データを Claude Code で集計する

どの技術領域に時間を使っているかは、git のコミットログから集計できます。

```bash
git log --since="1 month ago" --author="自分の名前" --pretty=format:"%ad %s" --date=short > monthly_log.txt
```

このログを Claude Code に読ませ、どの技術領域に時間を使っているか、単価の高い案件と低い案件で作業内容がどう違うかをまとめさせると、次に身につけるスキルを選ぶ材料になります。

### SESとフリーランスでは、AIツールを使える自由が違う

SESの常駐先では、セキュリティの方針で Claude Code のようなツールの導入自体が止められることがあります。フリーランスとして直接契約すれば、使うツールを契約の段階で相談できます。

FreelanceDB に掲載中の859件では、AIのスキルが付いた案件は28件で、単価のわかる27件の月額単価の中央値は90万円です。全体の中央値80万円より高い位置にあります。AIツールを自由に使える環境かどうかは、契約前に確かめる項目に入れておきます。

## この記事で言えないこと

- 設定ごとの効果の大きさは測っていません。
- Claude Code の機能やモデルの名前は変わるので、使う前に公式のドキュメントで確かめます。
- 単価は FreelanceDB の掲載分の月額の上限で、集計日は2026-12-10です。契約した金額ではありません。


## 関連記事

- [【2026年最新】AIコーディングツール完全比較｜Claude Code・Copilot・Cursor・Codeium・Windsurfどれを使うべきか](https://qiita.com/sescore/items/f1504153a8a43a20358d)
- [OpenClaw×Claude Code連携実践ガイド：思考と実行を分けるAI開発フロー](https://qiita.com/sescore/items/5836d47f648ac9c11fd0)
- [OpenClawで9体のAIエージェント経営OSを作った話｜Claude Code実践ログ](https://qiita.com/sescore/items/85da19e77bdad85bbdc4)

---

**AI駆動塾 — AIを使ったスモビジの作り方を学ぶ**

Claude Code、OpenClaw、AI経営OSの実践ノウハウを毎週公開中。
月額¥4,980で過去記事すべて読み放題。

[noteメンバーシップに参加する →](https://note.com/l_mrk/membership)

---

この記事は、フリーランス向け案件サイト「FreelanceDB」（合同会社Radineer）の運営者が書きました。
自分のスキルだと月いくらになるかは、[スキル別の単価の目安](https://radineer.asia/freelance/calculator?utm_source=zenn&utm_medium=article&utm_campaign=20260926-claude-codetips15) で掲載中の案件の集計から確かめられます。
