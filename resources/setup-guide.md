# Junie Workshop Setup Guide

Complete this setup **before** the workshop to hit the ground running.

## 1. JetBrains IDE (Required)

You need **one or more** of the following IDEs. Use the latest stable version you can; 2026.1+ is recommended if you want the CLI to connect back to the IDE for richer project context.

| Lab | IDE | Language |
|-----|-----|----------|
| Lab A | IntelliJ IDEA | Java 21+ |
| Lab B | PyCharm | Python 3.8+ |
| Lab C | WebStorm | TypeScript / React |
| Lab D | Any of the above | MCP tools |
| Mini-Lab F | Any of the above | Agent Skills + Playwright CLI |

**Install/Update:** [jetbrains.com/ides](https://www.jetbrains.com/ides/)

### Open Junie in Air

1. In IDE **2026.3**, Air is bundled. In **2026.2**, install **Air in IDEs** from **Settings → Plugins → Marketplace**, then restart if prompted. If you are on an older IDE, update before the workshop.
2. Open a lab project. In the main toolbar, use **New Session** (open the adjacent agent menu if needed) and select **Junie**. You can also press **Ctrl twice** to open the global prompt.
3. Start a local session in the lab project. Choose a supported authorization option when prompted.
4. Ask a read-only question about the project before starting Lab A. Check that Junie answers before giving it a task that changes files.

The standalone Junie plugin is already off on 2026.3 and stops working on 2026.2 on **December 3, 2026**. Your JetBrains Account, AI plan, and project `.junie/` files carry over. See the [Junie FAQ](https://junie.jetbrains.com/#faq) and [Air quickstart](https://www.jetbrains.com/help/air/air-in-ides-quickstart.html).

### Authorize the IDE session

- **Junie Lite:** Sign in with a JetBrains Account and select **Junie Lite Only** if offered. JetBrains' free Lite offer runs through December 31, 2026, subject to usage limits. Check [current availability and limits](https://junie.jetbrains.com/docs/junie-lite.html).
- **JetBrains AI:** Choose the JetBrains Account/workspace with the credits you intend to use.
- **BYOK:** Configure a [supported provider in Air](https://www.jetbrains.com/help/air/air-in-ides-authorization.html). Usage goes to your provider's bill. No one needs to share a key in lab chat or commit one to the repository.

### Verify IDE Setup

- [ ] Air opens in the IDE, and **New Session** can start Junie for the lab project.
- [ ] The session is local, and you have selected the intended authorization.
- [ ] A read-only question receives a response.

---

## 2. Junie CLI (Recommended)

The CLI lets you use Junie from the terminal, outside the IDE.

### macOS (Homebrew)

```bash
brew tap jetbrains-junie/junie
brew update
brew install junie
```

### macOS / Linux (Script)

```bash
curl -fsSL https://junie.jetbrains.com/install.sh | bash
```

### npm

```bash
npm install -g @jetbrains/junie-cli
```

### Authentication

The first launch in any project folder asks you to **trust the project**. Accept it; Junie will not read or edit files until you do, and you will see the prompt once per lab folder.

On first run, Junie CLI may prompt you to authenticate and choose a model. The model list can include provider models and local runtimes such as Ollama; it does not necessarily show a JetBrains-branded model.

You have three authentication options:

1. **JetBrains account** (browser login)
2. **API key**: Set `JUNIE_API_KEY` environment variable
3. **BYOK**: Use supported provider keys directly, such as `--openai-api-key`, `--anthropic-api-key`, `--google-api-key`, `--grok-api-key`, or `--openrouter-api-key`

### Verify CLI Setup

```bash
# Check installation
junie --version

# Start Junie in any project directory
cd your-project
junie
```

- [ ] `junie --version` prints a version number
- [ ] `junie` starts an interactive session
- [ ] `junie --help` shows non-interactive usage such as `junie "Fix the bug"` and `junie --review`

### Optional: Verify Remote Mode

Remote mode lets you continue the same running CLI session from a browser, including a phone browser.

1. Start `junie` in a project directory.
2. Run `/remote`.
3. Open `junie.jetbrains.com/remote` in your browser.
4. Run `/remote` again in the terminal to stop the remote session.

Remote mode uses the Junie service. JetBrains Account sign-in is the simplest path; a `JUNIE_API_KEY` is the alternate route. BYOK-only setups may need additional Junie authentication.

---

## 3. Optional Comparison Tools

The workshop focuses on Junie. The instructor may briefly compare the same task in other coding agents when that helps explain tool fit.

- **Cursor**: Useful comparison for AI-first editor workflows and Cursor rules
- **Codex**: Useful comparison for terminal/app/GitHub workflows
- **Claude Desktop or Claude Code**: Useful comparison for Anthropic-centered workflows
- **Antigravity**: Useful comparison for browser-oriented or multi-surface workflows

Participants do **not** need to install these tools for the Junie workshop.

---

## 4. MCP Tools (For Lab D and Browser Exploration)

MCP (Model Context Protocol) tools extend Junie with external capabilities. We'll configure these together during the workshop, but you can set them up ahead of time.

### In Air in IDEs

1. Open **Settings → AI → Air → MCP Servers → Edit MCPs**.
2. Add the following entries under `mcpServers` in the opened `mcp.json` (merge them with any entries you already use). Lab D only needs `context7`. Include `playwright` only for the optional MCP comparison.

```json
{
  "mcpServers": {
    "context7": { "command": "npx", "args": ["-y", "@upstash/context7-mcp"] },
    "playwright": { "command": "npx", "args": ["-y", "@playwright/mcp"] }
  }
}
```

3. Save, reload **Your servers** on the settings page, and make sure the servers you need are enabled. Click **OK** and start a **new local Junie session**.

See [Configure MCP servers in Air](https://www.jetbrains.com/help/air/air-in-ides-extend-agent-capabilities.html). Mini-Lab F uses the local Playwright CLI and does not require the Playwright MCP server.

### Prerequisites for MCP

- **Node.js 18+** is required for `npx` to work
- **Playwright** (for the demo): `npx playwright install chromium`

### In the CLI

Run `junie` in the project directory and use `/mcp` to open the MCP setup assistant. Project MCP configuration lives in `.junie/mcp/mcp.json`; user-level configuration lives in `~/.junie/mcp/mcp.json`.

### Playwright Note

For repeatable Playwright test generation, the workshop demonstrates a Skill plus local Playwright CLI. Playwright MCP remains useful for interactive browser exploration.

### Verify MCP Setup

- [ ] Node.js 18+ is installed (`node --version`)
- [ ] MCP configuration is saved in the IDE
- [ ] Optional: `/mcp` in Junie CLI can see the project MCP configuration

---

## 5. Lab Source Code

Clone the training repository:

```bash
git clone https://github.com/kousen/junie-training.git
cd junie-training
```

Each lab is in its own directory under `labs/` with a `README.md` that renders automatically on GitHub.

### Language-Specific Setup

**Java (Lab A):**
- Java 21+ JDK installed
- IntelliJ should detect the Gradle/Maven project automatically

**Python (Lab B):**
- Python 3.8+ installed
- PyCharm should detect the project and offer to create a virtual environment

**React/TypeScript (Lab C):**
```bash
cd labs/labC-web-ts-forms
npm install
```

- [ ] Repository cloned
- [ ] Language runtimes installed for your chosen labs

---

## 6. Credit Conservation (Read This)

Junie usage draws on AI Credits (1 Credit = $1 USD of LLM usage) unless you use BYOK or a
local runtime. To make a subscription last through a 4-hour workshop:

- **Prefer one complete prompt** over many small ones — every lab ships a plan-first full
  prompt for exactly this reason. Re-running the same feature repeatedly burns credits fast.
- **Use Ask/Plan mode for exploration.** Reading and planning is cheaper than generating
  and regenerating code.
- **Pick the model intentionally** with `/model`. The picker shows each model's input/output
  price per million tokens and flags ones that consume several times the default's credits —
  the JetBrains AI default is an intentionally low-cost model, so reserve premium models for
  the hardest tasks.
- **Lower the effort with `/effort`** for routine work. Effort trades reasoning depth for
  cost and speed; high effort is worth it only on genuinely hard tasks.
- **Check `/usage`** periodically — it shows your license, remaining AI Credits, and session
  token usage.
- **For heavy practice, use BYOK or a local runtime** (Ollama / LM Studio / LiteLLM) so the
  practice does not consume JetBrains credits.
- **Code completion / Next Edit suggestions are free** and do not draw from your quota.

---

## 7. Live-Demo Fallback Plan

The two demos most likely to fail live depend on the network *and* the Junie service:

| Demo | Failure risk | Fallback |
|------|--------------|----------|
| CI/CD `@junie-agent` on a PR | Action queue, secrets, network | Have a **pre-recorded screen capture** ready; show a completed PR from a previous run |
| Remote mode (`/remote` + phone) | Tunnel/service, machine sleep | Pre-recorded clip; or show the browser UI on the same laptop |
| MCP (context7) | `npx` download, network | Pre-run `npx -y @upstash/context7-mcp` once before class to warm the cache; have a screenshot of a successful tool call |
| Credits exhausted mid-class | Quota | Switch to **BYOK** or a **local model** via `/model`; keep a backup provider key handy |

General safety net: keep a clean clone of this repo with the labs already at a known-good
state so you can reset quickly if a live edit goes sideways.

---

## 8. Air in the Walkthroughs (Instructor)

Use Air for the IDE steps in the labs. Open the lab inside the IDE before creating the Junie
session and keep it local. An optional comparison is to start Junie CLI at the same project
root, then run a read-only task or invoke the Lab F Skill. Both can read the project
`.junie/` files. Check each surface's authorization and MCP configuration independently;
do not assume that settings or sessions transfer between Air and the CLI.

---

## Setup Checklist Summary

| Item | Required? | Status |
|------|-----------|--------|
| Current JetBrains IDE | Yes | [ ] |
| Junie starts a local session in Air | Yes | [ ] |
| Junie Lite, JetBrains AI credits, or supported provider authorization in Air | Yes | [ ] |
| Junie CLI | Recommended | [ ] |
| Cursor/Codex/Claude/Antigravity | Instructor comparison only | [ ] |
| Air in IDEs | Bundled on 2026.3; Marketplace on 2026.2 | [ ] |
| Node.js 18+ (for MCP) | For Labs D/Demo | [ ] |
| Playwright browsers | For Mini-Lab F | [ ] |
| Java 21+ | For Lab A | [ ] |
| Python 3.8+ | For Lab B | [ ] |
| Training repo cloned | Yes | [ ] |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Junie not available in Air | Verify you are in Air, install or enable **Air in IDEs** on 2026.2, or update the IDE. Do not install the retired Junie plugin. |
| "No AI subscription" error | Check JetBrains account at [account.jetbrains.com](https://account.jetbrains.com) |
| CLI `command not found` | Restart your terminal, or check `~/.local/bin` is in your PATH |
| MCP tools not loading | Verify Node.js 18+ with `node --version`, check mcp.json syntax |
| Slow or no response | Check your AI Credits balance, use `/usage`, switch models, or use BYOK |

---

**Questions?** Reach out to the instructor before the workshop so we can troubleshoot together.
