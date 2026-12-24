# [2026-12-24] v3.0.2 bug-fix release — Keeping results in sync with the scoring sheet and conversations separate by case

[한국어](./README.md) | [English](./README.en.md) | [日本語](./README.ja.md) | [Español](./README.es.md) | [Português (Brasil)](./README.pt-BR.md)

**Availability** · This note describes the fixes prepared on 2026-12-24. They are not yet available in the [web app](https://exner.app).

## What to check in existing protocols

If you edited or reset the scoring sheet while the app was calculating the Structural Summary, results from the previous version of the sheet could appear afterward. If you copied those results elsewhere, compare the entries on the sheet with the original response record. Finish entering the data, then recalculate. With this fix, the app no longer displays the earlier results if you change the entries or cancel the calculation. You can still undo a reset.

If a saved response with only one determinant was counted as a blend because another field was empty, recalculate the protocol in the corrected version. A response coded only `F` counts as pure form.

The app also checks for incompatible codes when you open a saved sheet. For example, a response may have both a reflection determinant (`Fr` or `rF`) and the pair code `(2)`. Another example is `ZW`, which applies only to whole-blot responses, entered for a location other than `W` or `WS`. Check the affected rows against the verbatim responses and the Inquiry record, correct only what needs changing, then recalculate. The formulas are unchanged. You do not need to recalculate unaffected protocols.

## Changes to the two AI assistants

- If you ask a general question after starting a new sheet or deleting the last response, the coding helper no longer automatically attaches the previous case’s sheet. When you change topics, it first looks for reference material on the codes in your current question.
- The interpretation assistant distinguishes the number of responses from the number of cards when several responses come from the same card. When age is unknown or the person is under 15, the data sent to the assistant include only the number of `S-CON` criteria met, without a classification.
- If the model returns an empty answer or declines to answer, nothing is deducted from your usage allowance.

Both assistants continue to use **GPT-6 Luna**. You do not need to choose a model. When explaining why two codes are incompatible, the coding helper checks the entries in the relevant row. If you and the app report different counts of `S-CON` criteria met, the interpretation assistant is instructed to explain both counts and identify the source of each.

For the final comparison, we used a total of 50 simulated questions in five languages. We asked each question 3 times per configuration. Of the 150 answers in each set, 82 met the automated evaluation criteria before the changes and 139 afterward.

The number of answers with serious errors fell from 10 to 8 overall. It fell from 9 to 2 for interpretation but rose from 1 to 6 for coding. Even after the changes, some answers allowed incompatible codes or miscounted the cards on which a particular code appeared.

Under the same conditions, GPT-6.1 Terra and GPT-6.3 Astra each met the criteria on all 150 answers. Neither model is available in this version.

The comparison targeted specific errors. Some questions resembled those used while revising the assistants. We used some models both to generate answers and to evaluate them. Clinical experts have not verified the accuracy of the answers. Check suggested codes and explanations against the original records. The examiner makes the final decision.

[Model and evaluation record](../../benchmarks/2026-12-24/evidence.md) · [Full version history](../../../CHANGELOG.en.md)
