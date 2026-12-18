---
title: "Budget Master - Project Plan"
---

| | |
| --- | --- |
| **System Name** | Budget Master: Design and Development of a Student Expense and Budget Management Application |
| **Prepared by** | Shen Xinyan (S1), 662115561 |
| **Project Advisor** | Asst. Prof. Pattama Longani (AD) |
| **Date** | 18-12-2026 |
| **Document Version** | 0.1.4 (draft for review) |

| Version | Date | Change | Status |
| --- | --- | --- | --- |
| 0.1.0 | 17-12-2026 | Initial Project Plan draft based on the Budget Master Proposal. | Draft |
| 0.1.1 | 18-12-2026 | Checked milestone dates and durations; clarified proposal differences, feature mapping and review status. | Draft |
| 0.1.2 | 18-12-2026 | Improved Word document layout and table formatting; no scope or schedule change. | Draft |
| 0.1.3 | 18-12-2026 | Restored the five-feature scope; included the monthly overview under budget feedback. | Draft |
| 0.1.4 | 18-12-2026 | Recorded the weekly advisor meeting time. | Draft |

# 1. Introduction

## 1.1 Purpose

This Project Plan defines the work products, responsibilities, development sequence, quality checks, configuration practices and schedule for delivering Budget Master. It provides a baseline for progress reviews with the project advisor through the final project presentation on 26-02-2027.

## 1.2 Project Overview

Budget Master is an English-language Android application for university students who want to record daily expenses and monitor a monthly allowance in Thai baht (THB). A student can create an account, set a current-month budget, confirm expenses and inspect the resulting spending total, remaining balance and saved records. The application also generates on-demand AI explanations and practical suggestions from the student's monthly spending aggregates. The Android client communicates with a TypeScript/Express API backed by MySQL; numerical totals are calculated by the backend rather than by the AI service.

## 1.3 Project Scope

The planned release contains five user-facing features, based on the Budget Master Proposal. The monthly overview is part of budget feedback rather than a separate feature. The feature identifiers follow the Proposal; its short feature list skips F4.

1. **Feature F1 - Account access:** Register with email and password, sign in and sign out. The server restricts each student's budgets, expenses and reports to that account.
2. **Feature F2 - Monthly budget and feedback:** Set or revise one positive THB budget for the current Asia/Bangkok calendar month. View backend-calculated spending totals, the budget and remaining amount, including overspending. When no budget exists, spending remains visible and the balance is shown as unavailable. Backdated expenses affect their accounting month, not the current month's total.
3. **Feature F3 - Expense recording:** Enter an amount, one of the six fixed categories, a payment label, date and optional note; validate, review, revise or discard pending input. Confirm a save before updating totals, distinguish failure from an unconfirmed result and reuse the submission ID when retrying so that one expense is not saved twice.
4. **Feature F5 - AI monthly insights:** Select the current month or a month with saved expenses and generate a single-month report after confirming the summary-data usage notice. Display backend figures separately from AI explanations and 2-3 suggestions. Show generation time and data cutoff; retain one latest valid report per user and month, permit manual updates and flag reports made outdated by changed expenses or budgets. If no expenses exist, prompt the student to record some before generation. Failure must preserve the latest valid report and leave expense recording available.
5. **Feature F6 - Expense history:** View the five most recent saved expenses and a read-only history with 20-record paging.

The initial release targets Android, an English interface, THB and Asia/Bangkok dates. Saved-expense editing or deletion, income tracking, bank synchronization, multiple currencies, offline saving, iOS delivery and public app-store release are outside this plan. AI model training, previous-month comparisons, investment advice and automatic budget changes are also excluded. The external AI provider will be chosen during implementation; the API key will remain on the server and only necessary monthly aggregates will be sent to that provider.

# 2. Project Deliverables (Work Products)

| No. | Deliverable | Planned due date | Evidence or contents |
| --- | --- | --- | --- |
| 1 | Project Proposal | 08-12-2026 | Budget Master scope, architecture and milestones; the existing proposal, dated 07-12-2026, is the input document. |
| 2 | Project Management Plan | 18-12-2026 | This plan, including responsibilities, quality approach and revised schedule. |
| 3 | Software Requirements Specification (SRS) | 30-12-2026 | Updated, testable requirements for the five planned features and Android scope. |
| 4 | Software Design Document (SDD) | 15-01-2027 | Architecture, data model, API, screen flows, AI report design and security decisions. |
| 5 | Software Test Plan and Test Record | 05-02-2027 | Test cases, expected and actual results, defects and retest evidence. |
| 6 | Traceability Record | 26-02-2027 | Links from requirements to design, implementation and test evidence. |
| 7 | Final Software Product | 26-02-2027 | Source code, runnable Android build, Express API, MySQL schema/setup scripts, synthetic sample data, configuration and run instructions, user guide and presentation materials. |

The advisor reviews each submitted phase deliverable. A deliverable is accepted only after the advisor confirms it. The dates in this plan are targets; the existing proposal and this draft do not establish that any advisor acceptance has occurred.

# 3. Management Procedures

## 3.1 Project Team and Roles

| Code | Person | Responsibility |
| --- | --- | --- |
| S1 | Shen Xinyan | Requirements analysis; UI and interaction design; Android client, API and database implementation; AI integration; testing; configuration management; documentation and delivery. S1 records any reused group assets and distinguishes those assets from individual changes and test evidence. |
| AD | Asst. Prof. Pattama Longani | Reviews the plan and phase deliverables, provides feedback, assesses progress and accepts each baseline before the following phase proceeds. |

This is an individual development project; no S2 work is assigned.

## 3.2 Monitoring and Controlling

S1 and AD hold a weekly project meeting every Tuesday from 11:15 to 12:00. They also review deliverables at each phase boundary. Before a review, S1 will provide the current work product, completed and pending tasks, known defects and proposed changes. S1 will track tasks and defects in the project repository and record advisor feedback and decisions. Scope or schedule changes will be documented in the relevant work product and reflected in the traceability record and milestone table.

The project follows the **Waterfall model** required by the course guide: requirements, design, implementation, testing and delivery. S1 will seek AD acceptance of the SRS before baselining the SDD, of the SDD before baselining implementation, and of the test evidence before final delivery. A phase may contain internal checks, but its formal successor begins after the preceding phase's reviewed work product is accepted. If review requires rework, S1 will revise the work product and record the resulting schedule change.

# 4. Quality Standards

The project uses ISO/IEC 29110 guidance for Very Small Entities. The Project Management process covers planning (this plan), plan execution (tracked tasks and progress), assessment and control (advisor reviews, defects and change decisions), and closure (final acceptance). The Software Implementation process covers initiation, requirements (SRS), design (SDD), construction (source code), integration and testing (test plan and actual records), and delivery (runnable product and guides).

Quality will be checked with requirement-to-test traceability and recorded expected versus actual results. Service and API tests will cover input validation, exact monetary amounts, Bangkok month boundaries, account isolation, save failures and duplicate retries. Device tests will cover registration, budget setup, expense review and confirmation, monthly feedback, history, AI report generation and updating, and recovery from AI errors. For AI reports, automated checks will compare displayed numbers with the stored statistics snapshot; manual review will assess whether explanations and suggestions are supported by the recorded data. Five target users will attempt each selected task, including AI generation and updating; at least four should complete each task without verbal guidance, otherwise S1 will revise the interaction and retest. Defects affecting ownership, saved records or monetary totals must be resolved before delivery.

# 5. Software Configuration Management

## 5.1 Naming Conventions

Deliverable files use `[ProjectName]-[DeliverableName]_ver-[x.y.z].[Extension]`, for example `Budget_Master-Project_plan_ver-0.1.4.docx`. Version `0.1.0` denotes the first review draft; substantive revisions increase the middle number, small corrections increase the last number, and `1.0.0` denotes an accepted baseline. Each document records its version, date and substantive changes. The submitted file name and document history must agree.

## 5.2 Project Repository

The Git repository is the version-controlled source for application code, database scripts, tests and Markdown documents. Project documents will be kept in a `docs/` directory, with exported Word files retained for submission. Each submission will be committed and tagged with a descriptive version, such as `project-plan-v1.0.0`. Secrets, including the AI service key and database credentials, will be supplied through local configuration and excluded from version control. A reuse and contribution record will identify assets originating from the earlier group work.

# 6. Project Schedule and Milestones

Table 6.1 revises the proposed targets in Proposal Section 3.8 to meet the SE499 deliverable dates and the required Waterfall phase order. The Proposal's combined December requirements/design phase, December implementation start and 28-02-2027 final target are replaced by the dated targets below. This scheduling change should also be reflected in the Proposal before the two documents are submitted together. Durations are inclusive calendar days; advisor review is scheduled at the relevant phase boundaries, while acceptance remains subject to the advisor's actual decision. If acceptance is delayed, the plan will be revised and the change recorded rather than representing unfinished work as complete.

| Tasks and milestone output | Start date | End date | Duration | Responsibility |
| --- | --- | --- | --- | --- |
| Proposal preparation and submission target | 07-12-2026 | 08-12-2026 | 2 days | S1 |
| Project Plan: roles, process, quality and revised milestones | 09-12-2026 | 18-12-2026 | 10 days | S1, AD |
| Requirements: update and review SRS for the five planned features | 19-12-2026 | 30-12-2026 | 12 days | S1, AD |
| Design: SDD, database schema, API contracts, screen flows and AI report design | 31-12-2026 | 15-01-2027 | 16 days | S1, AD |
| Implementation: Android client, API, MySQL persistence and AI integration | 16-01-2027 | 29-01-2027 | 14 days | S1 |
| Formal testing: test plan, test record, defect fixes and retests | 30-01-2027 | 05-02-2027 | 7 days | S1, AD |
| Delivery preparation: remaining fixes, traceability, build, scripts, guide and final presentation | 06-02-2027 | 26-02-2027 | 21 days | S1, AD |

The implementation window is short for the proposed five-feature scope, especially AI integration. S1 will prioritize a complete, testable expense and budget workflow, then integrate the scoped AI report within the same approved requirements. The seven-day formal testing window also requires test cases and data to be prepared during the preceding phases. Any reduction or deferral of a baseline feature requires a documented change reviewed with AD.





