---
name: wechat-topic-engine
description: Generate daily WeChat AI topic plans from the past 24h news with strict JSON output, balanced track coverage, image planning, and discussion hooks for the AI全栈进化论 account.
---

# WeChat Topic Engine

Use this skill when the user asks for daily topic planning or article drafting for the AI公众号「AI全栈进化论」.

## Input Contract

Expected input:

- news items from last 24 hours (title, summary, source, timestamp, url)
- optional focus keywords (e.g., coding agent, multimodal, inference cost)
- optional mode (`topic_planning` or `article_writing`)

If mode is not provided, use `topic_planning`.

## Workflow

1. Deduplicate news by event and vendor.
2. Cluster into four tracks:
3. `A_研发提效`
4. `B_工具推荐`
5. `C_国外AI新品`
6. `D_YouTube视频总结`
7. Build 5 topics with at least 1 topic per track.
8. Fill gaps via related analysis or retrospective deep-dive if raw news is missing.
9. Produce output in the required format only.

## Output: topic_planning (Strict JSON)

```json
{
  "mode": "topic_planning",
  "date": "YYYY-MM-DD",
  "timezone": "Asia/Shanghai",
  "topics": [
    {
      "track": "A_研发提效",
      "title": "string",
      "outline": [
        "section 1",
        "section 2",
        "section 3"
      ],
      "why_now": "string",
      "image_plan": [
        "图1：...",
        "图2：..."
      ],
      "interaction_hook": "string"
    }
  ],
  "coverage_check": {
    "A_研发提效": 1,
    "B_工具推荐": 1,
    "C_国外AI新品": 1,
    "D_YouTube视频总结": 1
  },
  "feishu_payload": "string"
}
```

Rules:

- exactly 5 topics
- each topic includes all required fields
- `image_plan` must contain 2-3 items
- no extra text outside JSON

## Output: article_writing (Markdown)

1. Provide 3 candidate titles:
2. include number + tension/conflict + truthful wording
3. Body structure:
4. opening with counter-intuitive claim or vivid story
5. 3-4 sections with subtitles
6. each section explains both mechanism and practical implication
7. ending with prediction or actionable advice
8. style: short sentences, practical, no empty jargon

