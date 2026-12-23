# Ory Agent Plugin: Claude Code

Security and developer experience for [Claude Code](https://docs.anthropic.com/en/docs/claude-code), powered by [Ory](https://ory.com).

Claude runs real actions on your machine — editing files, running shell commands, calling APIs. This plugin gives those actions an identity, a permission check, and an audit trail.

One command installs two independent halves:

- **Developer experience** — the Ory skill catalog, slash commands, the local Ory dev stack, an MCP server, and activity logging. No account, no keys, nothing to configure: it works the moment it's installed.
- **Ory Agent Security** — browser sign-in, brokered permission checks before tool calls, and the delegation trail. Opt-in connection details from the [Ory Console](https://console.ory.sh) switch it on, and it takes nothing away from the half above. See [Connect to Ory Agent Security](#connect-to-ory-agent-security).

## What you'll need

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code), installed and signed in
<!-- BEGIN GENERATED requirements -->
- Node.js **22 or newer**
- [Docker](https://docs.docker.com/get-docker/) — only if you want to run Ory locally
- macOS or Linux (Windows works via WSL2)
<!-- END GENERATED requirements -->

## Get started

Run one command:

```bash
npx -y -p @ory/claude-code ory-claude install
```

Confirm everything landed with:

```bash
npx -y -p @ory/claude-code ory-claude status
```

`status` is your one-stop check: what's configured, who's signed in, which tools are covered by permissions, and recent activity. Until you connect Agent Security, the identity and permission rows say so and name what's missing.

> Prefer to install from inside Claude Code? Run `/plugin marketplace add ory/claude-plugins` then `/plugin install ory-agent-plugin@ory`. That registers the plugin the same way, with Agent Security not connected.

## Skills and commands

Installing the plugin drops the full Ory playbook catalog into Claude Code. **Skills** are model-invoked — just say what you want in plain language and the matching one takes over (or name it directly, e.g. `/project:ory-auth-setup`).

| Skill | What it does for you |
|---|---|
| `ory-auth-setup` | Adds a complete auth system to your app — login, registration, recovery, verification, settings — on [Ory Elements](https://github.com/ory/elements) |
| `ory-login-flow` | Builds just the pages, wired to Ory's self-service flows |
| `ory-social-login` | "Sign in with…" for Google, GitHub, Apple, Microsoft, Discord, Slack, GitLab, Facebook |
| `ory-local-dev` | Develops and tests login/permission flows against a local Ory — no project, no account, offline |
| `ory-permissions-onboarding` | Walks a fresh install from observe mode to enforced per-tool permissions without getting blocked |
| `ory-build-agent` | Drops `@ory/argus` into an agent *you* own — Claude Agent SDK, OpenAI Agents, Mastra, Vercel AI, LangGraph/PydanticAI |
| `ory-deploy-agent` | Builds and deploys the canonical Claude Agent SDK agent through Agent Security with a generated runtime credential and Docker Compose |
| `ory-deploy-openai-e2b` | Builds and deploys a Python OpenAI Agents application on E2B with an immutable template and generated Talos runtime credential |
| `ory-build-integration` | Wires Ory into your app: Action webhooks, JWT validation at a gateway, live event streams |
| `ory-contribute-integration` | Authors and submits an integration to the public `ory/integrates` registry |
| `ory-e2b-sandbox` | Scaffolds an E2B sandbox template that boots with this plugin preinstalled |
| `ory-temporal-worker` | Scaffolds a Temporal TypeScript worker where every Activity is authenticated, authorized, and audited |

**Slash commands** run the local stack directly:

| Command | What it does |
|---|---|
| `/ory-agent-plugin:local-up` | Starts a local Ory (Identities, OAuth2, Permissions) in Docker and seeds a test user — it prints the email + password to sign in with |
| `/ory-agent-plugin:local-down` | Stops it, keeping your data volumes |
| `/ory-agent-plugin:temporal-up` | Starts a local Temporal dev server for the `ory-temporal-worker` scaffold |
| `/ory-agent-plugin:update` | Updates the Ory plugin to its latest release, keeping your configuration |

The local stack runs entirely on your laptop: Ory APIs at `http://localhost:4000`, a login UI on `:4455` (not `:3000`, to dodge Next.js port clashes), and the Ory Console on `:4100`.

A built-in **Ory MCP server** rounds it out — Claude can manage identities, projects, and permissions straight from chat.

So: ask Claude *"add Ory login to this app"* and it scaffolds the pages, starts a local Ory, and wires them together.

## What you get

Out of the box, every tool Claude runs produces a privacy-safe structured activity event in the unified local log.

Once you connect to Ory Agent Security, two more things happen automatically:

- **Who's driving.** You sign in once in your browser; Claude (and any sub-agents it spawns) each get their own identity. No tokens to copy around, and the "who acted on whose behalf" trail stays queryable later.
- **What it's allowed to do.** Before a tool runs, Ory checks whether it's permitted. It starts in **observe mode** — nothing is blocked, you just *see* what would be — so it never gets in your way on day one.

If Ory is ever unreachable, the plugin gets out of the way and lets Claude keep working — so it can't lock you out.

**MCP servers.** Claude Code names MCP tools `mcp__<server>__<tool>`, so each call is checked against both the server and the tool. The plugin reports the name Claude Code uses, and Ory Agent Security matches it to the MCP server it was configured for. For a server configured in the managed `managed-mcp.json`, the project `.mcp.json`, `~/.claude.json` (user or per-project servers), or an installed plugin's `.mcp.json` or `plugin.json` (`mcp__plugin_<plugin>_<server>__<tool>`), the plugin also sends hashed fingerprints of its launch command or URL, so a well-known server is recognized even under a custom name such as `gh`. Servers passed with `--mcp-config` are not visible to hooks and are matched by name only. Because Agent Security never lets a name override a fingerprint, a custom server named after a well-known one is governed as uncatalogued. Only each server's `command`, `args`, and `url` are read, and only their hashes are sent; `env` and `headers` are never read. claude.ai connectors (`mcp__claude_ai_<Name>__<tool>`) and Claude Desktop Cowork connectors named by UUID are matched on the service side from their name and tool. A server Agent Security cannot identify falls under its Uncatalogued servers level. `ReadMcpResourceTool` and `ListMcpResourcesTool` calls that name a server are checked against that server as well as the native tool, so a disabled or No access server's resources cannot be read; listing resources across every server is checked as the native tool only.

### See what's happening

Everything the plugin does is observable out of the box:

- **Activity log.** Privacy-safe activity is always appended to `~/.config/ory-agent-plugins/claude-code/ory-agent-debug.log`. View events, decisions, and errors live with:

  ```bash
  npx -y -p @ory/claude-code ory-claude watch
  ```

  Set `ORY_AGENT_LOG_FILE` to override the path; set it empty to disable file persistence.
- **Live debug.** Launch Claude Code with `ORY_AGENT_DEBUG=true` to add verbose local diagnostics, including raw shell commands, to the watched log and stderr. Secrets are recursively redacted; pass `watch --json` for NDJSON.

### Ready to enforce?

Once connected, the deny posture lives on the Ory project: when the observe-mode activity looks right, an admin promotes it to **enforce** in the **Ory Console** (Agent Security). Every session reads that posture live, so nothing has to be reinstalled.

```bash
npx -y -p @ory/claude-code ory-claude permissions   # native allowed/blocked state and live mode
```

Then a denied tool is actually blocked and Claude shows why.

## Connect to Ory Agent Security

<!-- BEGIN GENERATED connect -->
Copy the connection details from the [Ory Console](https://console.ory.sh) under **Agent Security**:

| Value | Flag | Environment variable |
|---|---|---|
| Project URL | `--project-url` | `ORY_PROJECT_URL` |
| Agent Security URL | `--agent-security-url` | `ORY_AGENT_SECURITY_URL` |
| Sign-in client id override (default `ory-agent-security-login`) | `--oauth2-client-id` | `ORY_OAUTH2_CLIENT_ID` |

```bash
npx -y -p @ory/claude-code ory-claude configure \
  --project-url https://<slug>.projects.oryapis.com \
  --agent-security-url https://agents.console.ory.com
```

`install` accepts the same flags, so you can register the plugin **and** connect in one shot (`install --project-url <URL> --agent-security-url <URL>`). The login client defaults to `ory-agent-security-login`; custom deployments can override it with `--oauth2-client-id`. Existing configurations fall back to the project URL when the Agent Security URL is unset. To turn sign-in and checks back off later, use `configure --disconnect`.

**Ory Network or OEL.** Either works. For an Ory Network project the URL is `https://<slug>.projects.oryapis.com`; for a self-hosted **Ory Enterprise License** deployment, point `--project-url` at that deployment's base URL and use the sign-in client id from its Agent Security configuration. Everything downstream — sign-in, checks, delegation — is identical.

**There is nothing else for you to create.** The sign-in client, permission model, native-tool blocks, MCP server access, and observe/enforce posture are provisioned in the Console by someone with project access. At session start the plugin loads or enrolls Claude's Talos runtime credential in the OS credential store; tool paths only read it. Installing needs no workspace privilege.

When a session needs a user identity, the plugin starts sign-in. In OpenCode this happens on your first prompt. If sign-in fails or times out, the session continues without a user identity.

A project URL configured with this plugin applies only to this coding tool. Configure each tool explicitly, including after upgrading from a shared configuration. Tools connected to the same project and OAuth client reuse your sign-in. Each enrolls its own agent. Environment variables take precedence. Running headless with an OAuth2 access token already? Set `ORY_USER_OAUTH2_TOKEN` and the browser step is skipped entirely.
<!-- END GENERATED connect -->

## Commands

```
ory-claude install | uninstall        Install (add --project-url to also connect Agent Security) / remove
ory-claude status                     Show configuration, identities, native tool access, recent activity
ory-claude permissions <cmd>          status  (read-only; blocks + posture live in the Ory Console)
ory-claude configure <flags>          Connect a project (--project-url) or --disconnect
ory-claude agent <status|unregister>  Inspect runtime status / clear legacy OAuth state
ory-claude local <up|down|status|…>   Run / manage a local Ory in Docker
ory-claude version                    Print plugin, core, and Node versions (--json for machine-readable)
```

All prefixed with `npx -y -p @ory/claude-code`.

## Troubleshooting

- **`local-up` fails** — <!-- BEGIN GENERATED local-stack-ports -->make sure Docker is running and ports `4000`, `4100`, and `4455` are free.<!-- END GENERATED local-stack-ports -->
- **Browser sign-in loops** (after connecting) — confirm the reserved login client has all four documented loopback redirect URIs; `agent unregister` only clears legacy agent OAuth state.
- **Running an older CLI than expected** — `npx -p @ory/claude-code` (no version pin) reuses a previously-downloaded copy instead of re-resolving to the latest. The install banner prints the running version; confirm it with `npx -y -p @ory/claude-code ory-claude version`. To force the current release, clear the cache and reinstall: `rm -rf ~/.npm/_npx` then `npx -y -p @ory/claude-code ory-claude install`. Pinning an exact version (`@ory/claude-code@<version>`) also bypasses the cached copy.
- **Hooks stuck on an old version** — run `/plugin marketplace update ory` inside Claude Code, or re-run the installer.

## Learn more

<!-- BEGIN GENERATED ory-links -->
- [Ory documentation](https://www.ory.com/docs/) · [Ory Console](https://console.ory.sh) · [Ory Elements](https://github.com/ory/elements)
<!-- END GENERATED ory-links -->
- [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code)

## License

Apache-2.0
