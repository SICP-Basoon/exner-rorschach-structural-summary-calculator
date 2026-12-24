# Exner v3.0.2 preview · 2026-12-24

**Evaluation record for a proposed change.** The new configuration passed 351 of 400 checks, compared with 318 of 400 for the previous configuration. There was one serious error flag in the new configuration. These are automated checks of synthetic questions, not estimates of clinical accuracy or patient outcomes. The configuration has not been enabled on the live site.

## What was compared

Both configurations used OpenAI GPT-6 Luna (`gpt-6-luna`, medium reasoning, standard processing). The first used the September instructions and reference selection. The second used a revised set of instructions, selection that prioritized relevant codes in the current question, a more compact representation of the same verified case, and counts of responses and distinct cards. Neither used an extra Decisions call.

The comparison ran both configurations in the same revised application, including its common input checks. It measures the combined changes in how the assistants use evidence. It does not compare two complete historical web deployments.

## Questions and scoring

There were 100 new coding questions and 100 new interpretation questions. Each interpretation question used a different synthetic response sheet checked by the calculator. Both configurations received each question twice. Their order was shuffled. Some follow-ups included an earlier user statement. The set was deliberately chosen to cover known problem areas, with no patient records. It does not reproduce the mix or length of real conversations.

Two models independently evaluated the four anonymized answers to each question against the required facts and available evidence. An answer passed only if it met all required criteria without a serious error. Optional details were not required. A third model reviewed 25 answers across 19 questions where the first two differed. All 800 answers received a final automated verdict. No independent clinical assessment was performed.

| Scope | Previous passes | Preview passes | Previous serious flags | Preview serious flags |
| --- | ---: | ---: | ---: | ---: |
| Coding | 133/200 | 152/200 | 3 | 0 |
| Interpretation | 185/200 | 199/200 | 3 | 1 |
| All | 318/400 | 351/400 | 6 | 1 |
| Korean | 161/200 | 179/200 | 1 | 0 |
| English | 65/80 | 68/80 | 2 | 0 |
| Japanese | 29/40 | 35/40 | 2 | 1 |
| Spanish | 32/40 | 36/40 | 1 | 0 |
| Brazilian Portuguese | 31/40 | 33/40 | 0 | 0 |

The change was +8.25 percentage points. Resampling the 200 question pairs together with their repetitions gave an exploratory 95% interval of +3.75 to +13.00 percentage points. Both answers passed for 151 questions previously and 171 in the preview. Repeating one question twice does not create two independent cases.

For example, in one Japanese answer the preview correctly separated three FD responses from a SumV of three, but attributed an FD response on card X to card IV. The count was correct while the location in the record was wrong. Twenty coding questions failed both times in the preview. Check proposed codes and supporting details against the original response and inquiry record.

## API usage and cost basis

Reported cache usage and the recorded prices below imply approximately **US$5.23 versus US$4.42 per 10,000 requests**. This comparison includes question embeddings and answers only. Excluding cache effects gives US$8.61 versus US$7.79. Without caching, coding alone rose slightly from US$6.10 to US$6.18, while interpretation fell from US$11.12 to US$9.40. Repeated short questions share prompts and can increase cache reuse. These figures do not estimate the cost of hosting, long conversation summaries, subscription margins or actual customer bills.

| Role and API model | Calls | Input tokens | Cached reads | Cache writes | Output tokens | Recorded USD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Previous answers · gpt-6-luna | 400 | 2426067 | 1701805 | 723062 | 196630 | 0.206042 |
| Preview answers · gpt-6-luna | 400 | 2256144 | 1663585 | 591359 | 165191 | 0.173467 |
| Question search · text-embedding-3-large | 800 | 52412 | 0 | 0 | 0 | 0.007208 |
| Reference indexing · text-embedding-3-large | 44 | 823276 | 0 | 0 | 0 | 0.107026 |
| First judge · gpt-6.1-terra | 200 | 1140524 | 0 | 0 | 26017 | 1.270609 |
| Second judge · gpt-6.2-sol | 200 | 1157326 | 0 | 0 | 23445 | 2.549102 |
| Disagreement review · gpt-6.3-astra | 19 | 55711 | 0 | 0 | 1158 | 0.492008 |

The application rounded individual costs up to whole microdollars. The comparison per 10,000 requests uses unrounded token costs. Indexing and judging are separate evaluation expenses. The sum of recorded application costs and evaluation estimates was approximately US$4.81. This is not an invoice.

The OpenAI API models were requested by the identifiers above. No additional dated snapshot was captured. The application explicitly requested medium reasoning and the default service tier for GPT-6 Luna, checked the returned model and tier, and used the default cache policy. The returned reasoning level was not separately recorded for answers. The evaluation requested low reasoning for GPT-6.1 Terra and GPT-6.2 Sol and medium reasoning for GPT-6.3 Astra, with the default service tier and explicit caching without breakpoints. Grading receipts were checked for model, tier and effort. Embeddings used 3,072 dimensions.

Rates used for this comparison in US dollars per million tokens, in the order input, cached read, cache write and output, were 0.10 / 0.01 / 0.125 / 0.50 for GPT-6 Luna, 1 / 0.05 / 1.25 / 5 for GPT-6.1 Terra, 2 / 0.10 / 2.50 / 10 for GPT-6.2 Sol and 8 / 0.40 / 10 / 40 for GPT-6.3 Astra. The embedding rate was 0.13 per million input tokens. These are the recorded comparison rates, not a quote for future usage.

OpenAI Codex assisted with synthetic question writing, drafting, translation and editorial checks. Its exact model build, reasoning configuration, service tier, token usage and separate charge were not captured. Editorial review and the model-based grading above are distinct from human clinical review.
