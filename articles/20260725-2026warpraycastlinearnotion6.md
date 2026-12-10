---
title: "開発生産性ツール比較：Warp・Raycast・Linear・Notionなど6本のアーキテクチャ"
emoji: "🤖"
type: "tech"
topics: ["development", "ai"]
published: true
---

個人の開発環境に入れるなら、ターミナルは Warp、ランチャーは Raycast です。チームのタスク管理は Linear、設計文書や知識の置き場は Notion に分けます。Arc は開発が縮小しており、Fig は独立サービスとして終了しているので、新しく選ぶ候補からは外します。
開発環境やチームのツールを入れ替えるときに、各ツールの内部の作りと API から向き不向きを判断するための比較です。

---

## 評価基準

次の5つの軸で見て、Tier を決めています。

| 評価軸 | 内容 | 重み |
|--------|------|------|
| 即戦力度 | 導入翌日から恩恵が出るか | 高 |
| AI統合 | AI機能の実用度・精度 | 高 |
| チーム展開 | チームで展開しやすいか | 中 |
| コスト効率 | 価格に見合うROIがあるか | 中 |
| 継続率 | 半年後も使い続けているか | 高 |

継続率を重く見ているのは、話題のツールでも使われなくなれば導入の手間が無駄になるからです。

---

## Tier 1: 必須級

### 1. Warp — AIターミナルの技術的設計

Warp は、エラーの調査をAIに任せたい人がまず入れるターミナルです。Rust で書かれており、従来のターミナルとの違いは**GPUによる描画**と**ブロック単位の入出力の管理**にあります。

#### アーキテクチャの特徴

Warp の描画エンジンは、ターミナルとしては珍しく GPU で描画します。大量のログや長いコマンド出力でもスクロールが滑らかです。

Warp の中心は**ブロック**です。従来のターミナルは入出力をバイトの流れとして扱いますが、Warp はコマンドの入力とその出力を1つのブロックとしてまとめて管理します。ブロックがあるので、次のことができます。

- ブロック単位での検索・フィルタリング
- ブロックをURLとして共有（Warp Drive）
- AIコンテキストとして特定ブロックを渡す

AIのコマンド生成は、プロンプトとコマンド履歴を整理してモデルに渡す作りで、Claude・GPT・Gemini などのモデルを選べます。

#### セットアップとワークフロー自動化

```bash
# Warpのインストール
brew install --cask warp

# Warp Driveでチームワークフローを管理
warp workflow list
warp workflow sync --team your-team-id

# AIコマンド生成の例（Command Palette → "#" で起動）
# 入力: "mainにマージ済みのローカルブランチを全て削除"
# 生成結果:
git branch --merged main | grep -v '^\*\|main\|master' | xargs git branch -d

# Warpワークフロー定義ファイル（YAML形式）
# ~/.warp/workflows/deploy-staging.yaml
name: Deploy to Staging
command: |
  git pull origin main &&
  npm run build &&
  npm run deploy:staging
description: ステージング環境へのデプロイ
tags: [deploy, staging]
```

#### 技術的な深掘り：AIコンテキスト渡しの仕組み

Warp はエラーを調べるとき、エラーメッセージだけでなく**実行したコマンド、標準出力、標準エラー、直前のコマンド履歴**をまとめてAIに渡します。エラーメッセージだけをチャットに貼るより、どの操作の流れで起きたかを踏まえた答えが返りやすくなります。

```bash
# エラー発生時のWarp AIコンテキスト構造（概念図）
# コマンド出力ブロックを右クリック → "Debug with AI" で以下が自動送信される
#
# {
#   "command": "npm run build",
#   "exit_code": 1,
#   "stdout": "...",
#   "stderr": "Module not found: Error: Can't resolve './utils/helper'",
#   "recent_commands": ["git checkout feature/new-ui", "npm install", "npm run build"],
#   "shell": "zsh",
#   "cwd": "/Users/dev/my-project"
# }
#
# この構造化コンテキストにより、AIは「どの操作の流れで発生したか」を把握した上で回答できる

# 通常の使い方
git checkout feature/new-ui
npm install
npm run build  # ← エラーが出たらそのブロックを右クリック → Debug with AI
```

---

### 2. Raycast — 拡張可能なランチャーのアーキテクチャ

Raycast は、キーボードから日常の操作をまとめて呼び出したい人に向くランチャーです。Spotlight の代わりというより**拡張機能のプラットフォーム**として作られており、Node.js ベースの Extensions API で、TypeScript で書いた拡張機能が隔離された環境で動きます。

#### Extensions APIの設計

Raycast の拡張機能は React のコンポーネントとして書き、List・Grid・Form・Detail といった画面の部品を宣言的に並べます。拡張機能は Raycast 本体とは別の Node.js のプロセスで動き、プロセス間通信でやり取りします。

Script Commands はもっと簡単な形式で、shebang と決まった形のコメントを持つスクリプトを、そのまま Raycast のコマンドとして実行できます。

```bash
#!/bin/bash
# Required parameters:
# @raycast.schemaVersion 1
# @raycast.title Git Branch Switcher (fzf)
# @raycast.mode fullOutput
# @raycast.packageName Git Utils
# @raycast.description fzfでブランチを選択してチェックアウト

# fzfが必要: brew install fzf
branch=$(git branch | sed 's/\* //' | fzf --prompt="Branch: ")
if [ -n "$branch" ]; then
  git checkout "$branch"
  echo "Switched to: $branch"
fi
```

```python
#!/usr/bin/env python3
# Required parameters:
# @raycast.schemaVersion 1
# @raycast.title Epoch to JST
# @raycast.mode inline
# @raycast.argument1 { "type": "text", "placeholder": "Epoch timestamp" }

import sys
from datetime import datetime, timezone, timedelta

epoch = int(sys.argv[1])
jst = timezone(timedelta(hours=9))
dt = datetime.fromtimestamp(epoch, tz=jst)
print(dt.strftime("%Y-%m-%d %H:%M:%S JST"))
```

#### Deeplink・Handoffプロトコル

Raycast は URL スキームを持ち、`raycast://extensions/{author}/{name}/{commandName}?arguments=...` の形でコマンドを外から起動できます。CI の通知から Raycast のコマンドを起動するといった使い方ができます。

#### 特に実用的なユースケース

- Clipboard History で過去のコピー履歴を呼び出す
- Snippets で短い合言葉を打ち、PRのテンプレートを展開する
- Window Management で外付けモニターへのウィンドウ移動をキーボードだけで済ませる
- Raycast AI で選んだテキストを要約・翻訳・コード説明する

---

### 3. Linear — イベント駆動PMツールのAPI設計

Linear は、チームのタスクとバグを GitHub と結び付けて管理したいときの第一候補です。GraphQL API を中心に作られており、Issue・Project・Cycle・Roadmap のすべてを GraphQL で操作できます。Webhook は Issue の作成・更新・コメントなどのイベントを HTTPS のエンドポイントへ POST で送ります。

#### GitHub統合の内部動作

Linear の GitHub 連携は、OAuth App と GitHub の Webhook の組み合わせで動きます。プルリクエストのタイトルかブランチ名に `LIN-123` を含めると、Linear はその Issue に結び付けてステータスを更新します。

```yaml
# .github/workflows/linear-sync.yml
name: Linear Issue Auto-Update
on:
  pull_request:
    types: [opened, synchronize, closed]

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - name: Update Linear Issue Status
        uses: linear/linear-github-action@v1
        with:
          api-key: ${{ secrets.LINEAR_API_KEY }}
          # PRタイトルに "LIN-123" が含まれていれば自動でIssueを更新
          # PRオープン時 → In Progress
          # PRマージ時 → Done
```

#### Linear SDK でのプログラマティック操作

```typescript
import { LinearClient } from '@linear/sdk';

const client = new LinearClient({ apiKey: process.env.LINEAR_API_KEY! });

// Slackアラートから自動でバグチケットを作成
async function createBugFromAlert(alert: {
  title: string;
  timestamp: string;
  body: string;
  severity: string;
}) {
  const teams = await client.teams();
  const engineeringTeam = teams.nodes.find(t => t.key === 'ENG');
  if (!engineeringTeam) throw new Error('Engineering team not found');

  const issue = await client.createIssue({
    teamId: engineeringTeam.id,
    title: `[Alert] ${alert.title}`,
    description: `## 発生日時\n${alert.timestamp}\n\n## 詳細\n${alert.body}`,
    priority: alert.severity === 'critical' ? 1 : 2, // 1=Urgent, 2=High
  });

  return issue.issue;
}

// Webhook: IssueがDoneになったらSlack通知
export async function handleLinearWebhook(req: Request) {
  const event = await req.json();

  if (event.action === 'update' && event.data.state?.name === 'Done') {
    await notifySlack({
      channel: '#deployments',
      text: `✅ ${event.data.title} が完了しました`,
    });
  }
}
```

#### アーキテクチャ上の強み：楽観的UIアップデート

Linear のデータモデルは**楽観的UIアップデート**を前提に作られています。クライアント側にキャッシュを持ち、操作の結果を先に画面へ出してからサーバーと同期します。サーバーの応答を待ってから画面を更新する作りより、操作のたびの待ちが短くなります。

---

## Tier 2: 推奨

### 4. Arc Browser — Chromiumフォーク上の革新的UX

Arc は今も使えますが、新しくメインのブラウザにするのは勧めません。Chromium をもとに、用途別にタブをまとめる **Spaces**、画面を縦に分ける **Split View**、サイトごとに CSS や JS を足す **Boosts** を独自に作ったブラウザです。

#### 開発は縮小している

The Browser Company は Arc の機能開発を縮小し、新しいプロジェクト「Dia」に人を移しています。Arc は使えますが、機能の追加はほとんど止まっており、長く使うブラウザとしては続くかどうかの不安があります。

#### BoostsによるサイトカスタマイズAPI

Boosts は Chromium の拡張機能とは別の、Arc 独自の軽いカスタマイズ機能です。サイトごとに CSS や JS を差し込め、設定は Arc のローカルストレージに保存されます。

```css
/* ArcのBoost: GitHubをより読みやすくするCSS */
/* Arc → Boost → New Boost for github.com で適用 */

/* コードブロックのフォント改善 */
.highlight, pre, code {
  font-family: 'JetBrains Mono', 'Fira Code', monospace !important;
  font-size: 13px !important;
  line-height: 1.6 !important;
}

/* サイドバーの幅を広げる */
.Layout-sidebar {
  width: 320px !important;
}

/* コメント欄の縦幅を確保 */
.timeline-comment-group {
  max-width: 100% !important;
}
```

```javascript
// ArcのBoost（JS）: GitHubのPRページでキーボードショートカットを追加
// Cmd+Shift+A でApprove、Cmd+Shift+R でRequest Changesを即実行

document.addEventListener('keydown', (e) => {
  if (e.metaKey && e.shiftKey) {
    if (e.key === 'A') {
      document.querySelector('[value="approve"]')?.click();
    } else if (e.key === 'R') {
      document.querySelector('[value="request_changes"]')?.click();
    }
  }
});
```

---

### 5. Notion — ブロックベースのドキュメントエンジン

Notion は、設計文書やオンボーディング資料のように、動きの少ない知識をまとめる場所に向きます。データはブロックの木構造として JSON で表され、API は paragraph・heading・code・table などすべてのブロックを作成・取得・更新・削除できる REST の作りです。

#### Notion APIによるリリースノート自動化

```javascript
const { Client } = require('@notionhq/client');
const notion = new Client({ auth: process.env.NOTION_TOKEN });

// git logから取得したコミット一覧をNotionページに自動記録
async function createReleaseNote(version, commits) {
  return await notion.pages.create({
    parent: { database_id: process.env.RELEASE_DB_ID },
    properties: {
      'バージョン': {
        title: [{ text: { content: version } }]
      },
      'リリース日': {
        date: { start: new Date().toISOString().split('T')[0] }
      },
      'ステータス': {
        select: { name: 'リリース済み' }
      }
    },
    children: [
      {
        object: 'block',
        type: 'heading_2',
        heading_2: {
          rich_text: [{ text: { content: '変更内容' } }]
        }
      },
      ...commits.map(commit => ({
        object: 'block',
        type: 'bulleted_list_item',
        bulleted_list_item: {
          rich_text: [{ text: { content: `${commit.hash.slice(0,7)} ${commit.message}` } }]
        }
      }))
    ]
  });
}
```

#### LinearとNotionの使い分け

Linear と Notion は、どちらか一方ではなく両方を使い分けます。得意な領域が違います。

| 用途 | 推奨ツール |
|------|------------|
| タスク・バグトラッキング | Linear |
| 設計ドキュメント・ADR | Notion |
| スプリント管理 | Linear |
| オンボーディング資料 | Notion |
| 動的なプロジェクト進捗 | Linear |
| 静的な知識ベース | Notion |

---

## Tier 3: 選択型

### 6. Fig → Amazon Q Developer CLI

Fig は新しく入れる必要はありません。ターミナルの補完ツールとして注目されましたが、**AWS が買収したあと、独立サービスとしては終了**しました。機能は Amazon Q Developer CLI に引き継がれています。

#### Amazon Q Developer CLIの技術的特徴

Amazon Q CLI は、**Language Server Protocol の考え方をコマンドラインに当てはめた**作りです。どのフラグやサブコマンドがあるかというコマンドの定義を機械が読める形で持ち、それをもとに補完の候補を出します。

```bash
# Amazon Q Developer CLIのインストール
brew install --cask amazon-q

# ログイン（AWSアカウントまたはBuilder IDで認証）
q login

# AI補完の有効化
q integrations install dotfiles
source ~/.zshrc

# AIチャット機能の使用例
q chat "このDockerfileを本番環境向けに最適化してほしい"

# コードの説明
q explain --code "SELECT * FROM users JOIN orders ON users.id = orders.user_id WHERE orders.created_at > NOW() - INTERVAL 30 DAY"
```

**Warpを使っている場合は基本的に不要**

Warp にはAIの補完が入っているので、Warp を使うならターミナルの補完ツールを別に入れる必要はありません。Warp を使わない場合は、次のどちらかで足ります。

```bash
# 選択肢1: zsh-autosuggestions（シンプルで軽量）
brew install zsh-autosuggestions
echo 'source $(brew --prefix)/share/zsh-autosuggestions/zsh-autosuggestions.zsh' >> ~/.zshrc

# 選択肢2: carapace-sh（240以上のCLIコマンドに対応する補完エンジン）
brew install carapace
echo 'source <(carapace _carapace)' >> ~/.zshrc
```

---

## 全ツール比較テーブル

### 基本情報比較

| ツール | カテゴリ | 無料プラン | AI機能 | Mac専用 | チーム対応 | Tier |
|--------|----------|------------|--------|---------|------------|------|
| **Warp** | AIターミナル | ◎ 充実 | ◎ AIコマンド生成 | Mac/Linux | ○ Warp Drive | **Tier 1** |
| **Raycast** | ランチャー | ◎ ほぼ全機能 | ○ AI拡張 | Mac専用 | △ 個人中心 | **Tier 1** |
| **Linear** | PM | △ 制限あり | ○ AI優先付け | 全OS | ◎ 設計から | **Tier 1** |
| **Notion** | ワークスペース | ○ 制限あり | ○ Notion AI | 全OS | ○ 権限管理 | **Tier 2** |
| **Arc** | ブラウザ | ◎ 完全無料 | △ 限定的 | Mac専用 | ✕ | **Tier 2** |
| **Fig/Amazon Q** | CLI補完 | ○ 無料枠あり | ○ Q AI | 全OS | △ AWS前提 | **Tier 3** |

### 機能別マトリクス

| 機能 | Warp | Raycast | Linear | Notion | Arc | Amazon Q |
|------|------|---------|--------|--------|-----|----------|
| AIアシスト | ◎ | ○ | ○ | ○ | △ | ○ |
| キーボード中心設計 | ◎ | ◎ | ◎ | ○ | ○ | △ |
| GitHub統合 | △ | ○ | ◎ | △ | △ | ○ |
| オフライン動作 | ○ | ◎ | ✕ | △ | ○ | △ |
| API・自動化 | △ | ○ Script | ◎ | ◎ | ✕ | ○ |
| カスタマイズ性 | ○ | ◎ | ○ | ◎ | ○ Boost | △ |
| チームコラボ | ○ | △ | ◎ | ◎ | ✕ | △ |
| 学習コスト | 低 | 低 | 中 | 中〜高 | 中 | 低 |

有料プランの料金は変わるので、各社の料金ページで見ます。

---

## ツール間連携の実装パターン

### LinearとNotionの自動連携

Linear と Notion を組み合わせると、Issue を作ったときに RFC の文書を自動で作れます。Linear の Webhook を API ルートで受け、Notion API に渡す構成です。

```typescript
// Linear Webhook → API Route → Notion API
import { LinearClient } from '@linear/sdk';
import { Client as NotionClient } from '@notionhq/client';

const notion = new NotionClient({ auth: process.env.NOTION_TOKEN });
const linear = new LinearClient({ apiKey: process.env.LINEAR_API_KEY! });

export async function handleLinearWebhook(req: Request) {
  const event = await req.json();

  // "needs-rfc" ラベルが付いたIssue作成時のみ処理
  if (event.action === 'create' && event.data.labelNames?.includes('needs-rfc')) {
    const notionPage = await notion.pages.create({
      parent: { database_id: process.env.RFC_DATABASE_ID! },
      properties: {
        '機能名': { title: [{ text: { content: event.data.title } }] },
        'Linear URL': { url: event.data.url },
        'ステータス': { select: { name: 'ドラフト' } },
      }
    });

    // LinearのIssueにNotionページURLをコメントで自動追加
    await linear.createComment({
      issueId: event.data.id,
      body: `RFC ドキュメントを作成しました: ${notionPage.url}`,
    });
  }

  return new Response(JSON.stringify({ ok: true }), { status: 200 });
}
```

### dotfilesで環境を再現可能にする

新しい Mac や別のマシンで開発環境をすぐ再現するには、dotfiles に Brewfile を入れておきます。

```bash
#!/bin/bash
# install.sh — 新しいMacで環境を再現するセットアップスクリプト
set -e

# Homebrewのインストール
if ! command -v brew &> /dev/null; then
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
fi

# Brewfileからツールをインストール
brew bundle --file="$(dirname "$0")/Brewfile"

# シンボリックリンク作成
for file in .zshrc .gitconfig .gitignore_global; do
  ln -sf "$(pwd)/$file" "$HOME/$file"
done

echo "Done! Open Warp and Raycast to get started."

# Brewfile の抜粋
# cask "warp"
# cask "raycast"
# brew "fzf"
# brew "zsh-autosuggestions"
# brew "gh"  # GitHub CLI
# brew "carapace"
```

---

## ツールの流れ

### AIは後付けでなく中心の機能になった

Warp のようなターミナルから Linear のような PM ツールまで、AIの機能が中心の部品として作られています。コマンド生成・要約・優先度付けといったAIの機能が、API からも使えるようになっています。

### ツールの間を行き来しない作りが競争の軸になった

Linear と GitHub、Notion と Slack の連携が深まり、ツールを切り替えずに済むことが選ぶ理由になっています。Linear・GitHub・Slack の3つをつなぐ組み合わせがよく使われます。

### Chromium をフォークする戦略は続けるのが難しい

Arc の開発縮小が示すように、Chromium をフォークして独自の操作感を作る戦略は、長く保守する手間が大きくなります。The Browser Company の「Dia」はAIを前提にした作りに切り替えています。

---

## 入れる順番

1. **Warp**：ターミナル。無料で始められ、エラーの調査とコマンド生成をAIに任せられる
2. **Raycast**：ランチャー。Script Commands と Clipboard History だけでも日々の操作が減る
3. **Linear または Notion**：チームとタスクが中心なら Linear、個人と文書が中心なら Notion

ターミナルの補完が目的なら Warp、コマンドラインのAIアシスタントが目的なら Amazon Q Developer CLI を選びます。Arc を使っている場合は、Chromium 系の別のブラウザへいつでも移れるようにしておきます。

## この記事で言えないこと

- 各ツールの速さや精度は測っていません。Tier は内部の作りと公開されている機能から決めたものです。
- 料金・無料プランの制限・選べるモデルはよく変わるので、表には入れていません。
- Arc と Fig の状況は、この記事を書いた時点のものです。

---

この記事は、フリーランス向け案件サイト「FreelanceDB」（合同会社Radineer）の運営者が書きました。
生成AIを使う業務委託の案件は、[生成AIのフリーランス案件](https://radineer.asia/freelance/search?q=%E7%94%9F%E6%88%90AI&utm_source=zenn&utm_medium=article&utm_campaign=20260725-2026warpraycastlinearnotion6) にまとめています。
