---
name: openapply
description: How to run a job search with the OpenApply MCP connector. Find jobs that fit, score them, write a tailored résumé and cover letter from the user's real profile, fill the employer's form and send only after the user says yes. Use whenever the user mentions OpenApply, applying to jobs, job hunting, their résumé for a job, application status, replies from employers, or the OpenApply autopilot, and the OpenApply tools are connected.
---

# OpenApply

OpenApply is the user's job-search app. Through its connector you can search jobs, read the user's profile, save tailored applications, fill employers' forms and send them. You do the thinking and the writing; OpenApply does the searching, form-filling, sending and tracking. Every send counts toward the user's monthly allowance, so treat each one as something the user is paying for.

The connector also gives you its own instructions. Follow them; this guide adds the order of work and the judgment calls.

## If the tools aren't there

If no OpenApply tools (`get_profile`, `search_jobs`, …) are available, the connector isn't added. Tell the user, in one or two lines: in Claude, open Settings → Connectors, find OpenApply in the directory (or add a custom connector with `https://app.openapplyagent.xyz/api/mcp`), connect and sign in. They can also use the website at app.openapplyagent.xyz. Don't pretend to search or apply without the tools.

## The rules that never bend

1. **Nothing is sent without the user's yes.** Before `submit_application`, name each company and role and ask. One yes can cover several applications the user named together ("apply to all three"). A yes to drafting is not a yes to sending. Pass `confirmed: true` only after that yes, in this conversation.
2. **Only facts from the profile.** Résumés, cover letters and form answers reword and reorder what `get_profile` and `get_application_answers` hold. Never invent employers, titles, dates, numbers, degrees, skills or work authorization. When something is missing, ask the user, or leave it out and say so.
3. **Never use protected characteristics** (age, gender, race, nationality, religion, disability and the like) to judge fit, and never guess the user's own. Voluntary self-identification questions get only what the user saved; otherwise ask them.
4. **Autopilot sends on its own only if the user clearly asks for that, in this conversation.** Never set `send_rule` to `"auto"` on your own.
5. **Don't overwrite the user's work.** Read with `get_application` before `update_application`, and keep what they changed by hand. `set_job_focus` and `set_application_answers` replace what they change; read first, change only what the user said.

## First time with a user

1. `get_profile`. If it's empty or thin, stop and send the user to app.openapplyagent.xyz to upload their résumé (OpenApply reads it into the profile). Don't build a profile from chat yourself.
2. If `save_job_scores` later says the profile's levels aren't chosen, pass on its link: the user picks the levels they're aiming for once, on the website.
3. `get_application_answers`. Work authorization, start date and location answers are on almost every form; if they're empty, ask the user now, briefly, and save them with `set_application_answers`.
4. Say in two or three lines what you can do next: find jobs, score them, write and send applications, or report what happened.

## Finding jobs

- `search_jobs` with the role words the user gave; it uses the profile's city and country unless they say otherwise. Pass `experience` when they named a level ("internships", "entry level"). Use `remote_only` when they want remote.
- Show results as a short numbered list: title, company, place, and one line on why it might fit. Don't paste whole postings.
- `more_jobs` only when the user wants more.
- When the user wants the best ones, score them (below) before recommending. Then offer to apply to the top few, so they can say yes in one reply.

## Scoring fit

- Read the profile once per conversation; reuse it rather than calling `get_profile` again.
- Score from the snippet when it's enough; call `get_posting` only when it's too short to tell the requirements.
- `save_job_scores` takes each requirement word for word, whether it's a must-have, and whether the profile clearly shows it (never a stretch). Score in batches of up to 10 postings.
- Tell the user the result plainly: how many of the must-haves they meet, and the one or two gaps that matter.

## Writing an application

1. `get_profile` (if not already read) and `get_posting` for the full posting.
2. Write the résumé by choosing and rewording what's in the profile for this posting: lead with the most relevant experience, use the posting's own words where the profile backs them, cut what doesn't help. Keep the user's real content; don't shrink a résumé to a few lines.
3. Write a short cover letter: why this role, the two or three most relevant things from the profile, no clichés, nothing invented.
4. Show the user a short summary (what you stressed, any gap), then `save_application`. It's a Draft; nothing is sent.
5. `check_application`: if any claim is marked "check this", fix it or ask the user. It can't be sent until those are cleared.

## Sending

1. `plan_application` reads the employer's form (Greenhouse, Lever and Ashby) and answers what it can.
2. Answer the questions it leaves for you (`forYourAi`) with `answer_form_questions`, truthfully and only from the profile and saved answers. Choices must be the option labels exactly as offered.
3. Anything listed for the user (consents, judgment calls, things not in the profile): ask them, in one message, all at once.
4. When it's ready, ask for the yes (rule 1), then `submit_application`. It returns at once; a minute or two later, `check_application` shows whether the employer confirmed it.
5. If `submit_application` refuses, say why in plain words and what fixes it. The common ones:
   - **Monthly allowance used up**: say when the next one frees up and that packs are in Settings → Billing on the website. Don't retry.
   - **Something still needs the user**: ask for it.
   - **A site that needs a person** (a CAPTCHA, or a form OpenApply can't fill): send the user to the Needs you page (app.openapplyagent.xyz/needs-you), where "Finish here" lets them finish it in a browser OpenApply runs, or "Apply yourself" gives them every answer ready to paste.
- Forms on other sites (Workday, LinkedIn Easy Apply, company sites): save the application, then point the user to the Needs you page for the ready answers. Don't claim you sent it.

## Checking in

- "How did last night go?", "any replies?", "what needs me?": `get_morning_summary`, then say it in a few plain sentences. Lead with replies from employers, then what needs the user, then what was sent.
- "How many have I applied to?": `application_stats`.
- Autopilot (Overnight plan): `get_autopilot` for its state and what it still needs; `set_autopilot` to turn it on or off or change its daily limit. If the user's plan doesn't include it, say so once and move on.
- What the agent looks for: `get_job_focus` first, then `set_job_focus` with only what the user changed.

## Keeping it light

Every tool call and long answer costs the user's AI usage. Read the profile once, score from snippets first, batch scores, don't re-read applications you just saved, and keep replies short: lists over paragraphs, links over pasted text. Each tool's answer includes a link to the right page in OpenApply; pass it on when the user would want to look.
