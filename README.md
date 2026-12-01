# ux-research-coach

A personal Claude Code / Codex skill for practical client-experience research: preparing and reviewing in-depth
interviews (research plan and guide), turning transcripts or notes into evidence-backed reports and insights, building a
customer journey map (CJM) and a Service Blueprint, focusing a client problem and a «Как мы можем…» question, writing
surveys, reading NPS/CSI/CSAT, generating ideas and testing prototypes with clients. The skill is general-purpose:
choose methods, sample logic and output shape for the research question, evidence and workplace constraints. Optional
course examples provide background. For questions about the course, the
[homework reference](skills/ux-research-coach/references/course-homework.md) records the requirements for ДЗ №1 and №2.

For client journey improvement, ask for either route directly.

- **Фокусировка.** «По этим данным найди одно слабое место клиентского пути, с которого стоит начать». The skill
  identifies the most consequential problem supported by the evidence, or suggests how to verify the priority.
- **Перепроектирование пути.** «Перепроектируй путь клиента от первой заявки до получения результата». The skill
  uses the current journey to draft a target flow, including important handoffs and ways to recover after a failure.
  It proposes a first change to test and how to measure it. See the [redesign guide](skills/ux-research-coach/references/journey-redesign.md).

- `skills/ux-research-coach/` — the skill (SKILL.md + references `interviews.md`, optional practical
  `interview-practice.md`, `analysis.md`, `journey.md`, `journey-redesign.md`, `metrics.md`). Symlinked from
  `~/.agents/skills/ux-research-coach` and `~/.claude/skills/ux-research-coach`.
- `dev/` — historical scenarios with criteria, baseline and with-skill runs with judged verdicts, review notes, the
  current practical-interview review matrix, and the package gate (`bash dev/check.sh`).

## Install

Claude Code:

```sh
git clone https://github.com/TPuHo4u/ux-research-coach-skill.git
mkdir -p ~/.claude/skills
ln -s "$PWD/ux-research-coach-skill/skills/ux-research-coach" ~/.claude/skills/
```

Codex: the same folder linked into `~/.agents/skills/`. Then ask in plain words, for example «подготовь гайд глубинного
интервью», «вот расшифровка — сделай отчёт и найди инсайты», «проверь мой гайд», «собери CJM по заметкам», «составь
анкету, чтобы проверить гипотезы» or «сделай живую шпаргалку интервьюера»; the skill can also be called by name.

## Siblings

Sibling of negotiation-coach, leadership-coach and problem-solving-coach: a work problem that is not about a client's
experience, or a cause tree, belongs to problem-solving-coach; how the user leads their own team to leadership-coach;
agreement from others to negotiation-coach. The skill works with text the user provides and does not transcribe audio.
For a web-enriched practical guide, it may link dated external sources and labels them as recommendations. Course
homework requirements apply when requested. Exam preparation and exam answers are outside the skill.
