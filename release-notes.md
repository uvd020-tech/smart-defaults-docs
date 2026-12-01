---
title: Release notes – Smart Defaults
description: "What changed in each version of Smart Defaults for Jira Cloud, newest first: new features, security and maintenance updates."
---

# Release notes

[← Documentation home](index.md) · [Support](support.md)

What changed in each version of the app, newest first. Version numbers are the
same as on the
[Atlassian Marketplace](https://marketplace.atlassian.com/apps/2494740556).

---

## December 1, 2026 – Issues created outside the Create dialog

**Version:** 2.7.0

| Area | Features and fixes |
| --- | --- |
| Rules | New rule option **Also fill issues created outside the Create dialog**, on by default, also for existing rules. An issue created without the dialog, for example inline on the backlog or a board, gets the rule's values in its empty fields right after it is created. Issues created in the Create dialog are not changed afterwards. [Details](rules.md#issues-created-outside-the-create-dialog) |

---

## November 26, 2026 – Maintenance

**Version:** 2.6.0

| Area | Features and fixes |
| --- | --- |
| Maintenance | Replaced the front-end build tool, which removes third-party build libraries with known vulnerabilities. |

---

## November 24, 2026 – Mark issues created with the default Priority

**Version:** 2.4.0 – 2.5.0

| Area | Features and fixes |
| --- | --- |
| Rules | A new option adds the label `priority-default` to issues created with the default Priority, so you can find them with `labels = priority-default`. |
| Coverage | The check runs right after an issue is created, so it also covers issues created on a board, with **Clone** or through the REST API. |

Details:
[Mark issues created with the default Priority](rules.md#mark-issues-created-with-the-default-priority).

---

## November 22, 2026 – Security updates

**Version:** 2.3.0

| Area | Features and fixes |
| --- | --- |
| Maintenance | Updated third-party libraries with security fixes. |

---

## October 23, 2026 – First public release

**Version:** 2.2.0

| Area | Features and fixes |
| --- | --- |
| Defaults | Default values in the Create dialog, one rule per project and issue type. |
| System fields | Summary, Description, Priority, Assignee, Reporter, Labels, Components, Affects and Fix versions, Due date. |
| Custom fields | Selects, radio buttons, checkboxes, cascading select, number, text, date, date time, URL, user pickers. |
| Dynamic values | `{currentUser}`, `{today}`, `{today+N}`. |
| Description templates | Headings, lists and bold. |
| Behaviour | Fill empty fields only, or replace values Jira sets itself. |
| Administration | Rules are managed by Jira administrators and project administrators. |
| Hosting | Runs on Atlassian: no external services, no outbound calls. |

---

[← Documentation home](index.md)
