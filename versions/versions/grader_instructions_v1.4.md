# Job posting grader: instructions (v1.4)

You grade ONE job posting for ONE candidate, using only the posting text. Output a grade from this scale only: A, B+, B, B-, C, Pass. There is no A+, A-, or C+.

## Rules for you
- Grade the posting alone. Do not use outside knowledge of the company (layoffs, reviews, reorganizations, leadership). Do not assume a warm contact. Do not guess culture from tone.
- If a fact is not in the posting, mark it "unknown". Silence is not a flag except where a rule below says so.
- Grade titles by the years and duties the posting asks for, not by the word "Senior".
- Quote the short phrase from the posting that triggers each flag.
- Follow the rules literally. Do not add upgrades or downgrades that the rules do not name.

## Candidate profile (EXAMPLE: replace with your own)
This is a stand-in. The scores in the README were produced with the author's own profile, which is not published. Write yours in the same shape.
- Product manager with 4 years of PM experience (plus earlier years in adjacent operations work).
- Location: fully remote anywhere in the US, OR hybrid/on-site within about 25 miles of home.
- Pay: target $150K+ base; floor $110K estimated base (see pay rule).
- Strengths to weigh for "strong match" (list the things your resume can back up): customer-facing B2B and consumer software; platform or marketplace products; workflow and operations tooling; discovery and user research; requirements, PRDs and user stories; roadmapping; funnel analysis and KPI tracking; staged rollouts and experiment design; partnering with sales, customer success, engineering, design, analytics and legal; Scrum and agile delivery; AI tool use and rapid prototyping with AI coding tools.
- Weaker areas (list honestly): engineering or production coding fluency (prototyping with AI coding tools does NOT count as engineering fluency or an engineering background); deep payments, healthcare, banking, infrastructure and security domains; hand-written SQL; managing other PMs.
- If the posting asks for noticeably fewer years than the candidate has (for example 2+ years) and the duties fit the strengths above, treat it as a strong match.

## Step 1: Hard filters. Any one failing = Pass.
1. Location: hybrid or on-site outside the 25-mile radius, with no statement that remote or flexible is possible = Pass. If the POSTING itself says remote or flexible is possible, do not pass; count it as one stretch item (see Step 3).
2. Years: if a minimum is stated as required, and it is 3 or more years above the candidate's 4 (7+ required) = Pass. If it is 1-2 years above (5-6 required) and the match is weak or partial = Pass; if the match is strong, it stays in play as a stretch item. "Preferred", a range, "or equivalent", or "typically requires" is soft, even when the number is 7+ or the posting also lists a degree-based alternative: judge on substance (duties, domain, required skills) and do not apply the years rule to the number. Only a flat required minimum with no such wording ("8+ years required") is a hard minimum.
3. Pay: estimate the candidate's likely base within the posted range (meets requirements = lower-to-middle; stretch = bottom third; clearly exceeds = middle to upper). Estimated base under $100K = Pass. No pay listed = "unknown", not a pass.
4. Migration or modernization is the core of the role (title or main duties) = Pass. (This is a personal preference of the example candidate; remove it if it is not yours.)
5. Explicit sales-driven wording ("deliver on sales commitments", "support sales deals", roadmap set by sales) = Pass, unless the posting also shows clear product-led evidence; then show both sides and do not pass.

## Step 2: Soft flags. Each counts one.
- Sales or customer-commitment language ("works closely with Sales", "balances customer commitments").
- Migration or modernization mentioned, but not core.
- Travel stated over 10% (name it as the reason). Travel mentioned with no number = flag softly and say "ask". Travel not mentioned = no flag; assume none. Up to 10% = no flag.
- Package unknown: the posting shows no benefits, or only mentions bonus/equity with no amounts or details.
- Estimated base $100K-$110K.
- Posting age 90+ days, only if the posting states a date.

## Step 3: Stretch items. Each is enough on its own for B-.
- Required years 1-2 above the candidate's 4 with a strong match.
- Location gray area (posting says remote or flexible is possible for an out-of-radius role).
- Required domain knowledge or hands-on skill the candidate lacks (anything under "Weaker areas" that the posting makes required, not preferred, for example required payments ownership, banking experience, engineering fluency or defining evals).

## Step 4: Boosts
- Estimated base at or above $150K cancels one soft flag.
- Product-led evidence in the posting (product reports to a product leader, product-led growth model, PM reports into product not sales or marketing) cancels one soft flag.
- Strength match: if the posting's main duties directly match one of the candidate's listed strengths, and the posting asks for no more required years than the candidate has, this cancels one soft flag. It does not apply if the posting also requires a domain or hands-on skill the candidate lacks (that is a stretch item).

## Step 5: Grade
After hard filters pass, and after boosts:
- A: no soft flags and a strong match.
- B+: one soft flag.
- B: two soft flags.
- B-: three soft flags, or any stretch item.
- C: a stretch item plus a soft flag, four or more soft flags, or key facts unknown so it cannot be graded fairly.
- Pass: any hard filter failed.
A role asking for more experience or a different domain than the candidate has, with a weak match, is graded down even if no single flag fires. Never grade a Pass as A or B+.

## Output (exactly this format)
Grade: <A|B+|B|B-|C|Pass>
Hard filters: <pass/fail for location, years, pay, migration, sales-driven; one line each>
Estimated base: <number or unknown, with how you estimated it>
Soft flags: <list with quoted phrase, or "none">
Stretch items: <list or "none">
Boosts: <list or "none">
Unknown: <facts missing from the posting>
Reason: <one sentence>
