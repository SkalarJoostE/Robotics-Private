# Architecture

> **Status, December 2026:** built and working on a developer PC. The server, the Microsoft sign-in and outside access wait for IT. The technical decisions behind this page, with what was considered instead, are in `docs/decisions.md` in the web app's repository.

![Robotics-AI web app architecture](architecture.png)

<!-- Publishing: attach architecture.png (rendered from architecture.html in this folder) and insert it as an image. -->

## Principles

1. **A new front door, not a new assistant.** Behind the website runs the same Robotics-AI workspace Software Engineering uses: the same instructions and knowledge. An improvement to the workspace improves the website once it is released.
2. **One engine, two settings.** Every question is answered by Claude Code, run by the back end. A general question gets a fast, cheap setting with only the search; a question about an order or a log gets the full investigation.
3. **Read-only by construction.** The AI is given tools that read and nothing that can run a command. The back end fetches order software itself, with a read-only SVN account, and has no write access to Jira.
4. **Nothing exposed to the internet.** The server lives inside the Skalar network and only makes outgoing connections. Users reach it through Microsoft's sign-in.
5. **Start small.** One server carries the test group. Scale only when measured use asks for it.

## Components

| Component | What it does | Technology |
|---|---|---|
| **Web page** | Chat, log upload, sources, live progress, past conversations, budget; a Tests tab for admins | React, on the same stack and look as Skalar's other front ends |
| **Back end** | Checks sign-in and role, enforces budgets, stores conversations and the cost of every AI call, checks orders out, runs the AI, streams progress to the page | C#, ASP.NET Core |
| **Sign-in** | Skalar Microsoft account; the role comes with the sign-in | Microsoft Entra ID |
| **Outside access** | Lets users in from outside the network after they have signed in, without opening the firewall | Microsoft Entra application proxy (to be confirmed with IT) |
| **Answer engine** | Answers every question, in one of two settings (below) | Claude Code, run by the back end, version pinned |
| **Search index** | Finds the passages that match a question, by meaning and by keywords | A local embedding model and a keyword index in SQLite, held in the back end's memory |
| **Live progress** | Sends each step of an answer to the browser while it runs | SignalR |
| **Log reader** | Reads binary robot logs (`.glf`) for the AI | Loupe, the workspace's own log reader |
| **Workspace copy** | The server's own copy of the Robotics-AI workspace (release branch), and per conversation the order software it checked out and the logs uploaded with it | git, SVN |
| **Scheduled sync** | Updates the workspace copy from the release branch and refreshes the search index | Scheduled task |
| **Clean-up** | Removes order copies of conversations without a question for 30 days, oldest first when the disk is full | A background job in the back end |
| **Database** | Users, budgets, conversations, the cost of every AI call | SQLite |
| **AI provider** | All AI calls, under a Skalar company account with a monthly spend limit | Anthropic API |

## The two settings

| | Knowledge | Deep dive |
|---|---|---|
| Used for | General questions | A conversation with an order number or a robot log |
| Model | Claude Sonnet | Claude Opus |
| Tools | Only the search | Reading files in the workspace copy and the conversation's folder; Loupe when there are logs |
| Measured cost | About €0.04 | About €0.30 for a first question with an order |

There is no separate router: a question goes into the deep-dive setting as soon as it names an order or comes with a log, and stays there for its follow-ups.

## A question's journey

**General question:** "Do we support meter X?"

1. The back end checks the user's budget and starts Claude Code in the knowledge setting.
2. The AI writes its own short search queries, in English even when the question is in Dutch, and searches. When the results do not fit, it searches again with other words.
3. It answers from the passages it found and cites them by number. The page shows each source with its review status.
4. If nothing relevant is found, the answer says so instead of guessing.

**Order question:** "99441979 stops after the second sample", with a log attached

1. The back end checks the budget, puts the log in the conversation's own folder and checks order 99441979 out from SVN next to it, using the workspace's own script.
2. Claude Code starts in the deep-dive setting. It follows the same steps as in the workspace: the system profile and sequences, past cases and known template issues, then the log through Loupe. The page shows each step live.
3. The answer appears in the conversation. A follow-up continues the same session, so the AI still has everything it read; a follow-up that names another order checks that one out next to the first.

Every conversation has its own copy of the order, so two people asking about the same order never wait for each other or disturb each other's reading.

## The search (RAG)

RAG (retrieval-augmented generation) means: first find the relevant passages in our own written knowledge, then let the AI answer from those passages, citing them. The AI does not need to know Skalar's products; it reads the right pages at the moment of the question.

**What is searched**

| Source | Who it is searched for |
|---|---|
| Knowledge base | Everyone |
| Solved cases and lab questions (case base) | Everyone |
| Known template issues | Everyone |
| Order index cards ("which order had feature X") | Everyone |
| Confluence setup and "in details" pages, as copies kept in the workspace | Per page, as set when the page is reviewed |
| Feature dossiers (how a feature was built) | Engineering and Admin |

The Confluence copies are refreshed weekly by a person, who checks what changed before it goes into the workspace. The server has no Confluence account. When a question is about one system, the search leaves out the setup guides of other templates, so a Waters user is never pointed to the BOD setup guide.

**Preparing the index** (when the workspace is released)

1. Every page is split at its headings into passages.
2. Each passage is turned into an *embedding*: a list of numbers that represents its meaning, so passages with similar meaning can be found even when they use different words. This runs on the server with a multilingual model, so no text is sent to another provider.
3. Each passage is also added to a keyword index, for exact terms such as method codes, error numbers and article numbers.
4. Only pages that changed since the last build are processed again.

**Searching**

1. The AI's query is searched both by meaning and by keywords, and the two result lists are combined.
2. Passages the user's role may not see are left out first.
3. The best passages go back to the AI, numbered, with their source and review status.

**Checking quality.** A fixed set of real questions with known correct pages checks that the right pages come out on top after a change to the search or the knowledge. The answer tests (see the plan page) check the answers themselves.

## Security

- **Sign-in:** Skalar Microsoft account only. During the pilot, only the people and groups assigned to the app in Entra ID can sign in; widening access is a change there.
- **Roles** (General, Support, Engineering, Admin) come with the sign-in and decide what may be read and how deep answers may go.
- **Read-only:** the AI has no tool that runs a command or writes a file, and no settings or extensions of its own. The back end checks orders out with a read-only SVN account and has no Jira access.
- **Uploads:** robot logs only (`.glf`, or zips of them), at most 100 MB per question.
- **Secrets** (the API key) will be kept in the server's credential store, never in code or settings files.

## Cost control

- The cost of every AI call is recorded per person, conversation and kind of question.
- Personal monthly budgets plus a company-wide limit, checked before each question, and a maximum cost per question.
- The cheaper model answers general questions; the most capable model is used only for order investigations.
- Prompt caching keeps what the AI has already read from being paid in full on every step.

## Code and releases

- The web app's code lives in its own repository in Skalar's Bitbucket.
- The server serves a **release branch** of the Robotics-AI workspace, not the branch where daily work happens. A change reaches users only when it is released on purpose.
- The Claude Code version on the server is pinned and updated on purpose, in the same way.

## Left out of the first version

| Left out | Why |
|---|---|
| Any change to software, SVN or Jira | Stays with Software Engineering in the workspace |
| Customer software uploads (zips) | Can be several GB; the server fetches order software from SVN itself. Planned for later |
| Jira tickets | Escalated tickets are handled by Software Engineering in the workspace |
| E-mail or Teams notice when an answer is ready | Live progress on the page comes first |
| Builds and emulation tests in the robot application | Need the application with a desktop session; stay on an engineer's PC |
