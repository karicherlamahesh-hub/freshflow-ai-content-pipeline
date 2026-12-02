# How it works

FreshFlow uses two AI roles. The **Writer** node drafts content and leaves out any claim the rules don't allow. The **Checker** node then reviews the draft against the rules. Separating the two roles means the Checker isn't grading its own work.

## Table of contents

- [Workflow nodes](#workflow-nodes)
- [The three statuses](#the-three-statuses)
- [Prompts and versions](#prompts-and-versions)
- [Testing method](#testing-method)
- [Telugu translation](#telugu-translation)
- [Known limits](#known-limits)
- [Ideas for next steps](#ideas-for-next-steps)

## Workflow nodes

| Step | Node in n8n | What it does |
|---|---|---|
| 1 | **Webhook** | Receives the content request as JSON through a POST call |
| 2 | **Content request form** | Copies the `request` field from the call into a field named `Request` |
| 3 | **Writer** | Drafts the content using the brand guide and rules, and returns JSON with a status: `approved`, `approved_with_changes`, or `refused` |
| 4 | **Parse writer output** | Reads the Writer's JSON so later steps can use it |
| 5 | **Checker** | Tests the draft against the rules and returns `pass` or `fail`, with a list of problems |
| 6 | **Parse checker result** | Reads the Checker's result |
| 7 | **Set final status** | Sets `final_status` to Approved, Refused, or Needs human review |
| 8 | **Translator** | Translates approved content into Telugu using a glossary |
| 9 | **Parse translation** | Reads the Telugu translation |
| 10 | **Save to Notion** | Saves the row in the "FreshFlow Content Review" table |
| Error path | **Save error to Notion** | If the **Writer** node fails, saves the request and the error in a second Notion table |

## The three statuses

The **Set final status** node chooses the status with this rule:

| Status | When it's set | What happens next |
|---|---|---|
| Refused | The Writer refused the request, because it has no product facts or can't be written safely | Saved as refused, not translated |
| Approved | The Writer didn't refuse, and the Checker returned `pass` | Translated and saved for human review before publishing |
| Needs human review | The Writer didn't refuse, and the Checker returned `fail` or a reply that isn't valid JSON | A person reads the Checker notes and decides |

The Writer may change a request and still get Approved. For example, if a request asks for a guaranteed result, the Writer leaves it out, sets its status to `approved_with_changes`, and explains the change. The explanation is saved in the **Checker Notes** column.

Examples from test runs:

- In an earlier test, a request that only said the product "saves time", with no proof or detail, went to Needs human review. The current Writer prompt removes claims like this instead.
- A request for a stock tracking intro with no product facts was refused, and the reason asked for facts.
- A request asking for a guaranteed 40% cost cut and a competitor comparison was approved after the Writer removed those claims and explained the changes.

## Prompts and versions

- The system prompt holds the brand guide, the 10 compliance rules, and 5 writing rules. See [Brand guide and rules](rules.md).
- Every prompt change is saved as a new version in the prompt library, with a note on what changed and why.
- Old versions are kept so you can compare results and go back if a change makes things worse.

## Testing method

1. Write 20 test requests: 8 normal and 12 tricky.
2. Run all 20 with the current prompt and score each result.
3. Fix the prompt based on the failures and save it as a new version.
4. Run the same 20 again and compare.
5. Run new requests through the full n8n workflow to check the three statuses.

The same test set is reused each time so results can be compared fairly.

## Telugu translation

- A glossary lists terms that must not change, such as prices and disclaimers.
- A pricing test confirmed that the disclaimer and the amount (Rs 4,999) stayed exact in the Telugu output.
- A Telugu reader (the author) checked the output.
- The **Translator** node runs for every request, but it returns an empty translation unless the status is Approved.

## Known limits

!!! note
    The Checker is an AI model, so it can miss problems or flag good content. Human review is the safety net.

- The 10 rules and the company are made up for this demo.
- Tests were run on a small set of requests and don't prove accuracy at scale.
- Each request runs once. There's no retry, so the **Attempts** column is always 1.
- Only the **Writer** node has an error path. If the **Checker** or **Translator** node fails, the run stops and no row is saved.
- The webhook has no authentication, so keep your webhook path private.

## Ideas for next steps

- Add a short demo video.
- Retry a draft when the Checker returns `fail`, and count the attempts.
- Add error paths for the **Checker** and **Translator** nodes.
- Test with more tricky requests and track the results over time.
