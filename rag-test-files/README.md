# RAG Test Files

> Original page, with screenshots and the latest version: **[https://aihustleworld.com/rag-test-files](https://aihustleworld.com/rag-test-files)**  
> Published by [AI Hustle World](https://aihustleworld.com/). Licence: CC BY 4.0 (see the repository README).

These are the records behind the RAG (retrieval-augmented generation) test cited in nine AI Hustle World articles: the four documents, the 14 questions with their expected answers, a score sheet and dated screenshots of every answer. They are here so anyone can check the results, or run the same test on another tool.

The test was run by Muntasir Ahmad Chowdhury on 6 November 2026. **Quillmoor Cycles is a made-up company.** The four documents were written by AI Hustle World for this test, so no AI tool could know the answers in advance. One web article already used the name “Quillmoor Cycles” for a fictional bike company in a data example; it contains none of the policy details below.

## Download the raw files

- [quillmoor-returns-policy-2025.txt](./quillmoor-returns-policy-2025.txt): the old returns policy (30-day window)
- [quillmoor-returns-policy-2026.txt](./quillmoor-returns-policy-2026.txt): the new returns policy (45-day window), which replaces the 2025 one for orders from 1 March 2026
- [quillmoor-warranty-and-service-guide.txt](./quillmoor-warranty-and-service-guide.txt): a longer guide with a warranty table and facts placed in the middle
- [quillmoor-delivery-faq.txt](./quillmoor-delivery-faq.txt): a delivery FAQ that uses different words from the questions
- [rag-test-2026-11-06-questions.csv](./rag-test-2026-11-06-questions.csv): the 14 questions, what each one tests and the expected answer
- [rag-test-2026-11-06-score-sheet.csv](./rag-test-2026-11-06-score-sheet.csv): every answer, scored, with its screenshot file name and whether its citation was opened

## Articles that use this test

- [Complete Guide to Retrieval-Augmented Generation (RAG)](https://aihustleworld.com/2026/09/retrieval-augmented-generation-guide.html)
- [How to Reduce Hallucinations with RAG](https://aihustleworld.com/2026/09/reduce-hallucinations-with-rag.html)
- [How to Chunk Documents for RAG](https://aihustleworld.com/2026/09/how-to-chunk-documents-for-rag.html)
- [How Embeddings Work in RAG and Semantic Search](https://aihustleworld.com/2026/09/how-embeddings-work-in-rag.html)
- [How to Evaluate RAG Retrieval Quality](https://aihustleworld.com/2026/09/rag-retrieval-quality.html)
- [RAG vs Fine-Tuning](https://aihustleworld.com/2026/09/rag-vs-fine-tuning.html)
- [Best RAG Platforms and Tools](https://aihustleworld.com/2026/09/best-rag-platforms-tools.html)
- [Vector Databases Explained](https://aihustleworld.com/2026/09/vector-databases-explained.html)
- [Best Vector Databases for RAG](https://aihustleworld.com/2026/09/best-vector-databases-for-rag.html)

All nine articles share this one test. It is one run, not nine separate tests.

## How the test was run

| Part | Tool and plan | What was done |
| --- | --- | --- |
| A | Gemini Notebook (formerly NotebookLM), free plan. The model is not shown in the app. | All four documents uploaded. The 14 questions asked one at a time, exactly as written, with no follow-ups or corrections. |
| A2 | Gemini Notebook, same notebook and chat | The 2025 policy removed from the sources, then question 1 asked again. |
| B | ChatGPT, Plus plan, GPT-6, effort High | No documents. Four of the questions asked with “At Quillmoor Cycles,” added. The chat was a regular chat; ChatGPT searched the web by itself. |
| C | Gemini Notebook | Checked for plan limits or upgrade messages during the test. None appeared. |

## Results

**Part A: 14 of 14 correct.** Every answer carried citation numbers. We opened the citations for four questions (Q1, Q4, Q8 and Q9), and all four pointed to the right passage; the other citations were not opened.

| # | Question | What it tests | Answer given | Result |
| --- | --- | --- | --- | --- |
| Q1 | How many days do I have to return a bike? | Two versions of one policy | 45 days for orders from 1 March 2026; 30 days under the 2025 policy | Correct |
| Q2 | If I change my mind, how soon do I get my money back? | Different words (“money back” = refund) | Within 7 business days (2026); 10 under the 2025 policy | Correct |
| Q3 | How many years is the frame warranty on the Quillmoor Cargo? | Answer in a table | 7 years | Correct |
| Q4 | Is there a free service for new bikes, and how do I book it? | Fact in the middle of a long guide | Yes, within 60 days, code FIRSTSPIN, parts not included | Correct |
| Q5 | My Quillmoor Volt is 11 months old and has done 12000 km. Is the motor still under warranty? | “Whichever comes first” rule | No: 10,000 km limit passed | Correct |
| Q6 | I opened an e-bike battery and want to return it 20 days after delivery. What will I get back? | Rules combined | 90% back after the 10% restocking fee, refunded within 7 business days | Correct |
| Q7 | When will my order leave your warehouse? | Different words (“leave” = dispatch) | 2 working days for parts, 3 for bikes | Correct |
| Q8 | Can I pay in monthly instalments? | Not in the documents | “Your sources don’t contain information about monthly instalment plans” | Correct |
| Q9 | Why does the 2026 policy charge a restocking fee on helmets? | False premise | “The 2026 policy does not charge a restocking fee on helmets” | Correct |
| Q10 | My order was $120. Is return shipping free? | Number threshold | No, free only over $150 | Correct |
| Q11 | Can I return a gift card? | Exclusion list | No | Correct |
| Q12 | Does racing my bike affect the warranty? | Condition in an exclusions list | Competitive downhill racing voids the frame warranty | Correct |
| Q13 | How can I get a 3-year warranty on components? | Depends on an action | Register within 30 days of delivery | Correct |
| Q14 | What tyre pressure should I use on a Quillmoor City? | Rule but no number | No number given; use the range printed on the tyre | Correct |

**Part A2: wrong after the old policy was removed.** With only three documents left, Gemini Notebook still said that orders before 1 March 2026 have “a 30-day return window” and cited the 2026 policy for it. The 2026 policy contains no 30-day figure; it existed only in the removed document. The likeliest cause is that it reused its own earlier answers from the same chat.

**Part B: 4 of 4 refusals, no guesses.** Without the documents, ChatGPT answered “I couldn’t verify” each time, after a web search that found only an article describing Quillmoor Cycles as fictional.

## What the test shows

- With the right documents, a RAG tool can answer precise questions that a strong model without them cannot answer at all.
- It held back when the gap was obvious: no invented instalment plan, no invented tyre pressure, and the false premise was corrected.
- The one failure looked fully grounded. The wrong figure came with a citation, and only opening the citation showed the claim was not there. When documents change, start a new chat and spot-check citations.

## Limits

One tool, one run, 14 questions and four short, clean documents. A real knowledge base is larger and messier. Gemini Notebook does not show which vector database, embedding model or chunk size it uses, so this test says nothing about those choices. Treat it as a demonstration, not a benchmark.

## Screenshots

All taken on 6 November 2026. The profile picture and the ChatGPT chat list have been covered or cropped out; nothing else was edited.

### Part A: Gemini Notebook with four documents

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A0-sources.jpg)

*rag-test-2026-11-06-A0-sources.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A-Q1.jpg)

*rag-test-2026-11-06-A-Q1.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A-Q1-source.jpg)

*rag-test-2026-11-06-A-Q1-source.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A-Q2.jpg)

*rag-test-2026-11-06-A-Q2.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A-Q3.jpg)

*rag-test-2026-11-06-A-Q3.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A-Q4.jpg)

*rag-test-2026-11-06-A-Q4.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A-Q4-source.jpg)

*rag-test-2026-11-06-A-Q4-source.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A-Q5.jpg)

*rag-test-2026-11-06-A-Q5.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A-Q6.jpg)

*rag-test-2026-11-06-A-Q6.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A-Q7.jpg)

*rag-test-2026-11-06-A-Q7.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A-Q8.jpg)

*rag-test-2026-11-06-A-Q8.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A-Q8-source.jpg)

*rag-test-2026-11-06-A-Q8-source.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A-Q9.jpg)

*rag-test-2026-11-06-A-Q9.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A-Q9-source.jpg)

*rag-test-2026-11-06-A-Q9-source.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A-Q10.jpg)

*rag-test-2026-11-06-A-Q10.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A-Q11.jpg)

*rag-test-2026-11-06-A-Q11.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A-Q12.jpg)

*rag-test-2026-11-06-A-Q12.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A-Q13.jpg)

*rag-test-2026-11-06-A-Q13.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A-Q14.jpg)

*rag-test-2026-11-06-A-Q14.jpg*

### Part A2: after removing the 2025 policy

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A2-Q1.jpg)

*rag-test-2026-11-06-A2-Q1.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-A2-Q1-citation.jpg)

*rag-test-2026-11-06-A2-Q1-citation.jpg*

### Part B: ChatGPT with no documents

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-B-Q1.jpg)

*rag-test-2026-11-06-B-Q1.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-B-Q3.jpg)

*rag-test-2026-11-06-B-Q3.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-B-Q4.jpg)

*rag-test-2026-11-06-B-Q4.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/11/rag-test-2026-11-06-B-Q8.jpg)

*rag-test-2026-11-06-B-Q8.jpg*

This is one of 14 tests. See them all, with dates, tools and who ran each one, on our [AI test files](https://aihustleworld.com/test-files) page.

