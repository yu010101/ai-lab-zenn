---
title: "AIエージェント比較：LangChain・CrewAI・AutoGen・Claude Agent SDK・Dify"
emoji: "🤖"
type: "tech"
topics: ["ai", "autogen", "claude", "dify", "agent"]
published: true
---

Claude だけを使うなら Claude Agent SDK、複数のLLMを切り替えながらチームで運用するなら LangChain と LangSmith、コードの生成と実行を回すなら AutoGen、非エンジニアも触る社内ツールなら Dify を選びます。役割を分けたマルチエージェントをすばやく試すだけなら CrewAI が手早く組めます。
AIエージェントを本番で作るバックエンドやフルスタックのエンジニアが、フレームワークを設計の理由から選ぶための比較です。

---

## 評価基準とTier分類

機能の多さではなく、**実務で採用できるか**を軸に、次の観点で見ています。

| 評価軸 | 内容 |
|--------|------|
| **習得コスト** | チームが実用レベルに達するまでの時間 |
| **本番安定性** | エラーハンドリング・ロギング・可観測性 |
| **拡張性** | カスタムツール・外部API統合のしやすさ |
| **マルチエージェント** | 複数エージェントの協調・オーケストレーション |
| **エコシステム** | コミュニティ・ドキュメント・周辺ライブラリ |
| **コスト制御** | LLMトークン消費の予測可能性 |

これらを合わせて、Tier 1 の必須級から Tier 3 の選択型までに分けます。

---

## Tier 1：必須級

### 1. Claude Agent SDK（Anthropic公式）

#### アーキテクチャと内部動作

Claude Agent SDK は、Claude Code を動かしているエージェントのループとツール群を、ライブラリとして呼べるようにしたものです。LangChain のような抽象化の層を重ねず、ループの中身は Messages API の tool_use の繰り返しです。

内部では次のサイクルで動きます。

```
ユーザー入力
  → messages配列にappend
  → Claude API呼び出し (messages.create)
  → stop_reason判定
    → "end_turn": テキスト返却 → ループ終了
    → "tool_use": ツール実行 → tool_result追加 → API再呼び出し
  → 繰り返し
```

この単純さが強みです。エージェントがなぜその判断をしたかは、messages 配列を見れば追えます。

#### 基本的なエージェントループ実装

次のコードは、同じループを Anthropic の API クライアントで直接書いた例です。

```python
import anthropic
from typing import Any

client = anthropic.Anthropic()

# ツール定義（JSON Schema準拠）
tools = [
    {
        "name": "get_weather",
        "description": "指定した都市の現在の天気を取得する",
        "input_schema": {
            "type": "object",
            "properties": {
                "city": {"type": "string", "description": "都市名"},
                "unit": {
                    "type": "string",
                    "enum": ["celsius", "fahrenheit"],
                    "default": "celsius"
                }
            },
            "required": ["city"]
        }
    },
    {
        "name": "search_web",
        "description": "Webを検索して情報を取得する",
        "input_schema": {
            "type": "object",
            "properties": {
                "query": {"type": "string", "description": "検索クエリ"}
            },
            "required": ["query"]
        }
    }
]

def execute_tool(tool_name: str, tool_input: dict) -> Any:
    """ツール実行ディスパッチャー"""
    if tool_name == "get_weather":
        return {"temperature": 22, "condition": "晴れ", "humidity": 60}
    elif tool_name == "search_web":
        return f"「{tool_input['query']}」の検索結果: ..."
    raise ValueError(f"Unknown tool: {tool_name}")

def run_agent(user_message: str, max_iterations: int = 10) -> str:
    """エージェントループ（明示的な制御）"""
    messages = [{"role": "user", "content": user_message}]

    for _ in range(max_iterations):
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=4096,
            tools=tools,
            messages=messages
        )

        if response.stop_reason == "end_turn":
            return next(
                (b.text for b in response.content if hasattr(b, "text")),
                ""
            )

        tool_uses = [b for b in response.content if b.type == "tool_use"]
        tool_results = []

        for tool_use in tool_uses:
            result = execute_tool(tool_use.name, tool_use.input)
            tool_results.append({
                "type": "tool_result",
                "tool_use_id": tool_use.id,
                "content": str(result)
            })

        messages.append({"role": "assistant", "content": response.content})
        messages.append({"role": "user", "content": tool_results})

    return "最大イテレーション数に達しました"

result = run_agent("東京と大阪の天気を比較して、過ごしやすい方を教えてください")
print(result)
```

#### マルチエージェントオーケストレーション

Claude Agent SDK のマルチエージェントは、**オーケストレーターがサブエージェントを呼び出す**形が基本です。各サブエージェントは独立したコンテキストを持つので、役割ごとにモデルを選んで費用を抑えられます。次のコードは、役割ごとにモデルを変える流れを API クライアントで書いた例です。

```python
import anthropic

client = anthropic.Anthropic()

def research_agent(topic: str) -> str:
    """軽量モデルで調査（コスト最適化）"""
    response = client.messages.create(
        model="claude-haiku-4-5-20251001",  # 速度・コスト重視
        max_tokens=2048,
        system="調査専門エージェント。事実を正確かつ簡潔にまとめてください。",
        messages=[{"role": "user", "content": f"{topic}について調査してください"}]
    )
    return response.content[0].text

def critic_agent(content: str) -> str:
    """批判的レビュー（高精度モデル）"""
    response = client.messages.create(
        model="claude-sonnet-4-6",  # 精度重視
        max_tokens=2048,
        system="批評家エージェント。論理的誤りや不正確な情報を指摘してください。",
        messages=[{"role": "user", "content": f"以下の内容をレビューしてください:\n\n{content}"}]
    )
    return response.content[0].text

def synthesis_agent(research: str, critique: str, topic: str) -> str:
    """統合・最終出力"""
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=4096,
        system="統合エージェント。調査結果とレビューを統合して最終的な回答を生成してください。",
        messages=[{
            "role": "user",
            "content": f"トピック: {topic}\n\n調査結果:\n{research}\n\nレビュー:\n{critique}"
        }]
    )
    return response.content[0].text

topic = "AIエージェントにおけるReActパターンの実装上の注意点"
research = research_agent(topic)
critique = critic_agent(research)
final = synthesis_agent(research, critique, topic)
print(final)
```

**評価まとめ:**
- 習得コスト: 低
- マルチエージェント: ◎（ネイティブサポート）
- エコシステム: ○（Anthropicエコシステム限定）
- 本番安定性: ◎（公式SDKの安定性）
- MCP対応: ◎（ネイティブ）

---

### 2. LangChain（LCEL）

#### アーキテクチャと内部動作

LangChain は **Runnable** インターフェースを中心に作られています。LLM・プロンプト・パーサー・ツールのすべてが Runnable を実装しており、パイプ演算子（`|`）でつなげられます。

LangChain Expression Language、略して LCEL では、次のことができます。

- **Lazy evaluation**: チェーンを定義しても即座には実行されない
- **並列実行**: `RunnableParallel`でサブチェーンを自動並列化
- **ストリーミング**: 全コンポーネントがストリームを透過的に伝播
- **LangSmithトレース**: 実行グラフの全ノードが自動的にトレース対象

```python
from langchain_anthropic import ChatAnthropic
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.tools import tool
from langchain.agents import AgentExecutor, create_tool_calling_agent
import os

# LangSmithトレース有効化（環境変数のみで完結）
os.environ["LANGCHAIN_TRACING_V2"] = "true"
os.environ["LANGCHAIN_API_KEY"] = "your-langsmith-key"
os.environ["LANGCHAIN_PROJECT"] = "my-agent-project"

llm = ChatAnthropic(model="claude-sonnet-4-6", temperature=0)

@tool
def analyze_code(code: str, language: str = "python") -> str:
    """コードを解析してバグや改善点を報告する"""
    return f"{language}コードの解析完了: 潜在的な問題なし"

@tool
def execute_query(sql: str, database: str = "main") -> str:
    """SQLクエリを安全に実行する（読み取り専用）"""
    # パラメータバインディングで SQLインジェクション対策
    return "クエリ実行結果: 42件のレコードが見つかりました"

tools = [analyze_code, execute_query]

prompt = ChatPromptTemplate.from_messages([
    ("system", """あなたはデータエンジニアアシスタントです。
    コード解析とデータベースクエリのツールを使って質問に答えてください。
    推測ではなくツールの結果に基づいて回答してください。"""),
    ("human", "{input}"),
    ("placeholder", "{agent_scratchpad}")
])

agent = create_tool_calling_agent(llm, tools, prompt)
executor = AgentExecutor(
    agent=agent,
    tools=tools,
    verbose=True,
    max_iterations=5,
    handle_parsing_errors=True  # 本番環境では必須
)

result = executor.invoke({"input": "ユーザーテーブルのレコード数を確認してください"})
print(result["output"])
```

#### RAGパイプライン（LCEL）

```python
from langchain_community.vectorstores import Chroma
from langchain_anthropic import ChatAnthropic
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnablePassthrough, RunnableParallel
from langchain_core.output_parsers import StrOutputParser
from langchain_community.embeddings import HuggingFaceEmbeddings

# エンベディングはローカル実行でコスト削減
embeddings = HuggingFaceEmbeddings(model_name="intfloat/multilingual-e5-large")

vectorstore = Chroma(
    persist_directory="./chroma_db",
    embedding_function=embeddings
)
retriever = vectorstore.as_retriever(
    search_type="mmr",  # Maximum Marginal Relevance で多様性確保
    search_kwargs={"k": 5, "fetch_k": 20}
)

llm = ChatAnthropic(model="claude-sonnet-4-6")

prompt = ChatPromptTemplate.from_template("""
以下のコンテキストのみを使用して質問に答えてください。
コンテキストに情報がない場合は、その旨を明示してください。

コンテキスト:
{context}

質問: {question}
""")

def format_docs(docs):
    return "\n\n---\n\n".join(doc.page_content for doc in docs)

# RunnableParallelで文書取得とquestion受け渡しを並列化
rag_chain = (
    RunnableParallel({
        "context": retriever | format_docs,
        "question": RunnablePassthrough()
    })
    | prompt
    | llm
    | StrOutputParser()
)

# ストリーミング実行
for chunk in rag_chain.stream("APIの認証方式について教えてください"):
    print(chunk, end="", flush=True)
```

**評価まとめ:**
- 習得コスト: 中
- マルチエージェント: ◎（LangGraph経由）
- エコシステム: ◎（つなげるLLMと周辺ライブラリが多い）
- 本番安定性: ◎（LangSmithによる可観測性）

---

## Tier 2：推奨

### 3. CrewAI

#### アーキテクチャと内部動作

CrewAI は**役割を演じさせる形のマルチエージェント**フレームワークです。各 Agent が独立した LLM とメモリを持ち、Task を通じて成果物を受け渡します。

Process は逐次の Sequential と階層型の Hierarchical の2つで、Hierarchical では Manager エージェントがほかのエージェントにタスクを振ります。エージェント間のやり取りは、**Task の output** を次の Task の **context** に入れる形で行います。

```python
from crewai import Agent, Task, Crew, Process
from crewai.tools import BaseTool
from pydantic import BaseModel, Field
from typing import Type

class CodeAnalysisInput(BaseModel):
    code: str = Field(description="解析するPythonコード")
    focus: str = Field(default="all", description="解析の焦点: security/performance/all")

class CodeAnalysisTool(BaseTool):
    name: str = "code_analyzer"
    description: str = "Pythonコードのセキュリティとパフォーマンスを解析する"
    args_schema: Type[BaseModel] = CodeAnalysisInput

    def _run(self, code: str, focus: str = "all") -> str:
        return f"解析完了 (focus={focus}): SQLインジェクションリスクあり → パラメータバインディングを推奨"

security_analyst = Agent(
    role="セキュリティアナリスト",
    goal="コードのセキュリティ脆弱性を特定し、修正案を提示する",
    backstory="""
        OWASP認定のセキュリティエンジニアとして10年の経験を持ちます。
        SQLインジェクション、XSS、認証バイパスなどを専門的に検出します。
    """,
    tools=[CodeAnalysisTool()],
    llm="claude-sonnet-4-6",
    verbose=True,
    max_iter=3
)

performance_analyst = Agent(
    role="パフォーマンスエンジニア",
    goal="コードのパフォーマンスボトルネックを特定し、最適化案を提示する",
    backstory="データベース最適化とアルゴリズム改善の専門家。N+1問題やメモリリークの検出が得意。",
    tools=[CodeAnalysisTool()],
    llm="claude-sonnet-4-6",
    verbose=True
)

report_writer = Agent(
    role="テクニカルライター",
    goal="解析結果をまとめた技術レポートを作成する",
    backstory="開発チームが即座に行動できる明確なレポートを書くことを専門とします。",
    llm="claude-sonnet-4-6",
    verbose=True
)

sample_code = """
def get_user(user_id):
    query = f"SELECT * FROM users WHERE id = {user_id}"
    return db.execute(query)
"""

security_task = Task(
    description=f"以下のコードのセキュリティ問題を特定してください:\n```python\n{sample_code}\n```",
    expected_output="検出された脆弱性のリスト（CVSSスコア付き）と修正コード",
    agent=security_analyst
)

performance_task = Task(
    description=f"以下のコードのパフォーマンス問題を特定してください:\n```python\n{sample_code}\n```",
    expected_output="ボトルネックの一覧とベンチマーク比較",
    agent=performance_analyst
)

report_task = Task(
    description="セキュリティとパフォーマンスの解析結果を統合したレポートを作成してください",
    expected_output="優先度付きの改善アクションリストを含む技術レポート",
    agent=report_writer,
    context=[security_task, performance_task]  # 前工程の結果を参照
)

crew = Crew(
    agents=[security_analyst, performance_analyst, report_writer],
    tasks=[security_task, performance_task, report_task],
    process=Process.sequential,
    verbose=True
)

result = crew.kickoff()
print(result.raw)
```

**評価まとめ:**
- 習得コスト: 低
- マルチエージェント: ◎（ロールベース設計が直感的）
- エコシステム: ○（成長中）
- 本番安定性: ○（エラー伝播の制御に注意が必要）

---

### 4. AutoGen（Microsoft）

#### アーキテクチャと内部動作

AutoGen は新しい版でアーキテクチャが全面的に作り直され、**非同期を前提にした設計**と**アクターモデル**を採っています。各エージェントはメッセージを受け取って処理する独立したアクターとして動き、グループチャットはメッセージの一斉送信と、役割ごとの応答の選択で成り立っています。

コード実行エージェントの`CodeExecutorAgent`は、生成したコードを Docker コンテナや仮想環境で実行し、結果を返すサイクルを持っています。コードの生成、実行、結果の返却のループが、ほかのフレームワークとの大きな違いです。

```python
import asyncio
from autogen_agentchat.agents import AssistantAgent, CodeExecutorAgent
from autogen_agentchat.teams import RoundRobinGroupChat
from autogen_agentchat.conditions import MaxMessageTermination, TextMentionTermination
from autogen_agentchat.ui import Console
from autogen_ext.models.anthropic import AnthropicChatCompletionClient
from autogen_ext.code_executors.local import LocalCommandLineCodeExecutor

async def run_code_review_team():
    model_client = AnthropicChatCompletionClient(
        model="claude-sonnet-4-6"
    )

    coder = AssistantAgent(
        name="coder",
        model_client=model_client,
        system_message="""
            Pythonエキスパートとして要件を満たすコードを実装してください。
            コードは```python ... ```ブロックで提供してください。
            セキュリティとパフォーマンスを意識した実装をしてください。
        """
    )

    reviewer = AssistantAgent(
        name="reviewer",
        model_client=model_client,
        system_message="""
            シニアエンジニアとして提供されたコードをレビューしてください。
            問題点: セキュリティ脆弱性・N+1クエリ・メモリリーク等
            問題がなければ「APPROVED」と述べてください。
        """
    )

    executor = LocalCommandLineCodeExecutor(
        timeout=30,
        work_dir="./workspace"
    )
    code_runner = CodeExecutorAgent(
        name="code_runner",
        code_executor=executor
    )

    termination = (
        TextMentionTermination("APPROVED") |
        MaxMessageTermination(max_messages=12)
    )

    team = RoundRobinGroupChat(
        participants=[coder, reviewer, code_runner],
        termination_condition=termination
    )

    await Console(
        team.run_stream(
            task="Pythonでバイナリサーチを実装し、テストケースも実行してください"
        )
    )

asyncio.run(run_code_review_team())
```

**評価まとめ:**
- 習得コスト: 中
- コード実行エージェント: ◎
- エコシステム: ◎（Microsoft/Azure連携）
- 本番安定性: ○（版ごとの破壊的変更に注意）

---

## Tier 3：選択型

### 5. Dify

#### アーキテクチャと内部動作

Dify は**画面でワークフローを組むエンジン**を中心に作られています。バックエンドは Python、フロントエンドは Next.js で、Docker コンテナとしてすべて自前のサーバーで動かせます。

画面で組んだワークフローは有向非巡回グラフとして JSON に保存され、実行エンジンがノードを順番か並列で実行します。LLM・ツール・コード・条件分岐などのノードがあり、込み入った処理も画面で組めます。

**エンジニアの使い方**: Dify はAIエージェントを作る道具というより、**AIアプリを配るプラットフォーム**として使います。エンジニアがワークフローの土台と外部APIの連携を受け持ち、業務の担当者がプロンプトやナレッジベースを自分で管理します。

```bash
# セルフホスト起動
git clone https://github.com/langgenius/dify.git
cd dify/docker
cp .env.example .env
# SECRET_KEY, DB_PASSWORD などを設定
docker compose up -d
# http://localhost/install で初期設定
```

**DifyワークフローをAPIとして非同期ストリーミングで呼び出す:**

```python
import httpx
import asyncio
import json
from typing import AsyncIterator

DIFY_BASE_URL = "http://localhost/v1"
APP_API_KEY = "app-xxxxxxxxxxxx"

async def stream_workflow(query: str) -> AsyncIterator[str]:
    """Difyワークフローをストリーミングで呼び出す"""
    headers = {
        "Authorization": f"Bearer {APP_API_KEY}",
        "Content-Type": "application/json"
    }

    payload = {
        "inputs": {"query": query},
        "response_mode": "streaming",
        "user": f"user-{abs(hash(query)) % 10000}"
    }

    async with httpx.AsyncClient(timeout=60.0) as client:
        async with client.stream(
            "POST",
            f"{DIFY_BASE_URL}/workflows/run",
            headers=headers,
            json=payload
        ) as response:
            response.raise_for_status()
            async for line in response.aiter_lines():
                if line.startswith("data: "):
                    data = json.loads(line[6:])
                    if data.get("event") == "text_chunk":
                        yield data["data"]["text"]
                    elif data.get("event") == "workflow_finished":
                        break

async def main():
    async for chunk in stream_workflow("機械学習モデルのデプロイベストプラクティスを教えてください"):
        print(chunk, end="", flush=True)
    print()

asyncio.run(main())
```

**評価まとめ:**
- 習得コスト: 極低
- カスタマイズ性: △（コードブロックで補完可能だが限界あり）
- セルフホスト: ◎（Docker完全対応）
- 非エンジニア利用: ◎（最強）

---

## 全ツール比較テーブル

### 機能マトリクス

| 機能 | Claude Agent SDK | LangChain | CrewAI | AutoGen | Dify |
|------|:-:|:-:|:-:|:-:|:-:|
| **習得コスト** | 低 | 中〜高 | 低 | 中 | 極低 |
| **マルチエージェント** | ◎ | ○ | ◎ | ◎ | △ |
| **RAGサポート** | △(手動) | ◎ | ○ | ○ | ◎ |
| **コード実行エージェント** | ○ | ○ | △ | ◎ | △ |
| **ビジュアルエディタ** | ✗ | ✗ | ✗ | ✗ | ◎ |
| **セルフホスト** | △ | △ | △ | △ | ◎ |
| **LLMプロバイダー数** | Anthropicのみ | 多数 | 複数 | 複数 | 複数 |
| **本番実績** | ◎ | ◎ | ○ | ○ | ○ |
| **オブザーバビリティ** | △ | ◎(LangSmith) | △ | △ | ○ |
| **TypeScript対応** | ◎ | ◎ | △ | △ | API経由 |
| **ストリーミング** | ◎ | ◎ | △ | △ | ◎ |
| **MCP対応** | ◎(ネイティブ) | ○ | △ | △ | △ |

### コスト・パフォーマンス観点

| フレームワーク | トークン効率 | デバッグしやすさ | スケーラビリティ | 学習コスト |
|--------------|:---:|:---:|:---:|:---:|
| Claude Agent SDK | ◎ | ◎ | ◎ | 低 |
| LangChain | ○ | ◎(LangSmith) | ○ | 中 |
| CrewAI | ○ | ○ | ○ | 低 |
| AutoGen | △ | ○ | ○ | 中 |
| Dify | ◎ | ◎ | ○ | 極低 |

---

## ユースケース別おすすめ

### 個人開発・プロトタイプ

**第一推奨: Claude Agent SDK**

書く量が少なく、Extended Thinking や Computer Use のような Claude の新しい機能にすぐ追随できます。APIキーがあれば動き、ほかのライブラリへの依存が少ないので環境構築も速く済みます。ハッカソンや個人プロダクトの立ち上げに向きます。

**第二推奨: CrewAI**

「AIのチームを作る」という考え方がわかりやすく、PoC の段階で動きを早く確かめられます。

---

### チーム開発・本番運用

**第一推奨: LangChain + LangSmith**

チーム開発では、動きの見える化と書き方の統一が欠かせません。LangSmith のトレース・デバッグ・評価で、エージェントがなぜそう判断したかを全員が追えます。LLM のプロバイダーを切り替えやすく、特定のベンダーに縛られません。

```python
import os
# LangSmith統合（環境変数のみで全トレースが有効になる）
os.environ["LANGCHAIN_TRACING_V2"] = "true"
os.environ["LANGCHAIN_API_KEY"] = "your-langsmith-key"
os.environ["LANGCHAIN_PROJECT"] = "production-agent-v2"
# 以降は通常のLangChainコードがすべてLangSmithにトレースされる
```

**第二推奨: Claude Agent SDK（Claudeに統一する場合）**

モデルを Claude にそろえると決めたなら、公式SDKの安定性と、Anthropic の新しい機能にすぐ追随できる点が強みになります。

---

### コード自動化・DevOps AI

**推奨: AutoGen**

コードの生成、テストの実行、バグの修正を回す自動化では、AutoGen のコード実行エージェントが役に立ちます。CI/CD への組み込みやコードレビューの自動化など、開発の流れそのものにAIを入れる用途に向きます。Microsoft と Azure の環境とも組み合わせやすいフレームワークです。

---

### 社内ツール・業務自動化（非エンジニアも使う）

**推奨: Dify**

エンジニアがワークフローの土台を作り、業務の担当者がプロンプトやナレッジベースを自分で保守できます。RAG の管理とチャットやワークフローの画面が最初から入っているので、保守の手間が減ります。

---

## MCPによる標準化とフレームワークの収束

### MCP（Model Context Protocol）の普及

Anthropic が提唱した Model Context Protocol、略して MCP が広まり、ツールのつなぎ方が標準化されています。LangChain・CrewAI・AutoGen も MCP のツールを呼び出せるので、一度作ったツールサーバーを複数のフレームワークで使い回せます。

```python
import anthropic

client = anthropic.Anthropic()

# MCPサーバー経由でツールを利用（フレームワーク横断で再利用可能）
response = client.beta.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=4096,
    mcp_servers=[
        {
            "type": "url",
            "url": "http://localhost:8080/mcp",
            "name": "internal-tools"
        }
    ],
    messages=[{
        "role": "user",
        "content": "社内ナレッジベースで直近のインシデントレポートを検索してください"
    }],
    betas=["mcp-client-2025-04-04"]
)
print(response.content[0].text)
```

### フレームワーク収束の動向

LangChain は LangGraph でマルチエージェントの機能を強め、役割を分ける考え方を取り込んでいます。各フレームワークが互いの長所を取り込んで似てきているので、一つに縛られるより**用途に応じて組み合わせる**方が実務に合います。

---

## 選択フローチャート

```
Claude APIのみを使う？
  ├─ YES → Claude Agent SDK（シンプル & 公式サポート）
  └─ NO  →
      複数LLMを使い分けたい？
        ├─ YES → LangChain（100+ プロバイダー対応）
        └─ NO  →
            非エンジニアも操作する？
              ├─ YES → Dify（ビジュアルエディタ）
              └─ NO  →
                  コード生成・実行が中心？
                    ├─ YES → AutoGen（コード実行エージェント標準装備）
                    └─ NO  → CrewAI（ロールベース、直感的）
```

---

## まとめ

| ニーズ | 推奨フレームワーク |
|--------|------------------|
| 最速プロトタイプ（Claude利用） | Claude Agent SDK |
| 本番チーム開発・可観測性重視 | LangChain + LangSmith |
| マルチエージェント・PoC | CrewAI |
| コード自動化・DevOps AI | AutoGen |
| 非エンジニア向け社内ツール | Dify |

何を解決するかを先に決め、それをいちばん単純に実現できるフレームワークを選びます。

## この記事で言えないこと

- 各フレームワークの速さ・トークン消費・精度は測っていません。表の記号は設計と公開されている機能から付けたものです。
- 習得にかかる時間は人とチームで大きく変わるので、日数では示していません。
- フレームワークは版ごとに API が変わります。コードは書いた時点の API に合わせたもので、使う版のドキュメントと照らします。

---

この記事は、フリーランス向け案件サイト「FreelanceDB」（合同会社Radineer）の運営者が書きました。
生成AIを使う業務委託の案件は、[生成AIのフリーランス案件](https://radineer.asia/freelance/search?q=%E7%94%9F%E6%88%90AI&utm_source=zenn&utm_medium=article&utm_campaign=20260704-ai-2026langchaincrewaiautogenc) にまとめています。
