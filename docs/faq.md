# FAQ

Short answers to common questions about FreshFlow.

## Do I need to know Python?

No. The [setup guide](setup-guide.md) uses only copy-and-paste terminal commands and the n8n editor.

## What accounts do I need?

An Anthropic account with API credit, a Notion account, and a GitHub account. For the full list, see [Before you start](setup-guide.md#before-you-start) in the setup guide.

## Where should I keep my API key?

Only in the credential box in n8n, or as a secret in Google Colab. Never put it in a file you upload to GitHub. See [Keep your API key safe](quick-start.md#step-1-keep-your-api-key-safe).

## What do the Writer, Checker, and Translator nodes do?

The **Writer** node drafts the content using the brand guide and leaves out claims the rules don't allow. The **Checker** node tests the draft against the rules and returns pass or fail. The **Translator** node translates approved content into Telugu using a glossary. For details, read [How it works](how-it-works.md).

## Can I trust the Checker?

Not on its own. The Checker is an AI model, so it can miss problems or flag good content. Human review is the safety net. The 10 rules and the company are made up for this demo.

## My API call shows an error. What should I do?

Check the table of common errors on the [Call the Claude API](api-call.md#common-errors) page. It lists the likely cause and the fix for a wrong or missing key, no API credit, a wrong model name, and a reply that's cut off.
