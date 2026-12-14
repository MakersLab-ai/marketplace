<!--
  GENERATED — do not edit here.

  The source of truth for this plugin is resources/mcp-plugin/ in the private
  MakersLab-ai/cambuildr repository, so it changes in the same pull request as
  the MCP server it documents and cannot drift from it. A release job in that
  repository publishes this copy; edits made here are overwritten.
-->

# Cambuildr Plugin

Manage your [Cambuildr](https://cambuildr.com/) tenant — landing pages, campaign emails, automated (triggered) emails, workflows, target audiences, tags, the media library, supporters and custom dashboards — directly from Claude.

## What this plugin does

- **Read**: list and inspect landing pages, campaign mails, triggered mails, workflows, target audiences, tags, custom fields, media library items and people records — including a variant's body content and its saved version history, a target audience's saved versions, mail senders, a person's action/UTM history, and the EU compliance overview (orientation, not legal advice).
- **Write**: create and update landing pages, campaign mails, triggered mails, target audiences and workflows. Bind trigger actions. Set workflow start conditions and graphs. Author externally hosted HTML landing pages and their signup forms. Add media library items. Set a campaign mail or trigger variant's subject, preheader, reply-to and sender directly. Duplicate content, add a variant to a landing page or mail (a copy of an existing one, e.g. for an A/B test), restore a saved version (also of a target audience's rules), and send a test mail.
- **Dashboards** (when custom dashboards are enabled): list, read, create and rename dashboards, replace their widget layout, and run any dashboard datasource ad hoc with `query-datasource` for structured analytics without building a dashboard.
- **AI content**: fill the body of a landing page or email, the rules of a target audience, or the graph of a workflow with natural-language instructions via `instruct-assistant`. The commands always follow a `create-*` call with `instruct-assistant`, so you never end up with an empty entity. Runs longer than about 40 seconds return a `run_id` to poll with `get-assistant-run` instead of blocking.

Three things in Cambuildr are easy to confuse:

- **Campaign mail** ("Campaign Emails" in the admin UI) — a scheduled broadcast to a target audience.
- **Triggered mail** ("Automated Emails") — one email sent when one bound event fires, with an optional delay.
- **Workflow** ("Automations") — a multi-step graph: send, tag, wait, branch, call a webhook.

## Tool names are kebab-case

The server derives every tool name from its class name in kebab-case: `list-target-audiences`, `instruct-assistant`, `set-workflow-graph`. There are no PascalCase names. Read the `cambuildr://tools` resource when you are unsure — it is authoritative for the tenant you are connected to.

The server exposes **61 tools, 5 prompts and 6 resources**.

## Installation

**Claude Code:**

```
/plugin marketplace add MakersLab-ai/marketplace
/plugin install cambuildr@makerslab-ai
/cambuildr:connect
```

**Claude apps (chat, Desktop, Cowork; paid plans):** open **Customize → Plugins**, click **Add → Add marketplace**, enter `MakersLab-ai/marketplace`, and install the Cambuildr plugin. Then run `/cambuildr:connect`, or add the connector yourself under **Customize → Connectors**. A plugin added in the Claude apps syncs to Claude Code when you sign in with the same account.

`/cambuildr:connect` asks for your tenant and wires up the connector — a slug (`acme`), a host, or a full URL all work. Your Cambuildr admin also shows the exact MCP server URL and per-client setup steps at **`/admin/settings/mcp`**, if you would rather add the connection by hand in your client's own settings.

### Updates

Both paths update through `/plugin marketplace update` then `/plugin update`. Not a silent auto-update: the catalog is re-read only when you ask.

### Claude Desktop (`.mcpb`)

Out of scope. The `.mcpb` bundle format is stdio-only and cannot express a remote OAuth-authenticated HTTP server, which is what the Cambuildr MCP endpoint is. Add the plugin through **Customize → Plugins** instead, as above.

## Components

### MCP connector: `cambuildr` (remote HTTP)

Talks to your tenant's `/mcp` endpoint over HTTP. The plugin carries no connector of its own — one fixed URL cannot serve every tenant — so `/cambuildr:connect` adds it for you. **Authentication:** OAuth 2.1 (RFC 8414 discovery). On the first tool call your browser opens, you log into Cambuildr, and you are connected — no API key in any config file.

The server must be named exactly `cambuildr`; the skill and the commands address it by that name.

### Skill: `cambuildr`

The accurate tool reference, the create-then-`instruct-assistant` rule, the capability matrix per entity type, the trigger-action binding sequence, workflows, hosted pages and the media library.

### Commands

- `/cambuildr:connect` — add the connector for your tenant (automatic in Claude Code, guided in the Claude apps) and verify it.
- `/cambuildr:init` — verify an existing connection and show what you can do next.
- `/cambuildr:create-landing-page [name]` — scaffold a landing page and populate it.
- `/cambuildr:create-mail [campaign|triggered] [name]` — scaffold an email and populate it.
- `/cambuildr:create-workflow [name]` — scaffold an automation, set its start condition and graph, then activate it.

### Server-side prompts

The same guided workflows also ship on the server as MCP prompts, so they reach any MCP client, not only ones that can install this plugin. Prefer them when one matches the request:

`build-landing-page-workflow`, `build-automated-mail-workflow`, `build-target-audience-workflow`, `build-workflow-automation`, `audit-tenant-content`.

### Server-side resources

| Resource | URI |
|---|---|
| Tool catalog (authoritative wire names) | `cambuildr://tools` |
| Tenant profile (flags, languages, base URL) | `cambuildr://tenant` |
| Trigger action catalog | `cambuildr://trigger-actions` |
| Workflow building blocks | `cambuildr://workflows/{workflow_id}/building-blocks` |
| Dashboard datasource catalog (keys, params, limits) | `cambuildr://dashboards/datasources` |
| Dashboard layout schema | `cambuildr://dashboards/schema` |

## Tenant prerequisites

| Requirement | Gates |
|---|---|
| MCP access at `/admin/settings/mcp` set to **Read only** or **Read and write** | The MCP server itself. While it is **Off** (the default) there is no endpoint. |
| MCP access set to **Read and write** | Every write tool. On **Read only** only the read tools are registered. |
| AI opt-in for the customer | `instruct-assistant` and `get-assistant-run`. Without it both are **absent** while everything else works. `check-landing-page`, `check-campaign-mail` and `check-triggered-mail` need the opt-in too, plus their own `ai_page_check` feature flag — missing means one of those two is off. |
| Feature flag `custom_dashboards` | The dashboard tools and the two dashboard resources. Without it they are absent. |
| Feature flag `compliance_overview` | `get-compliance-overview`. Without it the tool is absent. |
| Per-tool toggles at `/admin/settings/mcp` | Individual tools. A disabled tool is not registered. |

`instruct-assistant` also needs AI credit; an exhausted balance returns an error asking for a top-up.

If you do not have access to those settings, ask your Cambuildr account admin.

## Capability matrix

`instruct-assistant` builds different blocks depending on the entity type:

| Block | Landing page | Campaign mail | Triggered mail |
|---|:---:|:---:|:---:|
| Text, headings, images, buttons, video, dividers, lists, menus, HTML | Yes | Yes | Yes |
| Signup form (multi-field, opt-in, multi-step) | Yes | No | No |
| Donation block (preset amounts, anonymous, tax-deduction) | Yes | No | No |
| Purchase block (Stripe) | Yes | No | No |
| Countdown timer | Yes | No | No |
| Survey — POLL (multiple choice) | Yes | Yes | Yes |
| Survey — SENTIMENT / MULTI_SWIPE / VERIFIED_VOTING | Yes | No | No |
| Progress bar (signups / donations / group) | Yes | No | No |
| Event / Commitment / UGC teasers | Yes | No | No |
| Share buttons (mail, Facebook, X, LinkedIn, WhatsApp, Telegram, Threads, Bluesky) | Yes | Yes | Yes |
| Merge tags `{{ var:firstname }}`, custom fields, action placeholders | No | Yes | Yes (plus action context) |

Ask for a landing-page-only block inside an email and the skill will steer you to put it on a landing page and link to it from the email.

Two entity types have no blocks at all: a **target audience** is filter rules, and a **workflow** is a node graph. `instruct-assistant` writes both from natural language.

## Workflow notes

- **Two-step creation.** `create-landing-page`, `create-campaign-mail`, `create-trigger`, `create-target-audience` and `create-workflow` return an empty entity. The commands follow up with `instruct-assistant`. If you call the tools directly, do the same. `create-content-variant` is different: it returns a copy of an existing variant, which you change with `instruct-assistant` and the returned `variant_id` (or `set-hosted-landing-page-content` on an AI-hosted page); the AI-hosted landing page tools take complete HTML up front.
- **Bind triggers to internal actions.** `create-trigger` takes a name; `list-trigger-actions` gives the dotted `name.context` keys (`signed-up.campaign`, `donated.donation`, `has-birthday.database`); `set-trigger-action` binds one, to any landing page, to several chosen pages (`source_ids`) or to every page of a campaign (`campaign_id`). A free-text action name requires an explicit `is_internal_action: false` and means an external webhook that no internal Cambuildr event fires.
- **Target audiences start empty.** `create-target-audience` returns a group matching nobody. The `instruct-assistant` follow-up that writes its rules is mandatory, not optional.
- **Triggered mails resolve their variant.** `instruct-assistant` no longer needs an explicit `variant_id`; the first variant is used.
- **Workflow graphs are full replaces.** `set-workflow-graph` takes the complete node and edge lists every time. Read the current graph with `get-workflow` and edit that.
- **A delete-person workflow cannot be self-activated.** `update-workflow active=true` on a graph containing a `delete_person` action returns a refusal saying review was requested; only Cambuildr can switch it on.
- **Campaign mail state.** New campaign mails sit in `EDITING`. Advancing to `READY`, which schedules the send, is a manual step in the admin UI.
- **Triggers and workflows stay inactive** until you flip `active=true`, which the commands do after the content is populated.
- **Dashboard layouts are full replaces.** `set-dashboard-layout` takes the complete document every time; read it with `get-dashboard` and edit that. `update-dashboard` changes only the name and description and never touches the widgets. Widgets are account-wide unless they carry a `campaign_id`.
- **Hosted landing pages are experimental.** They are raw-HTML pages with no editor, and none of the custom blocks apply to them. Call `get-hosted-landing-page-contract` before authoring one.

## Troubleshooting

- **No `cambuildr` tools at all.** The connector is not set up — run `/cambuildr:connect`. Your Cambuildr admin's **Settings → MCP** page shows the exact server URL and per-client setup steps for this tenant if you would rather connect by hand.
- **`instruct-assistant` is missing but everything else works.** The tenant has not opted in to the AI assistant. That is a tenant setting, not a connection fault, and it removes `instruct-assistant` and `get-assistant-run` — not just the one tool. Ask your Cambuildr account admin to opt in, or do the content work in the admin UI. `check-landing-page` can be missing for a related but separate reason: it needs the same opt-in **plus** its own `ai_page_check` feature flag, so it can be absent even when `instruct-assistant` is present.
- **New tools are missing even though the plugin/skill says they exist.** If this tenant previously saved a custom tool selection at `/admin/settings/mcp`, that created an explicit allow-list — newly added tools stay off for that tenant until someone enables them there, even though they work for every other tenant. Check `cambuildr://tools` against this doc; if a documented tool is absent and none of the other gates explain it, this is almost certainly why.
- **"AI credits exhausted."** Top up the tenant's AI credit balance. Retrying does not help.
- **Only read tools are present.** MCP access is set to **Read only** at `/admin/settings/mcp`; an account admin can switch it to **Read and write**.
- **One specific tool is missing.** It is toggled off at `/admin/settings/mcp`.
- **The endpoint answers "Not found".** MCP access is **Off** for the tenant; an account admin switches it on at `/admin/settings/mcp`.
- **Connected to the wrong tenant.** Re-run `/cambuildr:connect`; in Claude Code remove the old server first with `claude mcp remove cambuildr`, in a Claude app remove the connector in **Customize → Connectors**.
- **No browser opened on the first tool call.** In Claude Code, restart so it re-reads the MCP config; in a Claude app, re-open the connector in **Customize → Connectors** and click **Connect**.
- **My trigger is not firing.** Check `get-trigger`. It needs both `active: true` **and** an internal action binding. A trigger whose action came from free text is an external webhook binding and no Cambuildr event will fire it — rebind it with `set-trigger-action`.
- **My target audience matches nobody.** It was created without rules. Run `instruct-assistant` with `entity_type: target_audience`, then re-read the count with `get-target-audience`.
- **My workflow does nothing.** It needs a start condition (`set-workflow-start-condition`), a published graph (`set-workflow-graph`), and `active=true`.
- **A tool name is rejected.** Names are kebab-case. Read `cambuildr://tools` for the exact spellings.
- **`instruct-assistant` returned `{status: "running", run_status: "pending"|"running", run_id, poll_with: "get-assistant-run"}` instead of the usual result.** The run is taking longer than the ~40 second wait — this is not a failure. Poll `get-assistant-run(run_id)` until `status` is `completed` or `failed`, or re-call `instruct-assistant` with the exact same `idempotency_key` and arguments — that works even if AI credits have since run out. Always pass an `idempotency_key` so a retry can never apply the same edit twice. If the run ends `failed`, that key stays failed forever; retry with a new `idempotency_key`.
- **`send-test-mail` rejects the recipient I asked for.** Test sends only go to the token owner or another admin user of the tenant — never an arbitrary address. Omit `recipients` to send to yourself. At most 5 recipients per call and 10 test mails per hour per user.
- **`send-test-mail` on a campaign mail says the variant is not ready.** Wait for the background re-validation the last edit triggered: re-read `get-campaign-mail` and check the variant's `ready_to_send` before sending a test.
