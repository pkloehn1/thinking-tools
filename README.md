# thinking-tools

A Claude Code plugin — **`thinking-tools`** — a problem-framing toolkit. When the
user brings a *problem to think through* rather than a task to build, it matches the
problem's shape to a fitting framework, offers a short menu, and applies it to turn
vague input into usable data points. Portable and conformant with the open
[Agent Skills](https://agentskills.io) specification.

Designed to compose with
[`karpathy-guidelines`](https://github.com/pkloehn1/karpathy-minimalism): that skill
recognizes "this is a problem to frame, not a task to build" and hands off here.

## What's inside

| Component | Name | Purpose |
|---|---|---|
| Skill | `thinking-tools` | Shape → tool routing across 13 frameworks (5 Whys, OODA, Eisenhower, SCAMPER, First Principles, ...), a concise menu, and applying the picked one |

## Install

```text
/plugin marketplace add pkloehn1/thinking-tools
/plugin install thinking-tools
```

Or test locally:

```bash
claude --plugin-dir /path/to/thinking-tools
```

## Scope

This skill **frames**; it does not write code. It turns a vague problem into framed
data points and a chosen method — pair it with a build/edit skill for the work itself.

## Attribution

The frameworks are established, widely-taught methodologies credited to their
originators (e.g. 5 Whys — Sakichi Toyoda / Toyota; OODA — John Boyd; the
urgent/important matrix popularized via Dwight D. Eisenhower; SCAMPER — Bob Eberle;
Six Thinking Hats — Edward de Bono). This plugin describes how to apply them and
vendors no third-party text or code. See [`NOTICE`](NOTICE).

## Versioning

[SemVer](https://semver.org) via the `version` field in `.claude-plugin/plugin.json`;
see [`CHANGELOG.md`](CHANGELOG.md).

## License

[MIT](LICENSE).
