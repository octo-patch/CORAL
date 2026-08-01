# MiniMax community source

Query MiniMax from Coral SQL. This source lists OpenAI-compatible model
metadata, looks up a single model, and runs bounded non-streaming chat
completions.

Version: 0.1.0
Backend: HTTP
Tables: 3
Default base URL: https://api.minimax.io/v1

## Why this source

MiniMax exposes OpenAI-compatible text-model endpoints. This community source
adds a focused SQL surface for:

- Discovering MiniMax models available to an API key.
- Looking up a MiniMax model by ID.
- Running one bounded chat-completion request through SQL.

The first version is intentionally narrow. Chat-completion requests require a
positive max_tokens filter and always set stream to false.

## Installation

Community sources are not bundled with the Coral binary. Clone the Coral
repository and add the manifest from this directory:

    coral source add --file sources/community/minimax/manifest.yaml

## Authentication

Set a MiniMax API key as MINIMAX_API_KEY before adding or testing the source.
Coral sends it as a bearer token to MiniMax.

    export MINIMAX_API_KEY="your_minimax_api_key"
    coral source add --file sources/community/minimax/manifest.yaml

Interactive install also works:

    coral source add --interactive --file sources/community/minimax/manifest.yaml

## Regional endpoints

The source defaults to the global MiniMax OpenAI-compatible endpoint:

    export MINIMAX_OPENAI_BASE_URL="https://api.minimax.io/v1"

For the China endpoint, set:

    export MINIMAX_OPENAI_BASE_URL="https://api.minimaxi.com/v1"

Do not include a trailing slash.

## Text model facts

The following facts are tracked by this source's documentation for the current
MiniMax text models:

| Model | Context window | Input price | Output price | Cache read | Cache write | Inputs | Thinking |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| MiniMax-M3 | 1,000,000 | $0.60 / 1M tokens | $2.40 / 1M tokens | $0.12 / 1M tokens | Not specified | text, image, video | adaptive, disabled |
| MiniMax-M2.7 | 204,800 | $0.30 / 1M tokens | $1.20 / 1M tokens | $0.06 / 1M tokens | $0.375 / 1M tokens | text | always on |

The OpenAI-compatible model endpoints return live model objects. They do not
return all pricing, context-window, input-modality, or thinking fields as
per-model API response fields, so those details are documented here instead of
being projected as SQL columns.

## Provider docs

- API overview: https://platform.minimax.io/docs/api-reference/api-overview
- Model docs: https://platform.minimax.io/docs/api-reference/models/openai
- Chat completions: https://platform.minimax.io/docs/api-reference/text/chatcompletion_v2
- China API overview: https://platform.minimaxi.com/docs/api-reference/api-overview

## Tables

| Table | Description | Required filters |
| --- | --- | --- |
| minimax.models | Model catalog from GET /models. | None |
| minimax.model | Model lookup from GET /models/{model_id}. | model_id |
| minimax.chat_completions | Run one bounded non-streaming chat completion. | model, prompt, max_tokens |

### minimax.models

Lists models returned by GET /models.

    SELECT id, object, owned_by
    FROM minimax.models
    LIMIT 20;

### minimax.model

Fetches one model by ID.

    SELECT id, object, owned_by
    FROM minimax.model
    WHERE model_id = 'MiniMax-M3'
    LIMIT 1;

### minimax.chat_completions

Runs a single user-message chat completion through POST /chat/completions.
Always pass a positive max_tokens value so the request is bounded.

    SELECT content, reasoning_content, finish_reason, total_tokens
    FROM minimax.chat_completions
    WHERE model = 'MiniMax-M3'
      AND prompt = 'Reply with exactly: Coral MiniMax works'
      AND max_tokens = 20
    LIMIT 1;

This table preserves top-level response metadata such as response ID, returned
model, raw choices, and usage when MiniMax returns it. It does not expose chat
history, tool calls, structured-output payloads, or streaming in this first
version.

## Validation

Run the source-level checks with a valid MINIMAX_API_KEY before opening or
updating a PR. The API key is required for source add, source test, and live
SQL queries, but it should never be printed or committed.

    coral source add --file sources/community/minimax/manifest.yaml
    coral source test minimax

The declared test queries cover model discovery and model lookup:

    SELECT id, object, owned_by FROM minimax.models LIMIT 5;

    SELECT id, object, owned_by
    FROM minimax.model
    WHERE model_id = 'MiniMax-M3'
    LIMIT 1;
