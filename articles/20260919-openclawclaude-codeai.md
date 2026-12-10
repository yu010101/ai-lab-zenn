---
title: "OpenClaw×Claude Code連携実践ガイド：思考と実行を分けるAI開発フロー"
emoji: "🤖"
type: "tech"
topics: ["claudecode", "aiagent", "freelance", "data", "engineer"]
published: true
---

判断と記憶を受け持つ層と、コードを書いて実行する Claude Code を分け、判断の結果はファイルに残して実行側はそれを読むだけにします。こうすると無人実行でも、判断の決まりとコードの実行を別々に直せます。
cron やエージェントで開発作業を自動化したい人が、構成と安全の決まりを決めるときに使える内容です。

## 判断する層と実行する層は、ファイルを介して一方向につなぐ

OpenClaw 側が判断の結果をメモリのファイルに書き、Claude Code 側はそのファイルを読んで実行に専念します。依存の向きが一方向なので、判断の決まりを変えてもコードを実行する部分に影響が出にくくなります。

| 層 | 役割 | 主な保存形式 | 典型的なタスク |
|---|---|---|---|
| OpenClaw(思考/記憶/指示) | 状況判断、優先度付け、履歴管理 | YAML/JSONLのメモリファイル、inboxキュー | 「今日やるべきこと」の決定、過去の教訓の参照 |
| Claude Code(開発/実行) | コード変更、テスト実行、PR作成 | Gitリポジトリ、CLAUDE.md、settings.json | ヘッドレスモードでのバグ修正、ビルド検証 |

## 実践例1：日次のヘルスチェックから自動修正まで

複数プロダクトを運用していると、ビルド失敗や依存関係の欠落に気づくのが遅れます。cron で日次のヘルスチェックを回し、異常をメモリに記録してから Claude Code に修正を頼む流れにします。

```bash
#!/bin/bash
# 1. 日次ヘルスチェック(OpenClaw側の「思考」ロジック)
for repo in product-a product-b product-c; do
  cd ~/products/$repo
  if ! npm run build --silent; then
    echo "{\"date\":\"$(date +%F)\",\"repo\":\"$repo\",\"issue\":\"build_failed\"}" \
      >> ~/openclaw/memory/incidents.jsonl
  fi
done
```

異常が記録されたら、Claude Code をヘッドレスモードで起動して修正を頼みます。

```bash
# 2. Claude Codeに実行を委譲(--output-format json で結果を構造化して回収)
claude -p "~/openclaw/memory/incidents.jsonl の本日分エントリを読み、
該当リポジトリのビルド失敗原因を特定し、修正コミットを作成してください。
修正内容は日本語で要約してください。" \
  --output-format json \
  --allowedTools "Bash,Edit,Read,Grep" \
  > ~/openclaw/logs/claude_run_$(date +%F).json
```

実行結果は、人が確認するキューである OpenClaw 側の inbox に戻します。

```bash
# 3. 結果をOpenClawのinboxに反映
jq '{date, repo: .result.repo, summary: .result.summary}' \
  ~/openclaw/logs/claude_run_$(date +%F).json \
  >> ~/openclaw/inbox/today.yaml
```

無人で回すときの要は、Claude Code 側のプロジェクトルートに置く `CLAUDE.md` に安全の決まりを書いておくことです。

```markdown
## 無人実行時の制約
- git push --force や git reset --hard は使用禁止
- テストが通らない変更はコミットしない
- 未知のnpmパッケージを新規インストールする場合は必ずコメントで理由を残す
```

cron 経由の無人実行でも、この決まりの範囲で動かせます。

## 実践例2：指摘をメモリに残し、次の指示に効かせる

修正の指摘を受けたら、その場で直すだけでなく `memory/lessons.md` のようなファイルにパターンを書き残します。次回から Claude Code が同じ間違いを繰り返しにくくなります。

```markdown
# memory/lessons.md 抜粋
- 2026-09-15: DBアクセスをモックしたテストで本番障害を見逃した。
  以降、結合テストは実DBに対して実行すること。
- 2026-09-18: 未コミットの変更がある状態でデプロイスクリプトを実行し、
  意図しない差分が混入した。デプロイ前に git status を必ず確認する。
```

このファイルを Claude Code の起動時に読ませれば、同じ注意を毎回伝え直さずに済みます。CLAUDE.md から `@memory/lessons.md` のようにインポートする方法もあります。

## 使うコマンドと設定

| 用途 | コマンド/設定例 |
|---|---|
| ヘッドレス実行 | `claude -p "<指示>" --output-format json` |
| 使えるツールを制限 | `claude -p "..." --allowedTools "Bash,Edit"` |
| プロジェクト固有ルール | `CLAUDE.md` にルールを記述 |
| 自動化フックの登録 | `.claude/settings.json` に `hooks` を追加 |
| 外部ツール連携 | `claude mcp add <server>` |
| よく使う指示のテンプレ化 | `.claude/commands/*.md` にスラッシュコマンドを定義 |

どれも Claude Code の CLI オプションと設定ファイルの仕組みです。OpenClaw 側は、いつ何を指示するかを決める層としてこの上に乗ります。

## 無人実行でつまずきやすい所

- **タイムアウト**：macOS には標準で`timeout`コマンドがなく、`gtimeout`(coreutils)を使います。知らずに書くと、長時間止まったままのジョブが残ります。
- **エラーの握りつぶし**：`2>/dev/null`でエラー出力を捨てると、無人実行では失敗に気づけません。ログを残し、失敗したら inbox へ知らせる作りにします。
- **未コミットの変更からのデプロイ**：クリーンなコミットか worktree からビルドしないと、意図しない差分が本番に入ります。デプロイ前に`git status`と差分の確認を必ず挟みます。
- **常駐プロセスの管理**：launchd は止まっても気づきにくいので、認証まわりの常駐プロセスは PM2 のように状態が見える仕組みで動かします。

どれも無人実行の自動化で共通して起きやすい問題です。

## フリーランス市場で見ると、AIの案件は単価が高く件数は少ない

FreelanceDB に掲載中の859件のうち、AIのスキルが付いた案件は28件で、単価のわかる27件の月額単価の中央値は90万円です。全体の中央値80万円より高く、真ん中の半分は75万〜130万円と幅があります。集計日は2026-12-10、単価は月額の上限です。

件数が少ないので、AIだけで案件を探すより、普段のスキルの案件で「AIツールを使って一人でどこまで受け持てるか」を示す方が選べる案件は増えます。データ分析やAIを使った自動化を扱えることは、単価交渉の材料になります。

## AIを使うエンジニアとして独立するまでの段階

**初級：SESや受託の傍らで身につける**
- Claude Code などのコーディングエージェントを個人プロジェクトで日常的に使い、CLAUDE.md の書き方に慣れる
- Git の基本操作とコードレビューの勘所を押さえる
- SQL や pandas で簡単なデータ分析ができるようにする

**中級：案件で使う**
- 無人実行や cron の自動化を小さく組み、失敗時のロールバックまで設計する
- 複数リポジトリ・複数プロダクトをまたぐ運用の流れを設計する
- 顧客にAI活用を提案できるところまで上げる

**独立の準備**
- 得意領域を決める。例は AI 自動化の基盤、データ基盤、フロントエンド
- GitHub、記事、登壇など、第三者が確かめられる形で実績を出す
- 複数のフリーランスエージェントに登録し、提示される単価を比べる

順序は目安で、状況によって前後します。SESや受託の仕事の中でも、AIエージェントで自動化を試せる場所がないか探しておくと、独立前に実績を作れます。

## SESをやめたいときは、不満の原因を先に切り分ける

辞めること自体を目的にすると、転職後や独立後に同じ不満を繰り返します。原因が客先常駐という契約形態なのか、技術的に成長できない環境なのか、単価と裁量の釣り合いなのかを先に分けます。

技術的な停滞が原因なら、業務時間外に Claude Code でツールを作ると、次の職場や案件で話せる実績になります。単価が不満なら、AIの案件の単価の分布を見たうえで、AIを使えることを軸にフリーランス市場に出る道があります。どちらでも、データと実績をそろえてから動く方が選べる道は広がります。

## この記事で言えないこと

- この構成の効果：運用を始めて日が浅く、成果を示す数字はまだありません。動いていることと、安定して成果が出ていることは別です。
- 単価は FreelanceDB の掲載分の月額の上限で、契約した金額や年収ではありません。
- IT人材の需給の予測など、FreelanceDB 以外の市場の数字は扱っていません。


## 関連記事

- [OpenClawで9体のAIエージェント経営OSを作った話｜Claude Code実践ログ](https://qiita.com/sescore/items/85da19e77bdad85bbdc4)
- [Claude Code実務Tips7選【2026年最新】年収データ分析とSES比較](https://qiita.com/sescore/items/aff17dc2a577e81f21b8)
- [【2026年最新】AIコーディングツール徹底比較｜Claude Code・Copilot・Cursor完全ガイド](https://qiita.com/sescore/items/c189e6040b4a63c994fc)

---

**AI駆動塾 — AIを使ったスモビジの作り方を学ぶ**

Claude Code、OpenClaw、AI経営OSの実践ノウハウを毎週公開中。
月額¥4,980で過去記事すべて読み放題。

[noteメンバーシップに参加する →](https://note.com/l_mrk/membership)

---

この記事は、フリーランス向け案件サイト「FreelanceDB」（合同会社Radineer）の運営者が書きました。
自分のスキルだと月いくらになるかは、[スキル別の単価の目安](https://radineer.asia/freelance/calculator?utm_source=zenn&utm_medium=article&utm_campaign=20260919-openclawclaude-codeai) で掲載中の案件の集計から確かめられます。
