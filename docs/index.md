# FreshFlow AI Content Pipeline

FreshFlow drafts marketing content with the Claude API, checks every draft against 10 brand and compliance rules, and saves the result to a Notion table. Each request gets one of three statuses: **Approved**, **Refused**, or **Needs human review**. A person always makes the final call before anything is published.

!!! note
    FreshFlow Software is a made-up company that makes software for food and manufacturing businesses in India. This is a personal portfolio project.

## How it works in one minute

1. You send a request, with the facts the post may use, to the **Webhook** node.
2. The **Writer** node drafts the post and leaves out any claim the rules don't allow.
3. The **Checker** node tests the draft against the rules and returns pass or fail.
4. The **Translator** node translates approved posts into Telugu.
5. The result is saved as a row in your Notion table.

![The FreshFlow Content Review table in Notion, with one row for each request](images/notion-table.png)

For each node in detail, read [How it works](how-it-works.md).

## Choose your path

| I want to | Start here |
|---|---|
| Run FreshFlow myself | [Setup guide](setup-guide.md), then [Troubleshooting](troubleshooting.md) if a step fails |
| Send requests to the workflow | [API quick start](api-quick-start.md) and [API reference](api-reference.md) |
| Understand the rules | [Brand guide and rules](rules.md) |
| Look up a term | [Glossary](glossary.md) |
| See the writing samples | [Portfolio](portfolio.md) |
