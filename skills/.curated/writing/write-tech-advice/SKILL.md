---
name: write-tech-advice
description: Turn the user's technical judgement into a short document for a non-technical reader such as a client, a decision-maker or sales. Use when the user wants to explain, advise on, justify or make the business case for what is technically needed.
---

# Write tech advice

A **brief** is a short Markdown document that carries the user's technical judgement to a reader who cannot see the code. The judgement is the user's; you supply the questions, the research and the typing.

The ideas behind every rule here come from the sources in [`references/REFERENCES.md`](references/REFERENCES.md). Read it when a rule's reasoning is unclear, when the user asks where a rule comes from, or when the user wants to add a source.

## Steps

### 1. Name the reader

Ask who will read the brief and what they have to decide. Default: a non-technical decision-maker at the client. Done when you can state the reader and their decision in one sentence.

### 2. Interview

Read everything the user supplied (notes, tickets, mails, quote text) before asking anything, so no question asks for what is already on the table.

Then interview the user one question at a time, each with your recommended answer. Cover:

- the problem, as the reader experiences it
- what the user thinks is needed, and why
- what was considered and rejected
- what happens when nothing is done
- **scale and cost**: how often the problem occurs, how much time it takes now, what the solution costs
- the **stance**: one advice, or options side by side for the reader to choose from

Ask for numbers as a choice between ranges (for example: under 2, 2 to 8, over 8 hours a week), since a range is easy to pick and a blank field is easy to skip. A rough estimate goes into the brief marked as an estimate.

When an answer does not fit its question, say what you understood and ask the question again. A question the user skips becomes an open point in the brief.

Done when you can state the user's position and its reasoning back to them and they agree.

### 3. Research where it strengthens the brief

The interview and supplied material are the starting point. Go further yourself when a claim in the brief would land harder with evidence: figures, common practice, a fact about the client's situation the user pointed you to.

Open and read a page before you cite it. A search snippet shows that a page exists, not what it says. Every finding carries its source, so the user can check it before it reaches a client.

Research supports the user's position. Two kinds of finding go back to the user as a question before they enter the brief:

- a finding that contradicts the user's position
- a new argument the user did not make

When the user cannot be asked, keep such a finding out of the advice and list it at handover.

### 4. Filter

Apply one test to every candidate point: **what is the penalty for being wrong?** Decisions that are costly to reverse belong in the brief. Details that are cheap to change later stay out, because each one spends the reader's attention.

### 5. Write the draft

Write in the language of the conversation, as a Markdown file named after the subject of the brief.

The **core** is three parts and is always present:

1. **Problem** - in the reader's terms
2. **Advice** - what is needed (or the options, when that is the stance)
3. **Why** - the reasoning, shown, so the reader can still follow it when circumstances change

Everything beyond the core is free form: add a section only when this case needs it or the user asks. Common ones: alternatives considered, the risk of doing nothing, costs and planning, open points.

Rules for the prose:

- **Outcome first.** State every goal as an effect for the reader's business or users. Technology appears only as the means.
- **Translate invisible quality.** When the advice concerns internal quality (architecture, refactoring, infrastructure), express it as speed, cost and risk over time, and reach for a concrete everyday analogy when the mechanism is hard to see.
- **Plain words.** A technical term gets a short explanation where it first appears.
- **Only the user's positions.** Every opinion and argument in the brief traces to something the user said or confirmed. Gaps become questions to the user.
- **Businesslike and direct.** Short sentences, concrete claims, the user's own phrasing where it is good.

### 6. Check, then hand over

Reread the draft as the reader named in step 1. It is done when:

- the opening paragraph alone tells them the problem and the advice
- every goal reads as an effect for them
- every term they would not know is explained
- every sourced claim can be found in the text you actually read from that source
- every argument traces to the user
- nothing in it fails the penalty test

Hand the file to the user for editing, with a short list of what they should verify: claims you could not find word for word in a source, estimates, and research findings the user has not confirmed yet.
