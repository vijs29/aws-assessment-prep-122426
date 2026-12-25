# Decisions

D1. Goal: prepare for the AWS Professional Services Delivery Consultant online assessment (Cloud Platform and Migrations), then the interview rounds. Link expires Jan 15, 2027 at 5:06pm PST. Practice only. Never help during the real assessment.

D2. Format: use only Kyle Biver's document. Technical Simulation (40 min: Cloud Computing, Technical Communication written, Information Security Threats), Technical Experiences (10 min), Amazon Workstyles (10 min: Initiative, Industriousness, Composure). Question types: ranking options, rating one action 1 to 5, rarely a typed reply. Do not invent topics.

D3. Sources: the two books (Packt SAP-C02, Baron 2017), the verified doc "AWS job-test prep notes", and Vijay's master resume for his own work. No new internet research. Where the verified doc corrects a book fact, use the doc.

D4. Method: Claude writes each practice question. Vijay answers first. Claude explains the reasoning and Vijay approves it. No answer before Vijay has tried and agreed. Do nothing without his go-ahead.

D5. Style: one step at a time, plain words, no metaphors, a short reason for each step. Ask questions in one batch with a recommendation beside each. Vijay has recall issues and does not know Python.

D6. Honesty: facts only from what Vijay confirms. No fibbing, no loss of content. A finished doc never contains "not checked" wording.

D7. Resume: master file is Vijay_Resume_MASTER_NEW_WITH_CLAUDE-121626.docx. Work on copies. Confirm the filename every time. Resume files are never stored in this repo.

D8. Repo: private GitHub repo and local folder named aws-assessment-prep-122426, under /Users/vijnewmac/projects/PINNACLE. Commit messages carry no Claude credit lines.

## D9. Target role (2026-12-24)
Senior Delivery Consultant - Migrations, Cloud Platform and Migrations, AWS Professional Services, Job ID 10612162. Confirmed by Vijay. The job description names mainframe, serverless, containers and cloud operations for modernization and migration, and prefers compliance experience (SOX, HIPAA) and a Professional-level AWS certification. The job description file itself is kept out of the repo.

## D10. Resume AWS holds (2026-12-24)
Vijay downloaded it from the AWS job portal: Vijay_Resume__submitted_121526.pdf (submitted Dec 15). It is the reference for prep and for STAR stories, which Vijay uploads after the online assessment is cleared. Do not compare it to the master; master edits come later (confirm the master filename first). In the AWS copy: mainframe is in the job description but not in the resume; Istio and Landing Zone Accelerator appear; SAP-C02 is shown as in progress. The resume file is kept out of the repo.

## D11. Plan changes (2026-12-24)
Migration content is added to Cloud Computing questions, using the verified migration and lifecycle tables. The 10 architectural intents (docs/architectural-intents.md) are the checklist for ranking questions; each question names the intent it tests. Question 1 is a ranking of five migration steps with AWS Application Migration Service.

## D12. A 500-question cloud bank, in batches of 25 (2026-12-25)
Vijay: "make a 500 question bank which we will share later with case library... maintain highest quality and stop to ask questions". Decided with him: 500 questions including the first 100 planned; neutral wording for platform subscribers (no employer or test names, nothing from his resume, nothing copied from the two books); topics about 55% design and migration, 25% security, 10% communication, 10% workstyles; types ranking 35%, rating 25%, single answer 30%, short written 10%; batches of 25, each checked by a script and two blind readers, then answered and checked by Vijay before it is committed. Files live in docs/question-bank/ (questions file, answers file, structured file per batch). The same exercise is to be done for Azure and Google Cloud. The public method text is docs/question-bank/METHODOLOGY.md, the same as the Career Intelligence Methodology page (decision D-213 there). Batch 1 (CL-0001 to CL-0025) is done; the two readers matched all 25 intended answers and found wording defects that were fixed.

## D13. Build all 500 first, then check a random sample (2026-12-25)
Vijay: "let us build all 500 and then do random correctness checks, go" and "you can build in batches of 25 - follow your approved process until you get to 500. deploy parallel workers with strict instructions and quality standards". This changes the pace in D12: there is no stop after each batch of 25. The unit stays 25 questions.
Process used for batches 2 to 20 (CL-0026 to CL-0500): one writer per batch, working from a written rules file (every AWS fact must come from an AWS page fetched in that task; every stem names the reader's role; neutral wording; plain words; answer positions spread out); a script check of ids, counts per area and type, answer validity and banned words; two blind readers per batch who see no answers; one fixer per batch who checked every reader defect on current AWS pages before changing or rejecting it, with a fix log per batch.
Random check: 60 questions drawn by a fixed seed (20261225) from all 500, answered cold by six new blind readers. All 53 ranking, single and rating answers matched the intended answers. The 7 written-reply questions have no key to compare. The readers still listed wording or missing-fact defects on 49 questions, mostly minor. 43 questions were then changed: for example a Site-to-Site VPN speed claim, a Control Tower account placement, and a device-service description.
Result: 500 questions, CL-0001 to CL-0500. By area: Cloud Computing 275, Information Security 125, Technical Communication 50, Workstyles 50. By type: ranking 175, single answer 150, rating 125, short written 50.
Limits, stated plainly: the readers are AI reviewers and did not fetch every AWS page; where a page was not fetched the fixer checked it. Questions changed after the last read (the fixes after batch review and the 43 after the sample check) were not read again by a blind reader. Several services were found closed to new customers (for example AWS Audit Manager, AWS Snowball Edge); questions either avoid them or use them only as a wrong option, and say so. AWS changes often, so each question needs a re-check before reuse after about a year.
Next for Vijay: answer a sample from each batch and report disagreements; they are fixed with AWS sources. Then the same method for Azure and Google Cloud, using Microsoft Learn and Google Cloud documentation only.
