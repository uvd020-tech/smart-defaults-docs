---
title: Description template in the Jira Create dialog | Smart Defaults
description: "How to pre-fill the Description field of the Jira Cloud Create dialog with a template for each issue type, with headings, lists, bold text and today's date."
---

# Add a description template to the Jira Create dialog

[← Documentation home](index.md)

You want every new Bug to open with the same sections, so reporters fill in
steps, expected result and actual result instead of one line of text.

## What Jira does without an app

In company-managed projects, Atlassian's knowledge base article
[Set Default Description in Jira Cloud Company-Managed Projects](https://support.atlassian.com/jira/kb/adding-default-description-in-company-managed-project/)
(updated on September 26, 2025) says: "Currently, adding default values to the
system description field isn't supported."

In team-managed projects, Atlassian's page
[Customize work item fields in team-managed spaces](https://support.atlassian.com/jira-software-cloud/docs/customize-an-issues-fields-in-team-managed-projects/)
says a field "can have a unique default value on each work type". The page does
not say whether this includes Description.

## With Smart Defaults

1. Open **Settings → Apps → Smart Defaults** (Jira administrators), or
   **Project settings → Apps → Smart Defaults** (project administrators).
2. Click **Add rule** and choose the project and the issue type, for example
   *Bug*.
3. Tick **Description** and type the template:

   ```
   ## Steps to reproduce
   1. Go to ...
   2. Click ...

   ## Expected result
   What should happen.

   ## Actual result
   What happens instead.

   Reported on {today}
   ```

4. Click **Save**.
5. Open **Create** for that project and pick *Bug*. The description has
   headings, a numbered list and today's date in place of `{today}`.

The same rule works in company-managed and team-managed projects. The person
creating the issue edits the template like any other text.

## Markup you can use

| You type | You get |
| --- | --- |
| `# Heading`, `## Heading`, `### Heading` | Headings |
| `- item` or `* item` | Bulleted list |
| `1. item` | Numbered list |
| `**bold**` | Bold text |
| An empty line | Paragraph break |
| `{today}`, `{today+7}` | A date, for example `2026-10-15` |

## Good to know

- The template is entered only when Description is empty. If it already has
  text, turn on **Replace a value that is already filled** for Description to
  overwrite it.
- Description can hold up to 32 767 characters.
- Defaults are applied in the **Create** dialog. Issues created in other ways,
  for example by automation or the REST API, do not get them.

More in [Rules and fields](rules.md#description-formatting).

---

[← Default priority](default-priority.md) · [Default assignee and due date →](default-assignee-due-date.md)
