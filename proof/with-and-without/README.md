# With and without the skill

| Test | Model | With the skill | Without | Out of |
|---|---|---|---|---|
| [call-1](call-1/) | Sonnet 5.6 | 11.0 | 10.3 | 13 |
| [call-1](call-1/) | Opus 5.6 | 12.3 | 9.5 | 13 |
| [call-2](call-2/) | Sonnet 5.6 | 12.0 | 11.2 | 13 |
| [call-2](call-2/) | Opus 5.6 | 11.7 | 10.2 | 13 |
| [call-3](call-3/) | Sonnet 5.6 | 11.2 | 11.3 | 13 |
| [call-3](call-3/) | Opus 5.6 | 12.7 | 11.0 | 13 |

Each score is the average of three runs, each marked by two markers. With three runs a side, a gap under a point can be chance.

## How it was run

- 24 December 2026, in Claude Code subagents that do not load the author's own settings.
- Both sides got the same task and files. The only difference: one side was first told to read `SKILL.md` as of commit `2c4f064`, as "a guide for this kind of work, use what helps".
- The scoring sheet was written before any run. It was written by an agent that had read the skill, so it may favour what the skill looks for.
- Two Opus 5.6 agents marked the answers without being told which side wrote them. They got the answers in opposite orders.
- Every run is published here, whichever way it went. An earlier round on a smaller model is left out, because it is no longer the kind of model people use for this.
- All three calls are invented: people, firms and figures.
- On Opus, most of the gain is in one place: the transcripts contain figures the recorder misheard, and without the skill Opus told the speaker to correct several of them. On Sonnet the gain was uneven: in call 1, two of the three runs with the skill still did it.

## What is in each folder

- `task/`: what both sides were given
- `scoring-sheet.md`: the sheet the markers used
- `answers/`: all answers, named by model, side and run
- `marks.csv`: every score from both markers
