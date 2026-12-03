# BallHawk: AI-Use Disclosure

## Tools used

| Tool | Where | Used for |
|---|---|---|
| **Claude** | Problem Framing, First Working Slice, Prototype Revision | Proofreading, drafting the Replit build prompt and READMEs. Revision: code changes, browser testing and drafting documentation. |
| **Replit Agent** | First Working Slice | First version of the app from my build prompt |

## Development

- **Code:**
  - Replit Agent wrote the first version
  - Revision: Claude worked from my repository and the peer review PDF. Wrote the fixes in `App.tsx`, `index.css` and `sampleData.json`. I approved each major change before it was pushed to GitHub.
- **Debugging:**
  - Claude traced a mismatch from peer review to three causes: a hard-coded banner, the Confidence column being counted as a field, and a "mixed" confidence value that the code didn't read as a number. It also found that the "Choose a clip" message was never displayed.
- **Testing:**
  - Claude ran before and after versions in browser, checked the counts, the buttons and the exported CSV, and took the screenshots in `docs/screenshots/`.
- **Writing:** Claude drafted revision.md and the README. I reviewed and edited them.
- **Design decisions:** all mine. Mostly which feedback to act on, keeping the AI simulated, and adding Confirm all button.

## Representative prompts

| Prompt (excerpt) | What it produced | What I changed |
|---|---|---|
| **Replit Agent, first build** "Build a single-page web app called 'BallHawk', a prototype that auto-tags football film into a breakdown spreadsheet… the flow must work end to end with no dead ends." It set out the three setup steps, the three sample clips, a sheet that fills one play per second, editable cells with yellow highlighting under 70% confidence, a summary bar, CSV export, scripted JSON results with no real AI, error messages for missing or unsupported input, and comments marking where a vision model would replace the JSON. | The first iteration, close to the prompt as written | Changed scope (one screen, no accounts, no database, no Hudl) and wrote the three test cases the samples are built around. The prompt's example banner and summary text, with fixed counts, turned out to be a mistake (see Verification). |
| **Claude, revision:** "You are a software developer working on revisions to my AI tool for a class project. Here is a pdf on the changes I am making for this next phase… What else do you need from me?" | no code in the repo, a broken README link. Gave a list of what else was needed | Checked any extra revisions, decided to keep the AI simulated |
| **Claude, revision:** "Add a 'confirm all' checkmark along with other buttons along the top of the interface. Efficiency is key with this project" | A Confirm all toolbar button that skips blank fields and marks bulk confirmations in the CSV | This was my change to Claude's design (see below) |

## Human judgment

Claude suggested a **✓ button on each yellow cell** so a coach could confirm one correct AI guess at a time. I changed this by adding **Confirm all** to the toolbar. BallHawk is only worth using if it saves time on dozens of plays. Confirming cells one by one brings back the tedium the product is meant to remove. This weakens the export-check safeguard, so I kept two limits: Confirm all can't fill in blank fields, and the CSV labels bulk-confirmed values. I accepted the remaining risk as a trade-off and documented it in [revision.md](revision.md#5-risk-response).

## Verification

- **Checked:** I ran the app in Replit's preview and walked through Sample A and Sample B. Claude ran a check, a production build and automated tests of the before and after versions. I looked at the screenshots and exported CSVs.
- **What I learned about checking AI work:** the build prompt contained example text with fixed numbers: the banner "5 of 15 fields need review" and a summary bar of "13 high confidence · 2 need review." Replit Agent copied the banner text word for word, so it never matched the count the app actually calculated. Neither AI caught this. My peer reviewers did. The numbers are now calculated correctly.
- **Still needs checking:** no real film has been tested, everything is scripted. The test results only show how the review flow works

## AI inside the product

| Item | Details |
|---|---|
| **Task** | Watch each play and fill in Down & Distance, Formation/Defensive Front, Play Type and Result, with a confidence score per field |
| **Inputs** | A game or practice clip, plus offense/defense and camera angle |
| **Outputs** | One row per play, with fields under 70% confidence or left blank flagged for the coach to review |
| **Current status** | **Simulated (Wizard of Oz).** Results come from `artifacts/ballhawk/src/sampleData.json`, not a model. The review flow, export check and CSV export are real, working code. **Planned:** a vision model on one frame per play, starting with Formation. |

## Final submission update (December 3, 2026)

| Tool | Used for | What I did |
|---|---|---|
| **Claude** | Designed my one-slide image for the class deck and drafted a one-minute pitch script from my existing repo docs | Directed every revision to the slide (less text, flow chart, football icon, wording) |
| **Claude** | Drafted `prd-final.md` from my problem framing, README and revision.md, and checked details against the code | Reviewed it and approved it before it was pushed |
| **Claude** | Gave me a one-bullet-per-section outline for the implementation and ethics write-up | Wrote `implementation-ethics.md` myself |
| **Claude** | Added the two new documents, the README links and this update to the repository | Approved the push |
