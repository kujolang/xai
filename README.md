# Kujo xAI Provider

[![Version](https://img.shields.io/badge/version-0.2.0-black)](https://github.com/kujolang/xai/releases/tag/v0.2.0)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-white.svg)](https://github.com/kujolang/kujo)

xAI Grok support for Kujo through the compatible HTTP API, with xAI-specific controls preserved natively.

## Install

Verified offline with Kujo 1.11.0 and Kennel 1.2.1. The package pins AI SDK v1.1.0.

The current source requires Kujo 1.4.0 or later.

```bash
kujo run /path/to/kennel/kennel.kujo \
  -- add github:kujolang/xai@v0.2.0 \
  --alias xai
kujo run /path/to/kennel/kennel.kujo -- install
export XAI_API_KEY=your-key
```

## 30-second quick start

```kujo
from xai import create_client, client_chat

client := create_client({})
request := {
    "model": "grok-4.6",
    "messages": [
        {
            "role": "user",
            "content": "Hello from Kujo!"
        }
    ]
}

result := client_chat(client, request)

if !result["ok"] {
    print(result["message"])
    exit(1)
}
print(result["data"]["choices"][0]["message"]["content"])
```

## Native API

The native layer preserves Chat Completions response fields, reasoning controls, tools, multimodal inputs, and usage. Set `stream: true` to receive completed SSE events in the native result. `client_models` returns the transport `Result` and its HTTP status.

## AI SDK integration

`xai_provider({"model": "grok-4.6"})` supplies normalized chat and streaming semantics through the compatible driver.

## Authentication and security

Set `XAI_API_KEY`. The native client requires an HTTPS endpoint and a valid bearer value, disables redirects, caps response bodies at 8 MiB, and redacts the configured key from returned diagnostics.

## Testing and documentation

```bash
bash scripts/release_quality_gate.sh
bash scripts/verify_installed_package.sh
```

The default release gate is deterministic and offline. The installed-package check fetches the public v0.2.0 tag by default. See [docs/](docs/) for implementation and Contract v1 evidence.
