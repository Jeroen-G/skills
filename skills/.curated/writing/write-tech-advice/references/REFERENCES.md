# References

The sources behind the `write-tech-advice` skill. Each entry: what the source says, in short, and what the skill takes from it.

To add a source, append an entry in the same shape. If it changes how briefs should be written, change the matching rule in `SKILL.md` too; this file explains the rules, `SKILL.md` holds them.

## Entry shape

```
## <Title>
- Source: <author or publication>
- URL: <link>
- Added: <date>

**Summary.** <three to five sentences, own words>

**What the skill takes from it.** <the rule or step it supports>
```

---

## Engineering strategy
- Source: Will Larson, StaffEng
- URL: https://staffeng.com/guides/engineering-strategy/
- Added: 2026-12-18

**Summary.** Strategy and vision are practical, plain documents that grow bottom-up. Write around five design docs, find the decisions that keep recurring, and record the reasoning behind them as a strategy; several strategies projected two to three years ahead become a vision. Good strategy is specific and opinionated and shows its reasoning, so others can adapt it when context shifts. A vision is grounded in the business and its users and fits on one or two pages.

**What the skill takes from it.** The "Why" part of the core: show the reasoning, not only the advice. The preference for specific, opinionated positions. Keeping briefs short.

## Simon Willison on technical blogging
- Source: Write That Blog (interview with Simon Willison)
- URL: https://writethatblog.substack.com/p/simon-willison-on-technical-blogging
- Added: 2026-12-18

**Summary.** Willison lowers the bar to publishing: put it out while still unhappy with it, because readers never see the gap between intent and result. Writing is a way of thinking. He keeps the writing his own and uses language models as a thesaurus, a proofreader and a way to find holes in an argument, since readers notice generated text and it costs credibility.

**What the skill takes from it.** The division of labour: the judgement and positions are the user's, the skill interviews, checks and drafts from the user's own answers. The "only the user's positions" rule. Handing over a draft early for the user to edit.

## Write an effective design doc
- Source: Michael Lynch, Refactoring English
- URL: https://refactoringenglish.com/excerpts/write-an-effective-design-doc/
- Added: 2026-12-18

**Summary.** A design doc earns its place on complex or risky work, because it forces decisions before building starts. Decide what goes in by asking what the penalty is for being wrong: costly-to-reverse choices belong, easily changed details do not. Frame goals by their effect on users or the team. Assume some readers arrive without context, so the first page stands alone and jargon is defined or dropped. Track open issues with their options and next step.

**What the skill takes from it.** The penalty test in the Filter step. Goals as effects. The check that the opening paragraph stands alone. The optional "open points" section.

## Cursing the day Lovable was born
- Source: manager.dev newsletter
- URL: https://www.manager.dev/newsletter/cursing-the-day-lovable-was-born
- Added: 2026-12-18

**Summary.** A hackathon project built with an AI prototyping tool was mostly finished on day one and then stalled, as small changes kept producing bugs. Stakeholders outside engineering could not see why. The author explains it with a house: a bucket under a leak buys time while the damage grows, foundations are cheap at the start and expensive to retrofit, and software, unlike a house, is changed while people live in it.

**What the skill takes from it.** The rule to reach for a concrete everyday analogy when explaining why sound engineering takes the time it takes. A ready example of the gap in understanding the brief has to bridge.

## Software architecture guide
- Source: Martin Fowler
- URL: https://martinfowler.com/architecture/
- Added: 2026-12-18

**Summary.** Architecture is the important part of a system's design, usually whatever is hard to change, and the shared understanding experienced developers have of it. Users and customers cannot see it. Its value is economic: poor internal quality piles up cruft that slows every later change, so investing in internal quality makes delivery faster, and the payoff shows within weeks.

**What the skill takes from it.** The "translate invisible quality" rule: express architecture and internal quality as speed, cost and risk over time, since the reader cannot see the thing itself.

## Software abundance
- Source: Tereza Tizkova
- URL: https://www.terezatizkova.com/writing/software-abundance
- Added: 2026-12-18

**Summary.** When AI makes software cheap to build, software itself turns into a commodity and everyone feels able to judge it. Value moves from the product to the outcome, and from tools to judgement and proven expertise. For agencies and their clients this means selling and buying results; technical competence alone is the weakest position.

**What the skill takes from it.** The "outcome first" rule. The reason the brief exists at all: the client pays for judgement, so the brief has to make that judgement visible.
