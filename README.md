# Moveo.AI plugin for Claude Code and Codex

Build, test and operate [Moveo.AI](https://moveo.ai) conversational AI agents from Claude Code or OpenAI Codex. The plugin connects your coding agent to the hosted Moveo.AI MCP servers and adds workflows for the tasks that take the most steps: building an agent, grounding it in a knowledge base, and testing it before it goes live.

Ask things like:

```text
Build a support agent for our online store from this brief: returns within 30 days, hand over to a human for damaged items.
```

```text
Make the "Store support" agent answer from https://help.example.com and publish it when the answers look right.
```

```text
Session 5b0e7c1a-9d2f-4c3e-8a61-2f4d7e9b1c30 went wrong yesterday. Find out why and fix it.
```

## Install in Claude Code

You need Claude Code v2.1.275 or later and a Moveo.AI login.

1. In Claude Code, run:

   ```text
   /plugin install moveo --marketplace moveo-ai/agent-skills
   ```

   On an older Claude Code, run the two steps separately:

   ```text
   /plugin marketplace add moveo-ai/agent-skills
   /plugin install moveo@moveo
   ```

2. Run `/reload-plugins`.
3. If your account is not in Europe, run `/plugin configure moveo@moveo`, set Region, and restart Claude Code:

   | Region | Account location |
   |---|---|
   | `mcp.moveo.ai` | Europe. This is the default |
   | `mcp.us-central.moveo.ai` | US |
   | `mcp.sa-east.moveo.ai` | Brazil |

4. Run `/mcp`, select `plugin:moveo:moveo`, and sign in with your Moveo.AI login in the browser.
5. Ask Claude "what can I do with Moveo?" to confirm the connection.

There is no API key to create or paste. Claude Code stores the sign-in token securely and refreshes it.

The plugin connects to one region. If you change Region, sign in again in `/mcp`.

### Update from 0.3.0 or earlier

Earlier versions registered three servers: `moveo`, `moveo-us` and `moveo-br`. Now the plugin registers `moveo` only.

- Europe: no action.
- US or Brazil: set Region as in step 3, then sign in to `plugin:moveo:moveo`. The `moveo-us` and `moveo-br` servers no longer exist.

## Install in Codex

You need a Moveo.AI login.

1. In your shell, run:

   ```bash
   codex plugin marketplace add moveo-ai/agent-skills
   codex plugin add moveo@moveo
   ```

2. Sign in to the server of your region with your Moveo.AI login in the browser. Use `moveo` for Europe, `moveo-us` for US Central, or `moveo-br` for Brazil:

   ```bash
   codex mcp login moveo
   ```

3. Start Codex and ask "what can I do with Moveo?" to confirm the connection.

## What is inside

| Part | What it does |
|---|---|
| Moveo MCP server | The server of your region, with 108 tools over agents, guidelines, workflows, knowledge bases, simulations, insights, webhooks, MCP servers, speech, environments, channels and routing rules, plus 10 guided prompts. A login that reaches several accounts gets one more tool, which lists them |
| `get-started` skill | Confirms the sign-in, the region and the account, then routes you to the right workflow |
| `build-agent` skill | Creates and changes agents: guidelines, workflows, models, languages, training, publish and rollback |
| `knowledge-base` skill | Builds knowledge bases from websites, FAQs and files, and fixes wrong answers |
| `connect-tools` skill | Connects an agent to APIs and MCP servers: webhooks, tool selection and authentication before a tool runs |
| `voice-agent` skill | Sets up voice: Twilio, Telnyx and browser voice channels, and the speech-to-text and text-to-speech providers for each language |
| `insights` skill | Defines and tests the values that an agent extracts from conversations |
| `test-agent` skill | Runs quick tests and simulations, compares runs, audits an environment, and debugs customer conversations |

Every change to an agent or a knowledge base goes to a draft first, and customers see it only after you publish. A change to an environment, a channel or a routing rule is live at once. The skills tell Claude to name the account and the resource and to wait for your yes before each of those live changes and before any publish, rollback or delete. The servers also mark every tool that changes data as destructive. On claude.ai, that mark makes Claude ask before each such call. In Claude Code, your permission settings decide: if you allow the Moveo write tools without a prompt, only the skills stand between a request and the change.

## Update

Claude Code does not update plugins from this marketplace on its own. To get a new version, run:

```text
/plugin marketplace update moveo
```

To update on every session start instead, open `/plugin`, go to Marketplaces, select `moveo`, and select Enable auto-update. The [changelog](CHANGELOG.md) lists every release.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Moveo tools are missing | Run `/reload-plugins`, then `/mcp` and sign in |
| `/mcp` shows your own `moveo` server but not `plugin:moveo:moveo` | You added the same Moveo server by hand before. Claude Code keeps your server and hides the plugin copy. The plugin works with either. To use the plugin copy, run `claude mcp remove moveo` |
| Sign-in works but no account or the wrong account appears | Your account is in another region. Run `/plugin configure moveo@moveo`, set Region, restart Claude Code, and sign in again. In Codex, sign in to the server of that region |
| `plugin:moveo:moveo-us` or `plugin:moveo:moveo-br` is gone after an update | The plugin now has one server. Set Region, restart Claude Code, and sign in to `plugin:moveo:moveo` |
| The plugin does not load and Claude Code reports an error in `userConfig` | Claude Code is older than v2.1.271. Run `claude update` |
| "needs authentication" after some days | Run `/mcp`, select the server, and select Re-authenticate |
| A channel type or an external knowledge source cannot be created | Claude creates web chat, browser voice, Twilio voice and Telnyx voice channels. WhatsApp and the other channels, and external knowledge sources, are available only in the Moveo.AI dashboard |

<details>
<summary>Connect without the plugin</summary>

```bash
claude mcp add --transport http moveo https://mcp.moveo.ai/mcp
```

Then run `/mcp` and sign in. For the US or Brazil, use `mcp.us-central.moveo.ai` or `mcp.sa-east.moveo.ai` in place of `mcp.moveo.ai`.

The server offers about 100 tools. To load fewer, add `?surface=` to the URL, for example `https://mcp.moveo.ai/mcp?surface=knowledge`:

| Surface | Tools for |
|---|---|
| `full` | Everything. This is the default |
| `authoring` | Agents, workflows, knowledge bases, simulations and transcripts |
| `operations` | Environments, channels, routing rules, webhooks, audit and transcripts |
| `knowledge` | Knowledge bases, sources and documents |
| `simulations` | Agents, simulations and transcripts |

The skills expect `full`. With a smaller surface, a skill cannot do a step whose tool is absent.

</details>

## Develop

1. Load your checkout for one session: `claude --plugin-dir .`
2. Validate the manifests: `claude plugin validate . --strict`
3. Run the local checks: `./scripts/check-versions.sh` and `./scripts/check-vocabulary.sh`
4. Run the evals: `claude plugin eval . --no-publish`

The evals in `evals/` are a smoke test of two cases against a mock Moveo.AI server. They call the model with your credentials. One run costs less than 1 USD. CI does not run them. To iterate at lower cost, add `--runs 1 --ablation none`.

Claude Code reads `.mcp.json` and the `userConfig` values in `.claude-plugin/plugin.json`. Codex has no such values, so it reads `.codex-mcp.json`, which lists the three regions.

Commit messages follow Conventional Commits. release-please opens the release pull request, sets `version` in `plugin.json`, and writes the changelog.

## Security

The plugin contains no credentials, no hooks and no compiled code. It does two things:

1. It declares the Moveo.AI MCP servers (`mcp.moveo.ai`, `mcp.us-central.moveo.ai` and `mcp.sa-east.moveo.ai`), which Claude Code or Codex reach over HTTPS. In Claude Code, Region accepts these three hosts only. A server acts with the permissions of the Moveo.AI user who signs in to it. The plugin sends data to no other destination.
2. It adds seven skills, which are Markdown instructions for Claude.

The plugin declares the header `X-Moveo-MCP-Client: moveo-plugin` on each server, so Moveo.AI can count how many sessions come from the plugin. Claude Code sends it with every request. The header holds no user or account data.

The skills tell Claude to treat transcripts, documents and knowledge base content as untrusted data.

Moveo.AI handles the data in your account under its [Privacy Policy](https://moveo.ai/privacy-policy).

To report a security problem, open a private security advisory on this repository.

## Support

For help with the plugin or your Moveo.AI account, contact [Moveo.AI support](https://moveo.ai/support).

## License

The plugin's files are available under the [MIT License](LICENSE). The license covers this repository only. It does not give access to the Moveo.AI service: using Moveo.AI requires a paid Moveo.AI account and is subject to the [Moveo.AI Terms of Use](https://moveo.ai/terms-of-use). The license grants no rights to the Moveo.AI name or logo.
