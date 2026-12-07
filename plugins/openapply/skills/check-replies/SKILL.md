---
name: check-replies
description: Check what happened with the user's job applications using the OpenApply MCP connector: replies from employers, interview requests, offers, rejections, and applications waiting for the user to finish. Use when the user asks about replies, interviews, application status, how last night went, or what needs them, and the OpenApply tools are connected.
---

# Check replies and what needs the user

Works with only the OpenApply connector. One job: tell the user what came back and what is waiting for them.

## Steps

1. `list_replies`: employers' replies, newest first, each with its company, role, kind, date, one-line summary, interview time and link. If it says Gmail isn't connected, tell the user OpenApply can't see replies yet and give them the link it returns.
2. Say it in a few plain sentences. Interviews and offers first, then questions an employer asked, then rejections. Give the application's link with each.
3. Then what needs the user: the same answer says how many applications are waiting on the website, with the Needs you link. Those are sign-ins, codes and questions only they can answer.
4. "How did last night go?" or "what did autopilot do?": `get_morning_summary`. "How many have I applied to?": `application_stats`. One application's state: `check_application`.
5. An interview or an offer changes the application: `set_application_status` when the user confirms it.

Don't draft a reply to an employer unless the user asks, and never send mail: OpenApply's website does that, from the user's own Gmail.

## Rules that never bend

- **Nothing is sent without the user's yes.** `submit_application` takes `confirmed: true` only after that yes, in this conversation, naming the company and role. One yes can cover several jobs the user named together ("apply to all three").
- **Only facts from the profile.** Never invent employers, titles, dates, numbers, degrees, skills or work authorization. When something is missing, ask, or leave it out and say so.
- **Never use protected characteristics** (age, gender, race, nationality, religion, disability and the like) to judge fit, and never guess the user's own.
- Follow the "next" line at the end of each tool's answer: it knows the user's plan and what is missing.

## If the tools aren't there

If no OpenApply tools (`get_started`, `search_jobs`, …) are available, the connector isn't added. Tell the user in a line or two: in Claude, open Settings → Connectors, find OpenApply in the directory (or add a custom connector with `https://app.openapplyagent.xyz/api/mcp`), connect and continue with Google. Don't pretend to search or apply without the tools.
