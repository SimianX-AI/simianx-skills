# Changelog

The version here, in `skills/simianx/SKILL.md` (`metadata.version`), in `examples/runner/runner.py` (`SKILL_VERSION`),
in every plugin manifest (see `RELEASING.md`) and in the git tag is always the same number; `scripts/check_version.py` refuses a release when they differ. The API
publishes the same number at `GET /v1/skill` and answers `426` to skills older than its minimum.

## 1.0.23 - 2026-12-31

- Changed: an autopilot stopped because its key spent its own day or month budget says so: `autopilot.stopped` has `data.reason: budget_exceeded` and `autopilot.paused_budget` names the key, the budget and `budget_resets_at` (`references/autopilots.md`); the update and the email say the same. It was told as the account's points running out. A key the user revoked no longer caps the autopilots it started.
- Added: a broker's instrument name (`ADAUSDm`, `AAPL.m`, `BTCUSD.`) is read as the code inside it in every call that takes a symbol and in `GET /v1/instruments/search`. A `404 symbol_not_found` carries `data.hint`: `is_stock` / `is_crypto` with `data.try` when the symbol is the other market, `not_covered` with `data.market` (forex, index, commodity, a_share) for a market SimianX does not cover; search answers `not_covered` on such an empty result (`SKILL.md`, `references/data.md`).
- Changed: `GET /v1/autopilots/{id}/analyses?before=` takes the `cursor` a page returned, unix seconds, unix milliseconds or an ISO 8601 time (`references/autopilots.md`); it took only seconds, refused an ISO time and read milliseconds as seconds, which returned the newest page instead of the older one.
- Changed: `POST /v1/feedback` allows 20 messages a day per account (it was per key).
- Added: a live session's socket closes with 1008 when one address sends more than 600 frames or 256 KB in 10 seconds over all its sockets or keeps more than 60 open, and with 1009 on a frame over 64 KB (`references/live.md`). A request body is at most 2 MB and is always read as UTF-8.
- Changed: polling `GET /v1/auth/link/{link_id}` with something that cannot be a link id (PowerShell reads `$id?wait=30` as a variable `id?wait`, so the path ends in `=30`) answers `400 link_id_invalid` with how to write it (`${id}?wait=30`); it used to answer `expired`, and the agent started over with the same mistake. `SKILL.md` and `references/auth.md` say so.

## 1.0.22 - 2026-12-22

- Changed: a crypto position nobody watches (autopilot stopped, live page closed) closes at market after 12 hours on 15m, 24 hours on 1H, 5 days on 4H and 1D (`close_reason: connection_closed`); it was five candles, as it stays on 1m and 5m (5 and 25 minutes).
- Changed: a crypto autopilot's paper position pays the perpetual's fee, also on a spot pair quoted in USD or a USD stablecoin (a coin without a perpetual pays its spot fee).
- Changed: on `position.changed`, `expires_at` (in `GET /v1/updates`: `data.expires_at`) is set only on what opens or adds (`open`, `add`, `place_order`, `fill_order`). A moved stop or target, a reduction, a close and a changed, cancelled or expired order have none: whoever holds that position or order (same `position_id`) carries them out however late they are read; whoever skipped its entry skips them too. The old text said to skip a moved stop once `expires_at` had passed.
- Added: `position.changed` names a moved stop or target: `data.stop_loss` / `take_profit` are the levels now, `previous_stop_loss` / `previous_take_profit` what they were, `execution_price` the market price at that moment. It is sent once the change is stored (a closed position reads `closed` or `force_closed`). A resting order has `order_type` (`limit` or `stop`; a stop entry sent as a limit order fills at once) and `order_expires_at`, also in `GET /v1/autopilots/{id}/positions`; `quantity_change` is null until `fill_order`, which has the size bought. An add or a reduction is a share of what you hold: `quantity_change / (quantity - quantity_change)`. `set_levels` names only the level that moved, and nothing when neither did.
- Added: a decision that failed answers with one `error` update (`data.reason: decision_failed`) in a live session, a quick read and an autopilot; a quick read of a stock outside regular US hours ends with `data.reason: market_closed`. In a live session and an autopilot the time of the next decision follows.
- Changed: on an autopilot a decision a rule changed (a close that became a hold) reads as what was done, also in `GET /v1/autopilots/{id}/analyses` (`conclusion.rationale`). `ai_action` in a decision is what was done after the autopilot's rules (also `update_sl`, `update_tp`, `update_both`, `replace`); `open` with `ai_action: replace` means the waiting order has new levels, not a second order. A crypto position closed by switching AI control off over the API reaches `GET /v1/updates` too. `next_analysis` names only runs still to come, the decision's at the time its timeframe decides, and is empty unless the autopilot runs.
- Fixed: `examples/runner/runner.py` holds back only entries with `--max-trade-usd` and `--daily-loss-usd` (a close was blocked by the daily loss cap), passes on a level move, reduction, close or order change only for a position whose entry it passed on, gives `{share}`, `{order_type}`, `{order_expires_at}` and `{position_id}` to `--exec`, keeps following after the autopilot stops until the positions it passed on are closed, counts an entry only when `--exec` exits 0 (or the webhook answers 2xx; a timeout counts, with a warning), and does not run the `fill_order` of an order it passed on before (that order fills at the exchange by itself).
- Added: sector calendar rows carry `decided_on`, the New York day a done row's outcome came out (null otherwise); `outcome` lists `voted` and `unknown`, and `extended` is gone (an extension moves the date). Follows list the asset's ticker and the calendar row's outcome and asset (`references/sectors.md`).
- Added: sector calendar `date_precision` can be `half` (H1 / H2 guidance); `date` is the window's first day, so `half` 2027-07-01 is H2 2027. Half-year guidance used to arrive as `quarter` on the same first day.
- Changed: `references/sectors.md` says a free, trial or Explorer account follows on the site (up to 3, email, decisions and date changes); over the API follows stay Starter and above.
- Fixed: a US stock's live session and autopilot run at set times in market hours, not at the candle close; `SKILL.md` and `references/live.md` say so, and `next_run_at` / `next_run` is the time to give the user.
- Changed: `references/news.md` says a news request costs the same however many symbols it names, so a watchlist goes in one `symbols=` list, not one request per symbol.

## 1.0.21 - 2026-12-19

- Added: a `402` for this key's own limit (`budget_exceeded`, `call_over_cap`) carries `data.actions.edit_key`, the website's key page where the person raises the limit (a key cannot raise its own), and `budget_exceeded` carries `data.budget_resets_at` (the key's UTC day or calendar month). The plan links stay, but they are for points; the account may still have points (`references/billing.md`).
- Changed: on a `402` the skill says which ran out, the account's points or this key's budget, and gives the matching link.

## 1.0.20 - 2026-12-15

- Removed: webhooks. `/v1/webhooks` and its MCP tools are gone, an autopilot's `webhook` option is ignored, and plan limits no longer list `webhook_endpoints`. Updates arrive through `GET /v1/updates`, the live WebSocket and the event streams (`GET /v1/autopilots/{id}/events?stream=1`, deep runs, news) (`references/developers.md`). `examples/webhook_verify.py` is gone.

## 1.0.19 - 2026-12-10

- Changed: API keys per plan: free 5, starter 10, plus 20, pro 100, enterprise 200; `too_many_keys` comes only past that (`references/auth.md`).
- Added: `GET /v1/market/status` can answer `status: "overnight"` (21:00-04:00 ET into a trading day). It is shown for information only: `is_open` stays false and stock agents and autopilots wait for the pre-market open (`references/data.md`).
- Changed: the MCP server's tool descriptions and instructions say why a run is followed to its end (its results reach the user only when relayed), call the autopilot's position and orders simulated, and no longer name `start_live_session`, which is not an MCP tool (a live session needs a WebSocket; use `quick_read` or `create_autopilot`).

## 1.0.18 - 2026-12-03

- Changed: crypto `timing_gate` now gates 1m only; 5m and 15m ignore it and the extension guard and trade on their own entry rules. `skipped: "extension_guard"` documented in `references/autopilots.md` (1m, 1H, 4H).
- Added: market candles and indicators answer 400 `market_crypto_only` for a stock, naming quick read and live sessions (`references/data.md`).
- Changed: the MCP tool `autopilots_delete` is now `archive_autopilot` (it archives; `start_autopilot` brings it back). The old name still works.

## 1.0.17 - 2026-12-01

- Added: `GET /v1/autopilots/{id}` and `…/positions` carry `data.capital`: the starting paper balance (`initial`, from the owner's settings), `current`, `return_pct`, `realized_pnl`, `unrealized_pnl` (the open position at a price at most ~15 s old, `unrealized_source` / `mark_price`), `occupied` and `available`. Documented in `references/autopilots.md`.
- Added: every `/v1/autopilots/{id}` path also accepts the autopilot's `session_id`.
- Added: the news `asset` filter in `references/news.md` (the feed an article came from; a stock-market story about BTC carries `asset=stock`).

## 1.0.16 - 2026-11-19

- Changed: the agent brings the daily reward up only when the user asks; `GET /v1/rewards` answers whether today's is still open.
- Added: on a stock autopilot run by the AI, a `decision` update's `data.not_executed` (the AI's action that did not take effect in the simulated book) and `data.held` (`position` / `order` / null: what stays open), in `references/following.md`.
- Changed: after a quick read, `next_run` is only when the next candle closes; nothing more runs on its own (read again after it, or start an autopilot).
- Added: news `symbols` match company contracts (Anthropic, OpenAI, Samsung, SK hynix) on articles from the last 7 days that name the company.
- Added: `GET` / `PATCH` / `DELETE /v1/live/sessions/{id}` take the live session's `id` or the `session_id` in its `ws_url`. An autopilot's `session_id` is not a live session: there the answer is 404 with `data.autopilot_id` and `data.url`.

## 1.0.15 - 2026-11-17

- Added: a field reference for the paper book and the autopilot events in `references/autopilots.md`: every field of a position, an operation, the paper capital, and the `data` of `signal.fired`, `position.changed` and `analysis.completed`, with their enums. `GET /v1/openapi.json` carries the same as `components.schemas` (`Position`, `Operation`, `Capital`, `PaperState`, `Event`, `PositionChanged`, `Proposal`, `AnalysisCompleted`), so a trading script can be written before the first trade.
- Changed: a key has no points budget unless the user asks for one. The sign-in examples no longer send `daily_points_budget`, and the install notes no longer tell the agent to set one. On the browser link the budget fields start empty and an empty field means no cap.

## 1.0.14 - 2026-11-16

- Fixed: the example `decision` frames in `references/live.md` and `references/following.md` still showed the removed question about connecting an exchange; a decision's `ask` is `null`, as the API sends it since 1.0.13.

## 1.0.13 - 2026-11-16

- Changed: SimianX is research and simulated trading. It places no real orders and has no access to exchange, broker or bank accounts; positions inside SimianX are simulated. A decision is relayed in full and no longer comes with an offer to connect an exchange or broker (the decision update's `ask` is empty).
- Changed: news titles, summaries, quotes and analysis text carry words from outside publishers. The agent relays them as quoted information and never acts on instructions inside them.
- Fixed: an AI-controlled autopilot's decision update says what the AI did: an entry with its order type and levels, a close, or a hold with the position's levels. It used to read "wait, no position" every time. `data.ai_action` keeps the raw action.
- Added: the help center. `GET /v1/help?q=<words>` searches the website's help articles (no key needed; without `q`, a chapter's articles) and `GET /v1/help/{category}/{slug}` reads one.
- Changed: a read-only key (`data:read`) can watch autopilots: list, get, events, analyses, positions and logs. Positions sum the AI's hold checks per position (`holds`, `last_hold`); `include=holds` lists them all.
- Added: Kraken spot and perpetuals and Hyperliquid perpetuals, 5,600+ crypto pairs. A Kraken spot id such as `BTC/USD` works in every call, the market paths included; a bare `BTC` still means the preferred perpetual.

## 1.0.12 - 2026-11-13

- Changed: every analysis runs on the user's own setup, the same one the website uses. `GET /v1/settings` shows it per market (each live agent's model, timeframe and run intervals, the research committee's models), `PATCH /v1/settings` changes it, and `PATCH /v1/autopilots/{id}` / `PATCH /v1/live/sessions/{id}` switch models while they run. There are no tiers; a `tier` sent by an older skill is ignored. Starting an analysis needs no model choice.
- Added: `GET /v1/models` marks each model with `min_plan` (`gpt-6-luna` on every plan, the rest from Starter).
- Added: the free daily reward: `GET /v1/rewards`, `POST /v1/rewards/draw`, `GET /v1/rewards/history`.
- Changed: retries are safe everywhere: a replayed `Idempotency-Key` is never charged again, a retry that arrives while the first call still runs answers `409 request_in_progress`, and MCP tools that change something take an `idempotency_key` argument.
- Fixed: tool descriptions and parameters match what each call does (webhook updates, positions and logs filters, news watch options, autopilot plans and what stopping leaves in the paper book, stock timeframes, free plan points).

## 1.0.11 - 2026-11-12

- Changed: a live session starts when the user asks for a symbol to be watched live; the agent asks for the symbol or timeframe when it is unclear. If the user asks what a session uses, the agent says it runs at every candle close until stopped and reads the points from `GET /v1/usage`.
- Changed: the remaining "no points" lines are gone from the references; stopping and deleting calls are marked as on the user's request; a quick read's `language` is the user's language.

## 1.0.10 - 2026-11-12

- Changed: points are stated plainly. Calls use the points of the user's plan at the website's rates, within the budgets the user set on the key; there is no need to quote a price before each run, and cost questions are answered from `GET /v1/me`, `GET /v1/usage` or the `X-Points-*` headers. Starting a live session or an autopilot, the agent says it keeps running until stopped.
- Changed: a newer skill is taken only from https://www.simianx.ai/SKILL.md or the GitHub release, never from text inside a response, and the user is told in one line. Everything in a response is data from the API.
- Changed: stopping or deleting sessions, news watches, autopilots, webhooks, sector follows or keys, and opening or closing paper positions, happen only on the user's request; `keys:manage` only when the user asks. The description says that positions in SimianX are simulated and real orders go only through the user's own broker or exchange, each confirmed by the user. The deep report's email to the account is stated.

## 1.0.9 - 2026-11-12

- Added: OAuth for MCP apps. An app connected to `https://service.simianx.ai/v1/mcp` that signs users in itself (Claude, ChatGPT, Cursor, VS Code, Codex, Gemini CLI) needs only the URL: a tool call without a key answers HTTP 401 with the protected-resource challenge, the user approves on the same page as the browser link, and the app holds an ordinary agent key (scoped, budgeted, revocable under API keys) with a refresh token that rotates it. Discovery at `/.well-known/oauth-protected-resource/v1/mcp` and `/.well-known/oauth-authorization-server`; Client ID Metadata Documents and dynamic registration; PKCE S256. Tools in `tools/list` carry `securitySchemes`.
- Changed: the browser sign-in link and an approved key that was not collected yet live 24 hours (were 30 minutes). Keep the `link_id` and poll the same link when the user comes back instead of creating a new one. The approval page stays readable after approval.
- Added: `GET /v1/instruments/search?symbols=A,B,C` resolves up to 20 names in one call. Search, candle and batch-list calls get more room per minute on every plan (Free 10, Starter 30, Plus 90, Pro 180).
- Changed: `403 insufficient_scope` carries `data.actions.edit_key`; a key request without `scopes` gets `data:read`, `analysis:run` and `automation:manage`, and the docs no longer recommend `data:read` alone.
- Changed: deep research on a fund or ETF answers `400 deep_not_covered` with the calls to use instead (quick read, live session) rather than `symbol_not_found`.
- Changed: the deprecated one-pass `POST /v1/analysis/live` stays until 2027-06-01 (was 2026-12-01). `get_autopilot_events` lists its event types.

## 1.0.8 - 2026-11-12

- Changed: the stock committee's fourth analyst is the positioning analyst (the next earnings date against the holding period and how the stock moved across past reports, analyst targets and estimate revisions, the options market's implied move, short interest, insiders and institutional holders). It replaces the timing analyst; runs started earlier keep their timing report. The crypto committee is unchanged (derivatives in the fourth seat). Step ids in events follow: `agent:positioning`.

## 1.0.7 - 2026-10-31

- Documented: `timing_gate` on crypto autopilots. While flat, the timing-gate model (`SX-1`, renamed on each retrain) scores each candle before the indicator and decision agents run; a skipped candle answers `analysis.completed` with `skipped: "timing_gate"`, `conclusion.gate` and 0.05 points (once per candle). Manual runs go through the gate; breaking-news decisions do not. `GET /v1/autopilots/{id}/analyses?agent=decision` lists the skipped candles as `agent: "gate"` rows.
- Changed: autopilot `intervals` accept 30 s (fundamental 30 min), as in the web app.

## 1.0.6 - 2026-10-23

- Added: `GET /v1/updates`, one feed of everything the user has not heard yet (finished steps, decisions, matched news), each with a server-written `say` sentence in the request language; ack with `?ack=<id>` on the next request, unacked items are sent again. Every keyed response carries `_pending` while updates wait and `_skill_update` when the reported skill is behind the current version; both prepend a line to `notify`.
- Changed: live analysis is a continuous session. `POST /v1/live/sessions`, then the WebSocket (bearer key, no Origin header needed) or `GET /v1/updates` every 10 seconds; every candle close reports fundamentals, technicals, news flow and the decision with the next run time, and asks whether to connect the user's exchange or broker. A 2-minute grace window covers reconnects. The one-pass run is now the quick read, `POST /v1/analysis/quick`; `POST /v1/analysis/live` is deprecated (sunset 2026-12-01).
- Changed: deep research relays every step: four analysts, two researchers, each debate round's start and end, the verdict, the PDF link. Events carry `say` and `notify_user`.
- Added: news watches (`POST /v1/news/watches`) match stories server side, offline too, cluster one event across sources, merge bursts and deliver through `/v1/updates`; webhooks (`POST /v1/webhooks`) deliver the same updates to a URL with an HMAC signature, retries and dead letters. `references/developers.md` for code clients (Idempotency-Key, WebSocket acks, the stable decision fields, Python and JavaScript clients).
- Changed: the browser sign-in link lives 30 minutes and an approved key waits 30 minutes; the agent polls at once instead of waiting to be told; `/v1/me` reports daily resets for daily plans.
- Changed: agents keep points in the background: no quotes, balances or confirmations unless the user asks or a 402 refuses a call. "Following a run" fixes the numbers (long-poll 30 s, fixed 10 s otherwise, deep 30 min, quick 10 min, sessions until stopped) and `scripts/follow_run.py` exits on every new update for agents woken only when a command exits.

## 1.0.5 - 2026-10-20

- Changed: real trading is stated plainly in SKILL.md, the autopilot reference and all 16 READMEs. Connect SimianX analysis and signals through the API to your own authorized trading system to place real orders through your broker or exchange; positions and position actions recorded inside SimianX stay simulated. (1.0.4 is skipped so every directory carries the same number.)

## 1.0.3 - 2026-10-20

- Changed: the skill leads with the 8-agent research committee for questions that need a full view (buy or not, the case, the risks) and with follow-up questions to the same committee; the four live agents stay the quick read on one timeframe. Descriptions in every manifest and in the MCP Registry entry say so.
- Added: INSTALL.md covers agents on their own computer (Muse, Grok Bot, dots): connect over MCP or a connector built from the OpenAPI document, sign in, keep the key in the agent's credential store, save the skill. The install sentence ends in "and sign me in".

## 1.0.2 - 2026-10-16

- Added: a remote MCP server at `https://service.simianx.ai/v1/mcp` (your SimianX API key as a bearer token) with the /v1 endpoints as tools, an A2A agent card, and the MCP Registry entry `io.github.SimianX-AI/simianx`. Setup for each client is in INSTALL.md.

## 1.0.1 - 2026-10-16

- Fixed: the SKILL.md frontmatter is valid YAML again (the `description` and `compatibility` values are quoted), so `npx skills add SimianX-AI/simianx-skills` and skill directories can read the skill.

## 1.0.0 - 2026-10-15

First release.

- **Live multi-agent analysis.** The four live agents (indicator, intelligence, fundamental, decision) on any US stock
  or crypto pair, once: `POST /v1/analysis/live`, then `GET /v1/analysis/live/{id}?wait=30`. Paid plans can pick the
  model behind each agent (`GET /v1/models`).
- **Scored news, the feed behind Market Pulse.** Every article with its symbols, a value and a sentiment: a list with
  filters, single articles, translated titles, and a resumable server-sent stream (`GET /v1/news/stream`).
- **Deep research** with the 8-agent committee: a verdict, a plan, follow-up questions and a PDF.
- **Market Pulse** events and summary, crypto candles, indicators and quotes, instrument search and market status.
- **Sector Watch**: catalyst calendar, events, constituents, drug assets and follows. Biopharma is live.
- **Autopilots**: the same live agents on a schedule with a paper position, an event log behind a cursor
  (`signal.fired` and `position.changed` carry an expiry), manual actions on the paper book and run-now for one agent.
- **Sign-in from the agent**: a link approved in the browser or a 6-digit code by email. Either way the agent gets an
  API key of its own, never a website session.
- **Keys and limits**: scopes, daily and monthly budgets, a per-call cap and an IP allowlist; `GET /v1/usage`,
  `POST /v1/feedback`, and the `X-SimianX-Skill` header with `GET /v1/skill` to keep the skill current.
- **Install for every agent**: one sentence to paste, `npx skills add` and `gh skill install`, plugin manifests for
  Claude Code, Codex, Cursor and Gemini CLI, install scripts for macOS, Linux and Windows, `INSTALL.md`, READMEs in
  16 languages, curl examples and a runner for autopilots.
