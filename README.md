# ScholarCheck — CS374 (HCI) Team Project

**Team TriPark · Track 3 (AI Assistant and Risks)**

ScholarCheck is a verification-forcing research workspace that intercepts the
habit of blindly copying AI-generated, citation-backed answers and routes the
user through a one-by-one, swipe-based review of each citation before the answer
can be copied. This repository contains the working prototypes referenced in our
Final Report.

All prototypes are **single self-contained HTML/CSS/JavaScript files** — no
build step, framework, or server. Open **`index.html`** to pick a build from a
launcher page, or open any file below directly in a modern browser. (Click the
floating demo button inside a prototype to run the scripted flow.)

## Prototypes referenced in the report

| File | Role in the report |
| --- | --- |
| `prototype_presentation.html` | **The study build** — the exact prototype all 16 participants used during user testing (experimental condition). The Action Lock clipboard interceptor cited in §3.4 is at lines 1266–1284. |
| `userstudy_chatgpt_v2.html` | **The control** — a faithful ChatGPT-style interface used as the baseline condition. Same fixed citation set as ScholarCheck, so only the verification layer differs. |
| `prototype_FutureWork.html` | **The post-study redesign** — color-neutral verification cards plus a hover "How?" tooltip that reveals the four-step check (DOI Lookup, Database Search, Metadata Match, Topic Relevance). Built after the study to address the "blind swiping" and "black-box verification" findings. |

## Supporting assets

- `source1.png` … `source20.png` — the source-page preview screenshots shown on
  each citation card (hover "View Source").
- `setup.txt`, `interview.txt`, `nasa_tlx.txt`,
  `final_essay_assignment*.html` — materials used to run the user study
  (consent terms, interview questions, NASA-TLX items, and the writing task).

> Note: `scholarcheck_logo.png` is not committed; the prototypes still run, the
> header logo simply does not render.
