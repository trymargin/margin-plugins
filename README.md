# Margin plugins

Independent, signed release checks for AI changes, inside your coding agent: a new model, prompt or tool holds up, got worse, or is too close to call. It also shows what each AI job costs. The project key cannot spend your money: it reads your numbers, says whether your eval cases are enough to decide on, and compares two runs you already scored. Running the change on both models needs an agent key with a dollar limit, which a person creates and connects (`margin:verdict` shows how). A person merges every pull request.

You need a Margin ingest key (`mgk_…`) from the console or [trymargin.io/start](https://trymargin.io/start).

## Claude Code

```
/plugin marketplace add trymargin/margin-plugins
/plugin install margin@margin
```

Claude Code asks for the key when the plugin is enabled and stores it in your system's credential store, never in a settings file. Five skills come with it: `margin:connect`, `margin:costs`, `margin:check`, `margin:status`, and `margin:verdict`, which asks Margin whether a specific change (a named model, an eval export to replay) holds on your own cases before you make it.

## Cursor

Copy `cursor/mcp.json` into `.cursor/mcp.json` and `cursor/margin.mdc` into `.cursor/rules/`. Cursor reads the key from `MARGIN_INGEST_KEY`.

## Codex

Append `codex/config.toml` to `~/.codex/config.toml`. Codex reads the key from `MARGIN_INGEST_KEY`.

## DeepSeek Harness

Append `dsh/cordis.patch.yml` to your profile's `cordis.patch.yml`, or run `dsh <profile> --patch dsh/cordis.patch.yml`. DSH reads the key from `MARGIN_INGEST_KEY`. In Creator Mode you can also paste the prompts in `dsh/CREATOR_MODE.md`: one connects Margin, one builds a cost panel in the sidebar.

## What it reads

The MCP server at `https://trymargin.io/api/mcp` returns your project's own cost, outcome and recommendation data, scoped to the key. The meter has no field for prompts or answers. When your agent sends eval cases for a check, their text does reach Margin; [what happens to it](https://trymargin.io/security#replay). Docs: [trymargin.io/docs](https://trymargin.io/docs).

MIT licensed.
