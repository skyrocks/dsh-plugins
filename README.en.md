# skyrocks · DSH plugins

Twelve small plugins for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (`dsh`):
three dock balance and quota readouts under the composer, one labels every GO model with its monthly
limit in the model picker, one turns "switch model" into tools the model itself can call, one
gives sessions **real deletion** (trash + undo), one reports **where each turn went**, one keeps
**several databases** in Settings so the model can query them, one charts **token usage by day /
week / month** across every session, one triages your **mailbox** on a schedule, and one writes a
daily **news digest** from the categories you pick — both with reviewable reports — and one carries
**the conversation you are having** into another session.

| Plugin | What it does | Shape |
| --- | --- | --- |
| [dsh-deepseek-cost](https://github.com/skyrocks/dsh-deepseek-cost) | DeepSeek balance · current-turn / day / week / month / lifetime spend | dock under the composer |
| [dsh-go-quota](https://github.com/skyrocks/dsh-go-quota) | OpenCode GO 5-hour / weekly / monthly windows | dock under the composer |
| [dsh-bailian-quota](https://github.com/skyrocks/dsh-bailian-quota) | Alibaba Cloud Model Studio Token Plan monthly usage and remaining days, with one-click console login | dock under the composer |
| [dsh-go-model-limits](https://github.com/skyrocks/dsh-go-model-limits) | Official monthly limit for each OpenCode GO model, one colour per price | model menu tag |
| [dsh-model-switcher](https://github.com/skyrocks/dsh-model-switcher) | `find_models` / `switch_model` tools, so the model can look up and switch models in chat | no UI (host tools) |
| [dsh-session-trash](https://github.com/skyrocks/dsh-session-trash) | Delete a session into the trash, undo from the toast, restore or purge under Settings | session context menu + Settings page |
| [dsh-turn-timing](https://github.com/skyrocks/dsh-turn-timing) | Per-turn timing: model / coding / build / test / cleanup, expandable sub-categories | under each turn |
| [dsh-db](https://github.com/skyrocks/dsh-db) | Multi-source database queries: manage sources in Settings, test in place, read-only by default, every write asks | Settings page + host tools |
| [dsh-token-stats](https://github.com/skyrocks/dsh-token-stats) | Day / week / month token usage for every session (subagents included): trend bars, model split, session ranking | Settings page |
| [dsh-news-digest](https://github.com/skyrocks/dsh-news-digest) | Searches live news daily for the categories you pick and writes a reviewable digest | Side panel + report page |
| [dsh-session-handoff](https://github.com/skyrocks/dsh-session-handoff) | One click under an assistant reply sends context to a session in any workspace; handoff_* tools dispatch tasks from the conversation and collect receipts | message actions + session picker |
| [dsh-mail-digest](https://github.com/skyrocks/dsh-mail-digest) | Scheduled IMAP triage: tags each message, threads conversations into a timeline summary, and writes a reviewable report per run | sidebar panel + report page |

<p align="center">
  <img src="assets/deepseek-cost-dock.png" alt="DeepSeek balance and spend dock" width="720">
</p>

<p align="center">
  <img src="assets/go-quota-dock.png" alt="OpenCode GO quota dock" width="720">
</p>

<p align="center">
  <img src="assets/go-model-limits-menu.png" alt="Monthly limit tags in the model picker" width="720">
</p>

<p align="center">
  <img src="assets/session-trash-menu.png" alt="Delete session… in the session context menu" width="720">
</p>

## Install

In the desktop app: Settings → Plugins → Add plugin, paste one of the specs below. Or use the CLI:

```sh
# DeepSeek balance & spend (CDN, reliable behind firewalls)
dsh plugin --profile desktop add "https://cdn.jsdelivr.net/gh/skyrocks/dsh-plugins@main/dist/skyrocks-dsh-deepseek-cost-0.2.5.tgz"

# OpenCode GO quota
dsh plugin --profile desktop add "https://cdn.jsdelivr.net/gh/skyrocks/dsh-plugins@main/dist/skyrocks-dsh-go-quota-0.1.11.tgz"

# Alibaba Cloud Bailian Token Plan quota
dsh plugin --profile desktop add "https://cdn.jsdelivr.net/gh/skyrocks/dsh-plugins@main/dist/skyrocks-dsh-bailian-quota-0.1.7.tgz"

# OpenCode GO model monthly limits
dsh plugin --profile desktop add "https://cdn.jsdelivr.net/gh/skyrocks/dsh-plugins@main/dist/skyrocks-dsh-go-model-limits-0.1.4.tgz"

# Model switcher tools
dsh plugin --profile desktop add "https://cdn.jsdelivr.net/gh/skyrocks/dsh-plugins@main/dist/skyrocks-dsh-model-switcher-0.2.2.tgz"

# Session trash
dsh plugin --profile desktop add "https://cdn.jsdelivr.net/gh/skyrocks/dsh-plugins@main/dist/skyrocks-dsh-session-trash-0.1.6.tgz"

# Per-turn timing
dsh plugin --profile desktop add "https://cdn.jsdelivr.net/gh/skyrocks/dsh-plugins@main/dist/skyrocks-dsh-turn-timing-0.1.12.tgz"

# Database queries
dsh plugin --profile desktop add "https://cdn.jsdelivr.net/gh/skyrocks/dsh-plugins@main/dist/skyrocks-dsh-db-0.2.5.tgz"

# Token usage
dsh plugin --profile desktop add "https://cdn.jsdelivr.net/gh/skyrocks/dsh-plugins@main/dist/skyrocks-dsh-token-stats-0.1.1.tgz"

# Mail digest
dsh plugin --profile desktop add "https://cdn.jsdelivr.net/gh/skyrocks/dsh-plugins@main/dist/skyrocks-dsh-mail-digest-0.4.5.tgz"

# News digest
dsh plugin --profile desktop add "https://cdn.jsdelivr.net/gh/skyrocks/dsh-plugins@main/dist/skyrocks-dsh-news-digest-0.1.2.tgz"

dsh plugin --profile desktop add "https://cdn.jsdelivr.net/gh/skyrocks/dsh-plugins@main/dist/skyrocks-dsh-session-handoff-0.2.2.tgz"

# Or track the GitHub default branch
dsh plugin --profile desktop add github:skyrocks/dsh-deepseek-cost
dsh plugin --profile desktop add github:skyrocks/dsh-go-quota
dsh plugin --profile desktop add github:skyrocks/dsh-bailian-quota
dsh plugin --profile desktop add github:skyrocks/dsh-go-model-limits
dsh plugin --profile desktop add github:skyrocks/dsh-model-switcher
dsh plugin --profile desktop add github:skyrocks/dsh-session-trash
dsh plugin --profile desktop add github:skyrocks/dsh-turn-timing
dsh plugin --profile desktop add github:skyrocks/dsh-db
dsh plugin --profile desktop add github:skyrocks/dsh-token-stats
```

Fully quit and relaunch DSH afterwards (host plugins load at startup). For `dsh web`, use
`--profile web`.

## Plugin index

Add this URL in the experimental plugin market's Discover tab to browse and install all of them:

```
https://cdn.jsdelivr.net/gh/skyrocks/dsh-plugins@main/index.json
https://raw.githubusercontent.com/skyrocks/dsh-plugins/main/index.json
```

Requires the `@deepseek-ai/dsh-experimental-plugin-market-bundle` bundle to be enabled.

## About the monthly limit labels

It only changes the model menu: a small tag after each `opencode-go` model row, with one colour
per price value (`$15`, `$30`, `$60`, `$100` … all distinct; unlimited uses a gradient). The data comes from the
official OpenCode Go pricing docs; the host fetches and caches it (6 hours by default), with the
bundled snapshot as a fallback. No API key is needed. Official DeepSeek account and other providers show no tag.

<p align="center">
  <img src="assets/go-model-limits-tooltip.png" alt="All three plans on hover" width="720">
</p>

Note: the `/model` command popup is not covered (it has no plugin extension point), and the number
is a cap, not the remaining budget for the month.

## About session trash

DSH ships archive only: archiving hides a session and blocks further runs, but its log keeps
occupying disk. This plugin makes deletion two steps: **Delete session…** moves the directory into
`~/.dsh/trash/sessions/`, the toast offers **Undo**, and **Settings → Trash** restores or purges later.

- **Subagent children go with their parent**, so no orphaned lineage is left behind.
- **Refusals are explicit**: an open session (or child), or one with running work, is refused with
  the reason listed.
- **Attachments are shared**: they stay, so disk space is released only when the trash is emptied.

## About the model switcher

It is not a UI plugin: switching models by hand stays on the built-in `/model` popup. It registers
two tools for the model — `find_models` reads what the session can actually switch to, and
`switch_model` applies an exact pick. When one model family has several versions (say `glm-5.3` /
`glm-5.3-flash` / `glm-5.2`), the candidates are listed for you to choose instead of being guessed.

So you just say, in chat:

```
switch to glm
use the fastest one
move to deepseek reasoning
```

It needs DSH `>= 0.2.1-rc.3`; earlier builds exposed the model catalog through
`apiProxy.sessions`, an interface that has since been removed.

## Token usage

**Settings → Token usage** is one page of numbers: **today / this week / this month** cards, a
**day / week / month** stacked bar chart (input / cache / output), a per-model split, and a per-session
ranking (first five rows, then **Load more**). Subagent sessions are included.

- **Source is the local session logs**: every `assistant/message` (plus a failed or retried
  `assistant/attempt` that still reported usage) carries usage. The plugin folds it into one ledger,
  backfills history once, then updates incrementally. No model calls, no session writes, no events.
- **Same accounting as DSH itself**: cache reads and writes are counted separately from uncached
  input; a fork's inherited prefix is never counted twice.
- **The first open backfills**: tens of sessions usually take a few seconds, with visible progress;
  the page can be closed while the host keeps scanning.
- **Ledger**: `~/.dsh/token-stats/usage.json` holds session ids, timestamps, models, and the four token
  counts — no conversation text. Delete it to reset; the next open backfills again.

## Why

- Quota and spend live under the composer — no settings page, no dashboard.
- Token usage lives in one Settings page: today / this week / this month, by model and by session.
- Reads only the key already configured in your DSH profile; never sent to the browser.
- Zero runtime dependencies, no native modules.
- The two docks hide themselves when the session is not on the matching provider.
- Model switching never guesses: candidates come from DSH's own catalog, and multiple versions
  are always listed for the user.
- Sessions can actually be deleted: trash first, undo any time, and no orphaned subagent rows.

## Compatibility

| Plugin | DSH |
| --- | --- |
| dsh-deepseek-cost | `>= 0.2.1-rc.2 < 0.3.0` |
| dsh-go-quota | `>= 0.2.1-rc.2 < 0.3.0` |
| dsh-bailian-quota | `>= 0.2.1-rc.2 < 0.3.0` |
| dsh-go-model-limits | `>= 0.2.1-rc.3 < 0.3.0` |
| dsh-model-switcher | `>= 0.2.1-rc.3 < 0.3.0` |
| dsh-session-trash | `>= 0.2.1-rc.3 < 0.3.0` |
| dsh-db | `>= 0.2.1-rc.2 < 0.3.0` |
| dsh-token-stats | `>= 0.2.1-rc.2 < 0.3.0` |
| dsh-mail-digest | `>= 0.2.2-rc.2 < 0.3.0` |
| dsh-news-digest | `>= 0.2.2-rc.2 < 0.3.0` |
| dsh-session-handoff | `>= 0.2.2-rc.5 < 0.3.0` |

Node `>= 18` (the desktop build ships Node 24). Verified on macOS; Windows and Linux expected
to work.

## Privacy

- Credentials are read from the current DSH profile and used only in the host process.
- No telemetry, no third-party services.
- Only the session-trash, database, token-usage, and mail-digest plugins touch disk. Session trash moves a session
  directory you asked to delete into `~/.dsh/trash` and moves it back when you restore. The database
  plugin writes only its own `~/.dsh/db/sources.json` (data-source metadata), keeps passwords in the
  DSH credential store, and connects only to the addresses you configure. The token-usage plugin writes
  only its own `~/.dsh/token-stats/usage.json` (session ids, timestamps, models, token counts — no text);
  it reads session logs without modifying them. The mail-digest plugin writes only its own settings and local report files, keeps IMAP credentials in the DSH credential store, and connects only to the mailboxes you configure. The other plugins do not modify conversation content:
  the two docks read usage metadata, the switcher only calls DSH's own model catalog and selection
  interfaces, and the limits plugin only reads the catalog and renders labels in the menu.

## Maintaining this repo

`index.json` must satisfy the plugin market's format 1. **One invalid entry makes DSH reject the
whole index** — every plugin disappears from Discover, not just the broken one. The usual mistake is
a 7-character short sha in `source.commit`; format 1 requires the full 40 lowercase hex digits.

```sh
node scripts/check-index.mjs          # check the working copy
node scripts/check-index.mjs --staged # check the staged version
```

A `pre-commit` hook runs this whenever `index.json` is staged and refuses the commit on failure.
**Enable it once after cloning**:

```sh
git config core.hooksPath scripts/hooks
```

The hook prefers DSH's own `parseMarketIndex` (when `.tools/pmi` exists locally) and otherwise falls
back to the dependency-free checker in `scripts/check-index.mjs`. To bypass deliberately:
`git commit --no-verify`.

## License

MIT
