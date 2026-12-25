# The Digital Amanuensis
### Human–AI collaboration in practice

![Manuscript activity across 15 threads and 44 active days. July peaked at 2,347 messages, followed by August with 914.](assets/rhythm-v1.png)

![Separate Codex profile across all projects. Rounded figures include 1B lifetime tokens, 78.3M peak tokens with an unspecified interval, a longest task of 2h 5m and a 14-day streak.](assets/profile-card-v1.png)

[Read the one-page case study](assets/brief-v1.pdf) · [Explore the dashboard](#explore-the-dashboard) · [Review the evidence](#what-the-checks-established)

An earlier passage had slipped back into a compiled chapter. I spotted it, identified the replacement and asked for a check before approving delivery. The assistant reported the correction. Whether the stored copy contained it remains an open question.

That last distinction matters. **Approving a revision and verifying the saved file are two different jobs.**

## An old profession, a new technology

An amanuensis helped a writer take down or copy text. A language model can also propose edits, which raises a practical question. Who decides which words survive?

I worked on one manuscript through ordinary chat, using a word processor for drafts and cloud storage for delivery. I set the scope, tested suggestions against the manuscript and decided what to keep. The assistant proposed alternatives, revised passages and helped assemble sections. No programming was required to direct the editorial work.

## The editorial pull request

This analogy describes how I wanted a revision to move through review. The records establish individual decisions, with gaps in the delivery trail.

```mermaid
flowchart TD
    A[Author defines the task] --> B[Assistant proposes a revision]
    B --> C[Author reviews the change]
    C --> D{Approved?}
    D -->|No| E[Author requests changes]
    E --> B
    D -->|Yes| F[Integrate the approved text]
    F --> G[Check the assembled document]
    G --> H[Deliver the approved version]
    H --> I[Verify the stored copy]
```

| Software engineering | Editorial collaboration |
|---|---|
| Issue | Editorial task |
| Working branch | Working draft |
| Pull request | Proposed revision |
| Code review | Author’s review |
| Requested changes | Editorial corrections |
| Approval | Author’s decision |
| Merge | Integration into the manuscript |
| Release | Delivery of the approved version |

## Three decisions in practice

| Situation | My decision | What followed |
|---|---|---|
| A proposed walk doubled back. | I asked for the address to be checked. | I used the revised route to plan a scene. The location still needs independent verification. |
| A rewrite lost its pace. | I narrowed the review from a chapter to excerpts and asked for detail to be restored. | The next revision had a more precise brief. |
| An older passage resurfaced. | I specified the replacement and approved delivery after a reported check. | The saved version still needs verification. |

## Explore the dashboard

Open the [standalone HTML](dashboard/index.html), choose **Download raw file** and open the saved file in a browser. It runs offline. Select **Text tokens** and compare July with August, then switch to **Messages** or inspect a day on the calendar.

| Selected conversations | Active days | Messages | Visible text tokens |
|---:|---:|---:|---:|
| 15 | 44 | 3,495 | 2,032,483 |

July and August each had **19 active days**. July contained 1,455,375 tokens against 465,334 in August, a 3.13-fold difference. The calendar alone hides that contrast.

**Beyond this manuscript** · My Codex profile displayed **1B lifetime tokens** across all projects through the week of 6 December 2026. This rounded figure comes from profile screenshots and has a different scope from the manuscript counts. The two totals cannot be added.

## What the checks established

- **Editorial direction.** Two AI reviewers assessed 80 sampled messages. Both classified 47 as delegating a task. In 41 of those 47, both also identified a specific choice, constraint or correction from me. This describes the sample only.
- **Assembly.** Joining 11 section files in order reproduced 3,180 of 3,180 nonempty body paragraphs in an assembled draft. Each section appeared once. This text check did not test formatting or the delivered file.

These results come from the 13 December 2026 retrospective review. The public dashboard contains daily aggregates. The source conversations, manuscript and reviewer records remain private.

**Counting method** · 4 May–11 November 2026, UTC. The selection contains 1,418 writer and 2,077 assistant messages. May and November are partial months. October has no retained messages. Each visible message was counted once with o200k_base, including repeated passages each time they appeared. Text volume cannot measure authorship, working hours or billing.

## Reuse

© 2026 Oleksandra Ponomarenko, ARIG Lab. [Terms by material](LICENSE) · [Text and visual works — CC BY-NC 4.0](LICENSES/CC-BY-NC-4.0.txt) · [Dashboard implementation — PolyForm Noncommercial 1.0.0](LICENSES/PolyForm-Noncommercial-1.0.0.txt).

Please refrain from using these materials for model training. This voluntary request does not change either licence.
