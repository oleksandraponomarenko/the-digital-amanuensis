# The Digital Amanuensis

### Working with an AI assistant on a novel

An old passage slipped back into a chapter I had already revised. I recognised it, specified the replacement and asked for a check. The assistant reported the correction. **How could I tell which version a reader would open?**

My name is Oleksandra Ponomarenko. I’m writing a novel with several interwoven plot lines. I used **Work mode** to direct an AI assistant in ordinary conversation, without writing code. I set the research questions, chose what belonged in the story and approved each change I wanted to keep.

The latest assembled draft I counted runs to 11 chapters, **59,157 words** and **381,178 characters including spaces**.

**[Open the interactive dashboard](https://oleksandraponomarenko.github.io/the-digital-amanuensis/dashboard/)** · [One-page brief](assets/brief-v2.pdf) · [Four editorial cases](docs/cases-v2.md) · [Try the workflow](docs/workflow-v2.md) · [Evidence](docs/evidence-v2.md)

For offline use, open the [standalone HTML file](dashboard/index.html), select **Download raw file** and open the saved file in your browser.

## From dictation to revision

In [Romans 16:22](https://www.biblegateway.com/passage/?search=Romans+16%3A22&version=NRSVUE), Tertius pauses to greet the readers in his own voice. Paul’s letter preserves the name of the person who wrote it down.

[Marcus Tullius Tiro](https://academic.oup.com/edited-volume/61673/chapter-abstract/548204228), Cicero’s secretary and literary adviser, is associated with a system of shorthand known as Tironian notes. After Cicero’s death, Tiro published some of his speeches and letters. His work spanned the distance between capturing words and preparing them for readers.

A language model can supply a fresh sentence while looking for an old one. So I separate two requests in my editorial practice. **Show me what the draft says. Then, separately, suggest a change.**

![15 threads over 44 active days. Of 3,495 messages, 1,418 were mine and 2,077 came from the assistant. July peaked at 2,347 messages.](assets/rhythm-v1.png)

July and August each had 19 active days. July contained **3.13 times** as many text tokens. The figures count conversation, including repeated drafts. They tell us how much text passed through the chat. They cannot tell us who wrote the book.

## Where did I first describe her grey eyes?

I needed to find the chapter where I first described the heroine’s grey eyes. A plausible answer from memory would have been little use. I wanted the passage so I could read it in context.

That is one job for a digital *amanuensis*, a secretary who helps a writer work with text. Here are four places where I drew the line between assistance and editorial judgement.

| Question | What I asked the assistant to do | What I decided |
|---|---|---|
| [Continuity](docs/cases-v2.md#continuity) | Locate a character detail across chapters. | Which description belongs to the story. |
| [Research](docs/cases-v2.md#research) | Revisit an address after a proposed walk doubled back. | How to stage the scene. |
| [Editing](docs/cases-v2.md#editing) | Rework an excerpt and restore lost detail. | How much of the chapter to open for revision and which rhythm to keep. |
| [Version control](docs/cases-v2.md#version-control) | Replace the older passage and check the assembled text. | Which wording to approve for delivery. |

## The editorial pull request

I borrow a distinction from software review. A proposal can be accepted while the wrong version still sits in the delivery folder. This diagram shows the procedure I recommend, including the final check that the case records leave open.

```mermaid
flowchart TD
    A[Author defines the task] --> B[Assistant proposes a revision]
    B --> C[Author reviews it in context]
    C --> D{Approved?}
    D -->|No| E[Author requests changes]
    E --> B
    D -->|Yes| F[Integrate approved wording]
    F --> G{Assembly matches approval?}
    G -->|No| H[Locate discrepancy and correct assembly]
    H --> F
    G -->|Yes| I[Deliver the approved version]
    I --> J{Stored copy matches?}
    J -->|Yes| K[Verified delivery]
    J -->|No| L[Report mismatch to author]
    L --> C
    J -->|No access| M[Record delivery as unverified]
    M -->|Access restored| J
    classDef decision fill:#f4c36d,stroke:#935b14,color:#103b42
    classDef verified fill:#177973,stroke:#103b42,color:#ffffff
    class D,G,J decision
    class K verified
```

| Software review | Editorial practice |
|---|---|
| Issue and working branch | A defined question and a working draft |
| Pull request | Proposed wording alongside the source |
| Review and requested changes | The author accepts, rejects or requests revision |
| Merge | Insert the approved passage into the manuscript |
| Release and verification | Deliver the file, reopen it and compare the stored text |

## What the review could establish

**41 of 47** · Two AI reviewers assessed 80 sampled messages. Both identified 47 as delegating a task. In 41 of those, both also found a choice, constraint or correction from me.

**3,180 of 3,180** · Joining 11 sections in order reproduced every nonempty body paragraph in Draft 5. That comparison answered a question about assembly. To answer the opening question, I would also need to reopen the delivered copy and compare the passage there.

[See the evidence and its limits](docs/evidence-v2.md) · [Adapt the review to a thesis, technical manual or report](docs/workflow-v2.md)

## Beyond the manuscript

![All-project Codex profile, week of 6 December 2026. Rounded totals include 1B lifetime tokens, 78.3M peak tokens with unspecified interval, longest task 2h 5m and 14-day streak.](assets/profile-card-v1.png)

These profile figures cover all projects. They have a different scope and counting method from the manuscript sample.

## Reuse

© 2026 Oleksandra Ponomarenko, ARIG Lab. [Terms by material](LICENSE) · [Text and visual works — CC BY-NC 4.0](LICENSES/CC-BY-NC-4.0.txt) · [Dashboard implementation — PolyForm Noncommercial 1.0.0](LICENSES/PolyForm-Noncommercial-1.0.0.txt).

Please refrain from using these materials for model training. This voluntary request does not change either licence.
