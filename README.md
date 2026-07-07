# Content System Map Skill

A lightweight open Skill for turning scattered creator ideas into a visible
content system: mainline, columns, publishing rhythm, review loop, and next
actions.

中文一句话：把零散灵感、历史内容和账号目标，整理成内容主线、栏目、发布节奏和复盘循环。

## Search Keywords

English keywords:

`content system`, `creator content system`, `content pillars`,
`social media content strategy`, `Xiaohongshu content system`,
`RedNote content strategy`, `creator workflow`, `content planning skill`,
`content calendar`, `content review loop`, `AI skill for creators`.

中文关键词：

`内容系统`, `小红书内容系统`, `内容主线`, `栏目规划`, `创作者内容规划`,
`小红书选题`, `账号内容结构`, `内容复盘`, `内容发布节奏`, `创作者工具`,
`AI 工作流`, `公开 Skill`.

## Why This Exists

Many creators do not mainly lack inspiration. They lack a system that keeps
ideas, topics, columns, publishing rhythm, and review connected.

Common symptoms:

- many ideas, but no clear content mainline
- posts that make sense one by one, but not as an account
- too many columns started, too few kept
- publishing rhythm that depends on mood
- review notes that never change the next content decision

This Skill helps an Agent turn that mess into a practical content map.

## What It Can Do

- identify the current content mainline
- separate one core mainline from 2-4 supporting lines
- turn scattered ideas into content columns
- mark long-term columns, short tests, and paused ideas
- organize existing posts into reusable content assets
- suggest a weekly or monthly publishing rhythm
- define simple 24h / 48h / 7d / monthly review points
- choose the next 3 smallest actions

## Who It Is For

This Skill is useful for:

- Xiaohongshu / RedNote creators who feel their content is scattered
- newsletter writers turning many notes into repeatable columns
- indie builders doing Build in Public
- educators and consultants organizing expertise into public content
- small teams that want a content operating map without heavy software

## Best Inputs

You can provide any of these:

- account positioning or the direction you want to build
- 10-30 existing post titles or short summaries
- current content problems
- target audience
- examples of content types already used: experience, tutorial, case, opinion,
  daily note, product update, interview, or review
- target platform
- publishing frequency
- topics you want to keep, pause, or test

If the input is incomplete, the Skill can still produce a first-pass map and
mark assumptions clearly.

## Output Contract

Default output:

1. Current content system diagnosis
2. Audience and promise check
3. Content mainline map
4. Column plan
5. Existing content asset table
6. Publishing rhythm
7. Review loop
8. Next 3 smallest actions
9. Boundaries and non-goals

## Example Prompts

```text
Use $content-system-map to organize these 20 post ideas into a content system:
[paste ideas]
```

```text
帮我把这些小红书标题整理成内容主线、栏目和下周发布节奏。
```

```text
我的账号方向是面向自由职业者的 AI 工作流。这里有 15 条历史内容，帮我判断内容系统是不是清楚。
```

```text
I have scattered newsletter notes. Use $content-system-map to turn them into a mainline, columns, rhythm, and review loop.
```

## Example Output Shape

```markdown
## 1. Current Diagnosis

## 2. Audience And Promise

## 3. Content Mainline Map
| Layer | Role | What It Covers | Keep / Test / Pause |
| --- | --- | --- | --- |

## 4. Column Plan
| Column | Reader Problem | Input Needed | Frequency | Status |
| --- | --- | --- | --- | --- |

## 5. Existing Content Assets
| Existing Asset | Can Become | Priority | Notes |
| --- | --- | --- | --- |

## 6. Publishing Rhythm

## 7. Review Loop

## 8. Next 3 Smallest Actions

## 9. Boundaries
```

## Open-Source Boundary

This open version includes:

- content mainline mapping
- column planning
- content asset organization
- publishing rhythm suggestions
- review-loop prompts
- examples and reusable rules

This open version does not include:

- private account analytics connectors
- automatic publishing
- traffic or growth guarantees
- viral-content guarantees
- private creator operations notes
- full long-term consulting

## Repository Map

- `SKILL.md`: Agent entrypoint and workflow rules
- `agents/openai.yaml`: Agent display metadata
- `references/content-mainline-rules.md`: rules for mainline and column judgment
- `references/review-loop-rules.md`: review rhythm and decision rules
- `examples/sample-content-system-map.md`: sample output

## Recommended GitHub Description

> Open Skill for turning scattered creator ideas into a content mainline, column plan, publishing rhythm, and review loop.

## Suggested GitHub Topics

`content-system`, `content-strategy`, `creator-tools`, `content-workflow`,
`xiaohongshu`, `rednote`, `content-planning`, `ai-skill`,
`build-in-public`, `open-source`

## License

MIT
