---
name: afl-architect
description: >-
  Drive AFL's configuration architect from Claude Code on the CLIENT engine
  (`start_architect_run` with `motor: "cliente"`): you do the discovery, the questions, the plan,
  the steps without args and the fixes through hub tools, and the platform calls no model of its
  own — it keeps the guards (per-phase perimeter, plan validation, approval, running the steps with
  args on its own, verification, undo, the run visible in the UI and in the Alter). Use when the
  user says "arquiteto no Claude Code", "configurar a conta com o arquiteto sem gastar modelo da
  plataforma", "monte isso no AFL pelo arquiteto", "rode o arquiteto aqui", or wants a multi-resource
  AFL setup (agents + sources + skills + squad + groups) built from this session with a plan they
  approve. Complements `afl-design` (what to build) and `afl-hub` (how each tool is called).
---

# The configuration architect, driven by Claude Code

**The doctrine is not in this file.** `architect_context` returns it in `orientacoes`, from the
platform (one source). Read it on every run and follow it; do not answer design questions from
memory and do not copy it here.

## When to use what

| Situation | Path |
|---|---|
| Tweak 1-2 existing resources (rename an agent, enable a skill, connect one source) | Hub tools directly (`afl-hub`). No architect. |
| A setup with 3+ resources, an org topology, a plan the person must approve and be able to undo — **you** (Claude Code) do the reasoning | **This skill**: `motor: "cliente"`. The model cost is the subscription of whoever runs Claude Code — personal use. |
| Same setup, but the platform's own architect reasons (the person is not on Claude Code, or it is an end customer) | `start_architect_run` with `motor: "plataforma"` (the default) and poll `get_architect_run` — see `afl-hub`. |
| Only deciding WHAT to build | `afl-design` (`planejar_estrutura`). |

## The loop

1. **Start.** `mcp__afl__start_architect_run { prompt, organization_id?, motor: "cliente" }` →
   `runId`, `url`. Give the person the `url`: the run is visible on the screen and in the Alter the
   whole time.
2. **Read the context.** `mcp__afl__architect_context { run_id, after_seq? }` →
   `{ motor, estado, fase, vez, motivoDaVez?, orientacoes, plano, perguntas, eventos,
   toolsDaFase, proximoPasso }`. Read `orientacoes` and follow them. `toolsDaFase` is the perimeter
   of this phase (`{nome, classe, obrigatorios}`): a tool not listed there is refused. Pass
   `after_seq` (the last `seq` you saw) to get only new events.
   **Schemas:** you do NOT know the hub tools' argument names. Before proposing a step with `args`
   or calling `architect_call_tool`, read the schema with
   `architect_describe_tools { run_id, tool_names: [...] }` (up to 15; returns `inputSchema`,
   `description`, `obrigatorios`, `classe`, `chamavelNaFase`) and use the EXACT argument names
   (e.g. `create_automation` takes `personal_agent_id`, not `agent_id`). A guessed name fails
   validation, the step fails and the plan has to be re-approved by the person.
3. **Discover (read only).** `architect_map_account` and `architect_diagnose` (both `{ run_id }`),
   plus the read tools in `toolsDaFase`. Discovery never writes, and writing **data** (sending an
   e-mail, creating a Jira issue, editing a Notion page) is never part of an architect run.
4. **Ask when information is missing.** Ask the PERSON here in Claude Code — never invent an
   answer. Record the questions with `architect_ask { run_id, perguntas[] }` (the run stops waiting
   for answers) and the person's answers with `answer_architect_questions` (shapes in `afl-hub`).
   The person may also answer on the screen; re-read `architect_context` before asking twice.
5. **Propose.** `architect_propose_plan { run_id, objetivo, motivoDaMudanca?, passos[] }`. Each
   step: `{ titulo, detalhe?, acaoTipo, toolName, alvo, args | semArgs, destrutivo, verificacao? }`.
   - Give **complete `args` whenever you can** (with the exact names from
     `architect_describe_tools`): after approval the platform runs those steps on its own, and the
     required arguments are checked when you propose. Use `semArgs` (a short string saying WHICH value is not knowable yet) only when the args
     depend on something you will learn during execution; you will run that step yourself. In
     `architect_context`, `semArgs` comes back as a boolean (`true` = tool step without args).
   - A resource created by an earlier step is referenced as `{"$passo": n, "campo": "id"}`.
   - **`destrutivo: true` on every step that removes, disconnects or replaces** — never hide it.
   - A validation refusal (dependency order, source scope, role in the org…) means **fix the plan
     and propose again**. Do not route around it with direct tool calls.
   - **Destination first.** The destination is the one the REQUEST names, not the screen the run
     came from. `architect_context.destinosPossiveis` lists where the run can go (personal account +
     orgs where the person is an ACTIVE member, already filtered by your MCP login). If the request
     is for an organization ("in org X", its groups, its members) and the run is personal (or "for
     me" with the run in an org), call `architect_set_destination { run_id, escopo,
     organization_id?, motivo, origem: "pedido", trecho }` with an entry FROM THAT LIST, BEFORE any
     question or plan — never ask about resources of a destination the run is not in.
   - **A run started from the Alter or the UI already inside an organization has that
     organization confirmed** (unless the request names another place): the guidance says
     "JÁ CONFIRMADO" — do not ask where.
   - **A destination already confirmed earlier in the same Alter conversation is inherited**: the
     platform records it before the run starts, and the destinations block of the guidance says
     "JÁ CONFIRMADO" — then do not ask where and do not call `architect_set_destination`.
   - **Two or more destinations = the destination must be CONFIRMED, and the platform enforces
     it** (AV-3224): until then `architect_propose_plan` and any `architect_ask` other than the
     destination question ALONE are refused with `ARCHITECT_DESTINATION_NOT_CONFIRMED`. The request
     says where → `architect_set_destination` with `origem: "pedido"` and `trecho` = the EXACT words
     of the request that say it, with the PLACE next to the org name ("na organização X", "na X",
     "para a X") or "my account"/"for me", also when the run is already there — a made-up excerpt,
     one that does not name the destination, or the org mentioned only as a subject ("notícias sobre
     a X", the bare name) is refused (`ARCHITECT_DESTINATION_NOT_IN_REQUEST`). If
     `destinosPossiveis.indisponivel` is true the list could not be read: everything is refused with
     `ARCHITECT_DESTINATION_UNAVAILABLE` until it can — retry shortly, never proceed in a destination. It does not say (or is ambiguous) → the FIRST action
     is `architect_ask` with ONLY `architect_context.destinosPossiveis.perguntaDeDestino` (personal
     account + every org by name). **Once the person answers, the PLATFORM confirms the destination
     itself** (AV-3275) — it moves the run there if needed, before handing you the turn back:
     re-read `architect_context`; `destinosPossiveis.confirmado` is set and the rule says "Destino
     CONFIRMADO". Only if it is not, call `architect_set_destination` with `origem: "resposta"` and
     the `pergunta_id` (`ARCHITECT_DESTINATION_ANSWER_MISMATCH` if the answer chose another place).
     The same goes for the person's OWN words: when they said "na minha conta"/"na X" to the Alter,
     the platform reads them (not the Alter's paraphrase) and confirms without a question.
   - **Confirmed = never ask where again.** With `confirmado` set, any destination question is
     refused with `ARCHITECT_DESTINATION_ALREADY_CONFIRMED`; carry on in that destination. This
     holds for every way it was confirmed (`confirmado.origem`): `pedido`/`resposta` (the person
     said or chose it — do not call `architect_set_destination` either), and also `conversa`
     (inherited from an earlier run of the same Alter conversation) and `contexto` (the run was
     born from the Alter or the UI inside that organization). In the last two the PERSON has not
     said the place in this run yet: if she then says ANOTHER place in so many words ("na minha
     conta", "na organização Y"), call `architect_set_destination` with `origem: "pedido"` and
     `trecho` = her exact words — that is the only way out of an inherited/context destination.
     Never on your own guess, and never by asking.
   - **Not applied = explain, then ask once more.** If the platform could not move the run where the
     person chose (no longer an active member, change limit, login lock), `destinosPossiveis.naoAplicado`
     carries the reason: tell the person in plain words and ask the destination question again (or
     conclude). The same answer is never retried by the platform; a new answer is.
     Never guess by name or by screen. One destination only → no question. Two destinations → one
     per run.
   - **Your MCP login decides what is reachable.** Logged in WITHOUT choosing an organization: any
     listed destination. Logged in choosing organization A (or using an org API key): A is the ONLY
     destination — personal or another org is refused with `ARCHITECT_DESTINATION_LOCKED_BY_LOGIN`;
     tell the person to reconnect the MCP without choosing an organization (or choosing the other
     one). A run changes destination at most 3 times (`ARCHITECT_DESTINATION_CHANGE_LIMIT`).
   - **Nothing to do?** `architect_conclude { run_id, resumo }` with the reason, right in discovery —
     the run ends "closed with no changes". Never propose a plan that changes nothing.
6. **Approval is the person's.** Show the plan (objective, each step, which are destructive,
   what runs without you) and call `approve_architect_plan { run_id, versao, destrutivos_aprovados? }`
   **only after an explicit "yes"**. Ask about each destructive step on its own. Never approve on
   your own initiative; the person may also approve on the AFL screen — then just carry on.
7. **Wait for your turn.** Poll `architect_context` (every ~20 s, with `after_seq` and `sem_orientacoes: true` — the long `orientacoes` text does not change during a run). While
   `vez: "plataforma"` the platform is running the steps with args: **do not write**. When
   `vez: "cliente"`, read `proximoPasso` and the plan: steps with `semArgs` and failed steps are
   yours.
8. **Your steps.** Read the step tool's schema first (`architect_describe_tools`). Every write goes
   through `architect_call_tool { run_id, tool_name, args }` — it matches the pending step and enters the
   undo record. Then `architect_mark_step { run_id, passo, estado: "executado"|"pulado"|"falhou",
   resultado_ref?, erro? }` with what the tool actually returned. The two "not done" states are NOT
   interchangeable: `"pulado"` = the step was **not needed** (the person did not authorize the
   destructive step, the plan foresaw the condition) and counts as resolved; `"falhou"` = the step
   was **not delivered** (error, or you could not do it: missing tool, permission, id, dependency)
   and becomes a pending item for the person ("Concluída com pendências"). When in doubt, it is
   `"falhou"`. Both require the reason in `erro`, and a step that another live step depends on
   (`$passo`) can never be `"pulado"`.
9. **Verify and conclude.** `architect_verify_plan { run_id }` (read), fix what it flags (again via
   `architect_call_tool`), then `architect_conclude { run_id, resumo }`. Report to the person the
   final state of each step, not your own summary alone.

## Rules

- **Schema before args.** Before proposing a step with `args` or calling `architect_call_tool`,
  read the schema with `architect_describe_tools` and use the EXACT argument names; prefer
  proposing the step with complete `args` (the platform runs it and validates the required ones at
  proposal time).
- **Validation refusal ≠ failure.** If `architect_call_tool` on a step you compose (no approved
  `args`) comes back refused only by argument validation, the step **stays pending** ("tentativa n
  de 3"): fix the arguments from the error and the schema and call again — do **not** propose a new
  plan. After the 3rd validation refusal the step fails. Any other error (5xx, timeout, 409) fails
  the step as before, and a step approved with full `args` still needs a new plan to change them.
- **FACT before claims.** Read the result of every tool before saying something exists, ran or
  worked. A step is `executado` only if the tool returned success with the resource.
- **Never call `create_agent`, `update_squad`, `create_data_source`, … directly during a run.** A
  direct call is outside the plan, outside the guards and outside the undo. Inside the run, writes
  are `architect_call_tool` only.
- **A squad from an approved plan is born ACTIVE.** Omit `is_active` in `create_squad` (inside the
  run the platform activates it — the plan approval IS the review); never add a person's step to
  "activate the squad". A draft only when the person ASKED for one: `is_active: false`, and the step's
  title or detail says "em rascunho (desativada)" — the plan validation refuses a silent draft. Omit
  `allow_agent_trigger` too (inside the run the squad is born triggerable by agents); `false` only when the
  person asked, and the step says "sem disparo por agente".
- **A squad plan shows its AGENTS.** In discovery, READ every agent the squad will use (`get_agent`,
  or `list_agents` / `architect_map_account`) and check that its prompt and its DATA SOURCES fit the
  step it will run — `architect_propose_plan` refuses a squad that reuses agents nobody read. In the
  `create_squad` step, declare `agentes`: one item per agent in `args.steps` — `nome`, `origem`
  (`"criado"` by an earlier `create_agent` step of this plan, referenced with `{"$passo": n}`, or
  `"reutilizado"`, already existing) and `fontes` (the name of each source it reads; `[]` if none).
  The counts must match the steps; the platform writes the list into the step detail the person
  approves. If the request asked for specialized agents and they do not exist, propose the
  `create_agent` (and source) steps before the squad; a squad that only reuses agents needs
  `motivoSemAgenteNovo` (why no new agent).
- **A squad step that needs no LLM is not an agent step.** Fixed reads (SQL, Jira, Notion, the
  read tools of an MCP source) are a `recipe`; checking numbers/format of a previous output is a
  `check`; a fixed-layout PDF is a `document` (HTML template attached to a skill), never an agent
  calling `criar_documento`. When those step types are on, a `create_squad`/`update_squad` step
  with `steps` declares `porQueAgente` (`{ "<stepKey>": "<why it is not recipe/check/document>" }`,
  one entry per agent step) — the platform writes it into the detail the person approves.
- **Run the squad once before concluding.** The plan ends with a `testar` step (`run_squad` of
  that squad, `{"$passo": n, "campo": "id"}` when it is created in the plan), or the squad step says
  why not in `semRodadaDeTeste` (it writes outside the platform, it needs future data). After it
  runs, load the `execucoes_de_squad` package and read the run step by step (`fields: "full"`) until
  it finishes: an agent step that only repeated fixed reads, only checked numbers or only drew the
  PDF goes to a new plan version (`motivoDaMudanca` citing the run). `architect_conclude` is refused
  while a run fired in this execution has not been read after it.
- **Run the automation once before concluding, too.** A plan step `create_automation` (or
  `update_automation` that changes `actions`) is followed by a `testar` step with `run_automation`
  of it (`{"$passo": n, "campo": "id"}`) — an automation that is switched off does not run, so
  switch it on first (`update_automation` `is_active: true`) and back off after if it must stay off
  — or the step says why not in `semRodadaDeTeste` (it e-mails/messages real people, it needs future
  data). Read the result with `get_automation_result` until it finishes; `architect_propose_plan`
  and `architect_conclude` refuse without it.
- **`readOnly` is for steps that ANALYZE.** A read-only step gets no tool that creates a file, sends
  or writes. The final verification fails a squad whose agent has a skill it can never use (e.g. an
  agent whose only skill is `criar_documento` in a `readOnly` step); `create_squad`/`update_squad`/
  `update_squad_step` return it as a `Capacidade: …` warning — fix it before running.
- **A recipe step's `config` has a fixed shape**: `calls` is a LIST (`{key, tool, params}`), the source
  goes in `params.name`/`params.id` (there is no `dataSourceId`), slots are only `{{input.x}}`,
  `{{vars.x}}` and `{{calls.<key>.rowCount|truncated|skipped|rows[0].<col>}}`, and `output` needs
  `template` and/or `tables`. A refused squad definition says so with the full shape and is marked
  `effect: "none"` in `_meta.toolCalls` — nothing was written; fix the args and call again.
- **Derive dates inside the recipe** (`addDays` on a `date` input) instead of adding date fields the
  caller must compute, and keep every trigger field a recipe requires `required: true` in the
  `trigger_schema` — the verification fails a squad where a recipe needs a field the trigger may omit.
- **Do not mark a person's step** (an OAuth consent, a connection only they can make). Tell them
  what to do and where; the step closes when they do it.
- **Undoing** is on the run's page (`url`), as a new plan to approve.
- **Inactivity:** a client-engine run with no activity for 24 h ends as failed; the person can
  continue it from the screen.
- **On-demand packages.** Rarely used tool families are NOT in `toolsDaFase`: today
  `estudio_social` (the 19 `*_social_*` tools, Estúdio Social plugin), `apps_web` (AFL Apps:
  `criar_app_web`, `editar_app_web`, `get_app_web`, `listar_apps`, `delete_app_web`),
  `execucoes_de_squad` (squad runs/rounds and the source-list preview), `conexoes_mcp_e_credenciais`
  (MCP connections and the one-time credential link — a secret never goes through the chat),
  `fontes_databricks`, `topologia_da_organizacao` and `diversos_raros` (reports, WhatsApp status,
  skill assets). Only `estudio_social` needs a plugin. A fixed tool's description that cites a
  package tool says so: "(Arquiteto: pacote `x`)";
  `architect_context.pacotesSobDemanda` lists each package (`disponivel`, `tools`). There is no
  load call on this engine: when the request needs one and it is `disponivel` (its plugin is on in
  the org), describe its tools with `architect_describe_tools` — the answer also brings
  `regrasDosPacotes` (the package's rules: read them) — and call them with `architect_call_tool`
  like any other. Not `disponivel` → the plugin is off: only an org admin turns it on, on the
  Plugins screen; make that a person's step. For Estúdio Social you never sign a rule, approve,
  publish or answer comments — screen only.

## Server mode (headless worker)

On the server (homolog) a worker runs Claude Code headless and drives client-engine runs on its
own: when the platform hands over the turn (`vez: "cliente"`), it picks the run up. **There is no
person in this session** — the person answers and approves on the AFL screen, as on the platform
engine. In this mode:

- **Never approve a plan and never answer a question for the person.** Not even an "obvious" one.
- **Missing information → `architect_ask`, then stop.** The person answers on the screen; the
  platform hands the turn back to you after that.
- **Plan proposed (`architect_propose_plan` accepted) → stop.** Approval happens on the screen.
- **Only the `architect_*` tools are available** — no `approve_architect_plan`,
  `answer_architect_questions` or direct hub tools. Do not look for a way around it.
- **Do not poll and wait.** When you hit a point that needs the person (or `vez` is no longer
  `"cliente"`), end the turn.
- **End every turn with a one-line summary** of what you did (e.g. "Mapped the account and proposed
  a 5-step plan; waiting for approval on the screen.").

## Refusal codes

| Code | Meaning / what to do |
|---|---|
| `ARCHITECT_NOT_CLIENT_TURN` | It is the platform's turn (or the run is waiting for the person to answer/approve). Wait and read `architect_context` again. |
| `ARCHITECT_RUN_NOT_CLIENT_ENGINE` | The run is on the platform engine: poll `get_architect_run` instead. |
| `ARCHITECT_RUN_TERMINAL` | The run has ended. Report its final state; start a new run if needed. |
| `ARCHITECT_RUN_NOT_FOUND` | Not yours, or bound to another org/the personal scope. |
| `ARCHITECT_ORG_MEMBERSHIP_INACTIVE` | The person is not an active member of that org. Stop. |
| `ARCHITECT_ROLE_UNAVAILABLE` | The person's role in the org could not be checked right now (503). Retry later; do not work around it. |
| `ARCHITECT_CLIENT_ENGINE_UNAVAILABLE` | The client engine is not available on this server (503). Tell the person. |
| `ARCHITECT_PACKAGE_PLUGIN_DISABLED` | The tool belongs to an on-demand package whose plugin is off in this org (or the run is personal). Person's step: an org admin turns the plugin on. |
| `ARCHITECT_PACKAGE_STATE_UNAVAILABLE` | The plugin state could not be read now. Retry later; never work around it. |
| `ARCHITECT_PACKAGE_NOT_LOADED` | (Platform engine) the package was not loaded; on the client engine it means the package is not `disponivel`. |
| `ARCHITECT_CLIENT_TOOL_INSIDE_RUN` | These tools are for an external client, not for calls made inside a run. |
