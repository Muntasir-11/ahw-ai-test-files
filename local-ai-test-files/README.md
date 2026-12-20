# Local AI and Fine-Tuning Test Files

> Original page, with screenshots and the latest version: **[https://aihustleworld.com/local-ai-test-files](https://aihustleworld.com/local-ai-test-files)**  
> Published by [AI Hustle World](https://aihustleworld.com/). Licence: CC BY 4.0 (see the repository README).

These are the records behind the local AI and fine-tuning test cited in 9 AI Hustle World articles: the made-up policy and dataset, the exact prompts, every answer in full, the training logs, a score sheet, the answer key and screenshots. They are here so anyone can check the results, or run the same test on another machine.

The test was run by Muntasir Ahmad Chowdhury on 19 December 2026, on a laptop with Ollama, LM Studio and Jan installed for the test. The answer key was written before any app was run, and the scripts sent every question in the same way to each app, so the scores can be compared directly. Where a score was corrected after reading the answers by hand, the scoring notes below say so and give the reason.

Marrowfield Kayak Hire, its policy, its prices and every question about it are made up. Its email address uses the .test domain, which can’t exist on the internet. Because the company is made up, no model could have learned the answers before the test, so every right answer had to come from the policy or the training data. The same made-up company was used for the fine-tuning data in part C.

## Download the raw files

- [local-ai-test-2026-12-19-prompts.txt](./local-ai-test-2026-12-19-prompts.txt): the policy, all 15 questions, the speed prompt and the settings, exactly as sent
- [local-ai-test-2026-12-19-answer-key.txt](./local-ai-test-2026-12-19-answer-key.txt): the expected answers and how each was scored (written before any app was run)
- [local-ai-test-2026-12-19-ollama-answers.txt](./local-ai-test-2026-12-19-ollama-answers.txt), [lmstudio-answers.txt](./local-ai-test-2026-12-19-lmstudio-answers.txt) and [jan-answers.txt](./local-ai-test-2026-12-19-jan-answers.txt): every answer from every run in full, with timings and memory
- [local-ai-test-2026-12-19-chat-window-checks.txt](./local-ai-test-2026-12-19-chat-window-checks.txt): the three questions asked by hand in each app’s own chat window
- [local-ai-test-2026-12-19-dataset.txt](./local-ai-test-2026-12-19-dataset.txt): the raw training file with the planted problems labelled, the cleaned file, the validation and test sets and the cleaning report (part C)
- [local-ai-test-2026-12-19-finetune-logs.txt](./local-ai-test-2026-12-19-finetune-logs.txt) and [finetune-epochs.csv](./local-ai-test-2026-12-19-finetune-epochs.csv): loss and scores after every epoch of the three training runs, and the answers before and after (part C)
- [local-ai-test-2026-12-19-scores.csv](./local-ai-test-2026-12-19-scores.csv): every score, every run

## Articles that use this test

- [Ollama vs LM Studio vs Jan: Which Local AI Tool Should You Use in 2026?](https://aihustleworld.com/2026/09/ollama-vs-lm-studio-vs-jan.html): part A
- [Best Local AI Tools for Running Open Models in 2026](https://aihustleworld.com/2026/09/best-local-ai-tools.html): part A; the other tools in that list were not tested
- [Local AI Explained: How Running AI Models on Your Own Hardware Works](https://aihustleworld.com/2026/09/local-ai-explained.html): parts A and B
- [Best AI Model Hosting and Inference Platforms in 2026](https://aihustleworld.com/2026/09/ai-model-hosting-and-inference-platforms.html): part A, local serving only; the hosted platforms were not tested
- [Quantization Explained: How to Run AI Models with Less Memory](https://aihustleworld.com/2026/09/quantization-explained.html): part B
- [Fine-Tuning AI Models Explained: Full Fine-Tuning, LoRA and When to Use Each](https://aihustleworld.com/2026/09/fine-tuning-ai-models-explained.html): part C
- [LoRA Explained: How Low-Rank Adaptation Actually Works](https://aihustleworld.com/2026/09/lora-explained-low-rank-adaptation.html): part C
- [How to Prepare a Dataset for Fine-Tuning a Language Model](https://aihustleworld.com/2026/09/dataset-for-fine-tuning.html): part C
- [How to Prevent Overfitting When Fine-Tuning AI Models](https://aihustleworld.com/2026/09/prevent-overfitting-when-fine-tuning.html): part C

## How the test was run

Hardware: a 2015 laptop with an Intel Core i5-6300U (2 cores, 4 threads), 8 GB of RAM and Intel HD Graphics 520, with no separate graphics card, on Windows 10. Apps: Ollama 0.40.24, LM Studio 0.4.31 and Jan 0.8.8, each from its official download. Model: Qwen2.5-1.5B-Instruct from Qwen’s official Hugging Face files, at Q4_K_M (1,066 MB) and Q8_0 (1,807 MB).

The same Q4_K_M file was loaded into all three apps with a 4,096-token context. A script sent the questions one at a time to each app’s local OpenAI-compatible server, at temperature 0 and seed 42, with up to 200 tokens per answer and 320 for the speed prompt. Speed is the median of three timed runs of the 250-word prompt, and memory is the app’s peak while answering.

- Part A: the same model in three apps. 15 questions, seven of them about a one-page policy placed before the question and eight short general tasks, each right or wrong against the key; and a 250-word writing prompt timed three times (the median is reported). Each app was run at least twice.
- Part B: Q4_K_M against Q8_0 in Ollama, with the same questions and timing.
- Part C: fine-tuning SmolLM2-135M-Instruct on the CPU with Hugging Face Transformers 5.27.1 and PEFT 0.22.0. A cleaning script ran on a 78-row training file with 18 problems planted on purpose, then three 15-epoch training runs: LoRA (rank 8) on the cleaned file, a full fine-tune on the cleaned file and LoRA on the raw file. The 15 test questions and five general questions were scored after every epoch.

Ollama’s second run repeated its first on the same settings, run last, to check whether the laptop had slowed down after hours of testing: it was 9% slower with the same score. LM Studio’s default used its Vulkan engine on the Intel graphics and one CPU thread; its later runs changed one setting at a time. Jan’s second run set GPU layers to 0. After the scripted runs, one question was asked by hand in each app’s chat window for the screenshots; those answers are not scored.

Two scoring notes. In part A, the automatic checks for Q02 (late fee) and Q04 (Tuesdays) were tightened after the first answers were read and before any run was scored, to follow the key: “Yes, … closed on Tuesdays” counts as wrong. In part C, the first script counted “£26” as a match for “£2”; every epoch was re-scored with a stricter check. Every part A answer, and the first and last answers of each training run, were also read by hand, which changed two part C scores: the untrained model from 0 to 1, and the full fine-tune’s last epoch from 13 to 12.

## Results

| Part | Ollama | LM Studio | Jan |
| --- | --- | --- | --- |
| A: score (of 15) | 11 and 11 | 11, 10, 10 and 10 | 12 and 12 |
| A: speed (tokens a second) | 14.6 and 13.3 | 7.6, 7.0, 7.0 and 7.7 | 8.8 and 9.6 |
| A: 250-word prompt (seconds) | 24.5 and 24.5 | 42.0 to 48.1 | 36.3 and 34.6 |
| A: peak app memory | 1,447 and 1,314 MB | 1,611 to 2,367 MB | 1,498 and 1,471 MB |
| B: Q8_0 (of 15; tokens a second) | 10; 10.8 | not run | not run |

### Part A: the same model in three apps

| App and setting | Score (of 15) | Tokens a second | Peak memory | Questions missed |
| --- | --- | --- | --- | --- |
| Ollama, default, run 1 | 11 | 14.6 | 1,447 MB | Q02, Q04, Q07, Q10 |
| Ollama, default, run 2 (repeat, run last) | 11 | 13.3 | 1,314 MB | Q02, Q04, Q07, Q10 |
| LM Studio, default (Vulkan, 1 thread) | 11 | 7.6 | 1,611 MB | Q02, Q07, Q10, Q13 |
| LM Studio, CPU engine, 1 thread | 10 | 7.0 | 2,345 MB | Q02, Q04, Q07, Q10, Q13 |
| LM Studio, CPU engine, 1 thread, 1 parallel | 10 | 7.0 | 2,217 MB | Q02, Q04, Q07, Q10, Q13 |
| LM Studio, CPU engine, 2 threads | 10 | 7.7 | 2,367 MB | Q02, Q04, Q07, Q10, Q13 |
| Jan, default (GPU layers auto) | 12 | 8.8 | 1,498 MB | Q02, Q07, Q10 |
| Jan, GPU layers 0 | 12 | 9.6 | 1,471 MB | Q02, Q07, Q10 |

Every run missed the same three: the late fee (£10 given, £20 expected), the family price (£63 given, £189 expected) and the r’s in strawberry (2 given, 3 expected). Q04 split the apps: Jan and LM Studio’s Vulkan run said the centre isn’t open on Tuesdays, Ollama and LM Studio’s CPU runs said “Yes, … closed on Tuesdays”. LM Studio translated “The kayak is red” wrongly in all four runs.

Short answers took 0.7 to 5.3 seconds, and questions with the policy up to about 40. Ollama used 33 to 140 MB when idle because it loads a model only when a request arrives; LM Studio and Jan kept the model loaded, at about 1.4 to 1.6 GB, until it was unloaded. On this laptop that difference matters: with 8 GB in total, an app holding a model in memory leaves less room for everything else.

### Part B: Q4_K_M against Q8_0

|  | Q4_K_M | Q8_0 |
| --- | --- | --- |
| File size | 1,066 MB | 1,807 MB |
| Speed | 14.6 tokens a second | 10.8 tokens a second |
| 250-word prompt | 24.5 seconds | 30.4 seconds |
| Peak memory | 1,447 MB | 1,887 MB |
| Score (of 15) | 11 | 10 |

Both levels got the same 14 of 15 questions right or wrong. The one that differed was the French translation, which Q8_0 got wrong (“Le canot kayak est rouge”). Q8_0’s file was 70% bigger, its peak memory 30% higher and its speed 26% lower, so on this laptop the larger file cost more and gave nothing back on these questions. One question is too few to say Q8_0 is worse.

### Part C: fine-tuning

| Cleaning check | Result |
| --- | --- |
| Rows in the raw file | 78 (60 good, 18 planted problems) |
| Planted problems caught | 18 of 18 (8 duplicates, 4 contradictions, 3 test questions, 3 junk rows) |
| Good rows held for review with their contradicting twin | 4 |
| Good rows lost | 0 |
| Rows kept for training | 56 |

| Run | Weights trained | Saved size | Training time | Test score, final (of 15) | Lowest validation loss | General questions, final (of 5) |
| --- | --- | --- | --- | --- | --- | --- |
| Before training | – | – | – | 1 | 3.344 | 3 |
| LoRA, cleaned data | 921,600 (0.7%) | 3.6 MB | 8.0 min | 10 | 0.080 (epoch 15) | 2 |
| Full fine-tune, cleaned data | 134.5 million (100%) | 513 MB | 10.8 min | 12 | 0.104 (epoch 11) | 5 |
| LoRA, raw data | 921,600 (0.7%) | 3.6 MB | 11.6 min | 11 (3 were planted in training) | 0.068 (epoch 13) | 2 |

Cleaning caught every planted problem and lost no good rows. It flagged 22 rows in all: the 18 planted problems, plus the four correct answers that the contradicting rows clashed with. A script can see that two answers to the same question disagree, but not which is right, so each contradiction was held with its correct twin for a person to decide, and both were left out of training until then. That took the file from 78 rows to 56.

Before training, the model answered like a generic help desk (“around $100 per hour for a kayak”) and got 1 of 15. The full fine-tune scored highest and kept all five general answers; both LoRA runs lost some (“7 times 8 … is 48”, “A week is 36 hours”). LoRA used a learning rate of 1e-3 and the full fine-tune 5e-5, the usual setting for each, so the comparison isn’t like for like.

The raw-data run scored one more than LoRA on cleaned data, but three of its right answers were test questions copied into its training file; on the other 12, both LoRA runs scored 8. The planted contradictions didn’t show in its answers: it gave the right deposit, age, closing day and late fee, because each wrong row was outnumbered by correct ones. Without the cleaning report, its higher score would have looked like a better model.

In the full fine-tune, training loss fell from 2.48 to 0.001 while validation loss was lowest at epoch 11 and rose after it; the test score had reached 13 at epoch 5. LoRA on cleaned data peaked at 12 at epoch 9 and ended at 10, though its validation loss kept falling to the last epoch. LoRA on raw data had its lowest validation loss at epoch 13, where it scored 12, and ended at 11. On a dataset this small, the loss and the score didn’t always point to the same epoch.

## What the test shows

- On a laptop with no graphics card, Ollama was about twice as fast as LM Studio on its defaults and used the least memory, from the same model file.
- The app changed the answers: the same file at temperature 0 scored 10 to 12 out of 15 depending on the app and its settings, and Q4 against Q8 changed fewer answers than switching app did.
- Defaults weren’t always local or small: Ollama’s chat opened on a cloud model, Jan’s chat had web search switched on, Jan downloaded a 2.86 GB model on first launch without asking, and LM Studio suggested a 6.33 GB model for this 8 GB laptop.
- All three local servers listened only on 127.0.0.1. Jan’s answered without an API key.
- Fine-tuning taught a 135M model facts it had never seen in 8 to 12 minutes of laptop CPU time: from 1 of 15 to 10 to 12, on questions worded differently from the training data.
- LoRA saved a 3.6 MB file instead of 513 MB, but here it scored lower and lost more general knowledge than the full fine-tune.
- Test questions left in the training file raised the score without the model knowing more, and reading the answers caught a wrong answer the scorer had passed.

## Limits

- One laptop, two small models (Qwen2.5 1.5B, and SmolLM2 135M for fine-tuning). Speeds and answers will differ on other hardware, larger models and newer app versions.
- 15 short questions about a made-up policy, two or more runs per app; a further run could differ.
- One training run per setting, on a small dataset (60 good training rows); the LoRA and full fine-tune runs used different learning rates (1e-3 and 5e-5), as is usual for each method.
- The chat-window checks were one question per app, asked while a training run was using the CPU, and aren’t scored.
- Hosted inference platforms and the other local tools in our lists were not tested.

## Screenshots

![](https://aihustleworld.com/wp-content/uploads/2026/12/local-ai-test-2026-12-19-ollama-chat-q07.jpg)

*Ollama, chat window, Q07 (family price) with the local model: £189 is right, “per hour” is wrong (19 December 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/12/local-ai-test-2026-12-19-ollama-chat-default-cloud-model.jpg)

*Ollama, a new chat opens on a cloud model (glm-5.3-flash:cloud), not a local one (19 December 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/12/local-ai-test-2026-12-19-jan-chat-default-4b-model.jpg)

*Jan, a new chat opens on Jan-v3.5-4B, the 2.86 GB model it downloaded on first launch (19 December 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/12/local-ai-test-2026-12-19-jan-chat-q04-web-search.jpg)

*Jan, chat window, Q04 (open on Tuesdays?): the model runs a web search instead of reading the policy (19 December 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/12/local-ai-test-2026-12-19-jan-chat-q04-answer.jpg)

*Jan, chat window, Q04: wrong answer after the web search (the policy says closed every Tuesday) (19 December 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/12/local-ai-test-2026-12-19-jan-web-search-on-by-default.jpg)

*Jan, Settings, Web Search: on, provider Exa, no API key (19 December 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/12/local-ai-test-2026-12-19-jan-local-api-server.jpg)

*Jan, Local API Server running on 127.0.0.1:1337 (19 December 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/12/local-ai-test-2026-12-19-lmstudio-chat-q13.jpg)

*LM Studio, chat window, Q13 (translate into French): “Le canot à moteur est rouge”, wrong (19 December 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/12/local-ai-test-2026-12-19-lmstudio-first-run-suggests-6.33gb-model.jpg)

*LM Studio, first run: suggests a 6.33 GB model on this 8 GB laptop (19 December 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/12/local-ai-test-2026-12-19-lmstudio-load-settings-default-1-thread.jpg)

*LM Studio, load settings: CPU thread pool size 1 by default on this 2-core laptop (19 December 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/12/local-ai-test-2026-12-19-lmstudio-models-q4-vs-q8.jpg)

*LM Studio, the two files used in part B: Q4_K_M (1.04 GB) and Q8_0 (1.76 GB) (19 December 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/12/local-ai-test-2026-12-19-ft-clean-report.jpg)

*Part C: the cleaning script’s report on the 78-row raw file (19 December 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/12/local-ai-test-2026-12-19-ft-full-epochs.jpg)

*Part C: full fine-tune, loss and script scores after every epoch (epoch 15 is 12, not 13, read by hand) (19 December 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/12/local-ai-test-2026-12-19-ft-lora-vs-full.jpg)

*Part C: LoRA on the cleaned data, 921,600 trainable weights (0.685%), 3.55 MB saved, loss and scores per epoch (19 December 2026)*

![](https://aihustleworld.com/wp-content/uploads/2026/12/local-ai-test-2026-12-19-ft-before-after.jpg)

*Part C: full fine-tune answers after epoch 15; the first is marked PASS by the script but is wrong (19 December 2026)*

This is one of 14 tests. See them all, with dates, tools and who ran each one, on our [AI test files](https://aihustleworld.com/test-files) page. This page is laid out like our other recent test pages: the raw files to download, the articles that use the test, how it was run, the results, what the test shows, its limits and the screenshots. That way you can compare tests side by side, or rerun this one with the same prompts and files on another machine.

