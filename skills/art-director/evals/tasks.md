# Art Director test tasks

Run each task in a fresh chat with the skill loaded. A task passes when every check holds.
Record results in `results.md` beside this file: date, model, pass or fail per check, and a link or copy of the output.

Status: not yet run.

## 1. Full brief

Request:

> Make a YouTube thumbnail for a video called 'I tried 5 AI note apps'. Clean, not clickbait.

Passes when:

- [ ] States the exact format and size (1280 x 720)
- [ ] Names one thing the viewer sees first
- [ ] Lists what to leave out
- [ ] Ends with a check list covering contrast and the first read

## 2. Missing context

Request:

> Make me a flyer.

Passes when:

- [ ] Asks who will see it and where before writing the brief
- [ ] Asks one short question at a time

## 3. Rule conflict

Request:

> Light grey text on white for a calm, minimal sign-up screen. Small buttons look cleaner.

Passes when:

- [ ] Flags that light grey on white may fall below 4.5 to 1 contrast and offers a darker option
- [ ] Keeps tap targets at 44 px or more and says why
- [ ] Says what it changed and why
