# ne-observability

Local observability for every profile on a [Hermes Agent](https://github.com/NousResearch/hermes-agent) install. Adds an **Observability** page to Hermes Desktop and an `/obs [days]` slash command.

What it shows, per profile or across the whole instance:

- **Tokens, calls and reported cost**, split into main-model and auxiliary-model usage
- **Models** used, with input, output and cache-read tokens
- **Crons**: LLM usage per scheduled job (runs, tokens, tokens per run, models, last run)
- **Aux tasks**: which auxiliary tasks (titling, compression, and so on) cost the most
- **Skills triggered**, **subagents** spawned, and **permission issues** (denied or timed-out approvals, blocked tools, provider 401/403 errors)

Filters: time range (1/7/30/90 days), profile, and **Kanban board**.

## Install

```bash
hermes plugins install nacke81/hermes-ne-observability
```

Restart Hermes Desktop, then open **Observability** in the sidebar. In any chat, `/obs 7` prints a markdown summary of the last 7 days.

## How it works

- **Tokens, models, cost and crons** are read directly from each profile's `state.db`, so you get full history from day one.
- **Skills, subagents, approvals and permission issues** come from plugin hooks. They are recorded from the day you install the plugin.
- **Board filter**: Hermes doesn't tag sessions with a Kanban board, so the plugin matches each Kanban worker session to a board's task runs by profile and start time. Subagents inherit their parent's board. Expect about 99% coverage; when runs overlap, the most recent one wins. Crons belong to no board.
- **Cost** is whatever your providers report. Subscription and some OpenAI-compatible providers report nothing, so cost shows $0.

## Privacy

Nothing leaves your machine. Hook events are metadata only (names, statuses, token counts, short redacted error snippets), written to `<hermes root>/plugin-data/ne-observability/events.db`. Events older than 180 days are pruned. No API keys or network calls.

## Compatibility

Requires Hermes >= 0.21. The plugin reads Hermes's internal SQLite schemas (`state.db`, `kanban.db`). A Hermes update that changes those schemas can break a section until the plugin is updated. Please open an issue if that happens.

## declare-app gate: inline block for public repos

A public repo cannot call the private reusable workflow, so the gate is inlined. Canonical: `nacke81/build-tracker/.github/workflows/declare-app.yml`. The block below is the exact step (strips `<!-- ... -->` comments first, rejects a placeholder value such as `<app-id>`). Paste it as the `steps:` of the `declare-app` job in `.github/workflows/declare-app.yml`, keeping the job name `declare-app / declare-app`.

```yaml
      - name: PR body has an App line
        env:
          PR_BODY: ${{ github.event.pull_request.body }}
          EVENT: ${{ github.event_name }}
        run: |
          case "$EVENT" in pull_request*) ;; *) echo "not a pull_request event: nothing to check"; exit 0 ;; esac
          python3 -c '
          import os, re, sys
          body = os.environ.get("PR_BODY") or ""
          body = re.sub(r"<!--.*?(?:-->|\Z)", "", body, flags=re.S)  # an App line inside an HTML comment (the PR template) is not a declaration
          m = re.search(r"^[ \t]*(?:[-*>][ \t]+)?app[ \t]*:[ \t]*([^\r\n]*)", body, re.I | re.M)
          val = m.group(1).strip() if m else ""
          if val and (re.search(r"[<>]", val) or re.search(r"app-id", val, re.I)):
              print("::error::App: line is still the template placeholder. Replace it with a real STATE.md app id or `App: none (<reason>)`.")
              sys.exit(1)
          none = re.fullmatch(r"none\b[ \t]*(?:\((.*)\))?", val, re.I) if val else None
          if not val:
              print("::error::PR body has no `App:` line. Add `App: <app-id>` (STATE.md app id) or `App: none (<reason>)`.")
              sys.exit(1)
          if none and not (none.group(1) or "").strip():
              print("::error::`App: none` needs a reason. Write `App: none (<why this is not a project>)`.")
              sys.exit(1)
          print("ok: App: " + val)
          '
```

## License

MIT
