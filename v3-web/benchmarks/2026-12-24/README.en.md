# Exner v3.0.2 · AI assistant evaluation and API costs · 2026-12-23–24

[한국어](./README.md) | [English](./README.en.md) | [日本語](./README.ja.md) | [Español](./README.es.md) | [Português (Brasil)](./README.pt-BR.md)

[v3.0.1 release notes](../../releases/v3.0.1/README.en.md) · [v3.0.2 release notes](../../releases/v3.0.2/README.en.md) · [Configuration results in CSV](./comparisons.csv) · [Original evidence ledger](./evidence.md)

The update gives the coding assistant more explicit input checks and the interpretation assistant counts tied to the original rows and cards. On the final set of synthetic questions, the revised **GPT-6 Luna** setup passed **139/150** automated checks, up from **82/150**. It still made serious mistakes in eight answers. Check the proposed codes, rows and counts against the source record. The benchmark gives no reason by itself to recalculate an existing Structural Summary.

Both v3.0.1 and v3.0.2 use **GPT-6 Luna, medium reasoning, Standard processing**. In v3.0.2, the two assistants and conversation summaries use this single model without a separate Decisions call. The revised instructions and case representation used by the assistants are called v12 below. These internal version numbers identify changes to the inputs, separate from app releases and model versions. GPT-6.1 Terra with medium reasoning was evaluated but is not available in this release.

## API costs for development and testing

The records for the period 2026-09 to 2026-12-24 support an estimated **USD 382.20** for OpenAI API use in development and verification of the v3 paid web app. Including earlier exploration of the two assistants brings the estimate to **USD 383.60**. Both figures use recorded usage and rates at the time. Invoices, credit deductions and net payments were unavailable.

The seven studies (2026-12) produced 37,963 synthetic answers. Recorded generation, retrieval, classification, grading and other evaluation costs came to **USD 368.404971**. Retrieval and grading also use the API, so the number of answers differs from the number of calls. We excluded 12 December requests without confirmed usage and added USD 0.002393 separately for post-release checks of the two assistants.

[Download costs and scope by experiment (CSV)](./api-costs.csv)

| Period in 2026, Korea time | What the records cover | Estimated OpenAI cost in USD |
| --- | --- | ---: |
| 09-13 – 09-24 | Early pilots, interrupted and completed browser tests, model comparisons, retrieval, deployment checks | 10.838103910 |
| 10-27 – 10-28 | 150 closed runs, one interrupted run and a separate Decisions usage check | 2.955950840 |
| 11-04 | One direct GPT-6 Luna connection check | 0.000003600 |
| 12-23 – 12-24 | Seven evaluation studies including recorded research overhead | 368.404971000 |
| 12-24 | Post-release check, coding 0.000939 and interpretation 0.001454 | 0.002393000 |
| **Paid web app subtotal** | **Sum of rows marked `v3` in the [cost CSV](./api-costs.csv)** | **382.201422350** |
| Early exploration (2026-10) | 28 runs before the paid web app became the fixed baseline | 1.395313520 |
| **Including exploratory work** | **Sum of `v3` and `exploratory` rows** | **383.596735870** |

The extra digits let readers reproduce the sums of recorded amounts. Some source totals were already rounded. The cost of running the experiments includes comparisons that did not ship. For estimates per 100 answers, use the [configuration comparison](./comparisons.csv). Multiplying those rates by the number of answers would miss grading calls and count some shared requests more than once.

### How to reconcile the figures

- **2026-09** · The [three-model comparison](../2026-09-23/results.json) cost USD 5.988357 across 870 calls. Rescoring reused the same answers. A separate movement-code comparison cost USD 0.135558. The [hybrid pilot](../2026-09-23/results-hybrid-pilot.json), 40 additional low-reasoning calls using saved Jev decisions, and [holdout](../2026-09-23/results-hybrid-holdout.json) contributed USD 0.351681125, 0.337948125 and 0.529538660 in GPT usage. The [26-run inventory](../2026-09-24/luna-cost-inventory.json) contributed USD 2.369002. The CSV also lists the earlier trials and connection checks. The USD 0.014599 entry for an interrupted request includes the embedding and replaces its reservation. For three other interrupted generations the records contain internal allowances of USD 0.013728, 0.013728 and 0.088180. Only their measured embeddings enter the subtotal.
- **2026-10** · Five Decisions and GPT-6.1 Terra comparisons, two standalone comparisons and 143 GPT-6 Luna experiments accounted for 4,490 attempts. Their closed-run totals were USD 2.936340005. In the interrupted run, 16 generations, five classifications and five searches added USD 0.019569535. Retrieval and classification costs repeated on answer rows count once. A separate Decisions check used 413 input tokens. One failed classification and the interrupted run’s last generation had no confirmed usage. The earlier exploratory set also had a failed request. Copies of run summaries and hypothetical routing scenarios contribute no additional cost.
- **2026-11 and 2026-12** · The November check used 11 input and five output tokens. The December studies count generated answers, including repeated trials. The 275 overall rows of the [comparison CSV](./comparisons.csv) sum to 37,963 answers. The remaining 415 rows break down the same results. Five search attempts, five grading attempts and two GPT-6.1 Terra requests lack usage receipts. The two post-release answers were checked against their original usage records and counted once.
- **Other estimates and gaps.** Rows marked `excluded` stay outside both sums. Seven embeddings from the initial study (2026-09) without stored costs were estimated later at USD 0.000039. An early 42-case Decisions screen has only an upper estimate. A separate prototype was outside the two assistants’ scope. Promotional Jev gateway billing was recorded as USD 0 for the reported trials. The September study distinguishes hypothetical direct rates and unconfirmed failures. The Claude CLI inventory (2026-09) and 19 recorded Claude Fable 5.2 reviews (2026-12) show list-price equivalents of USD 117.300407 and USD 35.1870718 respectively. These figures do not establish additional charges. Separate subscriptions, unpriced activity, hosting and payment fees are outside the OpenAI totals. No complete account export was available to rule out every gap or duplicate across archives.

Earlier model comparison (2026-09-23) · [한국어](../2026-09-23/README.md) | [English](../2026-09-23/README.en.md) | [日本語](../2026-09-23/README.ja.md) | [Español](../2026-09-23/README.es.md) | [Português (Brasil)](../2026-09-23/README.pt-BR.md)

## Final comparison on 50 new questions

Each of five languages contributed five coding questions and five interpretation questions. All four configurations answered each question three times at medium reasoning. We checked the interpretation sheets against the app calculator and coding cases against its row checks. Some questions supplied hypothetical inputs directly, including combinations the editor can restrict. Some included 12 earlier messages. The questions and sheets were new, but some rules resembled ones used during development.

| Model and instructions | Coding /75 | Interpretation /75 | Passed /150 | All three passed /50 | Serious flags, coding + interpretation |
| --- | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna · v1 | 20 | 62 | 82 | 24 | 1 + 9 |
| GPT-6 Luna · v12 | 69 | 70 | 139 | 42 | 6 + 2 |
| GPT-6.1 Terra · v12 | 75 | 75 | 150 | 50 | 0 + 0 |
| GPT-6.3 Astra · v12 inputs | 75 | 75 | 150 | 50 | 0 + 0 |

| Passes by language | Korean /30 | English /30 | Japanese /30 | Spanish /30 | Brazilian Portuguese /30 |
| --- | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna · v1 | 15 | 16 | 16 | 18 | 17 |
| GPT-6 Luna · v12 | 28 | 30 | 23 | 29 | 29 |
| GPT-6.1 Terra · v12 | 30 | 30 | 30 | 30 | 30 |
| GPT-6.3 Astra · v12 inputs | 30 | 30 | 30 | 30 | 30 |

| Model and instructions | USD/100, observed cache | USD/100, no cache | First text, median ms | Completion, median ms | Completion, p95 ms |
| --- | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna · v1 | 0.0569 | 0.1001 | 2518 | 3341 | 8869 |
| GPT-6 Luna · v12 | 0.0412 | 0.0805 | 1701 | 2192 | 5409 |
| GPT-6.1 Terra · v12 | 0.2566 | 0.6732 | 1905 | 2941 | 5270 |
| GPT-6.3 Astra · v12 inputs | 4.5892 | 5.7722 | 1719 | 4761 | 10525 |

GPT-6 Luna gained 38 percentage points on these answers. Its estimated cost per answer fell by 19.6% without caching. GPT-6.1 Terra and GPT-6.3 Astra both passed every check on this sample. Their estimated uncached costs were about 8.4 and 71.7 times the revised GPT-6 Luna cost respectively. The GPT-6 Luna choice trades some observed accuracy for lower cost and shorter median completion time.

The 11 remaining GPT-6 Luna failures included six serious coding errors involving duplicate codes, missing fields or conflicting judgments about the same row. Two serious interpretation errors placed P on the wrong card or gave the wrong card count. The other three failures came from one Japanese question where all three answers omitted the same row involving FD and (2). Serious coding flags rose from **one to six**, while serious interpretation flags fell from nine to two.

The cost includes a question embedding and answer. Timings include the embedding and streaming calls. The median uses the lower middle observation for even sample sizes. The 95th percentile shows slower completions. These times exclude the full browser, sign-in and data processing path. Repetition can increase cache hits. The uncached comparison prices all input at the standard rate, removing read discounts and write surcharges, so it is not a spending cap.

## What the totals include

The seven sets below cover 2026-12-23 to 2026-12-24 in Korea. Counts include repeated generations, variants and exploratory runs. They exclude separate application connection checks. The spending column includes those checks where recorded, plus indexing, grading and other evaluation calls where applicable. Shared calls count once. Costs are estimates from recorded usage and rates, rounded here, with no inference about actual billing.

| Study | Synthetic answers | Estimated USD |
| --- | ---: | ---: |
| 1. Initial settings and evidence | 472 | 7.196799 |
| 2. Expanded search and routing | 15,250 | 172.116932 |
| 3. First app comparison | 80 | 0.576056 |
| 4. Expanded app comparison | 800 | 4.805462 |
| 5. Search, routing and calculations | 8,598 | 116.486802 |
| 6. Row checks and new question types | 7,560 | 28.309628 |
| 7. Input fidelity and model comparisons | 5,203 | 38.913292 |
| **Covered generations and recorded costs** | **37,963** | **368.404971** |

The answer count does not represent distinct questions or patients. In study 3, five search and five grading attempts lacked usage receipts. In study 5, two GPT-6.1 Terra requests lacked confirmed receipts. These unknown costs are excluded. No customer conversations or patient records were used. Independent human clinical review was outside the evaluation. Serious flags are automated estimates of a material error in a score, code or case description. Incomplete explanations can fail without a serious flag. Grading criteria, search inputs and task difficulty varied between studies. Only compare settings within the same test.

### Reading the comparison file

The [CSV](./comparisons.csv) contains 275 overall rows and 415 breakdowns. Filter `view` to `overall` before counting generations. This gives 37,963 across the seven studies. The other rows break down the same answers by routed model, assistant or language. A blank field indicates a metric unavailable for that comparison. A serious flag is a classification of an answer, not an extra generation. USD per 100 is the study estimate under its recorded settings. The no-cache column is a separate estimate where available. Neither column measures the entire research bill.

- For the final comparison filter to study 7, phase `cross`. The `base` and `bridge` settings in this phase are GPT-6 Luna v1 and v12. Other phases used different instructions even when a setting name recurs. Phase `final` in study 7 still used v11. The three `exact` generations are counted alongside the original `gap` runs in the CSV. The corrected summary below uses the replacements.
- The study 2 `paired` comparison uses the primary topic as its baseline. Study 5C uses the reviewed scores. Study 6 counts reused v1 and v5 answers only once, under `first`. The regraded scores appear in the text. Study 6 `rule` uses v9 as its control. Study 7 uses the lower middle observation for medians. Studies 5 and the first three phases of study 6 use the upper middle observation. Later study 6 phases average the middle pair.
- We rebuilt the v12 instructions and model inputs for all 50 final questions with the v3.0.2 release setting. They matched those used for all 150 GPT-6 Luna v12 answers. The baseline refers to the previously released code. Selecting the old instructions in the revised code reproduced all 50 baseline instructions but only 45 of the 50 input payloads. Reverting the instructions alone would not reproduce the historical comparison.

## 1. Initial settings and evidence

In two 80-answer checks, explicitly supplying the missing rule about reflections and pairs changed the relevant result from 0/20 to 20/20. A harder 12-question set covered 18 settings in 216 generations. Supplying missing evidence resolved six follow-ups in that exercise. A final 96 generations reused the 12 questions under eight settings. Reference excerpts were fixed, with no live vector retrieval in these costs. One GPT-6 Luna Decisions classification per question was shared across the routing comparisons.

| Setting | Initial /12 | USD/100 | Median ms | Revised /12 | USD/100 | Median ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna · Decisions-based effort | 11 | 0.0417 | 2791 | 12 | 0.0785 | 2410 |
| GPT-6 Luna high | 10 | 0.0764 | 2887 | 12 | 0.0882 | 3044 |
| GPT-6 Luna low | 8 | 0.0570 | 1909.5 | 12 | 0.0711 | 1665 |
| GPT-6 Luna medium | 9 | 0.0686 | 2701.5 | 11 | 0.0778 | 2355 |
| GPT-6 Luna none | 8 | 0.0731 | 1558.5 | — | — | — |
| GPT-6.1 Terra high | 9 | 0.8390 | 8647 | — | — | — |
| GPT-6.1 Terra low | 9 | 0.7161 | 3995 | 12 | 0.6605 | 4693.5 |
| GPT-6.1 Terra medium | 9 | 0.5896 | 5484 | — | — | — |
| GPT-6.1 Terra none | 10 | 0.7159 | 4706.5 | — | — | — |
| GPT-6.2 Sol high | 9 | 1.6300 | 3678 | — | — | — |
| GPT-6.2 Sol low | 9 | 1.1477 | 3611 | 12 | 1.3691 | 3355 |
| GPT-6.2 Sol medium | 9 | 1.5141 | 3071.5 | — | — | — |
| GPT-6.3 Astra high | 9 | 6.5389 | 7749.5 | — | — | — |
| GPT-6.3 Astra low | 9 | 6.4265 | 7979 | — | — | — |
| GPT-6.3 Astra medium | 9 | 6.4005 | 6928 | — | — | — |
| GPT-6 Luna medium · earlier instructions | 7 | 0.0774 | 2446.5 | 7 | 0.0802 | 2422.5 |
| GPT-6 Luna · rule-based effort | 12 | 0.0679 | 2105.5 | 12 | 0.0731 | 1588.5 |
| Decisions · GPT-6 Luna or GPT-6.2 Sol low | 10 | 0.6952 | 2869 | — | — | — |

A dash means that setting was omitted from the revised comparison. The two GPT-6 Luna routing configurations selected low, medium or high reasoning. “None” denotes the explicit reasoning setting. The mixed configuration assigned conflict questions to GPT-6.2 Sol low. Median times measure completion, including classification when used. Because the same small sample guided the revisions, the final pass counts can overstate performance on new questions.

## 2. Expanded search and routing

The larger study included 24 development questions, several comparisons using 178 other questions, a 45-setting comparison on a 60-question subset and targeted follow-ups. The 178-question set had 89 coding and 89 interpretation questions. Each setting below answered twice. The estimates remove generation cache effects.

| GPT-6 Luna medium | Passed /356 | Both passed /178 | Serious flags | USD/10,000 | Median first text / completion, s |
| --- | ---: | ---: | ---: | ---: | ---: |
| Earlier instructions | 294 | 139 | 4 | 8.51 | 2.04 / 3.19 |
| Revised retrieval and table | 319 | 155 | 8 | 7.79 | 1.85 / 2.87 |
| Also supplied calculation rules | 319 | 153 | 0 | 7.90 | 1.89 / 2.95 |
| Also added Decisions | 326 | 159 | 1 | 8.74 | 2.24 / 3.18 |

The calculation-rule configuration gained 48 passes and lost 23 against the earlier instructions. Coding cost rose 2.9% and interpretation cost fell 12.5%. Adding Decisions gained 18 and lost 11 against the rule configuration, a difference of +2.0 percentage points with an exploratory 95% interval of −1.4 to +5.3. Cost rose 10.6%. A separate draft-review approach caught only two of 19 incorrect answers and would have replaced 13 successful answers. Reducing the reference excerpts from eight to five cut passes from 102 to 97 of 120 with application rules and from 111 to 106 with Decisions, both at GPT-6 Luna medium.

An earlier four-part comparison used the same number of questions with different instructions and evidence. Its baseline passed 296/356 with four serious flags at USD 0.08509 per 100 answers. The paired columns show retrieval guided by application rules alone and with GPT-6 Luna Decisions.

| Answer model and effort | Passes /356, rules → Decisions | Serious flags | USD/100 |
| --- | ---: | ---: | ---: |
| GPT-6 Luna low | 305 → 313 | 11 → 5 | 0.06843 → 0.08358 |
| GPT-6 Luna medium | 309 → 330 | 4 → 3 | 0.07593 → 0.09090 |
| GPT-6 Luna high | 321 → 329 | 1 → 3 | 0.08626 → 0.10090 |
| GPT-6.1 Terra low | 322 → 335 | 0 → 0 | 0.62245 → 0.63759 |
| GPT-6.2 Sol low | 333 → 345 | 1 → 0 | 1.27114 → 1.28841 |
| GPT-6.3 Astra low | 336 → 348 | 1 → 0 | 5.61317 → 5.64988 |

The four sets contained 48, 60, 40 and 30 questions. We also checked ten earlier failures separately. On 101 coding questions the first three search results covered all required sources on 57 questions with ordinary search, 62 with topic selection and 68 with separate topic, object and exception selection. The last two approaches passed 89 and 90 questions respectively when GPT-6 Luna medium generated answers.

A separate uniform comparison repeated all 178 questions under the following settings. The coding-only variants used Decisions for coding and application rules for interpretation. The table gives the cost allocated to retrieval, any classification and generation for that comparison.

| Answer setting | Passed /356 | Both passed /178 | Serious flags | USD/100 | Median / p95 completion, s |
| --- | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna medium · earlier | 296 | 140 | 4 | 0.0864 | 3.33 / 7.83 |
| GPT-6 Luna medium · rules | 320 | 154 | 5 | 0.0781 | 3.00 / 6.26 |
| GPT-6 Luna medium · Decisions | 317 | 154 | 8 | 0.0870 | 3.32 / 6.44 |
| GPT-6 Luna medium · coding only | 322 | 158 | 7 | 0.0829 | 3.10 / 6.68 |
| GPT-6 Luna medium · coding only, low for interpretation | 320 | 154 | 8 | 0.0801 | 2.93 / 6.37 |
| GPT-6.2 Sol low · Decisions | 337 | 168 | 2 | 1.3214 | 3.59 / 5.82 |

Study 2 had 22,865 recorded calls, including 15,250 generations, 6,117 grading calls, 276 discarded preliminary grading calls, 612 classifications and 610 embedding calls. The settings did not yield a stable fixed improvement across runs.

## 3. First app comparison

On 20 new questions, 10 per assistant, both GPT-6 Luna medium settings answered twice. The earlier setup passed 31/40 and v4 passed 38/40. Coding moved from 14 to 18 of 20, interpretation from 17 to 20 of 20, and serious flags from three to zero. Both misses concerned the same coding question. The answer presented a candidate where the rubric expected a definitive conclusion. Clinical confirmation remains necessary.

First text medians fell from 2.33 to 2.10 seconds and completion from 3.24 to 2.94 seconds. Cost per 10,000 answers fell from USD 5.70 to 4.94 with observed caching, or 8.47 to 7.44 without caching. Two additional authenticated test requests checked the connection to the assistants. A separate replay of 178 questions compared reference selection without generating new answers.

## 4. Expanded app comparison of v1 and v4

### What was compared

Both configurations used OpenAI GPT-6 Luna (`gpt-6-luna`, medium reasoning, standard processing). The first used the September instructions and reference selection. The second used a revised set of instructions, selection that prioritized relevant codes in the current question, a more compact representation of the same verified case, and counts of responses and distinct cards. Neither used an extra Decisions call.

The comparison ran both configurations in the same revised application, including its common input checks. It measures the combined changes in how the assistants use evidence. It does not compare two complete historical web deployments.

### Questions and scoring

There were 100 new coding questions and 100 new interpretation questions. Each interpretation question used a different synthetic response sheet checked by the calculator. Both configurations received each question twice. Their order was shuffled. Some follow-ups included an earlier user statement. The set was deliberately chosen to cover known problem areas, with no patient records. It does not reproduce the mix or length of real conversations.

Two models independently evaluated the four anonymized answers to each question against the required facts and available evidence. An answer passed only if it met all required criteria without a serious error. Optional details were not required. A third model reviewed 25 answers across 19 questions where the first two differed. All 800 answers received a final automated verdict. No independent clinical assessment was performed.

| Scope | Previous passes | Candidate passes | Previous serious flags | Candidate serious flags |
| --- | ---: | ---: | ---: | ---: |
| Coding | 133/200 | 152/200 | 3 | 0 |
| Interpretation | 185/200 | 199/200 | 3 | 1 |
| All | 318/400 | 351/400 | 6 | 1 |
| Korean | 161/200 | 179/200 | 1 | 0 |
| English | 65/80 | 68/80 | 2 | 0 |
| Japanese | 29/40 | 35/40 | 2 | 1 |
| Spanish | 32/40 | 36/40 | 1 | 0 |
| Brazilian Portuguese | 31/40 | 33/40 | 0 | 0 |

The change was +8.25 percentage points. Resampling the 200 question pairs together with their repetitions gave an exploratory 95% interval of +3.75 to +13.00 percentage points. Both answers passed for 151 questions previously and 171 in the candidate. Repeating one question twice does not create two independent cases.

For example, in one Japanese answer the candidate correctly separated three FD responses from a SumV of three, but attributed an FD response on card X to card IV. The count was correct while the location in the record was wrong. Twenty coding questions failed both times in the candidate. Check proposed codes and supporting details against the original response and inquiry record.

### API usage and cost basis

Reported cache usage and the recorded prices below imply approximately **US$5.23 versus US$4.42 per 10,000 requests**. This comparison includes question embeddings and answers only. Excluding cache effects gives US$8.61 versus US$7.79. Without caching, coding alone rose slightly from US$6.10 to US$6.18, while interpretation fell from US$11.12 to US$9.40. Repeated short questions share prompts and can increase cache reuse. These figures do not estimate the cost of hosting, long conversation summaries, subscription margins or actual customer bills.

| Role and API model | Calls | Input tokens | Cached reads | Cache writes | Output tokens | Recorded USD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Previous answers · gpt-6-luna | 400 | 2426067 | 1701805 | 723062 | 196630 | 0.206042 |
| Candidate answers · gpt-6-luna | 400 | 2256144 | 1663585 | 591359 | 165191 | 0.173467 |
| Question search · text-embedding-3-large | 800 | 52412 | 0 | 0 | 0 | 0.007208 |
| Reference indexing · text-embedding-3-large | 44 | 823276 | 0 | 0 | 0 | 0.107026 |
| First judge · gpt-6.1-terra | 200 | 1140524 | 0 | 0 | 26017 | 1.270609 |
| Second judge · gpt-6.2-sol | 200 | 1157326 | 0 | 0 | 23445 | 2.549102 |
| Disagreement review · gpt-6.3-astra | 19 | 55711 | 0 | 0 | 1158 | 0.492008 |

The application rounded individual costs up to whole microdollars. The comparison per 10,000 requests uses unrounded token costs. Indexing and judging are separate evaluation expenses. The sum of recorded application costs and evaluation estimates was approximately US$4.81. This is not an invoice.

The OpenAI API models were requested by the identifiers above. No additional dated snapshot was captured. The application explicitly requested medium reasoning and the default service tier for GPT-6 Luna, checked the returned model and tier, and used the default cache policy. The returned reasoning level was not separately recorded for answers. The evaluation requested low reasoning for GPT-6.1 Terra and GPT-6.2 Sol and medium reasoning for GPT-6.3 Astra, with the default service tier and explicit caching without breakpoints. Grading receipts were checked for model, tier and effort. Embeddings used 3,072 dimensions.

Rates used for this comparison in US dollars per million tokens, in the order input, cached read, cache write and output, were 0.10 / 0.01 / 0.125 / 0.50 for GPT-6 Luna, 1 / 0.05 / 1.25 / 5 for GPT-6.1 Terra, 2 / 0.10 / 2.50 / 10 for GPT-6.2 Sol and 8 / 0.40 / 10 / 40 for GPT-6.3 Astra. The embedding rate was 0.13 per million input tokens. These are the recorded comparison rates, not a quote for future usage.

OpenAI Codex assisted with synthetic question writing, drafting, translation and editorial checks. Its exact model build, reasoning configuration, service tier, token usage and separate charge were not captured. Editorial review and the model-based grading above are distinct from human clinical review.

For the expanded v4 comparison, median time to first text went from 2.138 to 1.910 seconds and median completion time from 3.008 to 2.742 seconds.

## 5. Search, routing and calculation evidence

These three comparisons used five languages, an even mix of both assistants and 12 unrelated earlier messages in 20% of questions. Each estimated service cost includes question retrieval and any Decisions classification required per answer. The experiment itself reused some calls. Grading used GPT-6.1 Terra and GPT-6.2 Sol at low reasoning, with GPT-6.3 Astra at medium for disagreements and selected checks. Some answer models also acted as graders. This can bias comparisons even when the answer labels are hidden.

### A. Earlier 200 questions plus 100 new questions

The earlier instructions and v4 both used revised input processing. “Topics” adds GPT-6 Luna Decisions for reference selection. “Rows” uses that selection and further coding instructions or row-level evidence. Generation was non-streaming. Each setting ran once per question, with two unconfirmed requests excluded. The two graders disagreed on 45 answers. The 2,998 generations and associated evaluation used 4,878 recorded requests at an estimated USD 43.05753349.

| Setting | Passed | New /100 | Serious flags | USD/10,000 | Generation median ms |
| --- | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna medium · earlier | 254/300 | 91 | 5 | 8.492 | 2531 |
| GPT-6 Luna medium · v4 | 265/300 | 90 | 4 | 7.842 | 2355 |
| GPT-6 Luna medium · topics | 268/300 | 94 | 4 | 8.514 | 2187 |
| GPT-6 Luna medium · rows | 267/300 | 95 | 7 | 8.766 | 2248 |
| GPT-6 Luna high · rows | 272/300 | 97 | 4 | 9.529 | 2863 |
| GPT-6.1 Terra low · rows | 273/299 | 94 | 0 | 65.997 | 2403 |
| GPT-6.2 Sol low · rows | 283/300 | 98 | 0 | 133.119 | 2684 |
| GPT-6.3 Astra low · rows | 280/300 | 96 | 0 | 578.099 | 5708 |
| GPT-6.1 Terra low · v4 | 271/299 | 95 | 0 | 64.145 | 2480 |
| GPT-6.1 Terra medium · rows | 275/300 | 94 | 0 | 68.139 | 3109 |

The improvement in v4 across all questions disappeared on the 100 new questions, where the earlier instructions passed 91 and v4 passed 90.

### B. Another 100 questions and ten settings

Here the baseline used the earlier implementation. The 400 questions included the previous 300. “Counts” supplies a compact set of calculated facts. The medium/high setting allowed Decisions to select both topics and reasoning effort. These medians include retrieval, classification where used and generation. The experiment recorded 6,783 requests including 4,000 answers, costing about USD 50.77048216. Graders differed on 103 answers. A third model disagreed with four of 356 sampled agreements. The main scores exclude those four changes.

| Setting | Passed /400 | New /100 | Serious flags | USD/10,000 | Median / p95 ms |
| --- | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna medium · earlier | 331 | 80 | 7 | 8.6266 | 2563 / 6071 |
| GPT-6 Luna medium · v4 | 351 | 82 | 5 | 7.9075 | 2453 / 5559 |
| GPT-6 Luna medium · counts | 347 | 82 | 9 | 7.0226 | 2328 / 4885 |
| GPT-6 Luna high · counts | 345 | 81 | 8 | 7.8979 | 2814 / 7607 |
| GPT-6 Luna medium · counts + Decisions | 353 | 86 | 5 | 7.7461 | 2566 / 5396 |
| GPT-6 Luna medium/high · counts + Decisions | 358 | 86 | 5 | 8.1211 | 2828 / 6705 |
| GPT-6.1 Terra low · counts + Decisions | 357 | 85 | 0 | 57.2712 | 3117 / 5469 |
| GPT-6.2 Sol low · counts + Decisions | 375 | 90 | 1 | 115.0003 | 2997 / 4804 |
| GPT-6.3 Astra low · counts + Decisions | 373 | 93 | 0 | 494.4341 | 5576 / 9167 |
| GPT-6 Luna medium · counts repeated | 346 | 81 | 11 | 7.0803 | 2298 / 5568 |

For the planned comparison of the baseline and counts at medium effort, the difference on new questions was +2 percentage points, with a paired 95% interval from −6 to +10. New interpretation answers dropped from 49/50 to 46/50 and then to 45/50 on repetition. Decisions with variable effort raised new coding passes from 31 to 39 of 50 but lowered interpretation from 49 to 47. Its overall gain on new questions had an interval from −2 to +14 points. Topic selection alone achieved the same 39 coding passes. The gain from changing reasoning effort remains unclear.

### C. Keeping the verified table alongside intermediate values

All four settings used GPT-6 Luna medium. We reused the same 400 questions after examining failures. Regrading the same 1,600 answers with clearer app rules for CP and other color codes changed 14 pass decisions. Grading variation may account for part of the change. The 3,524 recorded requests cost approximately USD 22.658786, counting generation once for both rounds of grading.

| Setting | Initial → revised /400 | Coding /200 | Interpretation /200 | Revised serious flags | USD/10,000 | Median / p95 ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Earlier | 332 → 329 | 145 | 184 | 9 | 8.6230 | 2659 / 6393 |
| Table and calculations | 357 → 358 | 162 | 196 | 2 | 7.7091 | 2289 / 5495 |
| Also Decisions | 364 → 365 | 167 | 198 | 3 | 8.4226 | 2575 / 5577 |
| Also Decisions, repeated | 358 → 359 | 167 | 192 | 6 | 8.3974 | 2495 / 5387 |

The calculation configuration still gave an incorrect account of the relationship between WS and W in one answer despite getting the requested counts right. The effect of intermediate values alone was not isolated. Serious interpretation flags in the two Decisions runs rose from one to five. These results did not justify adding an extra classifier to v3.0.2.

## 6. Row checks and newly written question types

The 7,200 principal answers used GPT-6 Luna medium. The initial 60 tasks had five language versions each, with three answers to every version. We resampled task types together when computing exploratory intervals. The same language variants and repeated generations cannot be treated as independent tasks.

| Comparison | Passed | Serious flags | USD/10,000, no cache / observed | Median first text / completion ms |
| --- | ---: | ---: | ---: | ---: |
| Initial · v1 | 590/900 | 46 | 8.955 / 4.805 | 1941 / 2737 |
| Initial · v4 | 712/900 | 38 | 8.302 / 4.292 | 1861 / 2509 |
| Counts and ratios · v5 | 765/900 | 26 | 8.330 / 4.113 | 1761 / 2362 |
| v5 + Decisions | 773/900 | 25 | 9.037 / 4.808 | 2103 / 2773 |
| Regraded · v1 | 579/900 | 39 | 8.955 / 4.805 | 1941 / 2737 |
| Regraded · v5 | 770/900 | 24 | 8.330 / 4.113 | 1761 / 2362 |
| New answers · v6 | 852/900 | 8 | 8.176 / 3.980 | 1600 / 2217 |
| Replacement interpretation sheets · v1 | 395/450 | 22 | 11.309 / 5.521 | 1639 / 2147 |
| Replacement sheets · v7 | 432/450 | 6 | 9.752 / 4.469 | 1376 / 1812 |
| Reused interpretation · v1 | 391/450 | 28 | 11.360 / 3.262 | 1674 / 2175.5 |
| Reused interpretation · v8 | 436/450 | 4 | 9.725 / 4.273 | 1294 / 1694 |
| New interpretation · v1 | 139/150 | 11 | 10.289 / 4.549 | 1304.5 / 1684.5 |
| New interpretation · v8 | 135/150 | 15 | 9.455 / 4.133 | 1283 / 1606 |
| New coding · v1 | 22/150 | 11 | 8.383 / 5.671 | 3470 / 4755 |
| New coding · v8 | 122/150 | 23 | 6.898 / 3.857 | 2042.5 / 2697.5 |
| Repeated coding · v1 | 24/150 | 11 | 8.610 / 5.252 | 3563 / 4772.5 |
| Repeated coding · v9 | 147/150 | 1 | 6.521 / 3.649 | 1790.5 / 2434 |

- **v5** separated numerator and denominator, responses and cards, and FD alone and FD combined with other determinants. Decisions added 0.89 percentage points to the pass rate with a 95% interval of −0.89 to +2.67 points and 8.5% higher uncached cost. One classification per question was reused three times.
- **v6** preserved row numbers around gaps and supplied code compatibility checks. After clarifying the grading criteria, we rescored the original v1 and v5 answers and generated new v6 answers. Uncached coding cost rose 1.1% while interpretation cost fell 14.3%.
- **v7** introduced more counts and replaced the 150 interpretation sheets. Errors included a duplicated contribution, an incorrect card for MOR and an omitted DQ+ count. A separate numeric pattern check missed all six serious flags.
- **v8** supplied counts and source locations for additional combinations. The improvement on reused interpretation questions did not hold on fresh sheets. Ten of its 15 serious interpretation flags on fresh sheets occurred in the third repetition. New coding passes increased while serious flags also increased. These included missing codes and mistakes involving case-sensitive symbols or form quality.
- **v9** distinguished required fields from optional narrative and gave more specific form-quality checks. The coding repeat targeted previously observed errors. The three repetitions passed 48, 49 and 50 of 50. One answer added a false explanation to a correct judgment.

Two further checks produced 360 answers with preselected evidence. These costs exclude retrieval. Each comparison had five new types and one corrected type, in five languages, three times each. The second comparison regenerated the v9 baseline and tested additional wording. The rubric for the corrected type was clarified.

| Setting | Five types /75 | Serious flags | Corrected type /15 | Serious flags | USD/10,000, no cache / observed |
| --- | ---: | ---: | ---: | ---: | ---: |
| v1 | 63 | 0 | 0 | 1 | 6.594 / 4.071 |
| v9 | 73 | 2 | 12 | 2 | 5.705 / 2.550 |
| v9 repeated | 75 | 0 | 8 | 7 | 5.675 / 2.093 |
| v9 + test wording | 75 | 0 | 13 | 1 | 5.649 / 2.902 |

The additional wording still led to a serious error involving FD and form quality. The 7,200-answer evaluation used 11,792 requests and cost USD 27.430059635. Six application checks added USD 0.005395. The additional 360-answer tests cost USD 0.87414926, plus USD 0.0000246 for a separate Decisions usage check. The application checks do not count as benchmark answers.

## 7. Preserving the source table and comparing answer models

The final 50-question results appear at the top. The rest of this stage examines how much the assistants could recover from the supplied rows. All models in this stage answered directly without Decisions. Version labels refer to the same family of instructions and evidence across answer models. A dash means the test covered only the other assistant.

| Sample · configuration | Coding passes | Interpretation passes | Serious flags | USD/100, no cache / observed | Median first text / completion ms |
| --- | ---: | ---: | ---: | ---: | ---: |
| New tasks · GPT-6 Luna v1 medium | 18/150 | 122/150 | 53 | 0.1096 / 0.0668 | 3441 / 4261 |
| New tasks · GPT-6 Luna v9 medium | 135/150 | 133/150 | 24 | 0.0964 / 0.0529 | 2817 / 3411 |
| New tasks · GPT-6 Luna v10 medium | 133/150 | 130/150 | 28 | 0.0903 / 0.0491 | 2386 / 3041 |
| New tasks · GPT-6 Luna v10 high | 133/150 | 131/150 | 30 | 0.0998 / 0.0585 | 2969 / 3710 |
| New tasks · GPT-6.1 Terra v10 low | 145/150 | 144/150 | 5 | 0.6855 / 0.2500 | 1828 / 3100 |
| Single run · GPT-6.1 Terra v10 medium | 50/50 | 50/50 | 0 | 0.7139 / 0.5404 | 2051 / 3240 |
| Single run · GPT-6.2 Sol v10 medium | 46/50 | 50/50 | 3 | 1.4050 / 1.5437 | 1143 / 2846 |
| Single run · GPT-6.3 Astra v10 medium | 44/50 | 50/50 | 5 | 6.0353 / 6.5902 | 1623 / 4881 |
| Stored rows · GPT-6 Luna v1 medium | 0/120 | — | 12 | 0.0833 / 0.0546 | 4414 / 5192 |
| Stored rows · GPT-6 Luna v9 medium | 103/120 | — | 15 | 0.0948 / 0.0612 | 5197 / 5881 |
| Stored rows · GPT-6 Luna v10 medium | 95/120 | — | 5 | 0.0621 / 0.0277 | 2694 / 3023 |
| Stored rows · GPT-6 Luna v10 high | 103/120 | — | 5 | 0.0670 / 0.0325 | 2689 / 3199 |
| Selected rows · GPT-6 Luna v1 medium | 41/80 | — | 5 | 0.0946 / 0.0687 | 5250 / 5803 |
| Selected rows · GPT-6 Luna v10 medium | 80/80 | — | 0 | 0.0569 / 0.0251 | 1155 / 1409 |
| Selected rows · GPT-6.1 Terra v10 low | 80/80 | — | 0 | 0.4996 / 0.1625 | 1175 / 1711 |
| Selected rows · GPT-6.1 Terra v10 medium | 80/80 | — | 0 | 0.5110 / 0.1739 | 1488 / 1979 |
| Selected rows · GPT-6.2 Sol v10 medium | 80/80 | — | 0 | 1.0108 / 0.8868 | 917 / 1692 |
| Selected rows · GPT-6.3 Astra v10 medium | 80/80 | — | 0 | 4.2742 / 3.7779 | 1657 / 3279 |
| Earlier tasks · GPT-6 Luna v1 medium | 25/150 | 142/150 | 21 | 0.0937 / 0.0516 | 2106 / 2886 |
| Earlier tasks · GPT-6 Luna v10 medium | 145/150 | 133/150 | 15 | 0.0772 / 0.0346 | 1467 / 2018 |
| Earlier tasks · GPT-6.1 Terra v10 medium | 148/150 | 147/150 | 2 | 0.6669 / 0.2159 | 1612 / 2716 |
| Revised inputs · GPT-6 Luna v11 medium | 135/150 | 121/150 | 41 | 0.0900 / 0.0486 | 2307 / 2904 |
| Revised inputs · GPT-6.1 Terra v11 medium | 150/150 | 147/150 | 3 | 0.7117 / 0.2762 | 2268 / 3436 |
| Targeted · GPT-6.1 Terra v12 medium | 25/25 | 75/75 | 0 | 0.7320 / 0.1754 | 1400 / 2269 |
| Gaps · GPT-6 Luna v1 · number list medium | — | 41/60 | 16 | 0.1217 / 0.0655 | 2531 / 2821 |
| Gaps · GPT-6.1 Terra v12 medium | — | 60/60 | 0 | 0.8328 / 0.2793 | 1759 / 2426 |
| Gaps · GPT-6 Luna v1 · numbered rows medium | — | 44/60 | 15 | 0.1200 / 0.0597 | 2268 / 2633 |
| Gaps · GPT-6 Luna v1 · empty positions medium | — | 50/60 | 10 | 0.1225 / 0.0624 | 2609 / 2922 |

- **New tasks and single runs.** The 100 questions covered 1,015 coded rows, 40 rows without a card and 200 rows described in text. We checked 16 kinds of coding input error. We reconstructed the codes, row positions and calculations for 50 interpretation sheets from the v10 inputs. The first five configurations ran three times per question. The next three ran once each. Increasing reasoning alone made little difference to GPT-6 Luna here.
- **Stored and selected rows.** The stored-row test used 40 sheets three times each. Of these, 35 lacked notes or included cases normally constrained or corrected in the editor. A separate test used the app’s selection text for 120 of 280 rows on 40 sheets twice each. Its 80/80 results used v10. They do not establish v12 performance or isolate a model effect.
- **Earlier tasks and revisions.** The earlier 100-question set was repeated three times. The v11 comparison reused the 100 new tasks after correcting how duplicate determinants were counted. Its three GPT-6.1 Terra misses concerned ZW on one sheet. The v12 inputs distinguish P from CP, ZW from Zf, X+% from Xu%, and FD alone from combinations involving a pair. We compared row counts with calculator output. The targeted GPT-6.1 Terra check repeated 20 development questions five times. This result is separate from the 50-question comparison.
- **Gaps.** On 20 earlier interpretation questions with gaps, repeated three times, the original v3.0.1 path passed 45/60 with 12 serious flags. Sending a separate list of original row numbers did worse. Retaining empty positions without their contents performed best among the GPT-6 Luna v1 alternatives. A Korean request had triggered an unrelated low-response-count rule. Three replacement answers after correcting that condition also passed. The table uses the replacements and the spending total includes both sets.
- **Automated review.** We shuffled answers in groups of up to five. A third grader reviewed 626 answers, including 130 disagreements, and changed five agreements. Some models also evaluated answers they had produced. This matters even for a perfect score.

### Study 7 request and usage ledger

| Role · OpenAI API model · reasoning | Calls | Input | Cache read / write | Output incl. reasoning | Of which reasoning | USD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| answer gpt-6-luna high | 420 | 2359950 | 1952042 / 406648 | 276731 | 223184 | 0.20884292 |
| answer gpt-6-luna medium | 2803 | 17053738 | 13746953 / 3298376 | 1667942 | 1272202 | 1.38457843 |
| answer gpt-6.1-terra low | 380 | 2185375 | 1768661 / 415574 | 53020 | 14739 | 0.87414055 |
| answer gpt-6.1-terra medium | 1090 | 6574490 | 5216034 / 1355186 | 182435 | 68932 | 2.87022920 |
| answer gpt-6.2-sol medium | 180 | 980221 | 70895 / 348373 | 25051 | 2000 | 2.25043800 |
| answer gpt-6.3-astra medium | 330 | 1872184 | 339777 / 482814 | 78277 | 62 | 16.49187480 |
| embedding text-embedding-3-large · unspecified | 275 | 846580 | 0 / 0 | 0 | 0 | 0.11005540 |
| judge gpt-6.1-terra low | 1291 | 2386014 | 0 / 0 | 188186 | 65691 | 3.32694400 |
| judge gpt-6.2-sol low | 1291 | 2495199 | 0 / 0 | 150805 | 193 | 6.49844800 |
| judge gpt-6.3-astra medium | 357 | 504259 | 0 / 0 | 20375 | 3234 | 4.84907200 |

The 8,417 requests comprised 5,203 generations, 2,939 grading calls and 275 embedding calls. They cost about USD 38.86462330. Separate application checks with synthetic accounts and more than one model included 26 assistant answers and intermediate summaries, adding USD 0.048669. These checks exercised the local request and usage paths. They did not evaluate real subscriptions, live user sessions or clinical outcomes.

## Model provenance and interpretation

The answer and grading experiments used the OpenAI Responses API. Standard processing was requested with the default service tier. In the research comparisons we checked returned model identifiers, effort and tier where recorded. The application comparisons in studies 3 and 4 checked model and tier and did not retain returned reasoning effort separately. The settings stated there are the requested effort. The research calls to Decisions used GPT-6 Luna for classification. Separate reasoning levels and processing tiers for classification and embeddings were unspecified. Dated model snapshots and exact provider builds were not captured.

Studies 6 and 7 used streaming generation with automatic caching and the same two low-effort graders and medium-effort disagreement reviewer described in study 5. Study 6 also used GPT-6.3 Astra low for question translation. The API cost basis is recorded under study 4. Cache reads and writes are included in total input and priced separately from ordinary input. Reasoning tokens are included in output.

OpenAI Codex assisted with design, drafting and checks. Anthropic Claude Fable 5.2 (`claude-fable-5-2` via Claude Code 2.1.319) reviewed study design, evidence and limitations. The reported model identifier matched the request. High reasoning and Standard processing were requested. Returned effort and a dated snapshot were not captured. Separate subscription charges for editorial and research review are unknown and excluded. Neither model review nor an automated pass establishes clinical validity.
