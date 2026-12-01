---
title: Rules and fields – Smart Defaults
description: "Supported Jira fields, filling only empty fields or replacing values Jira sets itself, the priority-default label, {currentUser}, {today+N} and description formatting in Smart Defaults rules."
---

# Rules and fields

[← Documentation home](index.md)

## What a rule is

A rule belongs to one **project** and one **issue type**. It holds a list of
fields with the value each one should get. There is at most one rule per
project and issue type pair; saving again replaces it.

The rule is applied when the **Create** dialog is open for that project and
issue type. Smart Defaults fills the dialog: nothing is created until the
person clicks **Create**, and the person can change any value first. An issue
created without the dialog, for example on a board, gets the rule's values right
after it is created: see
[Issues created outside the Create dialog](#issues-created-outside-the-create-dialog).
Issues created before that are never changed.

## Supported fields

The editor lists the fields that are on the create screen of the chosen issue
type and that the app supports:

| Field | Value you enter |
| --- | --- |
| Summary | Text, up to 255 characters |
| Description | Text, up to 32 767 characters – see [formatting](#description-formatting) |
| Priority | One of the priorities |
| Assignee, Reporter | A person, or the [current user](#current-user) |
| Labels | One or more labels: no spaces, up to 255 characters each |
| Components, Affects versions, Fix versions | One or more of the existing ones |
| Due date | A date, or a [relative date](#dates) |
| Custom fields of these types | Single select, radio buttons, multi select, checkboxes, cascading select, number, single-line text, multi-line text, date picker, date time picker, URL, single user picker, multiple user picker |

Not supported: Forge custom fields, any other field type, and any field that is
not on the create screen of the issue type. A date time value must include a
time zone; the editor adds your browser's offset.

## Replace a value that is already filled

By default a field is filled **only if it is empty**. Turn on **Replace a value
that is already filled** for a field to overwrite what is there. This is needed
for values that Jira sets itself – Priority always starts with a system default
– so the option is on by default for Priority and off for other fields.

A field counts as empty when it has no value, when Assignee is *Automatic*, or
when the description has no text.

## Issues created outside the Create dialog

Atlassian's documentation lists where Jira runs UI modifications: the
**Create** button, the `c` keyboard shortcut and, in some cases, **Create
subtask** and **Add a child issue**. An issue created any other way, for
example inline on the backlog or a board, by automation or through the REST
API, does not get the dialog's values.

For such issues a rule has the option **Also fill issues created outside the
Create dialog**. It is on by default, also for rules saved before version
2.7.0. Right after the issue is created, the app fills it:

- Only empty fields are filled; a field that already has a value is kept.
- Priority is changed only if the issue has the default Priority and
  **Replace a value that is already filled** is on for Priority.
- Summary is never changed.
- [Current user](#current-user) is the person who created the issue. If an app
  created it, for example automation, fields set to the current user are left
  as they are.
- [Relative dates](#dates) are counted in the time zone of the person who
  created the issue, as set in their Jira profile (UTC for issues created by an
  app).

An issue created in the Create dialog is not changed afterwards: what the
person changed or cleared in the dialog stays as it is. To tell such issues
apart, the app notes when a person opens the Create dialog; the next issue of
that project and issue type that the person creates within 10 minutes counts as
created in the dialog. So if someone opens the dialog, closes it without
creating anything and creates an issue on a board within 10 minutes, that issue
is not filled.

The values appear a few seconds after the issue is created. The edit is made by
the app (the issue history shows Smart Defaults), and the app asks Jira not to
send notifications for it. We checked this on one site on 1 December 2026: an
issue created inline on a board got the values about 3 seconds after it was
created; issues created in the Create dialog, including two in a row with
**Create another**, were not changed.

## Mark issues created with the default Priority

A default Priority hides one thing: an issue with *Medium* may have Medium
because someone chose it, or because nobody looked at the field. To find the
issues worth a second look, turn on **Mark issues created with the default
Priority** in the rule. The option is shown when both Priority and Labels are
on the create screen of the issue type.

Right after an issue of that project and issue type is created, the app checks
its Priority:

- Priority equals the default → the app adds the label `priority-default`.
- Priority is anything else → the issue has no `priority-default` label; if it
  came with one (copied by **Clone** or typed by hand), the app removes it.

The default is the Priority of the same rule when **Replace a value that is
already filled** is on for it; otherwise it is the default priority of the
project's priority scheme in Jira.

The check looks only at the Priority of the created issue, not at how the issue
was created. We checked it on one site on 24 November 2026: the Create dialog
(including **Create another**, a different issue type picked in the dialog, and
Labels hidden from the dialog), creating on a board, **Clone**, and the REST API.
Find the marked issues with the JQL `labels = priority-default`, for example in
a triage filter.

For issue types where the mark is off, including types without a rule, the app
removes `priority-default` from newly created issues, so the label always means
the same thing.

The app checks each issue once, when it is created. Changing Priority later does
not add or remove the label: remove it yourself when the priority has been
reviewed. The label is set by the app, so the issue history shows the change by
Smart Defaults; the app asks Jira not to send notifications for this edit.

## Current user

For people fields (Assignee, Reporter and the user pickers) you can choose
**Current user (who creates the issue)**. The value is stored as `{currentUser}`
and replaced with the person who opens the Create dialog. It works only as the
whole value of a people field, not inside text.

## Dates

For date fields choose a relative date: `{today}`, `{today+7}`, `{today-1}`.
The date is calculated in the browser when the dialog opens, in the person's
local time, and is entered as `YYYY-MM-DD`. The shift is a whole number of days
with up to four digits.

The same tokens work inside text values – Summary, Description and text
fields: `Weekly report {today}` becomes `Weekly report 2026-10-15`.

## Description formatting

In Description and multi-line text fields you can use simple markup, which is
converted to Jira's rich text when the field expects it:

| You type | You get |
| --- | --- |
| `# Heading`, `## Heading`, `### Heading` | Headings |
| `- item` or `* item` | Bulleted list |
| `1. item` | Numbered list |
| `**bold**` | Bold text |
| An empty line | Paragraph break |

## What can prevent a field from being filled

- The field is no longer on the create screen – it is skipped and the other
  fields are still filled.
- A select option, component or version in the rule has been deleted in Jira –
  that value is skipped and the others are still filled. Without this check
  Jira rejects the whole set of values.
- A person hid the field with **Show fields** in the dialog. According to
  Atlassian's documentation, hidden fields are not passed to UI modifications.
- The field already has a value and **Replace a value that is already filled**
  is off.

## Resync

On the **Settings → Apps → Smart Defaults** page, Jira administrators have a
**Resync** button. It deletes the UI modifications the app created in Jira and
creates them again from the saved rules. It repairs a mismatch, for example when
a UI modification was deleted by hand. The rules themselves are kept.

---

[← Documentation home](index.md) · [FAQ →](faq.md)
