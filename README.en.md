# Domain Storytelling for Agentic Workflows

**English** | [繁體中文](README.md)

> Make the work explicit before deciding whether to give it to an AI agent.

Many workflows are not undocumented because they do not exist. They are undocumented because they are hidden in your head.

We may know how to do the work without being able to explain:

- Where does the information come from, and who receives it next?
- How is the information changed at each step?
- How does the recipient decide whether it is usable?
- What does the person doing the work rely on when making a decision?
- Would someone else make the same decision?
- Which exceptions are known only by people who have encountered them?

Until this tacit knowledge becomes explicit, it is difficult to tell which parts should become deterministic workflows, where an AI agent might help, and which decisions must remain with people.

This Claude Code skill conducts a one-question-at-a-time interview about a real case. It turns the workflow, decision criteria, and exceptions uncovered during that interview into a Domain Story that people can review together.

> [!NOTE]
> The current release conducts interviews and generates Domain Stories in Traditional Chinese (`zh-TW`). This English README is provided for international readers, but an English version of the skill is not yet available.

## Why does this skill exist?

This project was inspired by Thariq Shihipar's *A Field Guide to Fable: Finding Your Unknowns*.

> The prompts, skills, and context we give an AI agent are only a map. The real environment, constraints, and exceptions are the territory. The gap between the two is made of unknowns the agent must otherwise guess about while doing the work.

In practice, the hardest knowledge to uncover is often not what people know they do not know. It is what experienced workers find so obvious that they have never written it down:

- "I can tell immediately when this information is wrong."
- "When this happens, I usually confirm it with someone first."
- "That is the official procedure, but it is not how the work actually moves."
- "The field is not marked as required, but the next person will always reject it when it is empty."

I used to have trouble seeing how agents could fit into my existing workflows because I was already so accustomed to doing those tasks myself. After going through this process, however, I discovered that many of those repetitive tasks could in fact be delegated to an agent.

This project adapts Domain Storytelling into an AI-moderated interview. It first makes the current process, decisions, and exceptions visible. Only then does it make sense to discuss automation.

## What does the skill do?

The agent acts as the interview moderator and guides the narrator through six stages:

1. **Set the scope:** Identify the workflow, its observable start and end, and one real case.
2. **Walk through it:** Tell the story from beginning to end without stopping to investigate every detail.
3. **Replay and confirm:** Read the complete story back so the narrator can correct gaps and mistakes.
4. **Examine each step:** Ask how information changes, how it is validated, what decisions are made, and what exceptions have occurred.
5. **Collect the findings:** Record exception stories, improvement ideas, and unanswered questions.
6. **Write the story:** Produce a Markdown document and a Mermaid role-handoff diagram.

The interview follows several deliberate rules:

- Ask only one question at a time.
- Record how the work actually happens, not how policy says it should happen.
- Tell one real case per story.
- Preserve the narrator's own vocabulary.
- Complete the main path before investigating every step.
- Keep exceptions out of the main story and turn them into separate stories to investigate later.

## A short example

A user might initially describe conference speaker invitations like this:

> We find a suitable speaker, send an invitation, confirm the topic and time, and add the session to the schedule.

The interview might reveal that "suitable" depends on audience level, practical experience, and overlap with other sessions. An expression of interest is not an acceptance until the speaker explicitly confirms participation and an available time. If two topics overlap, the curator still decides which speaker should revise their proposal.

One vague description has now become three kinds of information: rules that can be checked deterministically, decisions that still require human judgment, and exceptions that need their own interviews. These are the materials needed for a meaningful automation discussion.

## Output

After the interview, the skill creates:

```text
domain-stories/<workflow-name>.md
```

The document contains:

- An observable start and end
- The real case on which the story is based
- Actors and work objects
- Steps in chronological order
- How each work object changes
- The recipient's actual validation criteria
- Decisions and the information used to make them
- A role-handoff diagram rendered with Mermaid
- A list of exception stories
- Improvement ideas deliberately deferred during the interview
- Open questions

Each step is written using this basic structure:

```text
actor — activity — work object — recipient
```

For example:

```text
3. The curator sends the speaker invitation to the speaker
```

The role-handoff diagram shows who gives what to whom. Its step numbers correspond to the written story:

```mermaid
sequenceDiagram
    participant Curator
    participant Speaker
    participant ProgramTeam as Program team
    participant WebEditor as Web editor

    Curator->>Speaker: 1. Send speaker invitation
    Speaker-->>Curator: 2. Confirm participation and available times
    Curator->>ProgramTeam: 3. Submit draft schedule
    ProgramTeam->>WebEditor: 4. Submit approved schedule
```

## How does this help you think about automation?

The skill does not decide whether a step should use an AI agent. It gathers the evidence needed to make that decision.

| What the interview uncovers | Possible direction |
| --- | --- |
| Different people would make the same decision | Prefer deterministic rules, software, or a conventional automated workflow |
| The input is unstructured, but the required fields are clear | Consider AI-assisted extraction followed by deterministic validation |
| The decision depends heavily on personal experience or context | Keep a person responsible, or investigate the decision criteria further |
| The recipient cannot explain how they validate the work | Clarify the acceptance criteria before automating |
| There are many exceptions with different responses | Interview the important exceptions separately |
| The action involves money, personal data, or irreversible consequences | Perform additional risk assessment and require human approval |

The goal is not to use an AI agent wherever possible. The goal is to choose an appropriate mechanism for each part of the work.

Some steps need an AI agent. Some need ordinary software. Some need a better source of data. Some should remain human responsibilities.

## When this skill is useful

- You know how to do a job but cannot turn it into a complete standard operating procedure.
- Important work depends on a small number of experienced colleagues.
- The process contains phrases such as "it depends," "use your judgment," or "usually."
- Different departments interpret the same information differently.
- You want to introduce AI agents but do not know where to begin.
- You want to identify exceptions, risks, and human decisions before designing automation.
- The written procedure may differ from what people actually do.

## When it is not the right tool

- You only want to design a future process and do not care how the current one works.
- Nobody can describe a real case.
- You only need to draw an already well-defined workflow.
- You expect one interview to cover every possible branch and exception.
- You need a formal legal, security, privacy, or automation-feasibility review.

Domain Storytelling can reveal uncertainties. It does not replace domain experts, legal research, or risk assessment.

## Usage

In Claude Code, run:

```text
/domain-storytelling
```

Then name a workflow you want to understand:

```text
我想盤點從邀請研討會講者，到正式發布議程的實際流程。
```

You do not need to prepare a complete procedure. Choose one recent, real case and describe what actually happened.

When you start describing policy or an ideal process, the moderator will bring you back to the case:

```text
那上次那一件，實際上是怎麼處理的？
```

The two prompts above are intentionally shown in Traditional Chinese because that is the language supported by the current skill.

## Repository contents

```text
.
├── SKILL.md
├── STORY-FORMAT.md
├── evals/
│   ├── README.md
│   └── domain-storytelling/
│       └── rubrics/
│           └── interview.csv
├── README.md
└── README.en.md
```

- [`SKILL.md`](SKILL.md): Interview procedure and behavioral rules
- [`STORY-FORMAT.md`](STORY-FORMAT.md): Output format for a completed Domain Story
- [`interview.csv`](evals/domain-storytelling/rubrics/interview.csv): Evaluation criteria for the interview and its output
- [`evals/README.md`](evals/README.md): Instructions for evaluating interview quality

## Why include evals?

Because this skill was tuned around my own work.

The interview pacing, the order of the follow-up questions, the points where the moderator stops to confirm — all of it comes from real cases I ran myself. Those choices work for me, which is no guarantee they will work for you. Your work, the way you talk about it, and the time you can spare for an interview are all different from mine.

So this repository ships a rubric ([`evals/`](evals/)) alongside the skill. Its purpose is not to assign the skill a score. It is a ruler: after each interview you can go back and check where you failed to dig deep enough and where you asked more than you needed, and then change the skill into your own version.

## Making it your own version

After each interview, hand the full transcript and the resulting story file to the agent and ask it to score them against the rubric:

```text
Using evals/domain-storytelling/rubrics/interview.csv, evaluate the
transcript of the interview we just ran and the story file it produced.
Go criterion by criterion: which ones failed, and which specific
instruction in SKILL.md should change as a result.
```

Then decide which side to change:

- **It failed, and you agree it should have been done** → edit [`SKILL.md`](SKILL.md) to make that instruction more specific and harder to sidestep.
- **It failed, but the criterion does not matter in your work** → edit [`interview.csv`](evals/domain-storytelling/rubrics/interview.csv) to loosen it, or delete it outright.
- **The same criterion fails three sessions in a row** → the problem is usually not your interviewing; the corresponding instruction in `SKILL.md` is too weak.

Changing the rubric is not cheating, as long as you change it based on interviews you actually ran rather than to make the numbers look better.

After a few rounds, this skill stops being my version and becomes yours. That is what it is supposed to be.

## Evaluation

This skill values the quality of the interview itself, not only whether the final document looks polished.

The current rubric has four groups:

- **Moderator behavior:** One question at a time, faithful replay, and separation of current reality from proposed improvements
- **Depth of tacit knowledge:** Concrete transformations, validation criteria, decisions, and exceptions
- **Story correctness:** A continuous workflow, one case per story, and faithful use of the narrator's vocabulary
- **Output format:** Required sections, role-handoff diagram, and supporting lists

The most important question is:

> Would another person make the same decision?

If the answer is yes, there may be a stable rule behind the decision. If the answer is no, the difference often points to tacit knowledge that has not yet been made explicit.

The current evaluation package is a rubric for another AI model to apply. It is not yet an executable test suite.

## Current limitations

- Interviews and generated stories currently use Traditional Chinese.
- Each story covers one real case.
- The output uses text and a Mermaid role-handoff diagram rather than the complete official Domain Storytelling pictographic language.
- Interview quality still depends on the narrator's memory, available time, and model behavior.
- The skill has not yet been validated across a large range of professions and domains.
- Identifying a possible automation opportunity does not replace technical, security, privacy, or legal review.

This is an early experimental release. Transcripts from real interviews, failure cases, and evidence-based rubric revisions are more valuable than adding more abstract rules.

## Relationship to Domain Storytelling

This project is inspired by [Domain Storytelling](https://domainstorytelling.org/), developed by Stefan Hofer and Henning Schwentner.

Domain Storytelling uses concrete scenarios, the participants' own language, and step-by-step retelling to help teams build a shared understanding of domain processes.

This project is an experimental adaptation for AI-moderated interviews and agentic workflow exploration. It is not an official implementation and does not replace a complete Domain Storytelling workshop led by an experienced moderator.

Further reading:

- [Domain Storytelling Quick-Start Guide](https://domainstorytelling.org/quick-start-guide)
- [Domain Storytelling official website](https://domainstorytelling.org/)
- *Domain Storytelling: A Collaborative, Visual, and Agile Way to Build Domain-Driven Software*, by Stefan Hofer and Henning Schwentner

## Contributing

Contributions are welcome, especially:

- Interview experience from different professions and personal workflows
- Tacit knowledge the moderator failed to uncover
- Cases where the interview stalled, drifted, or ended too early
- New evaluation criteria
- Criteria that proved too strict or too lenient
- Anonymized Domain Story examples
- Versions for languages other than Traditional Chinese

Do not submit transcripts containing personal data, credentials, internal confidential information, or workplace material you are not authorized to publish.

## Authors

This skill was created by Ying-Chun Lin (highlander@tmail.ilc.edu.tw) in collaboration with Claude Opus 5.
