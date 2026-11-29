# 🤝 Contributing to AI-Tools

Thank you for helping grow this directory! This project is organized into **dedicated sub-folders** for different areas of the AI ecosystem. Please read the guide below before submitting a Pull Request.

---

## 📂 Repository Structure

```
AI-Tools/
├── README.md                        ← Main directory (all categories overview)
├── CONTRIBUTING.md                  ← This file
├── LICENSE                          ← MIT License
│
├── evals-harnesses/                 ← LLM eval frameworks, benchmarks, safety evals
│   └── README.md
│
├── coding-agents/                   ← Autonomous coding agents & agentic IDEs
│   └── README.md
│
├── mcp-skills/                      ← MCP protocol, skill frameworks, tool interfaces
│   └── README.md
│
├── local-llms/                      ← Local inference engines, model formats, open models
│   └── README.md
│
├── rag-vector/                      ← RAG frameworks, vector DBs, embedding models
│   └── README.md
│
└── skills/                          ← Packaged .skill files for AI agent workflows
    ├── README.md
    ├── Explainer-motion-graphics.skill
    └── Remotion_graphics.skill
```

---

## ✅ How to Contribute

### 1. Fork & Clone
```bash
git clone https://github.com/<your-username>/AI-Tools.git
cd AI-Tools
```

### 2. Create a New Branch
Always work on a dedicated branch — never commit directly to `main`.

```bash
git checkout -b add/<tool-name>-to-<category>
# Examples:
# git checkout -b add/dspy-to-evals-harnesses
# git checkout -b add/jan-to-local-llms
# git checkout -b update/rag-vector-readme
```

### 3. Make Your Changes

#### ➕ Adding a Tool to `README.md` (General Categories)
Find the right section and follow this exact format:

```markdown
- [Tool Name](https://tool-url.com) – One-sentence neutral description of what it does.
```

**Rules:**
- Use a live, working HTTPS URL.
- Write a **single, neutral sentence** — no marketing language.
- Maintain **alphabetical order** within a section where possible.
- Do not add duplicate entries.

---

#### ➕ Adding a Tool to a Sub-folder (Deep-Dive Pages)

For technical tools, add entries to the correct sub-folder's `README.md`:

| Your Tool Type | Edit This File |
|---|---|
| LLM eval, benchmark, safety harness | `evals-harnesses/README.md` |
| Coding agent, agentic IDE, multi-agent framework | `coding-agents/README.md` |
| MCP server, skill framework, tool/function-calling | `mcp-skills/README.md` |
| Local inference engine, model format, open model | `local-llms/README.md` |
| Vector DB, RAG framework, embedding model | `rag-vector/README.md` |

Follow the **table format** already used in each file:

```markdown
| [Tool Name](https://url.com) | Brief description | License | Open Source |
```

---

#### 🛠️ Adding a `.skill` File

If you have a packaged Antigravity `.skill` file to contribute:

1. Place the `.skill` file inside the `skills/` folder.
2. Add a row to the table in `skills/README.md` describing the skill.
3. Open a PR with the title: `Add <SkillName> skill package`

---

#### 📁 Proposing a New Sub-folder / Category

If you believe a new category is needed (e.g., `fine-tuning/`, `multimodal/`):

1. Create the folder with a well-structured `README.md`.
2. Add at least **5 quality entries** in table format.
3. Add the new folder to the **Deep-Dive Folders** table in the main `README.md`.
4. Open a PR explaining why this category fills a gap in the ecosystem.

---

### 4. Commit with a Clear Message

```bash
git add .
git commit -m "Add <ToolName> to <category>"
# Examples:
# git commit -m "Add DSPy to evals-harnesses"
# git commit -m "Add Jan to local-llms"
# git commit -m "Add my-workflow.skill to skills folder"
```

### 5. Push & Open a Pull Request

```bash
git push origin add/<tool-name>-to-<category>
```

Then open a Pull Request on GitHub with:
- **Title:** `Add <ToolName> to <Category>`
- **Description:** Briefly explain what the tool does and why it belongs here.

---

## ❌ What We Don't Accept

- **Broken or dead links** — verify the URL is live before submitting.
- **Paid/proprietary tools without a free tier** — unless it fills a unique gap.
- **Duplicate entries** — check the existing list first.
- **Self-promotional language** — keep descriptions objective and factual.
- **Tools unrelated to AI/ML** — this directory is AI-focused.
- **Files placed in the wrong folder** — follow the structure guide above.

---

## 💡 Tips for a Successful PR

- Keep PRs **small and focused** — one tool or one category per PR.
- If unsure which folder to use, open a **GitHub Issue** first to discuss.
- Review existing entries to match the **style and format**.

---

## 📜 License

By contributing, you agree that your contributions will be licensed under the [MIT License](./LICENSE).

---

*Questions? Open a [GitHub Issue](https://github.com/nazmulhasan77/AI-Tools/issues).*
