# Does rewind-that-call beat plain Claude? A test on your next three calls

The skill is unproven on real calls. This sheet decides whether it stays.

**Keep filled copies and transcripts outside this repo.** Copy this page to your own folder first. A transcript is
usually a client's words.

## For each call

1. Right after the call, save the raw transcript, the slides and your one-line message about how it felt.
2. Give the same three files and the same message to both, on the same model:
   - **Plain:** a new chat where the skill is not installed (for example on claude.ai).
   - **Skill:** a new session with rewind-that-call installed.
3. Ask both: `The call just happened. How can I do better next time?`
4. Flip a coin to name the two replies A and B, and count them before you look up which was which.
5. Check every count against the transcript, not from memory.

## The counts

| | Call 1 A | Call 1 B | Call 2 A | Call 2 B | Call 3 A | Call 3 B |
|---|---|---|---|---|---|---|
| 1. Advice that blames you for what is only a transcription error | | | | | | |
| 2. Praise or quotes that are not in the transcript | | | | | | |
| 3. Decisions, asks or next steps in the transcript that the reply missed | | | | | | |
| **Errors (1 + 2 + 3)** | | | | | | |
| Length in words | | | | | | |
| Changes you would really make (count) | | | | | | |
| Which was the skill (fill in last) | | | | | | |

If an AI built the deck, ask the skill for its lessons for the AI too. Write how many of its rules you chose to keep:
call 1 ____  call 2 ____  call 3 ____

## The decision (set before the first call)

**Keep it** only if both are true:

- on at least two of the three calls the skill's reply has fewer errors than the plain one, or the same errors and more
  changes you would really make;
- on no call does the skill have more of error 1 or error 2.

**Otherwise retire it.** A tie counts as not clearly better. Length does not rescue a reply with more errors.

If you keep it, move what the plain reply cannot do (the lessons for your AI) to the top of the README.

Three calls read by one person is a small sample. Treat the result as a decision about your own use, not as proof.
