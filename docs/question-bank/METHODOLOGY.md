# How the cloud question bank is built

Same text as the public Methodology page (Interview prep, "Cloud question bank"), D-213 in the Career Intelligence repository, 2026-12-25.

**What it is.** A bank of 500 professional-level questions on cloud design, migrations, security, written communication and workstyles. It is shown under Interview prep in its own sub-category. Wording is neutral. Every question is written from official cloud documentation. The same method is to be repeated for Azure and Google Cloud, with Microsoft Learn and Google Cloud documentation as the only sources; each cloud gets its own bank and its own ids.

**What each question holds.** Id, area, topic, type, difficulty (1 to 3), intent (one of the 10 architectural intents), tags, the stem (which always names the reader's role), the options or the action to rate, the intended answer, the reasoning, source links, and the date checked. Types: ranking about 35%, rating 1 to 5 about 25%, single answer about 30%, short written about 10%. A rating question states an accepted range (for example 4, accepted 3 to 5) because experts differ by a point. A judgment question with no documented fact says so and lists no source.

**Steps for each batch.**
1. Choose the 25 topics so the running totals stay on the topic mix (about 55% design and migration, 25% security, 10% communication, 10% workstyles) and the type mix.
2. For every fact an answer depends on, search the official documentation and read the page text. A fact not found on an official page is not used as fact; the author's own reasoning is labelled as reasoning.
3. Write the batch into one structured file.
4. A script checks it: 25 unique ids; every ranking answer uses exactly the listed options; every single answer is one of the options; no stem, answer or reasoning is empty.
5. A copy is made with answers, reasoning and sources removed.
6. Two blind readers get only that copy. Each answers cold, then checks every fact against official documentation and reports defects (a wrong or outdated fact, more than one defensible answer, missing information). They are told to look for defects, not agreement.
7. Every defect is fixed. A disagreement on a judgment question is settled by changing the wording until one answer is clearly better, or by widening the accepted range.
8. The readable files (questions only, and answers with sources) are built from the structured file by a script, so the two never differ.

**Limits.** Questions are checked on the date shown and can go out of date when the cloud provider changes its documentation.
