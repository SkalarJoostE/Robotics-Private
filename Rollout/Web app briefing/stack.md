# The web app's stack, in .NET terms

What the web app is built with, and how it compares with what a .NET developer would expect: Microsoft.Extensions.AI,
Semantic Kernel, a vector database. For the reasons behind each choice, see the numbered entries in `decisions.md`.

## In one paragraph

We don't use an AI orchestration framework (Semantic Kernel, LangChain). The agent runtime is Anthropic's Claude Code,
which the back end runs headless as a child process, one per question, with our own system prompt and a locked-down
tool list. Our search is offered to it as an MCP tool hosted in the back end. The retrieval is our own C#: ONNX Runtime
runs the embedding model, SQLite FTS5 does the keyword search (BM25), and we merge the two rankings ourselves
(Reciprocal Rank Fusion). Everything AI-related sits behind our own interfaces, the same pattern as
Microsoft.Extensions.AI, but not Microsoft's interfaces themselves.

## Compared with Microsoft.Extensions.AI

Microsoft.Extensions.AI is Microsoft's set of standard interfaces for AI in .NET
(<https://learn.microsoft.com/en-us/dotnet/ai/iembeddinggenerator>); Semantic Kernel is built on it.

| Microsoft's interface | Job | Ours | Why ours |
|---|---|---|---|
| `IEmbeddingGenerator<string, Embedding<float>>` | text to vector | `IEmbedder` (`RoboticsAI.Search`), implemented by `BgeM3Embedder` | Also carries the model id (a new model rebuilds the index) and token counting (passages are cut to 1,024 tokens). `BgeM3Embedder` could implement Microsoft's interface as well. |
| `IChatClient` | prompt in, answer out, tool calls | `IAnswerEngine` (`RoboticsAI.Answering`), implemented by `ClaudeCodeEngine` | An order question is a full agent run (reads files, follows the workspace's CLAUDE.md, dozens of steps), which `IChatClient` does not cover. For general questions, `IChatClient` with Anthropic's C# SDK is the documented alternative (decision 2). |
| `Microsoft.Extensions.VectorData` (`IVectorStore`) | store and search vectors | `SearchIndexStore` (SQLite file) plus an exact in-memory comparison in `HybridSearchService` | 13,387 passages take 8.5 ms to compare exactly; a vector store pays off at hundreds of thousands (decision 6). It is where the search would go if the index grows that far. |

## How the AI is called

`ClaudeCodeEngine` starts `claude -p` (print mode) per question; `ClaudeCodeArguments` builds the command line:

- the model (`--model`: Sonnet for general questions, Opus for orders and logs) and effort;
- the tools: a general question gets only our search; a deep dive gets `Read`, `Grep` and `Glob` in `--restricted`
  mode, plus Loupe when there are robot logs (decisions 11, 17, 20);
- a cost ceiling per question (`--max-budget-usd`) and, for a follow-up, `--resume <session id>` (decision 19).

The question goes in on standard input. The answer comes back as `stream-json`: one JSON line per event (a search,
a file read, text, and finally tokens and cost), read as it arrives for the live progress and the cost ledger.
Claude Code runs the agent loop itself: model, tool call, tool result, again, until the answer. The version is pinned
(decision 3), because the back end depends on its flags and output format.

## How the AI is prompted

Plain Markdown files compiled into the program (`RoboticsAI.Answering/Prompts`), no prompt framework:

- `knowledge.md` (about 500 words): the whole system prompt for a general question. One paragraph depends on the
  user's role (`KnowledgePrompt.For(role)`).
- `deep-dive.md` (about 350 words): added on top of the workspace's own CLAUDE.md for an order question, so the web
  app investigates the way the workspace does.

## How the AI reaches the search

Over MCP (Model Context Protocol), the standard way an AI calls a tool. The back end hosts the tool itself
(`KnowledgeSearchTool`, Anthropic's C# package `ModelContextProtocol.AspNetCore`) at `/mcp`; Claude Code calls it over
HTTP on the same machine, with a token tied to the running question, which also tells the search the user's role
(decision 8).

## Libraries

| Job | Package |
|---|---|
| Web API, sign-in tokens | ASP.NET Core 10, `Microsoft.AspNetCore.Authentication.JwtBearer` |
| Application database | EF Core with SQLite (`Microsoft.EntityFrameworkCore.Sqlite.Core`) |
| Search index, keyword search | `Microsoft.Data.Sqlite` (SQLite FTS5, BM25) |
| Embedding model (bge-m3) | `Microsoft.ML.OnnxRuntime.DirectML`, `Microsoft.ML.Tokenizers` |
| The search as an AI tool | `ModelContextProtocol.AspNetCore` |
| Live progress | SignalR (part of ASP.NET Core) |
| Logging | NLog (`NLog.Web.AspNetCore`) |
| Running as a Windows service | `Microsoft.Extensions.Hosting.WindowsServices` |
| Front end | React, Vite, Tailwind CSS, TanStack Query, MSAL (`@azure/msal-browser`) for the Microsoft sign-in |
| Tests | xUnit v3, Moq, `Microsoft.AspNetCore.Mvc.Testing` |
