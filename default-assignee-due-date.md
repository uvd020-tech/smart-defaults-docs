---
title: Default assignee and due date for new Jira issues | Smart Defaults
description: "How to make new Jira Cloud issues assigned to the person who creates them and due in seven days, set per project and issue type in the Create dialog."
---

# Set a default assignee and due date for new Jira issues

[← Documentation home](index.md)

You want every new Task to be assigned to the person who creates it and to be
due in a week, without anyone filling these fields by hand.

## What Jira does without an app

Atlassian's knowledge base article
[Can't Change Default Assignee in Jira Cloud](https://support.atlassian.com/jira/kb/unable-to-change-the-default-assignee-field/)
(updated on September 25, 2025) says: "The default assignee of an issue
can only be either the Project Lead or unassigned."

## With Smart Defaults

1. Open **Settings → Apps → Smart Defaults** (Jira administrators), or
   **Project settings → Apps → Smart Defaults** (project administrators).
2. Click **Add rule** and choose the project and the issue type, for example
   *Task*.
3. Tick **Assignee** and choose **Current user (who creates the issue)**. The
   value is stored as `{currentUser}`.
4. Tick **Due date** and choose a relative date: `{today+7}`.
5. Click **Save**.
6. Open **Create** for that project and pick *Task*. Assignee is you, Due date
   is seven days from today.

`{currentUser}` is the person who opens the Create dialog, so each teammate gets
their own name. The date is calculated in the person's browser, in their local
time, when the dialog opens.

## Other combinations

- A fixed assignee: pick a person instead of the current user, for example the
  team's triage lead for every Bug.
- Reporter and user picker custom fields accept a person or `{currentUser}`
  the same way.
- Relative dates work in Due date and in date custom fields: `{today}`,
  `{today+14}`, `{today-1}`. The shift is a whole number of days.
- The same tokens work inside text: a Summary `Weekly report {today}` becomes
  `Weekly report 2026-10-15`.

## Good to know

- An Assignee set to *Automatic* counts as empty, so the rule fills it.
- `{currentUser}` works only as the whole value of a people field, not inside
  text.
- Defaults are applied in the **Create** dialog. Issues created in other ways,
  for example by automation or the REST API, do not get them.

More in [Rules and fields](rules.md#current-user).

---

[← Description templates](description-template.md) · [Documentation home](index.md)
