<!-- @format -->

# clone-chatgpt

## Download

```sh
git clone git@github.com:lifeisegg-ai/clone-chatgpt.git

cd clone-chatgpt

uv sync

source .venv/bin/activate
```

## Edit .env

```sh
mv .env.sample .env
```

## Run

```sh
streamlit run main.py
```

## flow

```mermaid
flowchart TD
  A[🎨 UI]-- 💬 ユーザーメッセージ --> B[🤖 ChatGPT クローン]
  B<-. ⚒️ツールを使う .-> C[🔍 Web検索ツール
🎨 画像生成ツール
📁 ファイル検索ツール
💻 コードインタプリタ
🌍 タイムゾーンサーバーMCP
📈 Yahoo Finance MCP]
  B -- 🔍 メモリの確認 --> D[🧠 メモリ]
  B -- 🔍 メモリを確認 --> E[💬 応答]
  E --> A
  E -- 💾保存 --> D
```

## Refernce

- [memory custom](https://openai.github.io/openai-agents-python/sessions/#custom-memory-implementations)
- [trace log](https://platform.openai.com/logs/trace)
- [trace file](https://platform.openai.com/storage/)
- [PpenAI Hosted tools](https://openai.github.io/openai-agents-js/guides/tools/#1-hosted-tools)
- [image create](https://platform.openai.com/docs/api-reference/images/create)
- [tools](https://openai.github.io/openai-agents-python/tools)
- [mcp](https://openai.github.io/openai-agents-python/mcp/)
- [context7](https://context7.com/)
- [mcp-yahoo-finance](https://github.com/leoncuhk/mcp-yahoo-finance)
- [pulsemcp](https://www.pulsemcp.com/)
