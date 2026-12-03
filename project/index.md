---
title: Team Project
---

# Team Project

> **DRAFT — everything from Project Week 1 (Week 9) to the end of the
> semester is still being finalized.** Dates, deliverables and grading on
> these pages may change before each one is released. Each deliverable's
> page says when it's final.

From Fall Break to finals week, you work in a team to design, build, test
and demonstrate a swarm-based Physical AI system for a real-world problem
of your choice: for example disaster response, environmental surveillance (agriculture, pollution), medical delivery, a future transportation system, or terrain modeling and mapping. Every project implements an operational
**Perceive → Reason → Act** loop, keeps a person meaningfully in the loop
through a GUI, and is backed by engineering evidence. See the
[Syllabus]({{ '/syllabus.html' | relative_url }}) for how the project is
assessed overall.

**Using AI:** use it however you like. Every deliverable must be vetted by
a human on your team: no AI slop. You are entirely responsible for what you
present, whether AI helped make it or not.

**Every week:** at least 2 small, reviewed, merged PRs per team member, and
no direct commits to `main`.

---

## Deliverables

<div class="table-wrap" markdown="1">

| Deliverable | Points | In class | Due (11:59 PM) |
|---|---:|---|---|
| [D1 — Project Vision](d1.md) | 40 | Vision presentations, Thu. Oct. 29 | Mon. Nov. 2 |
| [D2 — Architecture + Architectural Spike](d2.md) | 60 | Spike gallery, Tue. Nov. 10 | Mon. Nov. 16 |
| [D3 — Sprint Progress + Safety Cases](d3.md) | 70 | Team presentations, Tue. Nov. 24 | Mon. Nov. 23 |
| [D4 — Testing Agent + Engineering Evidence](d4.md) | 80 | — (fault runs outside class) | Thu. Dec. 3, start of class |
| [D5 — Final System + Presentation](d5.md) | 150 | Final presentations, Tue. Dec. 8 | — |
| [D5 — Final Website](d5.md) | 100 | — | Mon. Dec. 14 |
| [Individual Oral Defense](d5.md#individual-oral-defense-finals-week) | 100 | Finals week | — |

</div>

---

## Week by Week

<div class="table-wrap" markdown="1">

| Project week | Tuesday | Thursday | Slides |
|---|---|---|---|
| **1** (Oct. 27–29) | Planning studio, no AI: vision, use case, wireframes, success criteria. Team repos created. | **D1 vision presentations** | [Slides](https://docs.google.com/presentation/d/1gxFPWLLjOif5asEbWuhkR2hT5mXYHcxc/edit?usp=sharing&ouid=104709123702489306200&rtpof=true&sd=true) |
| **2** (Nov. 3–5) | Guest: Tori Huang-Brauer, *Claude in Software Engineering* | Architecture sketches and architectural spikes; spike questions checked | [Slides](https://docs.google.com/presentation/d/1bmV0wNAs4uQmr3T1mglRBqfukzrX7gUq/edit?usp=sharing&ouid=104709123702489306200&rtpof=true&sd=true) |
| **3** (Nov. 10–12) | **D2 spike gallery**; your slice as GitHub issues | **Hazard analysis (FMECA) and safety assurance cases (GSN)**; team safety analysis started in class | [Tue](https://docs.google.com/presentation/d/1vR7TI9qSxUCDd4cV22lZ1XSbE51QlM0q/edit?usp=sharing&ouid=104709123702489306200&rtpof=true&sd=true) · [Thu](https://docs.google.com/presentation/d/1Ols3_qgaTo2olq-t_BEZrjJjYXHGKbSr/edit?usp=sharing&ouid=104709123702489306200&rtpof=true&sd=true) |
| **4** (Nov. 17–19) | **Project sprint**, UG Commons: team meetings with the instructor | **Project sprint**, UG Commons: team meetings with the instructor | [Slides](https://docs.google.com/presentation/d/1vydUll0Xi45Qx9yLQIrim6FCvADW9NXx/edit?usp=sharing&ouid=104709123702489306200&rtpof=true&sd=true) |
| **5** (Nov. 24) | **D3 team presentations**; testing agents | Thanksgiving | — |
| **6** (Dec. 1–3) | **Build and test**, UG Commons | **Team meetings** with the instructor, UG Commons | [Slides](https://docs.google.com/presentation/d/1GeGOggdKeOwMS23XH_vZl3ff2qr1ijaJ/edit?usp=sharing&ouid=104709123702489306200&rtpof=true&sd=true) |
| **7** (Dec. 8) | **D5 final team presentations** | — | [Slides](https://docs.google.com/presentation/d/1ESybdMY81YVPf76XXeFk13-zGI6O59Ac/edit?usp=sharing&ouid=104709123702489306200&rtpof=true&sd=true) |
| **Finals week** | **Individual oral meetings / defense** (details to follow) | | — |

</div>

A further guest, Matt Brauer on UAV development, will be scheduled when
confirmed.

---

## Your Project Environment

Each team gets a fresh repo from the team template: the course simulation
environment (`lab/`), the multi-vehicle GUI (`gui/`), a website skeleton
(`docs/`), a PR template and team rules for Claude (`CLAUDE.md`). Your repo
and website stay **private** during the semester (your team and the
instructor); at the end your team can choose to make them public, or to
stage a separate public showcase site (see [D5](d5.md)).
Each project week adds one step:

| Project week | Step |
|---|---|
| 1 | Team repo, website, protected `main` |
| 2 | One-command run, `spikes/`, the project section of `CLAUDE.md` |
| 3 | Issues, a project board, your PR-review skill |
| 4 | Substantial progress; your FMECA and safety cases in the repo |
| 5–6 | CI: your unit tests on every PR; your testing agent; demo discipline |

**Resources:** [disaster scenes](disaster-areas.md) (for disaster-response projects) ·
[`mischief_d4.py`](tools/mischief_d4.py) (for D4's fault runs)
