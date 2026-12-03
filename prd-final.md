# BallHawk: Final Product Requirements Document

**Harrison Schmitt · ESTEEM Gen AI Final Project · December 2026**
Prototype: [ball-hawk-film-breakdown.replit.app](https://ball-hawk-film-breakdown.replit.app/) · Code: [`artifacts/ballhawk/src/`](artifacts/ballhawk/src/) · Evidence: [revision.md](revision.md)

This document describes the prototype submitted at the Prototype Revision checkpoint (commits `6058e9c` and `d1d0fc4`). Anything described as planned is not part of that prototype.

---

## 1. Problem and primary user

**Primary user:** an assistant coach or graduate assistant at a mid-sized college or large high school football program that already uses film study and analytics.

**Need and context:** after every game and practice, this person breaks down film in a platform like Hudl. For each play they watch the clip several times and type down and distance, formation, play type and result into a breakdown sheet. That takes hours per game. Top programs pay for AI film tools and have large staffs. Smaller programs have neither, but still need the same breakdown.

**Intended benefit:** the coach reviews a mostly completed sheet instead of typing every field, and spends the saved time on harder analysis such as route combinations and defensive rotations.

## 2. Central user journey

1. **Set up.** The coach picks **Offense** or **Defense** (which decides whether the sheet shows Formation or Defensive Front), a **camera angle** (sideline, end zone or unknown), and a **clip**: an uploaded .mp4/.mov/.webm or one of three samples.
2. **Tag plays.** BallHawk fills in the breakdown sheet one play per second: Down & Distance, Formation or Defensive Front, Play Type, Result, plus a confidence score.
3. **Review.** Any field under 70% confidence or left blank turns yellow. A single count, shown in the summary, the banner and the **Review fields (N)** button, tracks how many are left. The coach types a correction, presses **✓** to confirm a correct guess, or uses **✓ Confirm all** for every flagged field that has a value. Blank fields must be typed.
4. **Export.** **Export CSV** downloads the sheet. If fields are still unreviewed, BallHawk first warns how many are left and makes **Review fields first** the main choice. The CSV's **Review status** column marks each row as reviewed, an unreviewed AI guess, or a bulk-confirmed AI guess.

**Result:** a breakdown CSV the coach can bring into their existing film or analytics workflow, with any unchecked AI output labeled.

## 3. Features and status

| Feature | Status | Notes |
|---|---|---|
| Setup flow (offense/defense, angle, clip) with validation and error messages | **Functional** | Each missing input is named. Unsupported or corrupted files show a "couldn't read this clip" message with a one-click sample. |
| Play-by-play filling of the sheet | **Functional (display)** | Real code animates the sheet one row per second. The values come from scripted data. |
| Video analysis: reading formations, down and distance, play type, result | **Simulated** | Wizard of Oz. Each sample returns pre-written results from [`sampleData.json`](artifacts/ballhawk/src/sampleData.json). An uploaded clip shows Sample A's results with the label "Demo results — live video analysis not yet connected." |
| Confidence scores and 70% review threshold | **Simulated** | Scores are written into the sample data. The threshold rule itself is real code. |
| Review flow: yellow flags, shared count, edit, ✓, Confirm all | **Functional** | One rule (`needsReview` in [`App.tsx`](artifacts/ballhawk/src/App.tsx)) drives every count. |
| Export check and CSV Review status column | **Functional** | Generated in the browser. |
| Vision model on one frame per play (starting with Formation), accuracy test against hand-tagged plays | **Planned** | Not built. |
| Uploaded clips start with every field flagged; timestamp and "jump to play" per row | **Planned** | From the evaluation's next steps. |
| Hudl integration, running next to Hudl, accounts, saved breakdowns, mobile, other sports | **Out of scope** | Non-goals since problem framing. |

## 4. AI role

| | |
|---|---|
| **Task** | Watch each play and fill in Down & Distance, Formation or Defensive Front, Play Type and Result, with a confidence score per field. |
| **Inputs** | A game or practice clip, plus the coach's context: offense or defense, and camera angle. |
| **Outputs** | One row per play. Fields under 70% confidence, or blank, are flagged for the coach. |
| **Place in the flow** | Between setup and review. The AI does the first pass; the coach owns the final sheet. |
| **Intended value** | Time saved. The coach checks a handful of flagged fields instead of typing every field. The target is about 90% per-field accuracy, which is still untested. |
| **User control** | Every cell is editable. Low-confidence fields are highlighted, the export check stops unreviewed exports, and the CSV labels anything the coach did not check. Confirm all is a deliberate speed trade-off with two limits: it skips blank fields and labels its confirmations as bulk. |

**Why AI instead of rules, search or templates:** a rule-based tool could read a scoreboard overlay for down and distance, but film from smaller programs often has no overlay. Identifying a formation or defensive front means interpreting player positions in the video, which rules or a template can't do. Search doesn't apply, because every play is new footage. A vision model is the only approach that addresses the whole task. Because it will make mistakes on hard film (rain, end-zone angles, similar jersey colors), the product is built around flagging uncertainty and keeping the coach in the loop.

## 5. Implementation overview

```
Coach's browser (single-page React app, hosted on Replit)
 ├─ Setup form ──► validation ──► "Tag Plays"
 ├─ Scripted analysis: looks up the chosen sample in sampleData.json
 │     (marked in App.tsx as the place a vision model would plug in)
 ├─ Sheet renders one play per second
 ├─ Review logic: needsReview() → yellow cells, shared count, ✓ / Confirm all
 └─ Export check ──► CSV built in the browser and downloaded
No server, database, model or API key. Uploaded clips never leave the browser.
```

- **Interface and logic:** [`App.tsx`](artifacts/ballhawk/src/App.tsx) holds the inputs, scripted tagging, review rule, confirm actions, export check and CSV. Styles are in [`index.css`](artifacts/ballhawk/src/index.css).
- **Data:** [`sampleData.json`](artifacts/ballhawk/src/sampleData.json) holds Sample A (clear sideline day game), Sample B (rainy end-zone film, similar jerseys) and Sample C (corrupted file). Every field has its own scripted confidence score.
- **How the simulation works:** no model is connected. Choosing a sample returns its scripted rows. Uploading a clip returns Sample A's rows with a demo label.
- **Manual steps:** none in the user flow. The sample results were written by hand to cover the planned test cases.
- **Planned connection:** send one frame per play to a vision model, starting with Formation, through a small server so no API key reaches the browser.

## 6. Evidence and decisions

Full evidence: [test table](revision.md#4-evaluation) · [peer feedback response](revision.md#3-response-to-peer-feedback) · [before-and-after comparison](revision.md#before-and-after-the-review-count-same-input-same-steps)

1. **Inconsistent counts destroy trust, so I unified them.** Both peer reviewers saw the summary say 8 fields needed review while the banner said 5. The banner was hard-coded text from my build prompt, and the summary counted the Confidence column as a field. Neither Replit Agent nor Claude caught it. One shared rule now drives every count. Sample B shows 4 of 12 everywhere and counts down to 0 as fields are reviewed (Typical 2: pass).
2. **Speed matters as much as safety, so I added Confirm all with limits.** One reviewer found no way to mark a field as reviewed. Claude suggested a ✓ on each cell. I added Confirm all because confirming dozens of plays one at a time brings back the tedium the product is meant to remove. To protect the export safeguard, Confirm all skips blanks and the CSV labels bulk confirmations (Risk case: partial pass).
3. **A label alone does not stop over-trust.** In the Challenge case, an uploaded clip was labeled as demo results but still showed 88–94% confidence and "0 need review." A coach skimming could believe their clip was analyzed (partial pass). That makes flagging every field on uploaded clips a next priority.

**What the evidence supports:** the review experience works. On clean film it stays out of the way. On hard film every count agrees, it goes down as the coach works, and nothing unchecked reaches the CSV without a label.

**What remains uncertain:** everything behind the scripted data. These tests say nothing about whether a real model can reach about 90% per-field accuracy, or whether its confidence scores would match its real errors. The 70% threshold is a placeholder. The time savings are claimed, not measured with coaches.

## 7. Limitations and next priorities

**Supported uses:** demonstrating and testing the breakdown and review workflow with the three sample clips, and exporting a labeled CSV. It is not a tool for analyzing real film yet.

**Known constraints:**
- Video analysis and confidence scores are simulated.
- Uploaded clips get confident-looking demo results.
- Confirm all and Export anyway still let a coach accept everything in two clicks, and the Review status column can be deleted once the CSV is opened elsewhere.
- Work is lost on refresh unless exported. There is no Hudl workflow, and Hudl's terms may limit reading its content.
- Game film can show minors, which any version that uploads video will have to handle carefully.

**Most valuable next step:** connect a vision model for one field. Send one frame per play to classify Formation, then measure accuracy against 20–30 plays I tag by hand. That is the cheapest test of whether BallHawk's core value claim holds. Until then, start every field on an uploaded clip as needing review, and add a timestamp with "jump to play" on each row so confirming a tag means actually looking at the film.
