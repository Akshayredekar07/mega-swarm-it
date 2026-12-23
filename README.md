# mega-swarm-it

Turn a rambling idea into a clear spec, ranked ideas and a first build.

This is an agent skill named `mega-swarm-it`.

## What it does

1. Translates a messy request into a short spec and marks its assumptions.
2. Generates many ideas through different lenses.
3. Verifies, attacks and scores the finalists.
4. Optionally builds the chosen idea with software, content or research teams.

## Install

Claude Code (PowerShell, from the repo folder):

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item .\mega-swarm-it "$env:USERPROFILE\.claude\skills\" -Recurse -Force
```

Claude app: zip the `mega-swarm-it` folder and upload it where you manage skills.

## Use

```text
mega swarm: ideas for my first video about testing AI agents
```

Say `ZERG` for more volume, or `go wild` for unverified ideas labelled [INVENTED].

## Limits

- Runs as a single agent when subagents are not available.
- Passes format validation, but has not yet been tested on real tasks.
- Inspired by stream slang. Not affiliated with any streamer.

## License

MIT
