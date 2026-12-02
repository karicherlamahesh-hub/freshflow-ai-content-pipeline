# Glossary

Short meanings of the terms used in the FreshFlow docs.

| Term | Meaning |
|---|---|
| API | A way for one program to ask another program to do something. FreshFlow uses the Claude API to write, check, and translate content |
| API key | A secret code that proves you are allowed to use an API. Never share it or commit it to GitHub |
| Writer | The AI node that drafts the content using the brand guide and leaves out claims the rules don't allow |
| Checker | The AI node that tests a draft against the rules and returns pass or fail |
| Translator | The AI node that translates approved content into Telugu using a glossary |
| System prompt | Standing instructions sent with every request: the role, the brand guide, and the rules |
| Token | A small piece of text. One token is about three-quarters of a word |
| JSON | A simple text format for data, used to pass results between workflow steps |
| n8n | A tool that connects steps into one automated workflow |
| Workflow | A chain of steps that runs in order, from the webhook to the Notion table |
| Compliance rule | A written rule that content must follow before a person can publish it |
| Needs human review | A status that means the Checker failed the draft, so a person decides |
| Prompt library | A Google Sheet that keeps every version of a prompt, with notes on what changed |
| Webhook | An address that starts a workflow when it receives a request. FreshFlow starts from a **Webhook** node |
| Webhook path | The last part of the webhook address. Keep it private, because anyone who knows it can start your workflow |
| cURL | A command-line tool that sends requests to an address. The `curl` command sends a test request to the webhook |
| OpenAPI | A standard file format that describes an API. The [API reference](api-reference.md) is built from one |
| Docker | A tool that runs a program, such as n8n, in a container with everything it needs |
| Docker volume | Storage that stays after a container stops. n8n keeps your workflows and credentials in it |
| Codespace | A Linux machine from GitHub that runs in your browser |
| Notion integration | A connection that lets n8n write to your Notion tables. Its secret is called the internal integration secret |