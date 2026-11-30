# The Funniest Excuse for Skipping a Meeting

[![make.fun](https://make.fun/badge/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334.svg)](https://make.fun/bounty/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334)
[![rank](https://make.fun/badge/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334/rsronihasan5/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334/rank.svg)](https://make.fun/bounty/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334)
[![reward](https://make.fun/badge/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334/rsronihasan5/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334/reward.svg)](https://make.fun/bounty/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334)

Entry for the [make.fun "The Funniest Excuse for Skipping a Meeting" bounty](https://make.fun/bounty/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334): a program that writes one funny excuse line to `/output/entry.txt`.

## The entry

> I was on my way but Google Maps rerouted me through a drive-through and now I have 40 nuggets and no meeting.

109 characters. One concrete scene with escalation — on my way, rerouted,
drive-through, 40 nuggets, no meeting — and a double punchline that snaps
shut without explaining itself.

## How it works

`main.py` (Python 3 standard library only) validates the line against the
gate (1–140 characters, single line, not only whitespace), cleans only the
contents of the output directory (never the directory itself), writes
`entry.txt`, then reads it back and verifies it byte for byte.

```sh
python3 main.py            # writes /output/entry.txt
OUTPUT_DIR=/tmp/out python3 main.py
```

## Candidates

Ten candidates were generated and strict-judged against the published judge
brief (excuse first, then laugh, then sounds-real, then fresh, then tight).
See [CANDIDATES.md](CANDIDATES.md) for the full table — the chosen line was
the only one scoring 5/5 on every criterion. Backups: the parrot that learned
"let's circle back", and the autocorrect that turned "on my way" into a
resignation.
