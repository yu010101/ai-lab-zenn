---
title: "Claude Code・GitHub Copilot・Cursor・Windsurf・Codeiumの内部動作と選び方"
emoji: "🤖"
type: "tech"
topics: ["ai", "claudecode", "githubcopilot", "cursor", "aiagent"]
published: true
---

最初の1本は既存のIDEにそのまま乗る GitHub Copilot にし、リポジトリ全体に及ぶ作業には Claude Code か Cursor を足す組み合わせが、仕組みの違いから見て無駄の少ない構成です。Claude Code はツール呼び出しを繰り返すエージェントループ、Copilot はエディタに差し込む補完エンジンで、得意な作業がはっきり分かれます。
Claude Code・GitHub Copilot・Cursor・Windsurf・Codeium から、チームや個人で使うツールを選ぶ人のための比較です。

## 評価の軸は5つ

1. **エージェント能力**: 単発の補完で終わるか、複数ファイルを横断して自律的にタスクを完遂できるか
2. **コンテキスト理解力**: リポジトリ全体やドキュメント、設定ファイルをどこまで読み込んで反映するか
3. **統合方式の柔軟性**: 特定IDEロックインか、既存環境に乗せられるか、CLI/ターミナルから使えるか
4. **アーキテクチャの透明性**: ツール内部の動作モデル（ツール呼び出しループ、インデックス方式など）がどれだけ公開・把握可能か
5. **料金対効果**: 無料枠の実用性、有料プランの価格帯

この5つを合わせて「Tier1=必須級」「Tier2=推奨」「Tier3=選択型/ニッチ」に分けます。

## Tier 1: 必須級

### Claude Code — ターミナル常駐型の自律エージェント

Claude Code は**CLIそのものがエージェントループになっている**設計です。VS Code や JetBrains の拡張としても使えますが、中心はターミナルに常駐してリポジトリ全体を読み、計画を立て、複数ファイルを編集し、テストを実行し、必要なら git のコミットまで行うループです。

#### 内部動作: エージェントループとツール呼び出し

Claude Codeは内部的に「ユーザー入力 → モデル推論 → ツール呼び出し（Read/Edit/Bash等） → 結果をコンテキストに追加 → 再推論」というループを、タスクが完了するまで繰り返します。Anthropic の Messages API にある`tool_use`ブロックの仕組みを使ったループです。Claude API を直接使って同じループを組むと、次のようになります。

```python
import anthropic

client = anthropic.Anthropic()

tools = [
    {
        "name": "read_file",
        "description": "指定したファイルの内容を読み取る",
        "input_schema": {
            "type": "object",
            "properties": {"path": {"type": "string"}},
            "required": ["path"],
        },
    }
]

messages = [{"role": "user", "content": "src/api/auth.ts の実装を確認して"}]

while True:
    response = client.messages.create(
        model="claude-sonnet-5",
        max_tokens=4096,
        tools=tools,
        messages=messages,
    )
    if response.stop_reason != "tool_use":
        break
    # モデルがツール呼び出しを要求した場合、実行結果をmessagesに積んで再送する
    for block in response.content:
        if block.type == "tool_use":
            result = execute_tool(block.name, block.input)
            messages.append({"role": "assistant", "content": response.content})
            messages.append({
                "role": "user",
                "content": [{"type": "tool_result", "tool_use_id": block.id, "content": result}],
            })
```

Claude Codeはこの仕組みに加えて、`Read`・`Edit`・`Bash`・`Grep`などの標準ツール群と、タスクを委譲できる「サブエージェント」機構を持っています。サブエージェントは独立したコンテキストウィンドウで動くので、調査や大量のログの読み取りを本体の文脈から切り離せます。

#### CLAUDE.mdによるコンテキスト注入

プロジェクトルートに置く`CLAUDE.md`は、セッション開始時にコンテキストとして読み込まれます。プロジェクト固有の決まりを、毎回のセッションで守らせられます。

```bash
# インストール(npm経由)
npm install -g @anthropic-ai/claude-code

cd my-project
cat > CLAUDE.md << 'EOF'
# プロジェクトルール
- テストは `npm test` で実行し、必ずパスを確認してからコミットする
- API層の変更は src/api/ 配下のみ。DB直接操作は禁止
- コミットメッセージは Conventional Commits 形式
EOF

claude
```

#### Plan Modeの内部的な意味

Plan Mode は画面の表示が変わるだけでなく、**ツール呼び出しの権限そのものを変える**仕組みです。Plan Mode では`Edit`や`Bash`のような副作用のあるツールの実行が止められ、モデルは`Read`や`Grep`のような読み取り専用のツールだけで調査と計画を行います。大きなリファクタリングの前に、何を変えるつもりかをレビューできます。

```bash
# プランモードで着手前に実装方針をレビューさせる
claude --permission-mode plan "認証ミドルウェアをJWTベースに置き換えたい"
```

**向いている人**: リポジトリ全体に影響する大きめのタスク（マイグレーション、大規模リファクタ、複数ファイルを跨ぐ機能追加）を自動化したい人。ツールの実行権限を細かく制御したい人。

### GitHub Copilot — デファクトスタンダードの補完エンジン

GitHub Copilot は、最初に入れるAIコーディングツールとしてよく選ばれます。仕組みは Claude Code と根本から違い、**エディタに差し込む補完エンジン**として作られています。

#### 内部動作: FIM補完とRAG的コンテキスト取得

Copilot のインライン補完は、カーソル位置の前後のコードである prefix と suffix をモデルに渡す Fill-in-the-Middle 方式、略して FIM で動きます。さらに、開いているタブや最近編集したファイルから関連するスニペットを抜き出してプロンプトに足す「neighboring tabs」という仕組みを持っています。埋め込みによる検索ではなく、経験則で近くのファイルを選ぶ仕組みに近いものです。

Copilot Chat は別の経路で、リポジトリ全体を対象に検索拡張生成に近い処理を行い、関連ファイルをインデックスから取ってコンテキストに含めます。

```jsonc
// .vscode/settings.json
{
  "github.copilot.enable": {
    "*": true,
    "plaintext": false,
    "markdown": true
  },
  "github.copilot.chat.codeGeneration.useInstructionFiles": true
}
```

```markdown
<!-- .github/copilot-instructions.md -->
# このリポジトリ向けの指示
- TypeScriptのstrictモードを前提にコードを書く
- Reactコンポーネントは関数コンポーネント+hooksのみ
- 外部APIクライアントは src/lib/api-client.ts 経由で呼ぶこと
```

CLI版の`gh copilot suggest`は、シェルコマンドの生成に特化した軽量なラッパーで、同じモデルバックエンドを別インターフェースで提供しています。

```bash
gh copilot suggest "dockerで動いているコンテナの中に入ってログを確認したい"
```

**向いている人**: 最初に入れる1本を探している人。今のIDEを変えたくない人。

## Tier 2: 推奨

### Cursor — VS Codeフォークのエージェント統合IDE

Cursor は VS Code をフォークし、AIエージェントの機能をエディタの中心に置いた製品です。Copilot が既存のIDEへの追加なのに対し、Cursor はAIを前提に作られたIDEです。

#### 内部動作: コードベースインデックスとApplyモデル

Cursor の`@codebase`参照は、リポジトリ全体を小さな塊に分けてベクトル埋め込みを作り、クラウド上のベクトルインデックスに保存する仕組みです。チャットでは質問をベクトルにして似たものを探し、関連するコードの塊をコンテキストに入れます。検索拡張生成の標準的な作り方です。

```text
# ベクトル検索の概念的なイメージ（Cursor内部の簡略化モデル）
query_embedding = embed("リフレッシュトークンの有効期限切れ処理")
candidates = vector_index.search(query_embedding, top_k=20)
ranked = rerank(candidates, query_embedding)
context = build_context(ranked[:8])
```

もう一つの「Apply」は、モデルが作った差分を既存ファイルに当てるときに、単純な文字列置換ではなく**ファイル全体の構造を踏まえて差分をマージする**専用の小型モデルを通します。大きなファイルでも食い違いの少ない変更ができます。

```bash
# Cursorをインストール後、プロジェクトルートに .cursorrules を配置
cat > .cursorrules << 'EOF'
このプロジェクトはNext.js 15 + Tailwindを使用しています。
- サーバーコンポーネントを優先し、'use client'は本当に必要な場合のみ付与
- API Routesは app/api 配下、エラーハンドリングは共通のErrorResponse型を使う
EOF
```

```text
# Cursor Chat内での指示例
@codebase 既存のユーザー認証フローを調べて、リフレッシュトークンの
有効期限切れ処理を一元化するように修正して
```

**向いている人**: エディタそのものをAI中心に切り替えられる個人開発者。大きめの機能追加を自然言語の指示でまとめて作りたい人。

### Windsurf — Cascadeエージェントによる自律編集

Windsurf はAIを前提にした独自のIDEで、「Cascade」というエージェントがリポジトリ全体の文脈を持ったまま編集を進めます。

#### 内部動作: Flow ActionsとTrajectory

Cascade は、プロンプトへの1回の応答ではなく「Trajectory」という単位でタスクを扱います。コード編集、ターミナルでの実行、テスト結果の確認を一続きのステップとして記録し、失敗したステップがあれば前の段に戻って直そうとする、状態機械に近い作りです。テストが通るまでというゴールの条件にループを結び付けて、自動で続けられます。

```bash
# .windsurfrules をプロジェクトルートに配置
cat > .windsurfrules << 'EOF'
- Pythonはtype hintを必須とする
- 新規エンドポイント追加時は必ずpytestのテストケースも同時に作成
- マイグレーションファイルは手動編集禁止、alembic revisionコマンドのみ使用
EOF
```

```text
# Windsurf Cascade内での指示例
ユーザー登録APIのバリデーションエラーのレスポンス形式を
RFC 7807 (Problem Details) 準拠に変更して、既存のテストが
通ることを確認してから完了報告して
```

**向いている人**: エージェントに「テストが通るまで自走してほしい」タスクが多い人。

## Tier 3: 選択型/ニッチ

### Codeium — 軽量・無料枠重視の補完プラグイン

Codeium の会社は社名を Windsurf に変えており、IDE としての開発は Windsurf 側に集まっています。「Codeium」の名前は、VS Code・JetBrains・Vim/Neovim などのエディタに入れる軽い補完プラグインとして残っています。

中身は Copilot と同じ FIM 方式の補完エンジンに、開いているファイルや最近の編集履歴をローカルで集める処理を足したものです。Cursor や Windsurf のようなリポジトリ全体のベクトルインデックスや、複数ステップのエージェントループは持っていません。

```jsonc
// settings.json
{
  "codeium.enableConfig": {
    "*": true
  },
  "codeium.enableChat": true
}
```

**向いている人**: 個人開発でコストをかけたくない人。既存エディタに最小限のプラグインだけ追加したい人。

## 全ツール比較表

| 項目 | Claude Code | GitHub Copilot | Cursor | Windsurf | Codeium |
|---|---|---|---|---|---|
| 提供形態 | CLI常駐+IDE拡張 | IDE拡張(多数対応) | VS Codeフォーク独自IDE | 独自IDE(Cascade) | IDE拡張(軽量) |
| コンテキスト取得方式 | ツール呼び出しループ+サブエージェント | FIM+近傍タブ+疑似RAG | ベクトル埋め込みインデックス | Trajectory状態管理 | FIM+ローカル履歴 |
| エージェント自律度 | 高(マルチファイル・CI連携) | 中(Chat/Agentモードで向上中) | 高(Composer/Agent) | 高(Cascade) | 低〜中(主に補完+チャット) |
| 設定ファイル | CLAUDE.md | copilot-instructions.md | .cursorrules | .windsurfrules | 限定的 |
| 既存IDEへの乗せ替え | 不要(拡張あり) | 不要 | 必要(IDE移行) | 必要(IDE移行) | 不要 |
| 無料枠 | 限定的 | 個人向け無料枠あり | トライアルあり | トライアルあり | 実用的な無料枠 |

料金と無料枠の条件は各社ともよく変わるので、導入前に公式サイトで見ます。

## ユースケース別の選び方

### 個人開発
まず**GitHub Copilot**を土台にし、大きめの機能をまとめて組みたいときだけ**Claude Code**か**Cursor**を使う二段構えにすると、費用を抑えられます。無料枠で試すなら**Codeium**もあります。

### チーム開発
**GitHub Copilot Business/Enterprise**で全員の土台をそろえ、権限管理と監査ログを一か所にまとめます。そのうえで、リファクタリングや横断的な修正には**Claude Code**を GitHub Actions の CI に組み込み、プルリクエストの最初のレビューを自動にします。エディタの移行を受け入れられるチームなら、Cursor や Windsurf で機能開発を速められます。

各ツールが内部で何をしているかを知っておくと、挙動が期待と違うときに原因を探しやすくなります。

## この記事で言えないこと

- 補完やエージェントの精度・速さは測っていません。比較は公開されている仕様と仕組みの違いによるものです。
- 各ツールの内部の作りは公式の説明から読み取れる範囲で、非公開の部分は含みません。
- 料金・無料枠・モデルの名前は変わります。表は特定の時点のものです。

---

この記事は、フリーランス向け案件サイト「FreelanceDB」（合同会社Radineer）の運営者が書きました。
生成AIを使う業務委託の案件は、[生成AIのフリーランス案件](https://radineer.asia/freelance/search?q=%E7%94%9F%E6%88%90AI&utm_source=zenn&utm_medium=article&utm_campaign=20261003-claude-codegithub-copilotcurso) にまとめています。
