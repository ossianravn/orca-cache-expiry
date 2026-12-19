# Prompt cache for Orca

Prompt cache for Orca is a plugin for [Orca](https://orca.dev), an app for running coding agents side by side. It shows how much time each of your Claude Code sessions has left before its prompt cache expires.

Claude Code keeps your conversation in a [prompt cache](https://code.claude.com/docs/en/prompt-caching), so each message costs the full price only for new text. The cache expires one hour after the last request with a Claude subscription, and after five minutes with an API key. Your next message then costs more, because Claude Code has to store the whole conversation again.

The plugin needs [cache-expiry-handoff](https://github.com/ossianravn/cc-cache-expiry-handoff), a free mod for Claude Code. A mod is a plugin that adds its own interface to Claude Code. The mod works out the time for each session, and this plugin shows the times in Orca.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/panel-dark.webp">
  <img src="docs/images/panel-light.webp" width="349" alt="The Prompt cache panel with four sessions. acme-web has 41 minutes left and keeps warm at 16:28. acme-api has 52 minutes left and hands off at 16:39. design-system is in use. release-notes has expired. The status bar below the panel counts down for acme-web.">
</picture>

*The panel in Orca's right sidebar, with the status bar below it. The sessions are examples.*

## What the mod does

The mod runs in your Claude Code sessions. It shows a countdown above the prompt. Two minutes before the cache expires, or at another time that you choose, it does one of three actions. The panel in Orca shows which one, and when.

| In the panel | What the mod does at that time |
| --- | --- |
| `Notifies at 16:28` | Shows a message in Claude Code and a system notification. This is the default. |
| `Keeps warm at 16:28` | Sends a request that restarts the countdown. The request costs about a tenth of the normal input price of the conversation. |
| `Hands off at 16:39` | Runs a handoff skill. The skill in the mod writes notes to `HANDOFF.md` in your project, so that a new session can continue the work. |

Keep warm and Hand off count towards your Claude usage or your API bill. To choose an action, run `/cache-expiry` in a Claude Code session. Your choice also applies to new sessions.

## Install

You need:

- Orca 1.4.248 or later. `orca --version` shows your version. The plugin is tested on Windows 11.
- A version of Claude Code that supports mods. The mod is tested with versions 2.1.306 to 2.1.319 and with 2.1.348.

Open Orca, and then run the commands in a terminal.

1. Install the mod in Claude Code:

   ```sh
   claude plugin install cache-expiry-handoff --marketplace ossianravn/cc-cache-expiry-handoff
   ```

2. Ask Orca for the plugin:

   ```sh
   orca plugin install ossianravn/orca-cache-expiry
   ```

   Orca lists the access that the plugin gets. It also prints the same command with `--approve` and a code at the end.

3. Read the list, and then run the command with `--approve` that Orca printed.

4. Run `/reload-plugins` in each Claude Code session that is already open, or restart the session.

5. Send a message in a Claude Code session.

Within a minute of Claude's reply, the status bar in Orca shows the time left, such as `Cache 59:30`. With a five-minute cache, it starts below `Cache 5:00`.

## See all sessions

Click the gauge icon at the top of Orca's right sidebar. The panel lists the open Claude Code sessions on your computer, with the one that expires first at the top. Sessions outside Orca are included, for example in the Claude desktop app.

Each session shows the time left and the next action of the mod. The line below shows the workspace, the size in tokens and the model. While Claude works, the session shows `In use`. After the cache expires, it shows `Expired`.

Click a session that runs in Orca to open its workspace.

## Status bar

The status bar shows the time for the session that expires first. The text is amber when five minutes or less are left. When all sessions are in use or expired, it shows `Cache in use` or `Cache expired`.

- Click it to open the workspace of that session.
- Point at it to see the time for all sessions.

## If the panel shows no sessions

1. Check that Claude has replied at least once in a session that is still open.
2. Update the mod. The panel needs version 0.3.0 or later:

   ```sh
   claude plugin update cache-expiry-handoff@cc-cache-expiry-handoff
   ```

3. Run `/reload-plugins` in the sessions that were open when you installed or updated the mod, or restart them.

## Access and stored data

Orca asks you to approve this access:

| Access | What the plugin uses it for |
| --- | --- |
| Run its own code with the access of your user account | To read the status files of the sessions |
| Read your projects and workspaces | To show the project and workspace of each session |
| Open and change your workspaces | To open a workspace when you click a session |

The plugin creates the folder `~/.claude/cache-expiry-handoff/sessions`. If you have set `CLAUDE_CONFIG_DIR`, the folder is under that path. While the folder exists, the mod writes one status file for each session to it. A status file contains the session's folder, model, number of tokens and times.

The status files stay on your computer. While Orca runs, the plugin deletes the file of a session about 10 minutes after the session ends.

## Update and remove

To update the plugin and the mod:

```sh
orca plugin update ossianravn.cache-expiry
claude plugin update cache-expiry-handoff@cc-cache-expiry-handoff
```

Then run `/reload-plugins` in your open Claude Code sessions, or restart them. The [upgrade notes of the mod](https://github.com/ossianravn/cc-cache-expiry-handoff/blob/main/docs/upgrading.md) list the settings that change.

To remove it:

1. Uninstall the plugin:

   ```sh
   orca plugin uninstall ossianravn.cache-expiry
   ```

2. Close your Claude Code sessions.
3. Delete the folder `~/.claude/cache-expiry-handoff/sessions`. The mod writes status files until the folder is gone.

The mod continues to work in Claude Code. To remove it too, run `claude plugin uninstall cache-expiry-handoff`.

## More information

- [Settings and costs of the mod](https://github.com/ossianravn/cc-cache-expiry-handoff#settings)
- [Develop this plugin](docs/development.md)
- [Report a problem](https://github.com/ossianravn/orca-cache-expiry/issues)
- [MIT license](LICENSE)
