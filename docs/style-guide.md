# FreshFlow writing guidelines

This page lists the writing rules for all FreshFlow docs. The rules come from the Google developer documentation style guide and the Microsoft Writing Style Guide.

## 1. Voice and tone

- Write in a friendly, professional, and conversational tone.
- Be direct, confident, and helpful. Avoid sounding robotic or overly formal.
- Lead with the most important information and remove unnecessary words.
- Use contractions where they make the writing sound natural.
- Don't pre-announce features or future plans.

Write: Select **Save** to store your changes.<br>
Not: You can make use of the Save option in order to store your changes.

## 2. Plain English for global readers

- Use simple, internationally understood English.
- Explain technical terms when they first appear.
- Avoid idioms, slang, and culturally specific expressions.
- Keep most sentences under 25 words, with one main idea in each sentence.
- Don't use e.g., i.e., or etc. Write "for example", "that is", or list the items.

Write: The webhook sends data to your workflow.<br>
Not: The webhook kicks things into gear behind the scenes.

## 3. Grammar (voice, tense, person)

- Prefer active voice and make it clear who performs each action.
- Use second person (you, your) when addressing readers.
- Use present tense for explanations and instructions.
- Place conditions before the actions readers should take.
- Start each step with a verb. Avoid "There is" and "There are".
- Use standard American English spelling and punctuation.

Write: If the request is valid, select **Submit**.<br>
Not: Select Submit if the request is valid.

## 4. Formatting (headings, lists, bold, code font)

- Use sentence case for headings and subheadings.
- Use numbered lists for sequential steps and bullets for grouped information.
- Use bold only for UI elements, such as button names, menu options, and node names.
- Use code font for code, API endpoints, JSON keys, and technical values.
- Use the serial comma: Writer, Checker, and Translator.
- Use descriptive link text. Don't write "click here".
- Write dates in the format November 30, 2026 to avoid ambiguity.

Write: Select **Save**, then copy the `workflow_id` value.<br>
Not: Select Save, then copy the workflow_id value.

## 5. Notes and warnings

- On the docs site, write notes and warnings as boxes: `!!! note` and `!!! warning`. In the README, use GitHub alerts: `> [!NOTE]` and `> [!WARNING]`.
- Use a note for additional information that helps readers understand a step.
- Use a warning for actions that could cause errors, data loss, or unexpected results.
- Place notes and warnings close to the relevant instructions.
- Explain the potential impact and the action readers should take.
- Don't use warnings for optional or general information.

Write:

```text
!!! note
    The workflow runs only when the webhook receives a request.
```

Not: WARNING: Please remember that the workflow may run when a request is received.

## 6. Words I always write the same way

| Write | Don't write |
|---|---|
| workflow | work flow |
| webhook | web hook, Web hook |
| API | Api, api |
| JSON | Json, json |
| FreshFlow | Fresh Flow, Freshflow |
| Notion table | Notion database, Notion sheet |
| select | click, tap |
| Writer node | writer node, Writer Agent |
| Checker node | checker node, checker |
| Translator node | translator node, translation step |

Use the exact names of FreshFlow nodes and UI labels, as they appear in n8n and Notion. For example, the first node is named **Webhook**, with a capital W.

Write: The **Writer** node sends the content to the **Checker** node.<br>
Not: The writer sends the content to the checker node.
