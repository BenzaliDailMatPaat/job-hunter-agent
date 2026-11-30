# Case study: Job Hunter Agent

**In one line:** I built an n8n agent that checks 6 job sources every day, scores each job against my skills with clear rules, and has a local AI draft a proposal for the best matches. It costs $0 to run and never applies on its own.

| | |
|---|---|
| **Role** | Solo: planning, building, testing |
| **Built with** | n8n (Docker), Ollama with qwen3:8b, Google Sheets, Telegram |
| **When** | November 2026. First live run Nov 12, fully tested Nov 13 |
| **First run** | 162 jobs checked, 5 drafts written, 36 seconds, $0 |

---

## 1. The problem

I'm a 3rd-year IT student in the Philippines looking for part-time remote automation work. Doing it by hand took about 2 hours a day:

- Jobs are spread over many sites, and most don't fit: senior roles, US-only, or the wrong skills.
- A good post needs a tailored reply. Generic copy-paste proposals get ignored.
- Many clients hide a test in the post, like "start your reply with the word BLUE". Miss it and you're out.
- The biggest local job sites (OnlineJobs.ph, Facebook groups) **forbid bots**, and Upwork shut down its RSS feeds in 2024.

**Goal:** spend 15 minutes a day reviewing good matches, not hours finding them.

## 2. Rules I set before building

1. **Legal sources only.** I read each site's terms first ([sources.md](sources.md)). If a site forbids bots, I paste jobs from it by hand into a form.
2. **$0 to run.** A local model on my laptop, not a paid API.
3. **A human sends every application.** The agent only drafts.
4. **Never invent experience.** The AI may only use facts from my skills profile.

## 3. How it works

```mermaid
flowchart LR
    A["6 official job APIs and feeds<br/>(Himalayas, Remote OK, Jobicy,<br/>Remotive, WWR, 4dayweek.io)"] --> C
    B["Paste form<br/>(OnlineJobs.ph, Upwork,<br/>FB groups, by hand)"] --> C
    C["Clean up and<br/>remove duplicates"] --> D["Score 0 to 100<br/>(code, clear rules)"]
    D -->|"score 45+, open to PH,<br/>top 5 only"| E["Draft proposal<br/>(qwen3:8b, local)"]
    E --> F["Guardrail checks<br/>(code)"]
    F --> G["Telegram digest"]
    F --> H["Google Sheet row"]
    F --> I["Markdown note"]
    G --> J(["I review, edit<br/>and send myself"])
```

There are 4 n8n workflows: **Daily** (fetches jobs once a day), **Paste** (a form for sites that forbid bots), **Process** (score, draft, save, notify) and **Error Alert** (Telegram message if anything fails).

## 4. Key decisions

**Code scores, the AI writes.** My first idea was to let the AI rate each job. But a small model gives a different score each time and can't explain why. So the score comes from rules in code: skills matched (n8n, AI automation, Python...), job type, whether the Philippines can apply, seniority, and scam signs. Same job, same score, every time. The AI only writes the "why it fits" line and the draft.

**Guardrails in code, not just in the prompt.** An 8B model forgets instructions. So code checks every draft after it's written:
- If the post has a screening word, the draft must start with it.
- My name and portfolio link are always added.
- Every tool the draft mentions (AWS, OpenAI, Zapier...) is checked against my profile. A made-up one gets a warning on the Telegram message.

**Built for a laptop that sleeps.** A normal schedule misses the run if the laptop is off at 9 AM. So the workflow checks at 9 AM, 12 PM, 3 PM and 6 PM and reads its own run log to fetch only once a day.

## 5. What went wrong and how I fixed it

| Problem | Fix |
|---|---|
| Drafts claimed tools I've never used (AWS, OpenAI) | Stricter prompt, plus a code check that flags any tool not in my profile |
| The model guessed my pronouns ("he has experience...") | Code replaces he/she with my name |
| The model sometimes wrote in the client's voice ("We're a small shop...") | Not fixed yet. I catch it when I review. A prompt fix is on the list |
| Free APIs mostly list full-time developer jobs | Added the paste form, so the best part-time gigs still get scored and drafted |

## 6. Results

**First live run (Nov 12, 2026):**
- **162** jobs fetched from 4 APIs, **77** open to applicants in the Philippines, **5** drafts, in **36 seconds**.
- A pasted OnlineJobs.ph-style post scored **91/100** and was drafted in **16 seconds**. The post said "start your application with the word AUTOMATE", and the draft did.

**First week (Nov 13 to 19):**
- 8 daily runs, about **210** unique jobs checked.
- After day one, only **4 to 13** jobs a day were new, and **0 to 2** passed the score bar. The dedupe works: I never see the same job twice.
- Best matches scored 82 to 93: n8n developer and AI automation roles.
- Cost: **$0**.

## 7. Honest limits

- An 8B local model writes decent but sometimes generic drafts. Every draft needs a human edit.
- The free APIs lean toward full-time developer jobs. Most part-time VA gigs still come in through the paste form.
- The score bar of 45 let weak matches (like an ML engineer role at 62) fill the last slots. After the first weeks I raised it to 60 and added searches for "automation specialist" and "chatbot" roles.

## 8. What I learned

- **Split the work by what each tool is good at.** Code for anything that must be exact and repeatable, AI for writing.
- **Don't trust a small model to follow rules. Check its output.**
- **Read the terms before you automate.** Two of the biggest job sites forbid bots, and building around that shaped the whole design.
- n8n skills: sub-workflows, Code nodes, HTTP requests to public APIs, Ollama's chat API with JSON output, Google Sheets with a service account, error workflows.

## 9. What's next

- Retune the scoring after a few weeks of real applications: which good jobs scored low?
- Use the sheet's `Status`, `Applied` and `Follow-up` columns to see which kinds of jobs actually reply.
- Improve the proposal prompt and test it on 5 saved jobs, before and after.

---

[Back to the README](../README.md) · Built by Zali, a 3rd-year IT student from the Philippines. Open to part-time and freelance automation work.
