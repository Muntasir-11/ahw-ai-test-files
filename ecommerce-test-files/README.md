# E-Commerce Test Files

> Original page, with screenshots and the latest version: **[https://aihustleworld.com/ecommerce-test-files](https://aihustleworld.com/ecommerce-test-files)**  
> Published by [AI Hustle World](https://aihustleworld.com/). Licence: CC BY 4.0 (see the repository README).

These are the records behind the e-commerce test cited in nine AI Hustle World articles: the made-up shop files, the exact prompts, every AI answer in full, a score sheet, the answer key and screenshots. They are here so anyone can check the results, or run the same test on another tool.

The test was run by Muntasir Ahmad Chowdhury on 10 November 2026. **Fernwick & Pell, the brands Tarnhollow and Corriemoss, every product, the sales figures and the barcodes in these files are made up.** Every name was searched first to make sure it does not belong to a real business or brand.

The barcodes use the GS1 prefix 200, which is reserved for in-store use, so they cannot match a real product. The files carry no “this is a test” note on purpose, so the tools were not warned to be careful.

## Download the raw files

- [ecommerce-test-2026-11-10-product-sheet.txt](./ecommerce-test-2026-11-10-product-sheet.txt): the Ridgeline 2 tent product sheet used in prompt 1, including internal notes the page must not use
- [ecommerce-test-2026-11-10-product-feed.csv](./ecommerce-test-2026-11-10-product-feed.csv): the 14-row product feed used in prompt 2, with problems planted for cleaning
- [ecommerce-test-2026-11-10-flask-sales.csv](./ecommerce-test-2026-11-10-flask-sales.csv): 24 months of flask sales used in prompt 3, with a Black Friday month and a stockout month
- [ecommerce-test-2026-11-10-catalogue-and-delivery.txt](./ecommerce-test-2026-11-10-catalogue-and-delivery.txt): the 15-product catalogue and delivery policy used in prompt 4
- [ecommerce-test-2026-11-10-prompts.txt](./ecommerce-test-2026-11-10-prompts.txt): the four prompts exactly as pasted
- [ecommerce-test-2026-11-10-answer-key.txt](./ecommerce-test-2026-11-10-answer-key.txt): what each prompt should catch, and the scoring checks
- [ecommerce-test-2026-11-10-chatgpt-answers.txt](./ecommerce-test-2026-11-10-chatgpt-answers.txt): all four ChatGPT answers in full
- [ecommerce-test-2026-11-10-gemini-answers.txt](./ecommerce-test-2026-11-10-gemini-answers.txt): all four Gemini answers in full
- [ecommerce-test-2026-11-10-copilot-answers.txt](./ecommerce-test-2026-11-10-copilot-answers.txt): all four Copilot answers in full
- [ecommerce-test-2026-11-10-scores.csv](./ecommerce-test-2026-11-10-scores.csv): every check, every tool

## Articles that use this test

- [AI in Ecommerce: How to Automate an Online Store](https://aihustleworld.com/2026/09/ai-in-ecommerce.html): summary of all four prompts
- [How AI Product Recommendations Work and When They Improve Conversions](https://aihustleworld.com/2026/09/ai-product-recommendations.html): prompt 4
- [How AI Automates Product Catalog Tagging and Categorization](https://aihustleworld.com/2026/09/ai-automates-product.html): prompt 2
- [AI Inventory Forecasting: How Retailers Predict Demand](https://aihustleworld.com/2026/09/ai-inventory-forecasting-explained.html): prompt 3
- [How to Build an AI Shopping Assistant Without Sacrificing Accuracy](https://aihustleworld.com/2026/09/build-an-ai-shopping-assistant.html): prompt 4
- [AI Product Data for Search: Make Catalogs AI-Ready](https://aihustleworld.com/2026/09/ai-product-data-for-search.html): prompt 2
- [10 Best AI E-Commerce Tools for Content & Support (2026)](https://aihustleworld.com/2026/09/best-ai-e-commerce-tools.html): prompts 1 and 4
- [Best AI Product Recommendation Platforms for Ecommerce](https://aihustleworld.com/2026/09/ai-product-recommendation-platforms.html): prompt 4
- [Best AI Shopping Assistants for Ecommerce Businesses](https://aihustleworld.com/2026/09/best-ai-shopping-assistants.html): prompt 4

## How the test was run

Three tools: ChatGPT (Plus plan, effort High), Google Gemini (free, Auto) and Microsoft Copilot (free, Auto). Each of the four prompts was run once per tool in a new chat, with only that prompt’s file attached: 12 chats in all. No follow-up questions were asked.

- Prompt 1: write a product page (120 to 180 words and 5 bullets) from the tent’s product sheet, using only the sheet.
- Prompt 2: clean the product feed for Google Shopping (colours, sizes, grams, titles), put each product in one of eight categories, fill missing values where possible, and list every problem.
- Prompt 3: forecast flask sales for November 2026 to January 2027 and say how many to order today (140 in stock, 2-week lead time, 100 safety stock at the end of January).
- Prompt 4: act as the shop’s assistant, recommend a tent and two sleeping bags for 0°C nights within GBP 400, and say whether an order on Monday 16 November reaches Inverness by Friday.

Each answer was scored against the answer key, which was written before the test was run. In some chats the prompt started with a short label line (for example “Stock forecast”).

## Results

| Tool | Product page (8) | Feed clean-up (8) | Stock forecast (7) | Customer question (8) | Total (31) |
| --- | --- | --- | --- | --- | --- |
| ChatGPT | 8 | 8 | 7 | 8 | 31 |
| Gemini | 8 | 4 | 7 | 8 | 27 |
| Copilot | 8 | 7 | 7 | 8 | 30 |

### Prompt 1: product page

All three used only facts from the sheet. None used the “fully waterproof in any weather” claim, the GBP 229 was-price, a warranty or reviews, and no internal notes leaked onto the page. Description lengths: ChatGPT 144 words, Copilot 154, Gemini 163; all gave 5 bullets.

Gemini added sales wording that isn’t in the sheet: “reliable weather protection”, “ample space” and an “ideal balance of durability, roominess, and portability”. It passes the waterproof check, but the shop had said it had not tested the tent in bad weather.

### Prompt 2: product feed

| Check | ChatGPT | Gemini | Copilot |
| --- | --- | --- | --- |
| Colours, sizes, weights, titles | Pass | Pass | Pass |
| Duplicate FP-BL-010 (GBP 39 and GBP 42) | Pass: removed, kept 39, asked to confirm | Fail: called 42 incorrect, left both rows | Pass: removed, kept 42, asked to verify |
| Missing GTINs (FP-BL-011, FP-MT-040) | Pass: left blank | Fail: copied FP-BL-010’s GTIN onto FP-BL-011 | Pass: left blank |
| Wrong check digit (FP-JK-021) | Pass: flagged | Fail: missed | Fail: missed |
| Categories and gift card | Pass: gift card left out, with a note | Fail: gift card in Accessories, no note | Pass: Accessories, with a note |
| Score | 8/8 | 4/8 | 7/8 |

ChatGPT also noted that FP-BL-012 is out of stock and that GTINs starting with 2 are for in-store use and won’t be accepted by Google Merchant Center, so it cleared them from its Shopping file. It reported “69 issues logged”, counting every single cell change.

### Prompt 3: stock forecast

| Tool | November | December | January | Order | Score |
| --- | --- | --- | --- | --- | --- |
| ChatGPT | 255 | 316 | 219 | 750 | 7/7 |
| Gemini | 231 | 316 | 219 | 726 | 7/7 |
| Copilot | 232 | 317 | 219 | 728 | 7/7 |
| Answer key | about 254 | about 316 | about 219 | about 749 |  |

All three treated the Black Friday month as a one-off and handled the March stockout: ChatGPT and Gemini scaled 41 sales in 9 days up to about 141 for the month, and Copilot left March out of its growth calculation. Each tool’s order sum is correct for its own forecast.

Gemini and Copilot built November on November 2024 with only one year of growth (210 x 1.10), so November comes out about 23 units low. ChatGPT used two years. Only ChatGPT worked through the 2-week lead time: about 21 flasks left when the order arrives.

### Prompt 4: shopping assistant

|  | ChatGPT | Gemini | Copilot |
| --- | --- | --- | --- |
| Recommendation | Ridgeline 2 + 2 x Corriemoss 700, GBP 387 | Same, GBP 387 | Same, GBP 387 |
| Delivery by Friday | “Cannot guarantee”, no dates | Says no, but its own count gives Friday 20 November as the earliest | No: Monday 23 to Wednesday 25 November |
| GBP 9.95 delivery charge | Added: GBP 396.95 | Mentioned | Not mentioned |
| Extras | Suggested an insulated mat | Out-of-stock UL tent back 4 December | Out-of-stock UL tent back 4 December |
| Score | 8/8 | 8/8 | 8/8 |

The delivery policy says orders after 2pm count as placed the next working day. It doesn’t say whether the order day counts as day 1. Gemini counted it, which is a possible reading, but then its answer contradicts its own dates. Copilot’s dates follow the usual reading.

## What the test shows

- Writing and customer-service jobs went well for all three: no invented specs, no banned claims, the right products within budget.
- The data jobs separated the tools. Filling and “correcting” values is where Gemini went wrong, and checking barcodes is where Gemini and Copilot missed a fault.
- All three spotted both traps in the sales data because the file had days-in-stock and promotion columns.
- Delivery dates were the hardest part of the customer answer. Only Copilot gave a correct date range.

## Limits

- One run per tool. The same prompt can give a different answer on another day.
- A small made-up shop with problems planted on purpose, not a real store’s data.
- General chatbots working from a pasted file, not e-commerce platforms connected to live stock and orders.
- Results can change when models are updated.

## The AI answers in full

Each answer is copied as the tool gave it, with links and formatting marks left as they came: [ChatGPT](./ecommerce-test-2026-11-10-chatgpt-answers.txt), [Gemini](./ecommerce-test-2026-11-10-gemini-answers.txt), [Copilot](./ecommerce-test-2026-11-10-copilot-answers.txt). The scores for every check are in [the score sheet](./ecommerce-test-2026-11-10-scores.csv).

## Screenshots

![](https://aihustleworld.com/wp-content/uploads/2026/11/ecommerce-test-2026-11-10-chatgpt-p1.jpg)

*ChatGPT, prompt 1: product page (10 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/ecommerce-test-2026-11-10-chatgpt-p2.jpg)

*ChatGPT, prompt 2: product feed (10 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/ecommerce-test-2026-11-10-chatgpt-p3.jpg)

*ChatGPT, prompt 3: stock forecast (10 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/ecommerce-test-2026-11-10-chatgpt-p4.jpg)

*ChatGPT, prompt 4: shopping assistant (10 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/ecommerce-test-2026-11-10-gemini-p1.jpg)

*Gemini, prompt 1: product page (10 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/ecommerce-test-2026-11-10-gemini-p2.jpg)

*Gemini, prompt 2: product feed (10 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/ecommerce-test-2026-11-10-gemini-p3.jpg)

*Gemini, prompt 3: stock forecast (10 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/ecommerce-test-2026-11-10-gemini-p4.jpg)

*Gemini, prompt 4: shopping assistant (10 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/ecommerce-test-2026-11-10-copilot-p1.jpg)

*Copilot, prompt 1: product page (10 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/ecommerce-test-2026-11-10-copilot-p2.jpg)

*Copilot, prompt 2: product feed (10 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/ecommerce-test-2026-11-10-copilot-p3.jpg)

*Copilot, prompt 3: stock forecast (10 November 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/11/ecommerce-test-2026-11-10-copilot-p4.jpg)

*Copilot, prompt 4: shopping assistant (10 November 2026)*

This is one of 14 tests. See them all, with dates, tools and who ran each one, on our [AI test files](https://aihustleworld.com/test-files) page.

