---
title: Default priority for each issue type in Jira Cloud | Smart Defaults
description: "How to give each issue type (work type) its own default priority in the Jira Cloud Create dialog, for example High for every Bug, and what Jira's priority schemes do on their own."
---

# Set a default priority for each issue type in Jira Cloud

[← Documentation home](index.md)

You want every new Bug in a project to start as *High*, while Tasks keep
*Medium*. This page shows what Jira offers on its own and how to do it with
Smart Defaults.

## What Jira does without an app

Jira takes the default priority from the priority scheme. Atlassian's page
[Manage priority schemes](https://support.atlassian.com/jira-cloud-administration/docs/manage-priority-schemes/)
says: "A priority scheme allows you to associate a subset of priorities with
particular spaces" and "All work items in the spaces that you've associated
with your scheme will use the default priority."

So the default is set per project (space), and every issue type in that
project gets the same one. The page does not mention a default per issue type.

## With Smart Defaults

1. Open **Settings → Apps → Smart Defaults** (Jira administrators), or
   **Project settings → Apps → Smart Defaults** (project administrators).
2. Click **Add rule**.
3. Choose the project and the issue type, for example *Bug*.
4. Tick **Priority** and choose *High*.
5. Leave **Replace a value that is already filled** on. Priority always starts
   with Jira's default, so without this option the field is never empty and
   the rule would not change it. The option is on for Priority by default.
6. Click **Save**.
7. Open **Create** for that project, pick *Bug*: Priority is *High*.

Repeat for other issue types. Each project and issue type pair has its own
rule, so Bugs can start as *High* and Stories as *Low* in the same project. The person creating the issue can still change the priority before
clicking **Create**.

## Find issues nobody prioritised

A default priority hides one thing: an issue with that priority may have it
because someone chose it, or because nobody looked at the field. Turn on
**Mark issues created with the default Priority** in the rule, and the app adds
the label `priority-default` to such issues. Find them with the JQL
`labels = priority-default`. Details are in
[Rules and fields](rules.md#mark-issues-created-with-the-default-priority).

## Good to know

- Defaults are applied in the **Create** dialog. Issues created in other ways,
  for example by automation or the REST API, do not get them.
- Priority must be on the create screen of the issue type.
- Values can appear a few seconds after you pick the issue type.

---

[← Documentation home](index.md) · [Description templates →](description-template.md)
