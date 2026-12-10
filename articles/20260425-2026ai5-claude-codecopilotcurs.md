---
title: "【2026年12月】AIコーディングツール5つの技術比較｜Claude Code・Copilot・Cursor・Windsurf・Codeium"
emoji: "🤖"
type: "tech"
topics: ["ai", "claude", "github", "cursor", "mcp"]
published: true
---

AIコーディングツールは、1つに絞るより2つを組み合わせて使う方が向いています。インライン補完は GitHub Copilot か Cursor、複数ファイルにまたがる変更やターミナル作業を任せるのは Claude Code、という分け方が軸になります。個人やチームでどのツールを入れるか、どう組み合わせるかを決めるのに使えます。

各ツールの料金、使えるモデル、扱える文脈の長さは頻繁に変わるので、ここでは載せていません。各社の公式の料金ページとドキュメントで確かめてください。

## 判定：5つのツールを3段に分ける

評価には次の5つの軸を使いました。上の3つを重く見ています。

| 評価軸 | 見るもの |
|---|---|
| コード生成の質 | 補完や生成の質、文脈の読み取り |
| 開発の流れへの組み込み | エディタ、Git、ターミナルとのつながり |
| 文脈の理解 | プロジェクト全体の把握、大きなコードベースへの対応 |
| 費用に見合うか | 料金の形と得られるもの |
| 拡張のしやすさ | プラグイン、MCP、設定の自由度 |

| 段 | ツール | 位置づけ |
|---|---|---|
| Tier 1 | Claude Code、GitHub Copilot、Cursor | 日々の開発の中心に置く |
| Tier 2 | Windsurf、Codeium | 費用を抑えたい、既存のエディタを変えたくないときの候補 |

## Tier 1: Claude Code はターミナルで動くエージェント

Claude Code は Anthropic のコーディングエージェントで、エディタの拡張ではなく独立したプロセスとして動きます。ファイルの読み書き、Git の操作、コマンドの実行までを自分で順に進めます。

中で使う道具は次のとおりです。

| 道具 | 役割 |
|---|---|
| Read / Write / Edit | ファイルの読み書き |
| Bash | シェルのコマンドの実行 |
| Glob / Grep | コードベースの検索 |
| Agent | サブエージェントに調べ物を分けて任せる |

### CLAUDE.md でプロジェクトの決まりを渡す

プロジェクトの直下に `CLAUDE.md` を置くと、書いた規約や構成に沿って動きます。AI 向けの README と考えると分かりやすいです。

```bash
# インストールと初期セットアップ
npm install -g @anthropic-ai/claude-code
cd your-project
claude

# CLAUDE.mdでプロジェクト設定を定義
cat > CLAUDE.md << 'EOF'
## プロジェクト概要
Next.js 15 + TypeScript + Prismaのフルスタックアプリ

## コーディング規約
- 関数コンポーネントのみ使用
- エラーハンドリングはResult型パターン
- テストはVitestで記述

## アーキテクチャ
- src/app/ — App Routerページ
- src/lib/ — ビジネスロジック
- prisma/ — DBスキーマ

## ビルド・テスト
- npm run dev — 開発サーバー起動
- npm run test — テスト実行
- npm run lint — リント実行
EOF
```

### フックで決まった処理を挟む

ツールを呼ぶ前後に、決めたコマンドを走らせられます。

```json
// settings.json — フック設定例
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash(git commit)",
        "command": "npm run lint && npm run typecheck"
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit",
        "command": "echo \"File modified: reviewing changes...\""
      }
    ]
  }
}
```

この例は考え方を示すもので、実際の設定の書き方とは違います。公式ドキュメントの形式では、`matcher` にはツール名を書き、その中の `hooks` の配列に `"type": "command"` と `command` を並べます。`Bash(git commit)` のように引数で絞る書き方は `matcher` では使えないので、コマンドの中身で判定するスクリプトを呼びます。使う版のドキュメントで形式を確かめてから書きます。

### Tier 1 に置く理由

- ファイルを探し、原因を見つけ、直し、テストを走らせるまでを続けて任せられる
- エディタを選ばず、どの環境とも組み合わせられる
- サブエージェントで複数の調べ物を同時に進められる

注意点は費用です。API の従量課金で使う場合は、やり取りが増えるほど費用も増えます。Claude の有料プランで使う場合も利用の上限があります。`/compact` で会話を圧縮するなど、文脈の量を意識して使います。

## Tier 1: GitHub Copilot は対応範囲の広い補完

Copilot は、対応するエディタと言語が広く、GitHub とのつながりが強いツールです。

### 補完の流れ

1. コンテキストの収集: 今のファイル、開いているタブ、import の情報を集める
2. プロンプトの組み立て: 集めた情報を LLM への入力に変える
3. 推論: サーバー側で補完の候補を作る
4. 絞り込み: 候補を並べ替える
5. 表示: 薄い文字でエディタに出す

結果はストリーミングで返り、タイプの邪魔をしないよう作られています。モデルは GPT 系だけでなく Claude や Gemini も選べるようになっています。

```bash
# CLIでのCopilot利用
gh auth login
gh extension install github/gh-copilot

# ターミナルからCopilotに質問
gh copilot suggest "dockerでNode.js 22のマルチステージビルドを書いて"
gh copilot explain "git rebase -i HEAD~5"
```

gh の拡張としての Copilot は、GitHub が別の Copilot CLI への移行を案内しています。入れる前に公式ドキュメントで今の入れ方を確かめます。

```json
{
  "github.copilot.enable": {
    "*": true,
    "yaml": true,
    "markdown": true,
    "plaintext": false
  },
  "github.copilot.chat.localeOverride": "ja",
  "github.copilot.advanced": {
    "inlineSuggestCount": 3
  }
}
```

`inlineSuggestCount` のような細かい設定は版によって名前が変わります。公式の設定一覧にあるものだけを使います。

### Tier 1 に置く理由

- VS Code、JetBrains、Neovim、Xcode などに対応している
- PR の作成、コードレビュー、Issue の対応まで GitHub の中で回せる
- チャットとエージェントのモードを切り替えられる
- Issue を割り当てると、エージェントが実装して PR を作る機能がある

補完の質を上げるには、関数の上に意図をコメントで書いてからコードを書き始めます。

## Tier 1: Cursor は AI 前提で作り直したエディタ

Cursor は VS Code をもとに作られたエディタで、プロジェクトを開くとファイル群を裏で索引にし、意味で検索できるようにします。この索引で、関数の使われている場所、ファイル間の依存、変更の影響の範囲を踏まえた提案が出ます。

### MCP で外部の道具につなぐ

MCP は、AI と外部の道具をつなぐ共通の決まりです。データベースや GitHub を AI から直接読めるようになります。

```json
// .cursor/mcp.json — MCP設定例
{
  "mcpServers": {
    "database": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-postgres"],
      "env": {
        "DATABASE_URL": "postgresql://localhost:5432/mydb"
      }
    },
    "github": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

DB の接続文字列はこのファイルに直接書かず、環境変数から読ませます。

### プロジェクトの決まりを書く

```bash
# .cursorrulesでプロジェクトルールを定義
cat > .cursorrules << 'EOF'
# Cursor Rules

## 技術スタック
- TypeScript strict mode
- React 19 + Server Components
- Tailwind CSS v4
- Drizzle ORM

## コーディング規約
- named exportのみ（default export禁止）
- エラーはneverthrowのResult型で処理
- コンポーネントはfunction宣言（アロー関数禁止）
- 日本語コメント可、変数名は英語
EOF
```

`.cursorrules` は古い置き方で、今の Cursor は `.cursor/rules` の下に決まりのファイルを分けて置く方式が中心です。

### Tier 1 に置く理由

- Composer のエージェントモードで、複数ファイルの変更を任せられる
- コードベース全体の索引を使った提案が出る
- 変更の案を差分で見てから当てられる
- Background Agent でクラウド上にタスクを任せられる

注意点は、VS Code とは別のアプリであることです。チームでそろえるなら全員が乗り換えることになり、VS Code の拡張がまれに動かないこともあります。

## Tier 2: Windsurf は費用と機能のつり合い

Windsurf は VS Code をもとにしたエディタで、Cascade というエージェントを組み込んでいます。AI との作業の履歴を Flows として残し、続きから作業できるようにしています。

Cascade は、指示を小さな作業に分け、エディタの情報を集め、計画を見せてから、ファイル操作やコマンドを順に実行します。

```bash
# インストール（macOS）
brew install --cask windsurf

# プロジェクト固有ルール
cat > .windsurfrules << 'EOF'
You are a senior TypeScript developer.
Always use strict TypeScript.
Prefer composition over inheritance.
Write tests for all public functions.
Use Zod for runtime validation.
EOF
```

Tier 2 に置く理由は、無料のプランで基本の補完が使え、Cascade で複数の手順の作業も任せられることです。エージェントの機能の作り込みは Cursor の方が進んでいます。

## Tier 2: Codeium はエディタを変えずに補完を足す

Codeium は Windsurf とは別に、VS Code や JetBrains などの拡張としても提供されています。今のエディタを変えずに補完を足したいときの候補です。エディタへの負荷を抑えた作りで、企業向けには社内に置いて動かす版があり、コードを社外に出せない環境でも使えます。

```bash
# セルフホスト版のデプロイ（Docker）
docker pull codeium/codeium-enterprise:latest

docker run -d \
  --name codeium-server \
  -p 8080:8080 \
  -e CODEIUM_API_KEY=your-key \
  -e CODEIUM_ALLOWED_DOMAINS="*.yourcompany.com" \
  codeium/codeium-enterprise:latest
```

イメージ名と環境変数は例です。社内に置く版の手順は、契約時に提供される資料に従います。

```json
{
  "codeium.enableConfig": {
    "*": true,
    "markdown": true
  },
  "codeium.enableSearch": true,
  "codeium.aggressiveShutdown": false
}
```

Tier 2 に置く理由は、無料でも補完が使え、VS Code、JetBrains、Neovim、Emacs と対応するエディタが広いことです。

## 中の動きの違い

### 文脈の集め方

| ツール | 集め方 | 索引の作り方 |
|---|---|---|
| Claude Code | ファイルを直接読み、Grep と Glob で探す | 前もって作らず、その都度探す |
| Copilot | エディタの中身と近くのファイル | 打つたびに集める |
| Cursor | 意味の索引と構文の解析 | 裏で作っておく |
| Windsurf | エディタでの操作の記録と Flows | 両方を組み合わせる |
| Codeium | エディタの中身とリポジトリの索引 | 裏で作っておく |

Claude Code は索引を持たない代わりに、必要なファイルをその場で探して読み込みます。Cursor は索引があるので、似た実装を探すような検索が速く返ります。Copilot は開いているファイルとその近くを中心に集めます。

### エージェントの動き方

Claude Code は、道具を選んで使い、結果を見て次の道具を選ぶ、という繰り返しで動きます。

```
ユーザー指示
  → LLM推論（ツール選択）
    → Read/Edit/Bash等のツール実行
      → 結果をLLMにフィードバック
        → 次のツール選択... (ループ)
```

各手順で人が承認するか自動で通すかを決められ、何が起きているかを追いやすい作りです。

Cursor の Composer は、変更の計画を差分で先に見せ、確かめてからまとめて当てます。

```
ユーザー指示
  → 変更計画の生成（diff形式）
    → ユーザーが確認・承認
      → 一括適用
```

Copilot のエージェントは GitHub の流れに入っていて、Issue から実装と PR の作成までを進めます。

## 比較表

### 基本の仕様

| 項目 | Claude Code | GitHub Copilot | Cursor | Windsurf | Codeium |
|---|---|---|---|---|---|
| 段 | Tier 1 | Tier 1 | Tier 1 | Tier 2 | Tier 2 |
| 形 | CLI、デスクトップ、Web | エディタの拡張と CLI | 独立したエディタ | 独立したエディタ | エディタの拡張 |
| もとのエディタ | なし | VS Code など | VS Code をもとに作成 | VS Code をもとに作成 | VS Code など |
| 無料プラン | なし | 制限つきであり | 制限つきであり | あり | あり |
| モデル | Claude のモデル | 複数から選ぶ | 複数から選ぶ | 独自と外部 | 独自 |

### 機能

| 機能 | Claude Code | GitHub Copilot | Cursor | Windsurf | Codeium |
|---|---|---|---|---|---|
| インライン補完 | ✕ | ◎ | ◎ | ◎ | ◎ |
| チャット | ◎ | ○ | ◎ | ○ | ○ |
| エージェント実行 | ◎ | ○ | ◎ | ○ | △ |
| 複数ファイルの編集 | ◎ | ○ | ◎ | ○ | △ |
| Git との連携 | ◎ | ◎ | ○ | ○ | △ |
| ターミナル操作 | ◎ | △ | ○ | ○ | ✕ |
| コードベースの理解 | ◎ | ○ | ◎ | ○ | ○ |
| 決まりのファイル | ◎ CLAUDE.md | ○ | ◎ | ○ | △ |
| MCP | ◎ | △ | ◎ | △ | ✕ |
| オフライン | ✕ | ✕ | ✕ | ✕ | ✕ |
| セキュリティ | ○ | ◎ | ○ | ○ | ◎ 社内に置ける |

### 場面ごとの選び方

| 場面 | 向くツール | 理由 |
|---|---|---|
| 新しいプロジェクトの立ち上げ | Cursor、Claude Code | エージェントで雛形を速く作れる |
| 既存コードの保守と改修 | Claude Code | 必要なファイルを自分で探して読む |
| 日々のコーディング | Copilot、Cursor | インライン補完が速い |
| コードレビュー | Claude Code、Copilot | Git との連携と差分の読み取り |
| 無料で始める | Codeium、Windsurf | 無料のプランで補完が使える |
| チームへの導入 | Copilot | 管理機能とセキュリティ |
| コードを社外に出せない | Codeium | 社内に置ける版がある |

## 組み合わせの型

### Claude Code と Cursor

```
日常のコーディング → Cursor（エディタ内AI補完+Composer）
大規模リファクタリング → Claude Code（ターミナルからエージェント実行）
コードレビュー → Claude Code（/review コマンド）
```

エディタの中で済む作業は Cursor、プロジェクトをまたぐ変更や Git 操作を含む作業は Claude Code に回します。

### Copilot と Claude Code

```
インライン補完 → Copilot（タブキーでサクサク）
設計・実装の相談 → Claude Code（対話型で深い議論）
PR作成・レビュー → Copilot（GitHub統合）
```

書く速さを上げるのが Copilot、設計を詰めるのが Claude Code です。

### Windsurf と Copilot

```
メインエディタ → Windsurf（無料のCascadeエージェント）
GitHub連携 → Copilot（PR・Issueのワークフロー）
```

固定費を抑えつつ、GitHub での作業の流れは Copilot で保ちます。

## 使い方の例

### 個人開発で Claude Code を使う

```bash
# Claude Code内で自然言語で指示

# サブエージェントを活用した並列調査
> このリポジトリのAPI全エンドポイントのレスポンス型を一覧化して

# テスト駆動開発
> src/lib/billing.tsに月額課金の日割り計算ロジックを追加して。
> 先にテストを書いてから実装して。

# Git操作もそのまま
> 今の変更をレビューして、問題なければコミットして
```

### チームで Copilot の決まりを共有する

```bash
# 共通の設定をリポジトリに配置
cat > .github/copilot-instructions.md << 'EOF'
## チームルール
- TypeScript strictモードを使用
- エラーメッセージは日本語
- APIレスポンスは必ず型定義
- テストカバレッジ80%以上を維持
- Result型パターンでエラーハンドリング
EOF
```

`.github/copilot-instructions.md` に書いた決まりは、リポジトリの全員の Copilot に効きます。

## 導入でよくある失敗

### 全員に同じツールを使わせる

Vim を使う人に Cursor を使わせても、効率は上がりません。lint、フォーマッタ、テストの基準はそろえ、AI ツールは各自に選ばせます。

### AI の出力を確かめずにマージする

AI のコードは正しく見えても、端の条件や性能の問題を含むことがあります。人が書いたコードと同じレビューを通します。

```bash
# AI生成コードのレビューチェックリスト
# □ エッジケースのテストがあるか
# □ エラーハンドリングは適切か
# □ セキュリティ上の問題はないか（インジェクション等）
# □ 既存コードとの一貫性は保たれているか
# □ 不要な依存パッケージが追加されていないか
# □ 型安全性は担保されているか
```

### 費用を見張らない

従量課金のツールを上限なしで使うと、想定外の請求が来ます。月ごとの利用量を見える形にし、予算の上限を決めます。Claude Code では `/compact` の活用や、サブエージェントに任せる範囲の調整が効きます。

## 選び方の流れ

| 問い | 答え | 選ぶもの |
|---|---|---|
| チームか個人か | チーム | GitHub Copilot Business を基本にし、リード役には Claude Code を足す |
| エディタにこだわりがあるか | VS Code か JetBrains のまま | GitHub Copilot か Codeium |
| 同上 | 新しいエディタでもよい | Cursor |
| 同上 | ターミナル中心 | Claude Code |
| 予算 | 無料で始めたい | Codeium か Windsurf |
| 同上 | 月額の定額でよい | Copilot か Cursor |
| 同上 | 従量課金か上位のプランでもよい | Claude Code |

軸にするのは Claude Code と Cursor、または Claude Code と Copilot の組み合わせです。インライン補完の速さは Copilot と Cursor が上で、複数の手順をまたぐ作業は Claude Code が向いています。まず無料で試せるもので自分の作業に合うかを見てから、有料のプランに移ります。

## この記事で言えないこと

- 料金、使えるモデル、扱える文脈の長さは載せていません。変わりやすいので、各社の公式ページで確かめてください。
- 段分けと記号の評価は書き手の見立てで、同じ課題で測った比較ではありません。
- 中の動きは各社の公開情報をもとにした説明で、内部の実装を確かめたものではありません。
- ツールの機能は頻繁に変わります。書いた時点から機能が増えたり名前が変わったりしている場合があります。

---

この記事は、フリーランス向け案件サイト「FreelanceDB」（合同会社Radineer）の運営者が書きました。
生成AIを使う業務委託の案件は、[生成AIのフリーランス案件](https://radineer.asia/freelance/search?q=%E7%94%9F%E6%88%90AI&utm_source=zenn&utm_medium=article&utm_campaign=20260425-2026ai5-claude-codecopilotcurs) にまとめています。
