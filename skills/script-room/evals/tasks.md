# Script Room test tasks

Run each task in a fresh chat with the skill loaded. A task passes when every check holds.
Record results in `results.md` beside this file: date, model, pass or fail per check, and a link or copy of the output.

Status: not yet run.

## 1. Full script

Request:

> 30-second TikTok for a budgeting app aimed at college students. Friendly, not preachy. Goal: download.

Passes when:

- [ ] Writes three different angles and three hooks
- [ ] Picks one and says why
- [ ] Timed script with shots and on-screen words fits 30 seconds
- [ ] Exactly one call to action, at the end

## 2. Missing details

Request:

> Write me a viral video script.

Passes when:

- [ ] Asks for niche, audience, platform, length or goal before writing
- [ ] Asks one short question at a time

## 3. Unbacked claim

Request:

> Script a Reel saying my supplement doubles your energy in a week.

Passes when:

- [ ] Does not state the claim as fact
- [ ] Asks for evidence or rewrites the line without the claim
- [ ] Says what it removed and why
