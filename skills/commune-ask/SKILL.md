---
name: commune-ask
description: Read a Commune wiki and ask the author up to three questions worth talking through, each one aimed at a page that is out of date, two pages that disagree, or a page that should exist. Use when the author asks to be interviewed, says "ask me questions" or "what should I write about", or wants old pages refreshed with nothing dictated yet. Requires the wiki's installed commune CLI; writes dumps/<date>.questions.md, then hands the spoken or typed answer to commune-dump.
metadata:
  version: "0.1.0"
  commune-schema: "1"
---

# commune-ask

Read the wiki, ask a few good questions, stop. The author answers in one go,
usually out loud. Nothing in `src/content/` is written or edited here.

Run every command from the wiki root, the directory holding `src/content` and
`node_modules`. Pass no `--root`. `$COMMUNE` is the executable path step 1
prints; run it directly, with no `node` in front. `scripts/` is in this skill's
own folder, not the wiki's: stay at the wiki root and call the script by its
full path.

## Rules

- **Three questions at most.** They get one short recording back, not one
  answer each. Fewer, better questions get more of it.
- **Ask for a story, a change or a disagreement**, never for a yes, a list or a
  fact. "What happened after you moved off the laptop?" gets a page. "Is this
  page still accurate?" gets a yes.
- **Name one thing the author can picture**: a day, a machine, a person's
  reaction, a decision. "Tell me about the distance between those two" is an
  essay prompt; ask about the moment that caused it.
- **Every question rests on something you read.** Name the page and what it
  says, and claim no more than it says: a plan on a page is not proof it
  happened. If you cannot point at the line, drop the question.
- **Old is not wrong.** A date only tells you where to look. A page is stale
  when a sentence on it is contradicted by a newer page, names a date that has
  passed, or describes as current something the wiki has since moved on from.
- **Look it up first.** Never ask what the files, git or the CLI can answer.
- Never suggest an answer or guess at why something changed.
- Do not ask about money, health, family or a named private person unless a
  public page already discusses it.
- Never install anything. Never commit the questions file.

## Steps

1. **Preflight.** Run `node scripts/preflight.mjs`. On success it prints one
   line, the CLI path; call it `$COMMUNE`. Any non-zero exit is a stop: show its
   line, install nothing. Read every `--json` payload through
   `... --json | node scripts/preflight.mjs --schema`.

2. **Map the wiki.** Run `$COMMUNE graph query --json` once. Each entry carries
   its title, file, `updated` date, `updatedSource` and `inbound` links. Trust
   an `updatedSource` of `frontmatter` over any other; `git` can be a bulk edit.
   The graph leaves private notes out; so do you, unless the author names one.
   Then read every earlier `dumps/*.questions.md`, so nothing already asked is
   asked again, answered or not, and the dumps from the last month, so nothing
   just answered is either. Never quote a dump in a question. If the author
   named a subject, keep to it.

3. **Read for candidates.** Read the newest pages and updates first, since they
   are the best evidence of what is true now. Then read the most linked pages
   and the oldest ones that speak in the present tense. Read research only when
   a candidate points there. Collect:
   - **Stale**: the sentence, and the newer page or passed date that dates it.
   - **Contradiction**: both sentences, and both files.
   - **Missing**: a subject three or more pages lean on that has no page.
     Pipe the subjects, one per line, to `$COMMUNE graph related - --json`. A
     subject has a page only when it equals a returned `matched` or `title`.
     Check the rest against step 2's titles and the filenames in `src/content`,
     which include private notes; drop any that turn up.

4. **Choose.** Rank by how much one answer would change: how many pages it
   touches, how many pages link to those, and whether only the author could know
   it. Merge candidates one story would settle. Take the top three. A missing
   page has no links to count, so weigh it by how many pages lean on it, but
   never ask a weak question to fill a place. If only one is good, ask one. If
   none is, say so and stop.

5. **Write the file.** Output: `dumps/<yyyy-mm-dd>.questions.md`; create
   `dumps/` if the wiki has none. If the path exists, use
   `<date>-2.questions.md` and count up from there. Per question: `## 1.` and
   the question in one or two plain sentences, then `**Why.**` with each file
   and the sentence quoted from it, then `**Feeds.**` with the file paths an
   answer would change, or `new:<collection>` for a missing one.

6. **Ask.** Print the questions alone, numbered, without the evidence, then the
   path. Say: *"Answer in any order, in one go. Skip what bores you."* Stop.

7. **Save the answer, then hand it off.** When it comes, first append it
   verbatim to the questions file under `## Answer`. Then list the pages it
   bears on, most affected first, one line each. It may answer none of your
   questions; go by what was said, and offer a new page when none fits. Ask
   which to do first, then say: *"Run `commune-dump`"* with that page as the
   target and the whole answer verbatim. One page per run; dump the same answer
   again for the next page. What the author skipped stays skipped.

## Stop conditions

- Preflight failed, or a payload is not schema 1 → show the line, stop.
- The questions are printed and unanswered → stop. Do not answer them yourself
  and do not draft.
- The author already has something to say → that is a dump. Name `commune-dump`.
