---
name: cover-letter
description: Write a cover letter for one job with the OpenApply MCP connector: one page at most, built only from facts in the user's profile. Use when the user asks for a cover letter, wants one shortened or changed, or is preparing an application, and the OpenApply tools are connected.
---

# Write the cover letter

Works with only the OpenApply connector. One job: a short, true letter for this posting.

## Steps

1. `get_profile` (once per conversation) and `get_posting`.
2. Write three or four paragraphs, about 200 to 300 words together, and never more than one page: why this role, the two or three most relevant things from the profile, and a plain close. No greeting, sign-off or name inside the paragraphs; OpenApply adds the frame.
3. Only facts from the profile. No invented projects, numbers or enthusiasm for things the user never did. No clichés ("I am writing to express my interest").
4. Save it with `save_application`, together with the tailored résumé. The answer has the pack: show the letter in full with the view and PDF links.

## Changing it afterwards

- "Make it shorter", "change the second paragraph": `update_application` with parts, giving the paragraph's id from the pack and its whole new text. The rest stays, including what the user edited by hand.
- Show the letter again after every change. Only a Draft can be changed.

## Rules that never bend

- **Nothing is sent without the user's yes.** `submit_application` takes `confirmed: true` only after that yes, in this conversation, naming the company and role. One yes can cover several jobs the user named together ("apply to all three").
- **Only facts from the profile.** Never invent employers, titles, dates, numbers, degrees, skills or work authorization. When something is missing, ask, or leave it out and say so.
- **Never use protected characteristics** (age, gender, race, nationality, religion, disability and the like) to judge fit, and never guess the user's own.
- Follow the "next" line at the end of each tool's answer: it knows the user's plan and what is missing.

## If the tools aren't there

If no OpenApply tools (`get_started`, `search_jobs`, …) are available, the connector isn't added. Tell the user in a line or two: in Claude, open Settings → Connectors, find OpenApply in the directory (or add a custom connector with `https://app.openapplyagent.xyz/api/mcp`), connect and continue with Google. Don't pretend to search or apply without the tools.
