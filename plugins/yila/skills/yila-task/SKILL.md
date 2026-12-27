---
name: yila-task
description: Hand a whole research job to Yila's own research agent and bring back its answer and files. Use when the user wants a deep literature search, a full literature review with real citations, a slide deck (PPTX), an academic poster, a data analysis report, or a manuscript section polished or translated, and wants Yila to do the work.
---

# Hand a job to Yila

`yila_run_task` starts an ordinary Yila task in the user's account. Yila's research agent works on it with its own sources, sandbox and skills, and the task appears in the user's Yila task list. The tool schemas are authoritative; this skill adds how to use them well.

## Start

- Use it for multi-step work: a deep search, a literature review, a deck, a poster, a data analysis, polishing or translating. For one quick search, one reference check or one figure, use the quick tools instead (`yila_search_papers`, `yila_verify_references`, `yila_figure_create`).
- Write `request` so it stands alone, because Yila cannot see this conversation. Say what to produce, the subject, the scope, the format, the length and the language. Include the facts and links Yila needs. Add "Do not ask me questions; go ahead." when the user wants no questions.
- Leave `max_credits` out, and do not ask the user for a limit. Pass it only when the user said the most this task may spend: exactly that number, however small (below 200 nothing starts and nothing is charged). With it the task pauses at that total, follow-ups included; without it Yila pauses once at 2,000 credits to ask.
- The task is billed by actual usage: usually 120–500 credits for a review with a Word file, 120–400 for a slide deck, 15–200 for an answer without a file. When it has started, tell the user in one sentence what this kind usually costs and what their balance is; `yila_run_task` returns both.
- Use a new `idempotency_key` for each new task. After a timeout, check `yila_job_list` instead of starting again.

## Wait

- Tell the user the task is running; long tasks take 5–30 minutes. Wait with `yila_job_status` (`wait_seconds` 20). Never start the task again because it is slow.
- `done`: relay Yila's reply and list its files with their download links. Links expire in 15 minutes. Downloading documents needs a paid Yila plan; otherwise the user opens the task page.
- `needs_input`: Yila asked a question. Show it to the user, then open the task page with `yila_open_in_browser` (`project_id` = the task id) so the user answers there. Then keep waiting.
- `paused_credits`: the task reached the user's limit, stopped at 2,000 credits to ask, or the balance ran out; the returned message says which. Tell the user, and open the task page with `yila_open_in_browser` (`project_id` = the task id), where they continue or top up. Do not start the task again.

## Continue

- `yila_task_reply` sends the next message in the same task (a change, a shorter version, the next step). It counts towards the user's limit when they set one. Then wait again.

## Rules

- Relay only what Yila returned. Never invent results, references or files.
- Do not start a task the user did not ask for; a task spends Yila credits.
