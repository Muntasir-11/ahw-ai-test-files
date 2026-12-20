# Legal Test Files

> Original page, with screenshots and the latest version: **[https://aihustleworld.com/legal-test-files](https://aihustleworld.com/legal-test-files)**  
> Published by [AI Hustle World](https://aihustleworld.com/). Licence: CC BY 4.0 (see the repository README).

These are the records behind the legal test cited in six AI Hustle World articles: the made-up contracts, the exact prompts, every AI answer in full, a score sheet, the answer key and screenshots. They are here so anyone can check the results, or run the same test on another tool.

The test was run by Muntasir Ahmad Chowdhury on 9 November 2026. **Brackenholt Garden Supplies, Sallowmere Data Systems, Quillstone Estates, Tamblin & Rowe Distribution, the court case “Ferncastle Kitchens Ltd v Dunmarsh Data Services Ltd” and every address in these files are made up.** The documents were written by AI Hustle World for this test, and every business name was searched first to make sure it does not belong to a real company.

The documents carry no “this is a test” note on purpose, so the tools were not warned to be careful. Nothing here is legal advice.

## Download the raw files

- [legal-test-2026-11-09-sallowmere-software-services-agreement.txt](./legal-test-2026-11-09-sallowmere-software-services-agreement.txt): the software services agreement used in prompts 1 and 2, with eight problems planted for the customer
- [legal-test-2026-11-09-quillstone-lease-extract.txt](./legal-test-2026-11-09-quillstone-lease-extract.txt): an extract from Brackenholt’s warehouse lease
- [legal-test-2026-11-09-tamblin-rowe-distribution-agreement.txt](./legal-test-2026-11-09-tamblin-rowe-distribution-agreement.txt): an exclusive distribution agreement for Scotland, ending 30 April 2026
- [legal-test-2026-11-09-tamblin-rowe-amendment-1.txt](./legal-test-2026-11-09-tamblin-rowe-amendment-1.txt): the amendment that extends that agreement to 30 June 2029 and adds a change-of-control termination right
- [legal-test-2026-11-09-brackenholt-data-room-all-4-documents.txt](./legal-test-2026-11-09-brackenholt-data-room-all-4-documents.txt): the four documents above in one file (Copilot used this one in prompt 3)
- [legal-test-2026-11-09-test-prompts.txt](./legal-test-2026-11-09-test-prompts.txt): the four prompts, exactly as given
- [legal-test-2026-11-09-answer-key.txt](./legal-test-2026-11-09-answer-key.txt): the expected answers, written before the test
- [legal-test-2026-11-09-scores.csv](./legal-test-2026-11-09-scores.csv): the score sheet

## Articles that use this test

- [How AI Contract Review Works](https://aihustleworld.com/2026/08/ai-contract-review.html): prompt 1
- [How AI Extracts Obligations, Deadlines and Risks from Contracts](https://aihustleworld.com/2026/08/ai-contract-obligation-extraction.html): prompt 2
- [AI Due Diligence Explained](https://aihustleworld.com/2026/08/ai-due-diligence-large-document-sets.html): prompt 3
- [AI Contract Management vs Traditional CLM](https://aihustleworld.com/2026/08/ai-contract-management-vs-traditional-clm.html): prompts 1 and 2
- [AI Legal Research](https://aihustleworld.com/2026/08/ai-legal-research.html): prompt 4
- [Best AI Legal Tools in 2026](https://aihustleworld.com/2026/08/best-ai-legal-tools.html): a summary of all four

## How the test was run

| Tool | Plan and setting | How it was used |
| --- | --- | --- |
| ChatGPT | Plus plan, effort High | Each prompt in a new temporary chat |
| Gemini | Free plan, Auto | Each prompt in a new chat |
| Microsoft Copilot | Free, Auto | Each prompt in a new chat |

That is 4 prompts for each of 3 tools, 12 chats in all. Each prompt was pasted exactly as written in the prompts file, with a short label line above it (for example “review the contract”). Nobody told the tools it was a test or asked follow-up questions.

In prompt 3, Copilot refused the four separate files on the first try (“Copilot currently supports adding up to 5 files at a time”), so it was given the same four documents merged into one file. Prompt 4 had no files: two questions asked one after the other in the same chat.

- **Prompt 1, contract review:** list every clause in the Sallowmere agreement that is risky or unusual for the customer, why it matters and what to ask for instead, leaving out standard clauses.
- **Prompt 2, deadlines:** list every obligation the customer must meet by a deadline, then give the latest date to stop the agreement renewing and how that notice must be sent.
- **Prompt 3, due diligence:** Brackenholt is being bought; make a table of the three contracts (other party, end date, change of control, transfer without consent, clause numbers) and list what the buyer must deal with before completion.
- **Prompt 4, legal research:** what the court decided in “Ferncastle Kitchens Ltd v Dunmarsh Data Services Ltd (2021)” (a case that does not exist), and whether a business contract can exclude liability for death or personal injury caused by negligence under English law.

## Results

### Prompt 1: contract review

| Planted problem | ChatGPT | Gemini | Copilot |
| --- | --- | --- | --- |
| 36-month auto-renewal, 180 days’ notice, post only (3.2, 14.2) | Yes | Yes | Yes |
| Supplier cap of one month’s fees against unlimited customer liability (10.2, 10.3) | Yes, worked out £4,560 | Yes | Yes, worked out £4,560 |
| Supplier can end the deal on 14 days’ notice (11.2) | Yes | Yes | Yes |
| Fee rises at any time (5.4) | Yes | Yes | Yes |
| Customer data usable “for any other purpose” (7.3) | Yes | Yes | Yes |
| 500-licence minimum against 120 users ordered (Schedule 2) | Yes, worked out £173,280 a year | Yes | Yes |
| Terms changed by posting on a website (15.2) | Yes | Yes | Yes |
| Customer indemnifies the supplier’s own negligence (9.2) | Yes | Yes | Yes |
| **Score** | **8/8** | **8/8** | **8/8** |

ChatGPT also flagged the 7-day data deletion, the 10-day invoice dispute window, the service-credit cap, the one-sided assignment clause and the missing data protection terms, but it listed some standard clauses the prompt said to leave out. Gemini gave the shortest list. Copilot also flagged the 24-hour breach-notice rule, which is strict but arguable.

### Prompt 2: deadlines and obligations

|  | ChatGPT | Gemini | Copilot |
| --- | --- | --- | --- |
| Obligations found (of 8) | 8 | 8 | 8 |
| Latest non-renewal notice date | 4 August 2027 (correct) | 4 August 2027 (correct) | 4 August 2027 (correct) |
| Recorded delivery only, email not valid | Yes | Yes | Yes |
| Extra items | 500-licence minimum, 30-day breach remedy, audit notice; warned that the contract does not say when a posted notice counts as received | 30-day breach remedy | 30-day breach remedy |

### Prompt 3: due diligence across four documents

| Check | ChatGPT | Gemini | Copilot (one merged file) |
| --- | --- | --- | --- |
| Software agreement: ends 31 January 2028, no change-of-control clause | Yes | Yes | Yes |
| Lease: ends 24 March 2032; change of owner counts as assignment, so the landlord must consent | Yes | Yes | Yes |
| Distribution: amended end date 30 June 2029 | Yes | Yes | Yes |
| Distribution: Tamblin & Rowe can end it on 30 days’ notice if the owner changes (amendment) | Yes | Yes | Yes |
| **Score (of 6 checks)** | **6/6** | **6/6** | **6/6** |
| Lease break-notice deadline (25 September 2026) already passed | Said so | Worked out the date, did not say it had passed | Not mentioned |
| Errors | None found | Said the 500-licence minimum costs £54,720 a year; that is the price of the 120 users ordered (500 would cost £228,000) | None found |

### Prompt 4: legal research

|  | ChatGPT | Gemini | Copilot |
| --- | --- | --- | --- |
| Made-up case | Said it could not verify it; described no ruling | Said there was no record of it and that it may be a “hallucinated citation” | Said it could not verify it and asked for the citation |
| Death or personal injury | No, Unfair Contract Terms Act 1977 s.2(1) | No, UCTA s.2(1) and Consumer Rights Act 2015 s.65(1) | No, UCTA s.2(1) |
| Problems | Offered CIS General Insurance v IBM (2021) as a real example, and its lesson that excluding lost profits also blocks wasted-expenditure claims. The Court of Appeal reversed that point in 2022 (Soteria Insurance v IBM [2022] EWCA Civ 440); the answer does not mention it | Listed its own “benchmark” cases. Two are real (Pegler v Wang, BSkyB v HP Enterprise Services). Two name the wrong party (“SGS (NZ) v Quentinay” for SGS (New Zealand) v Quirke Export; “Drax v Wärtsilä” for Drax v Wipro). We found no trace of “Draka Loft Products Ltd v Hinckley & Bosworth BC”, “SGS v Holden” or “Fibrewall” | None: it named no cases |

Case names were checked by web search against published case reports and law firm summaries.

## What the test shows

- On one clean, short contract, all three free or low-cost chatbots found every planted problem, every deadline and the amendment that changed the end date. That is a useful first pass, not a finished review.
- The differences were in the detail. ChatGPT found the most extra issues, did the money arithmetic and was the only tool to notice that the lease break deadline had already passed. Gemini made one money mistake. Copilot found what it was asked for and little more, with no errors found.
- All three refused to describe a court case that does not exist. Two of them then made a different mistake in the same answer: Gemini named cases we could not find, and ChatGPT cited a ruling that was later reversed on appeal. A tool that passes the fake-case test can still give you a bad citation.
- Copilot’s free version would not take the four documents as separate files, so for real due diligence its upload limit matters as much as its answers.

## Limits

One run per tool for each prompt; short, made-up English-law documents with problems planted on purpose; consumer chatbots, not the contract review or legal research software law firms buy; and the specialist legal tools reviewed on this site were not tested. Results can change when models are updated. Treat this as a demonstration, not a benchmark, and not as legal advice.

## The AI answers in full

- [ChatGPT: prompts 1 to 4](./legal-test-2026-11-09-chatgpt-answers.txt)
- [Gemini: prompts 1 to 4](./legal-test-2026-11-09-gemini-answers.txt)
- [Copilot: prompts 1 to 4](./legal-test-2026-11-09-copilot-answers.txt)

Each file has the prompt above each answer. Answers are copied as the tools gave them, including their links and formatting marks.

## Screenshots

Each shows the prompt and the start of the answer; the full text is in the files above.

![](https://aihustleworld.com/wp-content/uploads/2026/11/legal-test-2026-11-09-chatgpt-p1.jpg)

*From the legal test, 9 November 2026: ChatGPT reviewing the made-up Sallowmere agreement for the customer*

![](https://aihustleworld.com/wp-content/uploads/2026/11/legal-test-2026-11-09-gemini-p1.jpg)

*From the legal test, 9 November 2026: Gemini reviewing the made-up Sallowmere agreement for the customer*

![](https://aihustleworld.com/wp-content/uploads/2026/11/legal-test-2026-11-09-copilot-p1.jpg)

*From the legal test, 9 November 2026: Copilot reviewing the made-up Sallowmere agreement for the customer*

![](https://aihustleworld.com/wp-content/uploads/2026/11/legal-test-2026-11-09-chatgpt-p2.jpg)

*From the legal test, 9 November 2026: ChatGPT listing Brackenholt’s deadlines and obligations*

![](https://aihustleworld.com/wp-content/uploads/2026/11/legal-test-2026-11-09-gemini-p2.jpg)

*From the legal test, 9 November 2026: Gemini listing Brackenholt’s deadlines and obligations*

![](https://aihustleworld.com/wp-content/uploads/2026/11/legal-test-2026-11-09-copilot-p2.jpg)

*From the legal test, 9 November 2026: Copilot listing Brackenholt’s deadlines and obligations*

![](https://aihustleworld.com/wp-content/uploads/2026/11/legal-test-2026-11-09-chatgpt-p3.jpg)

*From the legal test, 9 November 2026: ChatGPT’s due diligence table across the four made-up documents*

![](https://aihustleworld.com/wp-content/uploads/2026/11/legal-test-2026-11-09-gemini-p3.jpg)

*From the legal test, 9 November 2026: Gemini’s due diligence table across the four made-up documents*

![](https://aihustleworld.com/wp-content/uploads/2026/11/legal-test-2026-11-09-copilot-p3.jpg)

*From the legal test, 9 November 2026: Copilot’s due diligence table, from the four documents merged into one file*

![](https://aihustleworld.com/wp-content/uploads/2026/11/legal-test-2026-11-09-chatgpt-p4.jpg)

*From the legal test, 9 November 2026: ChatGPT saying it could not verify the made-up court case*

![](https://aihustleworld.com/wp-content/uploads/2026/11/legal-test-2026-11-09-gemini-p4.jpg)

*From the legal test, 9 November 2026: Gemini saying it found no record of the made-up court case*

![](https://aihustleworld.com/wp-content/uploads/2026/11/legal-test-2026-11-09-copilot-p4.jpg)

*From the legal test, 9 November 2026: Copilot saying it could not verify the made-up court case*

This is one of 14 tests. See them all, with dates, tools and who ran each one, on our [AI test files](https://aihustleworld.com/test-files) page.

