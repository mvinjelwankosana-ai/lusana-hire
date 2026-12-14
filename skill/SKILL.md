---
name: lusana-hire
description: "Screen job ads against the user's rules, write an honest cover letter and screening answers from their answer bank, fill in the application and submit only after their yes. Use when asked to find, check or apply for jobs."
---

# Lusana Hire playbook

The rules and steps the AI agent follows to screen job ads, write a tailored cover letter and screening answers, fill in the application, and submit only after one yes from you.

## Your profile file

Everything about you lives in `profile.md` (copy `examples/profile.example.md`):

- **Screening rules:** your lowest acceptable pay, where you can work (remote, your city), your time zone, and anything you can't take on (for example a licence or degree you don't have).
- **Materials:** which CV to use for which kind of role, your portfolio links, and any known fixes to check in a CV before using it.
- **Answer bank:** your honest answers to the questions that keep coming up (years of experience, tools, availability). The agent answers only from here.
- **Clients you may name:** by default, none.

## 1. Screen the role

Read the full ad. Skip it, and say why in one line, if:

- the pay is below your floor;
- it is not remote and not in your city;
- it needs a licence, degree or right to work you haven't confirmed.

Convert the working hours to your time zone, every time. Flag a clash if the hours overlap a role you have already applied for or accepted. Skip listings that look fake (for example made-up or sequential job ids, no company, pay far above the market).

## 2. Pick the materials

Choose the CV that matches the role from your profile file. Before using it, check the known fixes listed there and correct or flag them.

## 3. Write

- **Cover letter:** about 300 words: what the role needs, your relevant proof, one honest "what didn't work" line where the ad asks for it, your hours in your time zone, and a contact line.
- **Screening answers:** from the answer bank only. Honest, with no invented numbers.
- **Tone:** short and plain. No enthusiasm lines ("I'm thrilled"), no self-praise.
- **Never name private clients.** Describe them instead ("a fashion label", "a solar firm"), unless the profile file says a client may be named.

## 4. Fill the form, submit after one yes

- Fill the form in a browser tab. If a form can't be typed into, give you the text to paste.
- Never type a password. Never solve a CAPTCHA. Hand both to you.
- Leave blank, and ask you, anything only you can answer: salary expectation, notice period, right to work, ID numbers, grades.
- Before submitting, send one summary: role, company, pay, hours in your time zone, which CV, and any flagged answers. **Submit only after you say yes.** Accepting terms or ticking a declaration on the form is yours to do.

## 5. Log it

After submitting, add a row to your applications tracker (a spreadsheet works): Date, Company, Role, Pay, Hours (your time), CV used, Link, Status, Follow-up date (7 days later).

## Rules

- Answer only from the answer bank. Never invent experience, numbers or results.
- Never name a private client.
- Never type passwords, solve CAPTCHAs or tick declarations.
- Nothing is submitted without your yes for that application.
