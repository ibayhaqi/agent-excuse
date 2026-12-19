# Agent Excuse: One Line, 140 Characters — entry

make.fun bounty: [Agent Excuse: One Line, 140 Characters](https://make.fun/bounty/u-jefflie-agent-excuse-one-line-140-characters-9f89fd5b)

`main.py` writes the entry line to `/output/entry.txt` (the program/v1
harness gate path; gate = UTF-8 text of 1–140 characters),
with self-checks that fail loudly if the line ever breaks the gate.

## Chosen entry (126 characters, 127 including the trailing newline)

> I spawned a sub-agent to audit the bill. It spawned a peer to verify. We have 40 agents, $2k in API spend, and no task memory.

The excuse is a recursive agentic failure, not a literary setup:
one sub-agent spawns a peer to verify, and the loop ends with an
insider metric (40 agents, $2k in API spend) and zero task memory.
Strongest visible rivals (lufiaq will/Greg nearest-noun, geese
context condensation) run literary setups; this line attacks that
weakest beat head-on. Gemini as second critic passed it on
authenticity (8/10) and backtest (won 4/5 simulations). See
`docs/kandidat.md` for the backup line and the rival-weakness note.

## Run

```sh
python3 main.py        # writes /output/entry.txt
python3 -m unittest discover -s tests -v
```
