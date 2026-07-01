# open-webui-pipelines

A single [Open WebUI **Pipelines**](https://github.com/open-webui/pipelines) plugin,
`image-diff-pipeline.py`, that routes a chat request to one of two
OpenAI-compatible models depending on whether the request contains media
(images/video) or is plain text.

It is a fork of the stock Open WebUI "OpenAI pipeline" example that adds
automatic **content-vs-text** model selection, so multimodal requests get sent
to a vision-capable model while text-only requests go to a cheaper/faster text
model — transparently, without the user having to switch models.

## What it does

`image-diff-pipeline.py` defines a `Pipeline` class (display name
*"Default Pipeline Fork (Content vs Text)"*) implementing the Pipelines
`pipe()` interface:

1. On each request, it inspects the incoming `user_message`, `messages`, and
   `body` for any sign of media.
2. If media is detected, it forwards the request to `DEFAULT_MEDIA_MODEL`
   (a vision model); otherwise it uses `DEFAULT_MODEL` (a text model).
3. It forwards the (lightly sanitized) request body to an OpenAI-compatible
   `/chat/completions` endpoint and streams or returns the response.

### How media detection works

The request is classified as a media/vision request (`_is_media_analysis_request`)
if **any** of the following are true:

- A message part (recursively) has a `type` containing `image` or `video`.
- A `media_type` / `mime_type` / `content_type` field starts with `image/` or
  `video/`.
- A value is a data URI (`data:image/...`, `data:video/...`) or a string whose
  path ends in a known media extension (`.png`, `.jpg`, `.jpeg`, `.gif`,
  `.bmp`, `.tiff`, `.svg`, `.webp`, `.avif`, `.heic`, `.heif`, `.mp4`, `.mov`,
  `.avi`, `.mkv`, `.webm`, `.mpg`, `.mpeg`, `.m4v`).
- An `asset_pointer` (ChatGPT-style attachment reference) resolves to media.
- Top-level `body` keys `messages`, `files`, `attachments`, `inputs`, `input`,
  `media`, or `assets` contain any of the above.

The scan is depth-first with cycle protection (it tracks visited object ids),
so deeply nested or self-referential payloads are handled safely.

### Request forwarding

Before forwarding, `pipe()` builds `payload = {**body, "model": <selected model>}`
and removes the Open WebUI bookkeeping keys `user`, `chat_id`, and `title`
(which upstream OpenAI-compatible APIs reject). It POSTs to
`urljoin(OPENAI_BASE_URL + "/", "chat/completions")` with a
`Bearer <OPENAI_API_KEY>` header. If `body["stream"]` is truthy it returns the
raw line iterator (`r.iter_lines()`) for streaming; otherwise it returns the
parsed JSON. Errors are caught and returned as an `"Error: ..."` string.

## Configuration (Valves)

The pipeline exposes four **valves**, editable in the Open WebUI admin UI or via
environment variables (env vars take precedence at startup):

| Valve | Env var | Default | Purpose |
|-------|---------|---------|---------|
| `OPENAI_API_KEY` | `OPENAI_API_KEY` | `""` | Bearer token for the upstream API. |
| `OPENAI_BASE_URL` | `OPENAI_BASE_URL` | `https://api.openai.com/v1` | Base URL of the OpenAI-compatible endpoint. |
| `DEFAULT_MEDIA_MODEL` | `DEFAULT_MEDIA_MODEL` | `qwen3-vl-235b-thinking-fp8` | Vision model used when media is detected. |
| `DEFAULT_MODEL` | `DEFAULT_MODEL` | `ring-1t-fp8` | Text model used otherwise. |

> The default model names are placeholders from the author's setup. Point them
> at whatever models your `OPENAI_BASE_URL` actually serves.

## Requirements

See [`requirements.txt`](requirements.txt): `requests` and `pydantic`. The
`schemas` import and `pydantic` are supplied by the Pipelines framework host at
runtime; they are pinned so the file can also be linted or run standalone.

## Compatibility

This is a **Pipelines** plugin (the standalone
[`open-webui/pipelines`](https://github.com/open-webui/pipelines) server), not a
native Open WebUI Function. It uses the current `pipe()` /
`on_startup` / `on_shutdown` / `Valves` API and connects to Open WebUI through
the standard **Pipelines / OpenAI API** connection. Any Open WebUI release that
supports the Pipelines connection (Open WebUI ≥ 0.3.x, when Pipelines was
introduced) can use it.

## Installation

1. Run an Open WebUI Pipelines server and connect Open WebUI to it
   (Admin Settings → Connections → add the Pipelines URL and API key).
2. Add `image-diff-pipeline.py` to the Pipelines server — drop it in the
   server's `pipelines` directory, or upload it via
   **Admin Settings → Pipelines → Upload**.
3. Install `requirements.txt` in the Pipelines environment
   (`pip install -r requirements.txt`) if `requests` is not already present.
4. Set the valves (API key, base URL, and the two model names) for your
   environment.
5. Select the *"Default Pipeline Fork (Content vs Text)"* model in a chat.
   Text prompts route to `DEFAULT_MODEL`; prompts containing images/video route
   to `DEFAULT_MEDIA_MODEL`.
