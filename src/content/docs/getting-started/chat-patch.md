---
title: Using the Chat Module
description: Add a Chat module to your first patch, point Modular Agent at an LLM endpoint, and chat with a model.
---

[Your First Patch](../first-patch/) displayed whatever you typed. This walkthrough continues from that patch: it puts a **Chat** module between String Input and Display Value, turning the patch into a call to an LLM chat API.

:::note[You need an LLM endpoint]
This patch calls a real model. Have one ready before you start: an OpenAI or Anthropic API key, or a local server with an OpenAI-compatible API, such as LM Studio or Ollama.
:::

## 1. Add the Chat Module

Continue from the `first patch` in [the previous guide](../first-patch/). Add one module: **LLM / Chat**.

![The Chat module added to the patch](../../../assets/getting-started/chat-patch/01-chat-added.png)

## 2. Set the LLM Endpoint

LLM endpoints and API keys are configured in `~/.modular_agent/models.json`, a file you create by hand. This one sets up OpenAI and LM Studio, the local server used in the screenshots of this guide:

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

- List only the providers you use. `openai` and `claude` are built in; Claude takes `"claude": { "apiKey": "${ANTHROPIC_API_KEY}" }`.
- Any other name, such as `lmstudio` here, defines a provider of your own for an OpenAI-compatible server, so a local model and OpenAI can be used side by side. Ollama is set up the same way, with `"baseUrl": "http://localhost:11434/v1"` ([example](https://github.com/modular-agent/modular-agent/tree/main/crates/modular-agent-llm#ollama)).
- `${OPENAI_API_KEY}` is replaced with the environment variable's value, which keeps the key out of the file; writing the key itself also works. Environment variables are read only where you write `${…}`.
- The file is read once, so restart the app after editing it.

[models.json.sample](https://github.com/modular-agent/modular-agent/blob/main/crates/modular-agent-llm/models.json.sample) is a template with OpenAI, Claude, and LM Studio commented out, and the [LLM module README](https://github.com/modular-agent/modular-agent/tree/main/crates/modular-agent-llm#modelsjson) lists every field.

## 3. Rewire the Modules

Back on the patch canvas, the wire from the previous guide still runs straight from String Input to Display Value. Click the wire to select it and press `Delete` to remove it.

Then wire the modules through Chat by dragging between their ports: `string` on String Input to `message` on Chat, then `message` on Chat to `value` on Display Value.

![The three modules connected by wires](../../../assets/getting-started/chat-patch/04-modules-wired.png)

Selecting a module opens its config panel on the right. Simple fields are editable directly on the node too, which is what the next step does.

The `model` field takes a provider-prefixed name: `openai/…`, `claude/…`, or the name of a provider defined in `models.json`. The LM Studio model below is `lmstudio/gemma-4-12b-it-qat`. Without a prefix the module fails with _"requires a provider prefix."_ The default is `openai/gpt-5-nano`, which is what the previous screenshot shows.

The layout below is also tidied up.

![The Chat module with a model name filled in](../../../assets/getting-started/chat-patch/05-model-configured.png)

## 4. Run the Patch

Switch on the **Run** toggle in the title bar, or right-click and choose **Play** (`Ctrl+.`).

![The context menu with Play highlighted](../../../assets/getting-started/chat-patch/06-play-context-menu.png)

The patch switches to run mode.

![The patch running](../../../assets/getting-started/chat-patch/07-run-mode.png)

Type into String Input to call the chat API. The reply arrives in Display Value.

![Display Value showing the model's reply](../../../assets/getting-started/chat-patch/08-chat-response.png)

## 5. When Nothing Comes Back

A failing module shows a red alert icon beside its title — hover it for the message. **Logs**, at the bottom left, has the full trace.

- **"requires a provider prefix"** — the `model` field is missing a prefix such as `openai/` or `lmstudio/`
- **"Unknown provider"** — the prefix is neither built in nor defined in `models.json`
- **"Invalid models.json"** — the file has an error; the message gives its line and column. Fix it and restart the app
- **Connection refused** — the server is not running, or the `baseUrl` in `models.json` is wrong
- **Model not found** — the name after the prefix does not exist at that endpoint
- **`models.json` edits appear to do nothing** — restart the app; the file is read only once

## 6. Save

Save the patch with **File &gt; Save**.
