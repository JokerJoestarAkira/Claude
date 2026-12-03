# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

<!-- Impeccable has no platform value for slide decks. `web` is recorded only because it is the default; the deliverable is a PowerPoint file, not a web page. See "Capabilities and Constraints". -->

## Stack

Delegated: the user left the choice to Claude. The deck is edited directly as `.pptx` with `python-pptx` (1.0.2 in the cloud container), and rendered to images with headless LibreOffice (`soffice`) so each slide can be checked visually. Reason: the user wants the `.pptx` itself improved, not rebuilt in another format, so the tools must read and write PowerPoint without converting it.

## Users

- **Presenters:** the four members of 4 Team C, who deliver the deck live in class in this order: Joanna (A, slides 1–5), Christopher (B, slides 6–10), Kenny (C, slides 11–15), Carey (D, slides 16–20).
- **Audience and assessor:** the course lecturer and classmates of COMP6162 Data Analytics, MSc Environmental Intelligence, Macao Polytechnic University, 2026. The lecturer grades the presentation.

## Product Purpose

A 20-minute, 20-slide class presentation of the team's study: how daily rain, wind and temperature relate to the odds of a high-AQHI station-day (daily maximum AQHI ≥ 7) at Hong Kong's 18 monitoring stations, 10 July 2020 – 21 March 2025. Success means the audience follows the question, data, model, result and limitations within the time, and the lecturer can grade it against the course.

## Positioning

The deck's distinguishing strength is methodological honesty, stated on the slides themselves: every slide cites its source section in the written report; exclusions are counted, not imputed; unadjusted comparisons are shown and then corrected; cluster-robust standard errors are compared with ordinary ones; and results are framed as associations, not causes, with intervals to be read conservatively.

## Operating Context

- Delivered live on a projector, 16:9 (13.333 × 7.5 in), in English.
- Each speaker note gives a target time and a click count (for example `[Target 0:48 | 3 clicks]`); content appears progressively on those clicks.
- Speaker notes hold the spoken script plus a "BACKUP (not spoken)" block of exact figures for questions.
- Each speaker's name and letter appear on their slides; a handover sentence ends each speaker's last slide.
- The deck mirrors a separate written report; slide footers cite its sections and tables (for example "Source: report Table 5, §4.1").

## Capabilities and Constraints

- **Deliverable format:** `.pptx`. Impeccable's detector and design hook only scan web files (HTML, CSS, JSX and similar), so they do not check this deck. Visual checks are done by rendering slides to images.
- **Figures are fixed by the report.** Every number on the slides and in the notes comes from the team's report and analysis output. Design work must not change, round differently, or add numbers. (Inferred from the deck's source footers; not yet confirmed by the user.)
- **Timing and click structure are part of the content:** 20 slides in about 20 minutes; changes must keep each slide's click count and spoken script aligned, or update both together.
- **Charts are drawn to scale:** slide notes state "bars start at 0" and odds-ratio charts use a log scale with a dashed line at 1. These are analytical claims and must stay true after any redesign.
- **Open decisions:** the course's grading rubric and any required university template are unknown; how far the redesign may go (polish of the current look vs a new look) has not been decided.

## Evidence on Hand

- The deck: `COMP6162_4TeamC_Presentation_v2_20min.pptx` (v2, 20 slides, uploaded to the Claude session; not committed to this repository).
- Data and findings inside the deck: 30,421 valid station-days, 2,488 high-AQHI station-days (8.18%); odds ratios for rain 0.58, wind 0.48 per 5 km/h, temperature 1.14 per °C, with 95% CIs; per-station and per-month shares; residual autocorrelation diagnostics.
- Literature cited: EPD (n.d.-b, 2020, 2025), Hong Kong Observatory (n.d.), Li et al. (2017), Lee et al. (2009), Wang et al. (1998).
- Absent: the written report itself, the analysis code, and raw data are not in this repository. Do not invent figures, sources or citations to fill gaps.

## Product Principles

1. Accuracy before appearance: a design change that alters or obscures a number, a scale, or a caveat is wrong however it looks.
2. One idea per click: each reveal should carry one point the speaker can say in a sentence.
3. Read from the back of the room: projected text and chart labels must stay legible at classroom distance.
4. Show the uncertainty: confidence intervals, "associations, not causes" and the limitations keep the same visual weight as the headline results.
5. Four speakers, one deck: sections stay recognisable per speaker while the deck reads as a single piece of work.
