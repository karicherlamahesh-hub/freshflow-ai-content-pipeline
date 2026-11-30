---
name: docs-review
description: Reviews a docs page in this repo against the FreshFlow style guide (docs/style-guide.md) and checks the facts against the repo files. Use when I ask you to review, check, or give feedback on a docs page.
disallowed-tools: Edit Write
---

# Docs review

## Rules

- Read docs/style-guide.md first. Use it as the rules.
- Review only the page I name. If I do not name a page, ask which one.

## How to review

1. Read the page from top to bottom.
2. Check every section of the style guide: voice and tone, plain English, grammar, formatting, notes and warnings, and words.
3. Check the facts against the repo files. Compare node names, setting names, file names, and commands with the real files.
4. Check that every link points to a page or file that exists.

## FreshFlow checks

- Node names must match docs/freshflow-workflow.json exactly. For example: Webhook, Writer, Checker, and Translator.
- The page must say Notion table, not Notion database.
- The page must say select, not click.
- Flag any real webhook URL, webhook path, webhook ID, API key, token, or personal email address. This is a public repo, so only placeholders are allowed. Placeholders such as YOUR-N8N-HOST and your-webhook-path are fine.

## How to report

- List the problems one by one. For each problem give the file name, the line number, the rule, and a fix in this form: Write: (fixed text). Not: (original text).
- Label each problem: Must fix for a wrong fact, a secret, or a broken rule. Should fix for clarity or consistency. Optional for small taste.
- Put the Must fix items first.
- End with two lines: what is good on the page, and the three most important changes.
- Use short, simple words.

## What not to do

- Do not change any file. I edit the files myself.
- Do not invent facts. If you are not sure, write [needs check] and name the file that can confirm it.
- Do not rewrite the whole page. Show only the fixes for the problems you find.
- Do not print the value of a secret. Give the file name and line number only.
