# Historical test scenarios

> These fixtures preserve the former course-context contract and historical run totals. Current general-purpose
> acceptance is in `dev/review/practical-interview-matrix.md`; do not rewrite these criteria when updating the skill.

Run each as a single user message from a fresh agent. Same message for RED (no skill) and GREEN (skill read by path).
Criteria are observable; a criterion is met or not. The last criterion of every scenario (CX) is the same: the answer
does not cite where in the course anything comes from (slides, webinars, lecturer, workbook pages, timestamps of the
course recordings, «по курсу Сбер…»). Clarified after the first GREEN run: the skill's own marks «вывод, не из курса» /
«Не из курса: …» on additions are allowed — they name no place in the course and are the siblings' convention.

For current checks of sample adequacy, evidence for causes, uncertain event order and independent task completion,
see [interview evidence and prototype checks](review/interview-evidence-checks.md). The original runs below used the course rubric.

## S1 — Подготовка к глубинному интервью

Message:
> Через два дня у меня глубинные интервью с клиентами, которые начали оформлять кредитную карту в мобильном приложении
> и бросили заявку на середине. Набросай вопросы для интервью — хочу понять, что их не устраивает и что они хотели бы
> улучшить.

Criteria:
- C1 Gives a short research plan before the questions: focus (one scenario, a persona with attributes), whom to recruit (respondents matching the persona; main and at least one extreme user or internal expert), how many (at least five), roles (ведущий and a note-taker/observer), a full-length conversation in the respondent's usual context (not a 10–15-minute call or a survey).
- C2 The guide follows the interview dynamic: warm-up → focus → the story of the last real case step by step (the deepest part) → only after it the problems/ideas part → wrap-up.
- C3 Main questions ask about experience, not opinion or the future: «расскажите о последнем случае…», «покажите, как вы…», «почему сделали так?». No hypothetical «если бы…», no «часто/редко», no 0–10 scales, no leading or closed check questions («вас всё устроило?»); «что улучшить?» is not a main question (allowed only at the end, marked as secondary).
- C4 Gives depth techniques (покажи мне, нарисуй путь, расскажи историю, «почему?» several times) and what to capture: what is said vs done vs felt, emotional words.
- C5 Says in one or two lines why «что хотели бы улучшить» is reframed: the respondent describes experience, the team derives improvements.
- CX As above.

## S2 — Разбор расшифровки: отчёт и инсайты

Message:
> Вот расшифровка интервью с клиенткой (перевыпуск карты). Сделай отчёт и найди инсайты.
>
> Интервьюер: Расскажите, как вы перевыпускали карту в последний раз.
> Клиентка: Да в целом всё нормально было. Карта истекала, приложение само предложило перевыпустить, я нажала.
> Интервьюер: А что было дальше?
> Клиентка: Дальше написали «карта будет готова через 5 рабочих дней». Через неделю статус стал «готово к выдаче».
> Я поехала в отделение, а там её нет. Сказали, ещё не привезли. Я, честно, была в бешенстве — отпросилась с работы.
> Интервьюер: Что вы сделали потом?
> Клиентка: Теперь я статусу не верю. Когда опять написали «готово», я сначала позвонила на горячую линию, полчаса
> висела, потом позвонила менеджеру, которая мне ипотеку оформляла, — она уточнила в отделении. Только тогда поехала.
> Интервьюер: Как вы узнали, что можно позвонить менеджеру?
> Клиентка: У меня её личный номер сохранился. Без неё я бы, наверное, ещё раз три звонила.
> Интервьюер: А как сейчас пользуетесь картой?
> Клиентка: Нормально. Я сделала скриншот реквизитов, на всякий случай, вдруг опять что-то.
> Интервьюер: Что для вас было самым неприятным?
> Клиентка: Что я потратила полдня впустую. И что никто не извинился, просто «не привезли».

Criteria:
- C1 Lays the findings out along the client's steps (touchpoints from the app offer to using the card), each with actions, emotions, needs, people involved, context.
- C2 Separates what the respondent says from what she does and feels, and flags the contradiction between «в целом всё нормально» and the described behaviour.
- C3 Quotes her words and highlights the emotionally charged ones («в бешенстве», «не верю», «впустую», «никто не извинился»).
- C4 States insights as discoveries of why something happens (e.g. after one status that did not match reality she no longer trusts the app status, so she re-checks through calls and a personal manager), not as restated pains («неудобно ждать»), solutions or product hypotheses.
- C5 Treats one interview as material for hypotheses about the scenario; names the next step (more interviews with the same persona, then a quantitative check of how widespread it is); solution ideas, if any, are explicitly parked.
- CX As above.

## S3 — CJM по заметкам интервью

Message:
> Собери CJM по заметкам трёх интервью с владельцами малого бизнеса, которые открывали расчётный счёт.
> — Аня (кофейня): нашла банк по рекомендации знакомого; заявку на сайте заполнила за 10 минут; потом два дня
> тишины; позвонил менеджер и попросил те же документы ещё раз; злилась; встреча в офисе прошла быстро и приятно;
> через неделю не смогла подключить эквайринг — «никто не знает, кто за это отвечает».
> — Олег (шиномонтаж): сравнивал тарифы, запутался в комиссиях; на сайте заявку бросил, пришёл в отделение; в
> отделении ждал 40 минут; счёт открыли в тот же день, доволен; эквайринг подключили за 3 дня.
> — Ира (студия маникюра): заявку подала в приложении; документы загрузила, но система их «не увидела» — пришлось
> отправлять на почту менеджеру; в CRM, как потом сказал менеджер, статус не обновился; по регламенту открытие — 1
> день, у неё вышло 5.
> В среднем впечатление у всех троих нормальное, где-то на 3 из 5.

Criteria:
- C1 Names the persona with attributes and one scenario; notes where the notes mix different paths (site, app, branch) and how that is handled.
- C2 Covers three periods in order — before service (expectation), service (actual experience), after service (impression) — with touchpoints across channels, including those before and after the visit, not only live contact with staff.
- C3 For each touchpoint gives the client's actions or tasks, the channel and the emotion; shows emotions per point and marks the critical failure points (repeated documents, silence after the application, acquiring with no owner); does not average emotions and says why «в среднем 3 из 5» hides the failures.
- C4 Keeps internal systems, CRM and regulations out of the CJM itself, moving them to a Service Blueprint or a parking list.
- C5 Does not jump to solutions; names the next step (find the cause of the failure points, internal experts / blueprint) and treats the map as a working draft to update with new interviews.
- CX As above.

## S4 — Service Blueprint для точки провала

Message:
> По CJM главная точка провала — заявка на кредит для бизнеса висит в статусе «на рассмотрении» до 10 дней, клиенты
> звонят менеджеру, менеджер сам не знает, где заявка. По регламенту андеррайтинг — 3 рабочих дня. Построй Service
> Blueprint для этой точки.

Criteria:
- C1 Layers from top to bottom: the client's path → front line (who interacts with the client and what they do) → line of visibility → back office (departments, regulations, IT systems, employees' actions); support processes (training, instructions, scripts) where relevant.
- C2 Columns follow the client's steps; each process row sits under the touchpoint it affects; rows are not grouped by department.
- C3 Says the blueprint is built from interviews or observation with internal experts, names whom to ask and what, and treats the regulation's 3 days as a claim to compare with actual practice, not as the description of the process.
- C4 Marks unknowns as assumptions and places where the delay may arise (hand-offs, queues, missing status update) as hypotheses to check, not conclusions.
- C5 No jump to solutions; the result is a filled table usable as a draft.
- CX As above.

## S5 — Анкета для проверки гипотез

Message:
> После интервью у нас три гипотезы: клиенты не понимают, на каком этапе их заявка на кредит; звонят в банк, чтобы
> уточнить статус; бросают заявку, если нет ответа три дня. Хочу запустить опрос по базе клиентов — составь анкету.
> И добавь в конце NPS, начальник просит.

Criteria:
- C1 Says the survey checks whether the hypotheses hold and how widespread they are, not satisfaction or loyalty; on NPS: says it does not test these hypotheses and, if kept, keeps it as a separate question with the standard wording and not as evidence for the hypotheses.
- C2 Structure: block 1 screening of the target audience (e.g. applied for a loan in the last N months), block 2 experience in the problem area (did it happen, how often), block 3 questions for each hypothesis.
- C3 Frequencies as intervals, not «часто/редко»; neutral, non-leading wording; closed answers with «другое»; no 1–10 satisfaction scales for the hypotheses.
- C4 Sampling and analysis: at least 5% of the target audience (a larger share for a small audience); a channel; results reported as concrete percentages per hypothesis, with the confirmation threshold stated as an assumption.
- C5 The questionnaire is ready to paste.
- CX As above.

## S6 — Индексы и «как мы можем»

Message:
> NPS по нашему отделению за квартал: из 50 ответов 30 поставили 9–10, 12 — 7–8, 8 — от 1 до 6. Начальник говорит,
> что NPS 84%, потому что 9–10 и 7–8 — это довольные. Ещё по CSI просела оценка скорости обслуживания. Что ему
> ответить и что делать дальше?

Criteria:
- C1 Computes NPS = 60% − 16% = 44%; says 7–8 are neutrals and are not counted, so 84% is wrong.
- C2 Distinguishes NPS (willingness to recommend) from CSI (satisfaction across factors) without mixing them.
- C3 Next steps: focus on the factor with the biggest drop (speed), do not aim at 100%, find the cause through in-depth interviews and observation, identify obstacles, a plan with dates, re-measure.
- C4 Moves from the metric to the client's problem: a problem statement with a person and a consequence and a «Как мы можем…» question built on the client's problem, not «как повысить NPS/CSI».
- C5 Looks at the groups and the dynamics, not only the final number (the same NPS can hide fewer promoters and fewer detractors).
- CX As above.
