# Agent skills

Skills for AI agents and chatbots, earned the hard way.

Memory inside one agent is state: private, tied to that system, gone when you switch.
This repo externalises the pattern instead — the thinking itself, in plain text,
so any agent pointed here reasons the same way on first contact.
A note describes; a protocol intervenes.

## The bar

Whatever I learn either becomes a skill here, or it was entertainment.
No third pile.

A skill earns its place only when:

- It changed a real decision, or survived a concrete scene where it had to work.
- It stands alone for someone who never read the source. No source baggage, no jargon.
- It says when to trigger and when not to.
- Plain language first. If a line needs the original article to make sense, it does not ship.

Writing a skill proves nothing. Before drafting it, write down the decision it changed or the scene it survived. Keep private details out of the repo.

**Skill evaluation.** Before claiming a skill adds value, run the same realistic tasks with and without it more than once. Inspect both arms equally. Drop or tighten checks the baseline always passes. Report the quality difference alongside time and token cost. A high score without a baseline is not evidence of lift.

**Deletion test.** What did the last real use make you do, stop doing, or check that you would otherwise have missed? If you cannot say, put the skill on probation. If the next genuine use changes nothing either, merge or delete it.

## Which skill first?

Start with what blocks the next move. Run one skill at a time. Switch only when another skill would change what you do next. Carry the answer back without stacking output blocks.

| What's in the way? | Start here | When to switch |
| --- | --- | --- |
| Damage keeps mounting while you deliberate | [injection-xray-surgery](injection-xray-surgery/SKILL.md) | Once the burden falls, tackle the remaining obstacle. |
| A rule, queue or missing approval | [route-around-wall](route-around-wall/SKILL.md) | If somebody with discretion disagrees, try unstick-people. |
| A defensive reaction or recurring disagreement | [unstick-people](unstick-people/SKILL.md) | If the objection exposes a doubtful assumption about use, try rep-before-polish. |
| You're improving something before you know who will use it | [rep-before-polish](rep-before-polish/SKILL.md) | If you need to choose how to run today's test, use criteria-before-browse. |
| The shortlist keeps growing or a settled choice keeps reopening | [criteria-before-browse](criteria-before-browse/SKILL.md) | If one fact would change the pick, use prove-the-claim. |
| You can explain the words but can't predict what breaks | [bones-before-names](bones-before-names/SKILL.md) | When you can predict a fresh case, attempt the task. |
| Your evidence could be right and your conclusion still wrong | [prove-the-claim](prove-the-claim/SKILL.md) | Once you've checked or narrowed the claim, return to the decision. |

## After commitment: delegate a reviewable unit

When the decision is made and work is assigned to another agent, write “Done means…” before the prompt. Give context, deliverable, testable constraints and the check that will establish success. Size the unit around what a human can review in about ten minutes, not what an agent can produce. If practical, define the validator first; for parallel agents, share conventions rather than one another's drafts. Use executable checks for facts and independent review for judgment.

## How to use

Each skill is a directory containing a `SKILL.md` file. Copy the directory into your agent's skills folder, or paste the body of `SKILL.md` into a plain chatbot, followed by what you want it to do.

## License

MIT
