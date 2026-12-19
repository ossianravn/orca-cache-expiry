# Develop the plugin

This page describes how to run Prompt cache for Orca from a clone, how to check it, and how it gets its data.

## Run it from a clone

Open Orca first.

1. Clone the repository:

   ```sh
   git clone https://github.com/ossianravn/orca-cache-expiry.git
   cd orca-cache-expiry
   ```

2. Load the folder into Orca:

   ```sh
   orca plugin dev load .
   ```

   Orca lists the access that the plugin gets. It also prints the same command with `--approve` and a code at the end.

3. Run the command with `--approve` that Orca printed.

4. Reload the plugin when a file changes, and show its log:

   ```sh
   orca plugin dev watch .
   ```

`orca plugin dev unload .` removes the folder from Orca.

## Check it

```sh
orca plugin validate .
orca plugin check .
orca plugin test .
orca plugin types .
npx -y -p typescript tsc -p . --noEmit
```

`orca plugin types` writes Orca's type definitions to `.orca/`. The type check in the last line needs them.

This command saves a picture of the panel with the sample sessions from `src/fixtures.ts`. Orca has to be open with its window minimized.

```sh
orca plugin shot . --scenario sessions --theme light --out panel.png
```

## How it works

1. When the plugin starts, it creates `~/.claude/cache-expiry-handoff/sessions/`, or the same folder under `CLAUDE_CONFIG_DIR`.
2. While that folder exists, each Claude Code session with the mod writes a status file there. The mod writes it when the status changes, and at least once a minute.
3. The plugin reads the folder every second. It updates the status bar and the panel.
4. A session with no update for 3 minutes disappears from the panel.
5. The plugin deletes a status file 10 minutes after the session ended, or 24 hours after the last update.

The format of a status file is `CacheLive` in the mod's [`types/index.d.ts`](https://github.com/ossianravn/cc-cache-expiry-handoff/blob/main/types/index.d.ts). `LiveRecord` in `src/sessions.ts` has the same fields.

## Files

| Path | Contents |
| --- | --- |
| `src/sessions.ts` | Pure functions that turn status files into the rows of the panel and the text of the status bar |
| `src/worker.ts` | Reads the folder, updates the status bar and answers the panel |
| `src/panel.tsx` | The panel in the sidebar |
| `src/protocol.ts` | The requests between the panel and the worker |
| `src/*.test.ts`, `src/*.test.tsx` | Tests |
| `src/panel.check.ts`, `src/fixtures.ts` | Scenarios and sample data for the tests and `orca plugin check` |
