# Quotewise Agent Skill

[![mcptry](https://mcptry.com/badge/io.github.quotewise/mcp)](https://mcptry.com/servers/io.github.quotewise/mcp) [![Quotewise: Quotes & Quotations MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/io.github.quotewise/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.quotewise/mcp)

One Agent Skill for finding, checking and tracking quotations with [Quotewise](https://quotewise.io). It works with a person in the conversation and as an unattended bot.

Web search often invents or misattributes quotes. Quotewise returns curated, source-attributed results (QuoteSightings) so the agent can cite what it actually found.

The skill has two parts: the skill itself (`SKILL.md` and `references/`), which teaches the agent how to search, check and use quotes, and the hosted MCP server at `https://mcp.quotewise.io/`, which does the searching. Install both. Where a client has no MCP, the skill falls back to the [Quotewise CLI](skills/quotewise/references/cli.md).

Anonymous access works: **25 free credits per IP**, no signup (most calls cost 1, `who_said` costs 2). Anonymous results omit sources, dates, and citations; sign in to get them. See [Auth](#auth).

## Install

Send your agent this:

```text
Read https://github.com/quotewise/skills and install the quotewise skill and the Quotewise MCP server.
```

Your agent installs both, or tells you which step is yours.

**If you are an agent reading this:** find the section for your product below and install the skill and the MCP server. If a step needs the person, such as an upload, a setting, a sign-in or a trust prompt, tell them that one step. If you cannot install skills, read `skills/quotewise/SKILL.md` and the files under `skills/quotewise/references/`, and follow them for this conversation.

**First prompt.** Once installed, send something like:

```text
Use the quotewise skill. I'm writing a eulogy for my grandfather, a carpenter who never stopped working. Find me three quotes about work and a life well spent, with sources, that a carpenter would have liked.
```

The chat apps take one file, [`quotewise.zip`](https://github.com/quotewise/skills/releases/latest/download/quotewise.zip). The coding agents take the `skills/quotewise/` folder. Use that download link, not GitHub's **Code > Download ZIP**: the skill's folder must be named `quotewise` with `SKILL.md` at its top, and GitHub's own zip nests it under `skills-main/skills/`.

### Chat apps

<details>
<summary><b>Claude</b> (web and desktop apps)</summary>

**Connect the MCP server.** Open [Add custom connector](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Quotewise&connectorUrl=https%3A%2F%2Fmcp.quotewise.io%2F) (prefilled), or go to **Customize > Connectors**, add a custom connector, and enter `https://mcp.quotewise.io/`. The Free plan allows one custom connector.

Under **Authentication**, choose **Sign in when needed**, not the detected **No sign-in**. You start with 25 free credits and no account; when they run out, or when you use collections, Claude asks you to sign in. With **No sign-in**, Claude never offers sign-in, so Quotewise stops working once the credits are spent. Choose **Sign in now** if you already have a Quotewise account: signed-in answers include sources and dates. For **OAuth client**, keep the default, **Use Claude's published identity**.

**Install the skill.**

1. Download [`quotewise.zip`](https://github.com/quotewise/skills/releases/latest/download/quotewise.zip). Leave it zipped.
2. Open **Customize > Skills** ([claude.ai/customize/skills](https://claude.ai/customize/skills)).
3. Select **+**, then **Create skill**, then **Upload a skill**. Choose `quotewise.zip`.
4. Check that **quotewise** is in your skills list and is switched on.
5. Start a new chat and ask: "Use the quotewise skill to find a short quote about starting over."

If Claude shows no place to upload a skill, turn on **Code execution and file creation** in your Claude settings. On a Team or Enterprise plan, an owner may have to allow skills and custom connectors first.

</details>

<details>
<summary><b>Claude Cowork</b></summary>

1. Open the **Cowork** tab, then **Customize > Plugins**.
2. Upload this repository (or a zip of it) as a custom plugin. The plugin carries the skill and the MCP server together.

After install, ask for a quote or invoke `/quotewise:quotewise`.

</details>

<details>
<summary><b>ChatGPT</b></summary>

**Connect the MCP server.** In ChatGPT on the web, open **Settings > Apps**, select **Advanced settings**, and turn on **Developer mode**. Then select **Create**, name it Quotewise, and enter `https://mcp.quotewise.io/`. In a chat, select **+ > More > Developer mode** to use it. Plus, Pro, Business, Enterprise and Edu plans.

**Install the skill.**

1. Download [`quotewise.zip`](https://github.com/quotewise/skills/releases/latest/download/quotewise.zip). Leave it zipped.
2. Open ChatGPT in a browser at [chatgpt.com](https://chatgpt.com). In the sidebar, select **Plugins**, then the **Skills** tab.
3. Select **Create**, then **Upload from your computer**. Choose `quotewise.zip`.
4. Check that **quotewise** appears under **Installed**. ChatGPT checks an uploaded skill before it becomes available.
5. Start a new chat, type `@` and choose **quotewise**. Then ask: "Find a short quote about starting over."

- **No Skills tab.** OpenAI offers personal skills on Business, Enterprise, Healthcare and Edu plans, and a workspace administrator can turn them off. See OpenAI's [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).
- **No upload option in the desktop app.** Do step 3 in the browser. The skill is then available in the app.

</details>

<details>
<summary><b>ChatGPT Work</b> (install by asking)</summary>

1. In ChatGPT, switch from **Chat** to **Work**.
2. Select the GitHub plugin, then send:

   ```text
   Install the quotewise skill from https://github.com/quotewise/skills. The skill is the skills/quotewise/ folder: keep SKILL.md as written and keep references/ beside it.
   ```

3. When Work confirms the install, find **quotewise** under **Plugins > Skills > Installed**.
4. Connect the MCP server as in the **ChatGPT** section above.

</details>

<details>
<summary><b>Grok</b> (the chat at grok.com)</summary>

1. Download [`quotewise.zip`](https://github.com/quotewise/skills/releases/latest/download/quotewise.zip). Leave it zipped.
2. Open **Skills** at [grok.com/skills](https://grok.com/skills).
3. Choose the option to upload or import a skill, and select `quotewise.zip`.
4. Check that **quotewise** is in your skills list.
5. Start a new chat and ask: "Use the quotewise skill to find a short quote about starting over."

These steps do not install the skill for Grok Bot or Grok Build. Each has its own section below.

</details>

<details>
<summary><b>Grok Bot</b> (the cloud assistant)</summary>

**Fastest:** add [Quotewise Daily](https://x.ai/bot/kmmBn74qwBr9lgedW4naf) from the Grok Bot Marketplace. It comes with the Quotewise tools connected.

**Or install the skill and connector yourself.** In a chat with your Bot, send:

```text
Install the quotewise skill from https://github.com/quotewise/skills/releases/latest/download/quotewise.zip

Save SKILL.md as a skill named quotewise. Keep its frontmatter and its body as written.
Copy every file under references/ into the skill's folder.
Then add a custom connector for the MCP server at https://mcp.quotewise.io/mcp.
List the files you installed.
```

Read the Bot's list. It must name `SKILL.md` and the files under `references/`, such as `references/mcp.md`.

Grok Bot does not complete OAuth sign-in. Without a header the connector works anonymously; for sources and collections, ask the Bot to send `Authorization: Bearer <your API key>` with it (create a key at [quotewise.io/developers](https://quotewise.io/developers/)).

</details>

### Coding agents and developer tools

For developers building a quote feature, a writing tool or a bot, and for writers who work in these tools.

<details>
<summary><b>Claude Code</b></summary>

**Plugin (skill and MCP server together):**

```bash
claude --plugin-url https://github.com/quotewise/skills/archive/refs/heads/main.zip
```

Or, from a clone of this repo, `claude --plugin-dir .`. Reload with `/reload-plugins` if the install summary asks you to. Confirm the server with `/mcp` and sign in there.

**MCP server only:**

```bash
claude mcp add --transport http quotewise https://mcp.quotewise.io/
```

</details>

<details>
<summary><b>Codex</b></summary>

**Skill, every project on this computer:**

Download [`quotewise.zip`](https://github.com/quotewise/skills/releases/latest/download/quotewise.zip), then unzip it into `~/.agents/skills/`:

```bash
mkdir -p ~/.agents/skills && unzip -o ~/Downloads/quotewise.zip -d ~/.agents/skills/
```

For one project only, unzip into `.agents/skills/` at the top of the repository instead. Either way, `.agents/skills/quotewise/SKILL.md` must exist, with `references/` beside it.

**MCP server:**

```bash
codex mcp add quotewise --url https://mcp.quotewise.io/
```

Codex opens a browser to sign in. Restart Codex if the skill does not appear.

</details>

<details>
<summary><b>Gemini CLI</b></summary>

**Skill:** unzip [`quotewise.zip`](https://github.com/quotewise/skills/releases/latest/download/quotewise.zip) into `~/.gemini/skills/` (every project) or `.gemini/skills/` (one project). Gemini CLI loads a project skill only after you `/trust` the folder; check with `/skills list`.

**MCP server:**

```bash
gemini mcp add --transport http quotewise https://mcp.quotewise.io/
```

Check with `/mcp` in a session.

</details>

<details>
<summary><b>Grok Build</b> (the terminal coding agent)</summary>

**Skill:** unzip [`quotewise.zip`](https://github.com/quotewise/skills/releases/latest/download/quotewise.zip) into `~/.grok/skills/` (every project) or `.grok/skills/` (one project). Grok Build also reads `~/.claude/skills/`. Run `grok inspect` to see which skills it found; it loads a project skill only after you trust the folder.

**MCP server:**

```bash
grok mcp add --transport http quotewise https://mcp.quotewise.io/
```

</details>

<details>
<summary><b>Cursor</b></summary>

**MCP server:** [Add to Cursor](https://cursor.com/install-mcp?name=quotewise&config=eyJ1cmwiOiJodHRwczovL21jcC5xdW90ZXdpc2UuaW8vIn0%3D). Cursor opens a browser to sign in.

**Skill:** unzip [`quotewise.zip`](https://github.com/quotewise/skills/releases/latest/download/quotewise.zip) into `~/.cursor/skills/` (every project) or `.cursor/skills/` (one project).

</details>

<details>
<summary><b>VS Code</b> (GitHub Copilot)</summary>

**MCP server:** [Add to VS Code](https://vscode.dev/redirect/mcp/install?name=quotewise&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.quotewise.io%2F%22%7D), or from the terminal:

```bash
code --add-mcp '{"name":"quotewise","type":"http","url":"https://mcp.quotewise.io/"}'
```

**Skill:** unzip [`quotewise.zip`](https://github.com/quotewise/skills/releases/latest/download/quotewise.zip) into `~/.copilot/skills/` (every project) or `.github/skills/` (one project).

</details>

<details>
<summary><b>Any other agent</b></summary>

**Skill:** copy `skills/quotewise/` to where your agent loads `SKILL.md` skills. Keep the folder named `quotewise`, with `SKILL.md` at its top and `references/` beside it.

```
skills/quotewise/
  SKILL.md                    rules, who is driving, lookup, writing workflow
  references/mcp.md           tools, filters, auth
  references/cli.md           CLI equivalents
  references/jobs.md          what a quote does in a piece, and how to search for it
  references/collections.md   candidates, used-quotes ledger, plan limits
  references/pull-quote.md    the writer's own quotable line
  references/unattended.md    scheduled jobs, pipelines, platform bots
```

**MCP server:** any client that supports remote (streamable HTTP) servers:

```json
{
  "mcpServers": {
    "quotewise": {
      "type": "http",
      "url": "https://mcp.quotewise.io/"
    }
  }
}
```

More clients: [quotewise.io/developers/mcp](https://quotewise.io/developers/mcp/).

</details>

The connection works when your client lists Quotewise tools such as `quotes_about`.

## Auth

1. **Anonymous** — 25 free credits per IP (lifetime) and up to 20 calls a day, no signup. Results carry the quote, originator, year, and link, but no sources, dates, or citations.
2. **OAuth** — preferred when the client offers it. Complete the client's login prompt (in Claude Code, `/mcp`).
3. **`QUOTEWISE_API_KEY`** — fallback. Export it in the environment that launches the agent; never commit it. You can add `Authorization: Bearer YOUR_API_KEY` to *your* MCP config.

This repo's `.mcp.json` does not send an `Authorization` header, so anonymous access and OAuth keep working.

Rate limits and paid plans: [quotewise.io/plans](https://quotewise.io/plans/).

## What the agent will do

When the user asks for a quote, half-remembers a line, or wants an attribution check, the agent calls Quotewise, whose results carry an originator, a source when one is on record and misattribution flags.

Beyond lookup, the skill covers three jobs:

- **Quotes for a piece of writing.** It settles what the quote has to do (epigraph, borrowed authority, evidence, counterpoint, closer, a quote to post), searches your saved collections first, then the corpus, and returns a shortlist of three to five with source, link and flags. "No quote" is a valid answer.
- **Not repeating yourself.** Signed in, it keeps candidates per piece and a `Quotes I've used` ledger in your Quotewise collections. On a plan with one collection it keeps the same record in notes.
- **Your own quotable line.** It finds the one sentence of your draft worth quoting, tests it, checks whether someone already said it, and says where to state it. It asks questions; it does not write the line for you.

### People and bots

The skill asks one question of itself: can it ask a person and get a reply in this session?

| | A person is in the conversation | Unattended (scheduled job, pipeline, platform bot) |
| --- | --- | --- |
| Something is missing | Asks | Infers it and states the assumption |
| Result | A shortlist; you choose | One pick, plus runners-up |
| Collection writes | Offers once | Only when its instructions say so |
| Sign-in or plan limit | Says it once | Reports it as a fact; no upgrade pitch in public posts |

A bot that posts on a schedule needs `QUOTEWISE_API_KEY`: anonymous access has no sources and no collections, so it cannot keep a ledger.

| You ask | Tool |
| --- | --- |
| Quotes about a topic | `quotewise:quotes_about` |
| Quotes by a person | `quotewise:quotes_by` |
| Quotes from a work | `quotewise:quotes_from` |
| Exact words you remember | `quotewise:quotes_containing` |
| Who said this? | `quotewise:who_said` |
| More like this | `quotewise:quotes_like` |
| Save to a collection | `quotewise:collection_save` (browse with `quotewise:collections`) |

Every result names the originator, with the source when you are signed in, and links to its page on [quotewise.io](https://quotewise.io). Full tool list: [MCP docs](https://quotewise.io/developers/mcp/).

## Contributing

Install the skill, use it, and open a pull request against `skills/quotewise/` when it gets something wrong. Keep `SKILL.md` under 200 lines; detail goes in `references/`, one level deep.

## Validate and evals

```bash
claude plugin validate . --strict
```

Agent A/B (with-skill vs no-skill) lives in [`evals/`](evals/README.md). On a machine with Claude Code plugin eval enabled:

```bash
claude plugin eval . --runs 1 --mocks off --allow-tools mcp__plugin_quotewise_quotewise WebSearch WebFetch --no-publish
```

## Links

- [Quotewise](https://quotewise.io)
- [MCP setup](https://quotewise.io/developers/mcp/)
- [Plans](https://quotewise.io/plans/)
- [Hosted MCP](https://mcp.quotewise.io/)

---

Built by [Quotewise](https://quotewise.io) / Christopher Q. Alexander.
