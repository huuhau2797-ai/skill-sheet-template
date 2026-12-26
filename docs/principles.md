# Skill Sheet Template

A blank skeleton for writing an AI skill sheet from real lessons, with guidance per section. Copy it, fill it, then run the review checklist before the sheet goes live.

```markdown
# <Skill Name>

## Use when
<The task shapes that trigger this skill. Concrete signals, not vibes:
what the user says, what the artifact looks like, what stage the work is at.>

## Do not use for
<Neighboring work this skill must not substitute for, naming the skill
that owns it. Boundaries prevent more routing errors than triggers do.>

## Private checkpoint
<The one check specific to this skill, run even when nothing looks wrong.
Example: for Communication — can the user call, stop, skip and bound
the assistant's actions easily?>

## Principles
1. **<Decision rule, stated as an action.>**
   <Why it exists: the failure it prevents, in one or two sentences.
   A principle that never changes a decision gets cut.>
2. ...

## Open questions
<What is not yet decided, each with the condition that would decide it.
An open question without a deciding condition is a wish.>
```

## Filling guidance

- **Start from failures, not theory.** Each principle traces to a lesson record: what went wrong, what it cost, what check would have caught it. Principles without a failure behind them are usually advice, and advice does not survive contact with a busy turn.
- **Compare outside before finalizing.** Literature, practice and open-source projects each see failure modes your own history has not produced yet. Keep what survives; record what you rejected and why.
- **Write decision rules.** "Be careful with numbers" changes nothing. "Recompute load-bearing numbers by a second path before handover" changes a step.
- **Two editions.** A condensed edition loaded during work, and the full sheet opened when the task is hard, stakes are high, sources conflict, or the condensed edition cannot decide. Full sheet wins on disagreement; editing one means editing the other in the same round.
- **Test the triggers.** Take recent real tasks and check: would this sheet have been selected for the ones it should own, and not selected for the rest? Trigger errors found on paper are free; found in production they cost a task.
- **Keep the count honest.** A sheet with 25 principles where 5 fire is a 5-principle sheet carrying 20 lines of noise. Cut or merge until every principle earns its loading cost.
