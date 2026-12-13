# Four résumé prompts

Run all four in ONE Claude chat, in order.

## 1. The Diagnoser

Attach your résumé PDF to the message.

```text
Check whether hiring software and a fast-skimming recruiter can read my résumé, which I've attached as a PDF.

Target role: [ROLE]

Be accurate, not dramatic: most application systems store and search résumés. Don't claim they auto-reject on formatting, and don't quote rejection statistics.

1. Show what a system would most likely pull for: name, contact details, latest job title, employer and dates. Mark anything that could come out wrong or empty.
2. List the layout problems you can actually see (columns, tables, text in graphics, headers or footers, odd section names, mixed date formats). For each: where it is, why it matters and the exact fix.
3. List the words a recruiter would likely search for this role, each marked clear, buried or missing.
4. Finish with up to three fixes, most important first.

If you can't tell something from the file, say so instead of guessing. If nothing is wrong, say that.
```

## 2. The Recruiter

```text
Act as a recruiter hiring for the job below. Judge the résumé from earlier in this chat against it. Be direct.

Job description:
[PASTE THE FULL JOB AD]

1. Score it out of 100: must-have requirements (40), relevant experience (30), proof and numbers (20), wording that matches the ad (10). Show each part.
2. Show the top five gaps, most damaging first (fewer if there aren't five). For each, quote the line from the job ad and the closest line in my résumé, or write "nothing".
3. Label each gap: "you show this weakly", "not shown" or "required and likely not met".
4. Name the one fix that would raise the score most, and roughly by how much.

For each gap marked "not shown", ask me whether I've actually done it. Don't rewrite anything yet.
```

## 3. The Rewriter

```text
Rewrite my experience section for the job above using the XYZ formula: accomplished X, measured by Y, by doing Z.

First, ask me in one numbered list for every number or detail you need. Then stop and wait for my answers.

After I answer:
- Never invent a number, tool, title or result. If I don't have a number, use real scope (how many, how often, how big) or leave the number out.
- Add a missing keyword only if it's true of my work. Tell me which ones you left out.
- One or two lines per bullet, starting with a strong verb, in plain language a person would say.
- Show before and after for each bullet, with one short reason.
- Then give me the finished experience section, ready to paste.
```

## 4. The Hiring Manager

```text
Act as the hiring manager for the job above. Interview me using my rewritten résumé.

Ask five questions, one at a time, and wait for each answer: three that test whether the experience on my résumé is really mine, and two about behaviour (situation, task, action, result). Follow up if my answer is vague.

After each answer:
- Score it out of 10 and say what earned and lost points.
- Show a stronger version using only facts from my résumé or my answers. Mark any missing fact as [add this].

Be tough and fair. After question five, or when I type "stop", list my two weakest answers and what to practise.

Start with question one.
```

# Bonuses (optional)

## Bonus 1. The Win Finder (before prompt 1)

```text
I'm about to rewrite my resume. Before any writing, help me build a fact sheet: the only source of truth for everything you write for me in this chat.

How to interview me:
- Ask ONE question at a time and wait for my answer.
- Start with my most recent role and work backwards. Include side projects, study or volunteering if they show relevant skills.
- For each role, find out: what was broken or needed doing, what I did myself, who else was involved, what changed afterwards, how big it was (people, money, volume, how often), and which tools I actually used.
- If my answer is vague ("helped with", "worked on"), ask one follow-up for a specific example.
- If I don't know a number, ask where I could look it up. If there's nowhere, write "no number yet". Never estimate for me.
- Also ask what people came to me for help with, and what I'm proud of that isn't on my resume.

When we're done, give me the fact sheet role by role in three lists:
1. Confirmed: facts I can explain.
2. To check: things I should verify before using, and where to check them.
3. Not mine alone: team results, with my actual part spelled out.

My resume: [paste it as plain text]
The kind of role I want next: [job title and industry]
```

## Bonus 2. The BS Detector (before you send)

```text
Last check before I send this. Be strict.

Go through the final resume line by line against my original resume and fact sheet. For each claim, mark it:
- Supported: say where it came from.
- Stretched: bigger, vaguer or more senior than what I told you.
- Unsupported: I never said it.

For anything stretched or unsupported, give me the honest version.

Then check that job titles, company names and dates match my original exactly, and list any line I might struggle to defend in an interview.

Finish with the corrected resume in plain text, and a short list of anything I still need to verify myself.

If I didn't make a fact sheet, check against my original resume and what I've told you in this chat.

Final resume: [paste it as plain text]
```
