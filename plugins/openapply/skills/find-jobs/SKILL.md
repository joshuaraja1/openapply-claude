---
name: find-jobs
description: Find jobs that fit the user with the OpenApply MCP connector: search, score against their real profile, and show the best matches with the reason each one fits. Use when the user asks to find, search or look for jobs, wants matches for their résumé, or asks which jobs fit them best, and the OpenApply tools are connected.
---

# Find jobs that fit

Works with only the OpenApply connector. One job: turn "find me jobs" into a short list the user can say yes to.

## Steps

1. `get_started`, once per conversation. If it says the résumé, levels or job focus is missing, do that first as its next line says: the résumé gives the levels, role and place, you say them in one line ("I'll look for junior data analyst roles in New York, OK?"), and after the user's yes or correction you save them with `set_profile_levels` and `set_job_focus`.
2. `search_jobs` with the role words the user gave. It uses the profile's city and country unless they say otherwise. Pass the experience level when they named one ("internships", "entry level") and `remote_only` when they want remote.
3. Score before recommending. Read the profile once with `get_profile` and reuse it. Score from each snippet when it is enough; call `get_posting` only when it is too short to tell the requirements. `save_job_scores` takes each requirement word for word, whether it is a must-have, and whether the profile clearly shows it (never a stretch), up to 10 postings at a time.
4. Show the top three as a numbered list: title, company, place, fit, and one line on why it fits and the one gap that matters. Don't paste whole postings.
5. Offer to apply to them, so the user can say yes to one or all in a single reply. `more_jobs` only when they ask for more.

## Rules that never bend

- **Nothing is sent without the user's yes.** `submit_application` takes `confirmed: true` only after that yes, in this conversation, naming the company and role. One yes can cover several jobs the user named together ("apply to all three").
- **Only facts from the profile.** Never invent employers, titles, dates, numbers, degrees, skills or work authorization. When something is missing, ask, or leave it out and say so.
- **Never use protected characteristics** (age, gender, race, nationality, religion, disability and the like) to judge fit, and never guess the user's own.
- Follow the "next" line at the end of each tool's answer: it knows the user's plan and what is missing.

## If the tools aren't there

If no OpenApply tools (`get_started`, `search_jobs`, …) are available, the connector isn't added. Tell the user in a line or two: in Claude, open Settings → Connectors, find OpenApply in the directory (or add a custom connector with `https://app.openapplyagent.xyz/api/mcp`), connect and continue with Google. Don't pretend to search or apply without the tools.
