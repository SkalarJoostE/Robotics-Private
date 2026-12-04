# Web application plan

> **Status, December 2026:** general questions and order questions are built and working on a developer PC. What is left before a test group can use it: the server and sign-in from IT, a company API account, and a few decisions (below). How it is built is on the child page **Architecture**.

## The goal

A website where anyone with a Skalar work account can ask Robotics-AI a question about our robots, without installing anything and from anywhere, including a customer site.

## What a user gets

| | Status |
|---|---|
| **Sign in with the Skalar Microsoft account**, the one used for Outlook and Teams. No separate password; access ends when someone leaves the company. | Built; waits for IT's app registration |
| **A chat.** A question can name an order number and come with robot logs (`.glf`, or a zip of them). Follow-up questions continue the same conversation, and may bring in a second order to compare. | Built |
| **Live progress** while a question runs ("checking out the order", "searching for …", "reading the log"). | Built |
| **Sources with every answer**, so the reader can check where it came from, with each page's review status. | Built |
| **Past conversations** in a side bar, and **this month's budget** in the top bar. | Built |
| **A dashboard**: spend this month against the remaining budget, in one overview. | Planned |
| **Feedback** on every answer: thumbs up or down, with an optional comment. | Planned, before the pilot |
| **Sharing:** a conversation can be shared read-only with a colleague. | Planned |
| **Velaris branding.** | Built |

The user never chooses an AI model. Robotics-AI picks one per kind of question, behind the scenes.

## Two kinds of questions

| | General questions | Order questions |
|---|---|---|
| Examples | "How often should the YSI membrane be replaced?" · "Have we seen this error before?" · "Do we support meter X?" | "99441979 stops after the second sample", with the log attached |
| How it is answered | The AI searches our written knowledge (knowledge base, solved cases, lab questions, known template issues, order index cards, the Confluence setup pages) and answers from the passages it finds, citing them | The same investigation Robotics-AI runs for Software Engineering: the order's software is fetched from SVN, and the AI reads its configuration, the log and past cases |
| Measured cost | About €0.04 | About €0.30 for a first question; €0.60 for a log alone. Follow-ups cost more as the conversation grows (€0.70 to €1.20 measured) |

General questions stay cheap because only the few passages that match are sent to the AI, not the whole knowledge base. How it works is on the **Architecture** page.

## Who can ask what

| Role | May ask |
|---|---|
| **General** | General questions. "Can we build X?" is answered with a pointer to similar past orders and a referral to Software Engineering, never with an implementation plan. |
| **Support** (e.g. Lab, service engineers) | + order questions with logs. Answers stay practical: what happened, what to check, what to change in which table. |
| **Engineering** (Software Engineering, PM and a few others) | + feasibility and implementation detail. |
| **Admin** | + all conversations, budget management, and the answer tests. |

Every role reads the same written knowledge, except the feature dossiers (how a past feature was built), which are for Engineering and Admin. What differs is how deep an answer goes into implementation.

## What it will not do

The website never changes anything. It does not commit to SVN, write to Jira, edit scripts or change order software, for any role. Those changes stay with Software Engineering in the Robotics-AI workspace. This is enforced by how the AI is run, not only by instructions to it: it is given tools that read and nothing that can run a command or write a file.

## Budgets

- Every person has a monthly budget in euros. Budgets can differ per person and reset every calendar month.
- There is also a company-wide monthly limit, and the same limit is set in the AI provider's account as a final safety net.
- The budget is checked before each question. An answer that has started always finishes, even if it goes over; the next question is refused.
- A single question also stops at a maximum cost, higher for order questions than for general ones.
- The cost of every AI call is recorded, so spend can be reported per person and per kind of question.
- The amounts are not decided yet. The software uses €25 per person and €500 for the company until they are.

## Data

- As in Robotics-AI today, questions, logs and relevant parts of order software are sent to Anthropic, the AI provider, through a Skalar company API account.
- Robot logs are kept with their conversation. The copies of order software a conversation used are removed after 30 days without a question; the conversation and its logs stay.
- How long conversations and logs are kept in total is not decided yet.
- A conversation is visible to the user who started it and, once those pages exist, to admins and to colleagues it is shared with.

## How answers are checked

Known lab and service questions, with the facts a right answer must contain, are kept as **answer tests**. An admin runs them from a Tests tab in the website. Each runs as an ordinary conversation, with the case's own write-up hidden from the AI, the order's software taken back to the version that had the fault, and the log the colleague originally sent. A cheap AI model checks every answer against the facts. This shows what each kind of question costs and whether a change to the website, the knowledge or the AI model made answers better or worse.

## Phases

| Phase | Delivers | Status |
|---|---|---|
| **0. Access** | IT: server, app registration for the Microsoft sign-in, outside access. A company API account with a spend limit. Budgets and roles decided. | Open; waits for IT and decisions |
| **1. General questions** | The search index, and the website with sign-in, budgets and chat, answering general questions. | Built, apart from feedback, sharing and the dashboard |
| **2. Order questions** | Order numbers and log uploads, the full investigation, live progress, follow-ups. | Built |
| **Pilot** | A small test group uses the website for an agreed period; feedback, answer quality and real cost per kind of question are reviewed. | After phase 0 |
| **3. Wider use** | More users. Later: customer software uploads, an e-mail or Teams notice when a long answer is ready. | After the pilot |

## Decisions still open

| Decision | With |
|---|---|
| Licence for Microsoft's outside access (Entra application proxy), or the route IT prefers | IT |
| The server, and a read-only SVN account for it | IT |
| Monthly company budget, the default personal budget, and who approves more | Management |
| Which departments get which role, and how membership is managed | IT / project |
| How long conversations and logs are kept | Project / IT |
| How long order conversations may grow before the website warns about their cost | Project |
