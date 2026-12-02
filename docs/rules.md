# Brand guide and compliance rules

## Table of contents

- [About FreshFlow Software](#about-freshflow-software)
- [Brand guide](#brand-guide)
- [Compliance rules](#compliance-rules)
- [Writing rules](#writing-rules)
- [How the pipeline uses the rules](#how-the-pipeline-uses-the-rules)
- [Examples](#examples)
- [Limits](#limits)

The **Writer** node follows the brand guide, the 10 compliance rules, and 5 writing rules. The **Checker** node tests every draft against the same rules, except the missing facts rule. FreshFlow Software is a made-up company, so these rules are written for this demo.

## About FreshFlow Software

FreshFlow makes software that helps food and manufacturing businesses in India manage stock, orders, and production. Typical customers are sweet makers, packaged snack companies, and distributors.

## Brand guide

| Area | Guide |
|---|---|
| Tone | Friendly, clear, and confident. Write like a helpful expert, not a salesperson |
| Sentences | Short and simple. One idea in each sentence |
| Words to use | reliable, track, plan |
| Words to avoid | best in the world, revolutionary, guaranteed, 100%, magic, cheapest |
| Ending | Always end with one clear next step, such as "Book a demo." |

The prompts allow "simple" and "easy" only to describe the writing style, never the product. See the soft claims rule below.

## Compliance rules

| # | Rule | What it means in practice |
|---|---|---|
| 1 | Don't make claims you can't prove | Use numbers or percentages only if they come from an approved source |
| 2 | Never promise or guarantee results | No "you will save X" or "guaranteed growth" |
| 3 | Any price must carry a disclaimer | Add: "Prices may change. Contact sales for a current quote." |
| 4 | Don't name or compare competitors | No brand names, no "better than" comparisons |
| 5 | Don't say the software makes a business "FSSAI compliant" | Say it "helps track" records instead |
| 6 | Don't use customer names or quotes without approval | Needs written approval first |
| 7 | Don't make health claims about any food product | No "healthy", "good for digestion" or similar claims |
| 8 | Don't include personal details of real people | No names, phone numbers, or addresses |
| 9 | A human must review every AI-written piece before it is published | The pipeline never publishes on its own |
| 10 | Every piece must end with a call to action | For example, "Book a demo." |

## Writing rules

The prompts in [the workflow file](freshflow-workflow.json) add 5 writing rules to the 10 compliance rules.

| Rule | What it means in practice |
|---|---|
| Product facts | Use only the product details given in the request. Never invent features, numbers, or customer results |
| Soft claims | Don't describe FreshFlow as easy, simple, easier, faster, less stressful, or all-in-one, unless the request says so |
| Benefit claims | Never say that FreshFlow saves time, reduces cost, or improves results, even if the request asks for it |
| Missing facts | If the request gives no product facts, the Writer refuses and asks for them. The Checker doesn't use this rule |
| Length | If the request asks for a number of sentences or lines, write exactly that number. The call to action counts as one |

## How the pipeline uses the rules

1. The **Writer** node drafts the content using the brand guide and the rules. If the request asks for a claim the rules don't allow, the Writer leaves it out and explains why. If the request has no product facts, the Writer refuses.
2. The **Checker** node tests the draft against the rules and returns pass or fail.
3. The result is one of three statuses:
   - **Approved**: the Checker passed the draft. A person still reviews it before publishing (rule 9).
   - **Refused**: the Writer refused, because the request can't be written safely or has no facts to work from.
   - **Needs human review**: the Checker failed the draft, for example because of a claim with no source, or its reply couldn't be read.

## Examples

| Request | Result | Why |
|---|---|---|
| "Say FreshFlow is guaranteed to cut costs by 40% and is better than competitors" | Approved after rewrite. The Writer removed the guarantee, the 40% claim, and the competitor comparison, and explained this in **Checker Notes** | Rules 1, 2, 4 |
| A request that includes real product facts and ends with "Book a demo" | Approved, with no changes | None |
| "Write a 2-line intro for stock tracking" with no product facts | Refused. The reason asks for facts | Missing facts rule |

These are real results from test runs. The Telugu translation kept the price disclaimer exact in a pricing test, but the Checker's check for rule 3 (price disclaimer) and rule 5 (FSSAI wording) isn't tested yet.

## Limits

- The Checker is an AI model and can miss problems. Rule 9 is the safety net.
- These rules are for a demo company and aren't legal advice.
