# The Herdbell format

*Version 1, draft, 2026-12-04.*

A **bell** is a program, or a plugin inside one, that runs coding agents and says what each of their threads is doing, so that other programs, such as [Tabherd](https://github.com/tabherd/tabherd), can show each thread exactly and steer it. This is what a bell does and how others read it.

A **thread** is one conversation with an agent. A **turn** runs from a prompt being sent until the agent stops: it has answered, failed, or been cancelled.

A bell does up to three things:

1. **Writes a status file for each thread.** Every bell does this.
2. **Says how to steer a thread,** in that file: a link that opens it, and commands that send it a prompt or cancel its turn. Optional.
3. **Runs hooks** when a thread's state changes. Optional.

## Where

Everything is under Herdbell's folder: `HERDBELL_HOME` if it's set, or else `.herdbell` in the user's home folder (`~/.herdbell`, or `%USERPROFILE%\.herdbell` on Windows).

Each bell writes its status files to its own folder, `status/<bell>/`, named after it. A bell's name is lowercase letters, digits and hyphens, such as `herdbell-editor`. A bell makes its folder if it isn't there.

## The status file

One JSON file for each open thread, in UTF-8, named anything that's unique to the thread and ends in `.json`. Readers go by what's in it, not by its name.

```json
{
  "herdbell": 1,
  "bell": "herdbell-editor",
  "version": "1.31.0-hb.0.2.0",
  "thread": "4f6c2a1e-9b0d-4c3e-8f7a-2d5b1e0c9a84",
  "agent": "zed",
  "title": "Fix the login redirect",
  "folder": "/Users/you/source/app",
  "state": "waiting",
  "waiting": { "tool": "terminal", "detail": "npm test" },
  "error": null,
  "changed": "2026-12-04T15:21:07Z",
  "pid": 48211,
  "started": "2026-12-04T09:02:44Z",
  "actions": {
    "open": "herdbell-editor://agent/thread/4f6c2a1e-9b0d-4c3e-8f7a-2d5b1e0c9a84",
    "send": ["hbe", "agent", "send", "4f6c2a1e-9b0d-4c3e-8f7a-2d5b1e0c9a84"],
    "cancel": ["hbe", "agent", "cancel", "4f6c2a1e-9b0d-4c3e-8f7a-2d5b1e0c9a84"]
  }
}
```

| Field | |
|---|---|
| `herdbell` | This format's version: `1`. |
| `bell` | The bell's name, the same as its folder's. Readers go by the folder; a hook, which has no folder, goes by this. |
| `version` | The bell's version, as its users see it, such as `1.31.0-hb.0.2.0` or `0.3.1`. See [Versions](#versions). |
| `thread` | The thread's ID, as the bell knows it. When the thread is another agent's session that has an ID of its own, such as Claude Code's or Codex's, it's that ID, so a reader that also reads the agent's own files shows the thread once. |
| `agent` | The agent running the thread, such as `zed`, `claude-code`, `codex` or `gemini`. |
| `title` | The thread's title, or `null` until it has one. |
| `folder` | The full path of the folder the thread works in, or `null`. |
| `state` | `working`, `waiting`, `idle` or `cancelled`. See below. |
| `waiting` | While `state` is `waiting`: `tool`, the tool waiting for approval, or `null` when the agent is asking the user a question, and `detail`, what the tool wants to do, such as a command line or a file's path, or the question. Otherwise `null`. |
| `error` | If the last turn ended in an error, its message. Otherwise `null`. |
| `changed` | When `state` last changed, in UTC, in ISO 8601. |
| `pid` | The process ID of the program that wrote the file. |
| `started` | When that process started, in UTC, in ISO 8601, or `null`. A reader that can check it tells the bell from another process that's since been given the same ID. |
| `actions` | How to steer the thread, or `null`. See below. |

The states:

- **`working`:** a turn is going.
- **`waiting`:** a turn is stopped until the user approves a tool, or answers the agent's question.
- **`idle`:** no turn is going. The last one finished, or failed, in which case `error` says why.
- **`cancelled`:** no turn is going. The last one was cancelled.

There are no others. A reader skips a file whose `state` it doesn't know, so a new state would raise `herdbell`.

A status file holds no prompts and no replies. It says what a thread is doing, not what's in it.

### Actions

Each one is optional. A reader offers only the ones a file has.

- **`open`:** a link that brings the thread's window forward, with the thread showing. Its scheme is one the bell's app registers with the system, so the link works whether or not the app is running, and a reader can keep it to reopen the thread after its file is gone.
- **`send`:** a command that sends the thread a prompt, as a list of its program and arguments. The reader adds the prompt as one more argument. The program is an executable, not a script such as a `.cmd` or `.bat` file on Windows, since readers run it without a shell.
- **`cancel`:** a command that cancels the thread's turn, in the same form.

## Writing

- Write a thread's file when its thread opens, and again whenever anything in it changes.
- Replace a file whole: write to a new file in the same folder, with a name that doesn't end in `.json`, then rename it over the old one, so a reader never sees half a file.
- Remove a thread's file when the thread closes, and every file of your own when your program exits.
- On starting, remove any of your folder's files whose `pid` isn't running: they're left from a crash.

## Reading

- Watch `status/` and the bells' folders in it.
- Skip any file that doesn't parse, whose `herdbell` or `state` you don't know, or whose `pid` isn't running, or is running but started at another time than `started` says.
- Ignore fields you don't know.

## Versions

- **The format's version** is `herdbell`, a whole number. It goes up only for a change that would break readers, such as a field changing what it means. A new field doesn't raise it, since readers ignore fields they don't know.
- **Each bell's version** is its own, numbered the way its host expects: a VS Code extension's is `major.minor.patch`, and Herdbell Editor's is the Zed release it's built on with its own version after it. A bell writes it in `version`. Readers show it, and may warn about one known to be broken, but never compare one bell's version with another's, or take it to say which format a bell writes: `herdbell` says that.

## Hooks

A bell that runs hooks runs a command of the user's choice for any of these events:

| Event | When |
|---|---|
| `turn_started` | A prompt is sent and a turn starts. |
| `approval_needed` | A turn stops to wait for the user's approval or answer. |
| `tool_started` | The agent starts a tool. |
| `turn_ended` | A turn finishes or fails. |
| `turn_cancelled` | A turn is cancelled. |

The command gets the thread's status file, as it is after the event, on its standard input, with `event` added, and with `tool` added for `tool_started`. Hooks run in the background. A hook that fails, or that's still running after ten seconds, is logged and stopped. It never holds up the agent. Where hooks are set up is up to each bell.

## Safety

- Anything that can write to Herdbell's folder can already run programs as the user, so a status file gives no new power. Even so:
- A reader runs `send` and `cancel` only when the user asks, only for a file whose `pid` is running, and directly, never through a shell, so nothing in a file or a prompt is read as shell syntax.
- A reader opens `open` only when the user asks, and only if it's a link, not a file's path.
