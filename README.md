# Lusana Hire

**An agent that screens job ads, writes honest applications, and submits only after your yes.**

**Who it's for:** freelancers and job seekers applying for remote roles across time zones, who want an AI to do the screening and paperwork without inventing experience or sending anything behind their back.

Lusana Hire reads each ad against your own rules (pay floor, location, time zone, requirements), skips the ones that don't fit with a one-line reason, picks the right CV, writes a plain 300-word cover letter and screening answers from your own answer bank, fills in the form, and stops for your yes before it submits. Then it logs the application with a follow-up date.

Part of the **Lusana** family of agents, each named for the job it does. Hire applies for jobs.

## Why

Remote job hunting is volume work: dozens of ads, the same screening questions over and over, and hours quoted in someone else's time zone. AI can help, but most auto-apply tools pad your experience and spray applications.

- **Your rules first.** A role below your pay floor or outside your location is skipped, with the reason.
- **Your time zone, always.** Every set of working hours is converted for you, and clashes with other roles are flagged.
- **Honest answers only.** Screening answers come from your answer bank; no invented numbers.
- **Clients stay private.** Past clients are described by type unless you say a name may be used.
- **One yes per application.** You see the role, pay, hours and CV before anything is submitted.

## How it works

```mermaid
flowchart LR
    AD[Job ad] --> S{Screen against<br/>profile.md}
    S -- fails --> SKIP[Skipped, with the reason]
    S -- fits --> M[Pick CV<br/>check known fixes]
    M --> W[Cover letter +<br/>answers from answer bank]
    W --> F[Fill the form<br/>blanks left for you]
    F --> SUM[One summary:<br/>role, pay, hours, CV]
    SUM --> Y{Your yes}
    Y --> SUB[Submitted] --> LOG[(Tracker<br/>follow-up in 7 days)]
```

| Part | File | What it does |
|---|---|---|
| Playbook | `PLAYBOOK.md` | The rules and steps the agent follows |
| Claude Code agent | `.claude/agents/lusana-hire.md` | Lets Claude Code hand applications to Lusana Hire |
| Claude skill | `skill/SKILL.md` | The same playbook as an Agent Skill for Claude apps |
| Example | `examples/profile.example.md` | A fictional profile with screening rules and an answer bank |

## Use it

1. Copy `examples/profile.example.md` to `profile.md` and fill in your rules, CVs and honest answers.
2. **With Claude Code or Claude in Chrome:** ask "Check these five ads and apply to the ones that fit". The agent stops for your yes before each submit.
3. **With the Claude apps:** zip the `skill/` folder and add it as a skill.
4. **With another AI:** paste `PLAYBOOK.md` and your profile file into its instructions.

## Rules the agent follows

- Answers come only from your answer bank.
- Private clients are never named.
- It never types passwords, solves CAPTCHAs or ticks declarations for you.
- Salary, notice period, right to work and ID questions are left for you.
- Nothing is submitted without your yes for that application.

## Notes

- Everything in `examples/` is fictional.
- Built by Nkosana Mvinjelwa ([Studio44 Cape Town](https://linktr.ee/mvinjelwankosana)), with Claude as a pair programmer.
- More agents from the same family, such as [Lusana Ask](https://github.com/mvinjelwankosana-ai/lusana-ask), are on my profile: [github.com/mvinjelwankosana-ai](https://github.com/mvinjelwankosana-ai). Follow along if they're useful to you.

## License

MIT
