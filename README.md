# Can a prompt grade job postings the way I do?

I'm a product manager. I was reading dozens of job postings a week and sorting them by gut, so I tested whether a prompt could apply my rules consistently. I wrote my criteria down as instructions for an AI model and then checked whether it agreed with me.

This repo is that test: the instructions for each version, thirty real postings, my grades, the model's grades, and what I learned from the gaps. It is a small project, and I'm treating it as an eval, not a finished tool. It is still changing; see the [CHANGELOG](CHANGELOG.md).

I wrote the criteria and graded every posting myself.

## How it works

1. **The rules.** Hard filters (location, required years, estimated pay, migration-heavy roles, explicitly sales-driven roles) that turn a posting into a Pass. Soft flags that each count one (sales language, unknown package, travel over 10%, and so on). Stretch items that cap a grade at B-. Boosts that cancel a flag. A grade table from A down to Pass. See [grader_instructions.md](grader_instructions.md).
2. **The key.** I graded each posting myself, from the posting text only, before looking at what the model said.
3. **The run.** A fresh Claude model sees only the instructions and the facts from one posting at a time, so it can't lean on anything else I told it.
4. **The score.** Exact matches, and matches within one grade step. My bar was 7 of 10 exact and 9 of 10 within one, and never grading a Pass as an A or B+.

The grader sees the posting only. It does not know the company, the industry, or whether I'd enjoy working there. That is a separate question I track on its own.

## Results

I tuned the rules on the first ten postings, then tested on ten it had never seen.

| Version | What changed | Exact (of 10) | Within one (of 10) |
|---|---|---|---|
| v1 | First draft, written from my criteria | 3 | 9 |
| v1.1 | Added a stretch item for required skills I lack, and a boost for strong duty matches | 7 | 10 |
| v1.2 | Expanded my strengths list to everything my resume supports | 6 | 9 |
| v1.3 | Clarified that prototyping with AI coding tools is not engineering fluency | 8 | 10 |
| v1.4 | Fixed how "years" wording is read (soft vs. required) | see below | |
| v1.5 | No cap on required-skill gaps; travel, sales-word and boost rules; run three times | see below | |

On the ten postings it had never seen, v1.3 scored **3 exact and 8 within one**. That misses my bar. No Pass was graded as an A or B+, so the safety rule held. The full tables are in [postings_and_grades.md](postings_and_grades.md).

**Ten more postings (December 28, 2026).** I graded ten more from the text, then ran the grader blind. v1.3 matched me exactly on 4 of 10, v1.4 on 3, and v1.5 on 4, 5 and 5 across three runs. v1.5 was steadier (seven of ten postings got the same grade all three times) but not closer to my grades. I wrote the v1.5 rules after seeing these ten, so that is not a clean test.

## What I learned

- **Tuning on the set you score on flatters you.** 8 of 10 looked good until fresh postings gave 3 of 10. That drop is the most useful number in the repo.
- **The answer key has to be clean.** My first grades on the second set were mixed up with things the grader can't see: whether I'd already applied, whether I liked the industry, a friend's opinion of an employer. I re-graded posting-only before scoring. A key that leaks preferences makes a good grader look bad.
- **Keep "do I want it" separate from "is it a good fit on paper."** I now track those as two ratings. Only the second is the grader's job.
- **Fix rules, not cases.** Each version change came from a reason I could state as a general rule. When a fix only worked for one posting, I left it out.
- **Some misses are real disagreements, not bugs.** On two software roles I graded lower than the grader because of a soft "recommended years" range plus a distant domain. The rules say a soft range doesn't count, and my gut says it does. I haven't resolved that, and I don't think the instructions should paper over it.
- **Rules alone chase a feeling.** The grader only takes points off for things the rules name. I take points off when a role feels wrong: on-site, a laundry list of requirements, heavy travel, a product built for a sales team. Almost every miss since v1.3 is the grader grading higher than me.
- **One run proves little.** The same posting flipped by two or three grades between runs on identical facts, so I now run each posting three times.
- **One missing fact moves a lot.** When a posting lists no pay, the rules grade it C ("key fact unknown"). I graded the same posting a B. This is the first rule I'd change.

## Limitations

- One person graded everything. The "right answer" is my judgment, not a ground truth.
- Twenty postings is a small sample, and ten of them were used for tuning.
- The scores were produced with my own candidate profile, which I haven't published. The profile in the instructions here is an example; your results will differ.
- The grader is a written prompt and a model, not code. It is not a production system.
- A model's answers can vary from run to run. The first three versions were run once; v1.5 was run three times per posting.

## Use it yourself

Copy [grader_instructions.md](grader_instructions.md), replace the example profile with your own (location, pay floor, years, real strengths, real weak spots), and delete any hard filter that isn't yours. Then grade ten postings yourself, from the text alone, and compare. Expect to change the rules after the first round.

## What's next

v1.5 is my baseline. The next version will be built around my graded postings and the reasons I gave for each grade: facts like location, pay floor and minimum years stay as rules, and the feel I bring to a posting gets learned from examples. I'll test it on postings I haven't graded yet, and compare it to v1.5. When I disagree with a grade on a real posting, I log it with my reason.

## License

MIT. See [LICENSE](LICENSE).

## Files

- `grader_instructions.md`: the current grader instructions (v1.5), with an example candidate profile
- `versions/`: the instructions for v1.3, v1.4 and v1.5
- `CHANGELOG.md`: what I saw, learned and changed in each version
- `postings_and_grades.md`: thirty postings (anonymized), my grades, and the grader's grades
- `LICENSE`: MIT
