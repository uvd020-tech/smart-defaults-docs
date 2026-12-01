---
title: Security Policy – Smart Defaults
description: "How Smart Defaults is built on Atlassian Forge, access control, the permissions it declares, and how to report a vulnerability."
---

# Security Policy

**App:** Smart Defaults

**Last updated:** 1 December 2026

[← Documentation home](index.md)

This policy describes how Smart Defaults ("the app"), developed and maintained by Vudia, protects your data and manages security risk. It complements our [Privacy Policy](privacy.md).

## 1. Architecture and Hosting

The app is built on **Atlassian Forge** and runs on Atlassian's infrastructure. It has no servers of its own and stores no data outside Atlassian. Its manifest declares no external permissions, so the Forge platform does not allow it to make outbound requests to other hosts, and its code contains none.

Infrastructure-level controls – transport encryption, platform patching, physical security – are provided by Atlassian under its shared responsibility model; see the [Atlassian Trust Center](https://www.atlassian.com/trust). We do not operate any infrastructure of our own.

## 2. Data We Handle

Full detail is in the [Privacy Policy](privacy.md); in summary:

- We store the rules administrators create: project and issue type, the fields with their default values, and the account ID of the person who last changed a rule. They are kept in Forge storage and, as a UI modification, in your Jira site.
- We never store passwords, email addresses, payment details, or issue content.
- When a person opens the Create dialog for a project and issue type that have a rule, we store the person's account ID, the project and issue type and the time for up to 10 minutes, to leave the issue created in the dialog unchanged.
- The app does not create issues. It fills the Create dialog in the person's browser; the issue is created only when the person clicks Create. Right after an issue is created, the app may edit it: it fills the empty rule fields of an issue created outside the Create dialog ([details](rules.md#issues-created-outside-the-create-dialog)) and adds or removes the label `priority-default` ([details](rules.md#mark-issues-created-with-the-default-priority)).

## 3. Authentication and Access Control

The app has no login or credential system of its own. Every request is authenticated by the Forge platform using the Jira session of the signed-in person – we never collect, transmit, or store Atlassian usernames, passwords, or API tokens.

Access to rules is checked on the server, for every request:

- listing the rules of all projects and **Resync** require the **Administer Jira** permission;
- listing, reading, saving and deleting the rules of one project require **Administer Jira** or **Administer projects** for that project;
- the lists of projects, issue types, create-screen fields and people are read with the signed-in person's own Jira permissions, so the app never shows a person anything they could not already see in Jira;
- the Create dialog record is written only for the signed-in person's own account ID.

Jira allows UI modifications to be managed only by the app itself, so the app creates, updates and deletes them under its own identity, after the permission check above.

Edits to a new issue are made under the app's own identity, in response to Jira's issue-created event: the app reads the new issue's Priority, Labels, project, issue type and creator and, if the project and issue type have a rule, the issue's fields that are in the rule, the creator's time zone and the project's default priority. It then fills only the rule's empty fields (when the rule allows it) and adds or removes only the label `priority-default`.

The app's requests to Jira are limited to: the person's own permissions, the project list and a project's name, the create-screen metadata of an issue type, people search and lookup, the app's own UI modifications, and, for a newly created issue, its Priority, Labels, project, issue type, creator and the fields of its rule, the creator's time zone, the project's priority scheme, and the edit of the rule's empty fields and of the label `priority-default`.

## 4. Declared Scopes

| Scope | Used for |
| --- | --- |
| `read:jira-work` | Permissions check, projects, create-screen metadata, reading the app's UI modifications, reading a new issue's fields and the project's priority scheme |
| `read:jira-user` | Searching for people in the rule editor; reading the time zone of the person who created an issue |
| `write:jira-work` | Filling values in the Create dialog; filling the empty rule fields of a new issue created outside the dialog; adding or removing the label `priority-default` on a new issue |
| `manage:jira-configuration`, `manage:jira-project` | Required by Atlassian: the UI modifications module needs all scopes of its group to be declared |
| `read:app-data:jira`, `write:app-data:jira` | Recommended by Atlassian's documentation for the UI modifications REST API |
| `storage:app` | Forge storage for the rules and the 10-minute Create dialog records |

No external or outbound permissions are declared.

## 5. Dependencies and Code

- The source code is kept in a private GitHub repository. **Dependabot** alerts and security updates are enabled on it.
- On 15 October 2026 `npm audit --omit=dev` reported no vulnerabilities in the runtime dependencies of the backend and of both front-end bundles. Build-time tools are not part of the delivered app.

## 6. Vulnerability Management and Incident Response

Vulnerabilities reported to us – whether by Atlassian, a researcher, or a customer – are triaged and fixed within the timeframes of Atlassian's Marketplace policy for cloud apps.

If we identify or are notified of a security incident affecting the app:

1. We investigate and confirm scope and impact.
2. We notify Atlassian within 24 hours via a P1 support ticket, as required of Marketplace partners.
3. We contain and remediate the issue.
4. We notify affected customers directly if their data was affected.
5. We review the incident afterward and adjust our practices if needed.

To report a suspected vulnerability or security incident, email **security@vudia.site**. For general support, use **info@vudia.site**; security reports are prioritized ahead of general support requests.

## 7. Business Continuity

The app has no infrastructure of its own, so its availability depends on Atlassian Forge. There is no customer data outside Forge storage and your Jira site, both operated by Atlassian.

## 8. Third-Party Risk

The only third party in our data flow is **Atlassian**, which hosts and operates Forge, Forge storage and Jira. We do not use any other subprocessor, analytics service, or external API.

## 9. Compliance

We do not hold independent security certifications at this time; as a Forge app we rely on the infrastructure controls of Atlassian's platform.

## 10. Policy Review

This policy is reviewed at least annually, and whenever we make a material change to the app's architecture, data handling, or team.

## Contact

- **Security reports / vulnerability disclosure:** security@vudia.site
- **General support:** info@vudia.site – see [Support](support.md)
- **Privacy questions:** see our [Privacy Policy](privacy.md)

---

[← Privacy Policy](privacy.md) · [Documentation home](index.md) · [Support →](support.md)
