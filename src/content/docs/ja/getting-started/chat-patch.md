---
title: Chat モジュールを使う
description: はじめてのパッチに Chat モジュールを追加し、LLM のエンドポイントを設定して、モデルと会話するパッチを実行する。
---

[はじめてのパッチ](../first-patch/)では、入力した文字列をそのまま表示しました。ここではその続きとして、String Input と Display Value の間に **Chat** モジュールを挟み、LLM の Chat API を呼び出すパッチに作り変えます。

:::note[LLM のエンドポイントが必要です]
このパッチは実際にモデルを呼び出します。OpenAI か Anthropic の API キー、または LM Studio や Ollama など OpenAI 互換 API を持つローカルサーバーを事前に用意してください。
:::

## 1. Chat モジュールを追加する

[前のガイド](../first-patch/)の `first patch` から続けます。ここに **LLM / Chat** モジュールを 1 つ追加します。

![パッチに追加した Chat モジュール](../../../../assets/getting-started/chat-patch/01-chat-added.png)

## 2. LLM のエンドポイントを設定する

LLM のエンドポイントと API キーは、手で作成する `~/.modular_agent/models.json` に設定します。次の例は OpenAI と、このガイドのスクリーンショットで使っているローカルサーバー LM Studio を設定しています。

```json
{
  "providers": {
    "openai": { "apiKey": "${OPENAI_API_KEY}" },
    "lmstudio": {
      "baseUrl": "http://localhost:1234/v1",
      "api": "openai-completions"
    }
  }
}
```

- 使うプロバイダだけを書きます。`openai` と `claude` は組み込みで、Claude は `"claude": { "apiKey": "${ANTHROPIC_API_KEY}" }` と書きます。
- それ以外の名前（ここでは `lmstudio`）は、OpenAI 互換サーバー用の独自プロバイダになります。ローカルのモデルと OpenAI を並べて使えます。Ollama も同じ書き方で、`"baseUrl": "http://localhost:11434/v1"` を指定します（[設定例](https://github.com/modular-agent/modular-agent/tree/main/crates/modular-agent-llm#ollama)）。
- `${OPENAI_API_KEY}` は環境変数の値に置き換えられるので、キーをファイルに残さずに済みます。キーをそのまま書いても構いません。環境変数が読まれるのは `${…}` と書いた箇所だけです。
- ファイルは一度だけ読み込まれるので、編集したらアプリを再起動してください。

OpenAI・Claude・LM Studio をコメントアウトした雛形が [models.json.sample](https://github.com/modular-agent/modular-agent/blob/main/crates/modular-agent-llm/models.json.sample) に、全項目の説明が [LLM モジュールの README](https://github.com/modular-agent/modular-agent/tree/main/crates/modular-agent-llm#modelsjson) にあります。

## 3. 配線を変更する

パッチ画面に戻ります。前のガイドで繋いだワイヤーは String Input から Display Value へ直接伸びたままなので、ワイヤーをクリックして選択し `Delete` キーで削除します。

次に、ポート間をドラッグして Chat を経由するように繋ぎ直します。String Input の `string` を Chat の `message` へ、Chat の `message` を Display Value の `value` へ繋ぎます。

![ワイヤーで繋がれた 3 つのモジュール](../../../../assets/getting-started/chat-patch/04-modules-wired.png)

モジュールを選択すると、右側に設定パネルが開きます。単純な項目はノード上で直接編集することもでき、次の手順ではそちらを使います。

`model` にはプロバイダ接頭辞付きのモデル名（`openai/…`、`claude/…`、または `models.json` で定義したプロバイダ名）を指定します。下の図の LM Studio のモデルは `lmstudio/gemma-4-12b-it-qat` です。接頭辞がないと _"requires a provider prefix"_ エラーになります。デフォルトは `openai/gpt-5-nano` で、前の図に表示されているのがそれです。

下の図ではレイアウトも調整しています。

![モデル名を指定した Chat モジュール](../../../../assets/getting-started/chat-patch/05-model-configured.png)

## 4. パッチを実行する

タイトルバーの **Run** トグルをオンにするか、右クリックから **Play**（`Ctrl+.`）を選択します。

![Play を選択しているコンテキストメニュー](../../../../assets/getting-started/chat-patch/06-play-context-menu.png)

パッチが実行モードになります。

![実行中のパッチ](../../../../assets/getting-started/chat-patch/07-run-mode.png)

String Input に入力すると LLM の Chat API が呼び出され、返答が Display Value に表示されます。

![モデルの返答が表示された Display Value](../../../../assets/getting-started/chat-patch/08-chat-response.png)

## 5. 応答が返ってこないとき

失敗したモジュールはタイトルの横に赤いアラートアイコンを表示します。ホバーするとメッセージを読めます。左下の **Logs** には詳細なログがあります。

- **"requires a provider prefix"** — `model` に `openai/` や `lmstudio/` などの接頭辞が付いていない
- **"Unknown provider"** — 接頭辞が組み込みのものでも、`models.json` で定義したものでもない
- **"Invalid models.json"** — ファイルに誤りがある。メッセージに行と列が出るので、直してアプリを再起動する
- **接続エラー** — サーバーが起動していないか、`models.json` の `baseUrl` が誤っている
- **モデルが見つからない** — 接頭辞の後ろの名前が、そのエンドポイントに存在しない
- **`models.json` を変更しても反映されない** — ファイルは一度しか読み込まれないので、アプリを再起動する

## 6. 保存する

**File > Save** でパッチを保存しておきましょう。
