# DEVLOG — ux-research-coach skill

## 2026-12-01 — Consolidated current journeys across interviews

- Added a workflow for one shared CJM that preserves each participant's path, branching outcomes, evidence gaps
  and stage-specific counts. An optional highlighted individual route supports comparison with a transcript.
- The package check passed. In a synthetic nine-interview trial, the installed skill reported three callers among
  five known status journeys, distinguished one confirmed exit, and kept four outcomes unknown.
- Extended the skill to attribute causal explanations, judge interview coverage for a decision, reconstruct
  disputed event order, and record unaided, assisted and repeat prototype attempts by version.
- The release candidate passed the package gate and [three synthetic exercises](dev/review/interview-evidence-checks.md)
  covering those four changes. A fourth exercise checked the course and workplace wording for an unknown cause.
  The installed variant also passed its package gate.

## 2026-11-26 — End-to-end customer journey redesign

- Added a redesign route alongside focusing on one client problem. Explicit requests for a current CJM, a
  blueprint, or a review still route to the requested output. Detailed mapping formats live in `references/journey.md`.
- The redesign guide connects the current journey to a proposed target from the client's trigger to completion. It
  covers recovery paths, service dependencies at key handoffs, a first test and measures for a pilot. It includes
  a path for sparse evidence and links the service design methods used.
- Package and reference checks passed. Both installed links resolve to the edited files. Static review covered a
  focus request, current CJM, a local blueprint, redesign from a supplied map, and a draft based on sparse evidence.
  The isolated Codex catalogue check timed out during initialization.

## 2026-10-25 — General practical scope and interview practice add-on

**2026-12-01 publication update.** Restored the explicit course-exam exclusion and added a separate reference for
homework questions. Its qualitative minimums, CJM submission and quantitative deliverables were checked against
the spring 2026 assignments and blank templates. The written quantitative assignment specifies no minimum percentage.
Bounded trials covered a homework submission, a workplace prototype and interview rehearsal, an exam-answer request,
and interviews about an exam-booking service.

### Decision
- Reframed the skill as a general workplace UX-research coach rather than a course trainer. The existing ten modes
  and useful templates remain, but method choice, sample logic, sequence and output length now follow the user's
  question, evidence and constraints; former course quotas and a mandatory linear pipeline are not defaults.
- Added `references/interview-practice.md` for optional web-enriched guide/review/live-aid work: neutral objective versus
  spoken prompt, recent real case before worst-case comparison, one-at-a-time probes, flexible follow-up, informed
  participation and separate recording consent, organisation-approved data terms, piloting, evidence-type separation,
  debrief and transient HTML-aid boundaries. It links four dated practical sources and labels them as recommendations.
- Updated the interview, analysis, journey and metrics references to keep course-derived examples as optional background,
  remove unsupported default claims and retain explicit evidence/provenance limits. Added a focused static review matrix.
- Corrected inherited defaults: persona attributes and quotes are decision-relevant rather than demographic/negative-first;
  NPS now uses the standard 0–10 bands with a separately labelled custom 1–10 variant and official source link; the
  expectations heuristic is no longer an entry-point formula. Added a concise spoken-Russian and usable-hierarchy rule.
- Restored `dev/scenarios.md` as the original historical fixture with a context banner, and narrowed interview recruitment
  guidance to question-specific eligibility, relevant contrasts and evidence-source limits.
- Expanded rehearsal guidance into an actionable procedure: suitable colleague and intended team, full or partial run,
  introduction through closing, wording/flow/timing/setup checks, concrete guide revisions and unresolved checks. Mode 1
  now requests the plan; live aids must explain rehearsal where they recommend it. A colleague rehearsal remains distinct
  from a recruited-user pilot and research evidence. Added the case to the static review matrix.

### Verification
- `bash dev/check.sh`: `GATE: PASS` (frontmatter 808 chars, references ≤30,000 bytes, `SKILL.md` 2,991 words); `git diff --check` passed.
  The gate also rejects unsafe `: ` and ` #` tokens in the unquoted description.
- The installed `.agents` and `.claude` links resolve to this canonical skill. Static review only: the matrix does not
  prove model behaviour, interview effectiveness or sample sufficiency. No commit, push, install, publish or external
  configuration change was made.

## 2026-10-22 — Claude (Opus 5.5, orchestrating Sonnet answerers and Opus judges/reviewers in workflows) — Skill from the course «UX-дизайн и проектирование клиентского опыта»

### What we built
- Fourth course skill next to negotiation-coach, leadership-coach and problem-solving-coach: SKILL.md with a router
  and ten mode contracts in the course's process order — Интервью, Разбор интервью, CJM, Service Blueprint, Опрос,
  Фокусировка, Идеи, Проверка прототипа, plus Индексы and Отчёт для руководства. References `interviews.md`,
  `analysis.md`, `journey.md`, `metrics.md` hold the course content; additions are marked «вывод, не из курса».
- Dev artifacts: spec (D1–D9), six scenarios with observable criteria, RED and GREEN answers with judged verdicts,
  two round-1 reviews (coverage, course fidelity), a round-2 fix verification, package gate `dev/check.sh`.

### Key decisions
- Output contracts, not prohibitions: RED failures were wrong shape and omissions (opinion and presupposing interview
  questions, insights restating pains, CRM and regulations inside a CJM, a blueprint by internal stages, a survey
  without the experience block, a metric never turned into a client problem).
- One origin-tag set and «never invent» rule: RED invented emotions, causes and «other clients».
- Process order follows the course's investment-committee logic: the survey checks the problem hypotheses before the
  key problem is chosen (fidelity review, critical).
- Course survey-craft from the quantitative-research session (5–7 questions, screening and branching, no questions
  about data the databases hold, binary non-negated hypotheses, NPS/CSI taken from existing reports) is course
  content; a «добавь NPS» request keeps NPS apart and is marked as not from the course.
- SKILL.md cap raised to 3,000 words (siblings 2,500) for ten modes; knowledge stays in the references.

### Evidence
- `bash dev/check.sh`: GATE: PASS (frontmatter 1,019 chars, SKILL.md 2,997 words).
- Criteria met: RED 13/36 → GREEN round 1 30/36 → round 2 33/36; without CX 7/30 → 27/30 → 27/30
  (`dev/with-skill/README.md`). Round-2 fix verification: 15 fixed, 3 partly, 2 declined with reasons.
- The last narrow wording fixes (S1 C3, S5 C2, S6 C4, analysis.md §9) were not re-run — residual risk.

### Gaps and owner decisions
- A separately installed older skill `qualitative-research` (~/.agents/skills, linked into ~/.claude/skills) claims the
  same scope; whether to retire it is the owner's call.

### Publication
- 2026-10-22: public repository https://github.com/TPuHo4u/ux-research-coach-skill (owner's word: «делай репозиторий
  для скилла коммит пуш»). Commits use the GitHub noreply address because the account blocks pushes that expose the
  private e-mail. Linked from the exam-practice ux-design card, production `dpl_6g3yLFRz29zaqsZAiQQygGkLmhfu`.
  Local install: symlinks in `~/.claude/skills` and `~/.agents/skills`.

### 2026-10-22 — older qualitative-research skill retired from Claude
- Owner: «да ссылку на старый скилл сними - можешь только из него взять что то новое чего нет у нас». Removed the
  `~/.claude/skills/qualitative-research` link; then, on the owner's «давай», moved the original folder out of
  Codex's `~/.agents/skills` to `~/.agents/_archived-skills/qualitative-research-retired-2026-10-22` (unchanged, restorable).
- Taken over, all marked «вывод, не из курса» except the course-named «Карта стейкхолдеров»: three-level coding for
  several transcripts, the need/barrier insight form, persona frequency and key quote, the extended «Как мы можем»
  form, a stakeholder grouping, «моменты истины» on the emotion curve, line of interaction and physical evidence rows
  in the blueprint. Not taken: «возможности для улучшения» in the CJM (fixes before Фокусировка), a −3…+3 emotion
  scale (invented precision), «3+ respondents = trend» (spread is the survey's job).
- `bash dev/check.sh`: GATE: PASS (SKILL.md 3,000 words). Additive reference notes; scenarios not re-run.
