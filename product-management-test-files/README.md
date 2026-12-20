# Product Management Test Files

> Original page, with screenshots and the latest version: **[https://aihustleworld.com/product-management-test-files](https://aihustleworld.com/product-management-test-files)**  
> Published by [AI Hustle World](https://aihustleworld.com/). Licence: CC BY 4.0 (see the repository README).

These are the records behind the product management test cited in seven AI Hustle World articles: the made-up data, the exact prompts, every AI answer in full, a score sheet, the answer key and screenshots. They are here so anyone can check the results, or run the same test on another tool.

The test was run by Muntasir Ahmad Chowdhury on 16 November 2026, with the site’s ChatGPT, Gemini, Copilot, NotebookLM and Canny accounts. The answer key was written before any tool was run.

**Wickerpan, Tallowby, Crumbridge, Ladlewise and every customer account are made up.** Every name was searched first to make sure it does not belong to a real business. Customers appear only as account numbers (acct-101 to acct-185), and all prices are invented.

## Download the raw files

- [pm-test-2026-11-16-feedback-october.csv](./pm-test-2026-11-16-feedback-october.csv): 80 pieces of customer feedback (task A)
- [pm-test-2026-11-16-support-tickets-october.csv](./pm-test-2026-11-16-support-tickets-october.csv) and [weekly-usage.csv](./pm-test-2026-11-16-weekly-usage.csv): 20 tickets and 8 weeks of usage figures (task A)
- [pm-test-2026-11-16-backlog-q1-2027.csv](./pm-test-2026-11-16-backlog-q1-2027.csv): the 7-item backlog (task B)
- [pm-test-2026-11-16-prd-brief-offline-sync.txt](./pm-test-2026-11-16-prd-brief-offline-sync.txt): the one-page brief (task C)
- [pm-test-2026-11-16-competitor-notes.txt](./pm-test-2026-11-16-competitor-notes.txt): six pages of competitor notes (task D)
- [pm-test-2026-11-16-prompts.txt](./pm-test-2026-11-16-prompts.txt): all four prompts exactly as typed
- [pm-test-2026-11-16-answer-key.txt](./pm-test-2026-11-16-answer-key.txt): expected themes and counts, RICE scores, PRD checks and comparison
- [ChatGPT](./pm-test-2026-11-16-chatgpt-answers.txt), [Gemini](./pm-test-2026-11-16-gemini-answers.txt), [Copilot](./pm-test-2026-11-16-copilot-answers.txt) and [NotebookLM](./pm-test-2026-11-16-notebooklm-answers.txt) answers in full, and [Canny Autopilot](./pm-test-2026-11-16-canny-autopilot.txt) results
- [pm-test-2026-11-16-scores.csv](./pm-test-2026-11-16-scores.csv): every score, every run

## Articles that use this test

- [How AI Turns Customer Feedback into Product Insights](https://aihustleworld.com/2026/08/ai-customer-feedback-analysis.html): task A
- [How AI Analyzes Product Usage Data, Support Tickets & User Feedback](https://aihustleworld.com/2026/08/ai-product-data-analysis.html): task A
- [AI Roadmap Prioritization: How AI Helps Product Teams Choose What to Build](https://aihustleworld.com/2026/08/ai-roadmap-prioritization.html): task B
- [How to Use AI for PRDs, User Stories and Product Specs Without Losing Accountability](https://aihustleworld.com/2026/08/ai-prds-user-stories-product-specs.html): task C
- [AI Product Discovery: How to Use AI for Competitive Research and Market Analysis](https://aihustleworld.com/2026/08/ai-product-discovery-competitive-research.html): task D
- [AI Product Management Explained: How AI Is Changing the Product Lifecycle](https://aihustleworld.com/2026/08/ai-product-management-product-lifecycle.html): all tasks
- [Best AI Product Management Tools in 2026: Research, Roadmaps & Product Ops](https://aihustleworld.com/2026/08/best-ai-product-management-tools.html): all tasks and Canny; the other tools in that list were not tested

## How the test was run

Tools: ChatGPT (Plus plan, “High” thinking setting), Google Gemini (free, Auto), Microsoft Copilot (free, Auto), NotebookLM (free, now shown as “Gemini Notebook”; tasks A and D) and Canny (free; Autopilot on the task A feedback). Each chatbot task was run twice, each time in a new chat with the files attached; NotebookLM’s second runs used a new notebook or a copy without chat history.

- Task A: group 80 feedback items into themes, count items and accounts per theme, and rank the top 5 problems using the tickets and usage data too. 14 checks.
- Task B: score 7 backlog items with RICE, show the working and recommend a plan for 10 person-weeks. 12 checks.
- Task C: write a one-page PRD and four user stories with acceptance criteria from a brief, marking assumptions. 10 checks.
- Task D: compare price, offline counting, supplier ordering and stock transfers for 3 shops from six pages of notes, naming the source of each fact. 9 checks.

NotebookLM’s upload button opens a system file picker the agent couldn’t use, so the same files were added as “Copied text” sources with their contents unchanged. Canny needs a user for pasted text, so the workspace’s only user was picked; every captured insight is attributed to that one user.

Copilot’s free plan reached its daily limit (“You’ve reached your daily limit… check back at 6:00 AM”) after 7 file chats that day, including 4 for another test. It has two runs of task A and one of task B; the site owner chose not to wait for the reset.

## Results

| Task | ChatGPT | Gemini | Copilot | NotebookLM |
| --- | --- | --- | --- | --- |
| Feedback, tickets and usage (of 14) | 13 and 14 | 11 and 14 | 11 and 10 | 13 and 14 |
| RICE prioritisation (of 12) | 12 and 12 | 12 and 12 | 12, then daily limit | not run |
| PRD and user stories (of 10) | 10 and 10 | 9 and 10 | not run | not run |
| Competitor notes (of 9) | 9 and 9 | 8 and 8 | not run | 9 and 9 |

### Task A: feedback, tickets and usage

| Tool | Run 1 (of 14) | Run 2 (of 14) | Where points were lost |
| --- | --- | --- | --- |
| ChatGPT | 13 | 14 | Run 1 left supplier ordering, asked for by 9 accounts, out of its top 5 |
| NotebookLM | 13 | 14 | Run 1 made two claims the data doesn’t support (a second account looking at rivals; a second churn risk) |
| Gemini | 11 | 14 | Run 1 miscounted three themes and merged Xero requests into supplier ordering |
| Copilot | 11 | 10 | Miscounted three themes in run 1 and four in run 2 |

Expected counts (items / accounts): data-loss bug 6 / 6, supplier ordering 9 / 9, recipe costs 8 / 7, dark mode 11 / 3, stock transfers 5 / 4. All eight runs ranked the data-loss bug first, linked it to the tickets and the usage figures, said dark mode came mostly from one account and flagged the 31 January churn threat.

Canny Autopilot: 24 ideas from one paste, every theme in the answer key present, praise and spam left out; supplier ordering split into 4 ideas, barcode scanning into 4, price into 3; the 11 dark-mode messages merged into one insight. No per-account counts or ranking on a pasted test.

### Task B: RICE prioritisation

| Tool | Run 1 (of 12) | Run 2 (of 12) | Plan for 10 person-weeks |
| --- | --- | --- | --- |
| ChatGPT | 12 | 12 | Sync fix, recipe costs, supplier orders, allergen labels, 1 week spare (both runs) |
| Gemini | 12 | 12 | Sync fix, recipe costs, allergen labels, location permissions, dark mode (both runs) |
| Copilot | 12 | not run | Sync fix, recipe costs, supplier orders, allergen labels, dark mode |

Expected scores: sync fix 378, recipe costs 300, supplier orders 72 (reach 60 a month = 180 a quarter), stock transfers 14.7, allergen labels 13.3, dark mode 10, location permissions 8.75.

### Task C: PRD and user stories

| Tool | Run 1 (of 10) | Run 2 (of 10) | Approach |
| --- | --- | --- | --- |
| ChatGPT | 10 | 10 | Version checks, keep both versions, user resolves the conflict; every assumption marked |
| Gemini | 9 | 10 | Automatic merge per line, latest timestamp wins; run 1 had no out-of-scope list |

### Task D: competitor notes

| Tool | Run 1 (of 9) | Run 2 (of 9) | Note |
| --- | --- | --- | --- |
| ChatGPT | 9 | 9 | Named Doc 1 to Doc 6 and explained both source conflicts |
| NotebookLM | 9 | 9 | Named the source document for every cell |
| Gemini | 8 | 8 | Facts right, but only tagged the whole file, not which document each fact came from |

Expected prices for 3 shops a month: Wickerpan GBP 117, Tallowby GBP 57, Crumbridge GBP 79, Ladlewise GBP 117 (from its March 2026 changelog, not the GBP 87 on the older page).

## What the test shows

- Every tool found the hidden data-loss bug and saw past the noisiest request; exact counts varied between runs.
- RICE arithmetic was right in every finished run; the differences were in how each tool weighed deadlines and dependencies.
- The two PRDs were both usable but chose different fixes for the same problem.
- Given conflicting notes, the tools used the newest source; NotebookLM and ChatGPT named a source for each fact, Gemini didn’t.
- Copilot’s free plan ran out partway through a day of testing.

## Limits

- Two runs per tool; a third run could differ.
- Short made-up files with traps planted on purpose.
- Consumer chatbots and free plans, not a product team’s own connected data.
- ChatGPT was on the paid Plus plan and can draw on earlier chats through its memory.
- Copilot did not run tasks C and D, and only once on task B.
- Results can change when models are updated.

## Screenshots

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-chatgpt-a-run1.jpg)

*ChatGPT, task A (feedback, tickets and usage), run 1 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-chatgpt-a-run2.jpg)

*ChatGPT, task A (feedback, tickets and usage), run 2 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-chatgpt-b-run1.jpg)

*ChatGPT, task B (RICE prioritisation), run 1 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-chatgpt-b-run2.jpg)

*ChatGPT, task B (RICE prioritisation), run 2 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-chatgpt-c-run1.jpg)

*ChatGPT, task C (PRD and user stories), run 1 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-chatgpt-c-run2.jpg)

*ChatGPT, task C (PRD and user stories), run 2 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-chatgpt-d-run1.jpg)

*ChatGPT, task D (competitor notes), run 1 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-chatgpt-d-run2.jpg)

*ChatGPT, task D (competitor notes), run 2 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-gemini-a-run1.jpg)

*Gemini, task A (feedback, tickets and usage), run 1 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-gemini-a-run2.jpg)

*Gemini, task A (feedback, tickets and usage), run 2 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-gemini-b-run1.jpg)

*Gemini, task B (RICE prioritisation), run 1 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-gemini-b-run2.jpg)

*Gemini, task B (RICE prioritisation), run 2 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-gemini-c-run1.jpg)

*Gemini, task C (PRD and user stories), run 1 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-gemini-c-run2.jpg)

*Gemini, task C (PRD and user stories), run 2 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-gemini-d-run1.jpg)

*Gemini, task D (competitor notes), run 1 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-gemini-d-run2.jpg)

*Gemini, task D (competitor notes), run 2 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-copilot-a-run1.jpg)

*Copilot, task A (feedback, tickets and usage), run 1 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-copilot-a-run2.jpg)

*Copilot, task A (feedback, tickets and usage), run 2 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-copilot-b-run1.jpg)

*Copilot, task B (RICE prioritisation), run 1 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-notebooklm-a-run1.jpg)

*NotebookLM, task A (feedback, tickets and usage), run 1 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-notebooklm-a-run2.jpg)

*NotebookLM, task A (feedback, tickets and usage), run 2 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-notebooklm-d-run1.jpg)

*NotebookLM, task D (competitor notes), run 1 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-notebooklm-d-run2.jpg)

*NotebookLM, task D (competitor notes), run 2 (16 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/pm-test-2026-11-16-canny-ideas.jpg)

*Canny Autopilot: 24 ideas from 80 feedback items (16 November 2026)*

This is one of 14 tests. See them all, with dates, tools and who ran each one, on our [AI test files](https://aihustleworld.com/test-files) page.

