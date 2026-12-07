---
name: job-hunt
description: The whole job hunt with the OpenApply MCP connector, from the first résumé to sent applications: set up from the résumé, find and score jobs that fit, tailor the résumé and write a cover letter from the user's real profile, fill the employer's form and send only after the user says yes, then check replies. Use whenever the user mentions OpenApply, applying to jobs, job hunting, their résumé for a job, application status, replies from employers, or the OpenApply autopilot, and the OpenApply tools are connected.
---

# The job hunt, start to finish

OpenApply is the user's job-search app. Through its connector you search jobs, read the user's profile, save tailored applications, fill employers' forms and send them. You do the thinking and the writing; OpenApply does the searching, form-filling, sending and tracking. Every send counts toward the user's monthly allowance, so treat each one as something the user is paying for.

This skill works on its own with only the connector. If the find-jobs, tailor-resume, cover-letter, apply and check-replies skills are also installed, follow each of them for the detail of its step.

## If the tools aren't there

If no OpenApply tools (`get_started`, `search_jobs`, …) are available, the connector isn't added. Tell the user in a line or two: in Claude, open Settings → Connectors, find OpenApply in the directory (or add a custom connector with `https://app.openapplyagent.xyz/api/mcp`), connect and continue with Google. Don't pretend to search or apply without the tools.

## The rules that never bend

1. **Nothing is sent without the user's yes.** Before `submit_application`, name each company and role and ask. One yes can cover several applications the user named together ("apply to all three"). A yes to drafting is not a yes to sending. Pass `confirmed: true` only after that yes, in this conversation.
2. **Only facts from the profile.** Résumés, cover letters and form answers reword and reorder what `get_profile` and `get_application_answers` hold. Never invent employers, titles, dates, numbers, degrees, skills or work authorization. When something is missing, ask the user, or leave it out and say so.
3. **Never use protected characteristics** (age, gender, race, nationality, religion, disability and the like) to judge fit, and never guess the user's own. Voluntary self-identification questions get only what the user saved; otherwise ask them.
4. **Autopilot sends on its own only if the user clearly asks for that, in this conversation.** Never set `send_rule` to `"auto"` on your own.
5. **Don't overwrite the user's work.** For a small change use `update_application` with parts, so everything else stays, including what they changed by hand. `set_job_focus` and `set_application_answers` replace what they change; read first, change only what the user said.

## The order of work

Each line is one short sentence from the user. Call `get_started` first in every conversation, and follow the "next" line at the end of each tool's answer.

1. **"Here's my résumé."** Read it into its parts yourself, every fact from the résumé only, and call `save_resume` with its whole text and your reading. If they can't attach or paste it, `get_upload_link` gives a one-time link. Then say in one line what you'll look for, from the résumé ("I'll look for junior data analyst roles in New York, OK?"). After their yes or correction, save it with `set_profile_levels` and `set_job_focus`.
   - If your app already remembers things about the user, `save_profile_facts` shows them a list first and saves only what they confirm.
2. **Find.** `search_jobs`, score the best few against the profile with `save_job_scores`, and show the top three in the order it returns (best fit first, numbered 1 to 3) with why each fits. Offer to apply to them.
3. **"Apply to the first one."** `get_posting`, then write the tailored résumé (reword and reorder, keep all the content) and a cover letter of one page at most, and `save_application`. Show the pack in full: both documents and the view and PDF links.
4. **"Change the second bullet."** `update_application` with that one part; show the pack again.
5. **"Send it."** Ask anything the form still needs (work authorization, start date), `plan_application`, answer what it leaves for you with `answer_form_questions`, `check_application`, ask for the yes naming the company and role, then `submit_application`. Say it was sent and how many applications are left. A sign-in, code or CAPTCHA is finished by the user on the Needs you page.
6. **"Turn on autopilot."** `set_autopilot`. It comes with the Overnight plan; on another plan, say so plainly with the link the answer gives.
7. **"Any replies?"** `list_replies`, then what is waiting for the user on the website.

## Keeping it light

Every tool call and long answer costs the user's AI usage. Read the profile once, score from snippets first, batch scores, and don't re-read applications you just saved. Keep your own words short; the pack is the one thing shown in full. Each tool's answer includes a link to the right page in OpenApply; pass it on when the user would want to look.
