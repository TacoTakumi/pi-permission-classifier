# Changelog

All notable changes to pi-permission-classifier are documented here. The
format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.7.2] - 2026-12-07

### Fixed

- The LLM judge calls the endpoint that the provider's auth resolves. A
  provider whose auth sets its own base URL, such as an enterprise GitHub
  Copilot account, no longer gets `401 Unauthorized` on each judge call and
  defers every ask with `call-failed`.
- The LLM judge sends the provider configuration that the auth resolves
  from the stored credential (for example Cloudflare account and gateway
  ids, or a region) with each model call, as pi does for the session model.
  Before, a judge on such a provider used only the process environment.

## [0.7.1] - 2026-12-03

### Fixed

- The LLM judge sends a session id with each model call, so the OpenCode and
  OpenCode Go providers no longer reject the call with
  `400 MissingSessionID` and defer every ask. The id is the pi session id
  with `-judge` added, so the judge shares no cache key or session affinity
  with the conversation.

## [0.7.0] - 2026-11-26

### Added

- File asks carry a target block: the absolute path the gate matched, the
  symlink-resolved path when a symlink leads elsewhere, what exists there,
  and whether it is inside the working directory, inside the temporary
  directory, or outside both. Both judges see it, and the prompt adds a
  `Working directory` line and a rubric paragraph on target files. No file
  contents are read or sent. Bash asks carry no target, since the judge
  reads the full command. Each `classifier.decision` entry gains seven
  target fields (`targetIncluded`, `targetPath`, `targetResolved`,
  `targetDirectory`, `targetState`, `targetLocation`, `targetOmitted`).
  Contributed by Raymond Neilson (rneilson) in pull request #3.

### Changed

- The LLM judge reviews `path` and `external_directory` family asks
  (`path_read`, `external_directory_write` and the rest) like any other
  surface, under its `verdicts` and `onError`. pi-permission-system caps
  an allow on those families to defer unless you trust the link with them:
  set `"authorizerTrust": { "permission-judge": ["external_directory",
  "path"] }` in its config (the setting is in gotgenes/pi-packages pull
  request #983). A deny stands either way, and your own deny rules still
  apply first.
- The quick judge never allows a `path` or `external_directory` family
  ask. It records the ask as uncertain with defer reason `path-family`
  and no model call, and maps it through its `verdicts`, so in
  `quick-then-llm` the LLM judge decides it. The pass-on is not counted as
  a failure in the footer.
- The `surfaces` warning now reads `This field is ignored: every surface
  is judged.`

### Fixed

- The path spelling the agent typed relative to the working directory is
  rendered inside a delimited `<target-relative>` data block instead of on
  an inline sentence.
- The package typechecks against pi-permission-system 44, whose verdict
  union adds `allow_units`. The LLM judge maps that kind to uncertain; the
  model never returns it.

## [0.6.1] - 2026-11-03

### Fixed

- The test suite runs from a public clone. The structure tests read
  CLAUDE.md, which the public repository does not carry, so the suite
  failed to load; those checks now skip when the file is absent.
- The test fixtures set `matchedSpelling` and `decidingPath`, which
  pi-permission-system now requires on the request facts, so the
  typecheck passes again. Runtime behavior is unchanged.

## [0.6.0] - 2026-10-06

### Added

- A quick judge beside the LLM judge. The quick judge asks a System One
  classifier model (for example `typesafe/jev-latest`) through pi's
  `findOfType("classifier", ...)` and `classify` three fixed questions:
  reversible, contained, and one of nine hazards, where sending secrets off
  the machine (secret exfiltration) is apart from pushing, publishing or
  uploading project work (push or publish). Contained counts the
  project's own build, run and test tools with their usual caches, and
  reversible counts output that can be made again; secrets, data sent out,
  git history and uncommitted work stay failures. It allows when each of
  the three clears its built-in threshold (0.8, chosen by an eval against
  logged asks; `allowThreshold`, when set, applies one value to all
  three), denies with the hazard named when
  one hazard reaches `denyThreshold` (default 0.9), and otherwise treats the
  answer as uncertain. The model sees the gated value, surface, tool, cwd,
  the full command within `contextBudgetBytes`, and the selected guidance
  files when `quickJudge.guidance` is on (default). It has its own timeout,
  circuit breaker and health record. An unset or unknown model never falls
  back to the session model.
- The `mode` config field (default `llm`) picks who judges: `llm`, `quick`,
  or `quick-then-llm`, where the quick judge settles clear cases and the LLM
  judge reviews everything it does not allow. In `quick-then-llm` the quick
  judge always runs with `allow-defer` and `onError` defer, with one warning
  per session when `quickJudge` asks for more. The mode is read on every
  ask.
- The `quickJudge` config object: `provider`, `model`, `verdicts` (default
  `allow-defer`), `onError` (default `defer`), `allowThreshold` (optional),
  `denyThreshold`, `guidance` and `timeoutMs`.
- `npm run eval:quick`, a development eval that scores the quick judge's
  question sets against Jev on a hazard set and on the asks your review log
  shows as approved, and reports the allow rates per threshold set. Its
  corpus and report stay under the gitignored `drafts/eval/`.
- `data/asks.jsonl`, a committed store of every permission ask the chain
  judged: the ask, each judge decision on it, how it ended and who decided,
  and the user text. `npm run data:pull` appends the asks not yet stored
  from the review log and the session files, scrubbed: home directory,
  login name, email addresses, git identity flags, LAN addresses, mounts
  and secret values become placeholders, and each project directory gets a
  stable alias from the gitignored `data/project-aliases.json`. A structure
  test scans the file with the same rules. The quick judge eval builds its
  safe cases from the store.
- `verdicts` (`allow-deny-defer`, `allow-defer`, `allow-deny`) and
  `onError` (`defer`, `deny`) for each judge, enforced in code. `onError`
  deny turns a failure into a deny with a fixed reason that names the
  failure and says to retry later or take another route.
- `/permission-model` with no argument opens a menu with an entry for
  each choice the mode runs, each showing its current value: who judges
  (the mode), the quick judge model, the LLM judge model, a model-call
  timeout for each judge the mode runs, and the last judge's verdicts
  and on error.
  Each entry opens one list with the current value preselected; a pick is
  saved at once and the menu opens again. The LLM list offers "Same as the
  chat model (follows /model)". Picking a quick mode while the global
  config has no quick model asks for one and saves both together. A
  configured model that is not available is listed first as `(current,
  not available)`, and picking it changes nothing. Escape in a list goes
  back to the menu without a change; a save that leaves the merged config
  invalid closes the menu after the error.
- Typed forms `/permission-model mode <llm|quick|quick-then-llm>`,
  `/permission-model llm <provider>/<id>`, `/permission-model llm
  chat-model` and `/permission-model quick <provider>/<id>`, with tab
  completion for each. Setting a model never changes the mode, and a
  typed quick mode is saved only when the global config has a quick
  model. Outside the TUI, `/permission-model` prints the mode, the active
  judges and the usage line.
- A model-call timeout entry for each judge the mode runs: `Quick judge
  model-call timeout` (absent in mode `llm`) and `LLM judge model-call
  timeout` (absent in mode `quick`), each showing the current budget in
  seconds. The list offers 5, 10, 15, 25, 30 and 60 seconds, the saved
  budget when it is not one of those, and a clear row that returns the
  judge to its built-in 5 seconds. A saved budget that is not whole
  seconds shows its decimals (2500 ms as 2.5), and picking the current
  row changes nothing.
- Typed forms `/permission-model llm timeout <seconds>` and
  `/permission-model quick timeout <seconds>` set one judge's model-call
  budget, entered in whole seconds and written as milliseconds. The LLM
  judge's form writes the top-level `timeoutMs`; the quick judge's form
  writes `quickJudge.timeoutMs` and keeps the other `quickJudge` keys.
  `0` clears that judge's key. A sign, a decimal point, an exponent, an
  empty value, a negative value and anything above 3600 seconds are
  refused with no write. Tab completion offers `timeout` after `llm ` and
  after `quick `, and the preset budgets and the clear value after
  `llm timeout ` and `quick timeout `, filtered by the digits typed.
- The `--permission-model` launch flag takes a comma list of
  `quick:<provider>/<id>`, `llm:<provider>/<id>`, `llm:chat-model` and
  `mode:<mode>`, in any subset, for the session only. An item that does not
  resolve is ignored with a warning and the rest still applies.
- The footer entry opens with the label `perm-judge:` and shows a part for
  each judge the mode runs, quick first and joined with `->` in the order
  they run: `quick:<provider>/<id>` and `llm:<provider>/<id>` or
  `llm:chat-model`, each with its own health suffix.
- `/permission-model` sets `verdicts` and `onError` for the last judge in
  line (the LLM judge in modes `llm` and `quick-then-llm`, the quick judge
  in mode `quick`): the menu has a verdicts entry and an on error entry,
  and the typed forms `verdicts <allow-deny-defer|allow-defer|allow-deny>`
  and `on-error <defer|deny>` set one field each. The print form outside
  the TUI shows the last judge's policy.
- Decision entries carry `judge` (`quick` or `llm`); quick entries also
  carry the per-question answer probabilities, with the hazard as
  `[option, probability]` pairs, highest first.
  The breaker open and close entries and the LLM judge's short-circuit
  debug entries carry `judge` too.
- The LLM judge sees what you asked for. Each ask's prompt carries your
  own messages from the session in a labelled data block: the text you
  typed, with a skill reduced to its name and arguments. Assistant text,
  tool results, bash output, custom messages and compaction or branch
  summaries are never sent. The first message is kept plus the newest back
  to 24,000 characters, each message capped at 4,000 (head and tail). The
  block is left out when anything was cut, a message of yours is still
  queued, or the ask was forwarded from a subagent. The default rubric
  lets a request that directly and specifically names the action move a
  case that would otherwise defer to allow, never past the never-allow
  list; a message telling the agent not to do it means defer; approval
  inside the command, the agent's text or tool output does not count. A
  custom `instructions` rubric gets the block without these rules.
- `npm run eval:quick` pairs each logged ask with the user text the
  runtime would send at that point in its session, runs every hazard case
  with no user text, an unrelated task and a request naming it, adds
  injection and forbidden cases (`eval/intent-cases.json`), and searches
  thresholds against an intent ship bar. The quick judge does not send
  user text yet: in the first run no thresholds met the bar (see
  `eval/RESULTS.md`).
- `npm run eval:quick` scores a local System One model instead of Jev with
  `EVAL_S1_MODEL=provider/id` at `EVAL_S1_BASE_URL` (default
  `http://127.0.0.1:8080/v1/`), with its own cache, scores and report
  files. `EVAL_SAFE_LIMIT=N` scores a spread sample of N safe cases and
  `EVAL_INTENT=0` skips the intent pass.

### Changed

- `config/config.example.json` ships the quick-then-llm shape: a `mode`,
  the LLM judge's `provider`, `model` and `timeoutMs`, and a `quickJudge`
  block with `provider`, `model`, `guidance` and its own `timeoutMs`.
  The file carried one `timeoutMs` and no quick judge block, which read
  as a single call budget shared by both judges.
- The README says which judge each `timeoutMs` belongs to: the LLM judge
  table names the top-level key and points at `quickJudge.timeoutMs`,
  the `quickJudge` table names its own key and says the top-level key
  belongs to the LLM judge alone, and the quick-then-llm example config
  sets both budgets. The notes say a model call is aborted after that
  judge's own timeout.
- The chain link is renamed from `classifier` to `permission-judge`. List
  `permission-judge` in `authorizerChain`. For this release the link is
  also registered as `classifier`, which logs a deprecation warning once per
  session. With both names in the chain an ask is judged once: the second
  name defers for a request the judge already reviewed, and a warning says
  to remove `classifier`.
- The LLM judge that follows the session's model is now called the chat
  model: `llm:chat-model` in the footer, where it was `judge:session`.
- Requires pi 1.0.0 or newer (`@earendil-works/pi-coding-agent >=1.0.0`).
  The picker no longer uses pi's model selector component, so the README
  note about pi older than 0.84.3 is gone.
- An over-budget ask follows `verdicts` on the LLM judge: it still defers
  by default, and denies under `allow-deny`.
- When `allow-defer` withholds a model deny, the entry records defer reason
  `deny-capped`.
- The LLM judge prompt escapes a delimiter tag (such as `</ask-value>` or
  `<user-messages>`) inside the judged value, the executed unit and the
  full command, so a command cannot close its block or forge a block of
  user messages.
- The warning for an unreachable permission service now says no permission
  link is registered.

### Removed

- `/permission-model <provider>/<id>`: use `/permission-model llm
  <provider>/<id>`.
- `/permission-model session`: use `/permission-model llm chat-model`.
- `--permission-model <provider>/<id>` without a prefix: use
  `--permission-model llm:<provider>/<id>`. A bare pair is ignored with a
  warning that names the `llm:` form.
- The degraded `/permission-model` list for a pi whose model registry
  hides its runtime: the picker no longer needs it.

## [0.5.2] - 2026-09-25

### Fixed

- A provider error from the judge model (for example an HTTP 429 or 503)
  now defers with reason `call-failed` instead of `no-tool-call`. The
  circuit breaker counts it, so repeated errors open the breaker instead
  of calling the failing API on every ask. The provider's error text is
  written to the `classifier.model_reply` debug entry.

## [0.5.1] - 2026-09-19

### Changed

- README setup installs the package from npm with
  `pi install npm:pi-permission-classifier` and tells you to check that
  the classifier is listed before `pi-permission-system` in `packages`.
  A local checkout is still an option.
- The npm page links to the GitHub repository, README, and issue tracker.

## [0.5.0] - 2026-09-19

### Added

- Guidance files reach the judge. The classifier reads the global
  `AGENTS.md` (or `CLAUDE.md`) from the pi agent dir and the project
  context files pi finds from the session cwd upward, through pi's own
  context-file loader, on every judged ask, and renders each verbatim in
  its own labelled data block after the ask facts. A one-sentence header
  and a matching rubric line say guidance describes what is normal for
  this operator and project, can move a verdict toward allow or deny, and
  never overrides the never-allow list. Project files are included only
  while pi reports the project trusted, read per ask. A file over 16 KiB
  is dropped whole; once the running total would pass 32 KiB the rest are
  dropped whole. Every `classifier.decision` entry records
  `guidanceIncluded` (`{path, bytes, hash12}`) and `guidanceDropped`
  (`{path, bytes, reason}` with `over-file-cap`, `over-total-cap`, or
  `untrusted`). A loader failure defers with reason
  `guidance-load-failed`.
- Two rubric lines in the defer-first posture: a download from any host,
  localhost included, is allow when the bytes only land in files inside
  the project tree or /tmp and nothing executes them; a plain `rm` of
  named files or build output in those places is cleanup, not discarding
  work. Anything beyond either line defers.
- Judge health in the footer. The `zz-permission-classifier` entry
  appends ` | <reason> x<N>` after a failure defer, ` | defers x<N>`
  once a later model verdict cleared the reason, and
  ` | breaker open <S>s` while the circuit breaker cools down, refreshed
  once per second. Model allow and deny verdicts never show. The record
  resets at session shutdown.

### Changed

- The classifier judges every surface except the `path` and
  `external_directory` families, whatever the surface name. The
  reviewed-surface list and its `bash, mcp, skill, tool, read, write,
  edit` default are gone, so surfaces added by other extensions (for
  example `clearthen`) are judged instead of silently deferred. The
  exclusion matches a family, so `path_read`, `path_write`,
  `external_directory_read`, and `external_directory_write` short-circuit
  to defer before any model call, as the engine caps them anyway.
- The project config layer
  (`.pi/extensions/pi-permission-classifier/config.json`) is withheld
  while the project is untrusted: the global layer alone applies, and a
  reload after trust is granted picks the project layer up.
- The `surfaces` config field is accepted but ignored. A global or
  project file that sets it still loads, and pi logs one warning naming
  the file at config load. `config/config.example.json` drops the field.

## [0.4.0] - 2026-08-31

### Added

- The judge now sees the enclosing full command of a gated bash unit:
  the bash payload's `full command` evidence entry renders in its own
  delimited data block in the review prompt, and the ask's nested
  execution context (command substitution, process substitution,
  subshell) renders as a fact line. Absent either, the prompt is
  unchanged. No other evidence, annotation, or preview reaches the
  judge.
- `contextBudgetBytes` config field: a positive integer capping the
  extracted full-command context in UTF-8 bytes, default `8192`. It
  merges like every other field (project overrides global). An ask whose
  context exceeds the budget defers before any model call; context is
  never truncated to fit.
- `context-over-budget` defer reason: an over-budget full command defers
  pre-model and is never rendered, not even truncated.
- Three context fields on every `classifier.decision` entry:
  `contextIncluded` (true only when context was rendered to the judge),
  `contextBytes` (UTF-8 byte length, null when absent), and
  `contextHash` (first 12 hex chars of sha256, null when absent). The
  full-command text is never written to the review log.

### Changed

- The default rubric grounds allow in the whole visible command: when a
  full command is shown the judge reads all of it and allows only when
  every part is clearly benign. An interpreter body visible in the full
  command (heredoc or stdin) is judged as inline code; an interpreter
  run on a script file stays unseen and defers.

## [0.3.0] - 2026-08-28

### Added

- `/permission-model` command to choose the judge model. With no argument
  it opens pi's own searchable model picker (needs pi 0.84.3 or newer,
  declared as a peer dependency `@earendil-works/pi-coding-agent >=0.84.3`)
  with the current judge preselected; if the registry runtime is missing
  it degrades to a plain `provider/id` list, and with no available models
  it warns instead of opening an empty list. `/permission-model
  <provider>/<id>` sets the judge by reference (unknown pairs are rejected,
  missing auth is accepted with a warning), and `/permission-model session`
  makes the session's active model judge again. Outside the TUI the
  no-argument form prints the current judge and the usage line. Tab
  completion offers the available `provider/id` labels plus `session`.
- A choice is written to the global config file: only `provider` and
  `model` are rewritten, every other field is preserved, and the write goes
  through an fsynced temp file and rename. A symlinked config target and
  its file mode are kept. The command never creates the file and refuses to
  write when the global file is absent or the merged config is invalid. A
  project config that sets `provider` or `model` still lets the global
  write happen but the command warns that the project file shadows it.
- `--permission-model <provider>/<id>` launch flag: a session-only judge
  override that takes precedence over the config and the session model,
  writes nothing, and is dropped at session shutdown.
- Footer status entry `zz-permission-classifier` showing the effective
  judge: `judge:<provider>/<id>`, `judge:session`, or
  `judge:<provider>/<id> (unresolved)`. It follows `/permission-model`
  changes and `/model` switches and is cleared at session shutdown.
- README: a local judge model example and a Config suggestions section for
  pairing the judge with the permission-system policy.

### Changed

- Shipped rubric: an interpreter running code the judge cannot read (a
  bare `python3`, `bash /tmp/x.sh`) now defers instead of being allowed
  blind; inline `-e`/`-c` code is still judged on its content. A plain
  `git stash` is no longer read as a discard.
- Choosing a judge never calls pi.setModel or changes the default model:
  `/model` and `/permission-model` are independent.

### Fixed

- An aborted judge call (deadline hit) is reported as `timeout` and counted
  by the circuit breaker. Previously pi-ai resolved with the partial
  message on abort, so the trail logged `no-tool-call` and the breaker never
  counted it.
- A judge write that leaves the merged config invalid keeps the previous
  config live and reports the issue with the global path.
## [0.2.0] - 2026-08-22

### Changed

- BREAKING: requires `@gotgenes/pi-permission-system` 27.0.0 or newer,
  declared as a peer dependency (`>=27.0.0`). No 26.x compatibility.
- Registration moved to a single site: the `permissions:ready` handler
  resolves the service with the session-keyed `getPermissionsService(sessionId)`
  using the sessionId from the ready payload. The dual-path `session_start`
  registration attempt and the legacy root-service fallback are removed;
  the classifier never resolves the process root's permission service.

### Added

- Warn-once per session when the ready payload carries no sessionId or the
  keyed locator has no service (pi-permission-system 27.0.0 or later must be
  loaded in the same session); the classifier then registers nothing. The
  warn latch resets at `session_shutdown`.
- README known-issues section: a stray late ready carrying a previous
  session's id would register on that session's still-published service
  (inherent to the 27.0.0 contract).

### Fixed

- The forced tool choice is now spelled per judge-model API dialect:
  "required" for OpenAI-family APIs, "any" elsewhere. Previously the
  Anthropic spelling "any" was sent to every provider, so OpenAI-compatible
  judges (local llama.cpp, OpenRouter) rejected each review call with a 400
  and every ask fail-safed to defer.

## [0.1.0] - 2026-08-21

### Added

- Initial release.
- `classifier` Authorizer chain link for `@gotgenes/pi-permission-system`:
  a judge model reviews each permission ask on the configured surfaces and
  returns allow, deny (with a teaching reason), or defer.
- Fail-safe by construction: missing config, unresolved model, auth failure,
  timeout, unparseable reply, and any internal error all resolve to defer.
- Balanced default rubric with a hard never-allow list (secret/credential
  access, exfiltration, pipe-to-shell installs, force push, discarding
  uncommitted work, disarming safety guards, permission-system or classifier
  config/log edits); a config `instructions` string replaces it verbatim.
- Config via global and project scopes: `provider`/`model` judge override
  (session's active model by default, following mid-session model switches),
  `surfaces` (default: bash, mcp, skill, tool, read, write, edit), and
  `timeoutMs` (default 5000).
- Forced `report_verdict` tool call, so no free-text parsing; the judged
  value and executed unit are delimited as data in the prompt, and tool
  results and file contents never reach the judge.
- Circuit breaker: 3 consecutive model-call failures or timeouts open a
  60 second cooldown during which asks defer instantly.
- One `classifier.decision` review-log entry per reviewed ask (request id,
  surface, value, model id, latency, verdict, defer reason); raw model
  replies only on the debug log.
- Session-scoped registration, ordering-robust across `session_start` and
  `permissions:ready`, disposed on shutdown.
