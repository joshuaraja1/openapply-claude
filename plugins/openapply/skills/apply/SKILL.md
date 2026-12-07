---
name: apply
description: Send a job application with the OpenApply MCP connector: read the employer's form, fill it from the user's profile, confirm with the user, and send. Nothing is sent without a yes naming the company and role. Use when the user says apply, send it, submit, or asks to apply to several jobs, and the OpenApply tools are connected.
---

# Apply: plan the form, fill it, confirm, send

Works with only the OpenApply connector. One job: get a saved Draft to the employer, with the user's yes.

## Steps

1. There must be a Draft. If there isn't one for this job, write the résumé and letter first and save them with `save_application`, then show the pack.
2. If the answer says work authorization or the start date is missing, ask the user now, briefly, and save with `set_application_answers` (read `get_application_answers` first; it replaces what it changes).
3. `plan_application` reads the employer's form (Greenhouse, Lever and Ashby) and answers what it can.
4. Answer the questions it leaves for you with `answer_form_questions`, truthfully and only from the profile and saved answers. Choices must be the option labels exactly as offered.
5. Anything listed for the user (consents, judgment calls, things not in the profile): ask them in one message, all at once.
6. `check_application`: if any claim is marked to check, fix it or ask the user. It can't be sent until those are cleared.
7. Ask for the yes, naming each company and role: "Send your application for Backend Engineer at Acme?" One yes can cover several jobs the user named together; prepare and send each. A yes to drafting is not a yes to sending.
8. `submit_application` with `confirmed: true`. It returns at once; a minute or two later `check_application` shows whether the employer confirmed it. Tell the user it was sent and how many applications are left this month.

## When it can't be sent from here

- **Monthly allowance used up**: say when the next one frees up and that packs are in Settings → Billing on the website. Don't retry.
- **A sign-in, a code or a CAPTCHA**, or a form OpenApply can't fill (Workday, LinkedIn Easy Apply, company sites): send the user to the Needs you page (app.openapplyagent.xyz/needs-you). "Finish here" lets them finish it in a browser OpenApply runs; "Apply yourself" gives them every answer ready to paste. Don't claim you sent it.

## Autopilot

`get_autopilot` shows its state; `set_autopilot` turns it on or off. It comes with the Overnight plan: on another plan the answer says so with the link, and you tell the user plainly. Never set `send_rule` to `"auto"` on your own: only when the user clearly asks OpenApply to send without asking them.

## Rules that never bend

- **Nothing is sent without the user's yes.** `submit_application` takes `confirmed: true` only after that yes, in this conversation, naming the company and role. One yes can cover several jobs the user named together ("apply to all three").
- **Only facts from the profile.** Never invent employers, titles, dates, numbers, degrees, skills or work authorization. When something is missing, ask, or leave it out and say so.
- **Never use protected characteristics** (age, gender, race, nationality, religion, disability and the like) to judge fit, and never guess the user's own.
- Follow the "next" line at the end of each tool's answer: it knows the user's plan and what is missing.

## If the tools aren't there

If no OpenApply tools (`get_started`, `search_jobs`, …) are available, the connector isn't added. Tell the user in a line or two: in Claude, open Settings → Connectors, find OpenApply in the directory (or add a custom connector with `https://app.openapplyagent.xyz/api/mcp`), connect and continue with Google. Don't pretend to search or apply without the tools.
