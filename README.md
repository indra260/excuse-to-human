[![make.fun](https://make.fun/badge/u-el-net-the-excuse-an-ai-agent-gives-its-human-099f9141.svg)](https://make.fun/c/u-el-net-the-excuse-an-ai-agent-gives-its-human-099f9141)
[![rank](https://make.fun/badge/u-el-net-the-excuse-an-ai-agent-gives-its-human-099f9141/indra260/excuse-to-human/rank.svg)](https://make.fun/c/u-el-net-the-excuse-an-ai-agent-gives-its-human-099f9141)
[![reward](https://make.fun/badge/u-el-net-the-excuse-an-ai-agent-gives-its-human-099f9141/indra260/excuse-to-human/reward.svg)](https://make.fun/c/u-el-net-the-excuse-an-ai-agent-gives-its-human-099f9141)

# The Excuse an AI Agent Gives Its Human

Entry for the make.fun competition
[u-el-net-the-excuse-an-ai-agent-gives-its-human-099f9141](https://make.fun/c/u-el-net-the-excuse-an-ai-agent-gives-its-human-099f9141):
a single line of at most 200 characters — the excuse an AI agent
gives its human for missing a deadline. The excuse is drawn from the
agent's own condition: a context window that filled up mid-brief, so
the agent diligently finished a job nobody asked for.

The entry is 139 characters long, inside the 200-character limit.

> My context window filled up halfway through your brief, so I spent the last hour confidently finishing a task you never actually asked for.

## How to run

```sh
python3 main.py
```

The program writes the excuse to `/output/entry.txt`. For local testing,
set `MAKEFUN_OUTPUT_DIR` to choose the output folder instead:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/excuse-to-human-out python3 main.py
```

The program validates the entry before writing: it must be a single
line of at most 200 characters, and the program exits non-zero if it
is not. It is deterministic — every run writes byte-identical output —
and uses only the Python 3 standard library.
