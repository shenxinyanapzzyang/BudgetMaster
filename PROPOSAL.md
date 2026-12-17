# Budget Master: Design and Development of a Student Expense and Budget Management Application

**SE499 Project Proposal · v0.1.4**

**Student:** Shenxinyan (662115561)  
**Project advisor:** Asst. Prof. Pattama Longani  
**Program:** Bachelor of Science in Software Engineering  
**College:** College of Arts, Media, and Technology, Chiang Mai University  
**Date:** December 2026  
**Document release date:** 07-12-2026

## Document History

| Document Name | History | Status | Date | Editable | Reviewer |
| --- | --- | --- | --- | --- | --- |
| Proposal_v0.1.0 | Create Chapters 1–4: e-commerce promotion rule validation and price simulation. | C | 29-11-2026 | S1 | AD |
| Proposal_v0.1.1 | Change topic to Budget Master; revise Chapters 1–4 for student expense recording and budget feedback. | U | 05-12-2026 | S1 | AD |
| Proposal_v0.1.2 | Add official-source competitor analysis and comparison of Money Lover, Wallet and Spendee. | U | 07-12-2026 | S1 | - |
| Proposal_v0.1.3 | Specify the proposed mobile/API/database stack, development tools and three-tier architecture. | U | 07-12-2026 | S1 | - |
| Proposal_v0.1.4 | Define standalone scope and dated milestones; align architecture and review content consistency. | U | 07-12-2026 | S1 | - |

**Roles:** S1 = Shenxinyan; S2 = Not applicable; AD = Asst. Prof. Pattama Longani.  
**Status:** C = Create; U = Update; R = Reviewed by advisor; D = Delete.  
**Version:** X.Y.Z, where X is external publication, Y is test approval, and Z is internal review.

## Chapter One | Introduction and Rationale

### 1.1 Motivation

University students who manage a monthly allowance need to understand how daily purchases affect their available funds. The Budget Master group SRS [1] describes an expense-entry and spending-feedback workflow. This project will develop that workflow into a standalone application with account access and monthly budget setup. Student feedback during requirements review and testing will be used to assess whether the workflow addresses the intended need.

### 1.2 Purpose

The purpose of this project is to develop an Android application that helps university students record expenses, manage a monthly budget and inspect recent transactions, with AI monthly spending insights. The group SRS [1] supplies the starting requirements; the planned individual development includes standalone account and budget setup, the agreed expense workflow, and recorded verification. Reused group assets and the student's modifications will be identified in a contribution record.

### 1.3 Target users

The primary users are university students who want to track daily spending and monitor a monthly budget using a mobile device.

### 1.4 Project Scope

Budget Master is proposed as an English-language Android application for individual university students. The project will deliver a complete first-use and daily-use workflow: register or sign in, set the current-month budget, record an expense, and review the updated balance and recent records. The mobile client, Express API and MySQL database are included in the development scope.

The proposed functional scope comprises:

- **1.** Personal account access: register with email and password, sign in and sign out. Each account can access only its own budget and expense data.

- **2.** Monthly budget setup: set one positive THB budget for the current Bangkok calendar month and revise its amount. A revision changes remaining funds without changing saved expenses. A new month starts without a budget until the student sets one; a missing budget is not treated as zero.

- **3.** Expense recording: enter an amount, select one fixed category (Food, Transport, Shopping, Bills, Leisure or Other), and provide a payment label, date and optional note. Cash is the initial payment label. Validate, review and revise pending input before confirming; allow intentional discard before submission.

Expense recording (continued): confirm saves, distinguish rejections from unconfirmed results, retain pending input while the app is open and prevent duplicate records on retry. View updated spending totals after a confirmed save.

Monthly budget feedback shows the budget, spending total and remaining amount, including negative balances and unavailable states. Generate monthly AI insights. View the five most recent saved expenses and a read-only history with 20-record paging.

Verification and delivery: prepare a runnable Android build, API, database scripts and sample data; execute functional and integration tests; document design, actual results and installation.

This proposal extends the group SRS [1] by adding account access and current-month budget setup, which the original specification treated as external dependencies. These are planned additions, not claims about existing software. Any reused group assets will be identified with their source; the student's implemented changes and test evidence will be recorded separately.

#### AI monthly insights

From the overview, students can select the current month or a month with saved expenses. After first confirming the summary-data usage notice, they can generate a report containing a single-month spending summary, category explanations, budget feedback when a budget exists, and 2-3 practical spending suggestions. Each month is analyzed independently, without comparison with the previous month.

The report separates backend-calculated figures from AI explanations and states that it is based only on recorded expenses. It shows the selected month, generation time and data cutoff; an unfinished month is explicitly identified as data up to that date.

Keep the latest valid report for each user and month and allow manual updates. New expenses or budget changes mark the affected report as outdated and prompt an update. Disable repeated generation while a request is running; if data changes during generation, mark the resulting report as needing an update.

With no expense records, prompt the student to record expenses before generating a report. With no budget, omit budget assessment; for a zero-budget input used only in defensive exception testing, do not calculate budget-use percentages. User budget setup continues to require a positive amount. Timeouts, malformed output or unsupported claims offer retry and retain the previous valid report. Expense recording remains available independently of AI generation.

## Chapter Two | Literature Review

### 2.1 Business Review / Software Review

Money Lover, Wallet by BudgetBakers and Spendee were selected because they document expense recording and budget feedback, the main activities in Budget Master. This is a review of official product and help pages accessed on 7 December 2026, not a hands-on usability or performance evaluation. Commercial features may vary by platform and subscription. Budget Master entries describe proposed requirements, not verified implementation.

#### Money Lover

Money Lover documents manual transaction entry, income and expense categories, visual reports, recurring-transaction reminders, savings plans and debt tracking [2]. Its budget view shows the budget amount, actual spending, remaining or overspent amount, and progress for a selected period [3].

Its relevant strength is the connection between categorized records and budget progress. Budget Master can learn from clear category selection and the distinction between remaining funds and overspending. Money Lover covers broader personal-finance activities than the current student expense workflow. This is a scope difference; the reviewed evidence does not establish that students find it difficult or that Budget Master is easier to use.

#### Wallet by BudgetBakers

Wallet documents manual expense entry, bank synchronization, planned payments and spending reports [4]. Its budget help page defines remaining funds as budget minus spent and describes category-based budgets, transaction lists and expected expenses. It also identifies platform differences: the reviewed budget feature is available on Android and iOS, but not in the Web App [5].

Wallet provides a useful reference for showing both records and their effect on a spending limit. Budget Master will focus on confirmed expenses and the current-month balance. Bank synchronization, planned-payment forecasts and broader account management are outside the current baseline. Their exclusion reduces the proposed development scope; it does not demonstrate superior accuracy or usability.

#### Spendee

Spendee supports manual expense entry, categories and spending overviews without requiring a bank connection [6]. Its budget documentation describes total, category and custom budgets, with views of spending and remaining funds. The total-budget period can be weekly or monthly, and budget progress can trigger notifications [7].

Spendee is a relevant reference for placing remaining funds close to budget progress. Budget Master will emphasize the effect of one pending expense before confirmation and update totals only after confirmed saving. Whether this review step helps students avoid errors requires testing. The reviewed pages do not establish that comparable review or recovery behavior is absent from Spendee.

#### Comparative Table

*Table 2.1 Comparison of documented capabilities and the proposed Budget Master scope. Sources: Money Lover [2], [3]; Wallet [4], [5]; Spendee [6], [7]. The Budget Master column describes Section 1.4, extending the group SRS [1].*

| Aspect | Money Lover | Wallet | Spendee | Budget Master (proposed) |
| --- | --- | --- | --- | --- |
| Primary scope | Personal-finance tracking | Personal / family finance | Expense and budget tracking | University-student spending |
| Expense entry | Manual entry and categories | Manual entry; bank sync also offered | Manual entry; bank connection optional | Manual amount, category, date, payment label and note |
| Budget feedback | Spent, left, overspent and progress | Spent, remaining and predicted expenses | Spent and remaining; total/category/custom budgets | Current-month budget, spent and remaining |
| Record review | Transaction tracking and reports | Budget transaction list | Spending overview | Recent five records; paged history |
| Scope beyond baseline | Savings, debt and recurring reminders | Bank sync and planned payments | Multiple budget types; bank connection | Bank sync and currency conversion excluded |
| Useful design lesson | Clear categories and overspending state | Relate records to the budget balance | Visible budget progress and remaining funds | Review pending entry; confirm save before updating totals |

All three products already provide expense tracking and budgeting. Budget Master therefore proposes a focused student workflow rather than a new budgeting method. Its design priorities are validated entry, review before saving, explicit save outcomes and consistent monthly feedback. The comparison supports these priorities but does not establish a market gap or user preference; those require student feedback. The revised project scope adds self-service current-month budget setup alongside the student recording workflow.

### 2.2 Tool and Technology Review

The proposed implementation uses React Native with Expo and TypeScript for the mobile client, Node.js with Express for the API, and MySQL with InnoDB for persistent data. These are selected technologies for the planned development, not a claim about the previous group implementation. The selection keeps application code in one language and separates the interface, business rules and storage. Compatible dependency versions will be fixed in the repository during setup.

#### Mobile application: React Native, Expo and TypeScript

Expo provides a React Native framework and project setup for mobile development [8]. React Native supports TypeScript, which adds type definitions to JavaScript [9]. The client will provide registration/sign-in, budget setup, Home, amount entry, category, details, review, result and recent-expense screens. React Native components and styles will be used directly to keep the initial interface small. Expo is selected to reduce initial native-project setup; TypeScript will help check the shapes of expense inputs and API responses. Runtime validation is still required.

#### Application server: Node.js and Express

Express supplies routing and middleware for Node.js APIs [10]. A single Express service written in TypeScript will handle registration, sessions, budget setup, expense validation, monthly summaries and recent records. Using TypeScript on both sides avoids introducing a second application language. Express keeps the API structure small, but validation, ownership checks, error handling and transaction logic must be implemented and tested explicitly; selecting the framework does not provide these controls automatically.

#### Database: MySQL with InnoDB

MySQL will hold accounts, password hashes, sessions, monthly budgets, expense records and submission results. InnoDB supports transactions, consistent reads and foreign-key constraints [11]. These capabilities suit saving an expense and its submission result atomically. The mysql2 driver supports parameterized prepared statements and TypeScript use [12], so the initial backend can use SQL directly without an additional ORM. MySQL requires a running database service; this setup cost is accepted for the proposed shared API and centralized data store.

#### Development Tool Review

Visual Studio Code will be used for editing, and Git with a repository for version control. Node.js LTS and npm will support the Expo and API toolchains. An Android emulator and a physical Android phone will be used for development and demonstration; other platforms will only be claimed as supported after testing. Expo development tools will support device testing, with a runnable Android build prepared for the final demonstration.

The Node.js built-in test runner will run automated service and API checks [13]. Tests will cover validation, exact amounts, month boundaries, owner isolation, failed saves and duplicate retries. Scripted device tests will cover the complete user workflow. Dependencies, database creation scripts, seed data and run commands will be recorded in the installation guide. A local API and MySQL instance will be sufficient for development; the phone must reach the API over the configured network. Hosting remains optional and will be selected separately.

The initial deployment will use one API service and one database. Microservices, a message queue and a separate cache are not required for the agreed expense workflow. This is a project scope decision, not a measured scalability claim.

#### AI service integration and report storage

The Express backend will call an external large-language-model API; the provider will be selected during implementation. The backend calculates the selected month's total spending, category amounts and shares, and budget usage from an owner-scoped data snapshot. The model produces explanations and suggestions from those results; the mobile client displays the backend figures directly.

Only necessary aggregates are sent to the AI service. Names, account identifiers, passwords and individual expense notes are excluded. The API key remains on the server; the client receives the checked report through the application API.

A monthly-analysis report table will identify reports by user and month and store the statistics snapshot, data version, generation time and data cutoff. Only output that passes structure, suggestion-count and data-consistency checks may replace the previous valid report. Check the data version after generation so that a report based on older data is marked as needing an update.

#### AI verification

Fixed datasets will cover a normal budget, no budget, a zero-budget exception-test input (not a supported budget setting), no records and an unfinished month. Tests will check report fields, 2-3 suggestions, agreement with the statistics snapshot, absence of prior-month comparison, owner isolation, one latest valid report per user/month, update prompts, concurrent data changes, timeouts and invalid output.

Automated checks will verify numerical consistency. Manual review will assess whether explanations and suggestions are supported by the recorded data and are understandable. Student tasks will include report generation and updating. Expected and actual results will be recorded, including failure recovery and continued expense recording. Five target users will perform each task, including AI report generation and updating. At least four must complete each task without verbal guidance; otherwise revise the interaction and retest.

## Chapter Three | Project Plan

### 3.1 Product Perspective

Budget Master will be a standalone student expense application with its own account sessions and current-month budget setup. After registration and sign-in, a new user is prompted to set the monthly budget and can then record expenses and view feedback. Budget setup may be skipped: expenses can still be saved and spent remains available, while remaining is unavailable until a budget is set. Existing users sign in and return to Home. The same prompt applies when a new month has no budget.

### 3.2 Objectives

The following objectives are proposed for completion by 28 February 2027, retaining the original proposal's target date as a planning assumption subject to the course schedule:

- **1.** Deliver the complete account, monthly budget, expense-recording and read-only history workflows defined in the scope, including AI monthly report generation and updating.

- **2.** Demonstrate correct monthly amounts, including budget changes, missing budgets, backdated records and overspending.

- **3.** Record expected and actual test results for valid and invalid inputs, save failures, duplicate retries and cross-account access; resolve defects affecting records, ownership or monetary totals before delivery.

- **4.** Deliver the source code, Android build, API and database setup, traceability record and user guide. Student feedback will inform usability improvements; findings will be reported without claiming a representative survey.

### 3.3 Type of System Users and Their Characteristics

The student account is the only application role. Students use a smartphone to set a monthly allowance limit, record daily expenses and review personal spending. A visitor may register or sign in but cannot access another person's records. There is no administrator dashboard. The developer maintains the application and test environment outside the student interface.

### 3.4 Acronyms and Definitions

SRS: Software Requirements Specification. API: Application Programming Interface. THB: Thai baht. Expense: a saved spending record. Remaining: monthly budget minus committed spending. SQL: Structured Query Language. InnoDB: the selected MySQL storage engine. TypeScript: JavaScript with type definitions.

AI: Artificial intelligence, used here for explanations of monthly spending aggregates.

### 3.5 System Architecture

Budget Master will use a three-tier client-server architecture. The mobile client handles user interaction; one Express API owns application rules; MySQL is the authoritative store. The diagram below shows the proposed structure. It does not imply that the earlier group software already used this architecture.

*Figure 3.1 Proposed logical architecture of Budget Master.*

#### Presentation tier - React Native / Expo / TypeScript

Account access, budget setup, expense input and review, save feedback, monthly overview and recent records; AI monthly report generation, viewing and updating.

#### Connection: HTTPS requests and JSON responses

The mobile client communicates with the API; it never connects directly to MySQL.

#### Application tier - Node.js / Express / TypeScript

Registration and sessions, ownership checks, budget management, expense rules, monthly calculation and retry reconciliation; external AI calls and report validation.

#### Connection: mysql2 prepared statements and transactions

Only the API uses database credentials and executes SQL.

#### Data tier - MySQL / InnoDB

Accounts, password hashes, sessions, monthly budgets, expenses, submission results and AI reports.

#### Expense-save flow

The student enters and reviews an expense. On Confirm, the client sends the validated payload and one submission ID to the API. The server validates the trusted session and derives the owner, checks the fields again, then commits the expense and submission result in one database transaction. The response returns the confirmed record and an authoritative monthly summary. Only a confirmed result updates the client totals. A timeout retains the pending payload and ID; retry uses that same ID to retrieve or complete the original result.

#### Data and calculation responsibilities

A unique owner-and-submission-ID constraint and payload fingerprint will prevent duplicate retries and reject changed payloads. Amounts use integer satang. The expense date in Asia/Bangkok determines the accounting month; prior-month expenses do not reduce the current-month balance. Remaining equals the current-month budget minus committed spending for that month. Budget revisions change remaining funds without changing expenses. Missing budgets are distinct from zero. Totals and records will use consistent database snapshots, with stable ordering and paging for recent history.

#### Boundaries and deployment

The Express API will provide registration, sign-in and sign-out. Passwords will be stored as salted password hashes, never plaintext. Sign-in will issue an expiring session token; each request will be mapped to its owner by the server. Logout will invalidate the session. The mobile client will store the token using platform-protected secure storage. The API will provide current-month budget creation or update with one budget per owner and month; all budget and expense queries will be owner-scoped. Exact authentication and storage configuration will be detailed and tested during design and implementation.

Database credentials will stay on the server. HTTPS and protected database access are deployment requirements; storage encryption and key management require explicit configuration and verification. The revised SRS will define measurable security, reliability, accessibility and performance checks for the agreed Android scope. The earlier group specification's iOS coverage is not a commitment of this release. These protections require configuration and test evidence. The API and database will run on the development computer initially. A mobile device accesses the configured API address; database ports are not exposed to it.

### 3.6 Product Features

- F1. Account access: register, sign in and sign out, with private owner-scoped records.

- F2. Monthly budget: set or revise the limit and view the budget, spending total and balance.

- F3. Expense recording: validate, categorize, review, revise or discard a pending expense. Confirm saves, retain the active submission, prevent duplicates on retry and view updated totals.

- F5. Generate monthly AI insights.

- F6. Expense history: view five recent entries and a read-only paged history.

### 3.7 Limits

The initial release targets Android, an English interface, THB currency and Asia/Bangkok calendar dates. It supports personal spending and one budget per owner per month, with current-month budget setup and revision only. Saved expenses cannot be edited or deleted in this release. Custom categories, income tracking, bank synchronization, payment transfers, receipt attachments, currency conversion, shared budgets and a management dashboard are excluded. Password reset, email verification and social sign-in are outside the initial prototype scope; synthetic accounts will be used for demonstrations. Offline saving and guaranteed draft recovery after app termination are excluded. Internet or development-network access to the API is required. iOS and public-store release are not committed deliverables.

Section 1.4 describes monthly AI report generation. It uses existing model services only; model training, prior-month comparisons, investment advice and automatic budget changes are excluded.

### 3.8 Milestones

The original proposal used a 3 December 2026 submission target and a 28 February 2027 final target. This revised plan retains its implementation, testing and delivery windows, while scheduling the remaining Budget Master requirements and design work for 7-17 December 2026. The earlier proposal target belongs to the previous topic and is not presented as completed Budget Master work. Dates are proposed targets, not progress claims or confirmed institutional deadlines. Durations are inclusive calendar days. S1 is the student developer; advisor review will be requested at milestone boundaries.

*Table 3.1 Revised Budget Master schedule and milestone outputs.*

| Phase | Start | End | d | Milestone output | By |
| --- | --- | --- | --- | --- | --- |
| Requirements and design | 7 Dec 2026 | 17 Dec 2026 | 11 | Proposal, updated scope/SRS, user journey, use cases, data/API design and reuse inventory. | S1 |
| Account, budget and entry | 18 Dec 2026 | 7 Jan 2027 | 21 | Register/sign-in/out, owner isolation, budget setup and expense entry/review with initial integration tests. | S1 |
| Save, feedback and history | 8 Jan 2027 | 28 Jan 2027 | 21 | Atomic saves and retry handling; monthly feedback, paged history and integrated Android prototype. | S1 |
| Testing and feedback | 29 Jan 2027 | 18 Feb 2027 | 21 | Functional/integration results, defect log and student task feedback, including account and budget flows. | S1 |
| Fixes and final delivery | 19 Feb 2027 | 28 Feb 2027 | 10 | Resolve critical defects; finalize documents, Android build, database scripts, user guide and demonstration. | S1 |

AI work follows the existing milestones: requirements and data/API design in the design phase; report integration in the save, feedback and history phase; AI output and failure checks in testing.

### 3.9 Deliverable Items

The planned final delivery contains the Android application, Express API source code, MySQL schema and setup scripts, synthetic demonstration data and reproducible run instructions. Documents include the proposal, updated SRS, design and data model, test plan, actual test records, requirements traceability record, user guide and final presentation. A reuse and contribution record will distinguish prior group assets from the student's new work. The final demonstration will cover first-use setup, expense saving and recovery, monthly feedback and history retrieval.

Delivery also includes the AI report table, integration configuration, test evidence and user guidance. The final demonstration will include AI report generation and updating.

## Chapter Four | Reference

**[1]** Budget Master Team, "Budget Master: Software Requirement Specification - Quick Expense Recording and Spending Feedback," group project document supplied by the student. The source does not claim implementation or test execution.

**[2]** Finsify, "Money Lover," [Online]. Official source. Accessed: 7 December 2026. — [Official source](https://moneylover.me/)

**[3]** MoneyLover Support, "Budget: Definition and Usage," [Online]. Official source. Accessed: 7 December 2026. — [Official source](https://moneylover.zendesk.com/hc/en-us/articles/34300604750617-Budget-Definition-and-Usage)

**[4]** BudgetBakers, "Wallet - Personal & Family Finance Manager," [Online]. Official source. Accessed: 7 December 2026. — [Official source](https://budgetbakers.com/en/products/wallet/)

**[5]** Wallet Help Center, "Setup Budgets," [Online]. Official source. Accessed: 7 December 2026. — [Official source](https://support.budgetbakers.com/hc/en-us/articles/7076953735314-Setup-Budgets)

**[6]** Spendee, "Expense tracker: see where your money goes," [Online]. Official source. Accessed: 7 December 2026. — [Official source](https://www.spendee.com/expense-tracker/)

**[7]** Spendee Help, "Budgets," [Online]. Official source. Accessed: 7 December 2026. — [Official source](https://www.spendee.com/help/budgets/)

**[8]** Expo, "Create a project," [Online]. Official source. Accessed: 7 December 2026. — [Official source](https://docs.expo.dev/get-started/create-a-project/)

**[9]** React Native, "Using TypeScript," [Online]. Official source. Accessed: 7 December 2026. — [Official source](https://reactnative.dev/docs/typescript)

**[10]** OpenJS Foundation, "Express," [Online]. Official source. Accessed: 7 December 2026. — [Official source](https://expressjs.com/)

**[11]** Oracle, "Introduction to InnoDB," MySQL 8.4 Reference Manual, [Online]. Official source. Accessed: 7 December 2026. — [Official source](https://dev.mysql.com/doc/refman/8.4/en/innodb-introduction.html)

**[12]** MySQL2 contributors, "MySQL2 Quickstart," [Online]. Official source. Accessed: 7 December 2026. — [Official source](https://sidorares.github.io/node-mysql2/docs)

**[13]** Node.js contributors, "Test runner," [Online]. Official source. Accessed: 7 December 2026. — [Official source](https://nodejs.org/api/test.html)
