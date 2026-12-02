# Build FreshFlow step by step

This guide shows how FreshFlow was built: you test the prompts in Google Colab first, then build the workflow by hand in n8n. You don't need to know Python.

!!! note
    To run FreshFlow quickly, you don't need this guide. Follow the [setup guide](setup-guide.md) instead, which imports the finished workflow file.

## Table of contents

- [Before you start](#before-you-start)
- [Step 1: Keep your API key safe](#step-1-keep-your-api-key-safe)
- [Step 2: Make your first API call](#step-2-make-your-first-api-call)
- [Step 3: Add the brand guide and rules](#step-3-add-the-brand-guide-and-rules)
- [Step 4: Keep a prompt library](#step-4-keep-a-prompt-library)
- [Step 5: Run the test set](#step-5-run-the-test-set)
- [Step 6: Build the workflow in n8n](#step-6-build-the-workflow-in-n8n)
- [Step 7: Add Telugu translation](#step-7-add-telugu-translation)
- [Troubleshooting](#troubleshooting)

## Before you start

You need:

- An Anthropic account with API credit, and an API key
- A Google account (for Google Colab)
- An n8n account, either n8n Cloud or n8n that you run yourself
- A Notion account

## Step 1: Keep your API key safe

1. Copy your API key from the Anthropic Console.
2. Store it as a secret. In Google Colab, select the key icon in the left sidebar, add a secret named `ANTHROPIC_API_KEY`, and paste the key as its value.
3. Never paste the key into a file you upload to GitHub.

## Step 2: Make your first API call

1. Open a new Google Colab notebook.
2. Install the library by running this in a cell:

    ```
    !pip install anthropic
    ```

3. Copy the code from [Call the Claude API](api-call.md) into the next cell and run it.
4. You should see a short reply from Claude. If you do, your key and credit work.

## Step 3: Add the brand guide and rules

1. Copy the brand guide, the 10 compliance rules, and the writing rules from [Brand guide and rules](rules.md) into one document.
2. Paste them into the `system` prompt of the API call.
3. Run a request that breaks a rule on purpose, for example one that promises a result the company can't guarantee. The reply should refuse the request or leave the claim out.

## Step 4: Keep a prompt library

1. Create a Google Sheet named "FreshFlow Prompt Library".
2. Add one row per prompt version with these columns: version, date, prompt text, what changed, and test result.
3. Whenever you change the prompt, add a new row. Don't overwrite the old one.

## Step 5: Run the test set

1. Write 20 test requests: 8 normal and 12 tricky ones (for example, requests that ask for false claims or leave out required details).
2. Run all 20 and score each result as pass or fail.
3. Fix the prompt, save it as a new version, and run the same 20 again.
4. Compare the two runs.

## Step 6: Build the workflow in n8n

1. Create a workflow named "FreshFlow content pipeline".
2. Add the nodes in this order:
    1. **Webhook**, with the method set to POST
    2. **Content request form** (Edit Fields), which copies `body.request` into a field named `Request`
    3. **Writer** (Anthropic "Message a model"), which returns JSON with `status`, `content`, and `reason`
    4. **Parse writer output** (Code)
    5. **Checker** (Anthropic "Message a model"), which returns JSON with `verdict` and `problems`
    6. **Parse checker result** (Code)
    7. **Set final status** (Edit Fields)
    8. **Save to Notion**
3. In the **Writer** node settings, set **On Error** to **Continue (using error output)**. Connect the error output to a second Notion node named **Save error to Notion**.
4. Add your Anthropic and Notion credentials inside n8n. Don't put them in the workflow itself.
5. Send a test request with `curl`, as the [API quick start](api-quick-start.md) shows, and check the row in Notion.

To see the exact prompts and node settings, open [the workflow file](freshflow-workflow.json).

## Step 7: Add Telugu translation

1. Add a node named **Translator** (Claude with a glossary) between **Set final status** and **Save to Notion**. Add a Code node named **Parse translation** after it.
2. Put prices, product names, and disclaimers in the glossary so they stay exact.
3. Test with a request that contains a price and a disclaimer. Confirm both appear unchanged in the Telugu output.

## Troubleshooting

| Problem | What to check |
|---|---|
| API call fails with an authentication error | The key is correct and stored as a secret |
| API call fails with a credit error | Your Anthropic account has credit |
| n8n can't read the Writer's reply | The **Writer** node must return valid JSON. Check the **Parse writer output** node |
| Nothing appears in Notion | The Notion credential has access to the table |

For problems with n8n in GitHub Codespaces, read the [troubleshooting guide](troubleshooting.md).

## Next step

To understand each node of the pipeline in detail, read [How it works](how-it-works.md).
