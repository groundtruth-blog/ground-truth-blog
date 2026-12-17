---
layout: post
title: "Departing employee data theft: an offboarding checklist with the Teramind setup for each step"
description: >-
  How to stop a departing employee from copying files, code or customer data: a day-by-day
  offboarding checklist for HR, IT, security and legal, the audit log event names and
  retention for Microsoft 365, Google Workspace, Entra ID, Okta, GitHub, Slack, Salesforce,
  AWS and Windows, and the exact Teramind NextGen monitoring profile and behavior rule
  settings for each exit route, read from a live console on 2026-12-17.
author: "Teramind Team"
pillar: Insider risk engineering
image: /assets/img/offboarding-rule-removable-media-files.png
tags: [insider-risk, offboarding, data-loss-prevention, teramind, audit-logs, departing-employee]
faq:
  - q: "How do I stop a departing employee from taking data?"
    a: >-
      Start on the day notice is given, not on the last day. Tell IT and security the same
      day, review the person's activity for at least the 30 days before the notice, reduce
      access to what the handover needs, watch the exit routes (USB, personal cloud, personal
      email, printing, AI chats, git) until the last day, and keep the device and accounts
      intact until the review is closed. In most public cases the files were copied before
      the last day.
  - q: "Can Teramind detect a departing employee copying files?"
    a: >-
      Yes, on computers where the Teramind agent is installed and the Files category was on
      in the monitoring profile before the copying started. A behavior rule of type Activity
      with the activity Files, condition File operation is one of Write and Drive All external
      drives, fires when a file is written to a USB or other external drive; the action can be
      Notify, Warn, Record video or Block. Uploads through the browser are matched with File
      operation Upload and an Upload URL condition. Teramind does not see a download made
      straight from a cloud service on a personal device; that is only in the service's own
      audit log.
  - q: "Which Teramind plan does an offboarding review need?"
    a: >-
      Starter is not enough. Its rules cover schedules, webpages, applications, instant
      messaging, browser plugins, the registry and Windows log events, and its actions are
      Warn, Block, Notify and Redirect. Rules on files, email and printing, and the Record
      video action, need a higher plan. Rules that inspect content (Content Sharing rules,
      such as clipboard and classified-data rules) need Teramind DLP. OCR rules need Teramind
      Enterprise. Source: Teramind's plan comparison,
      https://kb.teramind.co/en/articles/8790885-what-is-the-difference-between-teramind-starter-teramind-uam-teramind-dlp-and-teramind-enterprise
  - q: "How far back should the log review go when someone resigns?"
    a: >-
      At least 30 days before the notice, and 90 days if the logs reach that far. This is
      Best Practice 20 of the CERT Common Sense Guide to Mitigating Insider Threats, seventh
      edition. Several logs keep less than that by default: Entra ID sign-ins 7 days on the
      Free plan, GitHub Enterprise Cloud git events 7 days, so export them on the day of
      notice.
  - q: "Can Teramind detect git push to a personal repository?"
    a: >-
      Partly. An Activity rule on Applications with Application Name contains git.exe,
      Command line arguments contains a git subcommand, and Launched from CLI, fires on git
      commands typed in a console on Windows only (macOS and Linux agents do not support those
      criteria). The sample rule on our demo instance matches
      git add, git commit -m and git pull, not git push, so add git push and git remote add
      yourself. The rule sees the command line, not the remote's owner, and git run from an
      IDE without a console is not covered by that condition. We have not tested this end to
      end.
  - q: "Should all access be removed on the day someone resigns?"
    a: >-
      Not when the person will work a notice period: the handover needs access. Remove
      administrator roles, bulk-export rights and access the handover does not need, and
      review activity until the last day. When the organisation ends the employment, disable
      everything at the moment the person is told.
  - q: "Is it legal to review a departing employee's activity on work systems?"
    a: >-
      It depends on the country, and this page is not legal advice. The UK ICO and the EU
      data protection authorities (Opinion 2/2017) both say workers must be told that
      monitoring exists and what it is for, and that it must be proportionate. Do that before
      anyone resigns, and make the review routine for every departure.
---

To stop a departing employee from taking data, start on the day notice is given. Tell IT and security the same day, review that person's activity for at least the 30 days before the notice, cut access down to what the handover needs, watch every exit route until the last day, and keep the device and the accounts intact until the review is closed. Removing access on the last day is necessary, but in most public cases the files were copied before that day.

This page is the checklist for that, day by day and owner by owner. The checklist itself works with any tool. It adds two things a checklist usually leaves out: the exact audit log event names and retention periods for the systems where the evidence lives, and the exact Teramind settings for each step.

**Checked against:** Teramind NextGen web console, version 26.49.1 (build 08a45ad0), on a Teramind demo instance, 2026-12-17. Monitoring profile and behavior rule settings were read from the console screen by screen. The rules were not triggered end to end from an agent for this page; agent behaviour and operating system coverage come from Teramind's knowledge base, linked at each step. Retention figures for other systems were read from each vendor's documentation on 2026-12-03. **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). **Maintained by** the Teramind team. **Disclosure:** Teramind sells one of the tools described here; Microsoft Purview and GitHub's own controls are covered on the same terms, with their limits.

- [Quick answers](#quick-answers)
- [Every exit route at a glance](#every-exit-route-at-a-glance)
- [Windows, macOS and Linux coverage](#windows-macos-and-linux-coverage)
- [How to read the checklist](#how-to-read-the-checklist)
- [Before anyone resigns](#before-anyone-resigns)
- [The day notice is given](#the-day-notice-is-given)
- [The notice period](#the-notice-period)
- [The last working day](#the-last-working-day)
- [The 30 days after](#the-30-days-after)
- [When the organisation ends the employment](#when-the-organisation-ends-the-employment)
- [Teramind rule settings, as text](#teramind-rule-settings-as-text)
- [Source code: the GitHub side](#source-code-the-github-side)
- [If you run Microsoft Purview instead](#if-you-run-microsoft-purview-instead)
- [Choosing the control for each route](#choosing-the-control-for-each-route)
- [Which logs to review, and how long they are kept](#which-logs-to-review-and-how-long-they-are-kept)
- [The cases behind the items](#the-cases-behind-the-items)

## Quick answers

**What to do, in order.** Before anyone resigns: make sure file, web, email and print activity is logged and kept long enough. Day of notice: HR tells IT and security the same day; security reviews at least 30 days back (90 where logs allow); IT exports short-lived logs (GitHub git events: 7 days; Entra sign-ins: 7 days on Free) and cuts admin and bulk-export rights but keeps what the handover needs. Notice period: watch USB, personal cloud, personal email, printing, AI chats and git weekly. Last day: disable sign-in and revoke sessions and tokens (an issued Entra access token lives about an hour), revoke what SSO does not cover, collect the device unwiped. After: check for sign-ins after the last day, rotate shared secrets, delete accounts only after mail and files are held (Microsoft 365 restore window 30 days, Google Workspace 20). Full list with owners: [the checklist](#before-anyone-resigns).

**Which logs and events.** Microsoft 365: `FileDownloaded`, `FileSyncDownloadedFull`, `AnonymousLinkCreated`, `SharingInvitationCreated`, inbox rules `New-InboxRule`/`Set-InboxRule`, forwarding via `Set-Mailbox` with `ForwardingSmtpAddress` (180 days, 1 year on E5). Google Drive: `download`, `copy`, `print`, `change_user_access`, `change_document_visibility` (6 months). GitHub Enterprise Cloud: `git.clone`, `git.fetch`, `repo.download_zip` (git events 7 days, API or streaming only). Salesforce: Report Export event log files plus Login History. Details: [the logs table](#which-logs-to-review-and-how-long-they-are-kept).

**USB, personal cloud, AI chats on the laptop.** With Teramind: activity rules scoped to a notice-period group ([settings](#teramind-rule-settings-as-text)); on macOS, uploads are tracked only to Google Drive and OneDrive. With Microsoft Purview: Endpoint DLP activities `Copy to USB removable device`, `Upload to a restricted cloud service domain`, `Paste to supported browsers`, with USB device groups and the Generative AI websites group ([Purview](#if-you-run-microsoft-purview-instead)).

**A push to a personal GitHub account.** It never appears in your own audit log. To prevent it you need Enterprise Managed Users plus "Enable enterprise access restrictions" (Enterprise > Settings > Authentication security) and a proxy that injects `sec-GitHub-allowed-enterprise: ENTERPRISE-ID` into `github.com/*`, `api.github.com/*` and `*.githubcopilot.com`; block SSH (port 22 and `ssh.github.com`) and `github.dev` outright. On the laptop, log process command lines and alert on `git push` and `git remote add` to remotes outside your organisation: Sysmon event 1 or Windows event 4688 with command-line auditing, auditd on Linux, your EDR on macOS. Teramind's sample git rule matches `git add`, `git commit -m` and `git pull`, not `git push`; add it yourself (Windows only). Details: [the GitHub side](#source-code-the-github-side).

**Files out of an RDP session, mail to a personal address.** Teramind: a Files rule with `File operation: Copy` and `RDP File Transfer` (Windows only), and an Emails rule with `Has attachments`, `Mail Direction: outgoing`, `Mail To` personal domains. Purview: `Copy or move using RDP` (not on macOS). On the session host, turning off drive and clipboard redirection stops the copy whatever endpoint tool you run ([configure clipboard redirection](https://learn.microsoft.com/en-us/azure/virtual-desktop/redirection-configure-clipboard)). After the person leaves, check forwarding and inbox rules in the mail audit log.

## Every exit route at a glance

The middle column applies to computers with the Teramind agent, for the period when the matching monitoring category was on. The right column is the record that exists without the agent.

| Exit route | In Teramind (agent on the computer) | Only in the service's or system's own log |
|---|---|---|
| Files written to a USB or external drive | Rule: Activity, Files, `File operation` is one of `Write`, `Drive` = `All external drives`. Can Block. [Settings](#rule-1-files-written-to-removable-media) | Windows events 6416 and 4663, if removable-storage auditing was on |
| Upload to personal cloud storage through the browser | Rule: Activity, Files, `File operation` = `Upload`, `Upload URL` contains the domain. [Settings](#rule-2-uploads-to-personal-cloud-storage) | Nothing in your own cloud logs: the destination is somebody else's account |
| Sync client (Dropbox, Google Drive, iCloud) | Documented template "Write to cloud drive (native)". Whether it covers iCloud is not confirmed | A network proxy, if one inspects the traffic |
| Mail to a personal address | Rule: Activity, Emails, `Has attachments`, `Attachment name`, `Mail Direction`. [Settings](#rule-3-outgoing-email-with-attachments) | Mail audit log. Inbox rules and forwarding are only there |
| Printing | Rule: Activity, Printing, `Number of pages` >= N. [Settings](#rule-4-large-print-jobs) | Print server logs, where they exist |
| Files or text sent to AI chats | Rule: Activity, Files, `Upload URL` list of AI domains, action Block. [Settings](#rule-5-file-uploads-to-ai-chats). Content Sharing rules for pasted text | Not checked for this page |
| git push to a personal account | Windows only: rule on `Command line arguments`. [Settings](#rule-6-git-commands-typed-in-a-console). To block it: [GitHub enterprise access restrictions](#source-code-the-github-side) | Never in your own audit log. Clones from your repositories: `git.clone`, `git.fetch`, `repo.download_zip` |
| Files copied out of a remote desktop session | Rule: Activity, Files, `File operation` = `Copy`, `RDP File Transfer`. [Settings](#rule-7-files-copied-out-of-a-remote-desktop-session) | Windows RDS policy, not a log |
| Download from SharePoint, OneDrive or Google Drive | Web file events, when the download went through the browser on a monitored computer | Purview audit log or Drive log events. They cover every device |
| Report exported from the CRM | A file downloaded through the browser | The CRM event log names the report and the format |
| Sign-ins | Login sessions on the monitored computer | Identity provider logs: every sign-in from every device |
| Anything on a personal phone or a computer without the agent | Nothing | The logs of the service that was used |

## Windows, macOS and Linux coverage

What each rule on this page can do per operating system, from Teramind's [features by operating system](https://knowledge.teramind.co/en/articles/15262363-what-features-are-supported-in-windows-mac-and-linux) page (updated 2026-12-10). "Yes" means every criterion the rule uses is listed as supported for that agent.

| Rule or setting | Windows | macOS | Linux |
|---|---|---|---|
| [Rule 1](#rule-1-files-written-to-removable-media): File operation Write, Drive external | Yes | Yes | Yes (Drive: All or External only) |
| [Rule 2](#rule-2-uploads-to-personal-cloud-storage): browser upload matched by `Upload URL` | Yes | No. Only uploads to Google Drive and OneDrive through the browser are tracked, and `Upload URL` is not a supported criterion | The criterion is listed for rules, but the Files monitoring setting for upload and download is not supported |
| `Cloud provider` criterion (sync clients) | Yes | No | No in Activity rules, yes in Content Sharing rules |
| [Rule 3](#rule-3-outgoing-email-with-attachments): email criteria | Yes | Gmail, Outlook Web and New Outlook desktop only (not Classic Outlook). `Attachment Extension` not supported | Gmail and Outlook Web only |
| [Rule 4](#rule-4-large-print-jobs): Number of pages | Yes | Yes, but print servers (network printers) are not monitored | Yes |
| [Rule 5](#rule-5-file-uploads-to-ai-chats): AI upload by `Upload URL` | Yes | No, same limit as rule 2 | See rule 2 |
| AI Usage monitoring (prompts and replies) | ChatGPT Web and App, Gemini Web, Google AI Mode, Claude Web and Desktop, Copilot Web | ChatGPT Web, Gemini Web, Google AI Mode, Claude Web, Copilot Web; attachments for ChatGPT, Claude and Copilot Web | ChatGPT Web, Gemini Web, Google AI Mode, Claude Web, Copilot Web |
| [Rule 6](#rule-6-git-commands-typed-in-a-console): `Launched from CLI` and `Command line arguments` | Yes | No: neither criterion is supported, and Console Commands are not monitored | No: `Command line arguments` is not supported. Interactive SSH sessions are recorded with keystrokes instead |
| [Rule 7](#rule-7-files-copied-out-of-a-remote-desktop-session): `RDP File Transfer` | Yes | No | No |
| Clipboard monitoring and Clipboard content rules | Yes | No | Yes |
| Monitoring profile > Advanced > Restrictions (disable USB, Wi-Fi, Bluetooth) | Yes | No | No |
| Monitoring profile > Advanced > RDP Options (disable printer, local drive, clipboard sharing) | Yes | No | No |
| Actions Block, Warn, Notify, Lock out user | Yes | Yes | Yes |
| Action Record video | Yes | Yes | No |
| Actions Redirect and Command | Yes | No | Yes |

For a Mac fleet this means: removable media, printing and email in browser or New Outlook are covered by rules; uploads to anything except Google Drive and OneDrive, git, RDP and the clipboard are not. Plan those routes on the service side (the logs table) or with your MDM.

## How to read the checklist

**N** is the day the employee gives notice, or the day the organisation decides to end the employment. **T** is the last working day. Every item names one owner and can be copied into a ticket on its own. Items with a case number point to a public case in [the cases behind the items](#the-cases-behind-the-items), each with its primary source.

Two limits. The checklist is about data, so payroll, benefits and equipment logistics are left out. And it is not legal advice: what an employer may review, and what it must tell workers first, differs by country.

Steps marked **In Teramind** use the menu names of the NextGen console. Teramind also has a Legacy console where some menus are named differently; the Legacy name is given in brackets where it differs, from the [NextGen migration guide](https://knowledge.teramind.co/en/articles/13914256-teramind-nextgen-migration-guide).

Teramind works through an agent on the computer. It records what happens on computers where the agent is installed, from the day it is installed and for the monitoring categories that were switched on. What happens on the server side of a cloud service, or on a device without the agent, is in the logs listed in [the logs table](#which-logs-to-review-and-how-long-they-are-kept). The checklist needs both.

Most people who leave take nothing they should not. The list is the same for everyone so that nobody is singled out, and so that a review of one person's activity is a routine step with a record, never an accusation.

## Before anyone resigns

These are standing preparations. Without them the steps after notice have nothing to work with.

- [ ] **P1 · Security.** List the data that would do the most damage if it left: customer lists, source code, pricing, designs, personal data. Note which systems hold each. Log review starts with those systems.
- [ ] **P2 · IT.** Check that the logs in [the logs table](#which-logs-to-review-and-how-long-they-are-kept) are switched on and kept long enough. Some are off by default and some are kept for only 7 to 30 days.
  - **In Teramind.** Open Configurations > Monitoring Profiles (Legacy: Monitoring Settings) and the profile assigned to these employees. Each row is a category with an on/off switch, a Tracking time (Always, or custom days and hours) and its settings. For an offboarding review these must be on before anyone resigns: `Files`, `Websites`, `Emails` (the Outgoing setting is separate), `Printing`, `Instant Messaging` (with the applications to monitor), `AI Usage`, `Applications`, `Keystrokes`, `Screen Recording`. `Offline Recording` covers time without a connection; it is off in the profile shown below. Teramind cannot show activity from before a category was switched on, so this step decides what N2 will find. [Monitoring settings](https://kb.teramind.co/en/articles/8816181-monitoring-settings)

<figure>
  <img src="{{ '/assets/img/offboarding-monitoring-profile.png' | relative_url }}" alt="Teramind NextGen console, Configurations, Monitoring Profiles, High Risk Employees. A table with columns What to monitor, Tracking time, Settings, Actions. Categories switched on with tracking time Always: AI Usage, Screen Recording, Applications, Websites, Social Media, Instant Messaging (Hangouts, WhatsAppWeb, Slack, SlackWeb, LinkedIn, Microsoft Teams Web, Microsoft Teams, WebEx Web, Zoom Web), Online Meetings (Zoom, RingCentral, AirCall, 8x8, Microsoft Teams, WebEx, BlueJeans), Emails (Outgoing Off), Files, Keystrokes (Monitor keystrokes for password fields in desktop apps Off), OS State, Geolocation, Printing, Network, Registry, Camera Usage, Audio, OCR. Offline Recording is off.">
  <figcaption>A monitoring profile in the NextGen console. The demo instance ships one named High Risk Employees; the categories and their order are the same in every profile.</figcaption>
</figure>

- [ ] **P3 · IT.** Keep one list of everything a person can sign in to, including services outside single sign-on, shared accounts, API keys and personal access tokens. An account nobody remembers is an account nobody disables (cases 9 and 10).
- [ ] **P4 · HR.** Agree in writing how HR tells IT and security about a resignation or a planned termination, and that it happens the same working day.
- [ ] **P5 · Legal.** Make sure every employee has signed a confidentiality agreement and an acceptable-use policy, and has been told what activity on work systems is logged. In the US, put the whistleblower-immunity notice required by 18 U.S.C. § 1833(b) into the confidentiality agreement.
- [ ] **P6 · Legal.** Decide who can authorise a closer review of one person's activity, and write down that the review is routine for every departure.

## The day notice is given

- [ ] **N1 · HR.** Record the date and time of the notice and the last working day. Tell IT and security the same day.
- [ ] **N2 · Security.** Start the log review now. Look back at least 30 days before the notice, and 90 days if the logs reach that far. In public cases the copying came before the resignation: days before in one, six weeks before in another (cases 1 and 8).
  - **In Teramind.** Open Dashboards > Insider Threat Detection (Legacy: BI Reports), set the date range to the look-back period and filter by the employee. Its widgets are File Uploads, Outgoing Email Attachments, Outgoing IM Attachments, Printing, Outgoing Emails with Attachments, Outgoing Instant Messages with Attachments, High Volume Printing and Keystrokes with Sensitive Words. AI use is on the AI Usage Control dashboard. Compare the volume with the same person's earlier months. Two limits: on Teramind Cloud, screen recordings older than 32 days are archived and take about an hour to retrieve, and how long report data is kept depends on the deployment, so check it before relying on a 90-day look-back. [Dashboards](https://knowledge.teramind.co/en/articles/11868894-dashboards), [BI Reports](https://kb.teramind.co/en/articles/8807080-bi-reports)
- [ ] **N3 · IT.** Export the logs that will expire before the review ends. Git activity in GitHub Enterprise Cloud is kept for 7 days, and Microsoft Entra sign-in logs for 7 or 30 days depending on the plan (case 7).
- [ ] **N4 · IT.** Reduce the account to what the handover needs: remove administrator roles, bulk-export rights, and access to repositories and shares the person no longer works in. Do not cut everything, or the handover stops.
  - **In Teramind.** Add the person the same day to the notice-period policy from W1. In the rule editor each rule has an Employees step with `Assign to` and `Exclude from rule`, and a rule can inherit both from its parent policy. Assign the policy to a department or list that holds only people under notice, so the stricter rules reach them and stop when they are taken off it. A rule has no end date: `Time when rule is active` sets hours of the day, not a date range, so the notice period ends when someone removes the person from that list. Put that removal in the A5 ticket.
- [ ] **N5 · IT.** Check the mailbox for forwarding rules and delegated access, the file store for links shared outside the organisation, and the account for third-party apps with access to mail or files.
- [ ] **N6 · HR.** Remind the employee in writing of the confidentiality terms they signed. Ask where they keep work files, including personal devices and personal cloud storage, and agree how those copies are returned or deleted.
- [ ] **N7 · Legal.** If the employee is joining a competitor or a dispute is likely, place a hold on the mailbox, the files and the device, so nothing is deleted on a schedule.

## The notice period

- [ ] **W1 · Security.** Review the person's activity every week, or every day for roles with broad access. Look at files copied to removable media, uploads to personal cloud storage, mail sent to personal addresses, bulk downloads from file stores, the CRM and code repositories, printing, and files or text sent to AI tools and messaging apps. Compare each with the same person's volume before the notice.
  - **In Teramind.** Keep one behavior policy for people under notice under Configurations > Behavior Policies (Legacy: Behavior > Policies), with one rule per exit route. The settings for each rule are in [Teramind rule settings, as text](#teramind-rule-settings-as-text). The weekly review is then the list of alerts from that policy (Insights feed) plus the dashboards from N2.
- [ ] **W2 · Manager.** Run the handover: work files moved to shared locations, ownership of documents, dashboards and automations transferred, credentials for shared accounts handed over.
- [ ] **W3 · IT.** List the devices, security keys and access tokens to collect, and any work data on personal phones or laptops.
- [ ] **W4 · HR.** Schedule the exit interview and put information security on its agenda: what was returned, what continues to bind the employee after they leave.
- [ ] **W5 · Security.** If the review finds something, preserve the logs and the device as they are and bring in legal and HR before anyone speaks to the employee. Do not wipe or reissue anything.
  - **In Teramind.** From the alert in the Insights feed, use Export video to save the recording around it. Put the alerts into a case on the Cases page (tabs Mine, Open, Closed, All; cases are numbered CASE-1, CASE-2 and so on), so the review has one record and ends with an outcome: Confirmed violation, No violation or Inconclusive. A case takes no file attachments and its CSV export leaves out the timeline, so store the exported video and the report exports with the legal hold, outside Teramind. [Session player](https://kb.teramind.co/en/articles/8807779-session-player), [triage and cases](https://knowledge.teramind.co/en/articles/950001025-how-to-triage-alerts-and-manage-cases)

## The last working day

- [ ] **T1 · IT.** Disable sign-in in the identity provider and revoke active sessions and refresh tokens. Disabling alone is not enough: in Microsoft Entra ID, for example, an access token already issued lasts one hour by default, and an application that uses it keeps working until it expires.
- [ ] **T2 · IT.** Revoke what single sign-on does not cover: local accounts, services outside single sign-on, API keys, personal access tokens, SSH keys, VPN certificates and building access. Change the passwords of shared accounts the person used.
- [ ] **T3 · IT.** Collect the devices. Do not wipe or reissue them until security confirms the review is closed. If a dispute is likely, take a forensic image first (cases 5 and 8).
- [ ] **T4 · IT.** Remove work data and work accounts from the person's personal phone through device management, leaving personal data untouched.
- [ ] **T5 · IT.** Keep the mailbox and the files: transfer ownership or apply a hold. Deleting the user starts a countdown after which mail and files are gone. In Microsoft 365 a hold keeps the mailbox only if it is applied before the account is deleted.
- [ ] **T6 · HR.** Hold the exit interview. Get a signed statement that work data and equipment were returned or deleted, and hand over a copy of the obligations that continue.
- [ ] **T7 · HR.** Remove the person from external accounts held in the organisation's name: vendor portals, customer support spaces, shared inboxes, social media.

## The 30 days after

- [ ] **A1 · Security.** Run the final review up to and including the last day, and check for sign-in attempts after it. A successful sign-in after the last day is an incident (cases 6 and 9).
  - **In Teramind.** Run the dashboards from N2 again, up to the last day. If the laptop has not come back, its login sessions show whether anyone has signed in on it. The `Offline Recording` category covers time when the computer has no connection; it is not available on the Revealed Agent, and what arrives after a reconnect was not tested for this page. Sign-ins to cloud services from other devices are not visible to the agent. They are in the identity provider's log.
- [ ] **A2 · IT.** Go through the list from P3 and confirm the account is disabled in every system on it. Search each system for accounts registered to the person's private email address.
- [ ] **A3 · IT.** Rotate every shared secret the person knew: service passwords, API keys, Wi-Fi keys, door codes.
- [ ] **A4 · IT.** Confirm that mail and files were transferred or put on hold, and only then delete the account. After deletion the window is short: a deleted Microsoft 365 user can be restored for 30 days, a deleted Google Workspace user for 20 days.
- [ ] **A5 · Security.** Close the record: which logs were reviewed, for which dates, what was found, who signed off. Store it under the same retention rule as other personnel records.
- [ ] **A6 · IT.** Release the device for reuse after the sign-off in A5.

## When the organisation ends the employment

The list is the same and the order changes. T1 and T2 happen at the moment the person is told, in the same hour and before they return to a keyboard. N2 and N3 happen before the conversation. The handover in W2 is done by the manager from the accounts and files, without the person. In case 11 a contractor planted a destructive script on the day he was dismissed.

## Teramind rule settings, as text

Every rule below was read from the rule editor of the NextGen console (Configurations > Behavior Policies > a rule). The editor is a wizard: General Settings, Employees, one step per activity type you switch on, then Actions. Labels and values are written exactly as the console shows them, so they can be searched for and typed back. Notify recipients and employee scopes are left out: set your own.

### How a rule is built

```yaml
# Teramind NextGen behavior rule, fields as shown in the rule editor (console 26.49.1)
General Settings:
  Rule Name: text, required
  Rule Description: text
  Display in the Insights Feed: checkbox
  Parent Policy: one policy, required        # rules inherit Employees scope from it
  Rule Type: Activity | Content Sharing | Schedule
  Select the type of activities:             # at least one; each adds a wizard step
    [Webpages, Applications, OCR, Keystrokes, Files, Emails, Instant messaging,
     Browser Plugins, Printing, Networking, Registry, Camera usage, Windows Log Event]
  Rule violation severity: 0-100             # labels: No risk, Low, Moderate (50), High (75), Critical
  Time when rule is active: 12:00 AM - 11:59 PM by default, more periods allowed
Employees:
  Inherit targets from Parent Policy: switch    # on: Assign to / Exclude come from the policy and are locked
  Assign to: Everyone, or a selection
  Exclude from rule: a selection
Activity step (one per activity type):
  Condition N:                               # conditions are OR'ed; Move Up / Move Down
    <criterion>: one or more values          # values in one criterion are OR'ed
    Except: exceptions to the criterion
Actions (Basic tab):
  Notify: employees or typed email addresses
  Warn: message shown to the user, optional HTML template
  Lock out user
  Set User's Active Task
  Record video
  Redirect
  Command
  Block: message shown to the user
  # Warn, Lock out user, Set User's Active Task and Redirect cannot be combined with Block
Actions (Advanced tab): thresholds
```

A note in the editor for Webpages rules: "Web request type is supported in Chrome >79, Edge >79, Firefox >89, Opera >66".

### Rule 1. Files written to removable media

```yaml
Rule Name: Save a file to removable media
Rule Type: Activity
Activities: [Files]
Files:
  Condition 1:
    File operation: is one of Write
    Drive: All external drives
Actions:
  Notify: <security reviewer>
  Warn: "You've saved a file to external media."
  # For people under notice, Block is defensible here: nobody's handover needs a USB drive.
  # To disable USB storage outright instead of a rule: Monitoring profile > Advanced >
  # Restrictions (Windows agent only).
```

<figure>
  <img src="{{ '/assets/img/offboarding-rule-removable-media-files.png' | relative_url }}" alt="Teramind NextGen rule editor, rule Save a file to removable media, Files step. Condition 1 has the criteria File operation and Drive. File operation is one of Write. Except is empty. The Rule Summary shows File operation Write, Drive All external drives.">
  <figcaption>The Files step: two criteria in one condition, both must match.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/offboarding-rule-removable-media-actions.png' | relative_url }}" alt="Teramind NextGen rule editor, Actions step, Basic tab. Notify is on with the recipient Admin. Warn is on with the message You've saved a file to external media and Use HTML Template checked. Lock out user and Block are greyed out with the note Cannot be combined with Warn. Set User's Active Task, Record video and Command are off.">
  <figcaption>The Actions step. Warn and Block exclude each other.</figcaption>
</figure>

The Files step has more criteria under the condition's Add menu: `Upload File name`, `Upload URL`, `Program`, `Download File name`, `Download URL`, `Upload File size (bytes)`, `Download File size (bytes)`, `Upload via`, `RDP File Transfer`, `Source drive`, `Source network host`, `Network host`, `Source cloud provider`, `Cloud provider`, `Source file path`, `File path`. Which ones are enabled depends on the File operation: with `Write` selected only `Program` and `File path` can be added. Values offered for `File operation` include `Access`, `Write`, `Upload`, `Copy`, `Delete`, `Rename`, `Create folder`, `Rename folder`, `Delete folder`, `Access folder`.

Limits: the documented example blocks or allows all drives; no allow-list by device serial number was found in the documentation. A network storage device plugged into the laptop (case 2) is not an external drive in this sense; the `Network host` criterion exists for writes to network locations, and we have not tested it against a NAS.

### Rule 2. Uploads to personal cloud storage

```yaml
Rule Name: Upload to personal cloud storage
Rule Type: Activity          # Content Sharing if the rule should look inside the file (needs Teramind DLP)
Activities: [Files]
Files:
  Condition 1:
    File operation: Upload
    Upload URL: contains drive.google.com
               | contains dropbox.com
               | contains onedrive.live.com
               | contains icloud.com
               | contains box.com
               | contains wetransfer.com
    Except: <your corporate tenant URLs>
Actions:
  Notify: <security reviewer>
  Record video: on
```

The domain list is ours, not a template. For desktop sync clients (Dropbox, Google Drive, OneDrive) the Files step also offers `Cloud provider` and `Source cloud provider` criteria; we have not tested which providers they recognise, iCloud included. Put your own corporate tenant in Except, or every upload to your own SharePoint or Google Drive fires. With Rule Type Content Sharing the same Files step gains a Content step (for example a classified data type such as SSN with a match count), and the agent has at most one second to scan a file for content.

### Rule 3. Outgoing email with attachments

```yaml
Rule Name: Outgoing email contains a resume     # sample rule on the demo instance
Rule Type: Activity
Activities: [Emails]
Emails:
  Condition 1:
    Has attachments: Yes
    Attachment name: contains resume | contains cv
    Mail Direction: outgoing
Actions:
  Notify: <reviewer>
```

<figure>
  <img src="{{ '/assets/img/offboarding-rule-email-resume.png' | relative_url }}" alt="Teramind NextGen rule editor, rule Outgoing email contains a resume, Emails step. Condition 1 has the criteria Has attachments, Attachment name and Mail Direction. Has attachments is Yes. The Rule Summary shows Has attachments, Attachment name contains resume or contains cv, Mail Direction is outgoing.">
  <figcaption>The Emails step. The same step, with a recipient criterion instead of the attachment name, covers mail to personal addresses.</figcaption>
</figure>

For mail to personal addresses, keep `Has attachments` and `Mail Direction: outgoing` and add `Mail To` from the condition's Add menu:

```yaml
Emails:
  Condition 1:
    Has attachments: Yes
    Mail Direction: outgoing
    Mail To: contains gmail.com | contains outlook.com | contains hotmail.com
             | contains yahoo.com | contains icloud.com | contains proton.me
```

The other criteria in the Emails Add menu are `Mail From`, `Mail CC`, `Mail Subject`, `Mail Body`, `Mail Client`, `Mail size` and `Any`. Forwarding rules set inside the mailbox are not visible to the agent; they are in the mail audit log (N5). The Emails monitoring category must be on, and its Outgoing setting is separate (P2).

### Rule 4. Large print jobs

```yaml
Rule Name: Large print job
Rule Type: Activity
Activities: [Printing]
Printing:
  Condition 1:
    Number of pages: ">= 60"
Actions:
  Notify: <reviewer>
```

Other Printing criteria in the Add menu: `Printer name`, `Document name`, `Any`. 60 pages is the demo sample's threshold. For a notice period, set it from the person's own printing before the notice.

### Rule 5. File uploads to AI chats

```yaml
Rule Name: Block File Upload to AI Chat       # sample rule, policy AI Usage
Rule Type: Activity
Activities: [Files]
Rule violation severity: 75                   # High
Files:
  Condition 1:
    File operation: is one of Upload
    Upload URL: contains any of 58 values:
      chatgpt, claude, copilot, grok, gemini, perplexity, deepseek, mistral.ai, bolt.new,
      canva.com, civitai.com, coderabbit.ai, cohere.com, d-id.com, deepl.com, descript.com,
      devin.ai, dify.ai, elevenlabs.io, fal.ai, figma.com, fireflies.ai, gamma.app,
      github.com, harvey.ai, heygen.com, huggingface.co, humata.ai, ideogram.ai, invideo.io,
      jasper.ai, julius.ai, klingai.com, krea.ai, leonardo.ai, lovable.dev, lumalabs.ai,
      meta.ai, midjourney.com, notebooklm.google.com, otter.ai, pika.art, poe.com,
      replicate.com, replit.com, runwayml.com, sharly.ai, sora.com, synthesia.io,
      together.ai, tome.app, v0.dev, veed.io, writesonic.com, you.com, chatpdf.com,
      docsgpt.co, unriddle.ai
Actions:
  Block: "You are not allowed to upload sensitive files to AI Products"
```

<figure>
  <img src="{{ '/assets/img/offboarding-rule-ai-upload.png' | relative_url }}" alt="Teramind NextGen rule editor, rule Block File Upload to AI Chat, Files step. Condition 1 has File operation is one of Upload and Upload URL. The Rule Summary lists Upload URL contains chatgpt, claude, copilot, grok, gemini, perplexity, deepseek, mistral.ai and about fifty more AI service domains, including github.com and figma.com.">
  <figcaption>The sample AI upload rule. Note github.com and figma.com in the list.</figcaption>
</figure>

The sample list includes `github.com`, `figma.com` and `canva.com`, so as shipped it also blocks uploads to those sites. For a notice-period policy on developers and designers, use the list without them:

```yaml
    Upload URL: contains chatgpt | contains claude | contains copilot | contains gemini
                | contains perplexity | contains deepseek | contains grok | contains mistral.ai
                | contains poe.com | contains you.com | contains meta.ai | contains notebooklm.google.com
                | contains huggingface.co | contains chatpdf.com
    # removed from the shipped sample: github.com, figma.com, canva.com (normal work tools)
``` For text pasted into AI chats rather than files, use a Content Sharing rule on Clipboard with a Webpage Url condition; content rules need Teramind DLP. On Mac, Content Sharing rules on AI Usage cover only Claude Web and Copilot Web, and this upload rule does not work because `Upload URL` is not supported there; see [coverage](#windows-macos-and-linux-coverage).

### Rule 6. git commands typed in a console

```yaml
Rule Name: T1567.001 Exfiltration Over Web Service: Exfiltration to Code Repository  # sample, policy TA0010 Exfiltration
Rule Type: Activity
Activities: [Applications]
Applications:
  Condition 1:
    Application Name: contains git.exe
    Command line arguments: contains git add | contains git commit -m | contains git pull
    # the knowledge base calls this criterion "Application Args" or "Command Line Arguments"
    Launched from CLI: Yes                    # shown as a tag with no value in the console
Actions:
  Warn: "MITRE T1567.001"
# Not in the sample, and not tested by us: add
#   Command line arguments: contains git push | contains git remote add
```

<figure>
  <img src="{{ '/assets/img/offboarding-rule-git-commands.png' | relative_url }}" alt="Teramind NextGen rule editor, rule T1567.001 Exfiltration Over Web Service: Exfiltration to Code Repository, Applications step. Condition 1 has the criteria Application Name, Command line arguments and Launched from CLI. Application Name contains git.exe. The Rule Summary shows Command line arguments contains git add or contains git commit -m or contains git pull, and Launched from CLI.">
  <figcaption>The Applications step matches the process name and its command line.</figcaption>
</figure>

Limits: the rule sees the command line, not who owns the remote, so `git push origin` to a company remote and to a personal one look the same unless the URL is on the command line. The rule works on Windows only: on macOS `Launched from CLI` and `Command line arguments` are not supported, and on Linux `Command line arguments` is not. git run inside an IDE without a console does not meet `Launched from CLI`. The code host's audit log stays the record of what was cloned (`git.clone`, `git.fetch`, `repo.download_zip`).

### Rule 7. Files copied out of a remote desktop session

```yaml
Rule Name: Prevent RDP file transfers         # sample, policy Insider Risk
Rule Type: Activity
Activities: [Files]
Files:
  Condition 1:
    File operation: is one of Copy
    RDP File Transfer: Yes                    # shown as a tag with no value in the console
Actions:
  Block: "Activity blocked."
```

<figure>
  <img src="{{ '/assets/img/offboarding-rule-rdp-copy.png' | relative_url }}" alt="Teramind NextGen rule editor, rule Prevent RDP file transfers, Files step. Condition 1 has the criteria File operation and RDP File Transfer. File operation is one of Copy. The Rule Summary shows File operation Copy and RDP File Transfer.">
  <figcaption>The RDP rule: one extra criterion on the same Files step.</figcaption>
</figure>

Windows only. To stop the copy at the session level instead, the monitoring profile's Advanced settings have RDP Options that disable the printer, local drive and clipboard sharing (Windows agent only). Blocking the clipboard inside an RDP session through a rule has to be switched on by Teramind support, according to the [Rules Guide](https://kb.teramind.co/en/articles/8791032-rules-guide).

### Which action to choose

- Start every rule with Notify and Record video, not Block. A person working their notice still has a handover to do, and a rule that blocks too widely stops it.
- Use Block for a route nobody in the role needs, such as removable media.
- On the Advanced tab of the Actions step set a threshold, so that one file does not raise an alert and fifty in an hour do.
- Notify sends email to up to 15 addresses. The Starter plan has only Warn, Block, Notify and Redirect, so Record video needs a higher plan. [Rule actions](https://knowledge.teramind.co/en/articles/11975039-defining-rule-actions), [plan comparison](https://kb.teramind.co/en/articles/8790885-what-is-the-difference-between-teramind-starter-teramind-uam-teramind-dlp-and-teramind-enterprise)

Not covered by a rule on this page: bulk downloads from a file store, a CRM or a code host. A download through the browser on a monitored computer appears in the file upload and download data. Which report or repository it was is in that system's own log, below.

## Source code: the GitHub side

An endpoint rule can see `git push` typed in a console on Windows (rule 6) and nothing more. The control that actually stops a push to a personal account sits on the network and on GitHub, and only for enterprises that use Enterprise Managed Users. From GitHub's page [Restricting access to GitHub.com using a corporate proxy](https://docs.github.com/en/enterprise-cloud@latest/admin/configuring-settings/hardening-security-for-your-enterprise/restricting-access-to-githubcom-using-a-corporate-proxy):

```yaml
Requires: GitHub Enterprise Cloud with Enterprise Managed Users (usernames end in your enterprise shortcode)
Enable: Enterprise > Settings > Authentication security > Enterprise access restrictions >
        "Enable enterprise access restrictions"            # off by default, enterprise owner only
Proxy: break-and-inspect proxy or firewall that can inject arbitrary headers
Header: "sec-GitHub-allowed-enterprise: ENTERPRISE-ID"   # ID shown on the same settings page; up to 20 IDs, comma-separated
Inject into: [github.com/*, api.github.com/*, "*.githubcopilot.com"]
Block entirely (the header cannot apply): [SSH on port 22 to github.com, ssh.github.com (SSH over HTTPS), github.dev (Codespaces)]
Effect: web, Git and API requests with any account outside the enterprise get HTTP 403
Audit log: business.proxy_security_header_unsatisfied   # no actor field; actor_ip if IP display is enabled
```

What this does not cover follows from how it works: the header is added only to traffic that passes through your proxy, so a laptop off the corporate network or VPN and a personal device are not restricted, and the feature exists only for Enterprise Managed Users.

Managed user accounts themselves "can contribute only to private and internal repositories within their enterprise and their own private repositories" ([abilities and restrictions of managed user accounts](https://docs.github.com/en/enterprise-cloud@latest/admin/identity-and-access-management/understanding-iam-for-enterprises/abilities-and-restrictions-of-managed-user-accounts)), so the risk left is a second, personal account used from the same machine, which is what the proxy header stops. On a laptop that leaves the network, the only controls are the endpoint rule above (Windows) and a requirement that the device routes traffic through the proxy at all times.

### Detecting a push on the laptop, with any tool

The laptop is the only place a push to a personal account can be seen. What to log and alert on, whatever endpoint tool you run (MITRE's [DET0318, Detection Strategy for Exfiltration to Code Repository](https://attack.mitre.org/detectionstrategies/DET0318) describes the same approach per operating system):

```yaml
Windows:
  Source: Sysmon Event ID 1 (process creation, CommandLine field)
          or Security event 4688 with "Include command line in process creation events" enabled
  Match:  Image ends with \git.exe AND CommandLine contains "push" or "remote add"
Linux:
  Source: auditd execve records for the git binary
  Rule:   -a always,exit -F arch=b64 -S execve -F exe=/usr/bin/git -k git_exec
macOS:
  Source: your EDR's process events (Endpoint Security framework); the Teramind macOS agent does not
          support the command-line criteria
Alert when:
  - the command line or the repository's configured remote points to github.com/<anything except your org>
  - or a new remote is added (git remote add) during the notice period
GitHub side, same person:
  - public_key.create            # a new SSH key on the account
  - git.clone, git.fetch, repo.download_zip spikes after notice
```

Neither the laptop rule nor the audit log tells you who owns the remote unless the URL is on the command line or in `.git/config`. Treat an alert as the start of the N2 review, not as proof.

Repository settings close the routes that stay inside GitHub: turn off forking of private repositories, repository visibility changes and repository transfers for members ([best practices for preventing data leaks](https://docs.github.com/en/code-security/tutorials/secure-your-organization/best-practices-for-preventing-data-leaks-in-your-organization)), and add an IP allow list so the enterprise is reachable only from your network.

Two facts to state plainly, because people assume otherwise:

- A push to a personal repository never appears in your enterprise's audit log. Your log shows what was read from your repositories: `git.clone`, `git.fetch`, `repo.download_zip`. Git events are kept for 7 days and only through the REST API, an export or audit log streaming, so stream them before you need them.
- Repository policies (who may fork private repositories, change visibility or transfer a repository) close the routes that stay inside GitHub. They are set under the enterprise's repository management policies and do not touch a push from a laptop to another account.

## If you run Microsoft Purview instead

Many organisations of this size already own Microsoft Purview through Microsoft 365. The checklist is the same; the endpoint controls map like this. Activity names are from Microsoft's [Learn about Endpoint DLP](https://learn.microsoft.com/en-us/purview/endpoint-dlp-learn-about) page (updated 2026-12-08); every one of them is "auditable and restrictable" (audit, warn or block) for files that match a DLP policy.

| Exit route | Purview Endpoint DLP activity | Windows | macOS |
|---|---|---|---|
| USB or external drive | `Copy to USB removable device` | Yes | Yes |
| Network storage | `Copy to a network share` | Yes | Yes |
| Personal cloud or AI site in the browser | `Upload to a restricted cloud service domain or access from an unallowed browser` | Yes | Yes |
| Text pasted into a website or AI chat | `Paste to supported browsers` | Yes | Preview |
| Clipboard | `Copy to clipboard` | Yes | Yes |
| Printing | `Print` | Yes | Yes |
| Bluetooth | `Copy or move using unallowed Bluetooth app` | Yes | Yes |
| Remote desktop | `Copy or move using RDP` | Yes | Not supported |

Settings that matter for this checklist, from Microsoft's [Configure endpoint DLP settings](https://learn.microsoft.com/en-us/purview/dlp-configure-endpoint-settings) page:

- **Removable USB device groups**: allow approved drives by vendor and product ID while the global action blocks the rest. Up to 20 groups of up to 50 devices each, on Windows 10 and 11 builds with the listed updates.
- **Sensitive service domain groups**: a preconfigured group, Generative AI websites, takes Audit, Block with override or Block for upload and paste. Your own groups take up to 100 sites each, up to 150 groups.
- **Browsers**: upload and paste controls work in Microsoft Edge natively, and in Chrome and Firefox only with the Microsoft Purview extension. Add other browsers to the unallowed browsers list.

The difference that matters for this checklist: Purview Endpoint DLP decides on the content of a file (a sensitive information type or a label), while the Teramind rules above fire on the activity itself (any file written to USB, any upload to a domain) for the people in the notice-period policy. Purview's Insider Risk Management has a policy template, [Data theft by departing users](https://learn.microsoft.com/en-us/purview/insider-risk-management-policy-templates), that starts from a resignation date supplied by an HR connector. Neither tool sees git subcommands in a console, and neither sees a download made from a personal device; for those the logs below are the record.

## Choosing the control for each route

Three kinds of control appear on this page, and most organisations need more than one:

| Kind | Decides on | Good at | Blind to |
|---|---|---|---|
| Endpoint activity rules scoped to people under notice (Teramind rules above) | The action itself: any file to USB, any upload to a domain, a print job, a command line | A strict, temporary watch on a few people without changing policy for everyone; screen recording as evidence | Macs for uploads by URL, git and RDP; devices without the agent |
| Content-based endpoint DLP (Purview above) | What the file or text contains: a sensitive information type or a label | Blocking regulated data for everyone, all the time | Files and text that match no classifier, such as most source code; devices not onboarded |
| Network and service controls (GitHub proxy header, tenant restrictions, audit logs) | Which account or tenant the request goes to | Personal accounts on the same domain as the corporate one | Traffic off the corporate network; personal devices |

For a departing employee the deciding question is what you want to happen during the notice period. To watch one person closely and keep evidence, use activity rules scoped to a notice-period group. To stop regulated data leaving for everyone, use content-based DLP. To stop a personal GitHub or AI account on the corporate network, use the service's tenant controls. The logs below are the record for all three.

## Which logs to review, and how long they are kept

Review the period from at least 30 days before the notice to the last day, and from 90 days before it where the logs allow. The retention column shows why step N3 exists. Retention figures were read from each vendor's documentation on 2026-12-03.

| System | What to look for | Where it is recorded | Kept by default | Source |
|---|---|---|---|---|
| Microsoft 365: SharePoint and OneDrive | Files downloaded or synced to a computer, links created for people outside the organisation | Purview audit log, operations `FileDownloaded`, `FileSyncDownloadedFull`, `AnonymousLinkCreated`, `SharingInvitationCreated` | 180 days. One year for users with E5-class licences | [Audit log activities](https://learn.microsoft.com/en-us/purview/audit-log-activities), [retention](https://learn.microsoft.com/en-us/purview/audit-log-retention-policies) |
| Microsoft 365: Exchange | Inbox rules and mailbox forwarding to an outside address; a mailbox synced in bulk | Purview audit log, operations `New-InboxRule`, `Set-InboxRule`, `UpdateInboxRules`; for forwarding, filter on `Set-Mailbox` and look for the `ForwardingSmtpAddress` parameter. Mail read or synced: `MailItemsAccessed` | 180 days. One year for users with E5-class licences | [Audit log activities](https://learn.microsoft.com/en-us/purview/audit-log-activities), [forwarding](https://learn.microsoft.com/en-us/purview/audit-troubleshooting-scenarios) |
| Microsoft Entra ID | Sign-ins from new devices or places, any sign-in after the last day, apps the person granted access to their mail or files | Sign-in logs; audit log activity `Consent to application` | 7 days on the Free plan, 30 days on P1 and P2 | [Data retention](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/reference-reports-data-retention) |
| Google Workspace: Drive | Files downloaded, copied or printed, and files shared outside the organisation | Drive log events: `download`, `copy`, `print`, `change_user_access`, `change_document_visibility` | 6 months | [Drive events](https://developers.google.com/workspace/admin/reports/v1/appendix/activity/drive), [retention](https://knowledge.workspace.google.com/admin/reports/data-retention-and-lag-times) |
| Google Workspace: account | Sign-ins, and third-party apps given access to mail or files | User log events and OAuth token log events | 6 months | [Retention](https://knowledge.workspace.google.com/admin/reports/data-retention-and-lag-times) |
| Okta | Sign-ins and the applications the person opened | System Log | 90 days | [Exporting Okta log data](https://support.okta.com/help/s/article/Exporting-Okta-Log-Data) |
| GitHub Enterprise Cloud | Repositories cloned, fetched or downloaded as an archive | Audit log events `git.clone`, `git.fetch`, `repo.download_zip` | 180 days, but Git events are kept for 7 days and do not appear in the web interface: use the REST API, an export or audit log streaming | [About the audit log](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/about-the-audit-log-for-your-enterprise), [events](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/audit-log-events-for-your-enterprise) |
| Slack, Enterprise plan only | Files downloaded or viewed, and public links created for files | Audit Logs API actions `file_downloaded`, `file_public_link_created`, `file_shared` | Not checked for this page | [Audit Logs API](https://docs.slack.dev/admins/audit-logs-api/), [actions](https://docs.slack.dev/reference/audit-logs-api/methods-actions-reference/) |
| Salesforce | Reports exported, and sign-ins | Event log files, event type Report Export. It does not capture every export format, so read the Report event type as well. Sign-ins are in Login History | Event log files: one year with Shield or the Event Monitoring add-on per the event log files guide (other Salesforce pages give 30 days, so confirm on your org), one day in Developer Edition and trial orgs. Login History: 6 months | [Report Export](https://developer.salesforce.com/docs/platform/object-reference/references/eventlogfile-supported-event-types/object-eventlogfile-reportexport.html), [event log files](https://developer.salesforce.com/docs/platform/api-rest/guide/using-resources-event-log-files.html), [Login History](https://help.salesforce.com/s/articleView?id=xcloud.users_login_history.htm&type=5) |
| AWS | Access keys created, permissions changed, objects read from S3 buckets | CloudTrail. Event history shows management events only. Reads of S3 objects are data events and are not logged unless a trail or event data store is set up for them | 90 days of management events per Region | [Event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html), [data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html) |
| Windows computers | A new USB or other external device connected, files written to removable storage | Security log, event 6416 (subcategory Audit PNP Activity) and event 4663 (subcategory Audit Removable Storage) | Audit Removable Storage is not enabled by default. How long events last depends on the size of the local log and on whether logs are forwarded | [Event 6416](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-6416), [Audit Removable Storage](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/audit-removable-storage), [defaults](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/audit-policy-recommendations) |

The table covers common systems and is not complete. For anything else that holds the data listed in P1, ask the same three questions: is the download or export logged, is that logging switched on, and for how many days is it kept.

## The cases behind the items

Every case rests on a court document, a regulator's order, a prosecutor's release or the organisation's own filing. Cases marked **Alleged** are one side's account in a civil complaint.

| # | Organisation | What happened | Items | Rule on this page | Source |
|---|---|---|---|---|---|
| 1 | xAI, 2025 | **Alleged.** An engineer copied confidential files to personal storage days before resigning, then compressed and renamed files and deleted logs. A routine review of security-software logs found it 17 days later. | N2, W1 | 2 | [Complaint, X.AI v. Li](https://storage.courtlistener.com/recap/gov.uscourts.cand.455409/gov.uscourts.cand.455409.1.0.pdf) |
| 2 | Intel, 2025 | **Alleged.** An employee under notice of termination tried to copy files to an external drive and was blocked by data loss prevention controls. Five days later he plugged a network storage device into the work laptop and took nearly 18,000 files. | N4, W1 | 1 (the drive); the network device was not tested | [Complaint, Intel v. Luo](https://storage.courtlistener.com/recap/gov.uscourts.wawd.354479/gov.uscourts.wawd.354479.1.0.pdf) |
| 3 | Pfizer, 2021 | **Alleged**; dismissed by joint stipulation in 2022. An employee about to leave uploaded over 12,000 files from the work laptop to a personal Google Drive. The security team saw it within 3 to 6 days; cloud-upload monitoring had been introduced that month. | P2, W1 | 2 | [Complaint, Pfizer v. Li](https://storage.courtlistener.com/recap/gov.uscourts.casd.721699/gov.uscourts.casd.721699.1.0.pdf) |
| 4 | Intel, 2020 | **Alleged.** On his last day an employee copied about 3,900 documents to two personal USB drives. Intel learned of it later, from how he negotiated with Intel on behalf of his new employer. | W1, A1 | 1 | [Complaint, Intel v. Gupta](https://storage.courtlistener.com/recap/gov.uscourts.ord.158573/gov.uscourts.ord.158573.1.0.pdf) |
| 5 | Tesla, 2018 | Settled in 2021; the employee admitted the upload and stated he did not pass the code on. Source code was synced from the work computer to a personal iCloud account. A forensic investigation found it about two months after he left. | T3, A1 | 2 for browser uploads; iCloud sync not confirmed | [Complaint](https://storage.courtlistener.com/recap/gov.uscourts.cand.339740/gov.uscourts.cand.339740.1.0.pdf), [stipulation](https://storage.courtlistener.com/recap/gov.uscourts.cand.339740/gov.uscourts.cand.339740.127.0.pdf) |
| 6 | Block, Cash App Investing, 2021 | Company filing. A former employee downloaded reports with customer names and brokerage account numbers after the employment had ended. About 8.2 million customers were contacted. | T1, T2, A1 | None: not a monitored computer | [Form 8-K](https://www.sec.gov/Archives/edgar/data/1512673/000119312522095215/d343042d8k.htm) |
| 7 | Apple, 2016 to 2018 | Indicted; no conviction in the source. Source code and design documents were taken. A review of network access logs after the employee left brought it to light. | N3, A1 | N2 dashboards for the work computer | [DOJ release](https://www.justice.gov/usao-ndca/pr/former-apple-employee-charged-theft-trade-secrets) |
| 8 | Waymo, statement of 2017 | Company statement; the employee later pleaded guilty to one count and was pardoned in 2021. Six weeks before resigning he downloaded over 14,000 design files to a company laptop, copied them to an external drive and wiped the laptop. | N2, T3 | 1 | [Company statement](https://waymo.com/blog/2017/02/a-note-on-our-lawsuit-against-otto-and/) |
| 9 | A ticketing company, not named in the source, 2013 to 2015 | A former senior employee kept usernames and passwords from the old job and used them at a competitor to log in. The competitor, Ticketmaster, paid a $10 million criminal penalty in 2020. | P3, T2, A1, A3 | None: credentials, not a computer | [DOJ release](https://www.justice.gov/usao-edny/pr/ticketmaster-pays-10-million-criminal-fine-intrusions-competitor-s-computer-systems-0) |
| 10 | Memorial Healthcare System, 2011 to 2012 | Regulator settlement of $5.5 million. A former employee's login was never switched off and was used daily for 12 months to reach the health information of 80,000 people. | P3, A2 | None: an account left on | [HHS release](https://www.hhs.gov/guidance/document/55-million-hipaa-settlement-shines-light-importance-audit-controls) |
| 11 | Fannie Mae, 2008 | Convicted. On the day he was dismissed, a contractor planted a script set to destroy the data on almost 5,000 servers. A senior engineer found it five days later, before it ran. | Termination by the organisation | None | [US Attorney release](https://www.fbi.gov/baltimore/press-releases/2010/ba121710.htm) |

These cases are the ones with an open primary source, which favours prosecuted cases and US courts. They show what can go wrong at each step, not how often it does. The "Rule on this page" column matches the exit route to a rule; it is not a claim that Teramind would have stopped the case. None of these organisations is known to have used it.

## Sources for the standards cited

- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final), control PS-4, Personnel Termination: disable system access within a defined period, revoke authenticators and credentials, hold an exit interview that covers information security, retrieve security-related property, and keep access to the information and systems the person controlled. Items T1, T2, T3, T5 and T6 follow it.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/cis-controls-navigator), Safeguard 6.2, Establish an Access Revoking Process, and Safeguard 5.3, Disable Dormant Accounts, after 45 days of inactivity.
- [Common Sense Guide to Mitigating Insider Threats, Seventh Edition](https://www.sei.cmu.edu/library/common-sense-guide-to-mitigating-insider-threats-seventh-edition/), CERT National Insider Threat Center, 2022, Best Practice 20: review at least 30 days of activity before and after termination, and 90 days if the data is available.
- [A Pattern for Increased Monitoring for Intellectual Property Theft by Departing Insiders](https://www.sei.cmu.edu/library/a-pattern-for-increased-monitoring-for-intellectual-property-theft-by-departing-insiders/), CMU/SEI-2012-TR-008: in 48 cases, well over half of the insiders who stole intellectual property took at least some of it within 30 days of their termination.
- [18 U.S.C. § 1833(b)](https://www.law.cornell.edu/uscode/text/18/1833): the whistleblower-immunity notice. Without it the employer cannot be awarded exemplary damages or attorney fees against that employee.
- [Article 29 Working Party, Opinion 2/2017 on data processing at work](https://ec.europa.eu/newsroom/article29/items/610169), and the UK ICO guidance [Data protection and monitoring workers](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/employment/monitoring-workers/data-protection-and-monitoring-workers/).
- Microsoft: [revoking user access](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access), [deleting a user](https://learn.microsoft.com/en-us/microsoft-365/admin/add-users/delete-a-user), [inactive mailboxes](https://learn.microsoft.com/en-us/purview/inactive-mailboxes-in-office-365). Google: [restoring a deleted user](https://knowledge.workspace.google.com/admin/users/restore-a-recently-deleted-user), [deleting a user and transferring data](https://knowledge.workspace.google.com/admin/users/delete-or-remove-a-user-from-your-organization).
- Teramind knowledge base. Legacy: [Rules Guide](https://kb.teramind.co/en/articles/8791032-rules-guide), [Monitoring settings](https://kb.teramind.co/en/articles/8816181-monitoring-settings), [BI Reports](https://kb.teramind.co/en/articles/8807080-bi-reports), [Session player](https://kb.teramind.co/en/articles/8807779-session-player), [agent types](https://kb.teramind.co/en/articles/8790994-what-are-the-differences-between-the-revealed-stealth-and-standard-agents), [plan comparison](https://kb.teramind.co/en/articles/8790885-what-is-the-difference-between-teramind-starter-teramind-uam-teramind-dlp-and-teramind-enterprise). NextGen: [migration guide](https://knowledge.teramind.co/en/articles/13914256-teramind-nextgen-migration-guide), [Dashboards](https://knowledge.teramind.co/en/articles/11868894-dashboards), [activity rules](https://knowledge.teramind.co/en/articles/11974884-activity-rules-what-activities-can-you-detect), [content sharing rules](https://knowledge.teramind.co/en/articles/11974984-content-sharing-rules-what-contents-trigger-the-rules), [rule actions](https://knowledge.teramind.co/en/articles/11975039-defining-rule-actions), [triage and cases](https://knowledge.teramind.co/en/articles/950001025-how-to-triage-alerts-and-manage-cases), [features by operating system](https://knowledge.teramind.co/en/articles/15262363-what-features-are-supported-in-windows-mac-and-linux).

Corrections are welcome: open an issue on [the repository](https://github.com/groundtruth-blog/ground-truth-blog/issues) with a link to the source.
