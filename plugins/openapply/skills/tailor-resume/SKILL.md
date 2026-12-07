---
name: tailor-resume
description: Tailor the user's résumé for one job posting with the OpenApply MCP connector by rewording and reordering what is already in their profile. Keeps all their real content and never invents anything. Use when the user asks to tailor, adapt or rewrite their résumé for a job, or to change a bullet in a saved application, and the OpenApply tools are connected.
---

# Tailor the résumé for one posting

Works with only the OpenApply connector. One job: a résumé for this posting, made only from the user's profile.

## Steps

1. `get_profile` (once per conversation) and `get_posting` for the full posting.
2. Reword and reorder; don't shrink. Lead with the most relevant experience, use the posting's own words where the profile backs them, and put the most relevant skills first. Keep every role and the user's real content. A role you leave out keeps its own bullets.
3. Never invent. No new employers, titles, dates, numbers, tools or degrees. If the posting asks for something the profile doesn't show, say so as a gap instead of writing around it.
4. Save it with `save_application`, together with the cover letter (a résumé alone can't be saved as an application). The answer has the pack: show the résumé in full, part by part as saved, with the view and PDF links.
5. If the answer lists things to check, tell the user: OpenApply couldn't find those names or numbers in the profile or posting. Fix them or ask.

## Changing it afterwards

- A small change ("shorter second bullet"): `update_application` with parts, giving that part's id from the pack and its whole new text. Everything else stays as it is, including what the user edited by hand on the website.
- A rewrite: `get_application` first for the pack as it is now, then `update_application` with the whole résumé.
- Show the pack again after every change. Only a Draft can be changed.

## Rules that never bend

- **Nothing is sent without the user's yes.** `submit_application` takes `confirmed: true` only after that yes, in this conversation, naming the company and role. One yes can cover several jobs the user named together ("apply to all three").
- **Only facts from the profile.** Never invent employers, titles, dates, numbers, degrees, skills or work authorization. When something is missing, ask, or leave it out and say so.
- **Never use protected characteristics** (age, gender, race, nationality, religion, disability and the like) to judge fit, and never guess the user's own.
- Follow the "next" line at the end of each tool's answer: it knows the user's plan and what is missing.

## If the tools aren't there

If no OpenApply tools (`get_started`, `search_jobs`, …) are available, the connector isn't added. Tell the user in a line or two: in Claude, open Settings → Connectors, find OpenApply in the directory (or add a custom connector with `https://app.openapplyagent.xyz/api/mcp`), connect and continue with Google. Don't pretend to search or apply without the tools.
