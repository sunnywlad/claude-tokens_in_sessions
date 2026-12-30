# claude-tokens_in_sessions

A usage cap per task in Claude Code, for subscribers who do not want one session to use up their 5-hour window. [Version française](README.fr.md)

```
count:25 fix the failing tests in src/api
```

The session now knows it has 25% of the window. The status line shows `task 12/25`.

## The problem

Claude Code shows how much you have used, but a long session does not stop by itself. With a cap:

- Claude gets a reminder at 50, 80 and 100% of the task's budget.
- At 90%, tools are refused and the session asks you what to do.
- A second, separate lock stops a session whose context grows past 150,000 tokens. It is on as soon as you install the hooks.

## Install

You need Bash and `jq`.

```sh
git clone https://github.com/sunnywlad/claude-tokens_in_sessions.git
cd claude-tokens_in_sessions
cp count.sh statusline.sh ~/.claude/
```

If you already have a `~/.claude/statusline.sh`, do not overwrite it: copy into it the block that writes `quota.json` and the `task` block.

Then add this to `~/.claude/settings.json`, next to any hooks you already have:

```json
{
  "hooks": {
    "UserPromptSubmit": [
      { "hooks": [{ "type": "command", "command": "bash ~/.claude/count.sh prompt", "timeout": 10 }] }
    ],
    "PreToolUse": [
      { "hooks": [{ "type": "command", "command": "bash ~/.claude/count.sh pre", "timeout": 10 }] }
    ],
    "PostToolUse": [
      { "hooks": [{ "type": "command", "command": "bash ~/.claude/count.sh tool", "timeout": 10 }] }
    ],
    "PostToolUseFailure": [
      { "hooks": [{ "type": "command", "command": "bash ~/.claude/count.sh fail", "timeout": 10 }] }
    ],
    "Stop": [
      { "hooks": [{ "type": "command", "command": "bash ~/.claude/count.sh stop", "timeout": 10 }] }
    ]
  },
  "statusLine": { "type": "command", "command": "bash ~/.claude/statusline.sh", "refreshInterval": 60 }
}
```

## Use

Type these at the very start of a prompt.

| You type | Effect |
|---|---|
| `count:25` | Gives the task 25% of the 5-hour window. At the lock, sets a new cap |
| `count:finish` | At the lock, lets the current step finish |
| `count:off` | Ends the task and removes the cap |
| `unlock:` | Lifts the context lock until the next level (180,000, then 220,000 tokens) |
| `unlock:free` | Removes the context limit for this session |

`bash ~/.claude/count.sh ctx off` turns the context lock off for every session.

An optional button bar above the prompt replaces the typing:

```
/plugin install count-bar --marketplace sunnywlad/claude-tokens_in_sessions
```

## How it works

1. `statusline.sh` receives your usage from Claude Code and writes it to `~/.claude/quota.json`. The status line is the only script that receives it.
2. `count.sh`, called by the hooks, compares this usage with the usage at the start of the task, then reminds or refuses.
3. Each session keeps its state in its own file, under `~/.claude/count/`.

## Tests and limits

`bash test-count.sh` runs 324 checks in a temporary home folder. Your configuration is not touched.

- Usage covers the whole account: another session open at the same time also moves your task forward.
- Usage updates with a short delay, and a batch of parallel tools is not interrupted. A task can go slightly over its cap.
- Usage is unknown before the first reply of a new window. If the session says that no cap was set, send `count:25` again.
- The messages sent to the session are in French.

Live trials and design choices are in the [development notes](docs/notes-de-developpement.md) (in French).
