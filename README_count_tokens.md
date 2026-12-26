# Anthropic Count Tokens API — Client Code

Generated from the attached API reference (`count_tokens.md`, source: [platform.claude.com — Count tokens in a Message](https://platform.claude.com/docs/en/api/http/messages/count_tokens)).

**Endpoint:** `POST /v1/messages/count_tokens` — counts the tokens a Message *would* use (messages, system prompt, tools, images, documents) **without creating it**.

**Returns:** `{ "input_tokens": <number> }` — total tokens across the provided messages, system prompt, and tools.

## Files

| File | Description |
|---|---|
| `anthropic_count_tokens_client.py` | Python client (`requests`) with a typed `count_tokens()` method + runnable demo |
| `countTokensClient.ts` | TypeScript client (built-in `fetch`, zero deps) + runnable demo |

```bash
export ANTHROPIC_API_KEY=sk-ant-...
python anthropic_count_tokens_client.py
npx tsx countTokensClient.ts
```

## Body parameters (full set)

| Parameter | Required | Notes |
|---|---|---|
| `messages` | ✅ | Array of `{role, content}`; alternating user/assistant turns; content = string or content-block array (text, image, document, tool_result, …). Limit: 100,000 messages/request. Final `assistant` message = prefill. |
| `model` | ✅ | e.g. `claude-opus-5-5`, `claude-sonnet-5-6`, `claude-haiku-5-5` (see reference for the full list). |
| `system` | — | String or `TextBlockParam[]`. |
| `thinking` | — | `{"type":"adaptive"}` \| `{"type":"enabled","budget_tokens":>=1024}` \| `{"type":"disabled"}` \| `{"type":"between_tools"}`. |
| `tool_choice` | — | `{"type":"auto"\|"any"\|"tool"\|"none"}`, optional `name`, `disable_parallel_tool_use`. |
| `tools` | — | Tool definitions `{name, description?, input_schema}`. |
| `cache_control` | — | Top-level: applies a marker to the last cacheable block. Block-level: `{"type":"ephemeral","ttl":"5m"\|"1h"}`. |
| `output_config` | — | `{"effort":"low\|medium\|high\|xhigh\|max", "format":{"type":"json_schema","schema":{…}}}`. |
| `speed` | — | `"standard"` \| `"fast"` (fast mode may require the `fast-mode-2026-02-01` beta header). |

Optional headers: `anthropic-version` (examples use `2026-10-21`), `anthropic-workspace-id`, `anthropic-user-profile-id`.

## cURL — every deployment target

### 1. Direct API

```bash
curl https://api.anthropic.com/v1/messages/count_tokens \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY" \
    -d '{
          "messages": [{"content": "Hello, world", "role": "user"}],
          "model": "claude-opus-5-5",
          "system": [{"text": "Today'\''s date is 2024-06-01.", "type": "text"}],
          "thinking": {"type": "adaptive"},
          "tools": [{
            "name": "name",
            "input_schema": {
              "type": "object",
              "properties": {
                "location": {"description": "The city and state, e.g. San Francisco, CA", "type": "string"},
                "unit": {"description": "Unit for the output - one of (celsius, fahrenheit)", "type": "string"}
              },
              "required": ["location"]
            }
          }]
        }'
```

### 2. Amazon Bedrock (Bedrock Mantle)

```bash
curl https://bedrock-mantle.$AWS_REGION.api.aws/anthropic/v1/messages/count_tokens \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    --aws-sigv4 "aws:amz:$AWS_REGION:bedrock-mantle" \
    --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
    -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
    -d '{"messages": [{"content": "Hello, world", "role": "user"}], "model": "anthropic.claude-opus-5-5"}'
```

### 3. Claude Platform on AWS

```bash
curl https://aws-external-anthropic.$AWS_REGION.api.aws/v1/messages/count_tokens \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    --aws-sigv4 "aws:amz:$AWS_REGION:aws-external-anthropic" \
    --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
    -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
    -H "anthropic-workspace-id: $ANTHROPIC_AWS_WORKSPACE_ID" \
    -d '{"messages": [{"content": "Hello, world", "role": "user"}], "model": "claude-opus-5-5"}'
```

### 4. Google Cloud (Anthropic managed)

```bash
curl https://claude.googleapis.com/v1/projects/$ANTHROPIC_GOOGLE_CLOUD_PROJECT/locations/global/workspaces/$ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID/invoke/v1/messages/count_tokens \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $(gcloud auth application-default print-access-token)" \
    -d '{"messages": [{"content": "Hello, world", "role": "user"}], "model": "claude-opus-5-5"}'
```

### 5. Google Cloud (Vertex AI, Google managed)

```bash
curl https://aiplatform.googleapis.com/v1/projects/$ANTHROPIC_VERTEX_PROJECT_ID/locations/global/publishers/anthropic/models/count-tokens:rawPredict \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $(gcloud auth application-default print-access-token)" \
    -d '{"anthropic_version": "2026-10-21", "model": "claude-opus-5-5",
         "messages": [{"content": "Hello, world", "role": "user"}]}'
```

### 6. Microsoft Foundry

```bash
curl https://$ANTHROPIC_FOUNDRY_RESOURCE.services.ai.azure.com/anthropic/v1/messages/count_tokens \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    -H "api-key: $ANTHROPIC_FOUNDRY_API_KEY" \
    -d '{"messages": [{"content": "Hello, world", "role": "user"}], "model": "claude-opus-5-5"}'
```

## Error codes (endpoint-specific)

| Code | HTTP | Meaning |
|---|---|---|
| `available_tools_limit_exceeded` | 400 | Too many / too large available tools after a message |
| `compaction_block_ambiguous` | 400 | More than one `compaction` block with content |
| `compaction_block_misplaced` | 400 | `compaction` block not first, or in a `system` message |
| `compaction_content_mismatch` / `_signature_invalid` / `_tool_changes_mismatch` | 400 | `compaction` block content/signature/tool changes don't verify |
| `compaction_nothing_to_summarize` | 400 | No user/assistant content to summarize |
| `document_text_limit_exceeded` | 400 | PDFs hold too much text (or too many citable sentences) |
| `media_processing_failed` | 400 | An image/document block is corrupt or wrong file kind |
| `organization_on_hold` | 400 | Organization disabled for trust & safety reasons |
| `organization_url_fetch_disabled` | 400 | URL image/document sources, `web_fetch`, `mcp_servers` turned off |
| `request_body_encoding_invalid` / `_unsupported` | 400 | Bad/unsupported `Content-Encoding` |
| `request_json_values_limit_exceeded` | 400 | Too many JSON values in the request body |
| `tool_name_conflict` | 400 | Tool name collides with another tool / MCP server |
| `tool_reference_unresolved` | 400 | Reference to an undefined tool or MCP server |
| `organization_media_urls_disabled` | 403 | Admin turned off URL image/document sources |
| `request_body_too_large_after_decoding` | 413 | Compressed body exceeds limit once decoded |
| `enforced_spend_limit_reached` | 429 | Monthly API tier usage threshold crossed |
| `compaction_unavailable` | 529 | Transient compaction failure — retry |

General HTTP errors can also occur on any method.
