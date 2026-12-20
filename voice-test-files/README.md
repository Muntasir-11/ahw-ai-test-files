# Bengali and English Text-to-Speech Tests: ElevenLabs, Cartesia and Murf

> Original page, with screenshots and the latest version: **[https://aihustleworld.com/voice-test-files](https://aihustleworld.com/voice-test-files)**  
> Published by [AI Hustle World](https://aihustleworld.com/). Licence: CC BY 4.0 (see the repository README).

How well do voice tools read a sentence that switches between Bengali and English? From October 8 to 11, 2026, Muntasir Ahmad Chowdhury tested ElevenLabs, Cartesia and Murf on the same 12 lines: six in English and six mixing both languages. He accepted all 12 first takes from each tool, including a line with Bengali numerals and the name bKash. He was the only listener, and the voices and settings differed across tools. The scripts, take log and screenshots below show exactly what he judged.

The audio is not published. The tests ran on free plans, and ElevenLabs’ free plan has no commercial licence, so the clips stay offline with the founder.

These files were first published in a public GitHub repository between 8 and 11 October 2026. On 25 October 2026 they moved to this page. The records themselves were not changed in the move; only the three data files were renamed.

## Download the raw files

- [Script pack (CSV)](./ahw-voice-test-script-pack-v1.csv): the 12 lines, six in English and six in mixed Bengali and English, and what each one tests.
- [Per-take log (CSV)](./ahw-voice-test-log-2026-10.csv): one row for every take in every run, accepted or not.
- [Dubbing script (TXT)](./ahw-dub-test-script-v1.txt): the 60-second script used for the dubbing test.

## Articles that use these files

- [ElevenLabs Review](https://aihustleworld.com/2026/08/elevenlabs-review.html): run 1.
- [ElevenLabs vs Alternatives](https://aihustleworld.com/2026/08/elevenlabs-vs-alternatives.html): runs 1, 3 and 4.
- [ElevenLabs Dubbing](https://aihustleworld.com/2026/08/elevenlabs-dubbing.html): run 5 and the Dubbing screen checks.
- [ElevenLabs Voice Cloning](https://aihustleworld.com/2026/08/elevenlabs-voice-cloning.html): run 2, the clone attempt.
- [ElevenLabs for YouTube](https://aihustleworld.com/2026/08/elevenlabs-for-youtube.html): run 1.
- [Best AI Voice Generators](https://aihustleworld.com/2026/07/best-ai-voice-generators-in-2026.html): run 3 and the Resemble AI notice.

## How a run works

### The script pack

[ahw-voice-test-script-pack-v1.csv](./ahw-voice-test-script-pack-v1.csv) holds the 12 lines: six in English and six in mixed Bengali and English, the way a creator in Dhaka speaks. Each line targets one thing voice tools often get wrong: a brand name, a price with numbers, a date and time, a question, an emotional line, and a web address with abbreviations.

The lines are plain text with no tags or markup, so they can be pasted into any tool unchanged.

### Rules for a run

1. One tool, one voice, one model and one group of settings for all 12 lines. If a tool has no single voice that reads both English and Bengali, the six mixed lines are run with one Bengali voice, and the log names both voices.
2. Each line is generated once, then listened to.
3. A take is rejected if a word is mispronounced, if a number, price or date is read wrongly, if the brand name is wrong, if an English or Bengali word is spoken with the wrong language’s sounds, or if there is an audible glitch.
4. A rejected line is generated again with the same text and settings, up to three takes. If the third take fails, the line is logged as failed.
5. Every take gets one row in [ahw-voice-test-log-2026-10.csv](./ahw-voice-test-log-2026-10.csv), accepted or not.
6. A screenshot of the credit balance is taken before and after each run.

### The numbers we report

- **Credits used:** the balance before the run minus the balance after.
- **Retake rate:** the lines that needed more than one take, divided by 12.
- **Cost per finished minute:** nothing was paid for a free-plan run, so this figure is worked out. It is the credits used in the run, retakes included, multiplied by the price per credit of the cheapest paid plan on the test date, and divided by the minutes of accepted audio. The plan’s regular monthly price is used, not a first-month discount.

### Who does what

Muntasir Ahmad Chowdhury, founder of AI Hustle World, generates and listens to every take and decides whether it passes. The scripts, the log template and the arithmetic were prepared with AI assistance.

## The runs

| Run | Tool | Plan | Status |
| --- | --- | --- | --- |
| 1 | ElevenLabs, Eleven v4, stock voice | Free | Done on 8 October 2026. See [the notes below](#run-1-elevenlabs) |
| 2 | ElevenLabs, Instant Voice Clone | Free | Not possible. The app asked for an upgrade at the save step on 10 October 2026. See [the notes below](#run-2-voice-clone) |
| 3 | Cartesia, Sonic 3.6, two stock voices | Free | Done on 11 October 2026. See [the notes below](#run-3-cartesia) |
| 4 | Murf, one stock voice | Free | Done on 11 October 2026. See [the notes below](#run-4-murf) |
| 5 | ElevenLabs Dubbing v1, one 66-second clip, English to Hindi | Free | Done on 11 October 2026. See [the notes below](#run-5-dubbing) |

## Run 1: ElevenLabs, Eleven v4, stock voice

| Date | 8 October 2026, 14:37 to 14:47 UTC |
| --- | --- |
| Tool and plan | ElevenLabs, Free plan |
| Model | Eleven v4 |
| Voice | Roger – Laid-Back, Casual, Resonant |
| Settings | Speed 100, stability 50, similarity 75 (the defaults), Auto-tag not used |
| Script | [ahw-voice-test-script-pack-v1.csv](./ahw-voice-test-script-pack-v1.csv), 12 lines, 1,141 characters |
| Generated and judged by | Muntasir Ahmad Chowdhury |

### Result

| Measure | Value |
| --- | --- |
| Lines accepted on the first take | 12 of 12 |
| Lines that needed a retake | 0 of 12 (0%) |
| Lines that failed after three takes | 0 |
| Accepted audio | 95.35 seconds (1.59 minutes) |
| Credit balance before | 10,000 remaining |
| Credit balance after | 8,974 remaining |
| Credits used | 1,026 |

All six English lines and all six mixed Bengali and English lines were judged correct on the first take. No words, prices, dates or brand names were logged as wrong.

### Listener’s notes

- The founder listened to both versions of every line before recording a result.
- In the six mixed lines, the voice sounded like a Bengali speaker, in the founder’s judgement.

### Cost per finished minute

Nothing was paid, because the run used the Free plan. Worked out at the regular price of the cheapest paid plan on the test date (Starter, $6 a month for 30,000 credits, which is $0.0002 a credit):

- 1,026 credits is $0.21 for 1.59 minutes of accepted audio, or about **$0.13 per finished minute**.
- That is about 646 credits per finished minute.

### What the history showed

- Each press of “Generate speech” produced two entries in the history. One showed a credit charge and the other showed “0 credits used”.
- Ten of the twelve charged entries were opened. Each showed a charge equal to the character count of its line. The entries for lines 05 and 06 were not opened.
- If lines 05 and 06 follow the same rule, the charged entries add up to 1,141 credits. The balance fell by 1,026. The gap is 115 credits, which is the size of line 01. We do not know the reason for the gap. The figures above use the balance, as the rules in the README say.
- After the run, the same Bengali text was opened with the stock voice Adam selected. The app showed the hint “Use a Bengali voice for best results” under the voice picker ([2026-10-08-bengali-voice-hint-adam.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-08-bengali-voice-hint-adam.jpg)). The run itself used Roger.

### Limits of this run

- One voice, one model and twelve short lines.
- One listener judged every take.
- The audio is kept offline. The Free plan does not include a commercial licence.

### Evidence

- [2026-10-08-settings-before-run-1.png](https://aihustleworld.com/wp-content/uploads/2026/08/2026-10-08-settings-before-run-1.png)
- [2026-10-08-credits-before-free-plan.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-08-credits-before-free-plan.jpg)
- [2026-10-08-credits-after-run-1.jpg](https://aihustleworld.com/wp-content/uploads/2026/08/2026-10-08-credits-after-run-1.jpg)
- [2026-10-08-bengali-voice-hint-adam.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-08-bengali-voice-hint-adam.jpg)
- [ahw-voice-test-log-2026-10.csv](./ahw-voice-test-log-2026-10.csv)

### Screenshots

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-08-bengali-voice-hint-adam.jpg)

*2026-10-08-bengali-voice-hint-adam.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/08/2026-10-08-settings-before-run-1.png)

*2026-10-08-settings-before-run-1.png*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-08-credits-before-free-plan.jpg)

*2026-10-08-credits-before-free-plan.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/08/2026-10-08-credits-after-run-1.jpg)

*2026-10-08-credits-after-run-1.jpg*

## Instant Voice Clone attempt on the Free plan

| Date | 10 October 2026 |
| --- | --- |
| Tool and plan | ElevenLabs, Free plan |
| Feature | Instant Voice Clone |
| Voice | The founder’s own voice, recorded for this attempt |
| Outcome | No clone was created. The app asked for an upgrade at the save step. |

### What happened

1. The Create voice window listed Instant Voice Clone with no lock. Professional Voice Clone was locked, with a note that it needs the Creator plan or higher. The window showed 0 of 3 voices created.
2. The upload screen asked for at least 10 seconds of audio, as files of up to 10 MB each or a recording made in the browser.
3. The founder supplied a recording of his own voice, named the voice, chose a language label and ticked the consent statement.
4. Pressing “Save voice” opened a window titled “Upgrade to use your cloned voice”. It offered Starter at $1 for the first month and $6 a month after that, or $5 a month billed annually.

No subscription was bought, so no clone exists and no clone audio was generated or judged.

### Evidence

- [2026-10-10-create-voice-options-free-plan.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-create-voice-options-free-plan.jpg)
- [2026-10-10-ivc-upload-screen-free-plan.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-ivc-upload-screen-free-plan.jpg)
- [2026-10-10-ivc-voice-details-and-consent.png](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-ivc-voice-details-and-consent.png)
- [2026-10-10-ivc-upgrade-screen-at-save.png](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-ivc-upgrade-screen-at-save.png)

### Screenshots

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-create-voice-options-free-plan.jpg)

*2026-10-10-create-voice-options-free-plan.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-ivc-upload-screen-free-plan.jpg)

*2026-10-10-ivc-upload-screen-free-plan.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-ivc-voice-details-and-consent.png)

*2026-10-10-ivc-voice-details-and-consent.png*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-ivc-upgrade-screen-at-save.png)

*2026-10-10-ivc-upgrade-screen-at-save.png*

## Run 3: Cartesia, Sonic 3.6, two stock voices

| Date | 11 October 2026, 07:45 to 07:50 UTC |
| --- | --- |
| Tool and plan | Cartesia, Free plan |
| Model | Sonic 3.6 |
| Voices | Daniel – Modern Assistant for lines 01 to 06, Rubel – City Guide for lines 07 to 12 |
| Settings | Speed 1.0x, volume 1.0x, no emotion chosen, language set to Auto-detect, 44.1 kHz |
| Script | [ahw-voice-test-script-pack-v1.csv](./ahw-voice-test-script-pack-v1.csv), 12 lines, 1,141 characters |
| Generated and judged by | Muntasir Ahmad Chowdhury |

### Why two voices

The rules ask for one voice for all 12 lines. Cartesia’s voice picker, filtered to Bengali, listed five voices, and none of the English voices was among them. So the six English lines used one English voice and the six mixed lines used one Bengali voice, as rule 1 in the README allows.

### Result

| Measure | Value |
| --- | --- |
| Lines accepted on the first take | 12 of 12 |
| Lines that needed a retake | 0 of 12 (0%) |
| Lines that failed after three takes | 0 |
| Accepted audio | 85.28 seconds (1.42 minutes) |
| Credit balance before | 20,000 remaining |
| Credit balance after | 18,647 remaining |
| Credits used | 1,353 |

All six English lines and all six mixed Bengali and English lines were judged correct on the first take. No words, prices, dates or brand names were logged as wrong.

### Two extra generations

The history shows 14 generations, not 12. Lines 04 and 12 were each generated twice within the same minute. The founder reported both lines correct on take 1, and the reason for the second generation was not recorded. The log keeps both extra generations as take 2, marked “not judged”. They cost 212 credits, and the figures below include them, because the README counts every credit used in a run.

### Cost per finished minute

Nothing was paid, because the run used the Free plan. Worked out at the regular price of the cheapest paid plan on the test date (Pro, $5 a month for 100,000 credits, which is $0.00005 a credit):

- 1,353 credits is $0.07 for 1.42 minutes of accepted audio, or about **$0.05 per finished minute**.
- That is about 952 credits per finished minute.
- Without the two extra generations it would be 1,141 credits, about $0.04 per finished minute.

### How the figures were read

- Credits: the Subscription page showed “Model Credits Remaining” as 20,000 before the run and 18,647 after. The same page prices text to speech at 1 credit per character, and the 14 generations add up to exactly 1,353 characters.
- Clip lengths: the history does not show a length. Each entry was played once in the browser with the sound off, and the lengths of the audio pieces the app streamed were added up. The figures are good to about a tenth of a second.
- Times: the history shows local time to the minute. The log gives the same times in UTC.

### Limits of this run

- Two voices, one model and twelve short lines.
- One listener judged every take.
- The audio was not downloaded. Cartesia’s pricing page lists a commercial licence from the Pro plan up.

### Evidence

- [2026-10-10-cartesia-credits-before.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-cartesia-credits-before.jpg)
- [2026-10-10-cartesia-settings-before.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-cartesia-settings-before.jpg)
- [2026-10-11-cartesia-credits-after-run-3.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-cartesia-credits-after-run-3.jpg)
- [2026-10-11-cartesia-history-run-3-part-1.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-cartesia-history-run-3-part-1.jpg)
- [2026-10-11-cartesia-history-run-3-part-2.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-cartesia-history-run-3-part-2.jpg)
- [ahw-voice-test-log-2026-10.csv](./ahw-voice-test-log-2026-10.csv)

### Screenshots

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-cartesia-credits-before.jpg)

*2026-10-10-cartesia-credits-before.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-cartesia-settings-before.jpg)

*2026-10-10-cartesia-settings-before.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-cartesia-credits-after-run-3.jpg)

*2026-10-11-cartesia-credits-after-run-3.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-cartesia-history-run-3-part-1.jpg)

*2026-10-11-cartesia-history-run-3-part-1.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-cartesia-history-run-3-part-2.jpg)

*2026-10-11-cartesia-history-run-3-part-2.jpg*

## Run 4: Murf, one stock voice

| Date | 11 October 2026 |
| --- | --- |
| Tool and plan | Murf Studio, Free plan |
| Voice | Ken (M), labelled Gen 2 and MultiNative in the app |
| Settings | Pitch 0%, speed 0%. Lines 01 to 06: language English – US & Canada, style Conversational. Lines 07 to 12: language Bangla – India, style Angry on the first pass (see below) |
| Script | [ahw-voice-test-script-pack-v1.csv](./ahw-voice-test-script-pack-v1.csv), 12 lines, 1,141 characters |
| Generated and judged by | Muntasir Ahmad Chowdhury |

### Result

| Measure | Value |
| --- | --- |
| Lines accepted on the first take | 12 of 12 |
| Lines that needed a retake because something was read wrongly | 0 of 12 (0%) |
| Lines that failed after three takes | 0 |
| Accepted audio | 97.8 seconds (1.63 minutes) |
| Voice generation time before | 10:00 of 10 minutes available |
| Voice generation time after the first pass | 8:22 available |
| Voice generation time after the second pass | 7:32 available |
| Generation time used | 2 minutes 28 seconds |

All six English lines and all six mixed Bengali and English lines were judged correct on the first take. No words, prices, dates or brand names were logged as wrong.

### The style changed on its own

The project was set up with the style Conversational. When the block language was switched from English to Bangla – India for line 07, Murf set the style of that block to Angry, and every block added after it copied that setting. It was not noticed during the run, so lines 07 to 12 were generated and judged in the Angry style.

After the run the six mixed lines were generated a second time, in new blocks with the style set back to Conversational. No separate listening result was recorded for that second pass, so the log marks those six generations “not judged”. The result above rests on the first pass.

What this means for the comparison: the judgement that the words, numbers and names were right stands. The tone of Murf’s six mixed lines was not the tone used for the other tools.

### Language name

Murf’s voice picker has no entry called “Bengali”. A search for “Bengali” in the language list returned nothing. The language is listed as “Bangla – India”.

### Cost per finished minute

Nothing was paid, because the run used the Free plan. Murf sells voice generation time, not credits. Worked out at the regular monthly price of the cheapest paid plan on the test date (Creator, $29 a month for 2 hours of voice generation, which is about $0.24 a minute):

- One pass of the 12 lines used 97.8 seconds and produced 97.8 seconds of accepted audio, so about **$0.24 per finished minute**.
- Counting the second pass as well, 2 minutes 28 seconds were used for the same 1.63 minutes of accepted audio, or about **$0.37 per finished minute**.
- On annual billing the Creator plan is $19 a month for 24 hours a year, which would be about $0.16 a minute for one pass.

### How the figures were read

- Clip lengths: each block shows its length when it is selected.
- Generation time: the counter at the top of the project.
- The app does not show when each block was generated, so the log has no clock times for this run.

### Limits of this run

- One voice and twelve short lines.
- One listener judged every take.
- The Free plan has no downloads and no commercial rights, so the audio exists only inside the Murf project.

### Evidence

- [2026-10-10-murf-settings-and-minutes-before.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-murf-settings-and-minutes-before.jpg)
- [2026-10-10-murf-bangla-india-voices.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-murf-bangla-india-voices.jpg)
- [2026-10-10-murf-search-bengali-no-result.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-murf-search-bengali-no-result.jpg)
- [2026-10-11-murf-run-4-block-1-english-conversational.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-murf-run-4-block-1-english-conversational.jpg)
- [2026-10-11-murf-run-4-block-7-bangla-angry-style.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-murf-run-4-block-7-bangla-angry-style.jpg)
- [2026-10-11-murf-run-4-block-12-minutes-after.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-murf-run-4-block-12-minutes-after.jpg)
- [2026-10-11-murf-run-4-block-13-bangla-conversational.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-murf-run-4-block-13-bangla-conversational.jpg)
- [2026-10-11-murf-run-4-block-18-minutes-after.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-murf-run-4-block-18-minutes-after.jpg)
- [ahw-voice-test-log-2026-10.csv](./ahw-voice-test-log-2026-10.csv)

### Screenshots

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-murf-settings-and-minutes-before.jpg)

*2026-10-10-murf-settings-and-minutes-before.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-murf-bangla-india-voices.jpg)

*2026-10-10-murf-bangla-india-voices.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-murf-search-bengali-no-result.jpg)

*2026-10-10-murf-search-bengali-no-result.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-murf-run-4-block-1-english-conversational.jpg)

*2026-10-11-murf-run-4-block-1-english-conversational.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-murf-run-4-block-7-bangla-angry-style.jpg)

*2026-10-11-murf-run-4-block-7-bangla-angry-style.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-murf-run-4-block-12-minutes-after.jpg)

*2026-10-11-murf-run-4-block-12-minutes-after.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-murf-run-4-block-13-bangla-conversational.jpg)

*2026-10-11-murf-run-4-block-13-bangla-conversational.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-murf-run-4-block-18-minutes-after.jpg)

*2026-10-11-murf-run-4-block-18-minutes-after.jpg*

## Dubbing test: one clip, English to Hindi

| Date | 11 October 2026, created at 09:22 UTC |
| --- | --- |
| Tool and plan | ElevenLabs, Free plan |
| Feature and model | Automatic Dubbing, Dubbing v1 |
| Source | The founder’s own recording, “Test Recording.mp4”, 1 minute 6 seconds, one speaker, English |
| Target language | Hindi |
| Settings | Source language Auto-Detect, Detect speakers and Disable cloning left untouched |
| Listened to and judged by | Muntasir Ahmad Chowdhury, who understands Hindi |

### Why v1 and why Hindi

- The Free plan’s monthly credits cover 0.4 minutes of Dubbing v2 or 5 minutes of Dubbing v1, according to the pricing page on 10 October 2026. A one-minute clip only fits on v1.
- Bengali was not offered as a target language in either model’s menu, so the test could not dub into Bengali. Hindi is a language the founder can judge.

### Result

| Check | Result |
| --- | --- |
| Did the dub finish | Yes, in about one minute |
| The founder’s name | Right |
| The price, $19.99 | Right |
| The date | Right |
| The web address, aihustleworld.com | Partly right |
| Does it sound like the founder’s voice | Yes |
| Does the Hindi sound natural | Yes |
| Watermark or added sound heard | No |

### Credits

| Quote shown beside the start button, with the Watermark option on | 2,209 credits |
| --- | --- |
| Credits used, as shown in the finished dub’s details | 3,311.93 |
| “Watermarked” in the finished dub’s details | No |
| Credits used on the account before | 1,026 of 10,000 |
| Credits used on the account after | 4,338 of 10,000 |

The quote and the charge differ. 2,209 credits is the watermarked rate of 2,000 credits a minute for a 66-second clip. 3,312 credits is the rate without a watermark, 3,000 credits a minute. The finished dub is recorded as not watermarked. The records do not show whether the Watermark option was switched off between the screenshot and the start, so we report both numbers and draw no conclusion about why they differ.

At the Creator plan’s credit price on the test date ($22 for 121,000 credits), 3,312 credits is about $0.60, or about $0.55 for each dubbed minute.

### What was not tested

- Dubbing v2, the default model. The Free allowance was too small for this clip.
- Dubbing Studio editing. The finished dub shows an “Edit in Studio” button, and it was not pressed.
- More than one speaker, background music, or a clip longer than about a minute.
- Lip sync, which ElevenLabs’ documentation does not list as a dubbing feature.

### Files

- The script: [ahw-dub-test-script-v1.txt](./ahw-dub-test-script-v1.txt). The founder was asked to say the actual day and date when recording.
- The recording and the dub are kept offline. The Free plan does not include a commercial licence.

### Evidence

- [2026-10-10-elevenlabs-credits-before-dub.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-elevenlabs-credits-before-dub.jpg)
- [2026-10-11-dub-settings-and-quote-before-start.png](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-dub-settings-and-quote-before-start.png)
- [2026-10-11-dub-in-list.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-dub-in-list.jpg)
- [2026-10-11-dub-details-watermark-and-credits.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-dub-details-watermark-and-credits.jpg)
- [2026-10-11-elevenlabs-credits-after-dub.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-elevenlabs-credits-after-dub.jpg)

### Screenshots

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-elevenlabs-credits-before-dub.jpg)

*2026-10-10-elevenlabs-credits-before-dub.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-dub-settings-and-quote-before-start.png)

*2026-10-11-dub-settings-and-quote-before-start.png*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-dub-in-list.jpg)

*2026-10-11-dub-in-list.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-dub-details-watermark-and-credits.jpg)

*2026-10-11-dub-details-watermark-and-credits.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-11-elevenlabs-credits-after-dub.jpg)

*2026-10-11-elevenlabs-credits-after-dub.jpg*

## Vendor page and app checks, 10 October 2026

These are things we read or saw on 10 October 2026. Nothing here is a listening test. No audio was generated.

### ElevenLabs Dubbing screen, Free account

The Dubbing page was opened in the founder’s Free account. No file was uploaded and no dub was created.

| What the screen showed | Dubbing v2 | Dubbing v1 |
| --- | --- | --- |
| Label in the model picker | “Alpha”, selected by default | Legacy, opens Dubbing Studio projects |
| Languages, as labelled in the picker | 92 | 29 |
| Controls beside the upload box | Speaker similarity | Detect speakers, Disable cloning |
| Bengali in the language menu | No | No |

The 29 languages in the v1 menu were: English, Chinese, Spanish, Hindi, Portuguese, French, German, Japanese, Arabic, Russian, Korean, Indonesian, Italian, Dutch, Turkish, Polish, Swedish, Filipino, Malay, Romanian, Ukrainian, Greek, Czech, Danish, Finnish, Bulgarian, Croatian, Slovak and Tamil.

ElevenLabs’ dubbing documentation, read the same day, says Dubbing v1 supports the same languages as the Eleven v3 model and lists Bengali for v1. The app menu did not offer it.

Evidence:

- [2026-10-10-dubbing-model-picker-free-account.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-dubbing-model-picker-free-account.jpg)
- [2026-10-10-dubbing-v1-language-menu.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-dubbing-v1-language-menu.jpg)
- [2026-10-10-dubbing-v2-language-menu.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-dubbing-v2-language-menu.jpg)

### ElevenLabs pricing page, Automatic Dubbing tab

Minutes each plan’s monthly credits would buy if spent only on dubbing, and the listed price of an extra minute.

| Plan | v2 minutes | Extra v2 minute | v1 minutes, watermarked | Extra v1 minute, watermarked | v1 minutes, no watermark | Extra v1 minute, no watermark |
| --- | --- | --- | --- | --- | --- | --- |
| Free | 0.4 | $4.91 | 5 | $0.73 | 0 | $1.09 |
| Starter | 2 | $2.70 | 15 | $0.40 | not offered | not offered |
| Creator | 9 | $2.45 | 61 | $0.36 | 40 | $0.55 |
| Pro | 44 | $2.23 | 300 | $0.33 | 200 | $0.50 |
| Scale | 133 | $2.24 | 900 | $0.33 | 600 | $0.50 |
| Business | 444 | $2.23 | 3,000 | $0.33 | 2,000 | $0.50 |

Evidence: [2026-10-10-elevenlabs-dubbing-minutes-by-plan.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-elevenlabs-dubbing-minutes-by-plan.jpg)

### Resemble AI

The page `resemble.ai/products/voice-creation` redirected to `resemble.ai/product-notice`. The notice is headed “This product is no longer available”. It says the company has stopped offering voice generation as a commercial product and now works on AI detection, watermarking and security, and that the voice models it built remain open and free for research and development.

The Resemble pricing page listed detection plans only: Flex at $0 a month, Team at $280 a month and Business at $800 a month, the last two billed annually.

Evidence: [2026-10-10-resemble-product-notice.jpg](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-resemble-product-notice.jpg)

### Free plans of the alternatives

Read on each vendor’s pricing page.

| Tool | Free allowance | Commercial use on the free plan |
| --- | --- | --- |
| ElevenLabs | 10,000 credits a month | No |
| Murf | 10 minutes of voice generation, no downloads | No |
| Speechify Studio | 600 Studio credits | No |
| Descript | 60 minutes of media a month, 100 one-time AI credits | Not stated on the pricing page |
| Cartesia | 20,000 credits a month | Commercial licence listed from the Pro plan |

Other figures read the same day: Murf Creator $29 a month or $19 a month billed annually, Murf Business $99 or $66; Cartesia Pro $5, Startup $49, Scale $299, current model Sonic 3.6 with 44 listed languages including Bengali; Speechify Studio Starter $100 a year, Creator $300 a year.

### Screenshots

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-dubbing-model-picker-free-account.jpg)

*2026-10-10-dubbing-model-picker-free-account.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-dubbing-v1-language-menu.jpg)

*2026-10-10-dubbing-v1-language-menu.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-dubbing-v2-language-menu.jpg)

*2026-10-10-dubbing-v2-language-menu.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-elevenlabs-dubbing-minutes-by-plan.jpg)

*2026-10-10-elevenlabs-dubbing-minutes-by-plan.jpg*

![](https://aihustleworld.com/wp-content/uploads/2026/10/2026-10-10-resemble-product-notice.jpg)

*2026-10-10-resemble-product-notice.jpg*

This is one of 14 tests. See them all, with dates, tools and who ran each one, on our [AI test files](https://aihustleworld.com/test-files) page.

