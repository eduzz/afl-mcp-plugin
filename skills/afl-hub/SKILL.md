---
name: afl-hub
description: >-
  Operate the Agents for Life (AFL) hub via its MCP server (`mcp__afl__*` tools):
  talk to AFL agents, read data connected to them (Jira, HubSpot, Notion,
  knowledge base, databases), write/act through them (create/edit records, with
  confirmation for destructive ops), manage your agents and skills (create/edit/delete,
  put an org agent in a group, enable/disable a skill on an agent, and share a personal
  agent with another person — invite, accept, change level, revoke), create/run/delete
  squads, delete data sources, groups, MCP connections and knowledge documents,
  create/read/edit/delete/run automations, and delegate a bigger setup to the
  configuration architect (start/poll/answer/approve a run, or drive it yourself on the
  client engine). Use
  whenever the user wants to ask/act through their AFL agents, search an AFL
  agent's knowledge base, look up or mutate Jira/HubSpot/Notion or database data
  that lives in AFL, create/edit an agent or a skill, create/trigger a squad,
  create/edit/switch off an automation, have AFL build a whole setup for them,
  or mentions "AFL", "Agents for
  Life", "hub", "meu agente"/"my agent", or an agent by name. Requires the `afl`
  MCP server configured (`claude mcp list` → afl ✔ Connected).
---

# AFL Hub — operating the MCP at maximum capability

The `afl` MCP server exposes AFL's capabilities as **tools**, plus MCP **resources**
(skill discovery — browse the platform skill catalog and an agent's enabled skills)
and MCP **prompts** (ready-made instructions to drive an agent to apply a skill).
**Everything runs in the context of a real AGENT you choose** (the service-agent
model): the chosen agent carries the organization, connected data sources, and OAuth
credentials used to execute. There is no generic/global execution — always pick an
agent first.

This skill answers **how to call** the hub. When the question is **what to create** —
should this be an agent, a skill, a data source, a knowledge document, a squad or a
web app, in which order, with which scope — that answer comes from
**`mcp__afl__planejar_estrutura`** (read-only; see **`afl-design`**), and you come back
here for the signatures.

## Golden workflow (always)

1. **`mcp__afl__list_agents`** (no args) → returns
   `{ agents: [{ id, name, description, capabilitySummary, dataSources }] }`.
   Optional filters, as on the "My agents" screen (AV-3033): `category`, `level`
   (`basico|pro|premium|gestao`) and `sort_by` (`recent` | `name`). Personal agents carry
   `level`/`category` when set. Org agents have neither, so a `category`/`level` filter
   EXCLUDES them and the response says so in `filtersApplied.organizationAgentsExcluded`
   — never read that as "no org agents".
2. **Pick the agent by what it is CONNECTED to, not by its name.** `dataSources`
   lists each connected source as `{ name, sourceType, allowAgentWrite }`, and Jira
   sources also carry `jiraProjects` — the project keys that source is scoped to.
   That is the field that answers "which agent can write in project LAB": a write
   outside a Jira source's project scope is **denied**, so guessing from the name
   costs a failed call. `description` and `capabilitySummary` are hints, not
   evidence — both are empty on plenty of org agents. When still ambiguous, ask.
3. Pass that agent's **`id`** as `agentId` to every other tool.

Never guess an `agentId`. If a call returns `agent not accessible`, the agent isn't
yours (or your token's org) — pick another from `list_agents`.

## Rules that make the first attempt fail

**Reading an error.** When AFL refuses a call (400, 404 for a resource, 409, 422) or reports an external provider outage
(503 with a code, e.g. Google Drive), the error text is **the sentence the service wrote for
you** — act on it as written. Internal failures (5xx without a code, network, timeout, and
401/403 between AFL services) keep the full technical message (`Service "X" error for
operation …`); that one is diagnosis, retry later or report it.

Short list, high cost. Every item below is a failure that actually happened in
production use — not a hypothetical. Read it before your first write call.

**1. Array arguments must be real arrays — never a JSON string.**
A parameter declared `array` in the schema expects `["a","b"]`, not `"[\"a\",\"b\"]"`.
Serializing it as text is the single most common failure in this hub. The server now
coerces the common shapes, but coercion is a safety net, not a contract: for
parameters that decide **scope** (a search filter) or that **replace a whole set**
(labels on an update, attendees on a calendar update, rows of a spreadsheet write),
an unreadable value is **rejected instead of guessed** — deliberately, because
silently dropping a filter returns the *wrong, larger* result set and silently
emptying a set *deletes* what was there. Send the array.

**2. Read `data.url` — do not parse the text marker.**
Every file-producing tool returns a display marker in `message`
(`[AFL_FILE_URL:<url>|<name>]`) **and** a structured `data` carrying the canonical
**`data.url`** (plus `filename`/`format`). Use `data.url`. The marker's
`<url>|<name>` shape is a trap: both halves look plausible and picking the wrong one
fails silently — which is exactly how a reported bug produced a filename where a URL
belonged. Some tools also keep legacy aliases (`imageUrl`, `file_url`); they are kept
for compatibility, `url` is the contract.

**3. Some tools answer before the work is done.**
`execute_in_background` obviously, but also `criar_app_web` and `editar_app_web`, which
**are hub tools now** (`tools:write`, since 2026-08-07). They validate the contract
synchronously — a refusal comes back whole, with the full list of problems — and then
dispatch the page write, which takes minutes, returning
`{ "dispatched": true, "task_id": "...", "app_id": "<uuid>", "tool": "...", "instruction": "..." }`
(no `isError`). **A `task_id` means nothing has been produced yet**: fetch the outcome
with `get_task_result`. `app_id` is the app the dispatch **reserved** (`criar_app_web`)
or the one being edited (`editar_app_web`) — keep it and watch that app with
**`get_app_web { app_id }`** instead of searching `listar_apps` by title: `gerando`
(or, on an edit, `pendingPageEdit` present) = still in progress; `rascunho`/`publicado`
without `pendingPageEdit` = done; `falhou` = the generation died (`failedReason`). If a
reply ever comes without `app_id`, the server did not have it — fall back to
`listar_apps` (`created_within_minutes`), never guess an id. (Observed before this:
4m17s between the reply and the app existing.)
The row, though, is **reserved at dispatch**: the app shows up in
**`mcp__afl__listar_apps`** (`agents:read`) from the first instant, as
`status: "gerando"`. So a missing reply is answerable instead of a guess — confirm
there before retrying. The list is newest-first with `status`
(`gerando`/`rascunho`/`publicado`/`revogado`/`expirado`/`falhou`) and takes
`created_within_minutes`, `search` and `app_id`. `gerando` = the page is being
written right now: **wait and list again, do not re-call** (that creates a second
app; `openUrl` is withheld while there is no page). **A draft is not a failure.**
`falhou` means the generation died — `failedReason` says why, and that one you may
recreate. Only *absence from the list* justifies calling `criar_app_web` again.
Organization apps also carry `payer` (who pays — see "Reading an app" below). The
list does not carry the manifest — to read what an app actually authorizes, use
**`mcp__afl__get_app_web`** (see "Reading an app's contract" below).

**4. A squad agent step gets its whole `timeoutSeconds`.**
The turn of an agent step runs **asynchronously** (since AV-2649): the workflow starts
it, gets an id back immediately and polls it — no HTTP connection is held open, so the
turn the agent answers inline uses the step's `timeoutSeconds` **in full**, up to
**1445s**. Until then it was cut at 245s (the old 270s HTTP leg minus the final-answer
margin), and only work sent to background went past that. Calibrate `timeoutSeconds` by
the work of the step — it is a ceiling, not a wait; the turn ends when the agent answers.
Default is 245s; long steps (a prototype, extracting a design system, heavy reading)
declare 900–1445s. `executar_em_background` (~20 min) remains available for work the
agent wants to separate from the turn. When the deadline does run out, tools dispatched
after it come back with `durationMs: 1` and "the task deadline was reached before this
tool finished". `get_squad` publishes each agent step's budget in **`turnBudget`**
(`configuredTimeoutSeconds`, `effectiveInlineTurnSeconds` — now equal to the configured
value — and `inlineTurnCapSeconds` = 1445).

**5. Judge a running step by its heartbeat.** See `get_squad_run` below: fresh
heartbeat with `elapsedSeconds` climbing = working. `overdue` is anomalous and
short-lived — not seeing it proves nothing.

**6. Writes are opt-in per data source.** A write tool only executes if the target
source has `allow_agent_write` enabled. The refusal names the source and the fix.

**7. A Jira source's project scope binds EVERY write, not just issue creation.**
Commenting, transitioning, updating a field and creating an issue are all denied
when the target project isn't in the scope of a writable Jira source of that agent
(`dataSources[].jiraProjects` in `list_agents`). It used to bind only
`jira_criar_issue`, so an agent scoped to `AV` could comment on and close `LAB`
cards while the create call claimed the project "was not configured for this
agent" — a message that contradicted what the same agent had just done. Now the
rule is one rule; a source with no project scope declared is still unrestricted.
The refusal names the requested project, the scope that denied it, and which of the
agent's sources reach what.

**8. A `✅` from `jira_criar_issue` is not "everything was saved".** Check
`fieldsDropped` in the returned `data`: any field you asked for that did NOT make it
into the card is listed there (and `parentApplied` / `priorityApplied` say whether
the hierarchy and priority took). A card can be created with the project's default
priority if the value you passed doesn't exist in that instance — discover the real
ones with `jira_descobrir { kind: "priorities" }` and pass the name or the id.

**9. The prose of `chat_with_agent` is NOT evidence that anything ran.** The reply
text comes out of an LLM, and *fabricated* success reads exactly like real success:
an agent reported "Ferramenta `google_calendar_read` — Status: ✓ Sucesso — Nenhum
evento encontrado" for a call that **never happened**, and that became a project
decision ("the Calendar is connected, the agenda is empty") until something else
disproved it. **Cross the narrative with the turn record that comes as the SECOND
text block of the reply** (`── AFL · registro verificável do turno ──`) before
treating any claim of execution as fact. If the prose says a tool ran and it is not
there with status `ok`, it did not run; and `tools: NENHUMA` means the answer came
from the prompt alone. See "Reading the turn record" below.

**10. A Google data source needs BOTH the integration and the service.** Two
separate fields, two separate refusals, and each one used to be a source that looked
healthy and failed only at read time.

`integration_uuid` is **mandatory on every non-public Google `source_type`**
(`google_sheet`, `google_doc`, `google_drive_file`, `google_drive_folder`,
`google_services_data`, `google_forms`) — get it from `list_integrations`. Without it
the sync cannot find a credential and dies with "Integration not found", an error
pointing at the integration instead of at the field you skipped. Until 2026-08-21 the
hub accepted it and `list_source_types` even reported `requiresIntegrationUuid: false`
for these types; that is exactly how four automations of one account spent a day
reporting to their owner that his (perfectly connected) Google was missing. The
`_public` variants keep dispensing it — they read a web-published file and have no
credential by definition.

`config.googleSourceType` is **mandatory** on the three ambiguous types
(`google_drive_file`, `google_drive_folder`, `google_services_data`), which are shared
by Gmail, Calendar and Drive and so say nothing on their own: `gmail | drive | calendar
| meet | sheets | docs | slides | forms`. Without it `create_data_source` is
**refused**, naming the field — it used to be accepted, and the source then showed
`isActive: true` in the listing, connected to the agent without complaint, and **every
read failed**. See "Manage data sources" below.

A Google source that names **one document** must also point at a **file**: `config.fileId`
(or `googleFileId`/`spreadsheetId`/`documentId`/`formId`, all accepted). This applies to
`google_sheet`, `google_doc`, `google_forms`, and to
`google_drive_file` when its subtype is a document (`sheets | docs | slides | forms`) —
never to a calendar or mailbox, which point at no file. Without the id
`create_data_source` is **refused**, naming the field; it used to be accepted, and the
source then listed fine, showed the file when queried and connected to the agent, while
every analysis answered *"the source EXISTS, but has no file selected in its
configuration"*. The same source, for the same file, created through the UI worked — the
UI writes the id where the reader looks and the hub only wrote it into `config`.

The id is now promoted to that place from any of the spellings above, so **the hub and
the UI produce equivalent sources**. `update_data_source` repairs a source whose id lives
only in `config` (empty column) on **every call**, not only when you resend `config` — so
repairing a source created before this is just `update_data_source { data_source_id }`.
To **change** the file, send the new id in `config.fileId`; see `update_data_source` below
for what that does to the rest of the source. The one case it cannot repair by itself is an **ambiguous
type** (`google_workspace`, which serves more than one service): with no discriminator the
resolver returns no subtype and the alignment is a no-op, so there you must send the
discriminator. `google_drive_folder` needs no id: absent means the **root** of the Drive,
which is a valid source.

**Public-link types point by URL, not by id.** `google_sheet_public` and
`google_doc_public` are configured with the sharing link — `config.publicUrl` (aliases:
`googleFileUrl`, `google_file_url`, `fileUrl`, `url`) — and the reader consumes that URL
directly. They also require no connected integration, which is the whole point of them.
Requiring a file id there was a regression: creation became **impossible**, and the
refusal told the caller to list files with `google_drive_read`, which cannot be done
without an account. The guard still exists for these types — a public source with no URL
is just as inert — it simply asks for the URL instead of the id.

## Which tool to use

Two modes — choose deliberately. The dividing line is **fact vs judgement**: for a
FACT use the deterministic tool (`google_calendar_read`, `google_gmail_read`,
`jira_search`, `query_database` — and `mcp_call_tool` for an `mcp_server` source — data,
no model in the middle); for a JUDGEMENT
(synthesis, analysis, a decision) use the agent.

- **Let the agent orchestrate** → `mcp__afl__chat_with_agent`
  `{ agentId, message, conversationId? }`. Runs the agent's FULL loop (RAG over its
  knowledge base + its native tools + reasoning) and returns a natural-language
  answer. Use for open-ended questions, analysis, summaries, multi-step tasks, or
  when you don't know which underlying source has the answer. For a follow-up in the
  same thread, reuse the `conversationId` returned in the result `_meta`.

- **Deterministic structured data** → the per-provider read tools (return raw JSON,
  no LLM in the middle, cheaper/faster):
  - `mcp__afl__search_knowledge_base` `{ agentId, query }` — hybrid semantic+keyword
    search over the agent's indexed KB. **Use specific, literal terms** (names,
    numbers, section titles); generic queries fall below the similarity threshold and
    return `[]`. **Its write counterpart is `create_knowledge_document`** (`tools:write`) —
    the base is not read-only from here, and believing it was cost one migration four of
    its five documents. **An empty result now comes with a census instead of a shrug**:
    `knowledgeBase: { total, critical, awaitingIndexing, processing }` plus a diagnostic
    sentence. Read it before concluding anything, because the two cases need opposite
    fixes: `total: 0` means **nothing was ever written** ("not found" is not even the
    question); `total > 0` with an empty result means the document is there and your query
    did not match it. `critical` documents are injected, never indexed, so they can never
    appear in a search; `awaitingIndexing`/`processing` mean **wait and search again**.
  - `mcp__afl__jira_search` `{ agentId, query, project?, maxRows?, verbosity? }` —
    `query` is **JQL** (e.g. `ORDER BY created DESC`, `project = AV AND status = "In
    Progress"`). Never pass natural language as JQL. Each issue carries `key`, `id`
    (the numeric one, needed by custom fields that take a reference), `resolved` (the
    `resolutiondate`, `null` while open) and, when the instance has the field, its
    `sprint` — `{ id, name, state, boardId, startDate?, endDate?, completeDate? }`.
    `completeDate` is the REAL close date (absent on an active sprint), so "which
    sprints closed in June" is answered from it, never from `endDate` or by sampling
    issues. To get a period's sprints without listing cards, run `execute_tool` →
    `jira_buscar_issues` with `aggregate: { op: "group_by", group_by: "sprint" }` over a
    `resolutiondate` JQL. Each issue also carries `storyPoints` (a number, or `null` =
    not estimated — never 0) and `envolvidos` when the instance has the fields; with
    several story-point fields on the instance, the value is the first one FILLED on
    that issue (`data.camposAgeis.storyPointsCampos` lists them, in precedence order —
    AV-2320). Effort is summed server-side: `aggregate: { op: "sum", column:
    "storyPoints", group_by: "assignee" }` — unestimated items stay out of the sum, and
    an instance without the field is refused with the reason, never answered with 0.
    The envelope's `projects` reflects what the
    QUERY asked for; `sourceProjects` is the source's own scope. Responses default to
    `verbosity: "compact"` — the `data` envelope only. Pass `verbosity: "full"` to
    also get the same content rendered as markdown (~2× the tokens; you rarely need
    it).
  - `mcp__afl__jira_descobrir` `{ agentId, kind, project_key?, board_id?, issue_key?, query?, verbosity? }`
    — real Jira metadata: `projects | issue_types | transitions | priorities | boards |
    sprints | components | versions | users | fields`. Call it BEFORE a Jira write to
    get the real transition name, issue type, sprint/board id, assignee accountId or
    `customfield_NNNNN` — never guess them, and don't burn a `chat_with_agent` for it.
    On `kind: "sprints"`, `boardId` is the board that OWNS the sprint (the same value
    `jira_search` reports on an issue) and `foundOnBoardId` is the board it was listed
    through — a sprint shows up on every board whose filter reaches it, so those two
    legitimately differ. When more than one sprint is active, `data.warning` says so:
    **ask the user which one**, don't pick.
  - `mcp__afl__hubspot_search` `{ agentId, objectType, query }` — objectType is
    `contacts | companies | deals | tickets`, **or a HubSpot custom object selected on the
    agent's HubSpot source** (by `objectTypeId` `2-<n>`, internal name, qualified name
    `p<portal>_<name>` or label). The same holds for `object_type` (and
    `from_type`/`to_type`/`associations_to_type`) on every `hubspot_crm_*` tool. Only the
    custom objects selected on the source are reachable: one that exists in the portal but
    is not on the source is **refused** (`error_code: hubspot_object_type_not_allowed`,
    nothing is called) — don't retry with another object, ask the source owner to add it.
    On custom objects, property names are checked against the object schema before any
    write/search (an unknown or read-only name is refused with the list of the real ones).
    A `403` for missing custom-object scopes comes back as `outcome: "not_applicable"`
    (no `needs_reconnect`): reconnecting does not help until the AFL HubSpot app gets the
    scope. Delete keeps the same `confirm_action` + "Permitir exclusão" gate.
  - **Per-provider reads, named after the native tool** (`tools:read`): `jira_ler_issue`,
    `jira_ler_comentarios`, `jira_exportar_anexo`, `hubspot_crm_activities`,
    `hubspot_crm_files`, `notion_pages_export`, `google_gmail_read`,
    `google_calendar_read`, `google_drive_read`, `google_sheets_read`,
    `google_analytics_read` (GA4, read-only — see the GA4 source under "Manage data sources"),
    `microsoft_mail_read`, `microsoft_calendar_read`, `microsoft_calendar_availability`, `microsoft_tasks_read`, `microsoft_onedrive_read`,
    `microsoft_sharepoint_scan`, `microsoft_sharepoint_document`, `github_search`,
    `datasource_notion` (reads a configured Notion SOURCE — database/page — by `name`/`id`;
    read-only: it has no `op`, and writing to Notion goes through `notion_pages_*` /
    `notion_database_*_entry`; to list only the database rows that meet a criterion pass
    `filter` in Notion's format — e.g. `{"and": [{"property": "Nome", "title": {"starts_with": "X"}},
    {"property": "Prazo", "date": {"before": "2026-11-01"}}]}` — Notion applies it and the
    result says "Filtro aplicado PELO NOTION"; `query` does NOT narrow database rows). `jira_ler_issue` and `jira_ler_comentarios` take the same `verbosity` as
    `jira_search` (compact by default), and `jira_ler_issue` returns the issue's
    numeric `id` alongside `key`. `microsoft_sharepoint_scan` resolves `site_id`/
    `drive_id` from the agent's SharePoint source — **don't go digging for them**;
    pass `data_source_id` only when the agent has more than one SharePoint source
    (the tool says so, naming the candidates). Since 2026-08-24 both scan and
    `microsoft_sharepoint_document` also take **`site_name`** or **`site_url`**
    instead of `site_id`, and `site_id`/`drive_id` are **no longer required** on
    `_document` — never invent a Graph `site_id` (`host,guid,guid`): if it is
    missing, the refusal now lists the available sites with each one's id. Use these to **read the state before writing** instead of burning a
    `chat_with_agent`. The export ones (plus `google_drive_read`/`microsoft_onedrive_read`
    with `action: "export"`) return a **`file_key`** — feed it straight into
    `gerenciar_documentos` (knowledge base), `jira_anexar_arquivo` or `hubspot_crm_attach`
    without downloading anything. Drive/OneDrive reads are scoped to the folders
    configured in the agent's source, so a `list`/`search` won't walk the whole drive.
  - **Spreadsheets: every row carries its REAL row number** (since 2026-10, AV-2324/2326/2437).
    `google_sheets_read` and `datasource_google` (`op: "read"`) render a `Linha` column and return
    `rowNumbers` (+ `headerRow`); the "registros 1–6" page position is NOT a sheet row. A
    `range` that pins rows (`A1:B12`) returns **all** its rows — none is swallowed as header;
    a whole-tab read declares the title rows it put above the header. `datasource_google`
    takes `sheet_name` on **read** too (one tab; unknown name is refused with the real tabs)
    and returns `spreadsheetId` — the Google FILE id that `google_sheets_*` accept (the
    `sourceId` is the platform's source id; passing it as `spreadsheet_id` now resolves only
    when it is a sheet source connected to that agent). To **write a row**, address it by key:
    `datasource_google` `{ op: "write", column, match_column, match_value, value }` — zero or
    several matching rows are refused, and `row` + key that disagree are refused (nothing written).
    **`datasource_google` is registered as a WRITE tool** (scope `tools:write`, even to read) and
    publishes `op` (`read` | `write` | `append_row`), **optional, default `read`**: a call without
    `op` reads. Writing REQUIRES `op` — a call without `op` that carries a write parameter
    (`cell`, `value`, `row`, `column`, `match_*`, `value_input`, `data`) is refused, naming
    them, and neither writes nor reads. Before 2026-10 the hub stripped `op` and every call read
    in silence (AV-2331).
  - **`datasource_google` documents come WHOLE when they fit; the cut is declared when not**
    (since 2026-10, AV-2358). A Google Docs/.docx/.pdf of the source arrives in full in
    `message` (~36,000-char block), with or without `query`; `data` carries only metadata
    (`totalChars`, `offset`, `charCount`, `complete`, `delivery`: `whole|window|excerpts`,
    and — only for a window — `has_more`/`next_offset`) — **there is no `data.content` anymore**. In a **folder** or
    **multi-file** source every document gets a fair share of the block (small ones whole) and
    each one that did not fit ends with `[Trecho: caracteres X–Y de N. … o documento continua:
    datasource_google com name="…", file_id="…" e offset=Y.]`; `data.documents[]` says what came
    from each. To continue — or to read a PDF/DOCX/sheet the folder only lists — call again with
    **`file_id`** (from the listing) and **`offset`** (the `next_offset`) **only while you need the
    rest**: to FIND something in a large document, prefer `query` (excerpts from any position).
    Inside an agent's turn there is a cap of 3 continuations of the same document (then the read is
    refused with `outcome: "refused"`, pointing to `query`); through the hub there is no cap.
    A `file_id` outside the source is refused without reading anything; so is `offset` without
    `file_id` on a multi-file source. On a document `offset` counts **characters** (negative is refused); on a sheet
    it still counts **rows**. A large native sheet read inline in a folder is cut with a note giving
    its own `file_id` (read it alone, paginated) — the documents keep their share. A `file_id` of a
    selected **folder** lists that folder; documents inside it are part of the source. Never conclude
    a fact is missing from a document you have not read to the end.
  - `mcp__afl__notion_query` `{ agentId, databaseId?, query? }` — pass `databaseId`
    (the Notion database id) to query a specific DB; otherwise `query` does a
    workspace search. `notion_database_schema` `{ agentId, database_id | database_name }`
    gives you the **column names and types** — call it before a
    `notion_database_*_entry` write instead of guessing property names (they are
    LITERAL for Notion: accents and case are part of the name).
    **Several Notion workspaces:** the account comes from the agent's Notion SOURCE.
    With sources in different workspaces, the target decides — the id or the EXACT
    title of a page/database pinned in one source, or the source name; otherwise the call is refused with
    `data.reason: 'conta_ambigua'` listing the sources by name — call again with
    `fonte: "<source name>"` (every `notion_*` tool takes it), or ask the user which
    source. Never ask the user for ids.
    **Notion connection in "each person's login" (`login de cada pessoa`):** reads and writes use
    the Notion account of the person behind the token, and only reach what that person shared
    when connecting. `notion_pages_create`, `notion_database_create_entry`, `notion_pages_delete`
    and `notion_database_delete_entry` then answer `pending_confirmation` with a `confirmationId`
    — **nothing was created or archived until you call `confirm_action`** with it, as the same
    person (anyone else is refused). The target is re-checked on confirm: lost access answers
    `acesso_pagina_perdido`, a parent the person never shared answers `pagina_nao_compartilhada`
    before any confirmation. Several pages/entries under the same parent go in ONE call with
    `itens` (up to 25, one confirmation). Editing (`notion_pages_update`,
    `notion_database_update_entry`) needs no confirmation. With an organization API key (no
    person behind it) creating uses the account of whoever signed the configuration and deleting
    is refused (`sem_humano_para_confirmar`). On a service-account connection nothing changes:
    writes run directly, with no confirmation.
  - `mcp__afl__whatsapp_messages_analyze` `{ agentId, analysis_type?, phone?, days?,
    max_results?, include_content?, datasource_name? }` — WhatsApp history, **no model
    in the middle** (SQL over the messages the Evolution webhook persists in real
    time). `analysis_type` is `contact_history` (needs `phone`) | `summary` |
    `top_contacts` | `recent_messages` | `daily_stats` | `unanswered`; `days` defaults to 7 — raise it
    to reach older conversations. `unanswered` (AV-3013) lists the conversations that are
    **without service right now** — the same badge as the screen's inbox — whose last
    inbound message is inside `days`, with the `motivo` (`fora_do_escopo_das_fontes`,
    `fontes_sem_agente`, `resposta_pendente_de_aprovacao`, `entrega_falhou`, …) and
    `last_direction` (`inbound` = the contact spoke last). An empty list is a real answer;
    a tool error is "could not read", never "none". Covers contacts AND groups. **There is no sync
    step**: an empty result means there are no messages for that window/conversation in
    AFL (anything predating the number's connection does not exist in the database) —
    never that a sync is missing. See the WhatsApp block under writes for the source
    gate, which applies here too.
  - `mcp__afl__query_database` `{ agentId, dataSourceId?, query }` — natural-language
    or SELECT-style question over a connected DB. `dataSourceId` is optional and
    auto-resolved when the agent has a single database source.
  - `mcp__afl__list_mcp_tools` `{ data_source_id | integration_uuid, organization_id?, page?, limit? }`
    — with **`integration_uuid`** (AV-2981) it reads the **LIVE catalog of your personal MCP
    CONNECTION** (the same read as the screen's tool picker): `source: "live_connection"`, each
    tool with the `id` that goes in `config.selectedToolIds`, `write`, `inputSchema`; failures are
    named, never an empty list — `status: "login_required"` + `connectUrl` (the PERSON opens it)
    or `status: "unavailable"` with the reason; an org connection or someone else's is `blocked`.
    With `data_source_id` it is the catalog of
    the tools **ENABLED** on an `mcp_server` source: `{ id, name, description,
    inputSchema, required, **`write`** }` per tool, plus `dataSourceId`, `name`, `scope`
    (`personal`|`organization`), `organizationId`, `allowAgentWrite`,
    **`mcpConnectionLinked`**, `total`, `writeTools` and `hint`.
    **`mcpConnectionLinked: false` means the source executes NOTHING** — the catalog is
    recorded in config but the link to the MCP server (the `mcpConnectionId` column) is
    missing, so every call fails with "Conexão MCP não configurada". Repair it with
    `update_data_source { data_source_id, integration_uuid }` and check
    `mcpConnectionLinked` in the answer. Check this **before** wiring the source to an
    agent: a source in that state passes every read-side inspection and only breaks on the
    first execution, which may be inside a squad, days later.
    **`write: true`** marks the tools classified as writes — they are refused on a
    read-only source and never reach the agent's prompt (see `allow_write` below).
    Org-aware: looks in the **organization** first (the token's — see *Token org binding*
    below — requiring active membership) and then in the token owner's **personal** scope — that
    order because the personal lookup filters by owner only and does NOT exclude org
    sources, so an org source you created comes back through it; calling it "personal"
    would run the read without org context (org credential unresolved, no `organization_id`
    in tracking). The org lookup is strict, so no personal source can come back from it.
    The gate is **`tools:read` — the same scope that executes**, not
    `datasources:read`: a read-only collector should not have to widen its token just to
    discover a tool's name. **The catalog is a SNAPSHOT** taken when the source was saved:
    a tool created on the MCP server afterwards does not show up here and is not callable
    until the source is edited and saved again.
  - `mcp__afl__mcp_call_tool` `{ data_source_id, tool_name, params?, organization_id? }` —
    calls a tool of an `mcp_server` source **directly**, **without going through a model**
    (no LLM tokens spent). For MCP sources this is the
    equivalent of what `google_calendar_read`/`jira_search` are for the native
    integrations: use it to establish **FACT** and to put a cheap gate in front of a
    collector, keeping `chat_with_agent` for **judgement**. Same org resolution as
    `list_mcp_tools` (org first with active membership, then personal) — it works on a
    personal source of the token's owner and on an organization source. Result comes in
    the hub's standard read envelope (`data` + `message`); errors from the MCP server
    arrive verbatim. For a **large** single object or text (over ~8k characters) `message`
    only **summarises** the bulky fields (size + head, "inteiro em `data`") — the whole value
    is in `data` (text in `data.rawText`). Read `data`; never conclude from the summary.

    **UNCERTAIN outcome (timeout after dispatch).** The call has a 30 s deadline. If the
    request was SENT and the response never came back, on a tool that is not known to be
    safely repeatable, the result is `isError: true` with JSON
    `{ "outcome": "unknown", "code": "MCP_WRITE_OUTCOME_UNKNOWN", ... }` and
    `_meta.toolCalls[0].effect: "unknown"`. It means **the action MAY HAVE RUN** (the case
    that created this: a Zapier `..._publish_photo_s` timed out at 32 s and the post was
    published). **Do NOT retry** — verify in the target system first. "Known repeatable" =
    `annotations.readOnlyHint: true`, `annotations.idempotentHint: true`, or (no
    annotation) a read verb in the name (`get`/`list`/`search`/`read`/`fetch`/`query`…) and
    no write verb; anything unknown is treated as a write. A repeatable read that times out
    still says "Tente novamente"; a squad step whose turn left such a call fails WITHOUT
    automatic retry.

    **AFL files go to an MCP server as a URL, never as a `file_key`.** An MCP server is an
    EXTERNAL service and cannot open AFL storage: a `params` value that is an AFL storage key
    (`<env>/private/…` or `<env>/public/…`) is REFUSED before dispatch — the tool is NOT
    called, `isError: true`, and the message names the field. Resend with the file's
    `https://` URL (in a squad, the `url` next to the `file_key` in ARQUIVOS DA EXECUÇÃO;
    otherwise the URL the generating tool returned). Nothing was sent, so retrying with the
    URL is safe.

    **It is NOT the server's byte-for-byte JSON**, and both differences change the
    arithmetic you do on top of it. `data` carries the tabulated collection
    (`headers`/`rows`/`totalRows`), plus **`data.envelope`** — the fields the server
    returned OUTSIDE the collection (`total`, aggregates, currency, warnings) — and
    **`data.pagination`**, saying how many pages were consolidated and whether the read
    was TRUNCATED. Always prefer `envelope` over summing `rows`: the list may be a slice,
    and the sum yields a smaller, plausible-looking number. And **with no `limit`/`page`
    in `params` the read CONSOLIDATES pages** up to the cap (20 pages / 2000 records) —
    one execution of the server's query per page. Pin `limit` (or `page`/`offset`/
    `pageSize`) when you want a sample: any of them switches auto-pagination off, and the
    answer says it stopped for that reason.

    Four refusals, all of them **before** executing anything:
    - **Only ENABLED tools are callable.** A name outside the catalog is REFUSED naming
      the enabled ones, and **nothing runs** — never substituted by "the closest match".
      That is the heart of the guarantee: the runtime selector only fails in an actionable
      way when the name has a separator; a single-word name outside the catalog would fall
      into keyword scoring and be served by the sibling tool with the highest score — HTTP
      200 with data from another domain, no error at all.
    - **A source with no catalog recorded** (`config.selectedToolsMetadata` empty) is
      refused explaining how to record it (edit and save the source, or recreate it with
      `create_mcp_connection` + `create_data_source`). Exception: a legacy source carrying
      only `mcp_tool_name` stays callable for that single tool.
    - **The deletion family** (`delete/del/remove/archive/drop/trash/destroy/purge/erase`)
      is refused here: the MCP connector's delete permission is granted **PER AGENT** and
      there is no carrier agent in this call. To delete, use `chat_with_agent` with an
      agent that has "Permitir exclusão" enabled for that MCP connector.
    - **A WRITE tool on a read-only source** (`allowAgentWrite: false`) is refused. Which
      tools count as writes is in the `write` field of `list_mcp_tools`.
    - **A source with no link to the MCP server** (`mcpConnectionLinked: false`) is
      refused saying the whole source is inert — not just this tool — and how to repair it.
    - **A dependency being unavailable NEVER becomes "source not found"** — the answer
      says it **could not verify** and warns you not to recreate the source (same rule as
      "an empty list means empty; a missing block means *not checked*" under "Manage data
      sources").

    Flow worth remembering: `list_data_sources { source_type: "mcp_server" }` →
    `list_mcp_tools { data_source_id }` → `mcp_call_tool { data_source_id, tool_name,
    params }`.

- **Discovery — what EXISTS, answered deterministically** (all `datasources:read` except
  the skills one; none of them writes anything):
  - `mcp__afl__list_integrations` — which integrations are connected, whose account each
    one is, and the `integrationUuid` that `create_data_source` wants.
  - `mcp__afl__list_source_types` — the closed catalog of `source_type`, with aliases,
    which types need an `integration_uuid` and the config each one requires.
  - `mcp__afl__list_genie_spaces` — the Databricks Genie spaces the connected workspace
    exposes, with the space `id` that goes in a `databricks_genie` source's `config.genieSpaceId`.
  - `mcp__afl__list_microsoft_locations` `{ integration_uuid, kind, query?, site_id?, team_id? }`
    — WHERE a Microsoft 365 source reads (AV-2897): `kind` `sharepoint_sites` (with `query`,
    e.g. the site name from the URL) → sites with the Graph `siteId` ("host,guid,guid") and
    `webUrl`; `sharepoint_drives` (with `site_id`) → libraries; `teams` → teams;
    `teams_channels` (with `team_id`) → channels. Libraries and channels come with a ready
    `selectedItem` for `config.selectedItems`. The account is the integration's: personal if
    it is yours, the org's if it is the org's (active membership AND admin/owner role, the same as creating an org source). At most 50 items:
    `total` says how many exist and `truncated: true` says the list was cut — narrow it with
    `query` (or ask the person) instead of concluding the site does not exist.
    `kind: "onedrive_items"` (AV-2974, with `folder_id?`, `query?`, `page_token?`) browses the
    OneDrive of the same account: folders and files with `itemId`, `isFolder`, `mimeType` and a
    ready `selectedItem` (`{ id, name, type: "folder"|"file" }`) for a `onedrive`/`excel` source;
    when there is more, `truncated: true` + `nextPageToken` (pass it back as `page_token`).
  - `mcp__afl__list_databricks_objects` `{ kind, catalog?, schema?, query?, page?, organization_id?, integration_uuid? }`
    (`datasources:read`, AV-2978) — the `databricks_table` source's cut, like the screen's picker:
    `warehouses` → `catalogs` → `schemas` (needs `catalog`) → `tables` (needs `catalog`+`schema`).
    Each item is `{ value, name, description?, extra? }` and `field` says where `value` goes
    (`databricksWarehouseId`, `databricksCatalogs`, `databricksSchemas`, `databricksTables` —
    tables come QUALIFIED `catalog.schema.table`). It is **metadata** seen by the connection's
    credential (the service account, or — in a per-person-login connection — YOUR login), not
    proof that a SELECT passes. `integration_uuid` defines the scope exactly as in
    `list_genie_spaces`. 50 per page with `hasMore`/`cut`; failures are named
    (`reason`: `sem_integracao`, `integracao_inativa`, `credencial_invalida`,
    `login_da_pessoa` + `connectUrl`, `negado`, `indisponivel` → `status: "unavailable"`).
  - `mcp__afl__list_integration_resources` `{ integration_uuid, query?, account_id? }` —
    WHAT the connected account has (AV-2970), so you never ask the person for an id:
    Google → GA4 `properties` (`propertyId` → `config.propertyIds`); Jira → `projects`
    (`key` → `config.jiraProjectKeys`) and `boards`; Notion → `databases` (`id` →
    `config.notionDatabaseId`); GitHub → `repositories` (`fullName` → `config.githubRepos`);
    Meta → `adAccounts` (`id` "act_…" → `config.adAccountIds`), `pages` (`id` →
    `facebook_page_data` `config.pageId`), `instagramAccounts` (`igUserId` + `pageId` of the same
    row → `instagram_data` `config { origem: 'meta', igUserId, pageId }`) and
    `grantedCapabilities` (what the Meta login allows, e.g. `pages_content`,
    `instagram_insights`); Instagram Login → `instagramAccounts` (`igUserId` →
    `config { origem: 'instagram', igUserId }`); Basecamp → `accounts`
    and the `projects` of one account (`account_id` picks it; → `config.basecampAccountId` /
    `basecampProjectIds`). Read-only, through the same call the UI's source form makes.
    Account = the integration's: yours if personal; an org one needs ACTIVE membership and
    the connection visible to you (group filter) — a uuid you cannot see answers "not
    found", and a key bound to an org does not reach another org's connection. At most 50
    items per list, with `total`/`truncated` (narrow with `query`). A list that failed
    comes in `unavailable` with `status` — `needs_reconnect` (credential refused/expired:
    the person reconnects) is NOT `unavailable` (provider/service down: retry) — and never
    as an empty list. Microsoft, Databricks and MCP have their own discovery tools above.
    Personal GitHub, Meta and Basecamp connections now also show up in `list_integrations`.
  - `mcp__afl__list_organization_groups` — the org's groups (name → id), the input to
    `group_ids` in `create_agent`/`update_agent` **and** in `create_squad`/`update_squad`
    (and, since AV-3050, in `update_data_source`/`update_integration_groups` — an org
    source's or org integration's "Acesso por grupo").
  - `mcp__afl__get_whatsapp_status` `{ organization_id?, config_uuid? }` (`datasources:read`,
    AV-3013) — the WhatsApp **session** status as the screen shows it (read live in the
    channels service, not the `list_integrations` mirror, which lags): per number, `estado` =
    `conectado` | `conectando` | `pareando` | `desconectado` |
    `bloqueado_pela_politica_da_organizacao` | `sem_sessao` | `indisponivel`, plus phone, channel
    (`evolution`/`cloud`) and `conectadoNoRegistro`. Since AV-3214 each number also carries
    `trocaDeNumero` (`{ de, para, em }`, masked `…1234`: the connection was paired by ANOTHER
    phone) and `naoAtendidasRecentes` (up to 5 conversations with no reply now, each with the
    recorded `motivo`, e.g. `grupo_sem_resposta_automatica`; `null` = not read, never "none") and
    `gruposComMensagemPropriaIgnorada` (groups where an OWNER's own message did NOT trigger the
    agent because the source had `groupOwnMessagesTrigger` off — a dated fact in the past, cleared
    when the owner's message triggers the agent again; not "no reply") and `silenciosDeGrupo`
    (the other EXPECTED group silences — group reply off, not mentioned, `no_response` — one per
    group, with `motivo` and the source `opcao` that explains it). `trocaDeNumero.opcaoDoDonoDesligada`
    counts the sources where a phone change switched `groupOwnMessagesTrigger` off (tell the owner).
    The lists cover the last 30 days, and an empty list does NOT prove there is no block: for the
    owner's own message in a group, check the source's `groupOwnMessagesTrigger`. To
    explain why an agent did not answer, use ONLY those recorded reasons — no reason recorded =
    say so; never present a guess as the cause. **`indisponivel` (could not read) and
    `sem_sessao` (the service has no session loaded) are NOT a disconnection** — never tell the
    person to pair again because of them. Without `organization_id` (and with a personal
    token): the caller's PERSONAL numbers; with it (or an org-bound token): the org numbers the
    caller administers (org admin, or admin of the number's group — the screen's rule, decided by
    the channels service). No secret (no QR). Same engine as the Alter's
    `gerenciar_integracoes op=obter tipo=whatsapp`. Pairing/reconnecting stays on the WhatsApp screen.
  - `mcp__afl__get_integration_usage` `{ type, account_id? }` (`datasources:read`, AV-3056) —
    the integration page's **"Uso"** panel, for the CALLER only (same rule as the screen):
    calls, successful/failed, `successRate`, average time, per tool and per day, last 30
    days, plus the health of the sources of that type. `type` is the screen id
    (`google-workspace`, `microsoft-365`, `jira`, `notion`, `slack`, `hubspot`,
    `whatsapp-baileys`, `whatsapp-org`, `mcp-connections`, `custom-apis`,
    `database-connection`, `web-scraping`, `eduzz`; aliases like `google`, `microsoft`,
    `whatsapp`, `mcp`, `custom_api`, `database` are accepted); `account_id` (an
    `integrationUuid`) narrows to one account. `calls`/`dataSources` = `null` means the panel
    does not measure that for the type — **not zero**. A failed read answers
    `available: false` (an error, with the reason): **say "unavailable", never "0 calls"**.
  - `mcp__afl__list_organization_plugins` `{ organization_id? }` (scope `agents:read`, active
    member only) — the org's **plugins** (e.g. `legal_research` = Pesquisa Jurídica): `status`
    (`enabled` | `disabled` | `not_configured`), `detailRoute` (the screen where an org ADMIN turns
    it on — no tool turns a plugin on), `enablesSkills` (platform skills whose `requires.plugin` is
    that plugin) and `statusByKey` (`{ "legal_research": "enabled" }`). Read-only, no LLM.
  - `mcp__afl__get_organization_topology` (scope `agents:read`) — the org **graph**: who
    exists, in which group, and what is wired to what. This is the one that answers "which
    other agents live in this org" and "where does this resource actually live" — and, in
    its `costCenters` block, the one that resolves the `cost_center <uuid>` a budget refusal
    names. See "Reading the org's shape" below.
  - `mcp__afl__list_skills { visibility: "platform", search }` — whether a native
    capability for X exists at all.

  These belong to the FACT side of the line. The native skill
  **`native-system-integrations-list` answers a similar question, but it answers it through
  an agent** — the reply is LLM prose, and by this hub's own rule (rule 9) prose is not
  evidence. Use it to help a user reason about their setup; **never** to establish that an
  integration is or isn't connected. For that, call the tool.

The read tools **auto-resolve** the provider's source from the agent's connections.
If an agent has more than one source of a provider, the tool returns an error asking
you to specify the source — surface that to the user.

### Reading the turn record — the verifiable part of `chat_with_agent`

**The record you can actually read is the SECOND text block of the result.**
`chat_with_agent` returns two blocks: the agent's reply, then a platform-generated
record titled `── AFL · registro verificável do turno ──`:

```
── AFL · registro verificável do turno (gerado pela plataforma, não pelo agente) ──
tools: 3 (ok: 2, blocked: 1) · 1 com retorno CORTADO (não chegou inteiro ao modelo)
  1. buscar_base_de_conhecimento (ok, 412ms)
  2. jira_search (ok, 1.2s, CORTADO: 65422→35246 chars entregues ao modelo)
  3. google_gmail_send (blocked, 12ms): sem permissão de escrita nesta fonte
llm: claude-sonnet-5 · in 12345 · out 678 · US$ 0.0421
```

`tools: NENHUMA` is the single most useful line in this skill: it means the answer
came out of the prompt alone — no search, no read, no write — so any inventory,
count, id or live state in it was **never checked against a source**. That is
exactly the failure that made an agent list "8 agents" with three invented names
while the correct list of eleven sat, indexed and retrievable, in its own knowledge
base: telling the agent to search does not make it search.

The same record is also in `_meta` (below), but **do not rely on `_meta`** — MCP
clients generally do not surface protocol metadata to the model, which is why the
visible block exists. Read the block; use `_meta` only if your client exposes it.

`_meta` is what the platform measured:

```jsonc
_meta: {
  conversationId, messageId,
  llmModel,                       // kept at the top for backwards compatibility
  llm: { model, inputTokens, outputTokens, totalTokens, costUsd },
  toolCalls: [
    { tool: "google_calendar_read", iteration: 1, status: "ok", durationMs: 812,
      params: { /* truncated preview, secrets masked */ } },
    { tool: "jira_criar_issue", iteration: 2, status: "error", durationMs: 240,
      error: "nenhuma fonte Jira gravável conectada a este agente" },
    { tool: "datasource_databricks_genie", iteration: 3, status: "ok", durationMs: 38410,
      truncated: true, originalChars: 65422, deliveredChars: 35246 }
  ]
}
```

- **`status`** is `ok` | `error` | `pending_confirmation` | `blocked`.
  `pending_confirmation` = a destructive action stopped waiting for
  `confirm_action` (it did **not** execute); `blocked` = a gate refused it before
  execution (write on a source without `allow_agent_write`, a project outside the
  source's scope, a missing scope). `error` carries the executor's **real** message,
  not the model's paraphrase of it.
- **Always reconcile the narrative against `toolCalls`** (rule 9). A tool missing
  from the list did not run, whatever the text says. `params` is a redacted preview —
  enough to identify *which* call was made, not to replay it.
- **`truncated: true`** means the tool succeeded and part of its answer **never
  reached the model** — `originalChars` → `deliveredChars` say how much. `status: ok`
  and a long duration look identical whether the whole answer arrived or half of it
  did, so this is the field that keeps you from crediting the agent with a *choice*
  that was really a *limit*: a step that returned schema instead of baseline did not
  prefer schema, it spent the cut on schema. `truncation[]` appears only when a
  result was cut more than once (`stage: 'tool' | 'turn' | 'provider'`, innermost
  first), so an outer cut never erases the inner one.
  **Absence of the marker means "not cut"** — with three named exceptions where the
  cut is real but not measurable in characters: cuts counted in *rows or items*
  (a Genie table, a capped listing) which say so in their own prose; document
  extraction in consumers that do not yet report the original size; and a cut made
  by a **remote MCP server** before it answered us, which is not ours to measure.
  In that last case you still see the platform's own turn-level cut, not the
  remote one.
- **`costUsd` may be `null`** — that means **not priceable** (a model with no price
  table, or a turn with no counted tokens), never "it was free". Use `llm` for spend
  caps instead of counting calls: a fixed estimate per call is a volume limiter
  wearing a spend limiter's clothes, where reading 3 emails and reading 200 cost the
  same.

**Deterministic tools carry `_meta.toolCalls` too.** Every hub tool returns the same
record — with a single entry, the call itself:

```jsonc
// google_gmail_send, google_calendar_create, mcp_call_tool, list_agents, …
_meta: { toolCalls: [{ tool: "google_gmail_send", status: "ok", durationMs: 934 }] }
```

- Same `status` vocabulary. A destructive write that returned a `confirmationId`
  reads `pending_confirmation` — **nothing ran**; a missing scope or an inactive
  membership reads `blocked`, which is **not** an integration failure.
- `effect: "unknown"` next to `status: "error"` means the request was sent and the
  response was lost — **the effect is unknown, not absent**: a write may have been
  applied. Never retry such a call blindly (same field appears per tool call in
  `chat_with_agent`'s record, and the visible block says "EFEITO DESCONHECIDO").
- `effect: "none"` next to `status: "error"` means the tool refused the ARGUMENTS
  before writing anything (today: a squad definition refused by `create_squad`/
  `update_squad`, e.g. an invalid recipe — the error names the step and shows the shape).
  Fix the args and call again.
- A malformed id is refused before anything runs (`squad_id inválido: esperado um UUID…`,
  `effect: "none"`): fix the id from the matching `list_*` tool, do not retry the same value.
- `[correlationId: …]` at the end of an error means the technical detail stayed in the
  platform log. Pass that id on to the user: support finds the failure by it.
- **`llm` is absent** — the key does not exist. Not `null`, not zeroed: there was no
  model. A zeroed `llm` would assert a zero-cost model call, which is false.
- Use it to audit writes uniformly: before this, the only proof an effect happened
  was `isError: false` plus each tool's own JSON (`data.threadId`, `data.eventId`) —
  a per-tool contract, with no `durationMs` and no shared status.
- Arguments that fail schema validation are rejected by the protocol **before** the
  handler, and that response has no `_meta` — there the problem is the call, not the
  execution.

### Legal research — official legislation, case law and tracked lawsuits (organization plugin)

Read tools (`tools:read`), exposed with their native names. Deterministic JSON, no model in the
middle. **They require an ORGANIZATION agent as carrier** (`agentId`): the agent's organization
must have the `legal_research` plugin enabled (check with `list_organization_plugins`) and the
agent must have the `native-pesquisa-juridica` skill on. Otherwise the call is refused with a code
and nothing is read: `LEGAL_RESEARCH_NOT_ORGANIZATIONAL_AGENT` (personal agent),
`LEGAL_RESEARCH_PLUGIN_DISABLED` (an org admin must enable it under Plugins),
`LEGAL_RESEARCH_SKILL_NOT_ENABLED`, `LEGAL_RESEARCH_ACCESS_CHECK_FAILED` (try again later).

The corpus is the PLATFORM's (same for every org): federal legislation (Planalto, and the
Senate's Technical Editions — Vade Mecum and codes — when Planalto is unavailable), São Paulo
state legislation (Alesp, issuer `sp`), STF súmulas, STJ repetitive themes and judgments
(acórdãos, CC-BY — credit "Fonte: STJ, Portal de Dados Abertos"), TST súmulas / OJs (by organ) /
normative precedents, and TCU judgments.

- `juridico_buscar_legislacao` `{ agentId, consulta, tipos?, vigente_apenas?, limite? }` —
  exact citation (`"art. 5º, LXIII da CF"`, `"Lei 8.078/90"`, `"Lei estadual 10.177/1998"`) or
  natural language. Exact citations come first (score 1). `vigente_apenas` defaults to `true`.
  A law without qualifier is FEDERAL; say "estadual"/"de SP" for São Paulo.
- `juridico_buscar_jurisprudencia` `{ agentId, consulta, tribunais?, tipos?, periodo?: { inicio, fim }, limite? }` —
  `"Súmula 7/STJ"`, `"Súmula Vinculante 13"`, `"Tema 1234"`, `"Súmula 331 do TST"`,
  `"OJ 394 da SBDI-1"`, `"PN 119"`, `"AgInt no REsp 1.234.567"`, `"Acórdão 2933/2026-TCU-Plenário"`
  or a thesis in natural language. Without `tribunais`, the organization's default courts apply
  (plus any court named in the query). Cancelled/overruled precedents come WITH their `validity`.
- `juridico_ler_norma` `{ agentId, documento_id | urn, dispositivo? }` — the provision's text with
  hierarchy, children and neighbours; without `dispositivo`, the summary and the article index.
- `juridico_ler_decisao` `{ agentId, documento_id }` — the full decision / súmula / OJ.
- `juridico_listar_processos` `{ agentId, apenas_com_novidade?, limite? }` and
  `juridico_consultar_processo` `{ agentId, numero }` — lawsuits the ORGANIZATION tracks (CNJ
  number registered by an org admin under Plugins › Pesquisa Jurídica), monitored from the CNJ
  DataJud public API: summary + movements, `lastCheckedAt`, `notFound`/`lastError`. No parties and
  no sealed cases (DataJud's public data). A number the org does not track returns
  `outcome: "not_watched"` — there is no live lookup. `juridico_consultar_processo` also brings
  `publications`: what came out in the DJEN (official electronic gazette), with an excerpt.
  `publications.checkedAt: null` means not read yet, never "no publications".
- `juridico_ler_publicacao` `{ agentId, numero, publicacao_id, parte? }` — the full text of one DJEN
  publication (the id comes from `juridico_consultar_processo`), in parts: read up to `totalDePartes`,
  since the outcome is usually at the end. CPF, CNPJ and e-mail are masked by the platform. Only what
  was published: petitions and expert reports are generally not there, and case files are not downloaded.

Every hit carries `citation`, `unitLabel`, `officialUrl`, `validity` and `collectedAt`; text from a
dated publication (Senate edition, TST book version) also carries `edition` — say which edition
and "updated until". Search results carry `coverage`. **An empty result always has `emptyReason`**:
`no_match`, `outside_coverage`, `corpus_not_ready` (retry later), `not_found`. Never fill the
gap from memory, and treat the output as research support, not a lawyer's opinion.

### Basecamp — read and write an agent's Basecamp (agent-scoped)

Exposed with their native names. **Every Basecamp tool requires the carrier agent** (`agentId`):
the fence is the Basecamp data source linked TO THAT AGENT — its Basecamp account and the projects
declared in it. A project outside the source is refused (`BASECAMP_PROJECT_OUT_OF_SCOPE`); an
agent without a Basecamp source has no access. The token sees only what the connected Basecamp
account sees.

- `datasource_basecamp` `{ agentId, acao, projeto?, ... }` (`tools:read`) — live read, nothing
  indexed. `acao`: `projetos`, `listas`, `tarefas` (`situacao`: abertas/atrasadas/concluidas/todas;
  `responsavel`), `tarefa`, `mensagens`, `mensagem`, `comentarios`, `buscar` (`termo`), `agenda`
  (`de`, `ate`), `documentos`, `arquivos` (`pasta`), `documento`, `cartoes` (`coluna`), `campfire`,
  `pessoas`. Long answers come with `truncado: true` and say so — never conclude "that's all".
- Writes (`tools:write`), all returning `pending_confirmation` from the hub — nothing is written
  until you call `confirm_action` with the `confirmationId` (show the user the summary first):
  `basecamp_tarefa` (`op`: criar/atualizar/concluir/reabrir/mover), `basecamp_comentar`,
  `basecamp_publicar` (`destino`: mural/campfire), `basecamp_lista`, `basecamp_cartao`
  (`op`: criar/mover), `basecamp_evento`, `basecamp_excluir` (to the project's trash, recoverable).
  The summary says which Basecamp account will write ("Vai sair como …"), lists everything that
  will be written (assignees, participants, mentions, due date, notification) and warns when the
  project's CLIENT will see it. **Over the hub, YOU are the confirming party:** `confirm_action`
  is the human's yes, so call it only after the user approved that exact summary — above all for
  `basecamp_excluir` and anything the client sees. Never confirm on your own judgement.
  `basecamp_tarefa` `criar` without `lista` (or with the board name, "To-dos") puts the to-do
  straight on the project's To-dos board (Basecamp 5).
- In a squad step or automation, writing where the project's CLIENT sees needs the structured
  switch `basecampClientVisible: true` in that step's `config` (or in the `chat_with_agent`
  action) — the instruction text never unlocks it (`BASECAMP_CLIENT_VISIBLE_NEEDS_CONSENT`).
- `"@Nome"` in a text becomes a real Basecamp mention of a project person; an ambiguous name is
  refused with the options (`BASECAMP_MENTION_NOT_RESOLVED`).
- On an ORGANIZATION connection the written text gets the footer "— via AFL, a pedido de …";
  don't add one yourself.
- Refusals with a code, nothing written: `BASECAMP_PROJECT_ARCHIVED` (archived project — reading
  still works), `BASECAMP_EDIT_NEEDS_READ` (the agent's link is "write only": it can only create
  to-dos, comment and post), `BASECAMP_RECONNECT_REQUIRED`, `BASECAMP_TEMPORARILY_UNAVAILABLE`,
  `BASECAMP_PERMISSION_DENIED`, `BASECAMP_DELETE_TYPE_NOT_ALLOWED` (`basecamp_excluir` only trashes
  content items — to-do, list, comment, message, document, file, event, card; a project tool such as
  the message board, the To-dos board, the schedule, Campfire, the card table, or a folder is
  refused before any confirmation).

### Write & action tools (Fase 3)

The hub is **no longer read-only**. Beyond the reads above there are now write and
orchestration tools, each gated by its own scope (`missing scope ...` = the session
lacks it — surface verbatim):

- **Write (scope `tools:write`)** — one MCP tool per native write executor, dozens of them
  (e.g. create/update issues, send messages, mutate provider records). Each takes an
  `agentId` plus the native tool's params. **Destructive actions return a
  `confirmationId` instead of executing** — call `mcp__afl__confirm_action`
  `{ confirmationId }` to actually run it. It takes no `agentId`: the pending
  confirmation carries the agent AND its organization from the call that emitted it,
  and the permission check on confirm is the same one that ran on emission. (It used
  to carry only the agent, so confirming a delete from an **org** agent was refused
  with "no writable Jira source connected to this agent" — about an agent that had
  just written to that very card. If you ever see a refusal on confirm that
  contradicts a write that just succeeded, that's the shape of it.) Per-source
  `allow_agent_write` still gates whether a source accepts writes. Don't enumerate
  all of them from memory; discover them with `listTools` (or `/mcp`) and consult
  the handbook.
  - **SharePoint writes need no ids** (since 2026-10, AV-2759). `microsoft_sharepoint_write`
    (`create_folder`/`create_file`/`copy`), `microsoft_sharepoint_upload` and
    `microsoft_sharepoint_delete` take site and library from the agent's writable
    SharePoint source: `site_id`/`drive_id` are **optional** (only `action`, or
    `file_name`+`content`, or `item_id`). `file_name` takes subfolders, read from the
    library root as the listing shows them (`"/Source folder/TESTE/a.md"`). On a source
    limited to folders, a relative path works only when its first folder already exists in
    the destination (`"TESTE/a.md"`); otherwise it is refused with the absolute path ready to
    use, so a NEW subfolder goes by the absolute path. The library name is not part of the
    path, and `..` never leaves the source (encoded or not).
    With more than one SharePoint source, pass `datasource_name` (the source name); the
    refusal names the candidates. A source name or `"Documentos"` passed where an id goes
    is read as what it is, never sent to Graph; the source scope still bounds every write.
  - **Outlook meetings: the full CRUD** (since 2026-11, AV-2863). `microsoft_calendar_read`
    returns everything Outlook shows per event — `categories`, `type`
    (singleInstance/seriesMaster/occurrence/exception) + `seriesMasterId`, the series rule
    as text, `sensitivity`, `showAs`, `isCancelled`, the Teams link, `isOrganizer`, and
    each attendee with `type` (required/optional/resource) and `response`. Filter by the
    Outlook **category** (`category`), never by a tag in the title; `list_occurrences`
    (series or occurrence id) lists a series' dates, `list_categories` the categories
    USED in a period (no colour). `microsoft_calendar_create` takes `categories`,
    `attendees` + `optional_attendees` and a `recurrence` object (`frequency`, `interval`,
    `days_of_week`, `day_of_month`, `week_of_month`, `month` and exactly ONE end:
    `end_date` | `occurrences` | `no_end`) — a malformed one is refused with
    `OUTLOOK_RECURRENCE_INVALID` and nothing is created. `microsoft_calendar_update`
    (now on the hub) changes attendees **by difference** — `add_attendees`,
    `add_optional_attendees`, `remove_attendees`; `replace_attendees` only when the whole
    list must go — and, on an occurrence id, `scope`: `occurrence` | `this_and_following`
    (the series ends the day before and a continuation is created; the result returns
    both ids) | `series`. `microsoft_calendar_cancel` cancels a meeting YOU organized and
    notifies attendees with `comment`. It needs the agent's delete permission for the Outlook
    calendar, like `microsoft_calendar_delete`, and **never runs on the call**: it returns
    `pending_confirmation` with a `confirmationId` and a summary naming the meeting and the
    scope. Show it to the person, and nothing is cancelled until `confirm_action`. If that
    answers `OUTLOOK_RESULT_UNKNOWN` or `OUTLOOK_CANCEL_UNCERTAIN`, the outcome is unknown and
    attendees may have been notified: check with `microsoft_calendar_read`, do not retry
    blindly. Someone else's meeting is refused (`OUTLOOK_CANCEL_NOT_ORGANIZER`) — decline it with
    `microsoft_calendar_respond` (`accept`|`tentative`|`decline`, `comment`,
    `send_response`, `proposed_start_datetime`/`proposed_end_datetime`, `scope`).
    **All-day events are dates, with no time zone:** pass `is_all_day` with `start_datetime`
    as the first day and `end_datetime` as the day AFTER the last (one day: `2026-11-05` and
    `2026-11-06`); reads return `startTime`, an exclusive `endTime` and `lastDay`. If a
    series date can't be determined safely, `OUTLOOK_ALL_DAY_DATE_UNKNOWN` refuses
    `this_and_following` before any write. Changing `body` keeps the Teams invitation
    (`OUTLOOK_TEAMS_BLOCK_NOT_FOUND` if it can't), and a continuation does not carry the
    series' attachments (`attachmentsNotCopied`).
    `microsoft_calendar_delete` removes WITHOUT notifying anyone and refuses your own
    meeting with attendees (`OUTLOOK_DELETE_WOULD_NOTIFY_ATTENDEES`); its old
    `send_notifications` param is gone.
  - **Outlook availability** (since 2026-11, AV-2896). `microsoft_calendar_availability`
    (`tools:read`, same Outlook calendar source as `microsoft_calendar_read`) returns the
    free/busy of the connected account plus `attendees` (by **e-mail**, up to 20) in
    `start_datetime`..`end_datetime` (ISO 8601, at most 31 days; a time without offset,
    `2026-12-08T09:00`, is the clock of `time_zone` — default the profile's — and an
    invalid `time_zone` is refused, AV-3267) and SUGGESTS the slots of
    `duration_minutes` (default 30) when everyone is free, inside each person's working
    hours in their own time zone (`respect_working_hours: false` to ignore them), like the
    Outlook Scheduling Assistant. Someone whose calendar could not be read (outside the
    company, not shared) comes back with `readable: false` and a `reason`, and is NOT in the
    suggestions — never report them as free. It only reads: book with `microsoft_calendar_create`.
  - **Microsoft To Do and Planner** (since 2026-11, AV-2896), through the agent's PERSONAL
    Tasks source (Microsoft 365 → Tasks). `microsoft_tasks_read` (`list_todo_tasks`,
    `list_todo_lists`, `list_plans`, `list_buckets`, `list_planner_tasks`) finds lists, plans and
    buckets by NAME and returns each task with a short `task_ref` (`tk-…`).
    `microsoft_tasks_write` creates/updates (`create_todo`, `update_todo` — `completed`
    true/false closes/reopens —, `create_planner`, `update_planner` — `bucket` moves,
    `assign`/`unassign` by e-mail, `progress`). Dates are days (`due` YYYY-MM-DD).
    More actions: read `get_plan`, `list_group_plans` (`group_id`), `get_bucket`,
    `get_task_details`, `list_task_comments`, `list_checklist`, `list_links`, `lists_changes`;
    write `create_list`, `rename_list`, `create_plan`, `rename_plan`, `create_bucket`,
    `rename_bucket`, `update_task_details`, `add_comment`, `add_checklist_item`,
    `update_checklist_item`, `add_link`.
    `microsoft_tasks_delete` never deletes on the call: it returns `pending_confirmation`; nothing
    is deleted until `confirm_action`. With `what` it deletes a To Do `list`, a Planner `bucket`,
    a `checklist_item`, a `link` or a `comment` (`comment_id` from `list_task_comments`). A name that matches more than one list/plan/task comes back
    as options — ask, never pick. If the account has not granted tasks yet, the reason
    `reconnect_required` tells the person to use "Liberar tarefas" in Integrations → Microsoft 365.
  - **Microsoft Teams** (in the hub since 2026-11, AV-2896), each part through ITS source on the
    agent: channels (`teams`), meetings (`teams_meetings`) and the person's chats (`teams_chats`).
    `microsoft_teams_read` lists teams/channels/messages and reads a team, a channel, members,
    tabs, the channel files folder, one message, its replies and hosted contents, associated
    teams, installed apps and custom emojis. Team and channel go BY NAME (`team`, `channel`) or by
    the short ref the lists print (`tm-…`, `cn-…`) — the Graph id never shows; an ambiguous or
    unknown name comes back with the options. Message ids come from `list_messages`.
    `microsoft_teams_send` posts in a channel and `microsoft_teams_manage` replies in a thread,
    edits your message, reacts, creates/updates a channel, adds a member, adds a website tab,
    creates a custom emoji or notifies your own feed. Posting, replying, editing and adding a
    member return `pending_confirmation` — nothing happens until `confirm_action`.
    `microsoft_teams_delete` (delete a channel, remove a member) also needs the agent's Teams
    delete permission and a person. `microsoft_teams_chats_read` / `microsoft_teams_chat_send` /
    `microsoft_teams_chat_manage` find a chat by person, topic or `chat_ref` (never the id): read,
    members, pinned, replies; send or reply; create a new chat (by e-mail), edit your message,
    react, pin/unpin — creating and editing also go through `confirm_action`.
    `microsoft_teams_meetings_read` also lists a meeting's recordings (`list_recordings`, same
    `meeting_ref`) and hands one over as a file (`get_recording`, up to 25 MB), and reads ad hoc
    calls ("Meet now", 1:1, group): `list_call_transcripts` → `call_ref` → `get_call_transcript`.
    `microsoft_teams_manage` `create_meeting` / `get_meeting` / `update_meeting` handle a standalone
    online meeting by its join link; `microsoft_teams_delete` `what: 'meeting'` deletes one.
  - **Outlook contacts and people/presence** (since 2026-11, AV-2896), each through its PERSONAL
    source (Microsoft 365 → Contacts / People). `microsoft_contacts_read` searches contacts (name,
    company, e-mail) and returns a short `contact_ref`; `_write` creates/updates contacts and
    folders; `_delete` returns `pending_confirmation` (needs the agent's Outlook contacts delete
    permission). `microsoft_directory_read` reads me, manager/reports (by e-mail), groups, people,
    `find_people` and Teams presence; `microsoft_directory_write` sets YOUR presence and status
    message (never someone else's); the profile photo goes through `confirm_action`.
    Microsoft 365 groups live in the same People source: `microsoft_directory_read` lists them
    (`list_groups`, `group_members`, `group_calendar`, `group_threads`…) by name or `group_ref`;
    `microsoft_groups_manage` creates/updates groups and, with `confirm_action`, adds/removes
    members and owners or replies in a thread; `microsoft_groups_delete` deletes one (needs the
    agent's groups delete permission and a person).
  - **Microsoft 365 search** (since 2026-11, AV-2896): `microsoft_search` searches one service at a
    time (`scope`: mail, calendar, chats, files) ONLY inside what the agent's sources cover —
    a folder-scoped source or a shared mailbox is refused with the reason, and files outside the
    sources are dropped (the count comes back). `action: 'copilot'` returns OneDrive passages
    (Copilot license); SharePoint-wide Copilot is refused. People source also lists sensitivity
    labels; meetings source lists your webinars and their sessions.
    `microsoft_subscriptions_manage` turns a source's change notifications on/off (`status`,
    `create`, `renew`, `reauthorize`, `delete`; mail, calendar or SharePoint source by name) — the
    destination is always AFL itself, never a URL you pass; `create` and `delete` come back as
    `pending_confirmation` (settle with `confirm_action`). Members, tabs and
    channel changes need the admin package; new chats, apps, emojis and notifications need the
    person's "Liberar recursos do Microsoft 365" — the refusal says which one is missing.
  - **Outlook replies and mailbox housekeeping** (since 2026-11, AV-2896), through the agent's
    Outlook (email) source with write enabled. `microsoft_mail_reply` answers IN the same thread:
    `reply`, `reply_all` or `forward` (`to` required) with `comment` — the original is quoted on its
    own; `as_draft: true` only saves a draft. Sending returns `pending_confirmation`; nothing leaves
    until `confirm_action`. `microsoft_mail_manage` marks read/unread, flags, categorizes, sets
    importance and copies (`message_ids` up to 50), adds/removes attachments on drafts, creates and
    renames folders; `send_draft`, `delete_folder` and `delete_permanently` (skips Deleted Items, no
    undo) also wait for `confirm_action`, and the two deletes need "Permitir exclusão" on the agent.
    `microsoft_mail_read` gained `get_mime` (raw headers), `changes` (what changed in a folder since
    the returned `cursor`) and `mail_tips` (out-of-office, full mailbox) for `emails`. When the source
    allows only some folders, every action stays inside them and no new folder is created.
  - **Shared mailboxes and Outlook settings** (since 2026-11, AV-2896). A shared mailbox is a
    property of the Outlook (email) SOURCE (`sharedMailbox` in its config, "Caixa compartilhada" in
    the form); every mail tool takes `mailbox` to pick among the mailboxes the agent's sources
    grant (`me` = the account's own). A mailbox no source grants is refused with the ones that
    exist; two shared mailboxes and no `mailbox` is a question, never a guess.
    `microsoft_outlook_settings_read` reads the automatic reply, time zone, language, working
    hours, inbox rules, categories and Focused Inbox overrides; `microsoft_outlook_settings_write`
    changes them. Turning the automatic reply ON and a rule that forwards return
    `pending_confirmation`; deleting a rule, category or override needs "Permitir exclusão" and
    `confirm_action`. A source limited to some folders cannot change mailbox-wide settings. When
    the account has not granted the Microsoft 365 package, the reason says to use "Liberar recursos
    do Microsoft 365" in Integrations → Microsoft 365.
  - **Calendars, sharing and rooms** (since 2026-11, AV-2896). Calendar tools take `mailbox` too:
    someone else's or a shared calendar granted by an Outlook (calendar) source. `microsoft_calendar_read`
    gained `changes` (what changed since the returned `cursor`), `list_permissions`, `list_rooms`,
    `list_room_lists` and `get_room` (rooms need the admin approval of the Microsoft 365 package);
    `microsoft_calendar_availability` gained `mode: "outlook_suggestions"` (Outlook's own finder, with
    `rooms`). `microsoft_calendar_manage` creates/renames/deletes calendars, shares the calendar and
    changes or removes someone's access, forwards an invite, snoozes or dismisses reminders, attaches
    files to events and updates rooms. Sharing, access changes, forwarding and room updates return
    `pending_confirmation`; deleting a calendar also needs "Permitir exclusão".
  - **OneDrive housekeeping and sharing** (since 2026-11, AV-2896). `microsoft_onedrive_manage` moves,
    renames, deletes, creates share links, invites people and removes access, inside the folders the
    OneDrive source grants (the source's own folder cannot be moved, renamed or deleted). Links,
    invites and access removal return `pending_confirmation`; delete also needs "Permitir exclusão"
    for OneDrive. `microsoft_onedrive_read` gained `versions`, `permissions`, `thumbnails`,
    `preview`, `sensitivity_labels`, and — for a source without folder restriction — `list_drives`
    and `changes` (with `cursor`).
  - **SharePoint lists** (since 2026-11, AV-2896). `microsoft_sharepoint_lists_read` reads the lists
    MARKED in the agent's SharePoint sources (items with OData `filter` and `cursor`, columns with their
    internal names, item versions, changes); `microsoft_sharepoint_lists_write` creates/updates/deletes
    items and columns there and creates new lists on a source's site (a new list is outside the source
    until someone marks it). Deleting needs "Permitir exclusão" for SharePoint.
  - **OneNote** (since 2026-11, AV-2896). Needs the agent's PERSONAL OneNote source.
    `microsoft_onenote_read` lists notebooks/sections/pages (by name) and returns a page's text;
    `microsoft_onenote_write` creates notebooks, sections and pages and appends to a page;
    `microsoft_onenote_delete` returns `pending_confirmation` and never runs without a person.
    `site_id` reaches a SharePoint site's notebooks only for sites of the agent's SharePoint sources.
  - **`jira_mudar_status` walks the workflow.** Pass the DESTINATION status
    (`"CLOSED"`), not the next hop: when the workflow requires intermediate states
    it advances on its own while the next step is unambiguous, and returns the
    `path` it took. Where the workflow branches it stops and lists the options
    rather than picking your team's process for you. A card already in the target
    is a declared no-op (`alreadyInTargetStatus`), never an error. So don't loop
    `jira_descobrir { kind: "transitions" }` + one hop at a time — that was 13
    calls to close 3 cards.
  - **`google_gmail_send` replies INSIDE the thread.** Pass `reply_to_message_id`
    = the `id` `google_gmail_read` returned; it derives the thread, the RFC 5322
    `In-Reply-To`/`References` headers, the thread's subject and the recipient, so
    the reply lands in the original conversation in Gmail *and* in Outlook/
    Thunderbird. `to` and `subject` are optional **only** in that case — the
    `inputSchema` marks just `body` (plus `agentId`) as required because the
    requirement is CONDITIONAL, not because a plain send may omit them: a send
    without `reply_to_message_id` that drops `to`/`subject` is refused by the tool
    with a message naming exactly what is missing, and nothing goes out. If the
    original message can't be read, the reply is refused too, rather than leaving
    as a loose "Re:" email that splits the conversation in two. Manual fallbacks
    when you only have part of it: `thread_id` (threads in Gmail only, and needs
    the same subject as the thread) and `in_reply_to`/`references` (thread
    everywhere else).
  - **GitHub: write files with `github_files_commit`, branch with `github_branch_create`**
    (since 2026-10, AV-2642). `github_files_commit` `{ agentId, repo, branch, message,
    files: [{ path, content, encoding? }] }` writes N files in ONE atomic commit (create
    or overwrite; it never deletes; the rest of the repo is untouched). **A file that
    already exists on AFL — a page, PDF, image or document a tool generated — goes BY
    REFERENCE** (since 2026-10, AV-2673): `{ path, file_key }` (the `file_key` from
    `meus_arquivos` or the tool's `s3Key`) or `{ path, file_url }` (the
    `/api/documents/d/…` link of its `[AFL_FILE_URL:…]`, or of a squad's
    `[ARQUIVOS DA EXECUÇÃO]`). The server reads the whole file, any size up to the
    commit cap — don't pull the HTML through `consultar_pagina_web` (it caps at 60k
    characters) and don't retype it. Exactly one source per file (`content` +
    `file_key` together is refused); only YOUR files (the caller's; the agent owner's
    only if generated in this same turn); an external URL is refused, never fetched. The branch must
    exist — `github_branch_create` `{ agentId, repo, branch, from_branch? }` makes one
    from the repo's default branch. Review flow: branch → commit → `github_pr_create`.
    A protected branch or a repository ruleset refuses direct commits, with no retry
    (the error says so: commit to a new branch and open a PR). If someone else pushes mid-commit, it is redone on top of
    their work, never forced. Limits: 100 files / 5 MB per commit; `.github/workflows/`
    is refused (no `workflow` OAuth scope). Overwriting an executable keeps its
    executable bit; a path that is a symlink, a submodule or a folder is refused. A
    "Sem acesso ao repositório" reply means the connected account can't see the repo
    (renamed, deleted, access revoked): report it, don't create a branch. Every GitHub
    write — issues, PRs, comments, branch, commit — checks the source's **write**
    permission at execution. A read-only GitHub source is refused with "ative a escrita
    na fonte". The repo must be on a WRITABLE source's list, and a writable source that
    lists no repo blocks writes. A deactivated source counts for nothing (no read, no
    write). Before AV-2642 the hub let issue/PR writes through a
    read-only source. **HubSpot** does the same since AV-2630: `hubspot_crm_create`,
    `_update`, `_note`, `_attach`, `_activity` and `_delete` need the source's effective
    write (source ∧ link). A read-only HubSpot source still reads (`hubspot_search`,
    `datasource_hubspot`); writes are refused with "Escrita não permitida" naming the
    source and where to switch it to "Leitura e escrita", before any call to HubSpot.
    `hubspot_crm_delete` also needs the agent's "Permitir exclusão".
  - **`jira_criar_issue`: `epic` and `parent_key` both take an issue key.** The
    epic is applied as the issue's parent, and `parentApplied` in the result tells
    you whether it took — no second read needed.
  - **WhatsApp: `send_whatsapp_message`, `whatsapp_audio_send`, `whatsapp_call_reject`**
    (`tools:write`), plus the read `whatsapp_messages_analyze` (`tools:read`).
    `send_whatsapp_message` `{ agentId, phone, message, contact_name?,
    datasource_name? }` — **always prefer `phone`** (country code included,
    `5511999999999`): sending by number does not depend on the address book.
    `whatsapp_audio_send` turns `audio_text` (≤2000 chars) into a voice note by TTS.
    `whatsapp_call_reject` `{ agentId, enabled, message?, reject_video_only? }`
    CONFIGURES automatic call rejection for the whole number — it does not hang up a
    call in progress.

    **Three paths reach WhatsApp; pick deliberately.** The direct tool is a
    **deterministic FACT** (you supply the number and the text, no model decides
    anything). `chat_with_agent` is **JUDGEMENT** — the agent decides *what* to say.
    A squad's `send_whatsapp` action is **ORCHESTRATION** — the squad decides *when*.
    All three land on the same executor and the same gate, so the tool is not a way
    around a permission; it is a way around paying an LLM for a deterministic act.

    **The NUMBER is a data source, and it decides everything.** A connected number is
    a `whatsapp_data` source that must be **linked to the agent** — same gate as
    Jira/HubSpot. What follows from that:
    - **No carrier agent, no WhatsApp.** `execute_tool` (agent-less, org scope)
      REFUSES all four: without an agent there is no source, and without a source
      there is no outbound number. This is deliberate — it is what stops an org agent
      from sending through the personal number of whoever paired it.
    - **Two sources, no automatic pick.** The same number can carry several sources
      with different **scopes** ("Support" = 3 groups, "Sales" = another list). With
      more than one linked, the tool REFUSES (`WHATSAPP_SOURCE_AMBIGUOUS`) and names
      the candidates *with each one's scope* — that scope is how you choose. Pass
      `datasource_name` (exact name, substring, or the source id). It never picks one
      for you: sending through the wrong number is irreversible.
    - **Empty scope means the WHOLE number**, not "no conversations".

    **Writes need source ∧ link**: the source's `allow_agent_write` AND the
    agent-link's `allow_write`, re-checked on every call. Every refusal names the
    source and the fix, and none of them comes back as success — surface them
    verbatim and **never claim the message went out**:
    `WHATSAPP_SOURCE_NOT_CONNECTED` (link the source to this agent — the integration
    may well exist; the LINK is what is missing) · `WHATSAPP_SOURCE_AMBIGUOUS` (pass
    `datasource_name`) · `WHATSAPP_SOURCE_READ_ONLY` (the owner enables "allow write"
    on the source **and** on its link to this agent) · `WHATSAPP_TARGET_OUT_OF_SCOPE`
    (the recipient is outside this source's conversation list — **not** a connection
    or permission failure; use a source that covers them) ·
    `WHATSAPP_SETTING_OUT_OF_SCOPE` (`whatsapp_call_reject` from a restricted-scope
    source: the effect is number-wide, so only a source reaching the whole number may
    set it — true even with write enabled) · `APPROVAL_REQUIRED` (**double opt-in**:
    auto-approve WhatsApp in the user's profile AND on the agent; nothing was queued,
    so do not report the message as "pending") · `TIMEOUT` (the channels-service did
    not answer within 15s/30s — the call fails cleanly instead of hanging; retry).

    **Two WhatsApp tools deliberately do not exist on the hub.**
    `whatsapp_messages_sync` — there is nothing to sync, history is written in real
    time; use `whatsapp_messages_analyze`. And `save_contact` — AFL keeps no address
    book of its own (the contact list is a synced copy of the phone's), so to reach
    someone new call `send_whatsapp_message` with `phone`. If a user asks for either,
    say what replaces it; do not report a contact as saved.
  - **Web pages: `criar_pagina_web` → `listar_paginas_web` → `consultar_pagina_web`
    → `editar_pagina_web` → `consultar_pagina_web` again.**
    Creating returns the page's `url`; editing takes that same `url` and publishes
    a NEW version. When the user refers to a page that already exists without
    giving you the link ("edit that report page"), call `mcp__afl__listar_paginas_web`
    `{ agentId, busca?, limit? }` (`tools:read`) — it lists the pages generated for
    this user, newest first, each with the `url` ready to pass to the editor.
    **Do not recreate a page to change it:** recreating loses everything the
    original brief didn't repeat. For a brand identity, pass the skill's stylesheets
    in `estilos` (`["asset://<slug>/tokens.css"]`) — see "Brand kit for pages" under
    skill attachments.
  - **`mcp__afl__consultar_pagina_web`** `{ agentId, pagina, formato?, busca?,
    limite_chars? }` (`tools:read`) **reads the page's content** — the piece that was
    missing from that chain. Use it **twice**:
    - **After `editar_pagina_web`, before saying the change was made.** The editor's
      `instrucoes` mode finishes in the BACKGROUND and can fail after having answered
      "dispatched", so "I edited it" is an unverified claim until you look. If the
      section you asked for is not there, it was **not** applied — say so and redo it.
      Same rule as `ler_app_web` for AFL Apps.
    - **Before `editar_pagina_web` with `substituicoes`**, because `de` must match the
      page's text LITERALLY. Reading gives you the exact string instead of a guess —
      guessing is the usual cause of "no substitution matched".
    Three formats, cheapest first: `estrutura` (title + section index — enough for "did
    section X land?"), `texto` (default, visible text without tags) and `html` (raw, to
    copy an exact snippet). `busca` returns only the passages citing a term, accent- and
    case-insensitive, with the surrounding context — and the snippets come back with the
    ORIGINAL accents and casing, which is exactly what a `de` needs. A page is tens of
    KB, so content is capped and any cut is announced (`truncado: true`): **cut content
    is not missing content** — refine with `busca` before concluding a section is absent.
- **List the documents of an agent's knowledge base** → `mcp__afl__list_knowledge_documents`
  (`tools:read`) `{ agent_id, page?, limit? (≤100, default 20) }` — the "Documents" tab:
  `id`, `title`, `isCritical`, `processingStatus` (pending/processing/completed/**failed**),
  `semanticIndexing` and `injected` (a critical doc is in the prompt NOW). Paginated:
  `hasMore: true` = ask for `page + 1` (`total` is exact on personal agents; on organization
  agents it is `null` while there is a next page). `LISTAGEM_INDISPONIVEL` is a read failure,
  **never** an empty base — do not tell anyone the base is empty from it.
- **Put a document INTO the knowledge base** → `mcp__afl__create_knowledge_document`
  (`tools:write`) `{ agent_id, title, content | file_key | file_url | youtube_url, filename?,
  source_url?, is_critical? }` — the symmetric write to `search_knowledge_base`, and the
  one to reach for when migrating content into AFL. `agent_id` is required (`title` too, except
  with `file_key`, where it defaults to the file's original name) and exactly one body (`content` / `file_key` / `file_url` / `youtube_url`) must be present — a
  call with no body is refused before it goes anywhere. **`youtube_url`** (youtube.com /
  youtu.be only — any other host is refused; **personal agents only** — on an organization
  agent it is refused with `YOUTUBE_SO_EM_AGENTE_PESSOAL`, as is a YouTube page passed in
  `file_url`, and nothing is stored or charged): with captions the transcript is stored at once
  (`method: "captions"`, with `id`); without them the audio is downloaded and transcribed
  **in the background** (Whisper, paid) and the answer is `outcome: "pendente"` with **no
  id** — nothing is stored yet; the document shows up in `list_knowledge_documents` only when
  it finishes (minutes), and not at all if the download fails. It is a thin facade over
  `gerenciar_documentos` `op: "adicionar"` (same executor, same permissions, same
  asynchronous extraction/vectorization).
- **Mark/unmark a document as critical, or rename it** → `mcp__afl__update_knowledge_document`
  (`tools:write`) `{ agent_id, document_id, is_critical?, title? }` (at least one of the two)
  — facade over `gerenciar_documentos` `op: "atualizar"` without content, the same update
  as the screen's "Always consider". **Cap: only the 3 most recent critical docs enter the
  prompt** — marking one may push the oldest out: tell the user, and relay
  `displacedFromPrompt` (the pushed doc stays in the base, just out of the prompt). Unmarking
  puts the document back into semantic search after async indexing. Only documents you
  uploaded (`not_found` otherwise, also for a document of another agent); org agent: also
  Train/Administer or org admin.
- **Retry a document whose processing failed** → `mcp__afl__reprocess_knowledge_document`
  (`tools:write`) `{ agent_id, document_id }` — facade over `op: "reprocessar"`, the screen's
  "Try again": only `failed` (or stuck pending/processing) documents uploaded from a FILE, by
  you; pasted text is `DOCUMENT_NOT_RETRYABLE`. Asynchronous — it says the extraction is
  queued again (it spends extraction again), never that it finished; confirm with
  `list_knowledge_documents`.
  Its counterpart is **`mcp__afl__delete_knowledge_document`** `{ agent_id, document_id }`
  (`tools:write`, facade over `op: "remover"`): the removal is permanent, so the answer is
  `pending_confirmation` with a `confirmationId` — **nothing is removed until you call
  `confirm_action`** with it. On a personal agent only documents you uploaded can be removed.
  **Organization agent: writing (add/remove) needs the Train or Administer permission on that
  agent, or organization admin** — the base answers everyone who talks to the agent, so
  Interact alone is refused (`KNOWLEDGE_WRITE_FORBIDDEN`, nothing stored); with the right
  permission you can remove any document of that agent, whoever uploaded it. **Indexing is asynchronous** — a search fired immediately after may still
  return nothing; confirm with `list_knowledge_documents` before concluding anything. And
  `is_critical: true` documents are **injected into the prompt, not indexed**, so
  `search_knowledge_base` will never return them: verify those by asking the agent to
  quote a literal line (and note that only the 3 most recent critical docs reach the
  prompt).
- **Feed the knowledge base (full surface)** → `mcp__afl__gerenciar_documentos` (`tools:write`)
  `{ agentId, op: "adicionar", titulo, conteudo? | file_key? | file_url?, nome_arquivo?,
  is_critical? }`. `conteudo` is already-extracted text; **`file_key`** takes a file
  exported from another integration (same interchangeable key as `jira_anexar_arquivo`)
  and **`file_url`** an http(s) file. PDF/DOCX/DOC/TXT/MD are extracted, audio/video
  (MP3/WAV/M4A/OGG, MP4/WEBM/MOV) is transcribed — then vectorized. It is
  **asynchronous**: the result comes back `processingStatus: "pending"` and the content
  is only searchable once processing finishes (check with `op: "listar"`). The format
  is inferred from the file name, so pass `nome_arquivo` (e.g. `"ata.pdf"`) when the
  key/URL has no extension. Unsupported formats (e.g. `.xlsx`) are rejected — read the
  data with the integration's own tool and pass the text as `conteudo`. `op: "remover"`
  is destructive (goes through `confirm_action`).
- **Save an important memory** → `gerenciar_documentos` `{ agentId, op: "memorizar",
  lembrete: "<one self-contained sentence>" }`. The item is appended to the agent's single
  "Memórias importantes" critical document, so every reminder shares **one** of the 3
  prompt slots — never create one critical document per reminder with `adicionar` (each
  new critical doc pushes the oldest one, e.g. the ChatGPT import, out of the prompt). The
  result carries `itemCount`, `injected` and, when the document is created and evicts
  another one, `displacedFromPrompt`. `CHAT_MEMORY_FULL` = the list hit its size cap
  (~16 KB, or the document cap if lower); nothing was saved. `duplicate: true` = the item
  was already in the list; nothing was saved. `critical: false` = the person switched the
  list to smart mode: the item goes into it without taking a critical slot. Same write
  permission as `adicionar`.
- **Forget something about the person** → `gerenciar_documentos` `{ agentId, op: "esquecer",
  termos: ["…"] }` (1–5 literal terms, personal agent only). One call removes the term
  from every place memory keeps it for the token's user: chat notes (`agent_chat`),
  profile facts, Life Memory episodes and entities. Uploaded documents that mention it
  are **not** deleted — they come back in the result so you can `op: "remover"` them explicitly.
  It returns **`success: false`** when nothing matched, when removal was partial, when a
  term is too short or too generic (over the per-kind cap, nothing is deleted), and on
  an organization agent — never tell the user it was forgotten unless the call
  succeeded. The current conversation's own history still holds the value.
- **Update something already saved** ("it changed: X is now Y") → `gerenciar_documentos`
  `{ agentId, op: "substituir", titulo, conteudo: "<new value>", termos: ["<OLD value, literal>"] }`
  (or `document_id` of the old note instead of `termos`) — never `op: "adicionar"`, which
  leaves the old note active. It writes the new note first, then deletes the old one, and
  with `termos` (personal agent) clears the old value from profile facts, Life Memory
  episodes and entities. Only notes the agent saved from chat (`agent_chat`) are replaced;
  an uploaded document is refused (use `op: "remover"`, which confirms). `success: false`
  means nothing was replaced — or, with `error: "substituicao_parcial"`, that BOTH notes are
  now active; `data.lifeMemory.estado` says whether memory was cleared (`limpa`) or not.
- **Read YOUR OWN Life Memory** → `mcp__afl__get_life_memory` (`agents:read`, read-only)
  `{ view?: "summary"|"entries"|"patterns"|"insights", organization_id?, limit? }` — what the
  Life Memory page shows: `summary` (counts), `entries` (timeline: themes, entities,
  decisions, tone), `patterns`, `insights`. It is ALWAYS the token's own person — there is no
  parameter to read someone else, and an **organization key without a person is refused**
  (`blocked`). Without `organization_id` it is the personal memory; with it (or with an
  organization-bound key, which reads only its organization) the memory inside that
  organization, for an **active** member only. A read failure is an error saying
  "indisponível" — never treat it as "nothing remembered". Reading does not mark insights as
  read.
- **Generate a file** → `mcp__afl__criar_documento` (`tools:write`)
  `{ agentId, formato: "xlsx"|"docx"|"pptx"|"pdf"|"md"|"html", titulo, conteudo }`.
  Synchronous: when it returns, the file already exists in storage. Read **`data.url`**
  (download link) and **`data.s3Key`** — the key works as `file_key` and the URL as
  `file_url` in the tools that attach/upload (`jira_anexar_arquivo`,
  `hubspot_crm_attach`, `gerenciar_documentos`, `microsoft_onedrive_write`,
  `google_drive_create`). That closes *generate → attach* without going through
  `chat_with_agent`. Never build a URL out of the chat marker text.
  `conteudo` is a different shape per format, and passing the wrong one silently
  produces a near-empty file: `secoes[]` for pdf/docx/md/html (`{ titulo, texto,
  tabela?, grafico?, imagem_url? }`, `texto` in Markdown — never raw HTML tags),
  `planilhas[]` for xlsx (`{ nome, colunas, linhas }`, plus an optional `estilos`
  for colors/sizes — visual formatting IS supported, don't tell the user to format
  by hand), `slides[]` for pptx.
- **PPTX specifics** (`criar_documento` `formato: "pptx"`) — a slide is
  `{ titulo, conteudo, notas?, bullets?, colunas?: [{ titulo, conteudo }], tabela?,
  grafico?, graficos?, cartoes?, layout? }`. Traps worth knowing:
  - The slide's `conteudo` **coexists** with `bullets`, `tabela` and `grafico` (the
    text renders above the element) — you do not have to choose one.
  - `layout` accepts `capa | secao | conteudo | duas_colunas | imagem | imagem_texto
    | imagem_fundo | citacao | tabela | grafico | dois_graficos | cartoes |
    encerramento`. Anything outside
    that list is **ignored without error** and the layout is inferred from the
    fields you filled — so a typo reads as "the layout parameter did nothing".
  - `incluir_capa` (default `true`) generates a cover from `titulo`. Pass `false`
    when your **first slide already is the cover**, otherwise the deck ships with
    two covers in a row and every slide number is off by one.
  - **Indicator cards**: `layout: "cartoes"` with `cartoes: [{ rotulo, valor,
    variacao?, tendencia?: "alta" | "queda" | "neutro", detalhe? }]`, 1 to 8 per
    slide. `valor` and `variacao` are text you already formatted (the tool never
    computes or formats numbers). The variation color comes only from `tendencia`;
    without it the color is neutral, never inferred from the sign.
  - **Several series**: `grafico: { tipo, labels, series: [{ nome, valores }] }`
    instead of `valores`. **Two charts**: `layout: "dois_graficos"` with
    `graficos: [spec, spec]` (exactly 2, each with its own `titulo`).
  - **Chart options** (`grafico.opcoes`, PPTX only, all optional): `mostrar_valores`,
    `legenda` (`inferior | superior | direita | esquerda | oculta`), `formato`
    (`inteiro | decimal | moeda | percentual`; `percentual` reads percentage points,
    76.09 renders 76,1%), `tamanho_valores`. Bar/line only: `grade`, `eixo_categorias`,
    `eixo_valores`, `min`, `max`, `rotacao_rotulos`, `tamanho_eixos`,
    `ocultar_eixo_valores`. Bar only: `orientacao` (`vertical | horizontal`),
    `agrupamento` (`lado_a_lado | empilhado | percentual`). Line only: `suavizar`,
    `marcadores`, `espessura_linha` (1 to 6). Pie/doughnut only: `mostrar_percentual`.
    An unknown option, or one the chart type does not draw, **fails the call**.
  - An inconsistent spec **fails the call** and the error names the slide: a series
    whose length differs from `labels`, a non-numeric value, more than one series in
    `pie`/`doughnut`, more than 8 cards, or a field the layout would not draw.
  Use `design: "manual"` when you built rich slides yourself — it renders exactly
  what you sent and skips the AI layout pass (`"auto"`, the default, is slower).
- **Brand the deck instead of shipping a generic one** — `marca: { base?,
  cor_primaria?, cor_secundaria?, fonte?, fonte_titulo?, logo_url? }` applies YOUR
  identity over the theme: titles, rules, table header and the first chart color
  take `cor_primaria`, the cover takes `cor_secundaria`, the fonts reach the
  package's own `theme1.xml` (not just the text boxes) and `logo_url` goes on the
  cover. Colors are hex; an invalid one is ignored rather than failing the call.
  Without `marca` the deck carries AFL's identity. Also worth knowing: slides now
  ship at the **modern 16:9 size** (12192000×6858000 EMU), so pasting them into a
  current deck no longer rescales the content.
- **The download link is a BEARER capability.** `data.url` (`/api/documents/d/<token>`)
  is HMAC-signed, opens **without authentication** and **does not expire** — for
  `criar_documento`, `renderizar_pdf` and the `editar_*` tools alike. `isPublic: false`
  in the response describes the storage object's ACL, not the link. Whoever receives
  the URL downloads the file: treat it as a secret, don't post it in an open channel
  and don't reason about it as an internal URL.
- **Render a page/HTML as a faithful PDF** → `mcp__afl__renderizar_pdf` (`tools:write`)
  `{ agentId, html? | url?, titulo?, formato_pagina?, orientacao?, margens?, esperar_seletor? }`.
  Headless-browser render: preserves fonts, colors, positioning and page breaks — the
  PDF looks like the screen. This is NOT `criar_documento`, which builds a document from
  structured content using the AFL template and ignores HTML/CSS. The rule that decides it
  in one line: **an artifact with an identity of its own → `renderizar_pdf`; an artifact
  that should wear AFL's identity → `criar_documento`.** So "make me a report" →
  `criar_documento`; "save THIS page/HTML as PDF" → `renderizar_pdf`; and a report whose
  spec *is* fixed section order, brand hex colors, severity badges and conditional row
  colors → `renderizar_pdf`, because `criar_documento` would silently discard exactly the
  part that was specified. Same output contract
  (`data.url` + `data.s3Key`). Private/internal URLs are blocked; login-gated pages accept
  `headers`, but only for domains the renderer allows.
- **Edit a file you generated** → `mcp__afl__editar_documento` (routes by extension) or
  the direct ones `editar_planilha` / `editar_documento_word` / `editar_apresentacao`.
  Pass the **exact URL returned at creation** in `documento`; scope is the token's user,
  not the conversation. Each edit returns a **new** `data.url` — always use the latest.
  For a big spreadsheet, create it with the header + first batch and append the rest
  with `editar_planilha` `{ acoes: [{ intervalo: "A202", valores: [[…]] }] }` — a single
  call with thousands of rows truncates. PDF/MD/HTML aren't editable in place (regenerate).
- **`mcp__afl__execute_tool`** (scope-gated) — agent-less **org** tool call: run a
  named tool directly in the token's organization context without picking an agent.
  Use only when you have no suitable agent carrier and know the exact `tool_name`.
  A native tool whose skill the owner **switched off** (e.g. `native-gerenciar-agentes`
  disabled or removed on the Alter) is refused with `reason: skill_desligada_pelo_dono`
  / `outcome: refused` — that is the owner's decision, not an outage; don't retry it
  through another tool.
- **`mcp__afl__execute_in_background`** (`tools:write`) → returns a `task_id`; fetch it
  later with **`mcp__afl__get_task_result`** `{ task_id }` (`tools:read`). Use for
  long/multi-step work so you don't block.
- **Squads** — `mcp__afl__run_squad` (scope `squads:run`) fires a squad
  asynchronously → returns a `run_id`; poll **`mcp__afl__get_squad_run`**
  `{ squad_id, run_id }` (scope `squads:read`) — the poll returns a **status projection** by
  default (run status + per step: status, timings, duration, error, and
  `hasContent`/`contentChars`), because polling used to re-download every finished
  step's full output on every call. Ask for content only when you need it:
  `fields: "full"` (everything, once at the end) or `step_key`/`step_id` (one step).
  **Content is not evidence of execution.** Each step also carries **`toolCallsCount`**
  (and `toolCalls` with tool name, status and duration when there were any).
  `toolCallsCount: 0` with a big `contentChars` means the agent only *wrote text* —
  a plan or a promise ("awaiting the knowledge-base lookup") — without consulting
  anything, and by every other field it looks exactly like a real dossier
  (`completed`, `hasContent: true`). **The counter can also lie in your favour**: one
  step made **three** calls, **all `ok`** in 37–45 ms, collected nothing, and reported
  "the analyses are processing, I will return with the consolidated data" — a background
  that does not exist. `ok` is a statement about the call, not about the data: read the
  tool *results*, and treat a suspiciously fast `ok` with an empty payload as a failure.
  **And the work may have happened in another turn:** a step that dispatched to a
  **background task** did not run those tools in this turn, so it carries
  **`backgroundTaskId`** (plus **`backgroundTaskError`** when that task failed) and
  **`toolCallsScope`** — `dispatch_turn` (the count covers the dispatch turn only) or
  `dispatch_turn_not_counted` (there is no count at all). There, `toolCallsCount: 0`
  or a missing count is NOT proof that nothing was done: fetch the evidence with
  **`mcp__afl__get_task_result`** `{ task_id: backgroundTaskId }`. A missing
  `backgroundTaskId` means NOT VERIFIED, never "there was no task". Same rule as `_meta.toolCalls` in
  `chat_with_agent`: cross the prose with the record. A step's `toolCalls` carry
  **`truncated`/`originalChars`/`deliveredChars`** with the same meaning as above —
  read them before concluding anything about *why* a step returned what it returned,
  because a cut result and a complete one are indistinguishable by `status` and
  duration alone. `baseContextTokens` shows the
  step's context floor — the input tokens it pays before any tool runs, which is
  what tells you whether a step is over-equipped with skills. A step touched by a
  review loop carries **`loopIteration`** — the number of loops that gate has
  already closed. It has to be read: there is **one row per step per run**, and a
  loop *resets* that row instead of adding one, so without this number a step
  reopened for the third time is indistinguishable from its first execution (same
  `attempt`, same `status`). The run envelope's
  **`totalTokens`/`totalCost`** (USD) are the aggregate consumption, and they are
  updated **during** the run (including while it sits in `waiting_approval`), not
  only at the end. They include **every round** of every step: a step reopened by a
  review loop or a "Redo" carries **`previousRounds`** — per earlier round, its
  `cost`/`tokens`, `failedAttempts` and `reopenedBy` (`kind: "review_loop"` with
  `checkpointName`/`optionLabel`, or `"redo"`); `olderRoundsTotals` sums the oldest
  ones. That is where a step costing far more than its siblings gets explained — the
  reviewer's note and name are not exposed.
  A step still in flight also carries its **deadline and proof of life**, so you can
  tell working from stuck without guessing: `timeoutSeconds`/`maxAttempts` (the
  contract that run froze), `elapsedSeconds`, `heartbeatAt`/`heartbeatAgeSeconds`,
  and `retrying`+`retryInSeconds`. Read it as: elapsed climbing with a **fresh
  heartbeat** = working; **stale heartbeat** = stuck; `retrying:true` = an attempt
  already failed (see `error`) and the next one is scheduled. A `running` step with
  `error` set is mid-retry, not healthy. `overdue`+`overdueSeconds` exist too, but
  are **anomalous and short-lived** — the deadline passed and nobody closed the step
  (executor process died), which the watchdog undoes in ~60–120s. **Not seeing
  `overdue` is the normal case, and is not evidence of health** — judge by heartbeat.
  The run envelope carries **`definitionDrift`** when the run is executing a frozen
  definition OLDER than the squad's current one. That is the answer to "I raised
  `timeoutSeconds` and the step still blew the old limit": a run keeps the snapshot
  it started with, and a manual step retry keeps it too — only a **new run** picks
  up the fix.
  Lost the `run_id` (new session, `run_squad`'s response is gone)? **`mcp__afl__list_squad_runs`**
  `{ squad_id }` (`squads:read`) lists that squad's runs, **most recent first** — same compact
  summary as each item, no step output.
  **Runs have a human name** (`name` + `nameSource`, both in `list_squad_runs` items and in the
  `get_squad_run` envelope): `nameSource: "auto"` = generated from the trigger (the squad's
  name template, a text field of the trigger contract, the round item label, or the first line
  of the message), `"manual"` = a person renamed it in the UI, `null` = a run older than the
  field. Refer to runs by `name` when talking to the user — that's how people identify them,
  not by `#3c7fe4a1`. Rename one with **`mcp__afl__rename_squad_run`** `{ squad_id, run_id, name }`
  (`squads:run`; `name: null` = back to automatic) — direct, no confirmation; only whoever
  triggered the run or an org/group admin of the squad (the owner, for a personal squad). `get_squad` shows the squad's
  `runNameTemplate` (`{{trigger.<key>}}`, `{{squad.name}}`, `{{date}}`; `null` = automatic rules),
  read-only through the hub.
  `page`/`limit` paginate (`limit` 1–100). Filter with
  `status` (one value or an array — `pending`, `running`, `waiting_approval`, `completed`,
  `partial`, `failed`, `cancelled`) and/or `start_date`/`end_date` (`YYYY-MM-DD`, over the run's
  creation date; `end_date` is **inclusive** — the whole day counts).
  **The ROUND, now** (AV-2971) — **`mcp__afl__run_squad_round`** `{ squad_id, periodo? }`
  (`squads:run`) fires the squad's CONFIGURED round (the whole target list, or the routine's
  single dispatch), the same "Rodar agora" of the UI. It builds the PLAN (how many runs, which
  items, estimated cost) and ALWAYS returns `pending_confirmation` with that summary — nothing
  runs until `confirm_action`; show the summary to the person (it is N paid runs). On confirm the
  round is created from the plan they saw (if the list changed meanwhile it is refused with
  `lista_mudou` — plan again); the squad's **daily cap** applies per item, and items that did not
  enter come back named with the cause. Same gate as `run_squad` (active squad with agent trigger
  on; owner on personal, ACTIVE member on org; group via the execution gate, fail-closed); an
  org key with no person is refused (`blocked`). `periodo: { inicio, fim }` (YYYY-MM-DD) fills
  `{{periodo}}` in each item. Configuring the round is `update_squad`'s job. Out of the
  architect's perimeter.
  **Levas** (the batches a round created) — **`mcp__afl__list_squad_rounds`** `{ squad_id, page?,
  limit? (1–50), origin? schedule|person, outcome? problem|done }` (`squads:read`), newest first,
  with live counts (`total`, `criadas`, `entregues`, `falharam`, `pendentes`, `naoEntraram`),
  `desfecho` and `roundPath`; `cobertura` says `total` and `haMais` — don't claim you saw them all
  without it. **`mcp__afl__get_squad_round`** `{ squad_id, round_id, include_messages? }` returns
  the items with each one's live run (`run.id` → `get_squad_run`) and why an item did not enter,
  plus estimated and real cost. A read failure is "unavailable", never an empty list.
  `mcp__afl__list_squads` (`squads:read`) lists
  the squads you can trigger **in the token's context** (see "Squad context" below) — pass `include_all: true` to also see **drafts**,
  which is how you find the id of a squad you just created (a direct `create_squad` is born a draft; inside the
  configuration architect it is born ACTIVE — the approved plan is the review). **`mcp__afl__create_squad`**
  (scope `squads:write`) creates a squad (DAG of steps): pass `name`, `steps[]` and
  `edges[]` — build steps from `list_agents` (agent-type step `config: { agentId }`).
  A step's `type` is one of **eight** (the sixth, `recipe`, is a deterministic read-only step with no
  LLM, behind `SQUAD_RECIPE_STEPS`; its contract is in the **`afl-recipe`** skill; the seventh, **`check`**,
  is a deterministic CHECK of an earlier step's output, no LLM, behind `SQUAD_OUTPUT_CHECK_STEPS`:
  `{ subject: { step, format: "json"|"text" }, sources?: [{ name, step, format }], rules: [...], maxLoops? }`
  with CLOSED rule kinds `json_schema`, `count`, `forbidden_terms`, `forbidden_patterns`
  (`email`/`cpf`/`cnpj`/`phone_br` only — no free regex), `numbers_grounded` (every pt-BR number —
  R$, %, p.p., 2,4x, 12.480, mil/mi/bi — must exist in an allowed source, 0.5% tolerance; years don't
  count) and `refs_exist`; `subject`/`sources` must be EARLIER steps. Approved → the run goes on and the
  next steps get the checked output too; rejected → with an `onOutcome: "rejected"` edge back to the
  author and `maxLoops` 1..5 the author redoes it with the reasons in its prompt, otherwise the step
  fails; the reasons are in `output.outputCheck` of `get_squad_run`; the eighth, **`document`**, DRAWS a
  file by CODE, no LLM, behind `SQUAD_DOCUMENT_STEPS`: `{ agentId, template: "asset://<slug>/<file>.html",
  sources: [{ name, step, kind: "json"|"text"|"recipe_data" }], render: { tool: "renderizar_pdf",
  fileName, options?, waitForSelector?, timeoutSeconds? }, output?: { template?, resumoApp? } }` — the
  template is an attachment of a skill enabled on `agentId`, carries ONE `<!--AFL:DADOS-->` marker
  (replaced by `<script type="application/json" id="afl-dados">`), loads its own JS by
  `<script src="asset://…js">` and sets `data-afl-documento="pronto"` on `<body>` when done; slots
  `{{data.<source>.<path>}}` and `{{lista(…)}}` fill the file name and the output text;
  `recipe_data` reads a recipe's `output.data` (structured rows); a missing source, invalid JSON or a
  template that never signals ready FAILS the step — no half document. Use it for any FIXED-layout
  document whose text an earlier step already wrote), and each one needs a **different `config`** —
  an incomplete `config` fails the whole DAG, so get it right up front:
  `agent` → `{ agentId, instructions?, readOnly?, failureMarker?, pageConformance? }` ·
  `automation` → `{ automationId }` ·
  **`approval`** (human gate, pauses the run) → `{ approverUserIds: [...] }` **or**
  `{ approverGroupRole: "admin" | "member" }` — **one of them is mandatory**
  (optional: `message`, `expiresInHours`, default 168; in a **personal** squad omit both —
  the approver is you, declared by the hub; and the **checkpoint** keys below) ·
  — in an **organization** squad every id in `approverUserIds` must be able to **open the
  squad** with its final group scope: `create_squad`, `update_squad` and `update_squad_step`
  refuse (400, `errors[].reason: "approver_cannot_see_squad"`, with `stepKey`, `userIds` and a
  per-person `causes`: `outsideGroups` — add them to one of the squad's groups;
  `groupAdminIsolated` — a group admin only opens squads of the groups they manage, so adding
  them to a squad group does NOT help; `inactive`; `notInOrg`) any approver the save
  **introduces**, including by changing `group_ids` so someone already there loses reach. A
  **legacy** approver (already saved without reach and untouched, even if the step was renamed)
  does not block: it comes back in `definitionWarnings` (`code: "approver_out_of_reach"`) and is
  skipped at run time (with no valid approver the gate escalates to the org admins);
  `approverGroupRole` is resolved at run time and not checked here (`"member"` = whoever
  **started the run** decides, or the group members when it was scheduled; `"admin"` = the
  group admins); `get_squad` returns
  `approverContacts` (`[{ userId, name, email }]`) — labels for declared approvers that have no
  member row (today, the org owner), only for ids already in `approverUserIds`; label everyone
  else from the member list, and an id in neither = user not found (`[]` in a personal squad) ·
  `action` → `{ actionType, messageContent?, actionConfig }` with `actionType` in
  `send_inbox_notification` · `webhook` (needs `actionConfig.webhookUrl`) ·
  `send_whatsapp` (needs `actionConfig.whatsappRecipient` in a **personal** squad; in an
  **organization** squad there are two modes: with `actionConfig.whatsappSenderConfigUuid` — the
  `configUuid` of a WhatsApp number **connected to the organization** (the `config.configUuid` of
  its `whatsapp_data` source) — it goes out through THAT number to **any** number(s) in
  `whatsappRecipient` (required; up to 50, comma-separated; no verification needed; a number of
  another org, removed, or used in a personal squad is refused; 200 messages/day per number). On the
  official Cloud API, a recipient who has not written in the last 24h gets an approved notice
  template and the content waits until they reply (declared success, not delivery) — with no
  approved notice template the step fails saying so. Without `whatsappSenderConfigUuid`,
  `whatsappRecipient` is optional and the message goes through the PLATFORM number only to the
  verified WhatsApp of the run's person; any other number is refused at run time. The same two
  modes apply to an organization **automation**'s `send_whatsapp` action) ·
  `execute_integration`
  (needs `actionConfig.integrationId` + `integrationActionName`) · `generate_report`
  (needs top-level `config.reportAgentId` + `actionConfig.reportType`) ·
  `squad` → `{ squadId, waitForCompletion? }`, chaining **another** squad of the same context.
  **`approval` is a step `type`, never an `actionType`** — that confusion (plus an
  `approval` step with no approver) used to come back as a bodyless
  `HTTP 400: "Definição do squad inválida"`, which reads like "approval isn't
  supported". It is; it just needs an approver. The hub now rejects an incomplete
  `config` at the boundary, naming the step and the missing field.
  **`readOnly: true` on an agent step is a real gate, not a prompt line.** Until
  2026-08-07 an agent step's `config` took exactly two fields — `agentId` and
  `instructions` — so "this step must not write" could only be *prose*. Prose
  loses: in one production run the step had `Somente leitura.` as the last line of
  its own instructions, got *"do not write anything in Jira in any step"* in the
  trigger message, and **called `jira_comentar` anyway**. What stopped the write
  was an unrelated bug. With `readOnly`, the tool is removed from the list offered
  to the model **and** refused at the execution funnel — including the write
  *operations* of source tools (`datasource_jira op='write'`, `datasource_mcp`
  calling a write tool of the server) and the delegating ones
  (`executar_em_background`, `executar_squad`, `mencionar_agente`), which would run
  in a turn where the policy is not re-evaluated. The read allowlist is the
  platform's and **denies what it cannot classify** — which includes tools that reach the
  agent through a **skill**, even genuinely read-only ones. Setting `readOnly` on every
  non-writing step is right, and it can still be what switches off the last read path the
  step had: when a step depends on a tool the allowlist does not know, decide that
  deliberately instead of discovering it as `Recusado pela política do step` mid-run.

  **Five families are decided by their ARGUMENT, not by their name** —
  `datasource_google`, `datasource_jira`, `datasource_mcp`, `planejar_estrutura` and,
  since this delivery, **`gerenciar_automacoes`**: a `readOnly` step keeps them on offer,
  and each *call* is classified from what it carries. For automations that is an
  **allowlist, not a denylist**: only `op: 'listar'` and `op: 'obter'` pass. The six
  writing ops (`criar`, `atualizar`, `remover`, `ativar`, `desativar`, `executar`) are
  denied, and so is an `op` that is **absent, non-textual or unknown** — an operation the
  platform cannot classify does not get through, which is also how a ninth op would be
  born denied in every step that already exists instead of quietly piercing them. Both
  spellings the executor actually accepts are recognised (`listar`/`list`, `obter`/`get`);
  a gate that only knew the Portuguese one would deny exactly the read this fix went in to
  unlock. **Why the gap existed at all** is the contrast with `gerenciar_squads`, which
  stays out of the allowlist *because* `consultar_squads`/`consultar_execucoes_squad`
  exist under their own names. Automations have no such pair —
  `consultar_resultados_automacoes` reads **executions**, not configuration — so a
  read-only step that needed to see which automations exist had nothing to call.

  **There is no per-step tool selection, deliberately.** An `allowedTools` list
  existed briefly and was removed: choosing *which* tools an agent uses is the
  **agent's** configuration, and a per-step list would be a second source of truth
  about the repertoire, drifting silently from the agent every time a tool is
  added. What a step declares is **privilege**, which is the one dimension the
  agent cannot express — `allow_write` on the agent↔source link is per **agent**,
  so "step 2 reads, step 3 writes, same carrier" only becomes sayable here.
  `get_squad` echoes the recognised policy as **`toolPolicy`, outside `config`**:
  present = the step denies what falls outside it; **absent = the step has the
  carrier agent's full privilege**, no matter what `instructions` claims.

  **`modelResolution` answers "why did this step run on that model?" — before it
  runs.** A run where all three steps landed on a small model, while a direct
  `chat_with_agent` to the *same* agent minutes earlier used a bigger one, looked
  like squads pinning a model. They do not: both paths ask the matrix for the same
  `functionality`. The swap happens **after** the matrix, in the LLM preflight,
  which re-resolves with the turn's **real** token requirement — and a step ships
  the squad context, the trigger, the **entire output of every parent step** and
  every tool schema, while a chat message ships a question. *The path does not
  change the model; the path changes the size of the turn, and the size decides.*
  So `get_squad` returns, per agent step, **`resolvedModel`** — what the matrix gives
  the step's carrier agent after the *whole* precedence (agent's own model → its
  **subtype** row → the `chat` functionality row → default) — with `resolvedBy`
  (`agent_model` | `agent_subtype` | `functionality` | `default`), `agentSubtype`,
  `resolvedFallbackModel`, a `precedence[]` and `mayAutoSwitchOnContext`.
  `matrixModelByFunctionality` is only the functionality row: when the subtype has a
  row, it is **not** the step's model. Read `resolvedModel` before blaming (or
  crediting) a model — a product squad's shallow artifacts were once pinned on a
  "gpt-5-mini" no step had used; the steps had run on gpt-5.6-sol, gpt-5.6-terra and
  claude-opus-5-5 through their subtypes. `resolvedModel` is a forecast: the economy
  rules (internal task, summary, scheduled, large input, budget over 80%) and the
  capacity swap only happen in the turn, so the *effective* model is still
  `output.model` in `get_squad_run`. With images (`vision`), neither the agent's own
  model nor its subtype row competes — the vision row decides.
  **There is no `config.model`, and there will not be**:
  pinning a model on a step is the same LLM-matrix bypass that got `llm_model`
  removed from agents. If a step is landing on too small a model, the lever is the
  size of the dossier it inherits (`includeParentOutputs`) or the carrier's subtype —
  whose matrix row is shared by every agent with that subtype on the platform — not
  a pin. Exception: `resolvedBy: agent_model` means the carrier has its OWN active
  model, which beats the subtype — there, changing the subtype changes nothing.

  **A rejection can send the work back instead of killing the run.** Two pieces,
  and neither works alone: an edge's **`onOutcome`** (`"approved"` | `"rejected"`;
  omit it for the normal unconditional edge) says **where** a rejection goes back
  to, and the gate's **`config.maxLoops`** (`0`–`5`, `0` = no loop) says **how
  many** times. Until this existed, rejecting failed the step, cascaded over its
  descendants and stranded the reviewer's note — and a back edge drawn by hand was
  *accepted*, leaving the run `running` forever with no step in flight. These
  rules **reject the squad at create/update time**, so you don't find them by
  error: `onOutcome` is only valid on an edge leaving an `approval` step; a
  `rejected` edge must target an **ancestor** of the gate (it's a loop, not a
  lateral jump); `rejected` requires `maxLoops >= 1`, and `maxLoops >= 1` requires
  at least one `approved` edge (otherwise approving leads nowhere); `maxLoops`
  outside 0–5 is refused; and two loops must be **strictly nested or fully
  disjoint** — partially overlapping ones are refused. On rejection the gate and
  the stretch between target and gate return to `pending` in a single transaction
  and the **reviewer's note is injected into the reopened step's prompt**
  (a "REVISÃO REPROVADA — refaça o trabalho (ciclo N de M)" block), so you do
  **not** stitch the feedback into the prompt yourself. Once the cycles are spent,
  **The gate is also a CHECKPOINT that collects data, material and a path**
  (AV-2648) — the pieces a PM checkpoint asks for mid-run:
  `fields` (same shape as `trigger_schema`: `[{ key, label?, type, required?, options? }]`)
  are what the decider must **answer to move forward** — refused with 400 naming the
  field when missing or out of the list, never required on a rejection; the answers
  reach the next steps as a `## Respostas do checkpoint` block in the gate's output
  (so `{{outputs.<gateKey>}}` carries them). `requireFiles: true` makes moving forward
  require at least one attached file; files attached at a decision (forward **or** on a
  rejection loop) join the run's **file pool** — the "Arquivos da execução" tab and the
  prompt of every later step — and a rejection's files also ride in the reopened step's
  review block. `options: [{ id, label, kind: "approved" | "rejected" }]` (2–6) replaces
  approve/reject with **named paths**, and then every conditional edge names its option:
  `onOutcome: "approved:<id>"` is that option's branch — branches of the options **not**
  chosen end `skipped` and the run still ends `completed` (a step whose edges from that checkpoint
  are all unchosen paths is skipped even if another parent completed); `"rejected:<id>"` loops back to
  an ancestor (counts in `maxLoops`); a `rejected` option with no edge ends the run as
  rejected. Every `approved` option needs its own edge; plain `approved`/`rejected` edges
  are refused once options exist. Each decision (and every earlier loop cycle) is kept on
  the step's `approval` — chosen path, note, answers, files — readable in `get_squad_run`.
  a rejection behaves as it always did (fail + cascade), with an error saying it
  was rejected after N/N review cycles.
  Step and edge `id`s are **optional** — the hub generates them (and replaces
  non-uuid ones like `"s1"`, which the backend rejects); `fromStepId`/`toStepId` also
  accept a `stepKey`. Read the returned `steps[].id` if you plan to `update_squad`
  (`update_squad_step` addresses a step by either one — `stepKey` or `id`).
  Step limits are enforced at the boundary with a message that names the field:
  `timeoutSeconds` 30–1800 (default 245 — it was 170, below the 180s of free clock an image
  needs, so a default `agent` step never generated one; **1445** on an `agent` step),
  `maxRetries` 0–3, `retryDelaySeconds` 5–300. A step whose image was refused for lack of clock
  carries `imageRefusedForTime` (cause + what to adjust) in `get_squad_run`.
  A **failed** step carries `output.failedResponse` — the agent's answer in the attempt that
  failed (rejected by its `failureMarker`, or by a write the platform could not confirm). It is
  in the step `output`, so it comes with `fields: "full"` or `step_key`/`step_id`, not in the
  light status projection. It is **not delivery**: it never reached the child steps (`content`
  stays delivery-only). Read it **before retrying** — it says what the attempt already did (the
  card it created, the write Jira refused). Absent on a step that did not fail, or on runs
  older than the field.
  The turn of an `agent` step is **asynchronous** (AV-2649): started, polled and cancellable,
  with no connection held — so it uses the configured `timeoutSeconds` in full, up to 1445s,
  answering inline. (Before, the inline turn was capped at 245s by the 270s HTTP leg, and only
  background work used the larger number.) A value above 1445 is reduced to 1445 with a
  warning, and `get_squad` attaches **`turnBudget`** to each agent step.
  **A step that declares its own failure in prose still closes `completed`.** Six agent
  steps in one production run answered `FALHA: …`, exactly as their prompts told them to,
  and the DAG walked node by node to the human gate, which then sat three days waiting for
  approval of an empty set (`"error": null` on the envelope throughout). Set
  **`config.failureMarker: "FALHA"`** on the agent step to give that declaration authority:
  an output starting with the marker fails the step, enters the normal retry/cascade path
  and cancels the descendants. It is deliberately **opt-in and never a heuristic** — an
  honest report *describes* the failures it found, so hunting for error words would fail
  the good result. Without the field the run projection still **signals** it
  (`selfDeclaredFailure: true` on the step), and signalling is not deciding.
  **A page the step publishes can be checked by the PLATFORM** (AV-2673).
  `failureMarker` is the agent declaring; `config.pageConformance` is verification.
  - **Rules:** `{ maxLines?, noExternalRequests?, colorsOnlyFromTokens?, noImportant?, noInlineStyle?,
    allowedFontWeights?: number[], requiredFont?, forbiddenTexts?: { fromStep, marker }, maxCorrections? }`.
    `maxCorrections` is 0..2 and defaults to 2. An unknown key, or a config with no rule, is refused on save.
  - **What gets checked:** the last page the turn published, before the step finishes. The brand block the
    platform embeds (from `estilos` on `criar_pagina_web`) is outside lines, colours and weights.
  - **Forbidden texts:** read from the lines `<marker> <text>` in the output of `fromStep`. That step must
    reach this one (a direct edge, or an approval gate in between), or the save is refused.
  - **A failed page:** the step opens a correction turn with the violation list and the page link, asking
    for `editar_pagina_web`, not a new page. Once the corrections run out, the step fails without retry and
    the list is in `error`. A check that could not run is a failure, never an approval.
  - **Projection:** the run projection shows `pageConformance: { aprovada, rodadas, linhas?, avisos? }`.
  **A trigger contract, so a run is refused before it spends a step.** `create_squad` and
  `update_squad` take **`trigger_schema`**: `{ fields: [{ key, label, type: "string" |
  "date" | "number" | "enum", required, options?, description? }] }`. `run_squad` then
  takes the values in **`inputs`**, a missing `required` field refuses the trigger up
  front, and the values are appended to the trigger message as a stable
  `[ENTRADA DO DISPARO]` block the steps can quote. Without it the trigger is free text:
  four root steps once fired in parallel on a reference date nothing guaranteed, and the
  first one answered "FALHA: the reference date was missing from the trigger". A value
  that only exists **mid-run** goes in the `approval` step's `fields` (the checkpoint
  above), which uses this same field shape.
  **Run names — `run_name_template` (AV-3055).** `create_squad` and `update_squad` take a
  template for each run's name (≤ 200 chars): `{{trigger.<field>}}` (a trigger-contract
  field), `{{squad.name}}`, `{{date}}`. Any other marker is refused before the write. In
  `update_squad`, omit = keep, `null`/`""` = remove (back to the automatic name). The
  response echoes the template **as stored**.
  **Monthly spending cap — `monthly_cost_limit_brl` (AV-3281).** `update_squad` takes the
  squad's own monthly AI budget in **reais** (`0`–`99999999.99`, ≤ 2 decimals; `0` = a cap of
  zero, `null` = remove, omit = keep), with the same rule and echo as the automation cap. It
  sums **every** run and step of the squad — agent steps, automation steps and the squads it
  triggers (a child squad counts on its own cap **and** the parent's), plus whatever a step's
  turn sets off (agent mentions, background tasks). The smallest cap wins
  (squad, payer, cost center). Reached — or with no
  room left for the next call — a **scheduled** trigger does not run and the run is
  recorded as **`skipped`** (`error: "squad_spend_limit"`, not a failure, squad stays active;
  a cap smaller than one call never runs anything);
  a run already going stops with `SQUAD_SPEND_LIMIT` on the step. It comes back at month
  rollover or when the cap is raised. Only who can **edit** the squad writes it, and only
  they see it: `get_squad` returns `spendLimit` (`monthlyCostLimitBrl`, `monthCostBrl`,
  `monthCostUsd`) to editors, omits it for everyone else, and says `spendLimitUnavailable`
  when it could not be read (never treat that as "no cap"). The cap is written **after** the
  rest of the patch: if only it fails, the error says what **was saved** — resend just
  `monthly_cost_limit_brl`. The org budget view
  (`get_organization_topology` → `costCenters.squadLimits.entries[]`) lists squads with a cap.
  A squad is born as a **draft** (`is_active=false`) for review in the builder unless
  you pass `is_active: true`.
  **Agent triggering is an EXECUTION permission, not an edit (AV-2229).** `allow_agent_trigger`
  is the switch that lets `run_squad` fire a squad. Turning it **on** — including creating a
  squad already on — needs **`squads:run`** on top of `squads:write`. Without it the write comes
  back **`blocked`** ("Ligar o disparo por agente exige permissão de EXECUTAR squads…"), nothing
  is saved and the squad stays not agent-triggerable. So the default depends on the key:
  with `squads:run`, `create_squad` defaults `allow_agent_trigger` to `true` and the full loop
  is just `create_squad {… is_active:true}` → `run_squad`; without it the squad is born with
  the trigger **off** and the response carries a warning saying so. What does NOT need
  `squads:run`: re-sending the value the squad already has (the server compares with what is
  saved, not with your payload), and turning it **off**. The same rule closes the side door
  through a step: pointing a `type:'squad'` step at a squad that is **not** agent-triggerable
  (`update_squad` or `update_squad_step`) also needs `squads:run` — that step would fire it
  from inside the run. (Squads made in the UI default to the trigger off, so `run_squad`
  rejects until someone who can run squads enables it.)
  **Scheduling is ALSO an execution permission.** The cron fires a squad on its own, so a
  `squads:write`-only key must not be able to arm it. Each of these needs **`squads:run`**
  and otherwise comes back **`blocked`** with nothing saved (403
  `SCHEDULE_REQUIRES_RUN_PERMISSION`, reasons `schedule_requires_run` /
  `schedule_cadence_requires_run` / `reactivation_requires_run`): turning the schedule
  **on** (`create_squad` or `update_squad` with `schedule_enabled: true` or a
  `schedule_frequency` — even on a draft); changing **when** an enabled schedule runs
  (`schedule_frequency`, `custom_schedule_days`, `custom_schedule_time`,
  `schedule_day_of_month`, `schedule_months` — only the fields that frequency actually reads
  count, and day order does not); and **re-activating** (`is_active: true`) a squad whose
  schedule or `allow_agent_trigger` is on (when only the agent trigger is on, the code is
  `AGENT_TRIGGER_REQUIRES_RUN_PERMISSION`). The refusal is decided before anything is written,
  so an `update_squad` that also renames the squad does not half-apply. What does NOT need
  `squads:run`: re-sending the saved values, turning the schedule **off**, deactivating, or
  changing the cadence of a schedule that is (and stays) off.

  **Who signs the save (org keys).** Whoever saves a squad or automation **signs** it: a run
  with no person behind it (schedule, agent trigger) reads sources that are in "each person's
  login" mode with the signer's login. With an **organization key** (no person), creating or
  changing agents, steps, sources, destinations or schedule (`create_squad`, `update_squad`,
  `update_squad_step`, `create_automation`, `update_automation`) is accepted **only when every
  source the resulting configuration reaches uses a service account** — then the
  **organization** signs (with the key's id; nobody's login is lent to the run). If any source
  reaches "each person's login", or AFL cannot confirm the mode (a referenced agent, source,
  automation or squad not found, unreadable connection mode), it comes back **422
  `EDICAO_SEM_PESSOA`** naming the source(s), and nothing is saved: save it in the AFL UI or
  with a personal key. Renaming or toggling never needs this. If a connection is later switched
  to "each person's login", an org-signed configuration does **not** borrow anyone's login: the
  run refuses that source (`sem_login_criador`) until a person re-saves it.

  **Editing one: two tools, and picking the wrong one is how instructions get erased.**
  **`mcp__afl__update_squad_step`** (`squads:write`) is the tool for anything *inside* a
  step, and it is what you should reach for by default. **`mcp__afl__update_squad`**
  (`squads:write`) is for the **topology** — an edge, a step added or removed — and for
  the squad's own metadata (`name`, `is_active`, `allow_agent_trigger`, `group_ids`,
  `trigger_schema`, the `schedule_*` fields). Read the current state with
  **`mcp__afl__get_squad`** `{ squad_id }` (`squads:read`) either way.

  **`mcp__afl__update_squad_step`** `{ squad_id, step_key, … }` patches **one step and
  nothing else**: `name`, `type`, `timeout_seconds`, `max_retries`, `retry_delay_seconds`,
  `position` (`{x,y}`) and `config`. `step_key` accepts the step's **`stepKey` or its
  `id`** — whichever you happen to have. Every other step and **every edge** are left
  untouched, so there is nothing to resend and nothing to lose.
  - **`config` is a SHALLOW MERGE, not a replacement.** `config: { readOnly: true }`
    turns the gate on and leaves `instructions`, `agentId` and `failureMarker` exactly
    where they were. This is the entire reason the tool exists — see the trap below.
  - **`null` on a config key REMOVES that key.** It is the only way to switch
    `failureMarker` back off: `config: { failureMarker: null }`. `""` would store an
    *empty marker*, which is a different thing.
  - A patch that would invalidate the DAG (changing `type` out from under the edges, for
    instance) is **refused and nothing is written** — you never end up with half an edit.
  - An unknown `step_key` comes back as an error that **lists the available stepKeys**,
    so a typo costs one call instead of a `get_squad` round trip to go find the name.
  - **`config` is a CLOSED contract per step type** (AV-3284). A key the step's type does
    not have — `appendInstructions`, `replaceInstructions`, `model`, an `automationId` on an
    `agent` step — is **refused before anything is written**, with the closest valid key.
    Never invent a key to express an edit.
  - **To add to or change PART of a text, use `edicoes`** — the server applies it to the
    CURRENT text: `edicoes: [{ campo: "instructions", acrescentar_ao_fim: "…" }]`,
    `acrescentar_ao_inicio`, or `substituir: { trecho, por }` (the `trecho` must appear in
    the current text exactly once; otherwise the refusal quotes the current text). Do not
    rewrite a long instruction from memory, and do not send the same field in `config` and
    `edicoes`.
  - **A patch that changes nothing is refused** (`[mudanca_vazia]`) — re-read before retrying.
  - **The response is VERIFIED.** After writing, the hub re-reads the step and returns
    `mudancas` (before/after of each field it confirmed in the stored step) and a
    `mudancaId`. If the re-read does not match, the call is an **error** — report it as a
    failure, never as "updated".
  - **Changed since you read it → `[mudou_desde_o_plano]`, nothing written.** The patch
    carries the step as you read it; if someone edited it in between, re-read and retry.
  - **Undo with `mcp__afl__undo_squad_step_change`** (`squads:write`) `{ mudanca_id? }`:
    the step goes back to the BEFORE of your last hub change (or that `mudancaId`), through
    the same verified cycle. Refused (`[mudou_desde_entao]`) if those fields changed after
    your change, or `[mudanca_com_segredo]` if it touched a credential (a webhook's
    headers/URL are never stored); `[nada_a_desfazer]` if there is nothing of yours to undo.
    Undoing again reaches the change BEFORE that one; to redo, pass the undo's own `mudancaId`.
  - **Changing `type` removes the config the new type does not have** — each removed key comes
    back in `mudancas`, and the undo restores all of them.
  - **`stepKey` inside the patch body is refused.** It is the step's *address*, not a
    field you may set; accepting it would make "rename the key" and "patch the step at
    this key" the same call, and one of the two would silently win.

  **The trap `update_squad_step` closes.** `update_squad` takes `steps`/`edges` as a
  **full REPLACE**: to change one line of one step you had to read the whole definition
  and send it all back. And `get_squad` **projects above ~60k characters**, dropping the
  text of `config.instructions` (see below) — so the read you were about to echo back had
  a hole in it, and the echo **wrote empty instructions into every agent step**. The
  defence was remembering to pass `fields: "full"`: discipline, not a control, and it
  fails exactly on the big squads, where the projection kicks in and where losing the
  instructions costs the most. `update_squad_step` never carries the graph, so there is
  nothing to project and nothing to overwrite. **Reach for `update_squad` only when the
  shape of the DAG itself changes** — and when you do, `steps`/`edges` are still a full
  REPLACE, so resend the whole DAG.

  **`edges` WITHOUT `steps` is REFUSED — it never worked.** Until 2026-09-23 the hub
  accepted it, dropped the edges on the floor **inside the tool** (the workflow service was
  never even called) and answered success, so the topology silently stayed as it was. The
  refusal names the real contract: the edges reference the step ids of the *same* payload
  and the definition is written in one shot, so a topology change sends `steps` AND `edges`
  together. Changing something *inside* a step is `update_squad_step`, which touches no
  edge at all.

  Related, and easy to misread as that bug: `definitionVersion` going up and the **edge ids
  changing** on a call you did not expect to alter anything. That is NOT the dropped-edges
  path — it came from any save that resends the whole definition unchanged (the builder's
  autosave, and `update_squad_step` itself, which merges one step and hands the whole graph
  back). Since 2026-09-23 the repository compares the stored definition by a stable
  fingerprint and rewrites nothing when it is identical, so an unchanged save keeps both the
  version and the edge ids. If you see the version move, the definition really did change.

  **Quoting another step's output — `{{outputs.<stepKey>}}`, and where it actually works.**
  The grammar is `{{outputs.<stepKey>}}` (one step), `{{outputs}}` (all parents) and
  `{{trigger}}`. Until 2026-09-23 **only `action.config.messageContent` interpolated**: the
  same text in `agent.config.instructions` and in `approval.config.message` reached the model
  and the approver **literally**, as the characters `{{outputs.kpis}}`. All three interpolate
  now, so a step can cite one specific parent instead of receiving all of them — with
  `includeParentOutputs: false`, that is the way to do it.

  Two rules worth knowing before you write one. **It resolves against PARENTS** (plus what
  passes through an approval gate), not against any ancestor: in `a → b → c`, a
  `{{outputs.a}}` inside `c` resolves EMPTY. Since 2026-09-23 the save **warns about exactly
  that** (`step_references_unreachable_output`, with `relation: "ancestor_out_of_reach"` when
  the step you cited does run earlier and simply does not reach you) — it used to stay silent,
  because its rule was ancestry while the runtime's was parenthood, so you got silence on save
  and a hole at run time. The fix is an edge from the cited step to this one; routing the path
  through an approval gate also works, because a gate passes its parents' outputs through. And
  a `stepKey` that **does not exist** in the definition now comes back as a
  `warnings` entry on save and **fails the step at run time** — a terminal error, no retry,
  naming the placeholder and listing the valid keys. It used to resolve to an empty string in
  silence, which is how a report could go out with a hole in it and nobody knew. Quoted
  content is clipped at 24.000 characters in an agent step (and the fully-quoted parent then
  drops out of the parents block, so the prompt does not grow) and at 2.000 in a gate message;
  an action is **not** clipped, because there the text IS the payload being delivered.

  **Reading a BIG squad — `fields`, and the round-trip it must not break.** A large
  definition stopped fitting in one response (a 21-step squad came back at 75k
  characters and the call failed on size), so `get_squad` gained `fields`
  (`auto` | `summary` | `status` | `full`) plus `step_key`/`step_id` for one step in
  full, mirroring `get_squad_run`. The default `auto` only projects **above ~60k
  characters** — below it the payload is byte-for-byte what it always was, so no
  working flow changes. When it does project, the only thing dropped is the TEXT of
  `config.instructions` (replaced by `instructionsChars` + `instructionsOmitted`);
  the DAG, `toolPolicy`, `turnBudget`, `modelResolution`, `groupIds` and
  `triggerSchema` all survive, and a `projection` block says so in the payload.
  **This matters because `update_squad` is a REPLACE:** resending a projected read
  would write empty instructions into every agent step. Two answers, in this order.
  **Prefer `update_squad_step`**, which patches a step without carrying the graph at all
  and therefore cannot be poisoned by a projection — that is the structural fix. When the
  edit really is topological and `update_squad` is unavoidable, read with `fields: "full"`
  first. `update_squad` also warns, in `warnings.agentStepsWithoutInstructions`, when it
  just wrote agent steps with no instructions, which is the signature of exactly that
  mistake — a net under the discipline, not a substitute for using the narrower tool.

  Still on `get_squad`: `is_active` activates a draft or deactivates a squad, and
  `allow_agent_trigger` toggles whether `run_squad` may fire it (so
  `update_squad { squad_id, allow_agent_trigger: true }` unblocks an existing squad — **only with
  `squads:run`**; a `squads:write`-only key gets `blocked` and the trigger stays off). Squad
  tools require a token bound to an organization.
  **Scoping a squad to groups — `group_ids`, and the field the hub could read but not
  write.** `get_squad` always returned `groupIds` (plus a compat `groupId`), and no tool
  ever wrote it: you could create the group, create the agent, put the agent in the group —
  and then stop at the squad and open the UI. Both `create_squad` and `update_squad` now
  take **`group_ids`** (org **admin/owner**; **organization only** — a personal squad has
  no groups, and `group_ids` with a token that has no org is refused before any call), resolved from `list_organization_groups` or
  freshly created with `create_organization_group`.
  It is **REPLACE, not append**, exactly like an agent's `group_ids`: in `create_squad`
  omitting it leaves the squad **org-wide** (everyone in the org); in `update_squad`
  omitting it **keeps** the current scope, the list you send becomes the whole scope, and
  `[]` **unlinks** it back to org-wide. Read the current scope from `get_squad` first when
  you mean to *add* a group.
  On the read side `groupIds` is the **canonical** field — the N:N scope — and `groupId` is
  1:1 compat that always equals `groupIds[0] ?? null`, so the two can never disagree; an
  empty `groupIds` with a null `groupId` means org-wide, not "unknown".
  This is not cosmetic metadata: a squad's group scope decides **who sees it**
  (`list_squads`, `get_squad`), **who may trigger it**, and who is resolved as approver for
  an `approval` step with `approverGroupRole`. That is why it needs org admin/owner — the
  refusal comes back as `blocked` **before** the write is attempted, and a group belonging
  to **another organization** is rejected outright. `create_squad` echoes the scope it
  stored in `groupIds`; `update_squad` echoes it only when your patch touched it, so
  "I left the scope alone" and "I made it org-wide" never look the same.
  **Widening goes through a confirmation card (AV-3046).** In `update_squad`, a `group_ids`
  that **widens** reach — adds a group the squad did not have, or `[]` on a group-scoped
  squad (back to org-wide) — writes nothing: it returns `pending_confirmation` and is
  applied only on `confirm_action`. Send it **alone** (mixed with other fields it is
  refused); an architect session or an org key without a person cannot widen. Narrowing
  writes directly. If the current scope cannot be read, the change is refused, never applied.
  **Scheduling (cron) is configurable from the hub** — no need to open the AFL builder.
  Frequencies include **`monthly`** with a day of the month (a month without that day
  fires on its last day) — monthly rituals used to be inexpressible and ended up on
  manual triggering.
  Both `create_squad` and `update_squad` accept `schedule_enabled`, `schedule_frequency`
  (`realtime` = every 10min · `every_15_minutes` · `hourly` = minute 0 · `every_6_hours` ·
  `daily` = 09:00 · `weekly` = Monday 09:00 · `monthly` · `custom`), plus
  `custom_schedule_days`
  (`0`=Sunday … `6`=Saturday) and `custom_schedule_time` (`HH:MM` **in the squad's
  `schedule_timezone`**) — the last two are **required** with `custom` and ignored otherwise,
  and `schedule_day_of_month` (`1`–`31`, **required** with `monthly` together with
  `custom_schedule_time`).
  **`schedule_timezone`** (IANA, e.g. `America/Sao_Paulo`, `Europe/Lisbon`; default
  `America/Sao_Paulo`) is the clock the schedule runs on: `custom_schedule_time` is read in
  it, and `daily`/`weekly` fire at **09:00 local** in it. It is **not** the server clock —
  never compensate for UTC by hand (a `12:00` meant as "09:00 BRT" is a bug, not a
  workaround). Omitting it on `update_squad` keeps the stored timezone; an unknown IANA id is
  rejected by the hub with the valid examples; on interval cadences (`hourly`, …) it is stored
  with a warning because intervals are the same in every timezone.
  **Quarterly / four-monthly cadences are `monthly` + `schedule_months`** — an array of
  months `1`–`12` (`[3,6,9,12]` = quarterly committee, `[12,4,8]` = four-monthly strategic
  planning cycle, `[1,7]` = biannual). Omitting it means every month, so existing monthly
  squads are unaffected; it is **rejected** with any frequency other than `monthly`
  (a field accepted and ignored would silently run the ritual 12× a year). Passing
  `schedule_frequency` without `schedule_enabled` turns the schedule **on** (the response
  says so in `warnings`). A scheduled squad only fires while `is_active: true`, so a
  scheduled draft warns you. The tools reject combinations that would never fire
  (enabled without a frequency, `custom` without days/time); on `update_squad` the check
  is made against the **merged** state, so `{ squad_id, custom_schedule_time: "18:45" }`
  works on a squad that is already `custom`. Scheduled runs impersonate the squad's
  creator. `list_squads` reports each squad's schedule state (`scheduleEnabled`,
  `scheduleFrequency`, `customScheduleDays`, `customScheduleTime`, `scheduleDayOfMonth`,
  `scheduleMonths`).
  **Scheduled round (target list, source list, routine).** `get_squad` returns
  `trigger.scheduleTargets` (`[{ message }]`, up to 50): on every scheduled fire, **each
  target becomes one run** carrying its own message (that is how "run August's report for
  the 22 teams" goes out by itself on the 11th, without one squad per team). No list = one
  run with `Execução agendada (<frequency>)`, as always. `scheduleLastRound` (top level of
  `get_squad`) is what the **last CRON round** produced: `{ at, targets, started, queued,
  failed: [{ message, reason, code, params? }], origin }` — `failed` is the only memory of a target that
  did **not** become a run (refused by quota, queue or trigger contract), so it is where "why did
  team X get no report?" is answered. `code` is the closed vocabulary of causes
  (`target_without_message`, `above_target_cap`, `guard_rail`, `refused_by_rule`,
  `internal_error`); `reason` is the pt-BR sentence. `lastOnDemandRound` (same shape, same
  level) is the last round a **person** asked for in the UI (`POST /squads/:id/round`,
  `origin: 'on_demand'`). Two memories because neither may erase the other: the round someone
  fires to *check* the configuration would otherwise wipe the evidence of the scheduled round that went
  out half-done. Missing `origin` = a record written before the distinction, and it is the cron's.
  **Editing the round (AV-3049) — `update_squad`**, same rules as the UI's Schedule tab:
  `schedule_targets` (array of message strings, REPLACE; `[]` = back to the single run),
  `schedule_source_list` (`{ data_source_id, agent_id, label_column, key_column?, message_template }`
  — every row of the source becomes one run per fire; `null` = back to the typed targets) and
  `schedule_routine` (`{ selection, period?, rhythm?, text?, why? }` — which items the cron runs;
  `null` = the whole list). The agent must be the agent of a step, and the source must be one that
  agent reads **for you** (else `blocked`, `LISTA_DA_FONTE_FORA_DO_ALCANCE`). Changing the round of a
  schedule that is **on** multiplies runs, so it needs `squads:run` too (else `blocked`, reason
  `schedule_round_requires_run`); the squad's daily run cap still applies on every fire. Before
  saving a source list, **`mcp__afl__preview_squad_source_list`** `{ squad_id, data_source_id?,
  agent_id?, label_column?, message_template? }` (`squads:write`, edit permission on the squad,
  reads the source now, writes nothing): with only `squad_id` it lists the candidate sources per
  step agent; with source + agent, the columns; with label + template, the items and messages as
  the cron would build them. `trigger.listaDaFonte` / `trigger.rotina` in `get_squad` are the saved
  list and routine. An `update_squad` without these fields never clears them — a partial patch
  leaves untouched what it does not send. A squad with a required `triggerSchema` **cannot** be
  scheduled (with or without a list): a scheduled fire only carries the message, and the API
  refuses at configuration time.
- **Cancel a run / retry a failed step** (AV-2961) — **`mcp__afl__cancel_squad_run`**
  `{ squad_id, run_id }` and **`mcp__afl__retry_squad_step`** `{ squad_id, run_id, step }`
  (`squads:run`; `step` = the `stepKey`, the step `id`/`stepId` from `get_squad_run`, or its
  exact name). Both come back **`pending_confirmation`** with a `confirmationId` — nothing
  happens until **`confirm_action`** (`tools:write`): show the summary to the person and confirm
  only on their "yes". Cancel stops a queued/running/waiting run and it **cannot be resumed**;
  retry re-runs a step that is `failed` (it spends again) and re-queues the steps the failure
  cancelled — a step that is not `failed` is refused, listing the ones that are. Who may: whoever
  triggered the run, or an org admin / admin of a group that scopes the squad (the owner, for a
  personal squad); retry also needs the right to run the squad. The server decides at
  confirmation time — a refusal comes back `blocked`. An outcome the server did not confirm
  (timeout, 5xx) comes back `outcome: "unknown"` — check with `get_squad_run` **before** asking
  again; repeating may act twice.
- **Step-by-step runs** (AV-2976) — `run_squad { interactive: true }` starts the run
  **supervised**: it pauses before and after each step waiting for a PERSON, who continues,
  redoes, instructs or asks the step **in the UI** (`run_url` in the response). There is no hub
  tool to drive the steps — by product decision, pausing is a human call.
- **Delete a squad** — **`mcp__afl__delete_squad`** `{ squad_id, confirm: true }`
  (`squads:write`). `confirm: true` is **required** (same rule as `delete_automation`):
  without it the call is refused and **nothing is sent**. Who may: the owner of a personal
  squad, or an org admin / admin of the group that scopes it. A token bound to an org only
  reaches that org's squads; a token with no org only reaches **your personal** squads. A squad with a
  run in progress is refused (`409`, "cancele-as antes") — cancel the run first. Removes
  the definition and its group scope; past runs are not what you are deleting.
- **Automations** — `mcp__afl__run_automation` (scope `automations:run`) fires an
  automation (fire-and-forget) → `{ queued, correlationId }`.
  An error saying access **could not be confirmed** ("Não foi possível confirmar seu
  acesso…") means the server could not evaluate membership/group scope right now and
  refused: **nothing ran** and no execution was recorded. It is not "no permission" —
  retry in a moment; never report the automation as started.
  An error saying the automation is **DESLIGADA** (409 `AUTOMATION_INACTIVE`) means it exists,
  you reach it, and it is switched off (`is_active=false`): **the id is right, nothing ran**.
  An inactive automation does not run — not even manually (the UI's "executar agora" refuses
  the same way), and there is no "run once without switching it on". To **test one you just
  created inactive**: `update_automation { automation_id, is_active: true }` (needs
  `automations:run`; while on it also runs on its schedule) → `run_automation` →
  `get_automation_result` → if it must stay off, `update_automation { is_active: false }`.
  This refusal only comes **after** the access check: someone who cannot reach the automation
  still gets a plain not-found (404), so "desligada" never leaks that it exists. (Until
  09/2026 the hub answered 404 "não encontrada ou inativa" for an inactive one, which read as
  a wrong id.)
  `mcp__afl__list_automations` (`automations:read`) lists the visible ones. With
  `{ data_source_id, organization_id? }` it returns only the automations that READ that source
  (main or extra sources) — the screen's rule; `complete: false` = the org list is cut by your
  group access, so "none" is not a fact.
  **Reads of ONE resource can fail the same way** — `get_squad`, `get_squad_run`,
  `list_squad_runs`, `get_automation`, `get_automation_result`: "Não foi possível
  confirmar seu acesso a este recurso agora, então nada foi lido…" (503
  `RESOURCE_ACCESS_EVALUATION_UNAVAILABLE`). The server could not evaluate membership/group
  scope, so it refused to read — for everyone, author and admin included. **Nothing was
  read.** It does **not** mean the squad/run/automation is missing, nor that you lack
  permission: retry, and never tell the user it doesn't exist. (Being outside the group is
  still a plain not-found.)

  **The hub used to be a remote control, not an editor.** Those two plus
  `get_automation_result` were the whole surface: you could see that an automation
  exists, make it run, and read what past runs produced — never **what it is**, and
  never change it. Creating one, fixing a schedule, swapping the analysed source or
  switching it off meant opening the UI in the middle of a flow the hub was otherwise
  running end to end (agent, source, skill, squad, app) and stopped exactly there. Four
  tools close it, and the new scope **`automations:write`** is the boundary: a token
  that only collects and fires does not gain editing by being on the same table.

  - **`mcp__afl__get_automation`** `{ automation_id }` (`automations:read`) — the
    **DEFINITION**: name, description, frequency (plus `custom_schedule_*` when it is
    `custom`), the analysed sources, the analysing agent,
    `analysis_type`/`analysis_custom_prompt`, `conditions_logic` + `condition_groups[]` +
    `conditions[]`, `actions[]`, `is_active` and the spend cap. Read it **before** `update_automation`,
    which is a partial patch: without it you do not know what you are preserving.
  - **`mcp__afl__create_automation`** (`automations:write`) — creates it and returns the
    `id` (the same one a squad's `automation` step takes in `config.automationId`).
    Required: **`name` and `frequency`**; everything else is optional. **`data_source_id` is
    optional too (AV-3168):** omitted (with no `data_source_ids`), the automation has **no data
    source** — on every run the agent gets the information with its own tools (web search). That
    is the path for anything researched on the internet (prices, news, quotes): do **not** create
    a `web_scraping` source, or anchor it on an unrelated source, just to satisfy the call. The
    response carries a `warnings` line saying so — relay it.
    **`is_active` comes from the payload**; omitted, it is born **active**. Scope comes
    from the **token**: with no organization it is born **personal**, with one it is born
    **in that organization** — which requires being an admin of it, revalidated by the
    workflow, not by the hub. **An automation is never born without delivery:** omitted
    or empty `conditions` become the default `always_run`, and omitted or empty `actions`
    become the default `send_inbox_notification` (the result lands in the AFL inbox); both
    defaults come back in `warnings` — tell the user. Want e-mail/WhatsApp/webhook instead?
    Send the `actions`.
  - **`mcp__afl__update_automation`** `{ automation_id, … }` (`automations:write`) —
    **partial patch**: an omitted field is **preserved**, what you send replaces. State
    is not a separate thing here — turning an automation on or off *is* this tool's
    `is_active`. A patch carrying **no field at all** is **refused before the
    round-trip**: the empty PATCH would come back `200` having changed nothing, and the
    echo would read as success.
  - **`mcp__afl__delete_automation`** `{ automation_id, confirm: true }`
    (`automations:write`) — the explicit `confirm: true` is **required**; without it the
    call is refused and **nothing is deleted**. There is no async `confirm_action` card
    like the write tools have: the caller here is code, so the second step has to fit in
    the same call.

  Fields accepted by create/update: `name`, `description`, `frequency`,
  `custom_schedule_days`, `custom_schedule_time`, `schedule_timezone`, `data_source_id`, `data_source_ids`,
  `personal_agent_id`, `analysis_type`, `analysis_custom_prompt`, `conditions_logic`,
  `condition_groups[]`, `conditions[]`, `actions[]`, `is_active`, `monthly_cost_limit_brl`.

  **The rule is plain boolean logic (AV-1353).** `conditions_logic` is the ROOT (`AND` = all,
  `OR` = any); `condition_groups[]` are the parentheses, at most 2 levels below the root:
  `{ id, parentGroupId?, logic }`, and a condition joins a group by `groupId`. `(A AND B) OR C`
  = `conditions_logic: "OR"` + `condition_groups: [{ id: "g1", logic: "AND" }]` + A and B with
  `groupId: "g1"` + C with no `groupId`. Each action is an independent **IF ‹target› THEN
  ‹action›**: no link → it fires when the WHOLE rule holds; `conditionId` or `conditionGroupId`
  → it fires when THAT target holds, even if the whole rule does not (partial firing) — never
  both. Ids of conditions and groups in the payload are **local** (you pick them; the server
  swaps in the definitive ones, an id the automation already has is kept). Refusals are **400
  with a code**, never 500: `ITEM_DA_REGRA_INVALIDO` (an item that is not an object),
  `ALVO_DA_ACAO_INEXISTENTE` (action links outside the rule),
  `GRUPO_VAZIO`, `GRUPO_EM_CICLO`, `PROFUNDIDADE_EXCEDIDA`, `ID_DUPLICADO`,
  `ACAO_COM_DOIS_ALVOS`, `ALVO_DA_ACAO_DESATIVADO` (an action pointing to a turned-off condition, or
  a group with no active condition, would never fire), `REGRA_GRANDE_DEMAIS` (over 20 groups, 50
  conditions or 50 actions). Deleting a condition that still has linked actions is also refused.
  Group items take `parent_group_id`/`group_order` (camelCase also accepted). Sending
  `conditions` without `condition_groups` keeps the current groups the conditions still cite
  (`groupId`) and drops only the ones left empty — an action still pointing to a dropped group
  is a 400, never a silent flattening. With partial firing, the LLM analysis also runs when the
  whole rule fails but some action's own target holds (that action delivers the analysis); a true
  rule with no eligible action is `skipped`, with no analysis. The
  execution history lists the actions the rule skipped with `skipped: true` and the reason. Two are
  **required on create only** (`name`, `frequency`), `data_source_id` **changes meaning** (omitted
  on create = no data source, the agent searches the web; omitted on update = preserved) and `is_active`
  **changes meaning** between the two (on create the default follows the key — see below;
  "leave it alone" when omitted on update) — which is why the two schemas are not one object.
  **Active = scheduled, and activating is an EXECUTION permission.** Every automation has a
  `frequency`, and the scheduler runs every automation that is active. So with only
  `automations:write` (no `automations:run`): `create_automation` without `is_active` is born
  **inactive** (with a `warnings` entry saying so); `is_active: true` on create, activating an
  inactive automation with `update_automation`, and changing **when** an active one runs
  (`frequency`, `custom_schedule_days`/`custom_schedule_time`, `schedule_timezone`) come back **`blocked`** with
  nothing saved (403 `AUTOMATION_SCHEDULE_REQUIRES_RUN_PERMISSION`). With `automations:run`,
  `create_automation` defaults to active, as before. Re-sending the saved state and
  deactivating never need it.
  `conditions`/`actions` are **REPLACE**: the array you send replaces the previous one
  whole. `monthly_cost_limit_brl` is the one field where **`null` is a VALUE** ("remove
  the cap"), not absence — omitting it preserves what is stored (on create: born with no
  cap). It is **reais**, from `0` to `99999999.99`, **at most 2 decimals**; `0` is a cap of
  **zero** (every run is refused by the cap), never "no cap". An invalid value is refused
  **before the round-trip**, naming `monthly_cost_limit_brl` and the rule, and nothing is
  created or changed. Both writes echo `monthlyCostLimitBrl` **as stored**: the value
  the database returned from the write itself, not your input; an update that omits the
  field reads the stored cap, and if that read fails the field is **absent** from the
  echo (absent = "not read", never `null` = "no cap" — call `get_automation`). And
  `get_automation` returns it with the month's spend
  (`monthCostBrl`, `null` when there was no exchange rate — then read `monthCostUsd`);
  `monthlyCostLimitBrl: null` there means **no cap**. It also returns **`recentRunsCost`**, the
  average and maximum of the last 10 measured runs (`mediaBrl`/`maximoBrl`, or
  `mediaUsd`/`maximoUsd` when there was no exchange rate): use it to size the cap and the
  frequency. Runs that failed or were skipped without spending are left out;
  `quantidade: 0` means **no measured run**, never "costs zero", and an absent field means
  the read failed or you may not see this automation's spend. Same in personal and organization
  context. **`data_source_ids` works
  in BOTH contexts**: in an organization every id is checked **one by one** and a source
  from outside the org is refused **naming the offending id**; the main source is folded
  into the list if you left it out, and an **empty list is a legitimate request** ("back to
  a single source") — on update `data_source_ids: []` really clears the extra sources
  (AV-3029; it used to be dropped). `schedule_timezone` is the IANA zone the schedule's clock
  uses (`daily`/`weekly` fire at 9h local, `custom_schedule_*` are local day/time); omitted on
  update = kept; an unknown zone is a **400** (same check as the screen). On a `custom`
  automation, sending only `custom_schedule_days` (or only the time) updates it, the other
  half coming from what is stored; `custom_schedule_days: []` on a `custom` automation — or
  switching to `custom` without days/time — is a **400** (`CUSTOM_SCHEDULE_DAYS_REQUIRED` /
  `CUSTOM_SCHEDULE_TIME_REQUIRED`): zero days would never run. Outside `custom`, `[]` is
  accepted and changes nothing. There are **two** `conditionType`s, `always_run` and `custom` — see
  the automations skill for the catalogue.

  **Group scope is a REACH decision.** `create_automation` takes
  **`group_id`**, scoping the automation to ONE group of the organization — only people in
  it see and trigger it; omitted, it is born visible to the whole org. It needs a token
  **with an organization** and **org admin/owner**, checked **before** the round-trip:
  asking for a group in a personal context is **REFUSED, not ignored**, and nothing reaches
  the server. **To move an existing org automation, `update_automation` takes `group_ids`**
  (AV-3028): the FINAL list of groups (REPLACE), `[]` = the whole organization — through the
  same group-scope engine as `update_data_source`/`update_integration_groups` (b2b's
  `SetResourceGroupScopesCommand`). Only an **active org admin/owner** may do it (a group
  admin gets `blocked`, already on the read); a group from another org is refused; an
  automation from another org is a 404. **Widening** (a new group, or back to the whole org)
  comes back `pending_confirmation` (`confirm_action`) and must go **alone** in the call;
  narrowing writes straight away, before the other fields, and the echo carries
  `groupScope`. An architect session or a key without a person can only narrow.
  One accepted asymmetry: **a GROUP admin with no org role is blocked by the hub's gate**,
  even though the internal route would accept them. Their path is to **omit `group_id`** —
  the route then resolves the single group they administer on its own. Closing by default
  on a question of reach is the right side to err on.

  **On an existing automation the scope comes from the RECORD, and a declared
  `organizationId` can only REFUSE.** `update_automation`/`delete_automation` decide the
  context from what is stored on the automation, never from the org being present or
  absent in the request — otherwise omitting the organization of an ORG automation would
  drop you into the personal branch, which validates no membership. A declared org that
  does not match is a **404**, never a wider reach. Mutation authorization mirrors the
  product's group guard: **org admin passes; a group admin may only mutate an automation
  scoped to a group they administer; a plain member is barred.**

  **The reply echoes what the SERVER stored, re-read from the database — not the body you
  sent.** That is what separates "written" from "accepted and dropped": when the echo is
  your own input, a write lost along the way looks like it worked. Read the echo before
  claiming the change took.

  **`get_automation_result` can show runs that analyzed nothing.** A run with
  `skipReason: "data_unchanged"` was skipped because the source had not changed, so no
  analysis happened and nothing was charged. When all the rows are like that, the last real
  execution comes at the end of the list (and it is older than the ones before it). Report
  "no new data since <that run>", not "it stopped working".
  `skipReason: "credential_unavailable"` means the connection's credential could not be
  obtained at that moment (auth service or provider down): nothing was read or charged,
  and the next run tries again. Report it as a passing outage, not a broken automation.
  `skipReason: "ai_provider_unavailable"` means the AI provider was unavailable to the
  platform while evaluating a condition or running the analysis (down, slow, throttling, or
  the platform's account blocked, out of balance or quota): the analysis did not run, no
  action was taken, and the next run tries again. It does not count against the
  automation's health, and after 24h of this the owner gets an inbox notice (and another
  when it runs again). Report it as a platform outage — there is nothing for the owner to fix.
  A refusal by the platform's own spend gate (plan/org/cost-center quota, the automation's
  spending cap) is never this: the cap shows as `skipped` with the cap message.
  On a failed or partial run, `errorCode` names the cause: `outlook_folder_missing` (the
  source's Outlook folder is gone — edit the source), `ai_model_credential_refused` (the
  AI provider rejected the agent's model credential — check the agent's model or the
  provider key), `sources_partially_read` (status `partial`: the sources in
  `errorParams.dataSourceIds` were not read and the analysis ran with the others),
  `ai_model_unavailable` (the AI service was down or refusing calls — a passing outage,
  not a broken automation: run it again later), `ai_model_timeout` (the AI provider did not
  answer in time and no other automation saw an outage — it may be too much data in this
  automation: reduce the volume, or run it again later).

  **`list_automation_runs` is the cross-automation history, with filters** (`status`,
  `from`/`to` ISO 8601 — `to` exclusive —, `origin` = `scheduled`|`manual`|`squad`,
  `automation_id`, `page`/`limit` up to 100; default 20). It is the same read as the
  execution-history screen, with the screen's scope: **without `automation_id` it covers
  only automations YOU created**, in the token's space (personal, or the key's org with
  active membership) — an org automation created by someone else is not there, and that is
  not "it never ran". Pass `automation_id` for it (works if you reach it through your group;
  then every run of that automation comes back). Read `recorte` and `corte` in the reply:
  without `hasNext: false` the list is NOT everything. `tokensUsed` is as recorded (do not
  derive a cost from it); the analysis is a 500-char preview — the full text is
  `get_automation_result`. A failed read is an ERROR ("unavailable"), never an empty list.
  The screen's aggregate stats are not exposed.

  **`get_automation` (definition) ≠ `get_automation_result` (history) — the old name
  does not help.** One answers *what the automation IS*, the other *what it DID*. The
  `_result` suffix was coined when there was no definition read, so it reads like "the
  resolved automation" instead of "its runs" — and **both take the same
  `{ automation_id }`**, so swapping them raises no error at all. The symptom is
  asymmetric and worth knowing: asking for history when you wanted the definition
  returns an **empty list on an automation that has never run**, from which one
  concludes it is empty or does not exist; asking for the definition when you wanted
  history returns a full configuration, from which one concludes it ran. Checking a
  configuration is `get_automation`; investigating an execution is
  `get_automation_result`.

  **There is no toggle tool, deliberately.** State is a **field** (`is_active` on
  `update_automation`), never an operation of its own. On the agent side, where
  `ativar`/`desativar` do exist as separate ops of the native `gerenciar_automacoes`,
  they called a **stateless toggle**: the route just inverted the stored value, so
  `desativar` on an automation that was already inactive **turned it ON** — and answered
  "status alternado com sucesso", which is true and says nothing. (There it was fixed by
  sending the explicit state; here the operation simply does not exist.) A verb that
  describes an intent about a target whose current value you never read is a blind flip;
  sending the desired state is idempotent, and survives a repeat, a retry and two
  concurrent calls.

### Delegate a bigger setup — the configuration architect

For a request that builds **3+ resources** (agents + sources + squad + groups…), topology of an
org, or anything that needs OAuth along the way, you can **delegate** to AFL's configuration
architect instead of making every call yourself. It maps the account, asks what is missing,
proposes a **plan that the user approves**, and only then creates/edits — running as the user,
with the same RBAC, inside a cost cap. A single tweak is cheaper done directly with the tools
above.

- **`mcp__afl__start_architect_run`** `{ prompt, organization_id?, teto_usd?, motor? }`
  (`agents:write`) → `{ runId, estado, url, proximoPasso }`. The run is **asynchronous and
  durable** (legs on a queue); the call returns at once. No `organization_id` = the token's
  org; personal token = personal scope. `teto_usd` defaults to 3, max 10. `motor`:
  `"plataforma"` (default — the platform's architect reasons, the loop below) or `"cliente"`
  (YOU reason through the `architect_*` tools and the platform calls no model — follow the
  **`afl-architect`** skill).
- **`mcp__afl__get_architect_run`** `{ run_id, after_seq? }` (`agents:read`) — state, cost/cap,
  the plan with each step's state, open questions and the event feed. **Poll it** (every
  ~20 s, passing `after_seq = ultimoSeq` to get only new events). Its `proximoPasso` tells
  you what to do next — follow it instead of guessing from the prose:
  - `answer_architect_questions` (state `aguardando_usuario`) — ask the USER, don't invent;
  - `approve_architect_plan` (state `aguardando_aprovacao`) — carries `versao`, the list of
    `destrutivos` (step ids) and `estimativaDeExecucao` (the model cost of executing the plan:
    steps with `semModelo: true` run without the model, at no model cost; each other step is
    ~1 call; `custoEstimadoUsd` null = no measurement yet). **Show the estimate to the user
    before approving**;
  - `get_architect_run` — still working; poll again. A run that created/edited an AFL App may
    stay in `verificando` for up to ~20 min (`aguardando_app` events): the platform waits for the
    page, then reviews it against the plan and tests its READ actions (`app_revisado`; writes and
    agent chats are never executed in the test) before terminating — poll every ~1 min, don't
    cancel or redo the app; the final summary carries the review per action;
  - `decisao_do_usuario` (`aguardando_orcamento`) — cap reached: raise it in the UI
    (`url`) or cancel;
  - `nenhuma` — terminal (`concluido`, `concluido_com_pendencias`, `encerrado_sem_mudancas`,
    `cancelado`, `falhou`, `expirado`). Report the plan steps' final states, not the architect's
    summary alone. `encerrado_sem_mudancas` means NOTHING was created or changed — say so and give
    the reason from the summary; never report it as success.
- **`mcp__afl__answer_architect_questions`** `{ run_id, respostas: [{ pergunta_id, resposta }] }`
  (`agents:write`). `resposta` carries `tipo` and the shape of the question:
  `{tipo:'escolha_unica', valor}` · `{tipo:'escolha_multipla', valores}` ·
  `{tipo:'texto', texto}` · `{tipo:'recurso', ids}` · `{tipo:'acao_necessaria', concluida}`
  (all but `texto` accept `outro`, free text). ≤4 per batch; a malformed answer is refused
  before anything is sent.
- **`mcp__afl__approve_architect_plan`** `{ run_id, versao, destrutivos_aprovados? }`
  (`agents:write`). **The approval IS the authorization of every write in the plan** — show
  the plan to the user and get a yes first. `versao` must be the one you read (an older one is
  refused: the plan changed). A destructive step (remove, disconnect, replace a squad graph)
  runs **only** if its id is in `destrutivos_aprovados`; the rest are skipped. Ask about each
  destructive step individually.
- **`mcp__afl__cancel_architect_run`** `{ run_id }` (`agents:write`) — cooperative cancel.
  What was already created **stays**.

The loop: `start_architect_run` → poll `get_architect_run` → `answer_architect_questions` /
`approve_architect_plan` as `proximoPasso` says → poll until terminal. Only the user's own runs
are reachable, and a token bound to an org only reaches that org's runs (anything else reads
as not found). The architect's own writes go through the same hub tools, so a finished run is
verified the usual way (`get_agent`, `get_squad`, `list_data_sources`…). Undoing a run (every
resource it created, in reverse order, as a new plan to approve) is on the run's page in the
UI (`url`).

**Client engine (`motor: "cliente"`)** — the loop and its rules live in the `afl-architect`
skill; the tools, all `{ run_id, … }`:
`architect_context { after_seq? }` (state, `fase`, `vez: cliente|plataforma`, `orientacoes` =
the doctrine to follow, plan, questions, events, `toolsDaFase` `{nome, classe, obrigatorios}`,
`proximoPasso`) ·
`architect_describe_tools { tool_names[] }` (1–15 names → `inputSchema`, `description`,
`obrigatorios`, `classe`, `chamavelNaFase`, from the run's hub session; unknown/out-of-perimeter
names come back with `erro`. Read it BEFORE proposing a step with `args` or calling
`architect_call_tool`, and use the EXACT argument names — prefer complete `args` in the plan) ·
`architect_map_account` / `architect_diagnose` / `architect_verify_plan` (read) ·
`architect_ask { perguntas[] }` (answers via `answer_architect_questions`) ·
`architect_propose_plan { objetivo, motivoDaMudanca?, passos[] }` (steps `{ titulo, detalhe?,
acaoTipo, toolName, alvo, args | semArgs, destrutivo, verificacao? }`; earlier resource =
`{"$passo": n, "campo": "id"}`; stops at `aguardando_aprovacao`) ·
`architect_call_tool { tool_name, args }` (the ONLY way to write inside the run — matches the
pending step and enters the undo; calling `create_agent` etc. directly bypasses both) ·
`architect_mark_step { passo, estado: executado|pulado|falhou, resultado_ref?, erro? }` (`pulado` = not
needed, resolved; `falhou` = not delivered, a pending item; both REQUIRE the reason in `erro`; a step
another one depends on is never `pulado`) ·
`architect_set_destination { escopo, organization_id?, motivo, origem, trecho? | pergunta_id? }` (discovery only, before any plan: puts
the run in the DESTINATION THE REQUEST NAMES — pick it from `architect_context.destinosPossiveis`
(personal + orgs where the person is an ACTIVE member). With TWO OR MORE destinations the platform
refuses the plan and any other question until the destination is confirmed
(`ARCHITECT_DESTINATION_NOT_CONFIRMED`): `origem: "pedido"` + `trecho` = the exact words of the request
that say WHERE (the place marker with the org name — "na organização X", "na X", "para a X" — or
"na minha conta"/"para mim"; the org mentioned as a SUBJECT, "notícias sobre a X", or its bare name,
is refused with `ARCHITECT_DESTINATION_NOT_IN_REQUEST`) (also when the run is already there), or ask ONLY
`destinosPossiveis.perguntaDeDestino` first — once the person answers (or when they said "na minha
conta"/"na X" in their own words), the PLATFORM confirms the destination itself (AV-3275):
`destinosPossiveis.confirmado` appears and asking where again is refused
(`ARCHITECT_DESTINATION_ALREADY_CONFIRMED`); only without `confirmado`, `origem: "resposta"` +
`pergunta_id`; never guess by name or screen. `destinosPossiveis.indisponivel: true` = the list could not be read: every destination
call, question and plan is refused (`ARCHITECT_DESTINATION_UNAVAILABLE`) until it can — re-read
`architect_context` shortly, and if it persists tell the person; never proceed in any destination. **Destination × MCP login:** a login WITHOUT an
organization can move the run to the personal account or to any org in that list; a login that
CHOSE organization A at consent (or an org API key) only accepts A — personal or another org is
refused with `ARCHITECT_DESTINATION_LOCKED_BY_LOGIN`: tell the person to reconnect the MCP without
choosing an organization (or choosing the other one). At most 3 destination changes per run
(`ARCHITECT_DESTINATION_CHANGE_LIMIT`)) ·
`architect_conclude { resumo }` (in discovery, with nothing to do, it ends **with no changes**, never
"concluded"). After approval the platform runs the steps with `args` on its
own; while `vez: "plataforma"` do not write (`ARCHITECT_NOT_CLIENT_TURN` = wait and re-read). Other
refusals: `ARCHITECT_RUN_NOT_CLIENT_ENGINE`, `ARCHITECT_RUN_TERMINAL`, `ARCHITECT_RUN_NOT_FOUND`,
`ARCHITECT_ORG_MEMBERSHIP_INACTIVE`, `ARCHITECT_ROLE_UNAVAILABLE`. Approval is still the
person's (here after an explicit yes, or on the screen). 24 h without activity → the run ends as
`falhou` (continue from the screen).

### Manage agents and skills

CRUD of the user's own agents and skills — separate from `chat_with_agent` (which
*uses* an agent). These reuse AFL's CQRS commands directly (no LLM in the middle).

- **Agents (org-aware)** — the CRUD tools route automatically between **personal**
  agents and **organization** agents (which live in the b2b service). `mcp__afl__get_agent`
  `{ agent_id }` (scope `agents:read`) returns the full config for either — for an org
  agent it also carries `groups` (the groups it is linked to). **The full config is only
  for the agent's owner** — or, for an org agent, whoever can train or administer it.
  Anyone else who can use the agent (a shared, public or subscribed agent, or an org
  agent you can only *interact* with) gets its card (`id`, `name`, `description`,
  avatar, `isActive`, `organizationId`, `configWithheld: true`; a personal agent's card also
  carries its voice — `elevenLabsVoiceId`, `voiceProvider`, `voiceStability`,
  `voiceSimilarityBoost`) — no `prompt`, no personality, no parameters. That is the same
  rule the AFL screens apply:
  `configWithheld: true` means "not yours to read", not "empty prompt". The owner of the
  organization (its recorded owner) always counts as able to administer its agents;
  its recorded admin counts only while they have no membership row there. A former
  member (deactivated membership) never counts.
  `update_agent` with `prompt_edits`/`prompt_append` on such a card is refused
  for permission — nothing is written.
  **Usage numbers (AV-3020).** `get_agent` also takes `include_stats: true` (usage,
  performance and cost over the window — default last 30 days, `start_date`/`end_date` in
  ISO) and `include_executions: true` (the execution history, `executions_limit` 1–100,
  `executions_offset`). They come back under `usage` — the SAME numbers the agent's
  analytics tab shows, read with the tab's rule: only the personal agent's owner or an
  ACTIVE member of the agent's organization sees them (org cost is management data).
  Without that, `usage.statsUnavailable`/`usage.executionsUnavailable` comes with
  `reason: "forbidden"`; an analytics outage comes as `reason: "unavailable"` — the numbers
  are UNKNOWN then, never zero. Nothing is read unless you ask.
  **`mcp__afl__improve_agent_prompt`** `{ agent_id, mode?: "improve"|"validate", draft? }`
  (scope `agents:read`, AV-3021) is the screen's "Improve with AI" and prompt-adjustments
  badge, as a **proposal that never writes**: `improve` returns
  `proposal.melhoria.improvedPrompt` (+ `applied: false` when the rewrite did not beat the
  original and was discarded), `validate` returns `proposal.validacao` (score, issues,
  recommendations; `ok: false` = the screen would block the save). It evaluates the stored
  prompt, or your `draft`. Only whoever can read the config (owner / org trainer or admin)
  gets a proposal; anyone else is refused (`blocked`). It calls an LLM (cost). To APPLY,
  show the proposal to the user and, with their go-ahead, call `update_agent`.
  **`mcp__afl__create_agent`** (scope `agents:write`): without `organization_id` it creates
  a **personal** agent (only `name` ≥3 chars required); with `organization_id` it creates an
  **org** agent (requires `name` + `prompt`, and the user must be **admin/owner** of the
  org). Other optionals: `description`, `prompt` (system instructions), **`agent_type`**
  (the subtype — see below), `level` (personal
  only), `temperature` (0–2), `category`/`target_audience` (personal only),
  `avatar_icon`, `avatar_color`, `tool_use_enabled`, and `group_ids` (org only — see below).
  **The model is not one of them** — see the note below.
  **Duplicate an agent:** `create_agent { from_agent_id, name? }` copies one of **your
  personal** agents (only the owner duplicates; org agents and the Alter are refused —
  `AGENT_CLONE_ORG_NOT_SUPPORTED` / `AGENT_CLONE_ALTER_NOT_ALLOWED`). With `from_agent_id`
  only `name` is accepted (omitted = `"<name> (cópia)"`); adjust the rest afterwards with
  `update_agent`. The copy takes the prompt, configuration, level/subtype, the **enabled
  skills without their secrets** and the data sources **you can reach**; it never takes the
  knowledge base, history, Life Memory, shares, widgets or an image/video avatar. Read the
  reply: `skillsToReconfigure` (skills that need their secret fields set again before they
  work — `update_agent_skill`), `skillsNotCopied` and `dataSourcesNotCopied` (with the
  reason) — do not tell the user the copy is identical. It counts against the plan's agent
  quota like any creation. `delete_agent` undoes it.
  **`tool_use_enabled`** (boolean, default `true`; personal **and** org, on `create_agent`
  and `update_agent`) declares whether the agent uses tools at all. Set it to `false` only
  for an agent that just **reports** what it is given — a transcriber, a translator, a
  summarizer of the text it receives: it gets **no tool catalog in any channel** and no
  "announced action not executed" nudge. Do not switch it off on an agent that has to look
  anything up, search a knowledge base or act — it would answer from the prompt alone.
  Omitted on `update_agent` = current value kept; it is a real boolean (the string
  `"false"` is rejected). The reply carries the effective `toolUseEnabled`; if the write did
  not confirm it, it comes under `requestedNotConfirmed` instead — treat that as *not set*.
  **`auto_approve_whatsapp_messages`** (boolean, personal **and** org agents, `update_agent`
  only) is the per-agent half of the WhatsApp **dual opt-in**: an agent sends WhatsApp
  (text or audio) without manual approval only when this flag **and** a master switch are
  both on. **Turning it ON** returns `pending_confirmation` (send it alone in the call;
  architect sessions and person-less keys cannot turn it on); turning it off writes directly. Which master switch depends on the agent: on a **personal** agent, the user's
  own; on an **org** agent, the master switch of **whoever paired the WhatsApp number used
  for the send**, and only while that person is an active member of the org (not the
  switch of whoever is chatting). On an org agent the flag itself needs an active
  admin/owner, like the rest of the update. The master switch is **not writable by any
  tool** — it is turned on in the AFL UI (WhatsApp → Connection tab → "Automatic sending by
  agents", in the personal integrations or the org's). So setting this alone never unblocks
  a send: if the agent still answers `APPROVAL_REQUIRED`, tell the user which master switch
  is missing (theirs, or the number's pairer's for an org agent), don't retry. `get_agent`
  returns it as `autoApproveWhatsappMessages`; the reply echoes it under `updated`.
  **`is_publishable`** (boolean, personal **and** org agents, `update_agent` only) is the flag
  that lets the agent chat in **free text with anonymous visitors of a public AFL App**.
  Without it, every agent action of a public app is refused (`agent_not_public` for the
  visitor, `lastDenial.reason: agent_not_publishable` for the owner in `get_app_web`). It is
  **not** `is_public` (store listing for signed-in users) — never use one for the other.
  Same authorization as the UI toggle: on a personal agent, **only the agent's owner**; on an
  org agent, an **active admin/owner of the agent's organization**. Anyone else gets an error
  and nothing in that `update_agent` call is written. **Turning it on (`true`) widens access**
  (it exposes the agent's connected data to anyone with the app link): it comes back
  `pending_confirmation` with a `confirmationId` and writes **nothing** until `confirm_action`
  — show the summary and confirm only on the user's explicit yes. Send it **alone** (only
  `agent_id`, `is_publishable` and, if needed, `group_ids`); an architect session and an org
  key without a person cannot turn it on. Turning it **off** (`false`) is written immediately,
  before the rest of the update, through its own route; the reply echoes it under `updated` as
  `isPublishable`.
  **Personality, tone, language, voice and video** (personal **and** org agents,
  `update_agent` only; org needs an active admin/owner, like the rest of the update) — the
  same fields the agent's config screen and the Alter's `gerenciar_agentes` write:
  `personality` `{ creativity, formality, verbosity, empathy, humor }` on a **0–100** scale
  (the screen shows 1–10: 7 there = 70 here) — send only the sliders that change, the
  others are kept; `personality_traits` **redefines** the list (`[]` clears; ids
  `professional`, `friendly`, `casual`, `formal`, `empathetic`, `direct`, `creative`,
  `analytical`, `supportive`, `balanced`); `tone_of_voice` (`professional`, `friendly`,
  `casual`, `formal`, `enthusiastic`); `language` (`pt-BR`, `en-US`, `es-ES`);
  `voice_enabled` (ElevenLabs TTS — it has a cost; turning it off on a personal agent also
  clears the chosen voice); `eleven_labs_voice_id` (choosing a voice alone also turns voice
  on; with `voice_enabled` in the same call, `voice_enabled` wins); `voice_settings`
  `{ stability, similarity_boost }` on **0–1**, only what changes; `video_enabled` (the avatar
  videos themselves are uploaded in the UI — there is no tool field for their URLs). Values
  outside these lists/ranges are refused before any write. The reply echoes them under
  `updated` (`personality`, `personalityTraits`, `toneOfVoice`, `language`, `voiceEnabled`,
  `elevenLabsVoiceId`, `voiceSettings`, `videoEnabled`).
  **Context retention** (personal **and** org agents, `update_agent` only — AV-3016):
  `context_retention_days`, an integer **1–365**, or `null` for **no limit**. Messages older than that many days stop
  entering the history the agent sends to the LLM (the per-turn history and the rolling
  summary); they stay in the database and in the visible conversation — **nothing is
  deleted**, so lowering it writes directly, without a confirmation card. It does not touch
  long-term memory (Life Memory) or the knowledge base. No agent has a window by default
  (personal or org): `null` = no limit. Echoed as `updated.contextRetentionDays`;
  `get_agent` returns `contextRetentionDays` (`null` = no limit).
  **Avatar image** (personal **and** org agents, `update_agent` only — AV-3002): exactly ONE
  of `avatar_file_key` (an image file_key **of yours** — a chat attachment or an export;
  someone else's key is refused with `AVATAR_ARQUIVO_ALHEIO`), `avatar_image_url` (an
  http(s) URL, downloaded through the guarded fetcher — internal addresses are refused with
  `AVATAR_LINK_RECUSADO`) or `generate_avatar: true` (the UI's "generate avatar" robot, in
  the agent's color). JPEG/PNG/WEBP up to 10 MB; anything else is `AVATAR_FORMATO_INVALIDO`
  / `AVATAR_GRANDE_DEMAIS`. The platform stores it as a 512² progressive JPEG (≤50 KB) and
  the reply echoes the stored URL under `updated.avatarImageUrl`. Same authorization as the
  rest of the update; a refusal writes **nothing** in that call (the image is prepared before
  any other write).
  **Avatar videos** (standby / active-while-speaking, personal **and** org agents — AV-3038):
  `avatar_standby_video` and `avatar_active_video`, each either a video file_key **of yours**
  or an http(s) URL (same ownership and guarded-download rules as the image). The platform
  does **not** transcode: the file must already be **MP4, at most 720p (1280×720, either
  orientation) and at most 500 KB** — otherwise it is refused with `AVATAR_FORMATO_INVALIDO`,
  `AVATAR_VIDEO_ACIMA_DE_720P` or `AVATAR_GRANDE_DEMAIS` and nothing is written. Setting a
  video switches the avatar to `dual_video` (as the UI upload does) without touching the
  icon, color or image; `""` or `null` removes that video directly. Echoed under
  `updated.avatarStandbyVideoUrl` / `updated.avatarActiveVideoUrl`.
  **`is_active` on an ORG agent** (AV-3015): **re-activating** (`true`) goes straight through.
  **Deactivating** (`false`) switches the agent off for the whole team, so it comes back
  `pending_confirmation` with a `confirmationId` — **nothing changes until
  `confirm_action`**; show the summary to the user and confirm only on their "yes". Send it
  **alone** (`{ agent_id, is_active: false }`): mixed with other fields it is refused without
  writing anything. Only an active admin/owner of the org can do it (re-checked on accept).
  **Agent permissions on `update_agent`** (AV-2952) — the same rules and services as the
  agent's Permissions tabs, never a side door:
  - **`delete_permissions`** `{ connector: true|false }` (personal **and** org agents) — the
    per-connector "allow permanent delete" switches (`hubspot`, `gmail`, `google_calendar`,
    `google_sheets`, `outlook_mail`, `outlook_calendar`, `excel`, `sharepoint`, `onedrive`,
    `teams`, `outlook_contacts`, `m365_groups`, `notion`, `mcp`). Off by default; an unknown
    key is refused (not ignored). Personal: owner only; org: active admin/owner.
  - **`permissions`** `[{ target_type: "user"|"group", target_id, can_interact, can_train,
    can_execute_animus_actions, can_execute_integration_actions, remove }]` (org agents only)
    — who in the org uses the agent, per **member or group**, with the four grants of the
    org permissions tab. Each item updates only the flags it sends; `remove: true` drops the
    target's row. The target must be an **active member** or a **group of that org**.
    Different from `group_ids`, which *redefines* the groups with "interact" only.
  - **`use_person_memory`** (boolean, org agents only) — the org agent reads the personal
    memory (Life Memory) of whoever is talking to it.
  - **`tool_permissions`** `[{ tool_name, can_execute, max_executions_per_hour,
    max_executions_per_day }]` (personal **and** org agents, AV-2980) — per native tool:
    whether the agent may run it and how many times per hour/day, checked on **every**
    execution. Each item changes only the fields it sends; a ceiling of `null` removes it.
    `tool_name` is the exact native tool name — a `skill_*` name or an unknown one is
    refused (skills are switched with `enable_agent_skill`/`disable_agent_skill`). The current
    state comes in `get_agent` as `toolPermissions` (only blocked or capped tools; any tool
    not listed runs freely) — for whoever can configure the agent.

  Anything that **widens** access — enabling a delete switch that is off, granting a flag the
  target did not have, turning person memory on, unblocking a tool, raising or removing a
  tool ceiling — writes **nothing**: it comes back
  `pending_confirmation` with a `confirmationId` and a human-readable `summary`. Show the
  summary to the user and call `confirm_action` **only with their explicit yes**. A widening
  request must go **alone** in its call (any other field alongside it is refused, nothing
  written); an architect session and an org key without a person cannot widen at all.
  Anything that only **narrows** (`false`, `remove`, a new or lower ceiling) is written immediately, with the rest of
  the update, and echoed under `permissions` with the re-read state.
  **`agent_type` is the one model lever a tool has.** It is the same value `get_agent`
  returns as `agentType`, and it is the matrix's subtype row: precedence is *agent's own
  model → **subtype** → functionality → default*. Omitted, an agent is born `assistant`,
  usually the cheapest mapping — so a whole squad built through the hub runs on the small
  model unless you say otherwise, which is invisible from every listing. It is an enum
  (`assistant`, `analyst`, `researcher`, `advisor`, `teacher`, `coach`, `creative`,
  `developer`, `support`, `custom`; `alter`/`role` are personal-only) because a value
  outside the list does not fail — it just matches no matrix row and falls back to the
  generic model, in silence. Two consequences worth planning around:
  - **Setting a subtype does not promise a better model.** It selects the matrix *row* an
    admin configured; a subtype with no row simply falls through to the `chat` functionality.
    Confirm the outcome in `get_squad` → `modelResolution.resolvedModel` (or the turn record) instead of
    assuming the write bought you anything.
  - **It works on ORG agents too — at creation *and* on `update_agent`.** This doc said the
    opposite for a month: the refusal was real, but it lasted a single day, until
    `PUT /internal/organization-agents/:id` started carrying the field. Verified end to end
    (four org agents re-typed through the tool, re-read with `get_agent`). The org list is
    the nine of `ORG_AGENT_SUBTYPES` — `assistant`, `teacher`, `advisor`, `coach`,
    `researcher`, `creative`, `analyst`, `developer`, `support`; `alter` is **coerced** to
    `assistant`, and `custom`/`role` are personal (the internal route does not reject them,
    but they are outside the org list — do not send them to an org agent). This matters
    because squads run on ORG agents: without it, an agent born `assistant` would be stuck
    there for good, since changing it would mean recreating the agent and losing the id
    every squad step references.
  **`mcp__afl__update_agent`** `{ agent_id, ... }`
  (`agents:write`) patches fields (omitted = preserved; on an org agent `category` is
  ignored — it is the only personal-only field — `is_active: false` asks for confirmation
  (see above), and `group_ids` **redefines** the groups). The reply **echoes the fields it changed** under `updated`,
  with the *effective* value the write returned (so an org `alter` comes back as
  `assistant`), plus `promptChars` when the prompt changed — never the prompt text. Anything
  asked for that the write did not confirm is listed apart, under `requestedNotConfirmed`.
  **Do not call `get_agent` just to verify a write**: it returns the agent's whole prompt,
  thousands of tokens, to confirm a one-word enum.

  > **`max_tokens` and `llm_model` no longer exist on this surface** (removed 2026-08-07),
  > and for the same underlying reason: both looked like controls and decided nothing.
  > `max_tokens` presented itself as *"the agent's response token cap"*, range-checked
  > 100–8000 — and was **never read by the execution loop**, which always took the
  > per-call ceiling from the *model*. An agent configured at 2000 produced 5,712 output
  > tokens in one turn, so anyone sizing cost by it was sizing fiction. (Related reading
  > trap that still applies: the `out` in the verifiable turn block is the **sum of the
  > turn**, which makes several calls when tools run — a per-call cap could never account
  > for it.) `llm_model` went because **model choice belongs to the LLM matrix**, resolved
  > per functionality/plan/subtype and administered by admins; a model pinned on the agent
  > bypasses that matrix, and the visible symptom was the same agent running on different
  > models depending on the invocation path, with nobody able to say why.
  **To change PART of the agent's `prompt`, use `prompt_edits` / `prompt_append` /
  `prompt_prepend`** — same anchored-edit contract as `update_skill` (literal match,
  must be unique, aborts the whole call on a miss, cannot be combined with the full
  `prompt`). The current value is read through the same route that writes it, so an
  org agent is read from the org side and a personal one locally.
  **`mcp__afl__delete_agent`** `{ agent_id }` (`agents:write`) soft-deletes.
  **`mcp__afl__clear_agent_conversations`** `{ agent_id }` (`agents:write`) permanently
  deletes **the token owner's own** conversation history with that agent (messages and
  conversations; other people's stay) — the "Apagar mensagens" button of the agent's
  configuration tab, same rule (agent owner; org agent: active admin/owner). It is
  irreversible, so it **always** returns `pending_confirmation` with a summary saying how
  many conversations and messages go — show it and call `confirm_action` only on the
  person's "yes". No conversations = nothing to confirm. An organization key (no person)
  and the configuration architect are refused (`blocked`).
  An org agent shows `type: "organizational"` + `organizationId` in `list_agents`; writing
  to it needs org admin/owner (enforced server-side) — being the agent's *creator* is not
  enough, so a refusal naming "admin/owner" means the role is missing, not the id. Don't
  route around it via `chat_with_agent` + the native `gerenciar_agentes` tool: that path
  enforces the same rule now.
- **Reading the org's shape — `mcp__afl__get_organization_topology`**
  `{ organization_id?, detail?, node_types?, max_nodes? }` (scope `agents:read`).
  Returns the organization **graph** — organization, groups, members, agents, data sources
  and integrations as nodes, plus the edges between them — **already cut down to what you
  can see**. Use it before acting: to find an org agent's **sibling agents**, to see which
  group something belongs to, and to locate **where a resource lives** (which source, which
  integration, which group) instead of guessing or spending a `chat_with_agent` on it.

  - **The result is scoped to YOU, server-side.** There is no user parameter and there will
    not be one: the cut is decided from the bearer token's user. `scope` (`"all"` |
    `"groups"`) and `visibleGroupIds` in the response tell you **which** cut you are looking
    at. A member who only sees group A never receives group B's nodes. Reading it requires
    an **active** membership; a refusal comes back as `blocked`, and a failure to *evaluate*
    the membership also refuses (unavailable never means authorized).
  - **The default is compact, on purpose.** `detail: "compact"` (default) gives `counts`
    (per-type totals for the **whole graph in your scope**), `visibleGroupIds`, and nodes as
    `{ id, type, label, sub? }`. It **omits every edge** and each node's `meta`. Ask for
    `detail: "full"` when you need the relations — edge `kind` is `org | pertence | acessa |
    depende | habilita | compoe | sequencia | executa | publica`.
  - **`node_types` narrows the presentation, not the scope** (`counts` still reflects
    everything you can see), and `max_nodes` (default 250, max 5000) truncates **with a
    `truncated` block** naming what was dropped per type — repeat with `node_types` for the
    part you still need.
  - **A partial graph is never presented as complete.** `partial: true` plus `unavailable[]`
    name what was not collected: today `squads`, `steps`, `skills` and `apps` come back as
    `not_implemented_v1`, and cross-service reads that failed appear as `read_failed`.
    As everywhere in this hub, **a missing node means this listing did not bring it — never
    that it does not exist.**
  - **`costCenters` — this is where a budget refusal becomes actionable.** When an LLM call
    is refused with `LLM access blocked for cost_center <uuid>` (or `LLM quota exceeded for
    cost_center <uuid>`), that uuid is **neither the organization nor the user** — it is a
    cost center, and this block is what resolves it. Each entry in `costCenters.visible[]`
    carries `id`, `name`, `limits` (**`monthlyCostLimitBrl`**, `monthlyTokenLimit`,
    `dailyRequestLimit`), `appliesToYou` and, decisively, **`blocking`**, **`exhausted[]`** plus
    **`undecidable[]`** — which dimension ran out (`monthly_cost` | `monthly_tokens` |
    `daily_requests`). Raising a *different* ceiling (the account's, the plan's) does not
    unblock this one; say which dimension to raise.
    - **Spend is for those who administer the org.** With **`costCenters.usageVisible: true`**
      an entry also carries `usage` (`currentMonthCostUsd`, **`currentMonthCostBrl`**,
      `currentMonthTokens`, `currentDayRequests`), `usagePercentOfCostLimit`, `usdBrlRate` and
      `assignedTo` (groups and users). With `false` (a plain member, or the check could not be
      made) those fields are `null` beside `numbersWithheld: true`, here and in
      `organizationLimit.entry`, and that `null` does **not** mean "no exchange rate". The verdict
      still ships, so a member can tell which dimension refused and whom to ask. Never estimate
      the withheld numbers.
    - **Two currencies, both declared (migration 0267).** The ceiling is quoted in
      **BRL** — that is the currency the customer contracts it in, and the `Brl` suffix in
      the name is the contract. Spend is metered in **USD**, because that is what Bedrock
      and OpenAI bill in, and converting the measured fact would rewrite it with a rate. So
      `usage` ships both: the metered figure (`currentMonthCostUsd`) and the same spend in
      the ceiling's currency (`currentMonthCostBrl`), with the rate that linked them in
      **`usdBrlRate`**. Always compare `currentMonthCostBrl` against
      `monthlyCostLimitBrl` — comparing the dollar figure to the real one reads roughly 5×
      more optimistic than the truth.
    - **`undecidable[]` is a third state, not a synonym for "all clear".** With no exchange
      rate, `currentMonthCostBrl` and `usagePercentOfCostLimit` come back `null`,
      `monthly_cost` lands in `undecidable[]` — and **`blocking` stays `true`**, because
      that is what the gate does: a declared ceiling that cannot be evaluated DENIES. In
      that state claim neither headroom nor exhaustion; say the budget could not be
      evaluated.
    - `configuredMonthlyCostLimitBrl` is the ceiling an admin typed on the cost center;
      `limits.monthlyCostLimitBrl` is the one actually in force (the `llm_usage_limits`
      row). When they diverge the difference shows up in `warnings` — the second one wins.
    - **The cut is declared, like the graph's.** `costCenters.scope` is `"all"` for org
      **admin/owner** (every cost center of the organization) and `"yours"` for a plain
      member, who only sees the centers that **apply to them** — a member does not enumerate
      other people's budgets. `administrators[]` ships in both cases: that is who to ask.
    - **The hub does not administer budget** (security decision — that stays outside the
      agent channel). `costCenters.manageAt` (and every `manageAt`/`seeAt` inside
      `personalLimits`, `organizationLimit` and the sponsorship entries) is the **ready URL**
      of the AFL screen where a ceiling is changed — or its consumption read — already on the
      environment's host: hand it to the person as is, never rebuild the host. Only when the
      server has no configured frontend base does it come as a bare path (`/…`). There is no
      tool for changing a ceiling and there will not be one.
    - `enforced: false` means "no limits row" — the center **blocks nothing**, it is not a
      zero ceiling. A configured ceiling that diverges from the enforced one shows up in
      `warnings`. If the budget read itself fails, `costCenters.unavailable` says so and the
      graph still comes back whole — never "it does not exist".
    - **`costCenters` answers "what can REFUSE a run of mine", not "what are the org's cost
      centers"** — and since 2026-09-23 it covers all **seven** levels that can refuse, each
      in its own block: `visible[]` (`cost_center`), `personalLimits.entries[]` (`plan` and
      `sponsorship`, plus the `user` ceiling), `organizationLimit.entry` (`organization` —
      the subscription/plan ceiling, which is a level ABOVE the cost centers and used to be
      invisible here), `automationLimits` (`automation`, one entry per automation that
      *declares* a ceiling) and `platformSpendingCap` (`spending_cap`, the platform
      spending ceiling). Reading only `visible[]` and concluding "nothing blocks" is the mistake this block was rebuilt to prevent: a refusal
      marked `quota_scope=organization` was once diagnosed against the fullest cost center,
      which was not the one denying.
    - **`blockingAny` vs `blockingAmongRead`.** `blockingAny` is `true` when something
      refuses, `false` only when nothing refuses **and every deciding level was read**, and
      `null` when the answer is unknowable — a block missing, a read that failed, or a
      declared partial cut (`automationLimits.partial`, which happens for a plain member,
      because automation visibility is group-scoped and that rule lives in the b2b service).
      `blockingAmongRead` is the weaker claim that is always safe: nothing refuses among the
      levels actually read. **Never turn `null` into "nothing blocks"** — repeat the call
      only when the cause is a failed read; for a partial cut, repeating changes nothing.
    - **`platformSpendingCap` is a verdict without numbers.** It ships `enforced`, `blocking`
      and `exhausted[]`, and deliberately **omits `limits`/`usage`** (`numbersWithheld:
      true`, stated in `warnings`): that ceiling is the platform's own invoice and its
      counter aggregates every customer's usage, so the figures are not yours to see. The
      verdict is still complete — and `manageAt` is `null` because there is no screen and no
      upgrade: if this one is blocking, nothing you do in the product changes it.
      `hasCap` says a ceiling is **in force** at all (it was `hasKey` before AV-2588);
      `enforced` says it also declares at least one limit — `hasCap: true` with
      `enforced: false` is a ceiling in force that refuses nothing.
    - **Old refusals still say `api_key`.** Before AV-2588 this level stamped
      `quota_scope=api_key` ("…for API key global"). Refusals recorded back then — a squad
      step's error, an automation pause event — keep that text. It is the **same platform
      ceiling**: `api_key`, `spending_cap` and the message catalogue's `platform` all name it.
- **Put an org agent in a group — and create the group if it isn't there.**
  `mcp__afl__list_organization_groups` `{ organization_id? }` (scope `agents:read`) lists
  the org's groups (`{ id, name, description, groupType, hierarchyLevel }`); omit the id to
  use the token's org. Resolve the group **by name here** and pass its `id` in `group_ids` —
  never guess a group uuid. When the group does not exist yet,
  **`mcp__afl__create_organization_group`** `{ organization_id?, name, description?,
  group_type?, parent_group_id?, color?, icon?, responsibilities?, metadata? }` (scope
  `agents:write`, org **admin/owner**) creates it and returns the `id` you pass straight to
  `group_ids` — in `create_agent`/`update_agent` (the agent joins the group) **and** in
  `create_squad`/`update_squad` (the squad's group scope); building a whole org over MCP
  used to stop exactly here.
  **`mcp__afl__update_organization_group`** `{ group_id, organization_id?, … }` patches it
  (only the fields you send; an empty patch is refused instead of returning the group
  untouched and looking like it applied). `group_type` is `time | area | contexto | papel |
  organizacao`. Two things that decide whether your first call works:
  - **`hierarchy_level` is NOT a parameter.** The level is **derived** from
    `parent_group_id` — no parent = root, level 1; with a parent = the parent's level + 1,
    and the parent must belong to the **same organization**. Accepting the field would be
    offering a way to persist an incoherent tree.
  - **`name` is UNIQUE within the organization.** Repeating an existing name comes back as
    `Nome já está em uso` — that is not a create failure to retry, it is a **rename**:
    resolve the existing group with `list_organization_groups` and use
    `update_organization_group`.
  **`mcp__afl__delete_organization_group`** `{ group_id, organization_id?, confirm: true }`
  (`agents:write`, org **admin/owner** with an ACTIVE membership) deletes a group. It is a
  **cascade** — the group *and* every membership association — and a change in
  **authorization** (agents, squads and sources scoped to it lose that scope), so
  `confirm: true` is required and you should show the user what hangs on the group
  (`get_organization_topology`) before sending it. A group of another org comes back as
  not found (`blocked`), never deleted.
  `group_ids` is **REPLACE, not append**: the list is the desired final state,
  groups left out are unlinked and `[]` unlinks all, which makes resending the same list
  idempotent. Omitting it in `update_agent` leaves the groups untouched — read the current
  ones from `get_agent` first when you mean to add to them. In `update_agent`, a list that
  **adds** a group the agent did not have widens access: it comes back `pending_confirmation`
  (nothing written until `confirm_action`, on the user's explicit yes), must go **alone**
  (only `agent_id`, `group_ids` and optionally `is_publishable`), and an architect session or
  an org key without a person cannot do it. A list that only **removes** groups is written
  immediately. In `create_agent` the linking
  happens *after* the agent exists, so a failure there returns the agent plus a `warning`:
  fix it with `update_agent`, don't recreate. `group_ids` on a personal agent is an error.
- **Skills** — `mcp__afl__list_skills`
  `{ visibility?, type?, category?, search?, organization_id?, page?, limit?, fields?, include_inactive? }`
  and `mcp__afl__get_skill` `{ skill_id }` (scope `skills:read`). `get_skill` also returns
  `agents` — the agents that use the skill, ONLY those you can reach (same rule as the
  screen's "used by" list) — and `assets`; if either could not be read it comes as
  `{ error }`, never as an empty list (don't report "no agent uses it" from an error).
  **`mcp__afl__validate_skill`** (scope `skills:read`) checks a skill DRAFT without saving
  anything — same fields as `create_skill` (`slug`, `name`, `description`, `type`,
  `prompt_injection`, `tool_definitions`, `execution_config`, `parameters_schema`,
  `default_parameters`) — and returns `{ ok, errors[], warnings[] }` with every problem at
  once (the same validator the in-chat builder uses; no LLM; slug uniqueness is only
  checked by `create_skill`). Validate before creating instead of creating to find out.
  **Start with `visibility`, not with the whole catalog.** It takes `personal |
  organizational | platform`, and it is the first filter because an unfiltered listing is
  dominated by the platform skills, which are the same for everyone and usually not what
  you are looking for: on 2026-08-04, one `limit: 200` call with no filter returned **170 skills
  (152 platform, 18 of the org) — 94,069 characters over 1,898 lines**, and blew the MCP
  client's response limit. 89% of that was the part nobody asked for.
  `visibility: "organizational"` (+ `organization_id`) answers "what has THIS org built";
  `"platform"` (+ `search`) answers "is there a native capability for X"; `"personal"` is
  yours. Omitted = everything.
  The listing is **paginated and compact by default** (`limit` 50, cap 200): it returns what you need to
  CHOOSE a skill, not its full config — `fields: "full"` or `get_skill` for that. Same for
  `mcp__afl__list_data_sources` (`scope`, `page`, `limit`, `fields`, `source_type`), whose
  items omit absent fields entirely instead of asserting `null`.
  **`mcp__afl__create_skill`** (scope `skills:write`) — required `slug`
  (`^[a-z0-9][a-z0-9-]*$`), `name`, `description`, `type` (`prompt|tool|composite`);
  optional `organization_id`, `group_ids` (org skill only — see below), `category`,
  `prompt_injection`, `tool_definitions[]`, `execution_config`, `parameters_schema`,
  `default_parameters`. Visibility is **derived
  from the target org**: `organization_id` (or the org of an org-scoped token) → skill of
  that **organization** (caller must be a member); no org → **personal**. The response
  echoes `visibility` + `organizationId`. **`mcp__afl__update_skill`**
  `{ skill_id, group_ids?, ... }` (`skills:write`) patches (slug/type/visibility are immutable).
  **Who may edit is the AFL screen's rule** (AV-2984): the owner of a personal skill; on an
  organization skill, an org admin/owner with an ACTIVE membership or the admin of the group the
  skill is restricted to — a plain member gets `blocked` (nothing written), even for a skill they
  created; platform skills are admin-area only. **`mcp__afl__delete_skill`** `{ skill_id }` (`skills:write`).
  - **Testing a skill — `mcp__afl__test_skill`** `{ skill_id, params?, operation?, config? }`
    (`skills:write`, AV-2987) is the screen's "Testar" button: it runs the skill's **webhook once**
    through the same service (`POST /api/skills/:id/test`). Who may test: whoever can **see** the
    skill. A **GET** webhook runs right away; any other method (POST is the default) calls the
    destination for real and may write there, so it returns `requiresConfirmation` with a
    `confirmationId` — **nothing runs until `confirm_action`** (show the `summary` to the person
    first). An org key without a person (`SKILL_TEST_NEEDS_PERSON`) cannot test a writing webhook.
    `config` overrides the skill's default parameters for this run and is never echoed. Prompt and
    native skills are not testable in isolation (`SKILL_NOT_TESTABLE` — enable the native one on an
    agent and ask for the action). Read the outcome by **`desfecho`**, not by the prose:
    `passou` (with `resultado`); `teste_falhou` (`SKILL_TEST_FAILED` — the skill RAN and the
    destination failed/refused: fix URL, method, auth or params; this is not a platform failure);
    `infraestrutura` (`SKILL_TEST_UNAVAILABLE` — the platform failed and the skill did NOT run;
    retry later). A writing test that failed by timeout may still have reached the destination:
    check there before repeating. If the skill's method/URL changed between the request and the
    confirmation, the confirmation is refused (`SKILL_TEST_TARGET_CHANGED`).
  - **Scoping an org skill to groups — `group_ids`.** `create_skill`/`update_skill` take
    `group_ids` (resolve ids with `list_organization_groups`), **organization skills only**
    (on a personal or platform skill it is refused). Same contract as an agent's `group_ids`:
    **omitted = leave the scope alone; a list = the FINAL state (REPLACE, not append);
    `[]` = the whole organization.** Org **admin/owner** may pick any group of the org; a
    **group admin** only groups they administer and cannot leave the skill org-wide (`[]`). A
    group that is not in the org is refused with a clear error, before anything is written.
    On `create_skill` with `group_ids` **omitted** (same as the b2b screen): org admin/owner →
    org-wide; a **group admin** who is not org admin/owner → the skill is born scoped to the
    one group they administer, or, if they administer more than one, the call is refused
    **before creating** asking for `group_ids`; a plain member keeps today's behavior.
    `update_skill` with `group_ids` omitted never touches the scope.
    **Re-scoping** (`update_skill` with `group_ids`): a group admin may only touch a skill whose
    CURRENT groups are all groups they administer — an org-wide skill, or one that includes a
    group they don't administer, is org-admin only (refused, nothing written).
    **Widening needs a person** (AV-2984): an `update_skill` whose `group_ids` WIDENS who reaches
    the skill (adds a group that wasn't there, or `[]` on a restricted skill) is NOT written — it
    returns `pending_confirmation` with a `confirmationId` (approve with `confirm_action`), and it
    must go ALONE (send other fields in a separate call first, or it is refused). Narrowing (or
    repeating the current scope) is written directly. An architect session or an organization key
    without a person can only narrow (`blocked`).
    The scope write is atomic: on `create_skill`, if the groups cannot be saved the creation is
    **undone** and the call fails (`Skill NÃO criada…`) — nothing is left open to the whole org;
    just retry. On `update_skill`, a failed group write leaves the previous scope in place and the
    error says the groups did NOT change (other fields were saved).
  - **Group scope is enforced on every path** (same rule as the AFL screen): `list_skills`,
    `get_skill`, `list_skill_assets`, the agent skill picker and `enable_agent_skill`. A member
    sees an org skill with no scope (or scoped to everyone) and the ones scoped to a group they
    are an ACTIVE member of; org admin/owner and "all groups" members see all; a **group admin**
    sees only the skills scoped to the groups they administer (not the org-wide ones — same as
    the screen); the creator always sees their own. `get_skill` answers `skill not found` — the
    same as for an id that does not exist. Org skills carry `groupIds` (`[]` = whole org; the
    field is ABSENT when the scope could not be read — "unknown", never "whole org"). If the
    scope cannot be evaluated, org skills are hidden (fail-closed). `list_skills` filters
    **before** paging, so `total`/`hasMore` count only what you can see.
  - **Linking a group-restricted skill to an agent.** `enable_agent_skill` (and re-enabling) is
    refused with `SKILL_OUT_OF_GROUP_SCOPE` when the caller does not reach the skill.
    `list_agent_skills` lists such a skill only as the link (`restrictedSkills: [{agentSkillId,
    skillId, enabled, restricted:true}]`, no name/config) so you can still disable it. A skill
    already enabled on an agent keeps working in that agent's turns for whoever uses the agent —
    who uses the agent is governed by the agent's own sharing.
  - **Deleting is a SOFT delete, and the skill keeps its slug.** It becomes `isActive: false`,
    leaves the default `list_skills`, and `create_skill` with the same slug answers
    `already exists` (when you can manage it, the error names it: `... but is INACTIVE (id …)`).
    To find it, `list_skills { include_inactive: true }` (adds your inactive personal/org skills;
    inactive platform skills never show); to reuse it, `update_skill { skill_id, is_active: true }`
    and edit — or pick another slug. Same for a skill switched off with `is_active: false`.
  - **To change PART of a `prompt_injection`, never resend the whole text.** Use
    `prompt_injection_edits: [{ find, replace, replace_all? }]` — anchored
    substitutions applied server-side to the CURRENT value. `find` is matched
    **literally** (whitespace, line breaks and accents count) and must be unique;
    zero matches, or more than one without `replace_all`, aborts the whole call and
    nothing is written. `prompt_injection_append` / `_prepend` add a section without
    an anchor. `prompt_injection` (the full field) still exists but means "rewrite
    everything", and cannot be combined with the partial forms.
    Why it matters: these prompts run to tens of KB and an org skill's prompt is
    shared by everyone in the org. Resending it makes you re-emit from memory a text
    you were not asked to rewrite — any drift is a silent edit — and turns a
    one-line change into a full rewrite, which is what it looks like to anything
    watching the call. A failing anchor is also the cheap detector that the text
    changed since you read it: the edit fails instead of clobbering someone else's
    change. The result carries `promptInjectionEdit` (edits applied, size before/
    after) so you can confirm the effect without re-reading the prompt.
- **Skill attachments (files a skill owns: logos, backgrounds, brand guides,
  templates)** — `mcp__afl__list_skill_assets` `{ skill_id }` (`skills:read`, metadata
  only: `name`, `ref` = `asset://<slug>/<name>`, type, size, `visibility`, and
  `publicUrl` when public); `get_skill` also returns them under `assets`.
  **`mcp__afl__upload_skill_asset`** `{ skill_id, file_name, file_key | url | content_base64,
  description?, visibility?, replace? }` (`skills:write`): exactly ONE of
  `file_key` (a file on your disk: see "Sending a local file" — the upload is deleted once
  copied) / `url` (https only, redirects refused) / `content_base64` (small content generated on
  the spot only); 5 MB per file, 50 per
  skill, types svg/png/jpg/jpeg/webp/gif/pdf/txt/md/csv/json/css/woff2/docx/xlsx/pptx/html/js
  (`.html`/`.js` — the template of a `document` squad step and its JS — are PRIVATE ONLY:
  `visibility: "public"` is refused with `SKILL_ASSET_PUBLIC_NOT_ALLOWED`, on upload and on update);
  the name is normalized (lowercase, no accents); SVG is sanitized (scripts, `on*`,
  external references removed — `sanitizedRemovals` says how much); a `.css` that
  loads anything external (`@import`, `url()` other than `asset://`/`data:`/`#id`) or
  contains `<` is REFUSED (`SKILL_ASSET_CSS_REJECTED`); `.woff2` is checked by its
  `wOF2` signature; an existing name fails
  unless `replace: true`. **`mcp__afl__update_skill_asset`** `{ skill_id, asset_id,
  description?, visibility? }` (`skills:write`) changes the description and/or the
  visibility WITHOUT re-sending the file (the screen's PATCH); `description: null`/`""`
  clears it. **`mcp__afl__delete_skill_asset`** `{ skill_id, asset_id,
  confirm: true }` (`skills:write`) — destructive, refused without `confirm`.
  - Who can: managing = whoever can EDIT the skill (owner of a personal skill; org
    owner/admin, or admin of the group the skill is scoped to — a plain org member
    gets `blocked`); platform skills only through the admin UI/API, never the hub.
  - `visibility: "public"` puts the file on the CDN at a stable, unauthenticated URL —
    only for brand material that is already public. Private (the default) is enough
    for agents to use the file. **Making a file public WIDENS access, so it never
    happens in one call** (AV-2986): `update_skill_asset` with `visibility: "public"`
    on a private file, and `upload_skill_asset` with `visibility: "public"`, return
    `pending_confirmation` with a `confirmationId` — the upload has ALREADY stored the
    file as PRIVATE, and only `confirm_action` (after the person's "yes" to the
    `summary`) publishes it. An org key without a person (`blocked`) and the
    configuration architect cannot publish; making a file private or editing the
    description goes through directly.
  - Agents with the skill ENABLED see a catalog line per attachment in the skill's
    prompt block and cite `asset://<slug>/<name>` directly in `renderizar_imagem`,
    `renderizar_pdf`, `criar_pagina_web` (`imagens[].url`) and `criar_documento`
    (`imagem_url`, `marca.logo_url`); text attachments are read in-turn with
    `obter_anexo_skill`. An agent WITHOUT the skill enabled is refused.
  - **Brand kit for pages** — put the tokens stylesheet (`.css`, or a `.txt` holding
    CSS) and the font (`.woff2`) on the skill, with an `@font-face` whose `src` is
    `url(asset://<slug>/<font>.woff2)`; then pass the stylesheets in `estilos` of
    `criar_pagina_web` / `editar_pagina_web`. The platform embeds them as one
    `<style data-afl-brand>` block (fonts always as `data:`, even when public — the
    in-app and share viewers only allow `font-src data:`), the page model writes
    `var(--…)` from them, and edits keep the block untouched (the model never sees
    it). A block the model writes itself is discarded.
  - **The same kit in `renderizar_pdf` / `renderizar_imagem`** — in the `html`, cite the
    stylesheet with `<link rel="stylesheet" href="asset://<slug>/<sheet>.css">` (it becomes a
    `<style>` with the font embedded) or the font directly in
    `@font-face { src: url(asset://<slug>/<font>.woff2) }`. Any other attachment in a
    `url()` (not a font or an image) is refused, and nothing is rendered.
- **Enable a skill on an agent (opt-in)** — `mcp__afl__list_agent_skills` `{ agent_id }`
  (`agents:read`) lists the skills enabled on an agent, each with an `agent_skill_id`
  (requires access to the agent: yours, or one of your organizations').
  **`mcp__afl__enable_agent_skill`** `{ agent_id, skill_id, config? }` (`agents:write`)
  turns a skill on for that agent; **`mcp__afl__disable_agent_skill`**
  `{ agent_id, agent_skill_id, remove? }` (`agents:write`) switches it OFF and keeps its config
  (AV-2947); only an explicit `remove: true` deletes the link and the config — use the
  `agent_skill_id` from `list_agent_skills`, not the `skill_id`.
  **`mcp__afl__update_agent_skill`** `{ agent_id, agent_skill_id, config }` (`agents:write`,
  AV-2979) changes the CONFIG of a skill already on the agent — the screen's "Configure" — without
  disabling or re-enabling it (`enable_agent_skill` on an already-enabled skill is a 409). `config`
  is MERGED over the current one: only the keys you send change, `null` deletes a key, and a
  `secret` field you omit (or send as `'***'`, the masked value reads return) keeps the stored
  secret — send a new value to replace it, `""` to clear it. The response carries the MASKED
  config; secrets never come back. Same authorization as the screen (owner of a personal agent /
  member of the agent's org) and same validation against the skill's `parameters_schema`.
  **Skill requirements:** a skill may declare `requires` (shown by `list_skills`/`get_skill`,
  e.g. `{ "plugin": "legal_research", "scope": "organization" }` on `native-pesquisa-juridica`).
  It only works on an **organization agent** whose org has that plugin **enabled**. Otherwise
  `enable_agent_skill` is refused — `SKILL_REQUIRES_ORGANIZATION_AGENT` (personal agent),
  `SKILL_REQUIRES_PLUGIN` (plugin not enabled) or `SKILL_REQUIREMENT_CHECK_UNAVAILABLE` (state
  could not be read; nothing was enabled — retry). Check with `list_organization_plugins` first;
  if the plugin is off, an org admin has to turn it on in Plugins (there is no tool for that).
- **Reading `usageCount` correctly** — `list_agent_skills` returns `usageMeasurement`
  alongside `usageCount`/`lastUsedAt`, and you must read them together:
  `"executions"` means the number is real, so **`0` means never executed**;
  `"not_instrumented"` means the skill only injects prompt text, so `usageCount` and
  `lastUsedAt` come back **`null`** — never `0`. A prompt skill is injected on every
  turn whether the model uses it or not, so counting injections would be a turn count
  wearing a usage costume: dead and live skills would score identically. `null` is the
  honest answer there; `0` would not be.
- **What a `native-*` platform skill actually adds:** the native tools — dozens of them; run
  `list_skills { visibility: "platform" }` for the current picture instead of trusting a number
  written here — are the agent's
  **default capability** — an agent with zero skills enabled already generates PDFs, writes
  Notion pages, searches Jira. What gates a tool is the **integration/data source connected
  to the agent** (and `allow_agent_write` for writes), not a skill. A `native-*` skill is
  **prompt guidance** about a tool the agent already has (when to use it, parameter shape,
  pitfalls). So enabling one grants **instruction, not capability** — enabling fifteen just
  inflates the prompt. To grant capability, connect the integration/source and allow writes.

### Share an agent with another person

Sharing a **personal** agent is consent between two people, so the hub keeps the person in
the loop. Two tools:

- **`mcp__afl__list_agent_shares`** `{ direction?: "sent"|"received"|"all", status?:
  "pending"|"accepted"|"rejected"|"disabled", page? }` (`agents:read`). `sent` = who you gave
  one of your agents to; `received` = invitations and agents other people shared with you.
  Each item: `shareId`, the agent (`id`, `name`), the other person (`id`, `name` — never the
  e-mail; a name that is only an e-mail comes masked), `status`, `isActive`, the **effective**
  `permissionLevel` and `permissionLevelDeclared` (`false` = a legacy row with no level, which
  counts as `conversar`). 50 per page.
- **`mcp__afl__manage_agent_share`** `{ action, agent_id?, email?, share_id?,
  permission_level?, message?, confirm? }` (`agents:write`). Actions:
  - `share` — `agent_id` (yours) + `email` of the person; optional `permission_level`
    (default `conversar`) and `message`. **Returns `pending_confirmation`** with a summary
    naming the agent, the person and the level — **nothing is shared until `confirm_action`**.
    Show the summary to the user and confirm only after their "yes". The person then gets an
    invitation and only uses the agent after accepting it.
  - `accept` (`share_id` of a RECEIVED invitation) — also **`pending_confirmation`**: you
    start using someone else's agent. `reject` executes immediately.
  - `activate` / `deactivate` (`share_id` of a received, already accepted share) — immediate.
  - `set_level` (`share_id` of a SENT share + `permission_level`) — **lowering (or keeping) is
    immediate; raising returns `pending_confirmation`**. Levels, weakest first: `conversar`
    (talk only, no tools) < `consultar` (read tools) < `solicitar` (asks; actions become
    confirmations for the owner) < `executar`.
  - `revoke` (`share_id` of a SENT share) — needs **`confirm: true`** in the same call (like
    the `delete_*` tools); without it nothing is touched. The other person loses the agent and
    only gets it back with a new invitation.

  Who may do what is decided server-side by the same rules as the AFL screen: only the
  agent's **owner** shares, changes the level and revokes; only the **recipient** accepts,
  rejects, activates and deactivates. Someone else's agent or invitation comes back
  `blocked` ("não encontrado entre os seus") and nothing changes. Confirming needs
  `tools:write` (the `confirm_action` scope); a confirmation only works for the user who
  created it. An **organization key** (no person behind it) cannot use `manage_agent_share`,
  and the configuration architect never shares (out of its perimeter). Find the agent id
  with `list_agents` and the share id with `list_agent_shares`.

### The user's files — list, share, revoke, delete

The files the agents generated for the user (images, documents, HTML pages, reports) and
the ones they uploaded — the AFL "Arquivos" screen. Three tools with the **same names and
the same executor as the Alter**; **no `agentId`** (a file belongs to the person, not to an
agent):

- **`mcp__afl__meus_arquivos`** `{ origem?: "meus"|"compartilhados_comigo", tipo?, busca?,
  periodo?, limite?, organization_id? }` (`tools:read`). Newest first, each with `id`, type,
  title, date, `url` and `file_key`. `origem: "compartilhados_comigo"` lists files OTHER
  people shared with the user — those come **without `file_key`** and with the share link
  (`share.…/d/<id>`), which re-checks access on every open. A failed lookup comes back as an
  **error, never as an empty list** — do not report "nobody shared anything" from an error.
  Unlike `listar_paginas_web`, this sees every type, not only HTML pages.
- **`mcp__afl__compartilhar_arquivo`** `{ op, arquivo_id? | file_key?, emails?, grupos_ids?,
  usuarios_ids?, publico?, prazo?, sem_prazo?, avisar?, mensagem? }` (`tools:write`):
  - `ver` — who has access, whether it is public, deadline and link (third-party e-mails
    come masked).
  - `compartilhar` — **adds** people (`emails`; they need an AFL account — the answer lists
    the ones that do not), groups of the file's organization (`grupos_ids`, organization files
    only) or `publico: true` (anyone with the link, no login). Adding someone new, making it
    public or extending/removing the deadline **returns `pending_confirmation`** — nothing is
    shared until `confirm_action`; show the summary and confirm only after the user's "yes".
    Re-adding someone who already has access or shortening the deadline applies at once.
  - `remover` (take people/groups off) and `revogar` (back to private, everyone off) — immediate.
- **`mcp__afl__excluir_arquivo`** `{ arquivo_id? | file_key? }` (`tools:write`) — **always
  `pending_confirmation`**, and the summary says who the file is shared with today. After
  `confirm_action` the share link stops opening for everyone; download links sent earlier are
  not reached (the summary says so).

Only the file's **owner** shares, revokes or deletes — same rules as the screen (people must be
active members in an organization file, groups must belong to that organization). Someone
else's file comes back as "not found" and nothing changes. An **organization key** (no person
behind it) cannot use any of the three, and the configuration architect never touches files
(out of its perimeter).

### The user's platform inbox (/inbox)

The AFL inbox — reports, alerts, insights, tasks, invitations and notices that agents,
automations and squads left for the user. **Not** e-mail (Gmail/Outlook have their own
tools). One tool with the **same name and executor as the Alter**, **no `agentId`**:

- **`mcp__afl__gerenciar_inbox`** `{ op, pasta?, busca?, pagina?, mensagem_id? }`:
  - `listar` (`tools:read`) — the screen's folders: `entrada` (default: unread and not
    archived), `todas` (not archived), `arquivadas`, or a type (`report`, `alert`, `insight`,
    `task`, `whatsapp`, `invitation`, `system`); `busca` over title/content; 25 per page
    (`pagina`, and `tem_mais` says there is more). Each item has its numeric `id`.
  - `ler` (`tools:read`) — the full content of one message. It **marks it as read**, as
    opening it on the screen does.
  - `marcar_lida`, `arquivar`, `desarquivar` (`tools:write`) — immediate; they set the state
    (repeating is safe). Archiving also marks as read, as on the screen.
  - `excluir` (`tools:write`) — **permanent**: always `pending_confirmation`; nothing is
    deleted until `confirm_action` — confirm only after the user's "yes".

Only the token user's own messages (someone else's id = "not found"). An unavailable inbox
comes back as an **error, never as an empty inbox**. Accepting an invitation that arrived in
the inbox is **not** done here (it changes access) — use the tool of that subject or the
screen. Organization keys (no person) and the configuration architect are refused.

### Agent embed widget (/agent-embed)

The widget that puts one of the user's **personal** agents on an external website. Same name
and executor as the Alter, **no `agentId`**. **The embed token and the paste-in code never come
back through the hub** — viewing the code and regenerating the token are screen-only
(/agent-embed), by the owner's decision; point the user there.

- **`mcp__afl__gerenciar_widget`** `{ op, widget_id?, agente_id?, dominios_permitidos?,
  adicionar_dominios?, remover_dominios?, liberar_qualquer_site?, ativo?, titulo?, subtitulo?,
  cor?, posicao?, mensagem_boas_vindas?, texto_do_campo?, mostrar_avatar? }`:
  - `listar` / `ver` (`tools:read`) — allowed domains (`qualquer_site: true` = empty list =
    ANY site), on/off, appearance, usage.
  - `criar` (`tools:write`) — `agente_id` + initial domains (host only, e.g. `shop.com`) and
    appearance. **Always `pending_confirmation`** (it arms a public token).
  - `atualizar` (`tools:write`) — what **widens** who reaches the agent returns
    `pending_confirmation`: adding a domain, `liberar_qualquer_site`, turning it back on
    (`ativo: true`). Narrowing (removing a domain — never down to an empty list —, `ativo:
    false`) and appearance/messages apply at once. In an edit, use `adicionar_dominios` /
    `remover_dominios`, never a whole `dominios_permitidos` list.
  - `excluir` (`tools:write`) — `pending_confirmation`.

Only the agent's owner (same rule as the screen). Voice, file upload, mandatory visitor name
and session/message limits stay screen-only. Organization keys and the configuration
architect are refused.

### Estúdio Social (organization plugin) — spaces, accounts, rules, comments

The Estúdio Social plugin of an organization publishes posts to Instagram/Facebook/Basecamp
accounts under **spaces** (each owned by an organization group). All tools take
`organization_id` (omitted = the token's org; an org-bound key never reaches another org).
**Who may do what is decided by the workflow with the screen's own judge** — by the person's
role in the space: `gestor` (everything, incl. people and signing), `editor` (posts and rules,
not people), `aprovador` (approves), `atendente` (answers comments), `leitor` (reads). The org
admin and the admin of the owner group are implicit `gestor`. A refusal comes back as
`{ "error": { "code", "status" } }` (`blocked` on 403/404) — act on the **code**, e.g.
`SOCIAL_ENGINE_NOT_READY` (501) from `test_social_rule` until the engine ships.

- Read (`agents:read`): **`mcp__afl__list_social_spaces`** `{ candidate_groups? }` (plugin on,
  pause, org limits, your spaces and roles; groups that can own a new space) ·
  **`get_social_space`** `{ space_id, candidates? }` (space, your roles, counts, members,
  accounts, squads, comment rules; `candidates` adds linkable accounts/squads) ·
  **`list_social_rules`** `{ space_id, rule_id? }` · **`get_social_calendar`** `{ space_id,
  from, to, status? }` · **`list_social_comments`** `{ space_id, status? }` ·
  **`get_social_audit`** `{ space_id }`.
- Configure (`agents:write`, needs a person — org keys without a person are refused):
  `create_social_space` `{ name, owner_group_id, limits? }` · `update_social_space`
  (name/limits/`paused`) · `set_social_space_members` (**replaces** the whole list:
  `subject_type` user|group|organization + `role`) · `link_social_account` `{ operacao:
  link|update }` (`data_source_uuid`; Basecamp needs `target {projectId, tool}`) ·
  `link_social_squad` `{ operacao: link|unlink, squad_id, mode? }` · `create_social_rule` /
  `update_social_rule` (`operacao` update|pause|resume; changing trigger/source/producer/
  destinations/limits/approval drops the signature) · `update_social_comment_rules`
  (replaces the per-kind modes; `risk` never answers without a person) ·
  `update_social_limits` `{ operacao: set|pause|resume }` (org admin only).
- Destructive — **`confirm: true` in the same call, only after the person said yes** (without
  it nothing is sent): `delete_social_rule`, `unlink_social_account`, `delete_social_space`,
  and `link_social_squad` with `operacao: unlink`.
- Test: `test_social_rule` `{ space_id, rule_id }` — one run producing a **draft**, never
  publishes.

**Screen-only for now** (no hub tool): signing a rule (`approval_mode: auto` stays
`awaiting_signature` until a `gestor` signs on the screen), approving, publishing/scheduling,
and answering/hiding/assigning comments. Point the user to
`/organizations/:orgId/plugins/estudio-social`. The configuration architect uses the
configuration/test tools as an **on-demand package** (`estudio_social`): loaded only when the
request needs it and the plugin is on (see `afl-architect`).

### Manage data sources

Data sources (Jira/Notion/Google/DB/API…) are a **separate** subsystem from skills —
they live in `user_data_sources` and link to agents via `agent_data_connections`.
**Prerequisite:** for a business integration (Jira, HubSpot, Microsoft, Notion) the
integration must already be **connected via OAuth** (in the AFL UI) — but its
`integration_uuid` no longer has to be copied from a screen: **`mcp__afl__list_integrations`**
returns it, and the `integrationUuid` it gives you is *literally* the value
`create_data_source` expects in `integration_uuid`. Find existing sources/ids with
`list_data_sources`; find integration uuids with `list_integrations`; find the accepted
`source_type`s with `list_source_types`.

- **`mcp__afl__list_integrations`** (`datasources:read`)
  `{ scope?, organization_id?, integration_type?, include_disconnected?, page?, limit? }`
  lists the connected integrations (personal and/or the org's) with the identity of the
  account behind each: `connected`, `connectionStatus`, `grantedScopes` (which is what
  separates "expired token" from "that account never authorized this service") and
  `needsReconnect`. Org scope needs membership (member is enough) and applies the screen's
  **group filter** (AV-2954): a connection restricted to groups you are not in is not listed;
  if the filter cannot be checked, the org scope is refused/omitted (`partial`), never listed
  unfiltered. The personal scope
  includes the **OAuth** integrations (Microsoft 365, Google, Jira, Notion — type
  `microsoft_365`, `google_services`, …), whose uuid is the `integration_uuid` of
  `create_data_source`; before AV-2280 it only showed credential-based ones, and a connected
  Microsoft account came back as "no integration". A **sign-in** token that granted only
  identity scopes (`openid`, `email`, `profile`, `User.Read`…) is **not** listed: a source
  created on it would read nothing.
  **Why the tool exists:** `list_data_sources` only ever exposes the uuid of an integration
  some source is **already** using, so an integration that was connected and never used was
  undiscoverable through the hub — the chain from "connect in the UI" to "create the source"
  broke exactly there. **Only connected ones by default** (`include_disconnected: true`
  brings the rest, as `connected: false`), because the integration row **survives the
  removal of the account**: without the filter, a removed account still reads as connected.
  If a scope can't be consulted, the answer is `partial: true` + `unavailable: [{ scope,
  reason }]` and that scope is **omitted** — absence means "could not verify", never "there
  is no integration".
  **Near-homonyms are flagged.** When two integrations of the **same type** have names
  differing only by case, accent, whitespace or punctuation — or not at all — the answer
  gains `ambiguousNames: [{ type, normalizedName, identicalNames, integrations: [...] }]`
  and a warning in `hint`. A real org has `Z2PAY` (connected) sitting next to `Z2Pay`
  (`connectionStatus: "error"`): customer data, not a bug — but whoever picks **by name**,
  and an LLM picks by name, is guessing. **Always pick by `integrationUuid`.** With no
  collision the field is absent and the response is unchanged.
  **`name` is the name the person gave the connection** (MCP server, custom API) or the
  account's own name (AV-3261: personal MCP connections used to all come back as
  `"sistemas_mcp"`). A connection with **no stored name** comes back as type + the start of
  its uuid (`"sistemas_mcp (1a2b3c4d)"`) with **`nameIsFallback: true`** — that is not a name
  anyone gave it; don't present it as one.
- **`mcp__afl__delete_integration`** `{ integration_uuid, organization_id? }`
  (`datasources:write`, AV-2954) — the screen's "Excluir" for an **organization**
  connection (uuid from `list_integrations` with `scope: "organization"`). It only
  **disconnects**: the credential goes, the row stays, and the org sources that depend on
  it **stop** ("Parada") and come back by themselves when the **same** credential is
  reconnected — nothing is deleted. The call **never disconnects**: it returns
  `pending_confirmation` with a `confirmationId` and a `summary` naming the sources and
  agents that stop; show the summary to the person and only then `confirm_action`
  (`tools:write`). Owner/admin with **active** membership only (checked again on confirm);
  an org key without a person and an architect session are refused. **Personal** (AV-3065):
  with no `organization_id` (and a token not bound to an org) it disconnects one of YOUR
  integrations (uuid from `list_integrations` with `scope: "personal"`) — the same card:
  the summary names YOUR sources that stop and the agents linked to them, nothing happens
  until `confirm_action`, and reconnecting the same credential brings everything back.
  Only your own integration (another person's is not found → `blocked`); a key without a
  person and an architect session are refused here too. Databricks (personal or org) is
  disconnected in the UI. Through the conversation, the same
  operation (plus switching the credential mode `login_pessoa` ⇄ `conta_servico` and
  revoking **your own** per-person login) is `gerenciar_integracoes` on the Alter.
- **`mcp__afl__update_integration_groups`** (`datasources:write`, AV-3050)
  `{ integration_id, organization_id?, group_ids }` — **which groups of the org reach an
  ORG integration** (the "Acesso por grupo" selector on the integration page). `group_ids`
  is the **final** list (REPLACE); `[]` = the whole organization. Same rule as the screen,
  decided by the b2b: active org admin/owner sets any scope; a **group admin** only the
  groups they administer, never org-wide, and only on an integration whose current groups
  are all theirs. Every group must belong to the org (else refused) and the integration must
  be the org's (else 404). **Widening** (adding a group, or `[]` on a restricted
  integration) returns `pending_confirmation` + `confirmationId` and writes nothing until
  `confirm_action`; **restricting** writes immediately and echoes `groupScope`
  (`{ resourceId, groupIds, orgWide }`). An architect session or a key without a person
  can only restrict. A read failure while evaluating is refused (503) — never "allowed".
  Not in the architect's perimeter (who reaches a credential is a person's call).
- `mcp__afl__list_data_sources` (`datasources:read`) → `{ personal, organization }`.
  `scope: "all"` (the default) no longer blows up in a runtime error, and
  `scope:"all"` + `fields:"full"` is a valid combination.
  `mcp__afl__get_data_source` `{ data_source_id, organization_id? }` (`datasources:read`)
  reads one — looks in the personal scope first, then in the organization (membership
  required); the result carries `scope: "personal" | "organization"`.
- **An empty list means empty; a missing block means "not checked".** When a backing
  service is down, these reads no longer answer "there is nothing". `scope:"organization"`
  with the dependency down is an **error**; `scope:"all"` returns what it could plus
  `partial: true` and `unavailable: [{ scope, service, reason }]`, and **omits** the
  `organization` block and its counters rather than claiming `total: 0`. `list_agents`
  marks the same situation with `dataSourcesUnavailable: true` per agent (plus `partial`
  in the envelope), and `get_data_source` says it **could not verify** instead of
  "data source not found". This distinction exists because the old behaviour cost real
  work: during a 4-minute outage the hub reported healthy sources as absent, and the
  correct-looking conclusion — "the agent lost access, recreate the sources" — produces
  duplicate configuration. **Never recreate a source off a degraded read.**
- **Both reads now carry `integrationAccount`** — the identity of the account behind
  the source's `integrationUuid`:
  `{ email, label, type, connected, owner: "personal"|"organization", grantedScopes? }`
  (keys with no value are **omitted**, as everywhere else in the hub's listings; the
  whole object is absent when the source has no `integrationUuid` — or when the lookup
  itself failed, which is fail-soft — so absence never proves the account isn't there).
  Two things it answers:
  **who reads whose mailbox** — in an org with two Google accounts connected, nothing
  said which one a source used — and **"expired token" vs "that account never
  authorized this service"**: the first is `connected: false`, the second is
  `connected: true` with the scope missing from `grantedScopes`, and both surface as
  the same read error. **Note it well: a source's NAME is free text and is not
  evidence of which account it uses** — until now it was the only clue, and a source
  called "Agenda do Financeiro" could perfectly well be reading someone else's.
- **`mcp__afl__create_data_source`** (`datasources:write`):
  `{ source_type, name, organization_id?, integration_uuid?, description?, config? }`.
  With `organization_id` (or an org-scoped token) the source belongs to the
  **organization** — caller must be org **admin/owner**, and it is created org-wide (no
  group scoping; use the org UI when the source must be scoped to a group). Without an
  org it is **personal**. **`source_type` is a closed, canonical list** — the tool's own
  description now spells it out instead of trailing off in "…", so there is nothing left to
  discover by trial: `google_sheet`, `google_forms`, `google_doc`, `google_drive_file`,
  `google_drive_folder`, `google_services_data`, `google_sheet_public`, `google_doc_public`,
  `notion_page`, `notion_database`, `slack_channel`, `slack_data`, `databricks_table`,
  `databricks_genie`, `github_repo`, `api_endpoint`, `webhook`, `database_table`,
  `web_scraping`, `mcp_server`, `hubspot_data`, `linkedin_data`, `microsoft_365_data`,
  `whatsapp_data`, `jira_data`, `education_platform`, `meta_ads_data`, `basecamp_data`.
  Aliases (`jira`,
  `notion`, `databricks`, `postgres`, `sqlserver`, `sheets`, `mcp`, …) are normalized, and an
  unrecognized type is **refused listing the valid ones** rather than silently accepted.
  **`mcp__afl__list_source_types`** (`datasources:read`, no args, writes nothing) returns
  that catalog machine-readable: per type the group, whether it `requiresIntegrationUuid`,
  the `requiredConfig` without which creation is refused, and the type's `note`, plus the
  full alias map. It is the deterministic answer to "does AFL support provider X as a
  source?" — before it, the only way to find out was to attempt a write and read the error.
  Provider specifics go in `config` (e.g. Jira →
  `{ jiraProjectKeys, jiraJqlFilter }`; Notion → `{ notionDatabaseId }`; API →
  `{ apiEndpoint, apiMethod }`; Meta Ads → `{ adAccountIds, level, defaultDatePreset }`).
  A source is created **read-only** unless you pass
  `allow_agent_write: true` — plan for that: a fresh source + connect is not enough for
  the agent to write anywhere.
  - **`database_table` only POINTS at an existing database connection (AV-2983):**
    `config.connectionId` (the connection's id — see `list_integrations`, `type: "database"`)
    + `config.databaseTable` (`schema.table`) or `config.dbQuery` (read-only, `SELECT`). The
    connection must be in the call's scope: your personal one, or — with `organization_id`,
    org admin/owner — one of THAT org's (a personal connection does not serve an org source).
    Missing `connectionId` → refused with `DATABASE_CONNECTION_REQUIRED` listing the scope's
    connections (no secrets). Refused, nothing created: another person's/org's connection
    (`DATABASE_CONNECTION_NOT_IN_SCOPE`), a deleted one (`DATABASE_CONNECTION_DISCONNECTED`),
    a query that writes (`DATABASE_QUERY_NOT_READ_ONLY`), a table name that is not an
    identifier (`DATABASE_TABLE_INVALID`), and any credential in `config` — password,
    token, connection string or a URL with `user:password@` (`SEGREDO_NA_CONVERSA`). A new
    connection or a new password goes through `request_credential_connection` `type: "database"`.
    If the connections can't be checked the call fails closed (`DATABASE_CONNECTIONS_UNAVAILABLE`).
  - **`microsoft_365_data` says WHICH service it reads, in `config.serviceType`:**
    `outlook_mail`, `outlook_calendar`, `onedrive`, `sharepoint`, `excel` or `teams`
    (e.g. the user's Outlook calendar → `{ "serviceType": "outlook_calendar" }`).
    Aliases ("agenda", "calendar", "email") are translated to the canonical pair the
    runtime reads (`serviceType: "outlook"` + `outlookType`); a source **without** a
    service, or with one nobody can translate, is **refused** — before AV-2280 it was
    created, connected and never read anything, because tool selection, the executor
    gate and the indexer did not understand the name the model chose. A `source_type`
    that already names the service (`onedrive`, `outlook_calendar`) fills in a missing
    `serviceType` and completes a bare `"outlook"`: `outlook_calendar` +
    `{ "serviceType": "outlook" }` is the calendar, not the mailbox.
    **SharePoint and Teams channels need the SCOPE** (AV-2897), or the source is **refused**:
    SharePoint → `config.selectedItems: [{ id: <driveId>, type: "folder", extra: { siteId:
    <Graph site id>, subType: "drives" } }]` — the site URL is **not** the site id; Teams
    channels → `[{ id: <channelId>, type: "channel", extra: { teamId } }]` (one channel per
    source). Get them from `list_microsoft_locations`; before, such a source was created
    "Active" and the agent read nothing.
    `teams_meetings` (AV-2757) is the person's **Teams meetings and their transcripts**
    (canonical pair `serviceType: "teams"` + `teamsType: "meetings"`; plain `teams` stays
    channels): no selection — it covers past and future meetings and is read **live**
    (sync/reindex answer "lida ao vivo"). It exists **only as a personal source**: on an
    organization it is refused with `TEAMS_MEETINGS_PERSONAL_ONLY`. The agent reads it with
    `microsoft_teams_meetings_read` (AV-2889): `get_transcript` finds AND reads in one call —
    by `title` (accent/case/word order don't matter), `participant` and the period, or by the
    short `meeting_ref` (`20261020-a3f9c2`) a list returned; one match comes back read (with
    duration, speakers, invitees and real attendance), several come back as options to **ask**
    the person, none says the window read and whether the calendar was cut. Sessions of ONE
    recurring series are not "different meetings": the latest session with a transcript comes
    back read, with the other sessions listed (each with its `meeting_ref`). A long transcript
    comes in parts: the cut notice gives the `from_time` to call again with the same
    `meeting_ref`. The long event id
    never reaches the model (a mistyped `meeting_ref` reads nothing, never the neighbour).
    `list_meetings` browses (same filters plus Outlook `category`; it says when more meetings
    exist than it shows). An account connected before needs "Liberar reuniões" (incremental
    Microsoft consent) and, separately, "Liberar presença" for attendance (usually the tenant
    admin approves; without it the minutes come from the transcript alone): both on the account
    card in Integrações → Microsoft 365 (`/integracoes/microsoft-365`, Contas tab) — the path for
    a source created through the hub. Calls without a calendar event ("Reunir agora", 1:1,
    group) are not readable with the person's login (Microsoft offers that list only to
    tenant-wide apps): the agent says so, never that the call does not exist.
  - **`meta_ads_data` requires `integration_uuid` AND a non-empty `adAccountIds`.**
    One Meta login sees N Business Managers × N ad accounts, so a source that does not
    declare which accounts it covers would read every account the person can see. An
    empty list is **refused** rather than treated as "all" — there is no implicit
    wildcard. Metrics are read **live**; only the structure (accounts, campaigns, ad
    sets) is synced to the knowledge base, so ask `search_knowledge_base` for the real
    campaign names first and only then query the numbers. Spend carries its own
    `account_currency` per account: **never sum accounts of different currencies** —
    report per account instead. The source is read-only; there is no write op.
  - **Google Analytics (GA4) is a Google source with service `analytics` and a mandatory
    `config.propertyIds`** (AV-2689). Create it as `google_services_data` with
    `{ "googleSourceType": "analytics", "propertyIds": ["123456789"] }` plus the Google
    `integration_uuid` (the aliases `google_analytics`/`ga4` already declare the service).
    `propertyIds` is the SCOPE: without it every agent wired to the source would read every
    property the Google login sees, so a missing/empty list — or an item that is not a
    property id — is **refused** (nothing is created; on update, nothing changes). Ids are
    numeric (`"properties/123"` is accepted and normalized); find them in GA → Admin →
    Property settings. `update_data_source` with `config.propertyIds` REPLACES the list.
    The flow: create the source → `connect_agent_data_source` → `google_analytics_read`
    with that `agentId`: `list_properties` (only the source's properties come back),
    then `get_metadata` for the exact dimension/metric API names, and only then
    `run_report` (or `run_realtime_report`, last 30 min). A property outside the source is
    refused before Google is called. The source uses the Google integration already
    connected to it (the integration's connection includes `analytics.readonly`); if that
    integration was connected before GA4 existed, the read says to reconnect the GOOGLE
    INTEGRATION (Integrations → Google Workspace) — not a new source, and no separate
    authorization on the source. Read-only: no write op.
  - **`mcp_server` requires `integration_uuid`, and the answer tells you whether the link
    took.** The runtime resolves the MCP server by a dedicated column, so a source created
    without the integration would list, hold a full tool catalog and connect to an agent
    while executing **nothing**. Creating one without `integration_uuid` is now **refused**
    (nothing is created), and a successful create carries `mcpConnectionLinked: true`.
    If it ever comes back `false`, the answer says so with a `warning`: do **not** wire that
    source to an agent — repair it with `update_data_source { data_source_id,
    integration_uuid }`, or build it in the UI.
  - **Databricks: the two types behave in OPPOSITE ways.** `databricks_table` is a real
    source — connect it to an agent and it gains SQL reading (`datasource_databricks`, one
    single `SELECT` per query). Its scope is **mandatory** and lives in `config`:
    `{ databricksCatalogs, databricksSchemas, databricksTables (qualified
    catalog.schema.table), databricksWarehouseId? }`. A short table name (`table` or
    `schema.table`) only resolves inside the catalogs/schemas that same source declares —
    without them, reading it is refused with `tabela_sem_qualificacao`; write the full
    `catalog.schema.table`. A source with **no** readable scope is **refused at creation**
    (`DATABRICKS_RECORTE_FICARIA_VAZIO`) — declaring nothing would hand the agent the whole
    workspace under the service principal's credential.
    **Writing the scope (create or update):** one spelling per dimension — when you write the
    long key (`databricksTables`…), the platform removes the old one (`tables`, `catalog`…)
    from the source. To add a table from ANOTHER catalog/schema, also send
    `databricksCatalogs`/`databricksSchemas` including it. Refusals are 422 with a `code`
    (nothing written): `DATABRICKS_RECORTE_AMBIGUO` (two spellings that disagree in the same
    request), `DATABRICKS_RECORTE_SERIA_AMPLIADO` (nulling or emptying a dimension that
    restricted — send the new list instead), `DATABRICKS_RECORTE_FICARIA_VAZIO` (no readable
    scope left), `DATABRICKS_RECORTE_TABELA_FORA_DO_FILTRO` (a table outside the declared
    catalogs/schemas), `DATABRICKS_CONFIG_NAO_E_OBJETO` (legacy text config). Writing has no path
    at all: `INSERT`/`UPDATE`/DDL are refused even with `allow_agent_write: true`.
  - **`databricks_genie` is the data source that lets an agent ask Genie.** The space goes
    in `config`: `{ genieSpaceId, genieSpaceTitle? }`. Connected to the agent, the source
    gives it `datasource_databricks_genie`. The chain that works:
    `list_integrations { integration_type: "databricks" }` (get the workspace) →
    **`mcp__afl__list_genie_spaces`** `{ organization_id?, integration_uuid? }`
    (`datasources:read`) → `create_data_source` with the space `id` (32 hex chars, **not** an
    `integration_uuid`) in `config.genieSpaceId` → `connect_agent_data_source` on the carrier
    agent. The `native-databricks-genie-*` skills do **not** replace the source: with a skill
    and no linked Genie source, the question is refused with `genie_sem_fonte`.
  - **`list_genie_spaces` separates four facts that used to arrive as the same silence.**
    An **empty list** means Databricks answered and there are no spaces the service
    principal can see (the integration exists and is valid — a workspace permission
    matter). **404 without `integration_uuid`** means there is no Databricks integration in
    this scope at all — a different statement from "no spaces"; **404 with
    `integration_uuid`** means the integration **exists** in that scope (the uuid was
    already resolved) but is **not ACTIVE** — reactivate it; that is neither "no spaces"
    nor "no integration". **400** means the stored credential expired: **reconnect the
    workspace, do not recreate the integration**, it is there. **5xx / no status** means
    nothing was verified — neither the integration nor the spaces — so it justifies a retry
    and never a conclusion. (403 comes back as `blocked`: you are not an active member of
    that org.)
  - **`integration_uuid` decides the SCOPE — it is not just a tie-break.** Passing it
    defines **where** the tool looks: a **personal** integration uuid is answered in the
    **personal** scope even when the token is scoped to an organization, and the answer
    carries a `scopeNote` naming **both** scopes. This closes a real defect: the uuid came
    straight out of `list_integrations` (`personal: [{ integrationUuid: "56a70b96-…" }]`),
    was ignored, and the tool replied *"there is no Databricks integration configured in
    organization …"* — a confident answer about a different target, from which one
    concludes Databricks does not exist. A uuid **this token cannot read** (someone else's,
    or another org's) is **denied** as `blocked`, with the **same** message as a
    non-existent uuid — telling them apart would confirm that someone else's resource
    exists. That denial never says "there is no integration". An organization uuid requires
    **active membership**, and a failure to *evaluate* that authorization denies as a
    precaution — it never means "does not exist".
  - **Google sources need the integration AND the service** (rule 10).
    `integration_uuid` is **required on every non-public Google type** (`google_sheet`,
    `google_doc`, `google_drive_file`, `google_drive_folder`, `google_services_data`,
    `google_forms`) — take it from `list_integrations`; its absence is a refusal, and
    nothing is created. On top of that, on the three ambiguous types
    (`google_drive_file`, `google_drive_folder`, `google_services_data`),
    `config.googleSourceType` is **required** — `gmail | drive | calendar | meet |
    sheets | docs | slides | forms` — and its absence is a refusal too, not a warning.
    Minimal example:
    ```
    create_data_source({ source_type: "google_drive_file", name: "Agenda comercial",
                         integration_uuid: "...", config: { googleSourceType: "calendar" } })
    ```
    The value lives in two places (the `google_workspace_subtype` column, which the
    runtime reads first, and `config.googleSourceType`); the hub now **derives one
    from the other and writes both**, so sending either is enough. Types that already
    name the service (`google_sheet`, `google_doc`, `google_forms`) need no
    `googleSourceType` — but they still need `integration_uuid`.
  - **A Gmail source indexes only the LAST 90 DAYS by default.** Scope it in `config`:
    `gmailLabels` (label ids — `INBOX`, `SENT`, `Label_7`…; several labels are an OR)
    and `gmailIndexDays` (days; `0` = the whole mailbox, opt-in — volume and cost grow
    with it). Example: `config: { googleSourceType: "gmail", gmailLabels: ["Label_7"],
    gmailIndexDays: 180 }`. Changing either (create or update) re-crawls the source
    under the new scope; documents already indexed outside it are not removed.
  - **An Outlook Mail source also indexes only the LAST 90 DAYS by default**
    (`microsoft_365_data`, `config: { serviceType: "outlook", outlookType: "mail" }`).
    Scope it in `config`: `selectedItems` (folders — `[{ id, name, type: "folder_mail" }]`;
    empty = every folder) and `outlookIndexDays` (days; `0` = the whole mailbox, opt-in).
    Same rule: changing the scope re-crawls; nothing indexed outside it is removed.
- **`mcp__afl__update_data_source`** (`datasources:write`):
  `{ data_source_id, organization_id?, allow_agent_write?, write_permission_note?, name?,
  description?, config?, integration_uuid?, sync_frequency?, is_active?, group_ids? }` — edits a source
  and, above all, **toggles whether the agent may WRITE to it** (`allow_agent_write`, the
  "Permitir escrita" switch in the AFL UI). Without it the provider's write tools (create a
  Jira issue, send mail, edit a sheet/page) are **not exposed to the agent**, even with the
  source connected — so a fresh source + connect is not enough for writes. Same scope
  resolution as `get_data_source` (personal first, then the org — org needs admin/owner);
  only the fields you send change, and `config` is **merged**. Takes effect immediately (the
  connected agents' toolset cache is invalidated).
  - **WhatsApp source (`whatsapp_data`) — the service keys of the screen (AV-3009).** On a
    WhatsApp source, `config` accepts ONLY the keys the source screen writes, with its enum and
    limits: `selectedChats` (`[{ jid, name? }]`; `[]` = the WHOLE number; JIDs come from the
    number's address book), `inboundResponseEnabled` (answer alone), `allowUnknownContactsResponse`,
    `graceWindowMinutes` (0–30; 0 = right away), `conversationClosingBehavior` /
    `groupClosingBehavior` (`close_on_affirmation` | `always_continue` |
    `never_respond_affirmations`), `conversationClosingMessage` / `groupClosingMessage` (text up
    to 4096; `""` = send nothing), `groupResponseEnabled`, `groupContactInitiatedMode` /
    `groupAgentInitiatedMode` (`respond_all` | `respond_mention_only` | `no_response`),
    `groupOnlyReplyToAgentInitiated`, `groupReplyWindowMinutes` (5–480),
    `groupOwnMessagesTrigger` (AV-3214: the number OWNER's own messages in the source's groups
    trigger the agent — all groups of the source; the "tool group" of someone who paired their own
    phone; switched off when another phone pairs the number; the agent never answers its own
    replies; turning it on widens → `pending_confirmation`). An unknown key or an
    invalid value is **refused and nothing is written** (`configUuid` — the number — does not
    change here; `autopilotEnabled`/`autopilotMode` decide nothing). **Widening** what the agent
    answers ALONE to third parties (turning answering on, unknown contacts, groups, a more open
    mode, a shorter grace window, a longer group window, a new chat in the scope or the whole
    number) returns `pending_confirmation` — confirm with `confirm_action` after showing the
    summary; **restricting** writes directly. A key the source does not have yet inherits the
    number's value, so there only the most restrictive value skips the confirmation. The
    confirmation is the Alter's (`gerenciar_fontes_dados`), so the accept re-checks ownership
    (personal) or org admin/owner (org source).
  - **`group_ids` — "Acesso por grupo" of an ORG source (AV-3050).** Same contract as
    `update_integration_groups` above: final list (REPLACE), `[]` = the whole org, the
    screen's rule (decided by the b2b, so a group admin can do it alone — with `group_ids`
    only, the call does not require org admin), groups of the org only. **Widening** returns
    `pending_confirmation` and must go **alone** (with other fields it is refused and
    nothing is written); **restricting** writes and the answer carries `groupScope`. On a
    personal source it is refused. The architect may only restrict.
  - **A service that only READS cannot be made writable** (AV-2929). `allow_agent_write:
    true` on a Teams **meetings**, GA4, Google Meet or Databricks source is **refused and
    nothing is written**: those services have no write path, and the old
    `"allowAgentWrite": true` answer made callers believe the agent could write. Changing a
    meeting or event (category, time, attendees) is a write on the **calendar** source
    (Outlook or Google) — enable it there. Every other source type (Slack, MCP, custom API,
    Jira, Sheets…) accepts the flag as before. The check runs on the source as it will be
    AFTER the update: switching a meetings source to the calendar and enabling writes in
    the same call works, and an update that turns a writable source into a read-only
    service also turns `allowAgentWrite` off — it shows in `updated`, and the answer's
    `writeDisabled` says why. Any update on a read-only service whose `allowAgentWrite`
    was still `true` (legacy) does the same; tell the user, do not hide it.
  - **Same Google rule here, and this is the fix for a source already broken.**
    Sending `config: { googleSourceType: "calendar" }` now updates the **column the
    runtime reads** as well, not just the config — before, the config changed, the
    column stayed empty and the source stayed broken, so the obvious repair did not
    repair. The field is **not** required on update (the value may already be stored);
    an unrecognized value is **refused, naming the accepted ones, and nothing is written**
    (AV-2504 — before, the update let it through to the column); an alias (`agenda`,
    `planilha`…) becomes the canonical value.
  - **Changing a Google source's FILE** (AV-2504): send the new id in `config.fileId`
    (or `googleFileId`/`spreadsheetId`/`documentId`/`formId`/`folderId`). AFL **checks it
    on Google Drive with the source's connected account** — an id that account cannot see
    is **refused (422)** naming the file and the account, and nothing changes (an account
    connected with restricted `drive.file` access only sees files picked in the AFL file
    picker: change it in the UI then). **The file must fit the type the source will have
    AFTER the save**: a spreadsheet for `google_sheet`, a document for `google_doc`, a form
    for `google_forms`, a folder for `google_drive_folder` — and on `google_sheet`/`google_doc`
    the service (`config.googleSourceType`, sent or stored) decides: `sheets`, `docs` or
    `slides`. **To turn a spreadsheet source into a document (or presentation) source, send
    the new id AND `config.googleSourceType: "docs"` (or `"slides"`) in the same update** — a
    source the UI already switched to `docs` keeps it (the hub no longer rewrites it back to
    `sheets`). A mismatch with the resulting type (say, a folder id on a spreadsheet source,
    or a spreadsheet with `googleSourceType: "docs"`) is refused (422) naming both types,
    and nothing changes. On success the **whole source** follows the new
    file: the file column, the id in `config` (old spellings removed), name, type, URL and
    the picker selection — which the agent and the UI read before the column. **The tabs
    and range chosen for the old spreadsheet are cleared** (they belonged to another file),
    and a multi-file selection collapses to the new file. Order of decision: the id **you**
    sent → else the file the source uses → else the `config` id, only when the column is
    empty. **An update without a file id never changes the file** — before AV-2504 the
    stored `config` id won, so a file change answered "updated" without happening and any
    update (even a rename) silently undid a change made in the UI. A **503 saying "try
    again"** (`GOOGLE_DRIVE_TEMPORARILY_UNAVAILABLE`) is Google being down: nothing changed.
    **The search index follows**: the old file's content leaves the source's search and the
    source is fully re-indexed right after (also for a change made in the UI, or an edited
    multi-file selection) — the new file shows up in search within a few minutes.
  - **The answer says what actually changed** (AV-2504): AFL re-reads the source after
    the write and compares. `updated` = fields whose value changed (including ones derived
    from the file, like `googleFileName` and `sheetNames`), `unchanged` = fields you sent
    that already had that value, `googleFile` = `{ id, name, mimeType }` the source uses
    now, `verified: false` = something was not checked: if the re-read failed, `updated`
    just repeats what you sent; if a field you sent has no known place to be read back,
    it comes in `unverified` (never in `updated`).
    It used to list the patch keys — `googleSourceType` showed up on every call — so a
    change that did not happen looked done. Read `googleFile.id` to confirm a file change.
  - **An `mcp_server` source gets its server link repaired here too.** The runtime
    resolves the MCP server by the `mcpConnectionId` **column**, and neither
    `integration_uuid` nor `config` used to write it — an inert source had no repair by
    API at all. Now any update on an MCP source re-derives the column from its integration
    (or from `integration_uuid` when you send one), and the answer carries
    `mcpConnectionLinked` so you can confirm it took.
- **Operating a source** (AV-2957 — the screen's buttons; the scope is the SOURCE's record,
  `organization_id` only restricts; an org source needs an ACTIVE membership and that you see
  it through group access — outside it = not found):
  - **`mcp__afl__sync_data_source`** `{ data_source_id, organization_id?, reindex?, force? }`
    (`datasources:write`) — no flags = "Sincronizar" (synchronous sources such as MCP/database
    return the outcome; a failed outcome is an error, never "synced"). `reindex: true` =
    incremental reindex; `reindex: true, force: true` = FULL reindex (re-embeds everything —
    quota cost): owner of a personal source, org **admin/owner** for an org source, and refused
    for the configuration architect and for an org key without a person. `queued: false` means
    NOTHING was enqueued (one already running, or a live-read source) — not success.
  - **`mcp__afl__test_data_source_access`** `{ data_source_id, organization_id? }`
    (`datasources:read`) — "Testar acesso" for Google Drive file sources, read-only.
    `verdict`: `ok`; `indisponivel` = Google/credential did not answer NOW (retry; it is **not**
    a revoked credential); `credencial` = the account does not reach the files (reconnect);
    `arquivos` = deleted/unshared file or bad id (edit the source). Other source types = 400 with
    the code.
  - **`mcp__afl__get_data_source_index_status`** `{ data_source_id, organization_id? }`
    (`datasources:read`) — index counts by state, last indexing, failed items (name, reason,
    attempts) and the source's `lastError`. A part that could not be read comes back
    `available: false` with the reason — **never read it as zero documents**.
  - Which automations use a source: `list_automations { data_source_id }` (below).
- **Org source account check** (AV-2957): `create_data_source`/`update_data_source` with
  `organization_id` and an `integration_uuid` refuse (blocked, nothing written) a PERSONAL
  account, another organization's connection or an account of the wrong provider — an org
  source only reads connections of its own organization.
- **`mcp__afl__delete_data_source`** (`datasources:write`)
  `{ data_source_id, organization_id?, confirm: true }` — deletes a source, personal or of
  the organization. `confirm: true` is **required**. The scope is the SOURCE's, read from its
  record — not the route that happens to answer: an org source you created still needs org
  **admin/owner** (the personal route matches by creator and would otherwise delete it
  without the role). `organization_id` only restricts; a token bound to an org only reaches
  that org's sources. The source's agent links go with it (connected agents lose its tools at
  once). "Could not verify the scope" is **not** "source missing" — retry, never recreate.
- **`mcp__afl__request_credential_connection`** (`datasources:write`)
  `{ type: "jira" | "notion" | "custom_api" | "databricks", organization_id?, group_id?, site_url?, email?, page_url?, integration_id?, name?, base_url?, auth_type?, workspace_url?, workspace_name?, mode? }`
  — a connection that needs a SECRET (Jira API token, Notion Integration Secret, custom API credential, Databricks client secret) is never typed through the hub: this returns a **one-time link**
  (`url`, valid 30 min, `ref`) to a platform form where the PERSON, logged in as themselves, types
  the token. There is no secret parameter on purpose — never ask for the token in the chat. Show
  the `url` to the person; don't open it for them. `site_url`/`email` are only suggestions
  (internal addresses are refused; a site outside `*.atlassian.net` only shows a warning on the
  form). Organization: active admin/owner or group admin only (403 otherwise); a key with no
  person is refused. Asking again for the same type and scope kills the previous link.
  Notion (AV-3062): `page_url` is only a suggestion; `integration_id` (from `list_integrations`)
  makes it the link to **replace the secret of THAT connection** — the form only writes there
  (submitting it for another connection, or as a new one, is refused with
  `CONNECTION_INTENT_MISMATCH`). Without it, the link connects a new bot.
  **Custom REST API** (`type: "custom_api"`, `{ name?, base_url?, auth_type? }` with
  `auth_type` = `none | bearer | api_key | basic | query_params`): the same one-time link —
  the token, key, user/password or secret query params are typed only on the form, never
  here. The base URL is the connection's identity (the same URL in the same scope →
  `INTEGRATION_ALREADY_CONNECTED`). Before saving, the form **tests the API at the declared
  URL** (internal addresses refused, redirects NOT followed — the credential never goes to
  another address): 401/403 → `INTEGRATION_CREDENTIAL_INVALID`, a redirect →
  `CUSTOM_API_TEST_REDIRECTED`, API down → `INTEGRATION_PROVIDER_UNAVAILABLE`; nothing is
  saved on failure. There is no tool that takes a custom API secret.
- **`mcp__afl__update_notion_connection`** (`datasources:write`)
  `{ integration_id, name?, page_url? }` — renames / changes the reference page of one of YOUR
  personal Notion connections, by the same rule as the Integrations screen. No secret here:
  replacing the Integration Secret is `request_credential_connection(type: "notion", integration_id)`.
  Someone else's (or a missing) connection → `NOT_FOUND`; nothing to change → `NOTHING_TO_UPDATE`.
  Organization Notion connections: through the UI.
  **Databricks** (AV-3060): `workspace_url`, `workspace_name` and `mode`
  (`conta_servico` | `login_pessoa`) are suggestions; the service principal's client id/secret
  or the customer's OAuth app are typed only on the form. A workspace pointing to an internal
  network, cloud metadata (incl. IPv6 hex), `.internal` or plain http is refused (at the link,
  at save time and on every request); a host outside `*.cloud.databricks.com` /
  `*.azuredatabricks.net` / `*.gcp.databricks.com` only shows a warning. Organization: active
  admin/owner of the ORG only (no group admin — Databricks has no groups). Rotating the secret
  = a new link.
- **`mcp__afl__keep_databricks_service_account`** (`datasources:write`, AV-3060)
  `{ integration_uuid, organization_id? }` — the Databricks screen's "Manter conta de serviço":
  confirms that everyone using a `conta_servico` connection reads with the SAME account (the
  service principal), and the connection's warning goes away. Never writes on the call: returns
  `pending_confirmation` + `summary`; only `confirm_action` applies it (checked again by the
  workflow). Org: active owner/admin; personal: the owner. A key with no person and an architect
  session are refused. Disconnecting Databricks stays in the UI (it deletes the connection).
- **`mcp__afl__get_credential_connection`** (`datasources:read`) `{ ref }` — the outcome of that
  link: `state` = `pendente | concluida` (with `integrationId`) `| esgotada` (5 failed submits)
  `| vencida | substituida`, plus `failures` and `lastErrorCode` (a code, never the secret). Only
  the link's owner reads it. Confirm the fact with `list_integrations`.
- **Database connections** (AV-3061). **Connect** = `request_credential_connection`
  `{ type: "database", name?, db_type?, db_host?, db_port?, db_name?, db_user?, organization_id? }`:
  the platform's database form, which TESTS the connection before saving; the password is typed
  only there. `db_host` is just the address (internal/metadata hosts are refused). An
  organization connection is the WHOLE org's: only an active org **admin/owner** (a group admin
  is refused). **Change the password** (or revive a deleted one) = the same tool with
  `connection_id` — the form PATCHes that connection in place, so its `database_table` sources
  keep working. They show up in `list_integrations` as `type: "database"` (the `integrationUuid`
  is the `config.connectionId` of a `database_table` source; a deleted one has `connected: false`).
  - **`mcp__afl__update_database_connection`** (`datasources:write`)
    `{ connection_id, organization_id?, name?, db_name?, db_user? }` — no secret. Renaming saves
    directly; changing `db_name`/`db_user` returns `pending_confirmation` (`confirm_action`): the
    sources start reading another database/identity (tested before saving). Host, port or type
    need the password → use the link with `connection_id`.
  - **`mcp__afl__delete_database_connection`** (`datasources:write`)
    `{ connection_id, organization_id? }` — always `pending_confirmation`; the summary lists the
    `database_table` sources that STOP. Deleting removes only the password (the row stays);
    reconnect with the link to bring the sources back.
- **WhatsApp (AV-2958).** There is **no** tool that pairs a number — the QR is read by the
  person's phone, in the logged-in screen:
  - **`mcp__afl__get_whatsapp_pairing_link`** (`datasources:read`) `{}` — the `url` of the
    personal WhatsApp pairing screen (`/integracoes/whatsapp`). Hand it to the person; the
    number's data source is born with the pairing (link it with `connect_agent_data_source`).
    To RECEIVE something on one's own WhatsApp no pairing is needed. A key with no person is
    refused.
  - **`mcp__afl__sync_whatsapp_contacts`** (`datasources:write`) `{ config_uuid? }` — rebuilds
    the **agenda** (contacts and groups) of the token owner's **personal** number — the
    screen's "Sincronizar". Light (sends nothing, deletes no conversation); a partial sync is
    reported as failure; a Cloud API number has no agenda (refused). With more than one
    personal number, `config_uuid` is required. Org numbers: the org page.
  - **`mcp__afl__get_org_whatsapp_policy`** (`datasources:read`) / **`mcp__afl__update_org_whatsapp_policy`**
    (`datasources:write`) `{ organization_id?, member_personal_whatsapp?: allowed|blocked,
    org_agent_on_personal_number?: not_allowed|direct_only|org_groups|unrestricted }` — the
    organization's WhatsApp policy card (RN-02: may a private number be paired in the org;
    RN-05: how far an org agent answers on a personal number). Active owner/admin only (also
    for reading). **Restricting** saves directly (audited like the screen); **widening**
    returns `pending_confirmation` — show the summary, then `confirm_action`. A key with no
    person and an architect session cannot widen.
  - **`mcp__afl__remove_org_whatsapp_number`** / **`mcp__afl__restore_org_whatsapp_number`**
    (`datasources:write`) `{ config_uuid, organization_id? }` — the screen's remove/restore of
    an **organization** number (`config_uuid` is the end of
    `/organizations/:orgId/integracoes/whatsapp/:configUuid`). Always a card: removing names
    what goes (session, the number's data sources and agent links — **deleted** —, automations
    that send through it); conversations stay. Restoring brings the number back
    **disconnected** (pair again; sources and links are redone). Active owner/admin only,
    rechecked on confirm; a key with no person and an architect session are refused.
  Through the conversation (Alter), `gerenciar_integracoes` has `sincronizar_contatos` and
  `configurar_whatsapp` (autopilot limits and message retention of the person's own number;
  turning retention on or shortening it deletes old messages → card), and
  `gerenciar_agentes atualizar` takes `autoApproveWhatsappMessages` (the agent's half of the
  no-approval send; ON = card, inert without the person's master switch).
- **`mcp__afl__create_mcp_connection`** (`datasources:write`)
  `{ name, url, headers?, auth_type?, auth_value?, oauth_client_id?, oauth_client_secret?, oauth_scopes?, dedupe_by_url?, organization_id? }` — registers an external
  MCP server as a connection and discovers its tools (handshake + `tools/list`), returning the
  `integrationUuid` plus the tool catalog with the ids a data source needs. This is what lets you
  build an `mcp_server` source without the UI: feed the uuid into `create_data_source` with
  `config: { selectedToolIds, selectedToolsMetadata }`. Idempotent by URL; the same URL with a
  DIFFERENT credential is refused (it never overwrites another account's credential). Personal
  scope by default. The URL must be publicly reachable
  (private IPs, internal hosts and cloud metadata endpoints are blocked).
  **Servers that require login (OAuth)**: `auth_type: "oauth"` (+ `oauth_client_id?`,
  `oauth_client_secret?`, `oauth_scopes?`; never with `auth_value`/`headers`). The connection is
  created **waiting for login** — no tools yet — and the response carries
  `authorization: { connectUrl, redirectUri, clientIdRequired }`. **You cannot log in for
  anyone**: show `connectUrl` to the person; they connect THEIR OWN account in the AFL screen,
  and only then call `list_mcp_tools`/`create_data_source`. `clientIdRequired: true` = the server
  has no automatic client registration: register `redirectUri` in the provider's OAuth app and
  repeat the call with `oauth_client_id` (the same URL is reused). In an organization each
  member connects their own account; a member's login never serves another one.
  - Reading an OAuth source for a person who has not connected (or whose login expired)
    fails with `mcp_oauth_authorization_required` and a `connectUrl` — relay the link; never
    retry with another source or credential.
  **`mcp__afl__delete_mcp_connection`** `{ integration_uuid }` (`datasources:write`) removes
  YOUR personal connection. It **refuses while any of your `mcp_server` sources still uses
  it** (they would go inert, failing only on their first run) — delete those with
  `delete_data_source` first, or just **disconnect** it with `delete_integration` (card with
  the impact; the sources stop and come back on reconnect). Another user's connection, or a
  non-MCP integration, is not found.
  **Personal edit and sync** (AV-3063): `update_mcp_connection` / `sync_mcp_connection`
  without `organization_id` (token not bound to an org) act on YOUR personal connection.
  Only `name` changes (writes directly). `url`, `auth_type`, `auth_value`, `headers` and the
  OAuth client are **refused** — the person changes server or credential in the connection
  flow of the UI (`/integrations/mcp/<id>`); a credential never travels through an agent.
  `sync_frequency`/`auto_sync_enabled` exist only on org connections (the personal catalog is
  read live). `sync_mcp_connection` re-reads the catalog with the saved credential (OAuth:
  your login; without it, `needsAuthorization` + `connectUrl`) and returns `toolsCount` and
  the tool ids/names. Another person's connection is `blocked`; a disconnected one asks you
  to reconnect it first.
- **Organization MCP connection** (AV-3052, `datasources:write`, org **admin/owner** with an
  ACTIVE membership — the same rule and the same handler as the organization's Integrations
  screen). Find connections with `list_integrations({ scope: "organization", integration_type: "mcp" })`.
  - `create_mcp_connection({ ..., organization_id })` creates it **directly** (no dedupe;
    `dedupe_by_url` is refused). The catalog is read in the background — check it with
    `sync_mcp_connection`. OAuth: the response carries YOUR `authorization.connectUrl`; each
    member connects their own account. Creating does not reach any agent by itself: tools
    reach an agent only through an `mcp_server` source linked to it.
  - **`mcp__afl__update_mcp_connection`** `{ integration_uuid, organization_id?, name?, url?, auth_type?, auth_value?, headers?, sync_frequency?, auto_sync_enabled?, oauth_client_id?, oauth_client_secret?, oauth_scopes? }`
    — only the sent fields change; a header with an empty value keeps the saved one. Changing
    `url`, `auth_type`, `auth_value`, `headers` or the OAuth client returns
    `pending_confirmation` (agents already using the connection would start talking to another
    server/credential; the summary lists the affected org sources) → `confirm_action`. Rename,
    `sync_frequency` and `auto_sync_enabled` write directly.
  - **`mcp__afl__sync_mcp_connection`** `{ integration_uuid, organization_id? }` — re-reads the
    catalog with the saved credential (OAuth: YOUR login; without it, `needsAuthorization` +
    `connectUrl`). Returns `success` and `toolsCount`.
  - **`mcp__afl__refresh_mcp_catalog`** `{ data_source_id, organization_id? }` (`datasources:write`)
    — refreshes the catalog of an `mcp_server` **source** (the snapshot `list_mcp_tools` shows).
    It re-discovers the connection (org: the same engine as `sync_mcp_connection`, admin/owner;
    personal: the screen's live read, owner only) and rewrites the snapshot of the tools
    ALREADY enabled: fresh description/schema/annotations, and tools the server no longer has
    are removed. NEW tools are **not** enabled (that widens what linked agents can do): they
    come back in `availableNotEnabled` with their metadata — enable them with
    `update_data_source` (`config.selectedToolIds` + `config.selectedToolsMetadata`). Empty
    catalog, missing OAuth login or a failed discovery = nothing is rewritten.
  - `delete_mcp_connection({ integration_uuid, organization_id })` returns
    `pending_confirmation`; the summary names the org sources that go inert. On confirm the
    connection, its catalog tools and their permissions are removed and members' OAuth logins
    revoked.
  - A member without the admin role is `blocked`; a key bound to another org is denied; a key
    without a person cannot change URL/credential or delete; the configuration architect does
    not touch org MCP connections. The credential never comes back in any response.
  - **Once the source exists, its catalog is a first-class read and its tools run without
    an agent and without an LLM**: `mcp__afl__list_mcp_tools` → `mcp__afl__mcp_call_tool`
    (both `tools:read`, described under "Which tool to use"). Before them the catalog only
    existed in this tool's response (once, at creation) or inside
    `config.selectedToolsMetadata` of `get_data_source` — internal configuration doing the
    job of API documentation, under a scope a read-only collector has no other reason to
    hold.
- **`mcp__afl__connect_agent_data_source`**
  `{ agent_id, data_source_id, sync_frequency?, allow_write?, allow_read? }` and
  **`mcp__afl__disconnect_agent_data_source`** `{ agent_id, data_source_id }`
  (`datasources:write`) attach/detach a source — both **org-aware** (org agent → b2b path,
  caller must be org admin/owner; else the personal connection). `allow_write` grades the
  new link's write permission at connect time; omitting it inherits the source (and, on a
  re-connect, keeps whatever the link already had). `allow_read: false` creates a
  **write-only** link (see below); omitting it keeps the default (the link reads) — it is
  never sent as `true` implicitly.
- **`mcp__afl__update_agent_data_source_connection`**
  `{ agent_id, data_source_id, allow_write?, allow_read? }` (`datasources:write`) changes
  the write and/or read permission of a link that **already exists**, without disconnecting and reconnecting —
  a reconnect wipes the link's configuration, and that detour was the whole reason this
  tool exists. It identifies the link by the **pair** `agent_id` + `data_source_id`, the
  two ids `list_agents` and `list_data_sources` already hand you. That pair is the natural
  key on the org side; on the personal side the key is the connection's own `id`, which
  **no hub read publishes**, so the tool resolves the pair to it internally (the same way
  `disconnect_agent_data_source` has always done). Org agent → b2b path, caller must be an
  org admin/owner; a non-admin is refused **before** anything is written.
  - **Writing is an INTERSECTION: source ∧ link.** The source grants
    (`allow_agent_write`, via `update_data_source`); the link **restricts**. The two
    defaults are deliberately opposite — a source with no opt-in does **not** write; a
    link with no opt-in **inherits** the source. So `allow_write: true` on a link whose
    source is read-only **still does not write**: it is an opt-in, never a grant. Fix the
    source, not the link. Conversely `allow_write: false` denies even when the source is
    writable.

    | link `allow_write` | source `allow_agent_write: false` | source `allow_agent_write: true` |
    |---|---|---|
    | `true` | **no write** (opt-in is not a grant) | writes |
    | `false` | no write | **no write** (the link denies) |
    | omitted / `null` (inherit) | no write | writes |

  - **What "no write" does, per source type.** On fixed-contract providers (Jira, Gmail,
    Notion, Microsoft, HubSpot…) the write tools are not exposed to the agent and the
    execution is blocked. On `mcp_server` sources the same now holds, with one caveat
    worth knowing before you design a read-only collector: MCP tools have no contract, so
    the read/write split uses the server's `annotations.readOnlyHint` when declared and,
    without it, the verb in the name (`create`/`update`/`move`/`comment`/`delete`…). Tools
    classified as writes are **omitted from the agent's prompt and refused at execution**.
    Check the split tool by tool in the `write` field of `list_mcp_tools`, and have the
    server declare `readOnlyHint` when the name misleads. Until 08/2026 this toggle did
    **nothing** on MCP sources: a collector connected with `allow_write: false` still
    listed — and could call — the server's write tools.

  - The response echoes what was **stored** (`allowWrite`) and, whenever the source could
    be read, the already-computed `effectiveAllowWrite` — that difference is what keeps
    you from repairing the wrong side ("I stored `true` and it still won't write" means
    the SOURCE is read-only). It takes effect **immediately**: the agent's toolset cache
    is invalidated on both paths.
  - **This is what makes least privilege free.** Before, one agent reading and another
    reading+writing the same Jira board, mailbox or sheet meant **duplicating the data
    source** — two rows, two syncs, two things to keep aligned. Now it is one source and
    two links: connect both, then `update_agent_data_source_connection` with
    `allow_write: false` on the one that should only read.
  - **Reading is the link's own axis too: `allow_read` (migration 0355, AV-2363).**
    Until 10/2026 every connected source was readable, by every path — so an agent that
    only had to FEED a spreadsheet (e.g. an HR agent logging the questions its knowledge
    base could not answer, with who asked next to a health or salary topic) could also be
    asked "what have my colleagues been asking?", and the orchestrator's plan even told it
    to read that sheet on every question. A prompt rule reduced the leak and never closed
    it. `allow_read: false` makes the link **WRITE-ONLY**:
    - the agent cannot read the source by **any** path — not the `datasource_orchestrator`
      plan, not `datasource_*` or the native tools (Drive, OneDrive, Excel…), not
      knowledge-base search;
    - the link contributes **only the ability to APPEND ROWS**, and only where that
      primitive exists: a **Google Sheets** spreadsheet (`datasource_google` op
      `append_row`) and a **Microsoft 365 Excel** spreadsheet (`excel_append_rows`). On
      any other source type a write-only link is **inert** (neither reads nor writes);
    - full writing (overwrite a range — `excel_write_range`, op `write` —, edit, delete,
      create an issue…) needs read **and** write on the link;
    - appending is still a write, so it needs the source with `allow_agent_write: true`
      and the link's `allow_write` not `false`. The backend **refuses** `allow_read: false`
      together with `allow_write: false` (a link that neither reads nor writes).
    Sending only `allow_read` leaves the link's write grading untouched; sending neither
    field keeps the tool's original meaning (write goes back to inheriting the source).
    `list_agents` shows the result per agent as `dataSources[].allowRead` — never pick an
    agent with `allowRead: false` to answer questions about that source.
- **"This agent has no access to the source" now separates a MISSING CONNECTION from the
  WRONG SCOPE.** When an **organization** agent reads a source that is in fact the
  caller's **personal** one, the refusal says the problem is the source's **scope** —
  naming the source, its id and its type — and that **connecting the source to the agent
  does not fix it** (recreate the source in the organization, with an org integration, or
  read through a personal agent). The old message pointed at the connection, which sends
  you to the wrong repair.

**Confirm before destructive writes:** when a write returns a `confirmationId`, tell
the user what will change and only call `confirm_action` after they agree (or the
user's request was already an explicit, unambiguous instruction to do it).

## Resources & prompts (skill discovery)

Besides tools, the `afl` server exposes MCP **resources** and **prompts** to discover
and drive **skills** (modular, opt-in agent capabilities). No new scopes: platform
resources/prompts need only a valid token; per-agent ones need access to that agent.
Sampling is not supported.

**Resources** (enumerate with `listResources`, fetch with `readResource <uri>`):

- `afl://skills/platform` — the platform skill catalog **index** (curated, admin-side
  skills, e.g. the native tools exposed as skills). Read this first to discover what
  the system can do.
- `afl://skills/platform/{slug}` — the **full definition** of one platform skill:
  `description`, `promptInjection`, `toolDefinitions`, `parametersSchema`, and
  `execution.kind`. Use a `slug` from the index above.
- `afl://skills/agent/{agentId}` — the skills **enabled on that specific agent**.
  Needs access to the agent — get the `agentId` from `mcp__afl__list_agents`.

**Prompts** (enumerate with `listPrompts`, invoke with `getPrompt`):

- `use_skill` `{ agentId, skill, request? }` — builds an instruction to apply a
  specific skill through the agent. A fast way to make an agent use one skill: feed the
  returned message to `mcp__afl__chat_with_agent`. `skill` is a slug; `request` adds
  the concrete ask.
- `discover_agent_skills` `{ agentId }` — lists the agent's skills and helps pick the
  right one for a task.

**Guidance:** read `afl://skills/platform` to learn what capabilities exist; read
`afl://skills/agent/{id}` to see a given agent's enabled skills; then use the
`use_skill` prompt to invoke one via `chat_with_agent`.

## Sending a local file — `request_file_upload` (two steps, never base64 in the reply)

A file on the user's disk reaches AFL in two steps, so its bytes never pass through the model
(copying tens of KB of base64 through a reply is slow, expensive and corrupts the file):

1. **`mcp__afl__request_file_upload`** `{ file_name, mime_type, size_bytes, destino? }`
   (`tools:write`) → `{ upload_url, file_key, expires_at, method: "PUT", headers, curl }`.
   `destino`: `skill_asset` (5 MB, the skill-asset types), `knowledge_document` (25 MB, the
   formats the knowledge base extracts) or `attachment` (default; 25 MB, pdf/docx/xlsx/pptx/
   txt/md/csv/json/png/jpg/webp/gif). Type, MIME and size are checked BEFORE the link is
   issued; the link lasts 10 minutes and is signed for that exact Content-Type and
   Content-Length. Organization keys without a person and the architect session are refused.
2. **Upload with the shell**, exactly as returned:
   `curl --fail -sS -T ./arquivo.pdf -H "Content-Type: application/pdf" "<upload_url>"` (the
   `curl` field of the response has it ready; `size_bytes` from `stat -f%z` on macOS, `stat -c%s` on Linux)
   (HTTP 200 = stored; 403 = expired link or a header/size different from the request).
3. **Pass `file_key`** to the consumer. Only the caller's own `file_key` is accepted —
   someone else's is refused before anything is read. Consumers:
   `upload_skill_asset`, `create_knowledge_document`, `jira_anexar_arquivo`,
   `google_drive_create` / `google_drive_update`, `google_gmail_send` (attachments),
   `microsoft_onedrive_write`, `microsoft_sharepoint_upload` / `_write`,
   `microsoft_mail_send` / `_reply` / `_manage` (attachments),
   `notion_pages_create` / `notion_pages_update` (`attachments`, via Notion's File Upload
   API, 20 MB per file). Writes that speak for the person still go through the
   confirmation card as usual.

Unused uploads expire on their own (2 days). Files the user sent in the AFL chat and exports
(`jira_exportar_anexo`, `google_drive_read action=export`…) are already `file_key`s — no
upload needed.

## Bulk/tabular extractions — never let the agent enumerate

When the user wants a **listing, a count, or a spreadsheet** built from a connected
source ("planilha com remetente/data/assunto de todos os e-mails de maio", "quantos
cards na sprint ativa", "exporta X"), do NOT let the agent walk the items. Inline
enumeration passes every row through the model's context, which **truncates and
fabricates** — and the reply sounds just as confident when it does.

Tell it, in the `chat_with_agent` message, to use the deterministic tabular engine:

> Use a ferramenta `analisar_planilha` sobre a fonte <nome da fonte> com
> `source_filter: "<query nativa>"` e `formato_saida: "documento"`. NÃO liste os
> itens um a um.

`source_filter` is the source's **native** query, applied server-side before the
analysis. It is not optional flavor — it is what makes a scoped question honest:

- **Gmail** — native Gmail query: `after:2026/05/01 before:2026/07/01`,
  `from:x@y.com`, `label:INBOX`. Without it the whole mailbox is materialized, up to
  a 5000-message ceiling (most recent first), so a long period silently truncates.
- **Jira** — JQL, and **mandatory for anything dynamic**. The engine receives a table
  and cannot resolve "sprint ativa" (that is resolved by Jira, not by the dump).
  Asking "quantos cards na sprint ativa?" *without* `source_filter` counts the
  ENTIRE board. Use `sprint in openSprints()`, `assignee = currentUser()`, and so on.
  The source's configured project filter is applied automatically on top.
- **API source** (`api_endpoint`, GET only) — a JSON object that declares the calls:
  `{"query":"path","period":{"start":"2026-10-01","end":"2026-10-31","step":"day","start_param":"…","end_param":"…"},"pagination":{"type":"page","param":"page"}}`.
  The engine never guesses parameter names, and free text is refused. Read
  `data.cobertura`: a partial result names what is missing and is not a total.

`formato_saida: "documento"` produces an `.xlsx` with the complete result — use it
whenever the answer must carry every record, not a sample.

**Honesty rule that comes with this:** only state that a result is "da sprint ativa"
(or of any other slice) if you actually passed the corresponding `source_filter`.
Otherwise say plainly that it covers the whole source.

**Gmail gotcha —** `after:`/`before:` filter by **internalDate**. Imported or
migrated mailboxes stamp the *import* date on old mail, so date distributions can
spike on the migration day. Flag that to the user instead of reading it as corrupted
data.

**Always validate the artifact** before handing it over — row count, distribution per
period, no placeholder domains like `exemplo.com`. If the agent compiled inline
instead of using the engine, the file can be truncated or invented even when the
prose around it is confident.

## Getting the most out of it

- **Ground, then synthesize:** `list_agents` → `search_knowledge_base` (or a provider
  read) to pull facts → feed them into your answer, or hand the task to
  `chat_with_agent` for the agent to reason over its own tools.
- **Prefer the specific read tool** when the user wants exact records/rows; prefer
  `chat_with_agent` when they want an interpreted answer ("resume", "analise", "o que
  mudou").
- **Iterate queries:** if `search_knowledge_base` returns `[]`, retry with more
  specific/literal terms before concluding there's no data — and remember that `[]` is a
  fact about the **index**, not about the corpus: it looks identical whether the document
  is missing, still processing, or `is_critical` (injected, never indexed). Check with
  `list_knowledge_documents` before telling anyone the agent does not know it.
- **Multi-turn:** keep the `conversationId` to preserve context across
  `chat_with_agent` calls.
- **Report tool errors verbatim** to the user (don't silently swallow) — they usually
  say exactly what to fix.

## Auth, scopes, ownership

- **Token org binding is a BOUNDARY, not a default.** A key issued for an
  organization (`/api-tokens` → *Organização*) reaches **only that organization**:
  - `list_organizations` returns that one org — never the other orgs the issuer
    belongs to;
  - `list_agents` returns only that org's agents — **personal agents are not
    listed**, and are refused if you pass their `agentId` anyway (hiding is not
    denying, so both are enforced);
  - passing `organization_id` of a different org is **refused** (`blocked`), even
    when the person who issued the key is a member of it — the limit is the
    KEY's, not the person's.

  Need two organizations? Issue two keys. That is also what lets you revoke one
  without taking the other down. A key with **no** org (personal) is unchanged:
  `organization_id` still selects the org, and active membership still decides.

  Before 2026-08, the binding only supplied a default and an explicit
  `organization_id` overrode it — so an org-scoped key carried its issuer's full
  cross-org authority. If a call that used to work now returns "esta chave está
  vinculada à organização …", that is this change, and the fix is a key for the
  right org.
- Auth is OAuth (browser login on first use; token stored in the OS keychain). The
  AFL is the OIDC Authorization Server (discovery + PKCE + Dynamic Client
  Registration), so `claude mcp add --transport http afl <hub-url>` **without**
  `--header` triggers the browser login flow — no token to paste. A static API key
  (`afl_live_...`) via `claude mcp add --header "Authorization: Bearer afl_live_..."`
  is the fallback for headless/backend-to-backend use.
- **Scopes gate each tool** (`missing scope ...` = the session lacks it). The
  discovery advertises the full set and the consent screen offers all of them:
  the **fifteen** of them: `agents:chat`, `agents:read`, `agents:write`, `tools:read`,
  `tools:write`, `skills:read`, `skills:write`, `datasources:read`, `datasources:write`,
  `squads:read`, `squads:run`, `squads:write`, `automations:read`, `automations:run`,
  `automations:write` (or `*`). Reads/chat
  need `tools:read`/`agents:chat`; writes need `tools:write`; agent CRUD and
  `list_organization_groups`/`get_organization_topology` need
  `agents:read`/`agents:write`; skill CRUD needs `skills:read`/`skills:write`; data-source
  CRUD needs `datasources:read`/`datasources:write`; squads need their own (`squads:read`
  to list/read, `squads:run` to fire, `squads:write` to create/edit); automations likewise
  (`automations:read` to list and read — both the definition and the history —,
  `automations:run` to fire, `automations:write` to create/update/delete).
  `list_agents` / `list_organizations` need no scope. If a call returns `missing scope <x>`,
  re-authorize (or mint an API key) with that scope selected — **existing tokens must
  re-consent to gain the new `agents:*`/`skills:*`/`datasources:*`/`automations:write`
  scopes**.
- You can only use agents you own or that belong to your session's organization. One
  session = one org context (+ agents you created).
- **Issuing an API key is deliberately UI-only — stop looking for the tool.** There is
  no hub tool that creates, lists or revokes a service key, and there will not be: the
  channel the agents reach must not mint the credential that grants access to it,
  otherwise an agent (or text it read) could forge its own persistent key with any
  scopes it liked, and revoking the token in use would fix nothing. The path is human:
  **`/api-tokens`** in the AFL UI (`https://app.agentsforlife.org/api-tokens`) — create
  the key, pick the **scopes** from the list above, optionally bind it to an
  organization. The `afl_live_...` value is shown **once**. Its HTTP equivalent, under
  a user JWT, is `POST /api/auth/api-tokens` (the same route the screen calls); see the
  handbook §2. When a user asks you to "create an AFL API key", point them there — do
  not go hunting for a tool.

## Reading an app — contract *and* page — `get_app_web`

**`mcp__afl__get_app_web`** `{ app_id, incluir_pagina? }` (`agents:read`) returns one
app of yours (or of an organization you administer — see below) **with the full, effective manifest** — the same object the runtime reads
to decide whether a page action may execute. `listar_apps` deliberately does not carry
it (it is a listing); this is where it lives.

Two reasons to reach for it:

- **Diagnosis.** An app whose contract was accepted at creation can still be refused
  at execution. The manifest is the only place that says why: per action, `tool` is the
  native executor that actually runs, `agentId` is the carrier agent whose credential
  authorizes the source, `bind` are the **frozen** params the page cannot change,
  `params` is what it may send (with the type/pattern the server enforces), and `mode`
  (`read`/`write`) picks the door. Compare the refused action against its entry here.
- **Audit.** It is the only way, through the hub, to verify what a **published** app
  authorizes — which tools, under whose credential, with which params frozen, for which
  audience. Treat it as a governance answer, not a debugging convenience.

Alongside the manifest it returns the state that explains behaviour: `status`,
`generationStatus`, the **effective** `visibility` (the column the runtime applies),
`isActive`, `currentVersion`, `publishedAt`/`expiresAt`, spend caps and
`allowedDomains`, plus `usage`. When the manifest's own `visibility` differs from the
effective one — `editar_app_web` edits the manifest without publishing — the response
says so in `visibilityDivergence`.

**Who pays — `payer` (organization apps only).** Every organization app has a declared
payer, and both `get_app_web` and each `listar_apps` item return
`payer: { type, costCenterId, costCenterName, estado }`. `type` is what was declared
(`cost_center` | `organization`, `null` before the cut-over); `costCenterName` is the
declared center's name; `estado` is who actually pays: `centro_ativo` (that center),
`organizacao` (the org was chosen), `centro_desativado` / `centro_removido` (a center that
left circulation — the organization pays, no center), `sem_definicao` (not stamped yet —
execution uses the owner's default) and `nao_lido` (the read failed, reason in `erro` —
this is **not** "no payer", it is "unknown"). Null keys stay; the shape is fixed. It never
carries consumption (how much the center spent). Changing the payer is not a hub tool: the
owner does it by (re)publishing, an admin by "Mudar para Organização", both in the UI.
Personal apps have no payer and no `payer` key.

**`generationSpec` is the frozen brief, not the page — never answer form questions from
it.** It is the `descricao` you passed to `criar_app_web`, written once and **rewritten
by no edit**. It describes the app as it was *asked for*. It used to be called
`description`, and the name made it the most specific, most actionable text in the whole
response: in production it announced *"a form with 6 required fields"*, field by field
with type and limit, over a page that had **five** — two had been merged into a single
500-character one, and what the brief called "a six-option selector" was free text.
Fifteen submissions were drafted against the brief; **eleven blew the real limit** and
had to be rewritten. A human opening the URL is what caught it.

**`incluir_pagina` is the portrait.** It projects the HTML that is serving *right now* —
nothing is cached, nothing is synchronised, so nothing can drift. Four formats: `campos`
(the default and the point of it: `rotulo`, `tipo`, `obrigatorio`, `limiteCaracteres`,
`opcoes` per control, plus `acoesChamadas`), `estrutura` (section index only), `texto`,
and `html` (the raw document, expensive). Use it **after every page edit** and **before
sending anyone to fill the form**. It is also the only way, through the hub, to see
*what* an edit changed: `consultar_pagina_web` rejects an app URL (it resolves S3 keys
from `criar_pagina_web`) and `listar_paginas_web` cannot see apps — leaving `updatedAt`,
which tells you *that* something changed, never *what*.

**Read `pagina.cobertura` before you read anything else — the two directions are not
equally safe.** The projection is static analysis over HTML, so **presence is a fact and
absence is not proof**, and it now says so **per dimension** (`campos`, `rotulos`,
`acoesChamadas`, `secoes`), each with `estado` + `motivo`:

- `completa` — proven sufficient (nothing in the document can change it later). Rare.
- `indeterminada` — the normal state: what is listed happened; what is missing is unknown.
- `parcial` — proven wrong (a label still holding `${...}`, a control mounted by script, an
  action dispatched through a variable). Do not use that dimension.

So, crossing `acoesChamadas` with `declaredActions`: **called-but-undeclared** rests on
presence and is always safe to report — it is a `not_allowed` in the user's face.
**Declared-but-never-called** rests on absence, and only means "capability granted for
nothing" when `cobertura.acoesChamadas.estado === "completa"`. Anywhere else it means the
projection could not see the call — open the page URL before telling anyone their buttons
are shells. That mistake was made for real: a page whose button demonstrably worked was
reported as dead code because the old projection listed 1 of 4 actions and claimed to be
complete.

`pagina.parcial` survives as a compatibility aggregate and is **true only when some
dimension is provably wrong** — `false` is *not* a certificate of completeness.

**Visibility is not settable by tool — and now it says so.** `criar_app_web`
takes `publico_alvo` and `editar_app_web` takes it too, but neither *publishes*:
the parameter only hardens validation against the intended audience. The
effective audience is the **column**, written solely by the owner publishing on
the manage screen — a human act with no tool and no MCP equivalent. This used to
be silent, and the silence was the bug: one call asked for two things, got an
excellent warning about a clamped `maxLength` and **nothing at all** about
`visibility: owner → org`, while `updatedAt` advanced and the manifest stayed
`owner`. Half the truth reads worse than none. Any audience request — through
`publico_alvo` or the aliases people actually try (`visibility`,
`manifest.visibility`, `visibilidade`, `audiencia`) — now comes back as a warning
in `data.warnings` and in the message: what you asked, what stayed in effect, and
that the path is the owner publishing. **Recognising an alias does not honour
it** — nothing persisted changed.

**`pendingPageEdit` means a rewrite is in flight — do not re-dispatch.** `editar_app_web`
answers `ok` in a few hundred milliseconds and the new page lands minutes later. In
between, `currentVersion`, `updatedAt` and `generationStatus` say exactly what they would
say if the edit had been lost — and a carrier agent, in production, read the app right
after the `ok`, saw everything unchanged and announced that *"the previous edit did not
go through"*, about to redo it on top of one still in flight. When the field is there
(`since`, `taskId`, `versionAtDispatch`), wait and read again.

**Three numbers called "version", measuring three different things.**
`currentVersion` is the **page** version; `manifestHash` fingerprints the **manifest**;
`manifestFormatVersion` (= `manifest.version`, always `1` today) is the **manifest
format** version. The platform's own agent compared `manifest.version: 1` against the
app's version 2 and concluded the contract had not changed — when the opposite was true:
on a **page** edit the manifest *must* stay identical, and an unchanged `manifestHash` is
the desired outcome, not a symptom. One caveat on the hash: it covers the **whole**
manifest, theme included, so it also moves on a look-only edit. The question it answers is
"is what I sent what is stored?", not "did the contract change?" — for the latter read the
effective manifest (`actions`, `data`); for the look, `themeChange`/`themeTokensChanged`.

Notes that save a wrong conclusion:

- **An empty `actions` is not always "app with no capability".** While `status` is
  `gerando` the contract has not been written yet (it lands at the end of generation) —
  `manifestState: "vazio"` plus the `hint` tell you which case you are in. On a `ready`
  app, empty really does mean the page may call nothing, and that is the cause of the
  runtime refusal.
- **The fix is `editar_app_web`, not a new app.** Pass `capacidades` with the **whole**
  action list (existing ones *plus* the new); it replaces, it does not append. Recreating
  loses the link, the history and every adjustment. Only `status: "falhou"` justifies
  `criar_app_web` again — and then **delete the failed row first**:
  **`mcp__afl__delete_app_web`** `{ app_id, confirm: true }` (`agents:write`, owner-only,
  logical delete; `409` while the page is still being generated). A failed creation leaves
  a `falhou / v0` row that `editar_app_web` refuses (`sem_versao_editavel`); recreating
  without deleting stacks one dead row per attempt. The failure itself now says why
  (`error` = `resposta_em_json` | `resposta_em_texto` | `fragmento_sem_documento` |
  `limite_de_saida_esgotado` | `saida_vazia`, plus what to change) and names the failed
  `failedAppId` — read it before retrying with the same brief.
- **`despublicar: true` leaves the app `revogado`, and `revogado` is still editable.**
  Changing the contract of a live app is refused until you pass it; what comes out is
  not called "draft" — `listar_apps` shows `revogado` — but `editar_app_web` keeps
  working on it, for as many correction rounds as you need. Only republishing is a human
  act, on the manage screen; there is no MCP equivalent. Never recreate the app.
  **The theme is not contract and does not need this** — see "Changing an app's look"
  below. `despublicar: true` is also a request of its own (AV-2948): alone
  (`{ app_id, despublicar: true }`) it only takes the app down — no page rewrite, no LLM
  cost, answered inline; with any other edit it takes it down and applies the edit (all
  or nothing: a refused edit leaves the app live). An app already off the air answers
  `unpublished: false, alreadyOffline: true` — nothing to take down, not an error. Ask
  the user first: it cuts off everyone using the link.
- **Owner-only.** Someone else's app answers `não encontrado` — 404, never 403, and the
  same answer as an id that never existed. Resolve ids with `listar_apps`.
- **`usage` separates attempt from outcome — read all of it before concluding.**
  `invocations` counts everything that arrived; `deniedInvocations` was blocked by the
  guard (never ran, never cost); `failedInvocations` **ran and failed**;
  `succeededInvocations` delivered. Volume alone cannot tell a healthy app from a broken
  one — 12 invocations with 12 failures used to read exactly like 12 deliveries. And
  `lastInvocationStatus` (`ok`/`denied`/`error`) is the one that answers "is it broken
  *now*?": the window average cannot, since 10 consecutive failures at the end score the
  same as 10 spread out. `listar_apps` carries the two that change how a row reads
  (`failedInvocations`, `lastInvocationStatus`); the full breakdown is here.
  `lastDenial` `{ reason, at }` says **why** the most recent refusal happened — the code
  from the audit (`agent_not_publishable`, `budget_exceeded`, `visitor_budget_exceeded`,
  `viewer_forbidden`, `anonymous_not_enabled`, `agent_not_accessible`,
  `tool_route_unavailable`, `requires_confirmation`, `payer_center_exhausted`, or a manifest
  reason such as `invalid_param`). `agent_not_publishable` means a public app's agent lacks
  the public-use flag: every visitor is refused until `update_agent { is_publishable: true }`
  (see the agent section). A visitor of a public app sees `agent_not_public` — a definitive
  refusal, never "try again".

## The other views of the Apps screen, and the small edits (AV-2963)

- **Three views, one tool — `listar_apps { view }`.** `mine` (default) is what the user
  created. `available` is apps of OTHER people the user can open — granted to them, through a
  group, or open to the organization — the same list as the screen's "Available to me" tab;
  `reason` (`voce`|`grupos`|`organizacao`) filters why, `organization_id` picks the workspace
  (absent = personal), `favorites: true` keeps only starred ones. Those apps are not theirs:
  open and favorite, never edit. `workspace` is every PUBLISHED app of an organization,
  read-only, **owner/admin ACTIVE only** — anyone else gets `status: "blocked"` with
  `code: "NOT_ORG_ADMIN"`; it requires `organization_id`. In `mine`, `organization_id` now
  goes to the server (active membership required — `blocked` instead of an empty list).
  A read that fails comes back as an error with `reason: "indisponivel"` — never read it as
  "no apps".
- **Version trail and recipients — `get_app_web { incluir_versoes, incluir_compartilhamento }`.**
  `versoes` is the page-replacement audit trail (last 20): author, when, whether the HTML
  changed (hash) and whether the app was LIVE then (`wasExposed`). `compartilhamento` lists
  who has access by name (people with name and e-mail, groups) and the share deadline —
  owner-only, third-party e-mail: answer the owner with it, never forward it. Either one that
  fails comes back as `{ indisponivel: true }`, not as "no versions"/"nobody".
- **Favorite — `mcp__afl__favorite_app_web { app_id, favorite? }`** (`agents:write`). The star
  of the Apps screen, for the user's own apps and for apps they can open. Personal preference,
  no confirmation; idempotent. Not found and no access are the same answer.
- **Title and display description — `editar_app_web { titulo, descricao }`.** They change
  what the screen shows, also on a LIVE app, with no unpublish and no card. `descricao: ""`
  clears it (the screen falls back to the creation brief). The `generationSpec` (creation
  brief) is FROZEN and does not change — read `title` and `displayDescription` back from
  `get_app_web`.
- **Exact HTML — `editar_app_web { html }`.** The complete document becomes the new page
  version **exactly as sent** — no LLM, answered inline (no `task_id`), no visual review.
  Never together with `instrucao`. Same gates as a generated page: full document, only
  declared actions, `afl.data` needs a data policy, external script/CSS/iframe refused (the
  app runs only embedded code), images only platform `https`/`asset://`/`data:image`, 2 MB.
  On a live app it takes effect at once and is recorded in the version trail (`wasExposed`).
- **An app of your organization that another member created (since 2026-12-14).** If you are
  owner/admin with ACTIVE membership in the app's organization, `get_app_web` reads it (with
  `incluir_pagina`/`incluir_versoes`) and answers `callerAccess: "org_admin"` (`"owner"` for your
  own). As org admin, `editar_app_web` edits the PAGE (`instrucao`, `html`), `tema`, `titulo`,
  `descricao` and `despublicar` — same gates as the owner, and the version trail records YOU as
  the author. The CONTRACT (`capacidades`, `dados`, `navegacao`) stays with the creator: it is
  refused with `APP_CONTRACT_OWNER_ONLY` and nothing is changed — ask the creator. Publishing,
  audience, payer and sharing of such an app are done by the org admin on the AFL SCREEN
  (Artifacts → Apps → "All in workspace"); the hub has no publish tool. `delete_app_web`
  stays owner-only (404 for an app you did not create); an active org admin deletes an org app
  through the AFL app's HTTP route, not the hub. `listar_apps { view: "mine" }`
  stays owner-only (the app does not show in your `mine`; reach it by id, or list it with
  `view: "workspace"`). A common member, an admin of another org, an inactive membership or a
  personal app of someone else get the same 404.

## Linking one app to another — `navegacao`

`criar_app_web` and `editar_app_web` take **`navegacao`**: a list of
`{ nome, app, descricao? }`, where **`app` is the NAME of another app of the same owner**.
There is no URL parameter, and there will not be one — the manifest is `strict()` and the
resolver freezes the name into an id at authoring time, exactly like `fixos` freezes a tool
action's target. The page then calls `afl.nav.open('<nome>')`; the id never reaches the
page, and a page that tries to pass a URL where a declared name belongs is refused.

**Do not ask for a link by writing an anchor.** A generated page runs inside a sandboxed
iframe, and an `<a target="_blank">` there is blocked **silently** by the browser — no tab,
no navigation, no error. That was a real 🔴: an entry-point app whose three buttons did
nothing, with no symptom to report. Declaring the destination is the only path that works;
for an address outside AFL, render copyable text, never an anchor.

Destinations are checked **twice**: at publish (a destination that does not exist, is not
published, or is narrower in audience than the app being published refuses the publish) and
**per viewer** at click time, with the same rule the destination's own bundle applies — so
opening another app never bypasses that app's authorisation. Every refusal is visible in
the shell chrome; nothing about this path is allowed to be silent again.

## Images in an app — logo, avatar, photo

There is no image field: cite the image **in the text** (`descricao` on `criar_app_web`,
`instrucao` on `editar_app_web`) in one of three forms — an `https://` URL on the platform
CDN (the agent's `avatarImageUrl` from `get_agent` is the typical case), a skill attachment
`asset://<skill>/<file>`, or `data:image/…;base64,…`. All three reach the page **byte for
byte**: the model that writes the HTML only sees a short marker (`afl-img://N`) and the
platform injects the original value afterwards. Before this (AV-2430) the model copied the
base64 itself and corrupted it mid-string — 4.6k–12k-char data URIs broke while the edit
still answered "App atualizado".

- **Prefer the URL.** It is short and does not bloat the page (and the page stays editable:
  embedded images used to count toward the 200 KB edit window).
- `http://` images and `data:` URIs that are not images are **refused before any spend**
  (`error: "imagem_invalida"`). Images from other sites are blocked by the app's CSP.
- If a requested image did not make it into the page, the response carries
  `warnings[].code = "imagem_nao_aplicada"` and an **IMAGENS** block in the message. Do not
  report the app as done; re-ask saying *where* the image goes.

## Changing an app's look — `tema`

**`tipo: 'squad'` capacity (organization apps only, never public).** Freezes one squad: `squad` (name), `passo_do_arquivo` (the step that delivers the file) and `parametros`/`fixos` named exactly like the squad's `triggerSchema` fields (every required field covered, an unknown field is refused). The page uses `afl.squad.start/status/download`, and the file is downloaded by the shell. The app's payer pays, not whoever clicked. Requires the `APP_SQUAD_ACTIONS` flag.

`criar_app_web` and `editar_app_web` both take **`tema`** `{ modo, cor_primaria?, fonte? }`.
It is already in the `inputSchema` your client sees — the hub derives that schema from its
own tool map — so what was missing here was never access to the parameter, it was the
guidance below. Guided personalisation only: two tokens, never free CSS.

**`modo` is mandatory inside `tema`, and it decides everything else.**
`personalizado` applies `cor_primaria`/`fonte` and requires at least one of them (neither
= the call is **refused**). `padrao` means the AFL design system and **ignores** both —
`modo: "padrao"` with a colour attached is a contradiction, resolved in favour of the
explicit mode: the token is dropped and a `tema_tokens_ignorados` warning names it. **Do
not report a dropped colour as applied.** Omitting `modo` while sending a token makes the
backend infer `personalizado` and warn `tema_modo_inferido` — a safety net for a
malformed call, not the contract. Declare `modo`.

**On an edit, `personalizado` MERGES token by token.** What you send lands on top of what
was in effect; what you do not send is **preserved** — sending only `fonte` does not wipe
the `cor_primaria` the app already had. `padrao` is the opposite, and the only way to
clear: it replaces, removing the custom tokens. Theme is the one section of the manifest
that merges; `capacidades` and `dados` replace, deliberately.

**Read `themeChange`, not your own intent.** The response carries `themeChange` — `none`
(no `tema` sent), `unchanged` (what you sent is exactly what was already in effect),
`reset` (back to the design system), `merged` (new tokens over existing ones), `set`
(custom where there was none) — plus `themeTokensChanged[]` naming the tokens that
actually moved. Report from those two. "Theme: replaced" used to be printed whenever
`tema` appeared in the call, and it was false in three of the four cases.

**A theme-only edit applies straight to a LIVE app.** Colour and font authorize nothing,
so they are not contract and do not meet the unpublish gate: `editar_app_web
{ app_id, tema }` writes on the spot, does not unpublish, does not take the link down —
**never pass `despublicar: true` to change a colour**. What stays locked while the app is
live is a **contract** change (`capacidades`/`dados`), including when it arrives in the
**same call** as the theme: then the whole call is refused and **nothing is written, not
even the theme**. Resend the theme alone if only the look matters now. A theme-only edit
is also synchronous — no `task_id`, no page rewrite, no bump to `currentVersion`.

**`fonte` is a family name, not CSS — this is the one that fails.** One family
(`Georgia`) or a comma-separated stack (`Helvetica Neue, Arial, sans-serif`): letters,
digits, space, `-` and `_`, each segment starting with a letter, 80 chars max. **No
quotes** — the reflex spelling `"DM Sans", sans-serif` is **rejected**; `DM Sans,
sans-serif` passes (a name with a space needs no quotes in CSS). No parentheses either,
so no `var(--x)` and no `Roboto (Google Fonts)`; no `;`, no `{}`, no accents. Anything
outside that comes back as a `schema` issue on `theme.tokens.fontFamily`. The family must
also be web-safe or already on the machine: the app runs in a sandboxed iframe with no
access to an external font CDN. `cor_primaria` is a 6-digit hex (`#0EA5E9`).

**The reach is narrow, and this is the false report waiting to happen.** The theme moves
the design-system CSS variables — `--afl-color-primary` (plus the CTA background/label
pair derived from it, so the brand colour lands on the button's *fill*, with the label
picked for contrast) and `--afl-font-family` — which only the ready-made components
(`afl.el.table/list/form/state`) and whatever the page reads through `var(--afl-*)`
consume. A colour the generated HTML **hardcoded** does not move. So a call can come back
`themeChange: "merged"`, perfectly correct, and the user opens the link and sees no
difference. State what changed in terms of the tokens; when the visible part is
hardcoded, the fix is `instrucao` — rewriting the page of a published app is allowed and
takes nothing off the air.

## Publishing an app publicly — what the gate rejects

A **public** app is executed by anonymous visitors using the owner's credentials, so
the manifest is held to a stricter contract. The refusals name the field; these are
the ones worth knowing before you author one.

**String params need a real pattern.** Anchoring alone is not enough — `^.*$` and
`^[\s\S]{1,4000}$` are anchors around "anything". The pattern must also *restrict*:
a closed character class with a **minimum of 1**. `^[A-Za-zÀ-ÿ0-9\s.,;:!?()\-]{1,500}$`
passes; the same pattern with `{0,500}` is **rejected**, because a zero minimum makes
the restrictive part optional again. If the field should be optional, mark it
`optional: true` — do not express that with `{0,`.

**Free text is allowed where it is content, not where it selects.** A `tool` action
may declare `unsafePublicFreeText: ["<param>"]` for a param that becomes a *body* —
an issue summary/description, a comment, a page title/content. It stays forbidden on
params that decide **what the executor reaches** (`jql`, `query`, ids, project, folder):
whoever controls those controls the owner's Jira. Cap: 2000 chars, sanitized server-side.

**Writes must have their destination frozen.** A write action in an app is allowed
only from a curated list, and each tool declares what must sit in `bind` rather than
be exposed to the visitor — for `jira_criar_issue` that is `project_key`, `issue_type`
and `labels`. Mandatory `labels` is what keeps the whole thing auditable: every card
an anonymous visitor creates carries a filterable provenance mark. Exposing a selector
blocks publication, naming the param.

**`sourceId` in the manifest does not restrict anything today** — what freezes the
destination is `bind`. Do not rely on it.

**A declared carrier `agente` is honoured even where it is optional.** On a read action
in an org app it used to be dropped silently — `success: true`, `warnings: []`, and no
`agentId` in the effective manifest. It now routes the action through that agent's
connections instead of the org credential, which is what disambiguates a provider the
org has more than one source for. An `agente` that matches no agent of the owner is
refused, not ignored; on a tool that cannot run via a carrier the refusal says to drop
the field.

**Reads without a carrier agent resolve the source by organization.** An action whose
tool runs on the org credential (`jira_buscar_issues`, `jira_processar`, `datasource_*`
read) has no agent to narrow the choice, so it resolves against the org's active
sources of that type. One source resolves. **Two or more are refused** — the error
names the candidates — because picking one would mean guessing on behalf of an
anonymous visitor running under the owner's credential. Freeze the choice in `bind`:
`{ "name": "<source name>" }`, which is a declared param of those tools. A `name` that
matches nothing is also refused rather than falling back to the only source there is.

`hubspot_crm_search` behaves the same way with one difference: what it disambiguates is
the **portal**, not the source row — several sources pointing at the same HubSpot account
are not ambiguous. Its source param is `fonte` (the source name or id): freeze it in
`bind` (`{ "fonte": "<source name>" }`), declare the carrier `agente` on the capability
(its connection picks the portal), or keep a single account active. A `fonte` that
matches no active source is refused. Every `hubspot_crm_*` tool accepts `fonte`, and an
agent whose HubSpot sources live in different portals must pass it — without it the
call is refused, never routed to "the first" portal.

The Google tools (`google_gmail_*`, `google_calendar_*`, `google_drive_*`,
`google_sheets_*`) follow the same rule by **account**: they use the account of the
Google source linked to the agent, and accept an optional `accountId`. An agent whose
sources of that service live in different Google accounts must pass it — without it the
call is refused (`reason: "conta_ambigua"`) with the `accountId` of each source listed,
never routed to the first source. An `accountId` outside the linked sources is refused.

**"No data source linked" names the agents that have one (AV-2923).** When the `agentId` you
passed has no source of that service, the Google tools (`google_gmail_*`, `google_calendar_*`,
`google_drive_*`, `google_sheets_*`) and the Microsoft ones (`microsoft_mail_*`,
`microsoft_calendar_*`, `microsoft_onedrive_*`, `microsoft_sharepoint_*`) refuse with
"Integração <X> sem fonte de dados associada", and the refusal is JSON with
`outcome: "not_applicable"` plus `agentsWithSource: [{ id, name }]` — the agents **you can
reach** that do have such a source. Repeat the call with one of those `agentId`s. An empty list
means no agent you reach has the source: don't retry, and don't switch to another tool (or
`scrape_webpage`) to get around it — the person has to link a source. With
`agentsWithSourceTruncated: true` the list is partial (at most 10 are confirmed): check the
others with `list_agents`.

## Generators you drive through the agent, not directly

Looking for `gerar_imagem` or `editar_imagem`? They are **deliberately not hub tools**.
Ask an agent for them with `chat_with_agent` — the agent has them natively, and the
result lands in the AFL product.

The criterion is not "it generates something". It is **whether what comes back is usable
outside the chat**:

- `criar_documento` and the document editors **are** hub tools — they return a real file
  in storage with a download `url`, and the hub consumes files by URL everywhere.
- the image generators **are not** — they return markers that only the AFL chat knows how
  to materialize. Handed to an MCP client, the reply is not something you can use on your
  own; if you want that kind of content client-side, use your own model.

**AFL Apps used to be on the "not" side, and are not any more** (2026-08-07).
`criar_app_web` and `editar_app_web` are first-class hub tools now (`tools:write`),
because the old criterion did not survive contact: `editar_app_web` is a *deterministic*
operation, and routing it through `chat_with_agent` meant paying for an LLM — plus prose
to verify — to run it. Worse, two of the hub's own hints told you to use
`editar_app_web`, a tool the client did not have; a hint pointing at an unavailable tool
is worse than no hint, because it burns an attempt before failing. They are async here
(`task_id` → `get_task_result`; `app_id` → `get_app_web`), and none of the consent gates moved: creation lands as a
**draft** (publishing stays a human act on the manage screen), and editing the contract of
a **live** app still requires `despublicar: true`.

Reading is exposed for the same reason it always was — these generators answer before
finishing. `listar_apps` and `get_app_web` (`agents:read`) and `listar_paginas_web` are
all reachable: without the read you would be stuck between "don't call it again" and "I
can't tell whether it exists", and the safe-looking move — recreating — produces a second
app with a second link.

So: **dispatch, then verify with the reader.**

## Reports (the Relatórios tab of /artefatos) — `list_reports`, `get_report`, `favorite_report`, `delete_report`

The reports an agent saved with `gerenciar_relatorios` (and the ones automations save) live
in the **Relatórios** tab of `/artefatos`. The hub reaches them through the **same
handlers that tab uses** (AV-3008); `gerenciar_relatorios` itself stays out of the hub
(creating/updating depends on the chat turn). Owner-only everywhere: someone else's report
answers "não encontrado" — the same answer as an id that never existed.

- **`mcp__afl__list_reports`** `{ organization_id?, category?, search?, favorites?, archived?, limit?, page? }`
  (`agents:read`) — the tab's filters. Context works like the tab: no `organization_id`
  = **personal** reports only; with it (or with an org-bound token) = the reports saved in
  that organization — never mixed. `archived: true` lists only the archived ones; absent
  = only the non-archived. No content. **Paginated** (`limit` default 20, max 100;
  `page` from 1): read `total`, `returned`, `hasMore` (`nextPage` when there is more) —
  `hasMore: true` means there are more reports than you listed. A service failure comes
  back as `available: false` (unavailable), **never** as an empty list.
- **`mcp__afl__get_report`** `{ report_id }` (`agents:read`) — one report with its full
  markdown `content` (archived ones included). Counts as a view, like opening it on the
  screen. `report_id` must be the UUID from `list_reports`, never the title.
- **`mcp__afl__favorite_report`** `{ report_id, favorite: true|false }` (`agents:write`) —
  the star. **Sets** the state (repeating does not undo it); direct, no confirmation.
- **`mcp__afl__delete_report`** `{ report_id, confirm: true }` (`agents:write`) — the tab's
  **Excluir**: the row is deleted **permanently**, no way back. Without `confirm: true`
  it is refused before anything reaches the server. Ask the user first and check with
  `get_report`. To just take it out of the list (reversible), archiving is on the screen
  or through the Alter (`gerenciar_relatorios` `action: "arquivar"`). A failure here says
  `outcome: "unconfirmed"` — the deletion **may** have happened; re-check with
  `get_report`/`list_reports` before repeating.
- **Org-bound token:** `get_report`, `favorite_report` and `delete_report` only reach
  reports saved in **that** organization — a personal report id answers "não encontrado".
- **Architect:** `list_reports`/`get_report` are reads it may use (to check what an
  automation or squad it built delivered — on-demand package `diversos_raros`); `favorite_report` and `delete_report` are out of
  its perimeter.

## Known limitations (current)

- **Writes are opt-in per source** (rule 6 above) — and destructive actions always
  route through `confirm_action`, which is a separate gate: enabling the source does
  not skip the confirmation.
- **A source NAME is not a unique id** — write tools resolve the source by
  `datasource_name`, and nothing prevents two sources with the same name. When two or more
  connected sources match the name EXACTLY, resolution fails listing the candidates with their
  ids (it used to pick one arbitrarily, so a write could land on the wrong source). Pass the
  id to disambiguate; a partial match still resolves to the first hit.
- **Deleting an organization group is a cascade.** `delete_organization_group` (with
  `confirm: true`) removes the group *and* every membership association with it — not a
  soft delete — and its real blast radius is a change in **authorization** the delete itself
  does not preview. Read `get_organization_topology` first and confirm with the user.
- **`list_integrations` reports STORED state, not a live probe.** `connected`,
  `connectionStatus` and `grantedScopes` are what the platform recorded at connect/refresh
  time; the row also survives the account being removed on the provider's side. So a
  `connected: true` is "nothing has told us otherwise", not "we just checked". When it
  matters, the proof is a read through the integration.
- **An `mcp_server` source's tool catalog is a snapshot of its configuration** —
  `list_mcp_tools`/`mcp_call_tool` only see the tools recorded when the source was last
  saved, so a tool added on the MCP server afterwards needs `refresh_mcp_catalog` (which
  refreshes the enabled ones and lists the new ones) and, to enable a new tool,
  `update_data_source`. And **deletion never goes through `mcp_call_tool`**: that permission is per
  agent, so it goes through `chat_with_agent`.
- **SharePoint covers the document LIBRARY, not the site** — navigation/read, upload,
  `create_file`, `create_folder`, `copy`, delete-to-recycle-bin. There is no site, modern page
  (`.aspx`), navigation or web part creation.
- **The open-web tools are NOT on the hub surface** — `web_search`, `scrape_webpage`
  and `crawl_website` are agent-side tools; they reach you only indirectly, through
  `chat_with_agent`. Two things about what they return change how you must read the
  agent's answer. A **scrape declares every cut it made**: `[Recorte: X de Y …]` is a
  slice the caller asked for and *can* be continued (there is a `next_offset`), while
  `[Conteúdo TRUNCADO no limite de leitura da página]` means the page is bigger than
  the read cap and there is **no** continuation — neither one is "the whole page". A
  **crawl declares whether the sweep finished** (`complete`, `stoppedReason`:
  `completed | time_budget | page_cap | aborted`): an interrupted sweep covers only the
  pages actually visited and **never justifies concluding the site lacks the
  information** — say what was seen, then widen `max_pages`/`max_depth` or sharpen the
  instructions.
- **Squad context = the TOKEN's context (squads exist in both).** A token bound to an
  organization operates **that org's** squads; a token with **no** organization operates
  **your personal** squads — all sixteen squad tools (`create_squad`, `update_squad`,
  `update_squad_step`, `get_squad`, `list_squads`, `run_squad`, `list_squad_runs`,
  `get_squad_run`, `preview_squad_source_list`, `delete_squad`, `cancel_squad_run`, `retry_squad_step`, `rename_squad_run`, `run_squad_round`, `list_squad_rounds`, `get_squad_round`). Until 09/2026 every squad tool refused a personal token
  with `squads exigem um token com organização`, although personal squads existed (the
  native `gerenciar_squads` built them); that refusal is gone. What changes with no org:
  (1) the squad is born **personal** — only you see and trigger it; (2) **no groups** —
  `group_ids` is refused, with nothing sent; (3) in an **`approval`** step the approver is
  **you**: omit the approvers and the hub declares you; `approverGroupRole`, or anyone
  else in `approverUserIds`, is refused naming the step; (4) agent steps use your
  **personal** agents. One context **never** reaches the other: a personal token gets
  "não encontrado entre os seus squads PESSOAIS" for an org squad (even if you are an
  admin there), and an org token gets "não encontrado nesta organização" for your
  personal squad — `run_squad` included, and nothing is fired. With a personal token every
  tool that takes a `squad_id` first reads the squad in the personal context, and
  `run_squad` reads it in the token's context in **both** cases; if that read fails for any
  reason other than 404 the call is refused ("Não foi possível confirmar…") and nothing
  happens — a failed read never counts as "allowed" (until 09/2026 an org-token
  `run_squad` fired anyway when the read failed).
  **Automations work in both contexts too**: with no organization on the token an
  automation is born **personal**; with one it is born **in that organization** — which
  requires you to be an admin of it, revalidated where it is written, not here.
  `list_automations` likewise returns the personal ones plus, when the token carries an
  org, the ones you can see there.
- No path versioning yet; the contract may evolve.

## Reference

Full handbook: `docs/afl-hub-mcp-handbook.md` in the labzz-afl repo (endpoint,
token creation, service-agent model, per-tool args, troubleshooting).
