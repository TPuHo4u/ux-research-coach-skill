# End-to-end customer journey redesign

Use for mode 11. Adapt the depth to the requested decision and available material. The working output is a target
journey and a way to test whether it helps the client reach their goal.

## 1. Define the client's goal and boundaries

Name the client or segment, their situation, the trigger, and the result that counts as completion for them. Cover
preparation, waiting and follow-up when they affect the result. For example, booking a repair can be one step in the
journey to getting a working device back. Keep channel switches in the same map when they are part of one client's
route. Use separate maps when different groups or goals lead to materially different paths. Bring forward any given
constraints, such as a required check or a team that owns part of the service.

## 2. Establish the current journey

Reuse the supplied CJM when it covers the scenario. Use `journey.md` §2 when a new map or a gap needs work. Attach the
source to consequential observations. Interviews or observation can show how clients experienced a step. A product
walkthrough can confirm what a screen shows. Analytics and support records can show behaviour or volumes within
their coverage. In sparse cases, make a brief working map with [допущение] on inferred steps and [?] on unknowns.
Keep emotions and counts tied to evidence.

Show where clients already succeed and where effort accumulates across steps. Inspect waits, repeated work, handoffs,
abandonment, and the ways clients return after trouble. Link each important problem to its consequence for the client
and the supporting observation. For an unverified explanation, name one check that could change the design.

## 3. Propose the target journey

Draft a coherent sequence from trigger to completion. For each material step show what the client does and sees,
the channel, and what enables the next step. At a handoff, say which information or status follows the client and how
they know what happens next. For a material delay, error or interruption, show the route to resume, switch channels,
get help or close the case. Use arrows or a short branch table when that makes the transition easier to follow.

| Шаг целевого пути | Что клиент делает и видит | Канал и переход | Изменение и основание |
|---|---|---|---|
| … | … | … | … |

Carry effective parts into the target journey. Consider removing repetition, combining steps, changing their order or
making a commitment visible. Tie each significant change to an observed issue or an explicit hypothesis. Label the
target sequence as a proposal. When two plausible structures have a material trade-off, compare them on customer
effort, ability to finish, feasibility and risk, then recommend one to test first.

## 4. Work through service dependencies

Use `journey.md` §3 for a focused Service Blueprint when a change depends on a handoff, an internal process or
multiple channels. At the affected steps show the visible interaction, the backstage action or system that enables it,
the person or team who should own the transition, and what needs agreement or verification. Mark unknown ownership
with [?] and suggest the role to ask. Check whether a change shifts effort to a later step, another channel or staff.

## 5. Test and plan the transition

Recommend a first set of changes that can be tried together. Give an end-to-end test task or a task spanning the
critical transition, matched to the risk. Use a prototype or walkthrough the team can run with relevant users. Give
them a realistic goal in neutral wording and observe whether they complete it, understand the next step and can
recover from a relevant failure. Name the riskiest operational dependency to confirm with its owner.

For a pilot, name a client outcome such as completion or time to result, and a side effect to watch if relevant, such
as repeat calls or lost cases. Define what counts, for which group and over what period. Use comparable baseline data
when available, or say how to collect it. State what would lead the team to proceed or revise the design. Order later
changes by what the first test can establish and the dependencies the team must resolve.

## Worked example

*Illustration.* In a sample interview, a client booked a repair online and had to explain the fault again by phone
[из материала]. The actual handoff between booking and the workshop is [?]. A proposed path starts when the client
notices the fault. They book online and get a case number, receive a reminder with a rescheduling link, drop off the
device with the fault description already attached, and pick up the working device after a notification. Check that
the workshop can access the booking notes. Prototype rescheduling and drop-off together, and observe whether a
client can keep their booking and give the description once.

## Sources

These sources inform the methods. The workflow and example above are practical adaptations for this skill.

- Current and target maps, and starting with research or explicitly marked assumptions. [Nielsen Norman Group, Approaches to Journey Mapping](https://www.nngroup.com/articles/journey-mapping-approaches/)
- Comparing the current journey with the target to identify the work needed. [State Government of Victoria, Future-state journey map](https://www.vic.gov.au/future-state-journey-map)
- Scoping the whole problem and finding gaps between channels. [GOV.UK Service Manual, Map and understand a user's whole problem](https://www.gov.uk/service-manual/design/map-a-users-whole-problem)
- Linking client touchpoints to frontstage and backstage work. [Nielsen Norman Group, Service Blueprints](https://www.nngroup.com/articles/service-blueprints-definition/)
- Neutral test tasks and measuring completion and time across a journey. [GOV.UK, Using moderated usability testing](https://www.gov.uk/service-manual/user-research/using-moderated-usability-testing) and [GOV.UK, Measuring the success of your service](https://www.gov.uk/service-manual/measuring-success/measuring-the-success-of-your-service)
