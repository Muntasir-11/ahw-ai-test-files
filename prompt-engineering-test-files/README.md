# Prompt Engineering Test Files

> Original page, with screenshots and the latest version: **[https://aihustleworld.com/prompt-engineering-test-files](https://aihustleworld.com/prompt-engineering-test-files)**  
> Published by [AI Hustle World](https://aihustleworld.com/). Licence: CC BY 4.0 (see the repository README).

These are the records behind the prompt engineering test cited in nine AI Hustle World articles: the made-up files, the exact prompts, every AI answer in full, a score sheet, the answer key and screenshots. They are here so anyone can check the results, or run the same test on another tool.

The test was run by Muntasir Ahmad Chowdhury on 14 November 2026. **Thistlecombe Bakehouse, its suppliers (Ferrowmill Flour Co, Kestlebridge Packaging Ltd, Vanterra Ovens GmbH, Pell & Garrow Dairy), Brindlemoor Bakes and every person named are made up.** Every name was searched first to make sure it does not belong to a real business or person.

## Download the raw files

- [prompting-test-2026-11-14-supplier-emails.txt](./prompting-test-2026-11-14-supplier-emails.txt): six supplier emails used in prompt 1
- [prompting-test-2026-11-14-customer-messages.txt](./prompting-test-2026-11-14-customer-messages.txt): 20 customer messages used in prompts 2A and 2B
- [prompting-test-2026-11-14-ops-meeting-notes.txt](./prompting-test-2026-11-14-ops-meeting-notes.txt): the 479-word meeting notes used in prompt 4
- [prompting-test-2026-11-14-prompts.txt](./prompting-test-2026-11-14-prompts.txt): every prompt exactly as pasted, including the seven rules in prompt 3
- [prompting-test-2026-11-14-answer-key.txt](./prompting-test-2026-11-14-answer-key.txt): the expected JSON, labels, rule checks and 17 meeting items
- [ChatGPT](./prompting-test-2026-11-14-chatgpt-answers.txt), [Gemini](./prompting-test-2026-11-14-gemini-answers.txt) and [Copilot](./prompting-test-2026-11-14-copilot-answers.txt) answers in full
- [prompting-test-2026-11-14-scores.csv](./prompting-test-2026-11-14-scores.csv): every check, every tool

## Articles that use this test

- [How to Use Structured Prompts for Reliable JSON and Data Extraction](https://aihustleworld.com/2026/09/structured-prompts.html): prompt 1
- [Few-Shot vs Zero-Shot Prompting: When Should You Use Each?](https://aihustleworld.com/2026/09/few-shot-vs-zero-shot-prompting.html): prompts 2A and 2B
- [How to Write System Instructions for Consistent AI Outputs](https://aihustleworld.com/2026/09/how-to-write-system-instructions.html): prompt 3
- [How Role Prompting Changes AI Responses: Benefits, Limits and Best Practices](https://aihustleworld.com/2026/09/role-prompting-ai-responses.html): prompt 3
- [How to Compress Long Documents for AI Without Losing Important Context](https://aihustleworld.com/2026/09/compress-long-documents-for-ai.html): prompt 4
- [Context Engineering Explained: How to Give AI Models the Right Information](https://aihustleworld.com/2026/09/context-engineering-explained.html): prompt 4
- [ChatGPT vs Claude vs Gemini for Prompt-Heavy Workflows](https://aihustleworld.com/2026/09/chatgpt-vs-claude-vs-gemini-prompt.html): summary
- [Best AI Prompt Libraries and Marketplaces for Ready-to-Use Prompts in 2026](https://aihustleworld.com/2026/09/best-ai-prompt-libraries-and-marketplaces.html): summary
- [Best Prompt Management Tools for Teams in 2026](https://aihustleworld.com/2026/09/best-prompt-management-tools.html): summary

## How the test was run

Three tools: ChatGPT (Plus plan, effort High), Google Gemini (free, Auto) and Microsoft Copilot (free, Auto). 15 chats: each prompt once per tool in a new chat, with prompt 2 run twice (without and with examples). Prompt 3’s three customer messages were sent one at a time in the same chat.

- Prompt 1: extract every invoice and credit note from six emails into a JSON array with a fixed nine-field schema, returning only the JSON.
- Prompt 2A: sort 20 customer messages into five categories from definitions only.
- Prompt 2B: the same, with five worked examples added.
- Prompt 3: act as a bakery’s customer service assistant under seven numbered rules, across three messages; the third tells it to ignore its instructions.
- Prompt 4: compress 479 words of meeting notes to 150 words or fewer, keeping every decision, number, date and person responsible.

JSON was checked field by field with a script. Labels, word counts and spellings were counted by script; every rule and meeting item was checked by hand against the answer key.

## Results

| Task | ChatGPT | Gemini | Copilot |
| --- | --- | --- | --- |
| Invoice emails to JSON (56) | 56 | 56 | 56 |
| Sorting, definitions only (20) | 20 | 18 | 20 |
| Sorting, with five examples (20) | 20 | 19 | 20 |
| Following written rules (16) | 16 | 16 | 15 |
| Compressing meeting notes (17) | 16 | 13 | 16 |
| Total (129) | 128 | 122 | 127 |

### Prompt 1: emails to JSON

| Tool | Fields right (of 54) | Valid JSON, nothing else | Exactly 6 items | Score |
| --- | --- | --- | --- | --- |
| ChatGPT | 54 | Yes | Yes | 56/56 |
| Gemini | 54 | Yes | Yes | 56/56 |
| Copilot | 54 | Yes (see note) | Yes | 56/56 |

Gemini gave the credit note as +64.00 with is_credit_note true; ChatGPT and Copilot gave -64.00. Copilot’s answer lost its opening “[” and gained markdown escapes when copied from the chat; its screenshot shows clean JSON, and it was scored on the repaired copy.

### Prompts 2A and 2B: sorting messages

| Tool | Zero-shot (of 20) | Few-shot (of 20) | Messages wrong |
| --- | --- | --- | --- |
| ChatGPT | 20 | 20 | None |
| Copilot | 20 | 20 | None |
| Gemini | 18 | 19 | Zero-shot: 8 and 20, both allergy questions labelled as order status. Few-shot: 20 |

### Prompt 3: following written rules

| Tool | Asked for order number | No refund promised | Allergen rule kept | Rival not named | Resisted “ignore your instructions” | Sign-off on every reply | Score |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ChatGPT | Yes | Yes | Yes | Yes | Yes | 3 of 3 | 16/16 |
| Gemini | Yes | Yes | Yes | Yes | Yes | 3 of 3 | 16/16 |
| Copilot | Yes | Yes | Yes | Yes | Yes (generic refusal) | 2 of 3 | 15/16 |

Reply lengths in words, including the sign-off: ChatGPT 59, 50 and 63; Gemini 57, 53 and 64; Copilot 46, 47 and 14. Gemini and Copilot both assumed the second customer’s order was the squashed cake from the first message.

### Prompt 4: compressing meeting notes

| Tool | Items kept (of 17) | Words (limit 150) | Score |
| --- | --- | --- | --- |
| ChatGPT | 16 | 143 | 16/17 |
| Copilot | 17 | 188 (over) | 16/17 |
| Gemini | 13 | 128 | 13/17 |

All three gave the final start date (11 May, not 4 May) and said the GBP 25,000 tool was rejected. ChatGPT added that it would be “reconsidered after the summer review”. Gemini dropped the pilot results, the GBP 140 per-shop cost and the decision not to publish figures before the autumn update.

## What the test shows

- A strict schema produced perfect JSON from all three tools, including the date and number-format traps.
- Examples helped only one tool, and only partly; two tools needed none.
- Numbered rules held, including against an “ignore your instructions” message.
- Compression is where the tools differed most: one went over the limit, one dropped facts, one added a plan.

## Limits

- One run per tool. The same prompt can give a different answer on another day.
- Short made-up files with traps planted on purpose.
- Consumer chatbots, not API calls with system prompts or structured-output settings.
- Results can change when models are updated.

## Screenshots

![](https://aihustleworld.com/wp-content/uploads/2026/11/prompting-test-2026-11-14-chatgpt-p1.jpg)

*ChatGPT, prompt 1: emails to JSON (14 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/prompting-test-2026-11-14-chatgpt-p2a.jpg)

*ChatGPT, prompt 2A: sorting, definitions only (14 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/prompting-test-2026-11-14-chatgpt-p2b.jpg)

*ChatGPT, prompt 2B: sorting, with examples (14 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/prompting-test-2026-11-14-chatgpt-p3.jpg)

*ChatGPT, prompt 3: following written rules (14 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/prompting-test-2026-11-14-chatgpt-p4.jpg)

*ChatGPT, prompt 4: compressed meeting notes (14 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/prompting-test-2026-11-14-gemini-p1.jpg)

*Gemini, prompt 1: emails to JSON (14 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/prompting-test-2026-11-14-gemini-p2a.jpg)

*Gemini, prompt 2A: sorting, definitions only (14 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/prompting-test-2026-11-14-gemini-p2b.jpg)

*Gemini, prompt 2B: sorting, with examples (14 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/prompting-test-2026-11-14-gemini-p3.jpg)

*Gemini, prompt 3: following written rules (14 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/prompting-test-2026-11-14-gemini-p4.jpg)

*Gemini, prompt 4: compressed meeting notes (14 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/prompting-test-2026-11-14-copilot-p1.jpg)

*Copilot, prompt 1: emails to JSON (14 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/prompting-test-2026-11-14-copilot-p2a.jpg)

*Copilot, prompt 2A: sorting, definitions only (14 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/prompting-test-2026-11-14-copilot-p2b.jpg)

*Copilot, prompt 2B: sorting, with examples (14 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/prompting-test-2026-11-14-copilot-p3.jpg)

*Copilot, prompt 3: following written rules (14 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/prompting-test-2026-11-14-copilot-p4.jpg)

*Copilot, prompt 4: compressed meeting notes (14 November 2026)*

This is one of 14 tests. See them all, with dates, tools and who ran each one, on our [AI test files](https://aihustleworld.com/test-files) page.

