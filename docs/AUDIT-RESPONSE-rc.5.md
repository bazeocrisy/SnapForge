# Response to the independent rc.5 audit

Report audited: `bf435fa` (static review, no build or CI access). This response: commits `42ee3db` and `771d551`,
CI run 200 ([link](https://github.com/bazeocrisy/SnapForge/actions/runs/49048760729), all jobs green) and run 201 (the
same commit as a pull-request run, green). Nothing was merged, signed, released or published; PR #3 stays a draft.

## 1. Each finding, checked against the code

| # | Verdict | Notes |
|---|---|---|
| F1 tooltip filter too broad | **Confirmed** | `HasToolTip` accepted any tooltip up to the window root and never compared it with the text. Fixed in `42ee3db`. |
| F2 template-part skip too generic | **Confirmed** | Every control inside any template skipped the name *and* the inside-the-window checks. Fixed. |
| F3 audit differs from shipped app | **Confirmed, with one nuance** | Arrow keys could credit an option of another group; Tab-stop counts were not compared; no contrast check; WARN does not gate. All true. Nuance: capture exclusion is a display-affinity flag and does not change layout, so measurements were not affected; the shipped configuration is now audited too, to remove the doubt. |
| F4 dead "Install anyway?" branch | **Confirmed** | `MinVersion=10.0.26100` stops Setup before `InitializeSetup` can ask. Fix proposed (§4), not made. |
| F5 guessable close event | **Partly disagree** | A process in the same session can make an *idle* SnapForge exit, but it **cannot end a recording**: during a recording SnapForge asks the user first (`ConfirmSetupWhileRecording`, default No). A same-session process runs as the same user and could end SnapForge anyway, so no boundary is crossed. Worth one line in the threat model. |
| F6 package extraction limits | **Confirmed** | Per-entry 2 GB cap only; no total cap and no free-space check, unlike backup restore. Fix proposed (§4), not made. |
| F7 unsigned installer | Agree | Owner decision (REL-SIGN-01). |
| F8 DEF-RC2-07 | Agree | It recurred in run 197 in a new variant (see the defect register). The precondition was not loosened. |

## 2. CI runs 196 and 197 (the audit-brief commit)

Both failed; neither failure involves changed code (that commit only added a document).

* **DEF-RC2-07 recurred in run 197** (portable job): test window painted in 29 / 18 ms, excluded pass correct, but the
  control pass also showed 94.2 % background, so the check could not prove itself. Run 196's portable job passed.
* **New: installer "file still in use"** in runs 196 and 197 (and later 199), always within about a second of a SnapForge
  process exiting, at three different steps. Runs 198, 200 and 201 passed. GitHub's Windows image changed from
  20261123 (run 187) to 20261207. Logged as DEF-RC5-09.

## 3. Tightened UI audit: what came back

Run 200, every scaling 100 / 125 / 150 / 175 % verified (200 % still UNVERIFIED: runner maximum 175 %).

| | rc.5 claim (run 187) | Tightened audit (run 200) |
|---|---|---|
| FAIL | 0 | **0** |
| WARN | 0 | **30 at every scaling, all "low contrast"** |
| Truncation, accessible name, keyboard reachability, small text | 0 | **0** (none of the old WARN kinds came back) |
| Tab-stop counts, 18 screens, compared across scalings | not compared | **identical at every scaling** |
| Texts checked for contrast | not checked | 1302 (1296 at 175 %), 0 not measurable |

The 30 WARNs are five distinct problems, repeated across screens:

| Count | Text | Measured | Verdict |
|---|---|---|---|
| 16 | "Sanitize…" (Editor, every tool state) | #FF7A30 on #453825, **4.38:1** | Real, marginal (DEF-RC5-10) |
| 7 | Record panel: "More options", Camera, Microphone, Video, After recording | #000000 on #1F2024, **1.29:1** | **Real defect (DEF-RC5-08)**: confirmed from screenshot pixels. Missed by the rc.5 QA |
| 3 | Selected item of three standard drop-downs (GIF frame rate, OCR language, video export quality) | #000000 on #1F2024 | **False positive.** These use WPF's standard light-grey drop-down box, which is drawn beside the text in the element tree, not behind it; the check compared the text with the window behind. Real contrast is black on light grey |
| 2 | Recording dot "●" | #E53935 on #26282D, 3.49:1 | An icon, not text: WCAG's 3:1 for graphics is met |
| 2 | "✓ Recording saved" | #2EA043 on #26282D, **4.37:1** | Real, marginal (DEF-RC5-10) |

A first version of the contrast check (run 198) reported 398 WARNs; almost all came from reading a control's own
`Background` property, which the app's templates never paint. Corrected in `771d551`; the correction is in the commit
message and in the code comment.

## 4. Proposed fixes awaiting the owner's OK (not made)

1. **F4:** remove the unreachable "Install anyway?" branch in `InitializeSetup` and keep `MinVersion` (the docs already say 24H2+).
2. **F6:** in `CaptureFormat.ExtractPackage`, before writing: reject when the declared sizes add up to more than a total
   cap or more than the free space on the target drive (with the same reserve as backup restore), and count the bytes
   actually written across all entries against that cap.
3. **DEF-RC5-09 (installer):** when no SnapForge is running, Setup re-checks a locked file every 0.5 s for up to 10 s
   before refusing, and logs how long it waited. No test changes.
4. **DEF-RC5-08 (Record panel):** give the "More options" Expander the theme's text colour. App change, not installer.
5. **F5:** one line in the threat model.

## 5. Gating, stated plainly

Only FAIL findings fail CI. WARN findings (small text, low contrast, "…" truncation, missing names, keys) and differing
Tab-stop counts are printed in the log for review and do not fail the build.
