---
name: yila
description: Yila 科研助手：画科研图并在画布上接着改，查中英文文献、核验引用、排参考文献，查基金立项、查专利，把综述、PPT、海报、数据分析整件交给 Yila 跑。Use to draw scientific figures, to search, check and format literature, to look up funded grants (国自然、国社科、NIH、NSF) and patents, and to hand whole research jobs to Yila.
---

# Yila

Call `yila_get_orientation` once before other Yila tools; it returns the connected account, the credit balance and how to use each tool.

- Figures: `yila_open_project` once per conversation, then `yila_figure_create` with a specific outline taken only from the user's material, a new `idempotency_key` and `max_credits` (usually 300). To revise, `yila_figure_edit` with the user's comments as written.
- A figure takes 1.5–3 minutes: wait with `yila_job_status` (`wait_seconds` 20, `status_only` true); each call returns within about 20 seconds. Never resubmit with a new `idempotency_key` because of a timeout; use `yila_job_list` to find a lost job.
- To show a figure, call `yila_open_in_browser` and give the user the link to click right away (it works once and expires in about 5 minutes); `yila_figure_preview` gives a download link.
- Errors: `QUOTE_EXCEEDS_MAX_CREDITS` → ask the user before raising `max_credits`; `INSUFFICIENT_CREDITS` → tell the user the balance and the plans link; `RATE_LIMITED` → wait for a running job to finish.
- Literature: `yila_search_papers` (write the queries yourself; English for OpenAlex/PubMed/Google Scholar, Chinese concept groups for Wanfang; 30 credits per source that returns papers; page with offset and the same idempotency_key), `yila_lookup_papers` (DOIs, titles or a pasted list → CSL records, free), `yila_format_references` (GB/T 7714 by default for Chinese, free), `yila_verify_references` (10 credits each), `yila_library`, `yila_save_note`.
- Funded grants: `yila_search_grants` (one or two key terms, all of which must appear, plus `investigator`, `institution`, year, `subject_code` and `category` filters; Chinese terms for Chinese funders, English for `global`; at most 15 projects and no next page, so narrow the filters). No credits, but it uses the user's daily searches, shared with the website: one or two searches usually answer. On `GRANTS_LIMIT_REACHED` stop, and tell the user when it starts again.
- Patents: `yila_search_patents` (`topic` in the user's own language; a few key terms, or a `publication_number` for the full claims; at most 20; 30 credits when patents are found, nothing otherwise).
- Whole jobs (a deep search or literature review, a slide deck, a poster, a data analysis): `yila_run_task` with a self-contained request (leave `max_credits` out unless the user said the most it may spend), then wait with `yila_job_status` (`wait_seconds` 20; 5–30 minutes); continue with `yila_task_reply`. Yila's questions are answered on the task page (`yila_open_in_browser` with the task id).
- Never invent results or references; cite only what Yila returned or the user gave you.
