---
title: Route to remote peers
summary: Expose models from another llama-swap host or API provider, listed by hand or discovered from the peer's model list.
category: guides
tags: [peers, remote, networking, discovery, catalog]
config_keys: [peers, peers.*.proxy, peers.*.apiKey, peers.*.enablePassthroughAuth, peers.*.headers, peers.*.models, peers.*.catalog, peers.*.catalog.path, peers.*.catalog.refresh, peers.*.catalog.limit, peers.*.catalog.transitive, peers.*.catalog.context, peers.*.catalog.retry, peers.*.catalog.timeout]
updated: 2026-12-17
---

# Route to remote peers

Declare a peer with the other llama-swap `proxy` URL and its model list. Its models are addressed as
`peer-name/model-id`, so a peer named `sippy` serving `gemma-4-12B` appears as
`sippy/gemma-4-12B`.

```yaml
peers:
  sippy:
    proxy: http://sippy:8080
    apiKey: ${env.SIPPY_API_KEY}
    models: [gemma-4-12B]
```

The peer must be reachable from this host and its API key must match the remote
server. See `guides/api-integration/api-keys-and-auth` for keeping it out of
the committed file.

A client's own `Authorization` and `x-api-key` headers are stripped before a
request reaches a peer, and `apiKey` replaces them. When the client's token
must reach the peer, as with a LiteLLM proxy forwarding a user's Claude token,
turn on `enablePassthroughAuth` and send the peer's key in a header of its own
with `headers`:

```yaml
peers:
  litellm:
    proxy: https://litellm.example.com
    enablePassthroughAuth: true
    headers:
      x-litellm-api-key: ${env.LITELLM_KEY}
```

Without `enablePassthroughAuth` the peer gets only the `headers` key and
rejects BYOK models that expect the user's own token.

`headers` go on every request to the peer, catalog fetches included, and win
over `apiKey` when both set the same header.

## Discover models automatically

Instead of listing every model, let llama-swap read the peer's model list
(`GET /v1/models`) and pick models with `add <regex>` and `remove <regex>`
rules, written as plain strings in `models`:

```yaml
peers:
  kitchen:
    proxy: http://kitchen:8080
    catalog:
      refresh: 120   # seconds between fetches (default 120, minimum 10)
      limit: 512     # most models kept from this peer (default 512)
    models:
      - gemma-4-12B      # plain ID: always routable
      - add qwen         # add catalog models whose ID contains "qwen"
      - remove embed     # then remove the ones containing "embed"
```

- Rules run top to bottom like `grep qwen | grep -v embed`. A `remove` only
  drops models added by earlier `add` rules, so a list cannot start with
  one. Regexes match anywhere in the ID; use `^...$` for an exact match.
- The keyword and regex are separated by whitespace. Quote the entry if the
  regex contains `: ` or starts with a YAML symbol such as `[` or `*`, for
  example `- "add ^qwen: "`. A rule with no regex is an error.
- Plain model IDs are never removed and route even when the peer is down.
- Every peer fetches its model list in the background, even when `models`
  has only plain IDs. Plain IDs receive the peer's catalog metadata (name,
  description, context length, capabilities and reasoning levels) when the
  list contains them; only `add` rules can add other models.
- Omitting `models` discovers everything the peer lists, like
  `add .*`. Any `add` or `remove` rule turns model discovery on.
- Peer models appear in `/v1/models` with the peer's name, description,
  context length and capabilities, and update without a restart.
  A peer that reports the context size only as `max_input_tokens` (LiteLLM)
  or `context_window` gets it copied into `context_length`.
- When the peer reports a wrong context size, set it with `catalog.context`.
  Keys are regexes matched anywhere in the model ID; the longest matching
  pattern wins:

  ```yaml
  catalog:
    context:
      "^glm-5": 200000
      "^glm-5-3": 1048576   # beats ^glm-5 for glm-5-3*
  ```
- Peers that are themselves llama-swap list their own peers' models and
  aliases. Those are skipped unless `catalog.transitive: true`, so two hosts
  that peer with each other do not loop.

## What goes wrong

- **A model is missing.** Check `GET /api/peers`: it shows when each catalog
  was fetched, the last error, how many models were listed and kept, and any
  names dropped by `catalog.limit` or collisions. To fetch a catalog now
  instead of waiting for `catalog.refresh`, use the refresh button beside the
  peer on the Models page, or `POST /api/peers/<peer>/refresh`. It fetches
  at most once every 5 seconds per peer; sooner requests get the last
  result. It refreshes the catalog for any configured peer.
- **Name collisions.** A discovered `peer/model` that matches a local model,
  alias, selector, profile pin or another peer's model is skipped with a
  warning. Local names always win.
- **Peer offline.** The last good list is kept and cached in the store, so
  discovered models still route after a restart; requests fail only when they
  reach the peer. A failed fetch is tried again after `catalog.retry` seconds
  (default 15), doubling up to `catalog.refresh`, so a peer that was down at
  startup is picked up without waiting a full refresh.
- **Slow model list.** One fetch may take `catalog.refresh` seconds, at most
  60. A peer that needs longer, such as a large proxy listing thousands of
  models, keeps failing; raise `catalog.timeout`.
- **Selectors and profile pins** can name `kitchen/some-model` before it has
  been discovered. If the model never shows up, the request fails like any
  unknown model.
