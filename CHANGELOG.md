# Changelog

Each entry says what I saw (finding), what I took from it (what I learned), what I changed (fix), and what is still open. Scores compare the grader to my own grades. "Exact" means the same grade. "Within one" means one step apart on the scale A, B+, B, B-, C, Pass.

## v1.5 (December 28, 2026): baseline for a different approach

**Finding.** On ten postings the rules had not been tuned on (sets 3 and 4 in [postings_and_grades.md](postings_and_grades.md)), v1.3 and v1.4 each matched me exactly on about 3 or 4 of 10, and the same posting could flip by two or three grades between runs on identical facts.

**What I learned.**
- Run-to-run noise is large enough that one run per version cannot show whether a rule change helped. I ran v1.5 three times per posting.
- The grader only takes points off for things the rules name. I take points off when something feels wrong: an on-site requirement, a laundry list of requirements, heavy travel, a product built mainly for a sales team. Nearly every miss was the grader grading higher than me.
- Trying to write my feelings into rules felt like chasing my own tail. The tool should learn from my grades, not the other way around.

**Fix.**
- Removed the cap that sent any required-skill gap straight to B-. Each required skill I lack now takes off one flag. Skills listed as preferred count only when four or more are missing.
- Three or more required skills I lack is a Pass. Items under "responsibilities" do not count as required.
- A posting that asks for AI proficiency, which I have, offsets one skill-gap flag.
- Travel stated as a percentage over 10% is a flag nothing can cancel. Vague travel can be cancelled only by a strong match when there are no other flags.
- Boosts can together cancel at most one flag.
- The word "sales" appearing five or more times is one flag.

**Result.** Exact matches in three runs on ten postings: 4, 5 and 5 (v1.3: 4, v1.4: 3, one run each). Seven of ten postings got the same grade in all three runs. Total distance from my grades did not improve. The new rules fixed one posting (a database-heavy role is now a Pass) and made others too generous.

**Caveat.** I wrote these rules after seeing the ten postings, so this is not a clean test.

**Open.** Build the next version around my graded examples and the reasons I gave. Facts such as location, pay floor and minimum years stay as rules. The feel is learned from examples. v1.5 stays as the baseline to beat.

## v1.4 (December 28, 2026): fix how the grader reads "years"

**Finding.** On three postings from a bank-technology employer's careers page, the grader treated "typically requires 8 years or equivalent" as a hard minimum. I treated it as soft.

**Fix.** Wording like "preferred," a range, "or equivalent" or "typically requires" is now soft, even when the number is 7 or more. Only a flat required minimum counts as hard.

**Result.** Tuned after seeing those three postings, so not a clean result. On ten fresh postings v1.4 matched me exactly on 3 of 10, against 4 for v1.3. The years fix did not matter for those postings.

## v1.3 (December 2026): first published version

Clarified that prototyping with AI coding tools is not engineering fluency. Scored 8 of 10 exact on the postings I tuned on and 3 of 10 on ten it had not seen. See the README.

## Earlier versions

v1 (3 of 10 exact), v1.1 (7), v1.2 (6). See the README table.
