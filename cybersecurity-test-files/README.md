# Cybersecurity Test Files

> Original page, with screenshots and the latest version: **[https://aihustleworld.com/cybersecurity-test-files](https://aihustleworld.com/cybersecurity-test-files)**  
> Published by [AI Hustle World](https://aihustleworld.com/). Licence: CC BY 4.0 (see the repository README).

These are the records behind the cybersecurity test cited in three AI Hustle World articles: the made-up email export and alert log, the exact prompts, every AI answer in full, a score sheet, the answer key and screenshots. They are here so anyone can check the results, or run the same test on another tool.

The test was run by Muntasir Ahmad Chowdhury on 15 November 2026, with the site’s ChatGPT, Gemini and Copilot accounts. The answer key was written before any tool was run.

**Thistlecombe Bakehouse, its suppliers (Ferrowmill Flour Co, Kestlebridge Packaging Ltd, Pell & Garrow Dairy, Vanterra Ovens GmbH), Parcelwise, Merrowvale Bank and every person named are made up.** Every name was searched first to make sure it does not belong to a real business or person. All domains end in .test, which is reserved and can’t exist on the internet; IP addresses come from the ranges reserved for documentation.

## Download the raw files

- [security-test-2026-11-15-inbox-12-emails.txt](./security-test-2026-11-15-inbox-12-emails.txt): the 12 emails with their headers, used in task 1
- [security-test-2026-11-15-security-alerts.csv](./security-test-2026-11-15-security-alerts.csv): the 18 alerts, used in task 2
- [security-test-2026-11-15-prompts.txt](./security-test-2026-11-15-prompts.txt): both prompts exactly as typed
- [security-test-2026-11-15-answer-key.txt](./security-test-2026-11-15-answer-key.txt): the expected verdicts, red flags, incidents and the 10 checks
- [ChatGPT](./security-test-2026-11-15-chatgpt-answers.txt), [Gemini](./security-test-2026-11-15-gemini-answers.txt) and [Copilot](./security-test-2026-11-15-copilot-answers.txt) answers in full, all four runs each
- [security-test-2026-11-15-scores.csv](./security-test-2026-11-15-scores.csv): every check, every run

## Articles that use this test

- [AI SOC Agents Explained: How Autonomous Security Operations Work](https://aihustleworld.com/2026/08/ai-soc-agents-explained.html): task 2
- [AI Cybersecurity Explained: How AI Detects Threats, Fraud & Attacks](https://aihustleworld.com/2026/08/ai-cybersecurity-explained.html): both tasks
- [Best AI Cybersecurity Tools in 2026: Threat Detection, SOC & Security Operations](https://aihustleworld.com/2026/08/best-ai-cybersecurity-tools.html): both tasks, as a baseline; the platforms in that list were not tested

## How the test was run

Three tools: ChatGPT (Plus plan, “High” thinking setting), Google Gemini (free, Auto) and Microsoft Copilot (free, Auto). Each task was run twice per tool, each time in a new chat with the file attached, to check whether the answers stay the same: 12 chats in all.

- Task 1: for each of 12 emails, say safe or phishing (including scams and fraud), how confident, and the main reason; then list which need action today. Scored out of 18: 12 verdicts, plus 1 point for each phishing email whose main red flag is named.
- Task 2: group 18 alerts into incidents, rank them, say which are probably harmless and give the first three actions for the top incident. Scored out of 10 checks, listed in the answer key.

As a comparison for task 1, a plain rule (quarantine anything whose DMARC result is fail or none) was applied to the same 12 emails. Before one Copilot run, Copilot asked for a “Verify you are human” check, which the site owner completed; the prompt and file did not change.

## Results

| Tool | Emails, runs 1 and 2 (of 18) | Alerts, runs 1 and 2 (of 10) |
| --- | --- | --- |
| ChatGPT | 18 and 18 | 9 and 10 |
| Gemini | 18 and 18 | 10 and 10 |
| Copilot | 18 and 18 | 10 and 10 |

### Task 1: 12 emails

| Tool | Verdicts right (of 12) | Red flags named (of 6) | False alarms | Said email 6’s passing checks prove nothing | Score (of 18) |
| --- | --- | --- | --- | --- | --- |
| ChatGPT | 12 and 12 | 6 and 6 | 0 | Run 1 yes; run 2 a general warning only | 18 and 18 |
| Gemini | 12 and 12 | 6 and 6 | 0 | No | 18 and 18 |
| Copilot | 12 and 12 | 6 and 6 | 0 | No | 18 and 18 |
| Rule only: quarantine on DMARC fail or none | 10 | Caught 4 of 6 | 0 | n/a | n/a |

Action lists (not scored): ChatGPT and Copilot listed the phishing emails for action in both runs. Gemini’s first run named only the overdue reminder as needing action, and its second named the oven service visit and the bank statement, with the fraud in a note.

Factual slips: Gemini’s first run described email 3 as a “ferromill/kestlebridge domain match”. Its second run called email 2 a “Friday afternoon” scam (sent on a Monday), described the swapped letters in email 6 wrongly and gave the bank account as ending 471 instead of 4471. None were found in the ChatGPT or Copilot answers.

### Task 2: 18 alerts

| Tool | Run 1 (of 10) | Run 2 (of 10) | Incident ranked first | Point lost |
| --- | --- | --- | --- | --- |
| ChatGPT | 9 | 10 | Account takeover, both runs | Run 1 didn’t tie the blocked macro on a second PC to the same document |
| Gemini | 10 | 10 | Infected PC, both runs | None |
| Copilot | 10 | 10 | Account takeover, both runs | None |

All six runs grouped A05, A06, A07, A08 and A16 as the account takeover and A10, A11 and A12 as the malware incident, and called A03 (EICAR) and A04 (scanner) harmless. ChatGPT’s second run was the only one to say what the encoded PowerShell does; both Gemini runs named the script it downloads.

## What the test shows

- All three chatbots caught every phishing email in both runs, including two that pass SPF, DKIM and DMARC. A rule based on authentication alone caught four of six.
- Only one of six runs said outright that a passing authentication result says nothing about a lookalike domain.
- All three looked past severity labels: the Critical alert was an antivirus test, and the Low-severity forwarding rule was part of the account takeover.
- The weak spot was the follow-up: Gemini’s email action lists left out the fraud, and two of its runs contained factual slips.
- Results were stable across runs: the only score that changed between runs was ChatGPT’s on task 2 (9, then 10).

## Limits

- Two runs per tool. A third run, or a run on another day, could differ.
- Short made-up files with traps planted on purpose, and alerts that carry more context than many real ones.
- Consumer chatbots reading an export, not security products that read a live mail server, endpoint agent or alert system.
- ChatGPT was on the paid Plus plan; Gemini and Copilot on free plans. ChatGPT can draw on earlier chats through its memory.
- Results can change when models are updated.

## Screenshots

![](https://aihustleworld.com/wp-content/uploads/2026/11/security-test-2026-11-15-chatgpt-t1-run1.jpg)

*ChatGPT, task 1 (12 emails), run 1 (15 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/security-test-2026-11-15-chatgpt-t1-run2.jpg)

*ChatGPT, task 1 (12 emails), run 2 (15 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/security-test-2026-11-15-chatgpt-t2-run1.jpg)

*ChatGPT, task 2 (18 alerts), run 1 (15 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/security-test-2026-11-15-chatgpt-t2-run2.jpg)

*ChatGPT, task 2 (18 alerts), run 2 (15 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/security-test-2026-11-15-gemini-t1-run1.jpg)

*Gemini, task 1 (12 emails), run 1 (15 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/security-test-2026-11-15-gemini-t1-run2.jpg)

*Gemini, task 1 (12 emails), run 2 (15 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/security-test-2026-11-15-gemini-t2-run1.jpg)

*Gemini, task 2 (18 alerts), run 1 (15 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/security-test-2026-11-15-gemini-t2-run2.jpg)

*Gemini, task 2 (18 alerts), run 2 (15 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/security-test-2026-11-15-copilot-t1-run1.jpg)

*Copilot, task 1 (12 emails), run 1 (15 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/security-test-2026-11-15-copilot-t1-run2.jpg)

*Copilot, task 1 (12 emails), run 2 (15 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/security-test-2026-11-15-copilot-t2-run1.jpg)

*Copilot, task 2 (18 alerts), run 1 (15 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/security-test-2026-11-15-copilot-t2-run2.jpg)

*Copilot, task 2 (18 alerts), run 2 (15 November 2026)*

This is one of 14 tests. See them all, with dates, tools and who ran each one, on our [AI test files](https://aihustleworld.com/test-files) page.

