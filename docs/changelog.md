# Changelog

All notable changes to the FreshFlow docs.

## December 2, 2026

- Corrected the roles of the **Writer** and **Checker** nodes. The Writer removes claims the rules don't allow, and the Checker returns pass or fail.
- Corrected when each status is set, and used the spelling "Needs human review" everywhere, as the workflow writes it.
- Updated the README, How it works, and the step-by-step guide for the workflow that starts from a **Webhook** node.
- Added the 5 writing rules from the prompts to the rules page, and removed "save time", "simple", and "easy" from the words to use.
- Renamed the setup guide to "Run FreshFlow in GitHub Codespaces" and added the Notion column types.
- Rewrote the home page and grouped the site navigation.
- Added new terms to the glossary, and fixed style guide slips such as "click" and missing serial commas.
- Moved the screenshots into `docs/images`.

## November 30, 2026

- Added the portfolio page, with five samples and a short note on each.
- Fixed the setup guide after a review with the docs-review skill. It now has twelve steps, including new steps to choose your Notion tables and to set your own webhook path.
- Added the style guide page with the FreshFlow writing guidelines.
- Added the README rewrite sample, with the original README, the rewrite, and a table of changes.

## November 28, 2026

- Added the setup guide for running FreshFlow on Linux with Docker.
- Added the troubleshooting guide and linked it from the setup guide.
- Fixed errors and unclear steps in both guides after a review.

## November 27, 2026

- Added the OpenAPI specification for the FreshFlow webhook.
- Added a test-mode server and a 404 response to the specification.
- Explained in the specification that a 200 response means the workflow started, not finished.
- Added the API reference page.
- Added the API quick start with curl examples.
- Updated the exported workflow file so that it starts from a webhook.

## November 26, 2026

- Added the API basics page.
- Added a Postman collection for the FreshFlow API.

## November 25, 2026

- Added the HTTP status codes page.

## November 24, 2026

- Published the docs as a website with MkDocs and GitHub Pages.
- Added automatic publishing with GitHub Actions.
- Added a link to the documentation website in the README.
- Added a changelog page and a FAQ page.

## November 23, 2026

- Rewrote the README in clean Markdown with a table of contents.
- Added a glossary and a license.
- Added a `.gitignore` file to keep API keys out of the repo.
- Turned API key safety and known limits into callouts.
