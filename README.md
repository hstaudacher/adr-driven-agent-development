# 🧭 ADR-Driven Agent Development

> A lightweight practice for building software **with** coding agents, where every
> meaningful change starts with an **Architecture Decision Record (ADR)**, not a code diff.

[![Practice](https://img.shields.io/badge/practice-ADR--driven-blue)]()
[![Agents](https://img.shields.io/badge/works%20with-any%20agent-success)]()
[![License](https://img.shields.io/badge/license-MIT-lightgrey)]()

---

## ✨ The Idea

Coding agents are eager. Ask for a feature and they'll happily start writing code,
often before the design is clear, before trade-offs are weighed, and before existing
patterns in the codebase are considered.

**ADR-driven agent development** flips that loop:

1. Every non-trivial change begins with a short, structured **ADR**.
2. The agent uses a dedicated **`adr` skill** that knows how to ask the right
   clarifying questions and produce a consistent record.
3. Before any new decision, the agent **scans existing ADRs** so the architecture
   stays coherent over time.
4. Implementation only happens **after** the ADR is agreed on.

ADRs are **checked into version control** alongside the code they describe. They
live and evolve in the same repository, are reviewed in the same pull requests,
and travel with every clone, branch, and fork.

The result: a living architecture log, fewer rewrites, and an agent that builds on
your decisions instead of fighting them.

---

## 🔁 The Flow

```mermaid
flowchart TD
    A[👤 User prompt:<br/>'Create an ADR for feature X'] --> C[🤖 Agent loads<br/>.agents/skills/adr/SKILL.md]
    C --> D[📚 Agent scans<br/>existing adr/*.md<br/>for context & patterns]
    D --> E[❓ Agent asks 3–5<br/>clarifying questions]
    E --> F[👤 User answers]
    F --> G[📝 Agent writes<br/>adr/NNN-feature-x.md<br/>Status: Proposed]
    G --> H{User approves?}
    H -- Refine --> E
    H -- ✅ Accepted --> I[Update Status:<br/>Accepted<br/>commit to version control]
    I --> J[🛠 Implementation<br/>follows the ADR]
    J --> K[🔄 Future ADRs<br/>build on this one]
    K -.-> D
```

The cycle is self-reinforcing: each accepted ADR becomes context for the next one.

---

## 📦 What's in this repo

```
.
├── .agents/skills/adr/SKILL.md   # The reusable ADR skill
├── AGENTS.md                     # Example AGENTS.md wiring it up
└── README.md                     # You are here
```

### `.agents/skills/adr/SKILL.md`

A self-contained skill the agent loads when ADR work is requested. It defines:

- When to write an ADR (and when not to)
- The clarifying-questions phase
- A complete ADR template (Status, Context, Decision, Alternatives, Consequences, Verification)
- Style guidelines and a "leverage existing architecture" checklist
- Strict rules on what ADRs should **not** contain (no file paths, no implementation steps)

Drop it into your own repo under `.agents/skills/adr/` (or wherever your agent
loads skills from) and it works out of the box.

### `adr/`

Not included here, but this is where the records live in your project. The
folder is **checked into version control** so ADRs are versioned, diffable,
and reviewed alongside the code they govern.

### `AGENTS.md`

> ⚠️ **The included `AGENTS.md` is an example, not a fully working AGENTS.md.**
> It demonstrates the two key wiring points and nothing else.

The two wiring points that matter for this practice:

1. **A directive to scan ADRs before architectural work:**

   > _"Before making any architectural decisions, scan the ADRs to get a good
   > understanding of the overall architecture."_

2. **A directive to load the `adr` skill when creating ADRs:**

   > _"When creating an ADR, load the `adr` skill from `.agents/skills/adr/SKILL.md`."_

Together, those two sentences turn an ordinary agent into an ADR-driven one.

---

## 🚀 Adopting the practice

1. **Copy the skill** into your repo at `.agents/skills/adr/SKILL.md`.
2. **Add the two directives** above to your project's `AGENTS.md` (or `CLAUDE.md`,
   `.cursorrules`, or whatever your agent reads).
3. **Create an `adr/` directory** for the records and check it into version control.
4. **Try it out:** prompt your agent with _"Create an ADR for adding a caching layer."_
   It should ask clarifying questions, then produce `adr/001-caching-layer.md`.
5. **Iterate.** Refine the ADR with the agent, mark it `Accepted`, commit it, then
   ask the agent to implement it.

---

## 💡 Why it works

| Without ADRs                                   | With ADR-driven agent development            |
| ---------------------------------------------- | -------------------------------------------- |
| Agent starts coding before the design is clear | Agent asks the right questions first         |
| Decisions live in chat history and disappear   | Decisions live in `adr/` and persist         |
| New work contradicts old patterns              | New ADRs build on old ones                   |
| Reviewers see a diff with no rationale         | Reviewers see the **why** before the **how** |
| Onboarding requires tribal knowledge           | Onboarding = read the `adr/` folder          |

---

## 🙏 Credits

The ADR concept itself goes back to
[Michael Nygard's 2011 article](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions).

Inspiration also comes from GitHub's
[Spec-driven development with AI](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/)
toolkit. The full spec-driven flow felt too heavy for everyday work, but the core
idea, let the agent write the design before the code, is excellent. ADR-driven
agent development is a lighter take on the same principle.

---

## 📄 License

MIT. Use it, fork it, adapt it. If the practice helps you, share it back.
