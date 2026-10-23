# AI Roundtable

A private multi-model AI discussion interface where several LLMs reason over the same question together.

![AI Roundtable preview](assets/ai-roundtable-preview.png)

This is not a normal multi-chat UI. The goal is to create a small personal AI council:

- Multiple models see the same question.
- Each model scores its confidence before speaking.
- Later speakers read previous answers before responding.
- Answers should extend, challenge, synthesize, fix, introduce a new angle, or skip.
- Repetitive answers can be downvoted.
- Repeated low-value answers can be muted for several rounds.
- Upvotes and downvotes become preference signals for later rounds.
- Threads can continue across multiple questions.

## Current Model Roster

- Claude
- GPT
- Gemini
- Qwen
- Grok
- DeepSeek

The UI is provider-agnostic. The production deployment uses a server-side proxy so API keys are never exposed in the browser.

## Core Flow

1. The user asks a question.
2. Every AI produces a `0-10` weight and one key point.
3. The highest-weight AI answers first.
4. Remaining AIs read prior answers and choose one mode:
   - Supplement
   - Disagree
   - New angle
   - Point out a problem and answer it
   - Skip
   - Synthesize all views
5. Answers that are too similar to previous answers should be skipped.
6. The user can upvote/downvote responses.
7. Three consecutive downvotes can mute that AI for later rounds.

## Prompt Principles

Every model is expected to do deep reasoning. Model labels are not tool-like roles.

Important constraints:

- Read the previous context.
- Do not repeat another model's answer.
- If responding to a specific model, mention it with `@agent`, for example `@gemini`.
- If the answer would be more than 80% similar to a previous answer, skip.
- Avoid flat summaries. Produce useful reasoning or do not speak.

## Running Locally

Open `index.html` directly in a browser.

By default, the current file expects a backend endpoint shaped like:

```text
/battlenix-api/ai-roundtable/<agent>
```

The frontend falls back to local mock behavior if an API call fails.

## Backend Contract

The frontend sends:

```json
{
  "stage": "score | intervention | answer",
  "payload": {
    "system": "prompt contract",
    "agent": "Claude",
    "question": "...",
    "transcript": [],
    "preference": "...",
    "discipline": {}
  }
}
```

The backend should return JSON:

```json
{
  "weight": 7,
  "mode": 1,
  "key_point": "Short key point",
  "reason": "Why this model should speak"
}
```

or:

```json
{
  "answer": "The model response"
}
```

## Security Notes

Do not put API keys in the browser.

Use a server-side proxy and store keys in environment variables, a secrets manager, or encrypted server-only files.

This repository intentionally excludes deployment patch files, secrets, databases, and logs.

## License

MIT

---

Author: Norika Oda (織田紀香) · https://norika.tw
