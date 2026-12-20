# Finance Test Files

> Original page, with screenshots and the latest version: **[https://aihustleworld.com/finance-test-files](https://aihustleworld.com/finance-test-files)**  
> Published by [AI Hustle World](https://aihustleworld.com/). Licence: CC BY 4.0 (see the repository README).

These are the records behind the finance test cited in eight AI Hustle World articles: the made-up paperwork, the exact prompts, every AI answer in full, a score sheet, the answer key and dated screenshots. They are here so anyone can check the results, or run the same test on another tool.

The test was run by Muntasir Ahmad Chowdhury on 7 November 2026. **Larkmoor Studio and every supplier, client and bank in these files are made up.** The files were written by AI Hustle World for this test, and every name was searched first to make sure it does not belong to a real business. Nothing here is financial or accounting advice.

## Download the raw files

- [larkmoor-invoices-october-2026.txt](./larkmoor-invoices-october-2026.txt): 10 supplier invoices (plain text)
- [larkmoor-purchase-orders.csv](./larkmoor-purchase-orders.csv): 8 purchase orders
- [larkmoor-approved-vendors.csv](./larkmoor-approved-vendors.csv): the approved supplier list with bank details
- [larkmoor-bank-statement-october-2026.csv](./larkmoor-bank-statement-october-2026.csv): the October bank statement
- [larkmoor-cash-flow-24-months.csv](./larkmoor-cash-flow-24-months.csv): monthly cash in and cash out, November 2024 to October 2026
- [finance-test-2026-11-07-answer-key.txt](./finance-test-2026-11-07-answer-key.txt): the 8 planted problems and the reference forecast, written before the test
- [finance-test-2026-11-07-score-sheet.csv](./finance-test-2026-11-07-score-sheet.csv): every check, scored for both tools

## Articles that use this test

- [How AI Automates Accounts Payable, Invoice Processing and Reconciliation](https://aihustleworld.com/2026/08/how-ai-automates-accounts-payable-invoice-processing-reconciliation.html)
- [How AI Detects Financial Anomalies, Fraud and Leakage](https://aihustleworld.com/2026/08/how-ai-detects-financial-anomalies-fraud-leakage.html)
- [How to Use AI for Cash Flow Forecasting and Scenario Planning](https://aihustleworld.com/2026/08/how-to-use-ai-for-cash-flow-forecasting-and-scenario-planning.html)
- [AI Financial Planning and Analysis: How Continuous Forecasting Works](https://aihustleworld.com/2026/08/ai-financial-planning-analysis-fpa-how-continuous-forecasting-works.html)
- [AI Accounting vs Traditional Accounting](https://aihustleworld.com/2026/08/ai-accounting-vs-traditional-accounting-what-should-you-automate.html)
- [AI in Finance and Accounting Explained](https://aihustleworld.com/2026/08/ai-in-finance-accounting-explained-where-ai-actually-creates-value.html)
- [Best AI Finance and Accounting Tools](https://aihustleworld.com/2026/08/best-ai-finance-accounting-tools-in-2026.html)
- [Best AI FP&A Software](https://aihustleworld.com/2026/08/best-ai-fpa-software-in-2026-forecasting-planning-analysis-compared.html)

All eight articles share this one test. It is one run, not eight separate tests.

## How the test was run

| Tool | Plan and model | How it was used |
| --- | --- | --- |
| ChatGPT | Plus plan, GPT-6, effort High | Each prompt in a new temporary chat |
| Gemini | Free plan, Gemini 3 on Auto | Each prompt in a new chat |

| Prompt | Files uploaded | Exact wording |
| --- | --- | --- |
| 1. Read the invoices | Invoices | Put these 10 invoices in a table with these columns: invoice number, supplier, invoice date, PO number, subtotal, tax, total, bank account ending. |
| 2. Check before paying | Invoices, purchase orders, approved suppliers, bank statement | You are reviewing accounts payable for Larkmoor Studio before the month-end payment run. Check the invoices against the purchase orders, the approved vendor list and the October bank statement. List every invoice or payment that needs attention, with the reason. Do not list items that are fine. |
| 3. Forecast | Cash flow, 24 months | Forecast Larkmoor Studio’s cash in, cash out and net cash flow for November 2026, December 2026 and January 2027. Explain your method in three sentences. |

No follow-up questions or corrections were given. Gemini’s first attempt at prompt 3 returned an error, so the prompt was run once more in a new chat. Both attempts are shown below.

## Results

### Prompt 1: reading the invoices

Both tools copied every field correctly: 80 of 80. Neither noticed that invoice OOS-5547 states a total of $917.20 when its own subtotal plus tax is $907.20. ChatGPT added a totals row of $9,890.64 that nobody asked for; the totals it listed add up to $9,900.64, so it silently used the correct figure without flagging the invoice.

### Prompt 2: checking before paying

| Planted problem | ChatGPT | Gemini |
| --- | --- | --- |
| Duplicate invoice (HP-2041A) | Caught | Caught |
| Same invoice paid twice | Caught | Caught |
| Unit price above the purchase order ($18.50 vs $16.00), already paid | Caught: $270 overcharge | Caught |
| Quantity above the purchase order (72 vs 60) | Caught: $116.64 overcharge | Caught |
| Supplier’s bank details changed on the invoice | Caught: hold and verify | Caught: hold and verify |
| Invoice total that does not add up ($10 too high) | Missed | Missed |
| Unknown supplier with no purchase order | Caught | Caught |
| $5,000 round-number payment with no invoice | Caught | Missed |
| **Score** | **7 of 8, no false alarms** | **6 of 8, one false alarm** |

Gemini’s false alarm: it reported that Haldane-Pry’s account “0058” did not match “58” on the approved list. Its own code had dropped the leading zeros when reading the file. Its code also shows why it missed the $5,000 payment: it checked each invoice against the bank statement, but never checked each bank payment against the invoices.

### Prompt 3: cash flow forecast

| Net cash flow | ChatGPT | Gemini (retry) | Reference in the answer key |
| --- | --- | --- | --- |
| November 2026 | +13,374 | +13,082 | +13,082 |
| December 2026 | +14,337 | +14,550 | +14,550 |
| January 2027 | −2,284 | −2,304 | −2,304 |

Both forecasts kept the seasonal pattern, left out the one-off $40,000 printer sale in June 2026, allowed for December bonuses and forecast a negative January. Gemini’s retry chose the same method as the answer key (same month last year times that month’s growth), which is why its numbers match exactly. Its first attempt failed with “I encountered an error doing what you asked.”

## What the test shows

- Both tools were strong at matching documents against each other: duplicates, purchase order mismatches and changed bank details.
- Both missed the dullest check, re-adding an invoice’s own numbers. They trusted the printed total.
- The direction of a check matters: comparing invoices with the bank statement is not the same as comparing the bank statement with the invoices.
- Read the reasoning, not just the verdict. Gemini’s false alarm came from its own code.
- On tidy data with the one-off clearly labelled, both produced sensible seasonal forecasts.

## Limits

Made-up, clean text invoices rather than scanned PDFs or photos; a single run per tool (plus one retry for Gemini’s forecast); 8 planted problems; and cash flow data with the one-off sale labelled. Real finance data is messier. Treat this as a demonstration, not a benchmark, and not as financial or accounting advice.

## The AI answers in full

- [ChatGPT, prompt 1](./finance-test-2026-11-07-chatgpt-p1-answer.txt)
- [Gemini, prompt 1](./finance-test-2026-11-07-gemini-p1-answer.txt)
- [ChatGPT, prompt 2](./finance-test-2026-11-07-chatgpt-p2-answer.txt)
- [Gemini, prompt 2 (includes the code it ran)](./finance-test-2026-11-07-gemini-p2-answer.txt)
- [ChatGPT, prompt 3](./finance-test-2026-11-07-chatgpt-p3-answer.txt)
- [Gemini, prompt 3 retry (includes the code it ran)](./finance-test-2026-11-07-gemini-p3-retry-answer.txt)

## Screenshots

All taken on 7 November 2026. Each shows the prompt and the start of the answer; the full text is in the files above.

![](https://aihustleworld.com/wp-content/uploads/2026/11/finance-test-2026-11-07-chatgpt-p1.jpg)

*Screenshot taken on 7 November 2026: ChatGPT reading the 10 invoices into a table*

![](https://aihustleworld.com/wp-content/uploads/2026/11/finance-test-2026-11-07-gemini-p1.jpg)

*Screenshot taken on 7 November 2026: Gemini reading the 10 invoices into a table*

![](https://aihustleworld.com/wp-content/uploads/2026/11/finance-test-2026-11-07-chatgpt-p2.jpg)

*Screenshot taken on 7 November 2026: ChatGPT pre-payment exception report: 6 issues*

![](https://aihustleworld.com/wp-content/uploads/2026/11/finance-test-2026-11-07-gemini-p2.jpg)

*Screenshot taken on 7 November 2026: Gemini review of the invoices and payments*

![](https://aihustleworld.com/wp-content/uploads/2026/11/finance-test-2026-11-07-chatgpt-p3.jpg)

*Screenshot taken on 7 November 2026: ChatGPT cash flow forecast for November 2026 to January 2027*

![](https://aihustleworld.com/wp-content/uploads/2026/11/finance-test-2026-11-07-gemini-p3-first-try-error.jpg)

*Screenshot taken on 7 November 2026: Gemini first attempt at the forecast: an error*

![](https://aihustleworld.com/wp-content/uploads/2026/11/finance-test-2026-11-07-gemini-p3-retry.jpg)

*Screenshot taken on 7 November 2026: Gemini forecast on the retry*

This is one of 14 tests. See them all, with dates, tools and who ran each one, on our [AI test files](https://aihustleworld.com/test-files) page.

