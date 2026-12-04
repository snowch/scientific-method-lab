# Design and implementation review

The learning-design and UX skills were read before drafting and revisited during
implementation. This is an author review and executable verification record,
not an independent learner study.

## Material inspected

- Assembly Lab's authoring guide, learning-design skill and project guidance,
  as references for bite-sized scope, concrete outcomes and fresh application.
- Event Streaming Lab's learning-design and UX skills, build and worker source.
- Primary references linked per lesson: NIST experimental design and confidence
  intervals, SciPy 1.14 method documentation, NumPy, pandas, Python clocks, the
  ASA p-value statement and Center for Open Science preregistration guidance.
- The complete scientific-method curriculum and exact executable examples.

## Decisions and corrections

| Finding                                                                  | Effect                                                                       | Correction and evidence                                                                                         |
| ------------------------------------------------------------------------ | ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| One early question asked about bootstrap before teaching resampling      | Unsupported prerequisite in an independent task                              | Replaced with a new matched-device comparison requiring only the pairing taught there                           |
| Session-level example used standard error before the later spread lesson | An unexplained term carried the comparison                                   | Added a local plain-language definition; later lesson develops the formula and distinction from SD              |
| Sample-size planning introduced a t test before the null-model module    | The simulation's decision rule lacked preparation                            | Added explicit null, statistic, two-sided-test and p-value definitions, keeping the later detailed construction |
| Native Matplotlib 3.8.4 wheels can conflict with NumPy 2                 | Build/runtime confusion and possible installation failure                    | Use native 3.9.4 with NumPy 2.0.2; retain Pyodide's supported patched 3.8.4 and publish each environment        |
| Font self-hosting left a malformed CSS fragment                          | Root typography and theme variables failed                                   | Removed the fragment; browser computed styles confirm DM Sans and the intended parchment background             |
| Stop left the prior output caption saying a new run was in progress      | Cancellation state could mislead about which run produced the visible record | Added an explicit stopped-run provenance caption; next execution remains available                              |
| Narrow header retained the Source link through a specificity conflict    | Crowded header and unnecessary line wrapping                                 | Increased specificity for the narrow-screen rule                                                                |
| Small metadata labels were difficult to read                             | Reduced usability of timing and provenance labels                            | Raised CSS text sizes below 11px to 11px; code output remains contained and scrollable                          |

The visual direction uses parchment, forest green, a muted copper accent,
Literata headings and DM Sans text. Fonts and licences are self-hosted. The
opening graphic is calculated from the first lesson's invented paired inputs;
it is labelled as invented and is not a fabricated measurement.

## What implementation checks establish

Native tests execute all 30 published examples, verify paired-ratio direction
and the useful threshold, check exact paired permutation enumeration, and
exercise valid and invalid CSV input. Build output comes from those examples.
Link checks cover all 32 generated pages and local fragments. Browser checks
execute all examples through real self-hosted Pyodide, compare numeric output
with native records (except machine-dependent timings), and exercise exports,
input provenance, draft persistence, errors, Stop/restart and feedback.

Desktop and narrow screenshots, both colour themes, 390px and 320px reflow,
JavaScript-free reading, and no third-party runtime/font requests are checked.
No automated screenshot or multiple-choice result proves a learner understands
the method. Native timing results do not describe the browser or other devices.

All 30 examples passed in individual page workers in the initial browser pass.
Final command results and any remaining corrections are recorded below after
verification completes. The initial browser pass launched a separate worker on
every lesson. The retained suite executes all published sources in a shared
worker with fresh run namespaces, then checks every actual page separately;
this checks run isolation and avoids repeating package-import overhead.

## Remaining evidence gaps

No novice participant has been observed working through the course. Lesson-time
estimates are author estimates. Screen-reader behaviour has not been manually
checked with assistive technology. Real scientific analyses can require designs
and models beyond this core course; deferred subjects are listed in the field
notes and learning-design brief.

## Verification history

- Initial full check: native examples and numerical tests passed; all 32 pages
  and 1,575 local links passed; all 30 examples passed in separate real browser
  workers. A later rendered-state assertion failed. Investigation identified a test
  reading a closed disclosure and a possible asynchronous draft-restore race.
  This run is recorded as failed, not as a passing suite.
- Added an explicit page-ready marker and browser-test wait, so state assertions
  inspect completed restoration. Retained the fresh-browser import round-trip.
- Retained suite uses one worker for all example sources (fresh variables per
  run), then visits each real lesson separately at both phone widths. This makes
  the identical code/runtime check much faster without reducing page coverage.
- A subsequent pass reached the JavaScript-free reading check, whose assertion
  tried to read rendered text inside a closed native disclosure. That assertion
  failed because closed content is not rendered. The test now opens the worked
  example through its native summary before inspecting output; no JavaScript
  is enabled for this check.

## Final verified result

`PATH="$PWD/.venv/bin:$PATH" npm run check` passed on 2026-11-12:

- Six native tests, including all 30 examples and valid/invalid CSV cases.
- Thirty executed worked records and eleven generated figures.
- Thirty-two static pages and 1,575 local links/fragments.
- All 30 published sources executed through real self-hosted browser Pyodide;
  numeric output matched native output within the stated comparison tolerance.
  Machine-dependent timing values were deliberately not compared across engines.
- CSV input provenance, exact source/output exports, report export, invalid-input
  recovery, errors, Stop/restart, drafts, reading marks, answer feedback and
  progress import into a fresh browser context.
- Every lesson at 390px and 320px without page overflow, both themes, computed
  theme colours and typography, and all 30 worked examples opened with JavaScript
  disabled and without requesting Python assets.

A separate focused browser check passed for keyboard navigation to the skip
link, indentation in the editor, leaving the editor with Shift+Tab, Ctrl+Enter
execution and Stop. Screenshots cover desktop, phone, editor and dark-theme
states. Test artifacts are retained by the GitHub Actions workflow.

## Publication environment correction

The first GitHub Actions run (43331260068) installed Python requirements but
failed before course checks: `ubuntu-latest` selected Ubuntu 26.04, which the
pinned Playwright release does not support. The browser installer explicitly
reported that unsupported OS. Both workflow jobs now use Ubuntu 24.04. Course
source and the locally passing checks were unchanged. Deployment is retried by
the corrective push, preserving the failed run's evidence.

## Visual redesign, 2026-11-13

User requested a new design after rejecting the first visual treatment. Applied
`.agents/skills/ux/SKILL.md` and `.agents/skills/learning-design/SKILL.md`, plus the
Sites presentation-led design guidance. The concrete brief is
`docs/visual-redesign.md`.

Reviewed before/after rendered desktop and 390px phone pages. Replaced the
parchment/serif treatment with Sora headings, DM Sans reading text, cool neutral
surfaces, blue actions and a dark Python workspace. The overview now has six
module panels, every lesson remains discoverable, and its interactive example
uses the invented equal-mean datasets from lesson 11. The control changes the
representation, not the data or a claimed execution. The SVG description explains
the vertical spacing. Added a real mobile course menu with Escape/focus recovery.

Rebuilt the lesson hierarchy and kept the outcome, prediction, actual results,
worked example, interpretation, limitations and fresh task distinct. Code and
output share a workspace on wide screens and stack on phones. Syntax colour and
line numbers decorate a native textarea; they do not change executed code.
Source markup is escaped, scrolling is synchronised, and Reset refreshes the
highlighted view. Plain editing remains available without JavaScript. Existing
URLs, local draft keys and export formats are retained.

Findings fixed during visual review:

- Replaced a missing-font arrow glyph in the demo with an inline SVG icon.
- Increased utility text below 11px to 11px and checked phone reflow.
- Shortened the mobile start button and retained a clear resume action.
- Rechecked explicit light/dark surface colours, editor text, focus indicators
  and the distinction between actual and worked results.

The first full redesigned suite passed: six native tests, 30 real Wasm examples,
32 pages and 1,541 local links; interactive-demo state, highlighted/restored code,
scroll sync, menu Escape/focus recovery, both themes, all pages at 390px/320px,
CSV/report exports and JavaScript-free worked output. A final rerun includes the
shortened start/resume copy and a specific partially-complete-course resume check.
Screenshots are under ignored `test-results/redesign/` locally; CI also captures
its regular overview, lesson, phone and dark-theme images as browser evidence.
These are implementation and author-review findings, not a novice learning study.

Final visual follow-up: the phone start action is 46px high without a wrapped
label. A focused forced-colour browser check confirmed the native editor remains
readable when decoration is suppressed. Built CSS, application, editor and worker
assets now use content-addressed filenames so a new deployment does not mix new
markup with stale cached scripts or styles. Stable source copies remain available.

The final `PATH="$PWD/.venv/bin:$PATH" npm run check` rerun passed with the
content-addressed asset build. All 30 native/browser examples, 32 pages, 1,541
local links, partial-course resume action, demo controls, highlighted code,
scroll/Reset behaviour, mobile menu, both themes, CSV/report/progress exports,
error/Stop recovery and JavaScript-free reading passed. Desktop and phone
screenshots were inspected. A separate forced-colour check passed. No runtime
package versions or learner data keys changed.

## Readability follow-up, 2026-11-13

The user reported that fonts were still small and authorised layout and colour
changes. Applied the UX and learning-design review criteria again. Replaced the
11–13px utility-heavy scale with rem-based role sizes: 20px-equivalent desktop
lesson prose, 18px phone prose, 16px code/output and primary navigation, and at
least 14px supporting HTML text at the standard browser font setting. Buttons
and form fields are larger. The code textarea, highlight layer and gutter share
a 28px-equivalent line rhythm.

Stronger body-text contrast and a white reading surface improve separation from
the navigation. The sidebar is wider, module headers and phone lesson rows
reflow around larger text, and code/output stack at typical laptop widths rather
than compressing the editor. The introductory chart labels were enlarged too.

Inspected screenshots at 1440px, 390px and 320px. A 200% text-size check exposed a
long inline code reference in field notes; allowing that reference to wrap fixed
it without shrinking the text. The editor itself retains contained horizontal
scrolling. Shorter chart-toggle labels and wrapping controls accommodate the
larger scale.

`PATH="$PWD/.venv/bin:$PATH" npm run check` passed with these changes: all 30
native and real-Wasm examples, 32 pages, 1,541 links/fragments, both themes,
390px/320px lesson reflow, CSV/report/progress exports, Stop/error recovery and
JavaScript-free reading. New assertions enforce the reading/code minimums and
check 200% text-size reflow for the overview, a lesson and field notes at 1440px,
390px and 320px. Code/gutter line heights remain equal. Screenshots from the
focused review are under ignored `test-results/readability/`.

## 2026-11-13 — visual clutter review

Prompted by the user's tablet screenshots and concern that the UI is noisy. Reviewed the live overview plus first, middle and capstone lessons at 390px, 820px and 1440px. This is a design review; it makes no frontend or deployment change. Browser observations and screenshots are held in the workspace's `scratch/course-ui-review/` directory.

The shared lesson template exposes too much supporting structure at once. At 820px, this course's first explanatory paragraph starts at about 581px and its editor at 1533px. These coordinates are observations of the current initial state, not usability targets or learner-study results. Prior tests checked execution, readability and reflow; they did not establish low cognitive load.

High-priority recommendations:

1. Use one compact lesson navigation bar. Keep one small module/lesson context line, title and one-sentence learning intention. Remove the duplicate outcome card and permanent numbered jump-navigation row from ordinary short lessons.
2. Create an editorial reading flow with plain headings and whitespace. Reserve framing for the executable workspace and meaningful exceptional states. Present the change task and ordinary answer choices without separate coloured or bordered cards.
3. Replace the empty pre-run result panel and repeated ready/no-result/device messages with one compact status. Show the result area after execution; keep one clear provenance label then. Expose Stop during execution and export after a completed run. Keep error, stale-output and recovery information available when relevant.
4. Put runtime details, keyboard help, downloads and ancillary actions behind a secondary control. Make notes and hints optional disclosures. Keep source/provenance and scientific or mathematical limitations available without repeating boilerplate throughout every lesson.
5. Preserve the current large reading/code type, course depth, predictions, experiments, transfer questions and accessibility. The target is a calmer presentation of the same learning design, rather than adding another colour scheme or reducing text size.

Course-specific findings: The supplied screenshots match the shared-template problems especially clearly: a boxed learning outcome, three numbered jump links, a prediction panel, a permanently empty output frame, multiple readiness/runtime messages, a framed worked-example toggle, a coloured change task, three framed answer options, two separate hint rows, an always-open notes area and a separate framed reading mark. Keep the question, original input provenance, experiment and transfer task; simplify their presentation.

Proposed default sequence: compact course context; title and one goal; explanation; prediction and experiment; actual results when present; one practice question; next lesson. Optional help belongs beside the relevant activity. Scientific Method Lab is the appropriate reference for a later shared-template simplification, followed by Monte Carlo Lab and SymPy Lab.

Evidence gap: this is a screenshot/live-browser and author review, not an observed learner study. The user's screenshots provide real qualitative evidence that the existing visual hierarchy is distracting. A revised design should be checked at tablet widths as well as the existing phone and desktop widths, including before-run, running, error and completed-result states.

## 2026-11-13 — quiet interface implementation

Implemented the clutter review across the course overview and lesson layout.
The shared renderer is in `scripts/quiet.mjs`, with local copies in each course
so deployment remains independent. `src/quiet.css` is combined into the existing
content-fingerprinted stylesheet.

- One compact header, one context line and one visible learning goal. Removed
  the duplicate outcome card, numbered section-jump bar and secondary mobile bar.
- Prediction questions remain visible; recording a prediction and writing notes
  are optional. Saved text reopens its disclosure. Ordinary instructions, answer
  options, change tasks and reading marks use lightweight editorial styling.
- No empty pre-run output panel or repeated readiness/device boilerplate. Actual
  output and its provenance appear after a result. Stop appears during execution;
  export appears for a recorded run. Runtime information and downloads are under
  Tools. Escape restores focus from support menus.
- Native module disclosures replace the overview's card grid and marketing
  sections. Search opens matching modules, clearing search restores their prior
  state, and module hashes open their target. Example previews and portable-work
  controls remain available below the curriculum.
- SymPy's refreshers remain available as quiet disclosures; labelled equations
  share an unboxed results area. Code, mathematical examples, CSV interfaces,
  reports, exact-source exports and package versions are preserved.

Fresh 820px-wide before/after inspection of the first lesson: explanation starts
at approximately 581px → 255px; editor starts at 1533px → 887px;
initial page height is 4273px → 2664px. These are measured rendering
coordinates for this sample, not learning-outcome claims. Also inspected 390px
and 1440px screenshots. Main reading text remains 20px on desktop/tablet and
18px on phones, with 16px code.

Verification retains the full native and real-Wasm suites, plus initial-state
checks and targeted 820/1024px regressions for tablet navigation, optional tools,
search, module deep links and source access. Existing phone, 200% text, saved
draft, progress, mathematical output, CSV/report, error/Stop and static-reading
checks remain in place. This visual/functional review does not replace a learner
study; further density feedback from actual course use remains valuable.

Local verification completed: the full native and real-Wasm browser suites passed
for the quiet layout. After the final focus/save-error adjustments, rebuilt all
three sites, rechecked their local links and ran focused browser checks for
820/1024px navigation and deep links, Stop focus return, cancelled-run output,
optional hints/notes, saved text reopening and unavailable-storage alerts.
GitHub Actions runs the complete suite again before each Pages deployment.

## Visual reasoning and readable results — 13 November 2026

Applied the repository learning-design and UX skills before implementation and after screenshot review. The quiet shell had removed visual grouping as well as clutter: the worked reference floated apart from the editor, several lessons had text-only output, and fixed-size chart labels shrank on phones.

Each of the 30 investigations now has one visible reference illustration. The references address the actual concept: a threshold against equal useful work, competing predictions, co-changing inputs, instrument resolution, controls, randomisation, pairing, clustered readings, interaction, spread, sample composition, sequence, missing outcomes, interval targets, repeated coverage, bootstrap units, useful effects, power, null tails, label swaps, p-values, multiplicity, repeated looks, causal structure, residual shape, environment boundaries, the timing boundary and an evidence record. Numerical references use executed published inputs/results or an explicitly stated model. Their captions identify invention, simulation or mathematical scope. The timing-boundary illustration contains no build-machine timings.

The coverage illustration deliberately shows three covering intervals and three misses from the executed reference, with their simulation run IDs. Its visible caption says this selection must not estimate frequency and reports coverage from all 500 intervals. The published Python's first-30 view remains an honest unselected view; for this seed it happens to contain no misses. The bootstrap diagram repeats whole run IDs with their original differences, rather than inventing new independent units. Multiplicity formulas state independence separately from the broader Bonferroni bound. The causal diagram shows only the arrows present in the generator.

Mathematical notation uses locally hosted KaTeX/MathML. Literal identifiers and Python snippets remain code. The editor, actual results and build reference share one experiment surface; the result stays hidden before execution. Notes, prediction recording, hints and runtime tools remain optional. Large reading/code text, truthful stale/error states, worker cancellation, CSV validation and exact-source exports are preserved. Course JSON revalidates on load so updated question/feedback notation stays consistent with the deployed HTML.

The same executed Matplotlib figure is captured at desktop and phone sizes, without rerunning source or changing plotted values. Phone layouts wrap long labels, enlarge type and place long legends below the axes. A single colour scale moves below its scatter plot. Both SVG versions are retained in run exports; full-size links open the desktop version. The axis labels in the common-cause example were shortened without changing its model or statistics. This change does not treat layout variants as new experiments.

Author review covered 320px and 820px reference figures, phone light/dark examples, actual first-lesson output and every generated phone plot. The reference SVG label and equation audit passed for all 30 lessons. New regression coverage checks reference availability without JavaScript, diagram label bounds, equation reflow, responsive plot sources, resampling unit identity and preservation of plotted values. Existing native and real-Wasm checks cover all examples, numerical agreement (excluding machine-dependent timings), CSV/error/Stop paths, report/run/progress exports, drafts, keyboard access, 320/390px layouts, 820/1024px navigation and 200% text.

These are mathematical, browser and author checks. No learner study has established the illustrations' learning effectiveness. Plot readability was reviewed in Chromium with emulated widths; it has not been validated on every physical phone or browser.

## 2026-11-14 — illustrated course introduction

Applied the repository learning-design and UX skills before and after the
homepage work. A question notebook, comparison groups and magnifying glass
introduce the course visually. The original SVG artwork is conceptual, with
illustrative marks rather than measurement claims. The supplied Common Ground
screenshot guided the composition; the scene and code are original.

A dark blue hero pairs the illustration with a clear course promise and the
existing Start/Continue action. The illustration stacks after the text on
phones. Course search, module deep links, reading progress and portable work
remain available; lesson reading layouts retain their quiet typography and
learning activities. Artwork is embedded locally and requires no image service,
remote fonts or animation. SVG title/description and keyboard focus are retained.

Verification: all nine native tests passed; 30 real-Wasm examples matched their
native results. The full check covered exports, CSV validation, saved drafts,
error/Stop recovery, keyboard/tablet navigation, both themes, JavaScript-free
reading and narrow/200% reflow. Link checks passed for 32 pages and 1,496 relative
links/fragments. After the final progress-bar styling, rebuilt and repeated
focused hero/quiet-layout checks. Captured all three new heroes at
320/390/820/1440px and checked 200% text and label bounds. Inspected phone and
tablet/desktop compositions. Evidence is in test-results/hero-*.png; these are
functional and author-design checks, not a learner study.

## 2026-11-17 — experiment instructions and run recovery

Reviewed the learner instructions and followed the revised activities in
lessons 1, 17, 29 and 30. A single editable value now drives each threshold or
interval-level comparison. The timing lesson identifies which settings to
change, what to record, and which output fields to check. The recording cue sits
above Run Python. The capstone keeps its independent-pair requirement visible
beside the CSV picker and identifies the selected file and the file used for the
last successful result.

Restoring the example retains the most recently replaced draft for that lesson.
The editor offers a keyboard path to run code, and a failed attempt appears
separately from the previous result. A browser test deferred reading a CSV at
390px and verified focus returned to the picker. A second failed capstone run
preserved the last successful source and CSV input, including the CSV's final
newline, in the run JSON and Markdown report.

`npm run check` passed nine native tests, all 30 real-Wasm examples, and 1,496
relative links and fragments across 32 pages. Chromium walkthroughs exercised
the revised settings and timing boundary at 390px and 1280px and checked reflow
in both themes. These checks establish that learners can complete the flow and
inspect the intended evidence. No learner study measured understanding.

## 2026-11-17 — full learner-facing review

The [opening and closing copy audit](copy-audit.md) records the full rubric check
for all 30 investigations, the shared interface and notes, the literal edits and
expected evidence, and the distinction between functional and learning evidence.

## Python startup review

Applied the UX and learning-design skills to the existing lesson route. The
learner predicts, edits and selects Run Python as before. Preparation begins
after rendering on eligible visible lessons and only loads Python and pinned
packages. The overview and field notes do not start a Python worker. The
prepared worker joins the first explicit Run and receives the editor source at
that click. Only an actual run can produce a result.

Package transfers can overlap Python bootstrap. Wheel versions, build-time
hash checks and printed evidence are preserved. The worker and its embedded
helpers share the app build ID. The pinned engine has its own versioned path.
Existing per-run variables, figure cleanup and reusable imports remain in
place. Restart Python under the editor tools clears the worker, including
its virtual files, and keeps the edited source. Slow connections, Save Data,
small reported device memory and background tabs defer speculative startup.

The browser suite checks the prepared path with denied storage and no idle
callback, Run during initialization, repeated clicks, fresh user variables,
restart clearing a virtual file, explicit Run with Save Data, cancellation,
worker-load failure and manual recovery. The full course checks still compare
real executions with authored examples and inspect accessible reading and
recovery. This review covers the implementation and learner controls.

## Offline implementation review

Applied the local UX and learning-design skills. App status is available beside the existing header controls, using a native modal with a dimmed backdrop and keyboard focus return. The primary action follows the state: Save offline copy, Update offline copy, Restart to update or Repair offline copy. Essential status and progress stay visible; version details are optional. Existing models, outcomes, simulated-data labels and prerequisites are preserved.

The complete runtime and all lesson/figure assets are pinned and saved, including responsive images. Saved output remains actual execution evidence; restoration creates fresh blob URLs without running Python. Code, notes, report fields, CSV contents, reading marks, quiz feedback and prior Python errors are kept independently of the downloaded course cache. Infrastructure recovery keeps the last genuine output and saves verified work before reload. Ordinary Python exceptions do not open the file-recovery dialog.

The source work was isolated from pre-existing edits in the original checkout. Its runtime-only fallback correction is included here because offline package loading must not fall through to an external CDN. Existing local document edits remain untouched. Verification commands and limitations are recorded in offline-update-design.md. Functional checks do not demonstrate learning effectiveness.

Publication review: a real public asset audit identified a required empty `.nojekyll` marker omitted by Actions. The fix excludes that deployment-only marker, preserves hidden upload files and verifies the downloaded publication artifact. Regression tests cover a missing or corrupted hidden dependency and retention of the earlier marker-affected release. This addresses the build-to-deployment gap; it does not change lesson models or prerequisites.

## Shared header icon controls

UX and learning-design review: compact Material 3 theme/offline actions replace header text controls; 48px targets, action labels, tooltips and focus outlines preserve discoverability and keyboard access. Existing native theme handlers, offline verification, saved work, runner controls and subject-specific links remain authoritative. The saved badge requires a verified current offline copy; an update dot identifies an offered update. Go keeps a status icon because it offers no complete offline copy. No lesson sequence, teaching claims or prerequisites change. Review phone/tablet/desktop, both themes, keyboard, storage denial and the real save/update state transitions. Functional evidence is recorded with the change; it does not establish learning effectiveness.


## Visible header labels (2026-11-26)

UX and learning-design review: retain the Material symbols and add visible
**Offline** and **Theme** labels so touch users can identify the actions without
a tooltip. The Code runner name and state, subject-specific tools, native theme
preferences and verified offline/update badges remain. Controls fit their text,
use at least 48px touch targets, and wrap on narrow screens rather than hiding
labels. No execution, lesson instructions, progress or saved-work contract changes.
The shared [course design guide](https://github.com/snowch/cuda-python-lab/blob/main/docs/course-design-guide.md#theme-and-offline-icons)
records this rule. Validation covers the built header at 320, 390, 820 and 1440px
in both themes, keyboard focus, modal opening/Escape, persistence and project-local
asset requests. Functional checks do not establish learning effectiveness.

## 2026-11-27 — course audit: problem-first flow

Reviewed the thirty lesson definitions, all example scripts and the shared renderer at commit 485c3e62650a3086d7dac00b5a7420d013888268. Implemented problem-first openings, prediction before reference explanation, and lesson conclusions for every lesson; expanded lessons 1–3 with plain-English reasoning, separate model versus measurement tasks, and fair-test design before the deliberately invalid data edit. Previewed SE in lesson 9 and hypothesis testing in lesson 20; made BCa an optional extension in lesson 18. Added content-contract and browser layout/order assertions. Existing Python source and public lesson slugs are preserved. The authoring changes have not been executed in native Python or browser in this editing environment: CI must run `npm run check` and offline regression checks before treating the change as verified. No novice usability study has been conducted. Remaining audit work includes earlier real measurement, visual parameter controls, course-order changes, feedback and capstone improvements.

### Follow-up: notation regression

The first audit commit passed native example execution, static generation and link checks, but the browser run stopped at an obsolete expectation of three KaTeX fragments in lesson 1. The revised prose deliberately uses plain A and B labels and one explicit percentage-reduction equation. The browser test now verifies the exact inline TeX, the separately rendered reference equation and absence of KaTeX errors. The original numerical, execution, accessibility and offline checks remain intact. Full CI and deployment are pending on the follow-up commit.

## Compact offline status indicator

Applied local UX and learning-design guidance. The next action remains the
existing Offline dialog; its real worker verification and transfer state
drive the badge. Existing reading, runnable examples, local results and
recovery are unchanged. The badge and status announcement do not add an
action, a visible text row, or a keyboard stop. Online release notices
remain distinct from verified current-copy readiness. Automated browser
regression covers cancellation, real worker registration failure and evicted-file repair, retry, paused
update, ready status, geometry at 320/360/390/820/1440px in both themes,
reduced motion and keyboard operation. See offline-update-design.md for the
permanent guideline. These functional checks do not establish learning
effectiveness.

### Prior-version readiness correction

Real two-release verification keeps the earlier offline copy ready while the
new online version fails byte verification or its update transfer pauses.
The accessible status identifies which version remains usable. A fresh
first-save interruption shows amber; terminal hash mismatch without a
verified copy shows red; a genuine retry returns green. Existing execution
and saved-work controls remain unchanged.
