# FreshFlow AI Content Pipeline

A Writer-plus-Checker pipeline that drafts marketing content with the Claude API, checks every draft against 10 brand and compliance rules, and gives each request one of three statuses: **Approved**, **Refused**, or **Needs human review**.

**Read the docs online:** [FreshFlow documentation website](https://karicherlamahesh-hub.github.io/freshflow-ai-content-pipeline/)

> [!NOTE]
> FreshFlow Software is a made-up company (software for food and manufacturing businesses in India). This is a personal portfolio project built to practice AI content workflows, prompt versioning, and output testing.

## Table of contents

- [Overview](#overview)
- [Get started](#get-started)
- [How a request flows](#how-a-request-flows)
- [Workflow diagram](#workflow-diagram)
- [Results in Notion](#results-in-notion)
- [Tools used](#tools-used)
- [Project status and results](#project-status-and-results)
- [Documentation](#documentation)
- [Limits](#limits)
- [License](#license)
- [Author](#author)

## Overview

FreshFlow takes a content request, writes a draft, checks the draft against written rules, and records the result. A person always makes the final call before anything is published.

| Item | Detail |
|---|---|
| Input | A content request sent as JSON to an n8n webhook |
| Steps | Writer, Checker, and Translator (all Claude) |
| Rules | 10 brand and compliance rules, plus 5 writing rules in the prompts |
| Statuses | Approved, Refused, Needs human review |
| Output | A Notion table row, plus a Telugu translation for approved content |

## Get started

You need an Anthropic API key, a Notion account, and a GitHub account.

1. Follow the [setup guide](docs/setup-guide.md) to run n8n in GitHub Codespaces and import the workflow.
2. Send your first request with the [API quick start](docs/api-quick-start.md).
3. If something fails, read the [troubleshooting guide](docs/troubleshooting.md).

## How a request flows

1. A request arrives at the **Webhook** node as JSON, for example from `curl`.
2. The **Writer** node (Claude) drafts the content using the FreshFlow brand guide. If the request asks for a claim the rules don't allow, the Writer leaves it out and explains why. If the request has no product facts, the Writer refuses.
3. The **Checker** node (Claude) tests the draft against the rules and returns **pass** or **fail**.
4. The result is saved to a Notion table with one of three statuses:
   - **Approved**: the Checker passed the draft. A person still reviews it before publishing.
   - **Refused**: the Writer refused, because the request has no facts to work from or can't be written safely.
   - **Needs human review**: the Checker failed the draft, or its reply couldn't be read, so a person decides.
5. The **Translator** node translates approved content into Telugu using a glossary, so prices and disclaimers stay exact.

## Workflow diagram

![FreshFlow n8n workflow](docs/images/n8n-workflow.png)

The exported workflow is in [docs/freshflow-workflow.json](docs/freshflow-workflow.json). To try it, import the file into n8n as the [setup guide](docs/setup-guide.md) shows.

## Results in Notion

Every request is saved in a Notion table with its status, the final content, the number of attempts, the Checker notes, and the Telugu translation. The workflow runs each request once, so the number of attempts is always 1 for now.

![FreshFlow content review table in Notion](docs/images/notion-table.png)

## Tools used

| Tool | Purpose |
|---|---|
| Claude API (`claude-haiku-5-5`) | Writer, Checker, and Translator nodes |
| n8n | Connects the steps into one workflow |
| Notion | Stores results in the "FreshFlow Content Review" table |
| Google Colab | Early prompt testing |
| Google Sheets | Prompt library with version history |

## Project status and results

- Prompts were versioned in a prompt library and improved after testing.
- 20 test requests (8 normal, 12 tricky) were run twice, before and after prompt fixes.
- The n8n workflow was tested with 6 requests: 3 approved and 3 refused.
- In an earlier test, a vague request that only said the product "saves time" went to Needs human review. The current Writer prompt removes claims like this instead.
- A pricing test confirmed that the price disclaimer and the amount (Rs 4,999) stay exact in the Telugu translation. The Checker's check for rule 3 (price disclaimer) isn't tested yet.

## Documentation

| Document | What it covers |
|---|---|
| [Setup guide](docs/setup-guide.md) | Run FreshFlow in GitHub Codespaces with Docker |
| [Troubleshooting](docs/troubleshooting.md) | Fixes for common setup problems |
| [How it works](docs/how-it-works.md) | Workflow nodes, statuses, and testing method |
| [Brand guide and rules](docs/rules.md) | The brand guide, the 10 compliance rules, and the writing rules |
| [API quick start](docs/api-quick-start.md) | Start the workflow with one `curl` command |
| [API reference](docs/api-reference.md) | The webhook request and its responses |
| [Build it step by step](docs/quick-start.md) | Test the prompts in Colab, then build the workflow by hand |
| [Call the Claude API](docs/api-call.md) | One API call explained line by line |
| [Glossary](docs/glossary.md) | Short meanings of the terms used in the docs |
| [Changelog](docs/changelog.md) | All changes to the docs |

## Limits

> [!WARNING]
> This is a demo with a fictional company. Don't use it for real compliance decisions.

- The Checker is an AI model and can make mistakes. That's why a failed check goes to human review.
- The webhook has no authentication. Anyone who knows your webhook path can start the workflow, so keep the path private.
- Never commit your API key. The [setup guide](docs/setup-guide.md) shows how to keep it safe.

## License

This project is released under the MIT License. See the [LICENSE](LICENSE) file.

## Author

Mahesh Karicherla, Hyderabad. [LinkedIn](https://www.linkedin.com/in/mahesh-k-li)
