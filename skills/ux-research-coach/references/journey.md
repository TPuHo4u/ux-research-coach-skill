# Journey: service scenario, CJM, Service Blueprint

Serves mode 3 (CJM) and mode 4 (Service Blueprint). Use it as a practical mapping reference; course-derived examples
are optional background, not universal requirements.

## 1. Service scenario and expectations

**Сервисный сценарий** — the client's path through all touchpoints of interaction with a service (optional example: a
trip from dreaming of a holiday to the review after returning). It is formulated **from the client's position**, to
find the critical points where the impression fails. It is not a front-line employee's regulation and not the
stages of a project.

When mapping a service, compare the person's expectation with the observed experience. This is an optional heuristic for
asking what shaped the impression, not a mathematical equation or universal rating rule; check both sides in the user's
evidence.

| Situation | What to do |
|---|---|
| Same service, different expectations | better for the one whose expectation is not above the fact; high expectations do not improve the impression |
| The fact cannot change (a long wait) | name the real time honestly and in advance: the expectation moves to the fact |
| Advertising «fast answer» with the same fact | raises the expectation, the impression gets worse |
| The procedure is set by law | make the reasons for waiting transparent, improve other touchpoints |

**Безупречный сервис = Система + Человек.** Система — regulations and information systems; Человек — the employee
and his attitude to the client. Regulations and IT work but the employee is formal → «Человек» is missing.

Theatre analogy: **сцена** = experience and impressions (what the client gets); **закулисье** = the process that
creates the impression. Touchpoints are where the client meets the company, not the backstage.

## 2. Customer Journey Map

**Путь клиента / CJM** — a single map of the client's interaction with the company, with defined touchpoints, the
client's actions and the products used, with all the emotions and barriers he meets while using the service. Not just
«the process of using a product» and not «steps from the application to getting the service».

**A common three-period grouping (use when it fits the scenario):**

| Period | What forms |
|---|---|
| Досервисный (pre-service) | Ожидание |
| Сервисный (service) | Фактический опыт |
| Пост-сервисный (post-service) | Впечатление, удовлетворённость |

**Touchpoint** — any contact of the client with the company along the whole scenario. The channel does not matter
(branch, call, app, site, letter, SMS); steps before and after the service itself count; interactions outside the
scenario do not. Counting only live contact with staff is a trap.

**What goes into a CJM:** the persona going through the scenario; a timeline; all touchpoints of client and company;
the client's actions and tasks at each point; channels; emotions along the whole route. Technical means and
employees' regulations are not CJM — they are Service Blueprint.

**Practical output for mode 3.** Name the persona's relevant attributes and scenario. Show each touchpoint's
description, channel, client action, task and need, and the emotion per respondent with a short quote or
«нет данных». The +/0/− notation is a team convention. Add the owner of the touchpoint, or [?] if unknown. For more
than six touchpoints, use one row per touchpoint. Record what the client did, saw, heard or felt. Put CRM details,
formal deadlines and staff actions behind the line of visibility in the blueprint. A promise heard by the client
can be recorded in their words.

**Template rows** (one column per touchpoint, grouped by stages): этапы → точки контакта → описание точки контакта →
канал взаимодействия с сервисом → что клиент делает → задача клиента в этой точке → эмоциональные впечатления клиента
(a curve). Header: имя (persona), проект, дата. Understanding which task the client tries to solve at each point is a
huge potential for changing the scenario. A «Process ownership» row («кто и за что отвечает») links to the blueprint.

**Emotions** are there to find the **critical failure points**: points with negative emotions can be marked as
improvement zones. Emotions are **not averaged** when an average would hide a critical point, and the team should not
run to ideas before understanding the cause of a failure. Mark the peaks too, and the «моменты истины»—points where the
client decides whether to trust the service or leave. Optional example: an application for contract approval goes to
the archive after 15 days and is filed again; the repeated loop is the evidence to investigate.

For each critical point, show the evidence and the sign of trouble, such as repetition, an unresolved question,
waiting or confusion. Mark an inferred interpretation as [вывод] and scope the conclusions to the cases and data
covered. Close with the smallest useful check for the failure point and update the map as evidence comes in.

**The template is not a holy grail.** It is support, not dogma. Keep the map on stickers: easy to change, remove,
rewrite. A beautiful map is a pity to «spoil», so inaccuracies stay; new interview data are a reason to update it.

**Facts and assumptions.** Mark where each material claim comes from. Without interviews or equivalent user evidence,
title the map as a hypothesis, sketch candidate touchpoints and channels, and leave emotions as «нет данных».
Use the draft to focus interviews, observation or another check matched to the gap.

**One possible mapping route:** choose the scenario and the client → identify interaction channels → plan and run the
research → describe touchpoints with the client's eyes → find who is responsible for what inside the company → build a
process map (SB) when needed → formulate problems and design questions. Adapt the route to the decision and evidence.

### 2.1. Сводная CJM по нескольким интервью

Use one map when participants pursued the same goal in a comparable situation. Title it «Сводная карта пути
клиента: [сценарий], по [N] интервью». If the goals or sequences describe substantially different scenarios,
use labelled lanes on the requested shared map, or separate maps when that suits the request.

1. Reconstruct each participant's actual sequence from trigger to the last known outcome. A working matrix can
   have participants as rows and episodes in time order. Keep an anonymous ID and a pointer to the relevant
   passage. Distinguish «не обсуждали», «пропустил шаг» and «прекратил попытку».
2. Align episodes by the task the participant was trying to accomplish. Use that task as the stage heading.
   Under each stage show the observed actions, channels and outcomes. Draw a branch where experiences diverge,
   including retries and early exits. Connect stages only when the sequence is supported by the evidence.
3. Attach barriers and reported emotions to their branch, with participant IDs and a short quote where useful.
   Preserve both contrasting reactions and a consequential case seen once. A shared emotion curve can hide these
   differences. If counts help, count distinct participants with evidence for that point and give the relevant
   base. Counts describe the interviews; population prevalence needs separate evidence.

**Illustrative example.** Nine people discussed submitting a request. Five described how they learned its
status. Under «Узнать статус заявки», show «получили уведомление» (Р1, Р3) and «позвонили сами» (Р2, Р4, Р5).
The other four interviews leave this stage unknown. The supported finding is «3 из 5 описавших этот этап звонили
сами». Feelings or reasons for calling need their own evidence.

**When the order could change a decision (вывод, не из курса).** Compare what the service promises, what a dated record actually
captures, and the sequence the participant recalls. Keep unresolved events on the map with «порядок неизвестен».
Check the smallest relevant transcript passage, existing record or participant's own timeline. An SMS marked
«отправлено» establishes the recorded send event. A call before that event suggests investigating timing. A
call afterwards leaves delivery, visibility and the reason for calling open until evidence distinguishes them.
[Halvorsrud et al., planned and actual journeys](https://www.sintef.no/globalassets/sintef-digital/hci/halvorsrud_2016_customer_journey_analysis.pdf)
and [GOV.UK, reconstructing a timeline with a participant](https://www.gov.uk/service-manual/user-research/researching-user-experiences)

If a submission asks for the map behind one transcript, an optional overlay can highlight that participant's
actual route and identify the matching transcript. Describe this as a presentation choice. Follow the assignment's
wording when it specifically requires an individual map.

## 3. Service Blueprint

**Service Blueprint (общая схема сервиса)** unfolds the service scenario «вовнутрь компании»: what in processes,
actions, technical equipment or regulations creates the impression at each touchpoint. The service at a point is the
result of several teams' work.

**Layers from top to bottom:**
1. **Путь клиента** — the client's path through the scenario and his impressions (pre-service / service / post-service).
2. **Фронт-лайн** — who interacts with the client at each point and what actions they take.
3. **Линия видимости для клиента.**
4. **Back-office** — who or what creates these front-line actions: подразделения, регламенты, технические средства,
   действия сотрудников (several rows).

| Where | What is described |
|---|---|
| Above the line of visibility | status texts on the screen, the employee's answers on the line — the client's experience and the front line |
| Behind the line of visibility | the queue of applications by the regulation, the systems used, other units' actions |

Two useful blueprint rows: a **line of interaction** between the
client's actions and the front line, and **physical evidence** — what the client holds or sees at each step (screen,
SMS, letter, document, card, sign in the branch).

The «общая схема сервиса» includes: the IT tools of the point; the processes that produce the result; instructions,
scripts, policies; processes that affect the employee (training, onboarding).

**Steps of building (when a blueprint is needed):**
1. **Interviews (or observation) with internal experts** from the units that affect the touchpoint: understand the
   processes, procedures, specialists' actions. The result is an understanding of all processes behind the line of
   visibility. Not a scheme drawn from instructions and not a survey of clients.
2. **Describe** the processes, procedures, actions of other units' employees and the technical means that affect the
   touchpoint but are invisible to the client. **One horizontal row = one process or set of actions; vertically it
   stands under the touchpoint the client named.**

**Practical output for mode 4.** Put the client's steps around the failure or across the requested span in columns.
Include what the client sees and does there. Align each front-line action and backstage process with the touchpoint it
affects. For hypotheses about the cause, name whom to ask by team, what to ask or observe, and the smallest check from
process records, observation, expert interviews or a survey. Update the blueprint after checking.

**Relationship to other tools.** Anchor the blueprint to an observed or explicitly hypothesised client path. A draft
CJM and blueprint may be developed in parallel when that makes the evidence gap clearer. For a target journey, use
`journey-redesign.md` to identify which handoffs need a blueprint.

**Traps:**
- building the blueprint «по инструкциям» instead of interviewing internal experts; a regulation's deadline is a
  claim to compare with the real practice, not the description of the process;
- grouping processes by department without tying them to touchpoints;
- low detail: CJM and blueprint not synchronised by steps, or done formally; no split between the client's actions,
  the visible part and hidden processes — the failure point cannot be found;
- a weak link between the pain and the business metric: the metric is declared but the map does not show where it
  fails.

Places where a delay or a failure may hide (hypotheses to check in expert interviews or other evidence):
hand-offs between units, queues, a status that is not updated or not shown to the client, documents requested again,
no owner for a step.
