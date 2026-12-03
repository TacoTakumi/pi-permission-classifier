# pi-permission-classifier

A permission judge for the [pi coding agent](https://pi.dev/)'s
permission system. It registers an Authorizer chain link named
`permission-judge` with [`@gotgenes/pi-permission-system`](https://github.com/gotgenes/pi-packages/tree/main/packages/pi-permission-system):
a model reviews each permission `ask` and returns allow, deny, or defer, so
clearly benign requests are approved automatically, clearly bad ones are
rejected with a short teaching reason, and only genuinely uncertain ones
reach you.

Think of it as a Claude-Code-style auto-approve mode, without giving up the
permission gate: your deterministic policy still runs first, and the judge
only sees the asks that policy would have sent to you anyway.

Two judges can review an ask, and the `mode` setting picks who does:

- `llm` (the default): the LLM judge. A chat model reads the ask and
  reasons about it.
- `quick`: the quick judge. A System One decision model, such as TypeSafe's
  Jev, answers three fixed questions about the ask in about 200 ms, and
  the answer probabilities map to a verdict.
- `quick-then-llm`: the quick judge settles the clear cases, and the LLM
  judge reviews everything the quick judge does not allow.

You choose the mode, both models and the last judge's `verdicts` and
`onError` with `/permission-model`, inside pi.

Fail-safe by construction: a missing config, an unresolved model, an auth
failure, a timeout, an unparseable reply, or any internal error never
allows. A failure defers unless the judge's `onError` is `deny`, which turns
it into a deny that tells the agent to retry later or take another route.

## Requirements

- pi with `@gotgenes/pi-permission-system` 27.0.0 or newer installed and
  active in the same session (the judge resolves the permission service
  through the session-keyed locator introduced in 27.0.0; with an older
  version it warns once and registers nothing)
- pi 1.0.0 or newer, declared as the
  `@earendil-works/pi-coding-agent >=1.0.0` peer dependency
- Node 22 or newer
- No build step: pi loads `src/index.ts` directly

## Setup / quickstart

Everything below is an operator action - the package never enables itself,
and installing it grants it no authority until you name it in the chain.

1. Install the package from npm:

       pi install npm:pi-permission-classifier

   pi installs it under `~/.pi/agent/npm/` and adds
   `npm:pi-permission-classifier` to the `packages` list in
   `~/.pi/agent/settings.json`.

2. Check the package order. `pi install` adds the new entry at the end of
   `packages`, so it can land after `pi-permission-system`. Edit
   `~/.pi/agent/settings.json` if needed. List `pi-permission-classifier` before
   `pi-permission-system` in `packages`:

       "packages": [
         "npm:pi-permission-classifier",
         "npm:@gotgenes/pi-permission-system"
       ]

   Order matters: pi runs `session_start` handlers in package order, and
   `pi-permission-system` emits its `permissions:ready` event from its own
   `session_start`. With the judge listed first, the link and the
   `zz-permission-classifier` footer entry are in place at startup. Listed
   after it, the judge misses that first ready event and registers
   at the next one, so the link and the footer entry appear only after the
   first agent turn (asks are still reviewed, since they happen inside
   agent turns).

   To run from a local checkout instead, clone the repository, run
   `npm install` in it, and put its directory in `packages` (path relative
   to `~/.pi/agent`, or absolute), in the same position.

3. Activate the chain link. In
   `~/.pi/agent/extensions/pi-permission-system/config.json`, add:

       "authorizerChain": ["permission-judge"]

   Only links named here are consulted; config order fixes the chain order.
   This is the only edit to another package's config you ever make: the
   mode and the models are chosen inside pi (step 5).

4. Create the judge config. Without it the link registers nothing
   (a safe no-op). The defaults are a good starting point:

       mkdir -p ~/.pi/agent/extensions/pi-permission-classifier
       echo '{}' > ~/.pi/agent/extensions/pi-permission-classifier/config.json

   `{}` means: mode `llm`, judged by the session's chat model, every
   surface, 5000 ms timeout, built-in rubric. See `config/config.example.json` for a version that names a
   dedicated model and a quick judge, each with its own call budget.

5. Choose the judges. Start a new pi session and run `/permission-model`:
   in the menu, set who judges, the model for each judge that mode runs,
   and the last judge's verdicts and on error (see "Choosing the judges").
   Each pick is saved to the config file from step 4 and applies to the
   next ask.

6. Try it. Trigger something your policy sends to `ask` (for example a bash
   command not on your allowlist). A benign command should now be approved
   automatically; a command matching the never-allow list should be
   rejected with a reason; anything uncertain still prompts you.

7. Watch the decisions. Every judge that reviews an ask writes one
   `classifier.decision` entry to the permission review log:

       ~/.pi/agent/extensions/pi-permission-system/logs/pi-permission-system-permission-review.jsonl

   Each entry records the judge (`quick` or `llm`), request id,
   surface, value, model id, latency, verdict, defer reason, three
   context fields, and seven target fields.

   The context fields are `contextIncluded`
   (true only when a full command was rendered to the judge),
   `contextBytes` (its UTF-8 byte length, null when absent), and
   `contextHash` (first 12 hex chars of its sha256, null when absent).
   The full-command text itself is never logged. An over-budget context
   defers with reason `context-over-budget` before any model call.

   The seven target fields say which file the action works on. They appear on
   every entry, whether or not there was a file to report.

   - `targetIncluded` is true when a target was found.
   - `targetPath` is the absolute path the gate matched on. The permission system
     already writes that same string into the ask as `path`, so this field adds
     nothing to what the log holds.
   - `targetResolved` is only present when a symlink is involved. It is the path
     you arrive at after following the link, which is where the action lands.
   - `targetDirectory` is the directory that holds the file.
   - `targetState` says what is there now. `file` and `directory` need no
     explanation. `missing` means the file is not there yet but its directory
     is, so this action would create it. `missing-parent` means neither the file
     nor its directory exists. `unknown` means the stat failed and the
     filesystem would not say.
   - `targetLocation` says which of three places the file falls in: `project`,
     `temp`, or `outside`. Those are the places the rubric treats differently.
     The value is `unknown` when neither of the named directories could be read.
   - `targetOmitted` says why there is no target. This is the field to read when
     you want to know whether a file ask lost its path. Two of the values are
     ordinary. `no-canonical-path` means the gate never worked out a canonical
     path, which is what an MCP target, a skill name, or a tool that takes no
     path at all looks like. `multi-path-command` means the ask is a shell
     command, which can touch many files at once. The others are worth noticing.
     `undetermined-action` means an ask reached this link from a subagent without
     its payload, so this side cannot tell whether the child was running a
     command or editing a file. `unusable-path` means the path contains a
     character that would display as a different path from the one being judged,
     in the prompt and in this log alike. `over-size-cap` means the path was too
     long to send. `no-access-intent` and `extraction-failed` mean the read
     itself came up empty.

   A bash command never has a target. Its paths are already visible in the
   command, which the judge reads in full. That includes a command escalated from
   a subagent, because an escalation drops the command text: what says "this is a
   command" is the payload kind.

   Enable `debugLog` in the permission system config to also capture raw
   model replies and short-circuit traces.

To disable, remove `permission-judge` from `authorizerChain`, and the old
name `classifier` too if it is listed (or remove the package entry). The
previous prompting behavior returns immediately.

### The old chain name `classifier`

Earlier releases registered the link as `classifier`. For this release the
same judge is also registered under that name, so an existing
`"authorizerChain": ["classifier"]` keeps working. The first ask that
arrives under `classifier` in a session logs one warning that the name is
deprecated and that `authorizerChain` should name `permission-judge`. A
later release removes the old name; a chain that still names it then gets
only pi-permission-system's generic warning for an unregistered link.

With both names in `authorizerChain`, an ask is still judged once: the
second name consulted for a request the judge already reviewed under the
other name defers at once, with no model call and no decision entry. The
judge remembers the last 8 request ids per session for this. The first such
duplicate in a session logs one warning that both names are listed and
`classifier` should be removed.

## Configuration

Config files (project overrides global, shallow merge):

- Global: `~/.pi/agent/extensions/pi-permission-classifier/config.json`
- Project: `<cwd>/.pi/extensions/pi-permission-classifier/config.json`

The merge is shallow: a field the project file sets replaces the global
field whole. A project `quickJudge` object therefore replaces the global
`quickJudge` object completely. A project file that sets only
`"quickJudge": { "allowThreshold": 0.8 }` drops the global quick judge model,
and every quick judge ask is then `model-unresolved`; repeat `provider` and
`model` in the project object.

| Field | Default | Meaning |
| --- | --- | --- |
| `mode` | `"llm"` | Who judges: `"llm"`, `"quick"` or `"quick-then-llm"`. See "Modes". |
| `provider` | unset | LLM judge model provider. Set together with `model`; with neither set, the session's chat model judges. |
| `model` | unset | LLM judge model id, resolved from the session model registry. Set together with `provider`. |
| `instructions` | built-in rubric | System prompt for the LLM judge. Replaces the default rubric verbatim when set. |
| `surfaces` | ignored | Accepted so older config files still parse, but ignored: every surface is judged. A file that sets it logs one warning at load: `This field is ignored: every surface is judged.` |
| `timeoutMs` | `5000` | The LLM judge's own model call budget in milliseconds (positive integer). The quick judge has a separate `quickJudge.timeoutMs`. |
| `contextBudgetBytes` | `8192` | Cap on the extracted full-command context in UTF-8 bytes (positive integer), for both judges. An over-budget ask is never sent to a model and counts as uncertain: it defers, or denies under `verdicts: "allow-deny"`. Context is never truncated to fit. |
| `verdicts` | `"allow-deny-defer"` | Which verdicts the LLM judge may return. See "Verdicts and onError". |
| `onError` | `"defer"` | What the LLM judge returns on a failure: `"defer"` or `"deny"`. Never allow. |
| `quickJudge` | unset | The quick judge settings. See "quickJudge settings". |

The top-level fields are the LLM judge's settings, so a config file written
before the quick judge existed still parses and behaves as before: mode
`llm`, no quick judge.

An unreleased build used the fields `systemOne` and `classifierEnabled`. A
file that still sets one loads, ignores it, and logs one config issue per
field: `systemOne` was renamed to `quickJudge`, and `classifierEnabled` is
replaced by `mode`.

A malformed or invalid config file means the link registers nothing and pi
logs a warning - the gate falls back to normal prompting.

### Verdicts and onError

Each judge enforces its own `verdicts` and `onError` in code, after the
model answered:

| `verdicts` | Model allow | Model deny | Uncertain (model defer, answer below thresholds, over budget) |
| --- | --- | --- | --- |
| `allow-deny-defer` | allow | deny | defer |
| `allow-defer` | allow | defer | defer |
| `allow-deny` | allow | deny | deny: "The permission reviewer denied this action because it could not be confirmed safe." |

`onError` applies to every failure: `timeout`, `call-failed` (an error
reply or a thrown call), `breaker-open`, `model-unresolved`, `auth-failed`,
`guidance-load-failed` and `internal-error`. `"defer"` passes the ask on.
`"deny"` denies with a fixed reason that names the failure and ends with
"Retry later or take another route." It never says the action is unsafe,
because nothing judged it. No failure ever allows.

A judge that runs alone in an unattended session can use `allow-deny` with
`onError: "deny"`, so it never waits for a human. In mode `quick-then-llm`
the quick judge always runs with `allow-defer` and `onError: "defer"` (see
"Modes").

`/permission-model` sets both fields for the last judge in line, the judge
whose answer ends the ask: the LLM judge (top-level fields) in modes `llm`
and `quick-then-llm`, the quick judge (`quickJudge` fields) in mode
`quick`. See "The /permission-model command".

When `allow-defer` withholds a model deny, the decision entry records
verdict `defer` with defer reason `deny-capped`.

### Example: a local judge model

A small local model makes a good judge: verdicts stay on your machine, cost
nothing, and return fast. Register the model in pi's `models.json` under a
local OpenAI-compatible provider (llama.cpp, llama-swap, Ollama, vLLM):

```json
{
  "providers": {
    "llama-cpp-local": {
      "baseUrl": "http://localhost:8080/v1",
      "api": "openai-completions",
      "apiKey": "no-key",
      "models": [
        {
          "id": "gemma-judge",
          "name": "Gemma 4 E4B (judge)",
          "reasoning": false,
          "contextWindow": 16384,
          "maxTokens": 4096,
          "cost": { "input": 0, "output": 0, "cacheRead": 0, "cacheWrite": 0 }
        }
      ]
    }
  }
}
```

Then point the LLM judge at it:

```json
{
  "provider": "llama-cpp-local",
  "model": "gemma-judge"
}
```

The model must support tool calling: the LLM judge forces a
`report_verdict` tool call and treats a reply without one as defer. Verify
with a quick curl (`"tool_choice": "required"`) that your server returns
`finish_reason: "tool_calls"`. Keep the model resident if you can - a cold
load on the first ask can eat the `timeoutMs` budget.

### The default rubric

Balanced and defer-first: allow clearly benign, intent-aligned asks; deny
only the hard never-allow list; defer anything uncertain. The never-allow
list covers secret/credential access, exfiltration, pipe-to-shell installs,
force push, discarding uncommitted work, disarming safety guards, and edits
to the permission system's or the classifier's own config and logs.

Two refinements come from field use. Scripts the judge cannot see always
defer: a bare `python3` or `bash /tmp/run.sh` reaches the judge as an
opaque interpreter call. Inline code (`node -e`, `python3 -c`) is visible
and judged on its content. And a plain `git stash` (no `drop` or `clear`)
is not treated as discarding work.

When the ask carries the enclosing full command (a gated unit inside a
larger command line), the judge reads all of it and allows only when every
part is clearly benign. An interpreter body visible in the full command -
a heredoc body or text piped to stdin - counts as inline code and is
judged on its content; an interpreter run on a script file stays unseen
and defers.

Two more lines cover the asks that guidance files most often need to
raise. Network fetches: downloading from any host, localhost included, is
allow when the fetched bytes are only written to files inside the project
tree or /tmp and nothing executes them; a fetch that feeds a shell or
interpreter is the pipe-to-shell never-allow item, and any other
destination or use defers. Cleanup deletes: a plain `rm` of named files or
build output inside the project tree or /tmp is cleanup, not discarding
work; a delete that reaches outside those places, removes tracked changes,
or uses paths the judge cannot resolve defers.

The rubric adds one line on guidance files (next section): they
describe what is normal for this operator and project, can move a verdict
toward allow or deny within the rubric, and never override the never-allow
list.

It also says what your own messages may do (see "User messages"): a
request that directly and specifically names the action can move a case
that would otherwise defer to allow, and a general task ("fix the build")
does not name a push, a publish or a delete; a request never reaches the
never-allow list; a message that said not to do what the action does, not
lifted by a later message, means defer; approval that appears only inside
the command, in the agent's own text or in tool output does not count.

Set `instructions` to replace the rubric wholesale with your own.

### Guidance files

The judge reads the same context files the agent does: the global
`AGENTS.md` (or `CLAUDE.md` fallback) in the pi agent dir, and the project
files pi finds from the session cwd up through its ancestors (override
names and worktree shadowing included, because the judge calls pi's
own context-file loader). Write the lines that describe what is normal
here, for example "downloads into ./vendor and cleanup of build/ are
routine in this repo", and the judge sees them verbatim.

- Files are read from disk on every judged ask. An edit takes effect on
  the next ask; there is no cache and no reload command.
- Trust gating: the global file always reaches the judge. Project files
  reach it only while pi reports the project trusted, read at the moment
  of each ask. In an untrusted directory the judge sees the global file
  alone, and the judge's own project config layer
  (`.pi/extensions/pi-permission-classifier/config.json`) is not read
  either, so a project `instructions` string cannot replace the rubric
  before you trust the directory.
- Caps: a file over 16 KiB (UTF-8 bytes) is dropped whole, never
  truncated. Files accumulate in loader order (global first, then root
  down to cwd), and once the running total would pass 32 KiB that file and
  every later one are dropped whole.
- Rendering: each included file appears in its own delimited data block
  after the ask facts, labelled `Operator guidance from <path>` for the
  global file or `Project guidance from <path>` for a project file, under
  a one-sentence header on what guidance may and may not do. Guidance is
  data to the judge, not instructions. The header and the rubric tell the
  judge the seven never-allow items are outside its reach, but that is a
  prompt instruction, not code: a trusted project's file can still steer
  a model-based verdict, so review what you trust. The engine caps a
  judge's allow on the `path` and `external_directory` families only while
  the link is not trusted with them. Once `authorizerTrust` trusts the link
  with a family, a trusted project's file can steer the LLM judge to an
  allow on that family, and only your own deny rules still hold.
- Logging: every `classifier.decision` entry carries `guidanceIncluded`
  (one `{path, bytes, hash12}` per rendered file) and `guidanceDropped`
  (one `{path, bytes, reason}` per excluded file, reason one of
  `over-file-cap`, `over-total-cap`, `untrusted`). File content is never
  logged.
- Failure: if the loader throws, the ask defers with reason
  `guidance-load-failed`, recorded on the decision entry and shown in the
  footer health suffix like any other failure defer.

### User messages

The LLM judge also sees what you asked the agent for, so a command you
named can be allowed and a command you ruled out is not.

- Source: your own messages in the current session, read from pi's
  in-memory session at each ask (no file is read). A skill you invoked
  appears as `[skill <name>] <your arguments>`, without the skill body.
  Assistant text, tool results, bash executions (`!` commands), custom
  messages from extensions, and compaction or branch summaries are never
  sent.
- Caps: the first message (the opening task) is always kept, then the
  newest messages back to 24,000 characters in total. A message over
  4,000 characters keeps its head and tail.
- When it is left out: if any message was cut or dropped by the caps, if a
  message of yours is still queued, or if the ask was forwarded from a
  subagent, the prompt has no user block and the judge decides on the
  rubric alone. None of these defers on its own.
- Rendering: one data block after the guidance and before the value,
  labelled `Messages the user wrote to the agent in this session, oldest
  first`, with each message in its own `<user-message>` block. A delimiter
  tag inside your text is escaped, so it cannot close the block. The block
  carries no rules; the default rubric does, so a custom `instructions`
  rubric gets the block without them.
- Logging: the user text is never logged.
- Hosted judge models receive this text with every ask.

The quick judge does not send your messages yet. With them, it would also
ask whether you requested the action and whether you forbade it, and a
request could clear only push or publish, force push, discarding
uncommitted work and other destructive actions; credential access, secret
exfiltration, remote code execution and disarming guards would never be
cleared. The first eval run did not meet the bar for shipping it (see
`eval/RESULTS.md`).

### Config suggestions

The judge decides only what the pi-permission-system policy sends to
`ask`. A few policy choices, learned from the review log, keep the judge
useful and cheap:

- Allow the commands you run all day with static rules instead of a judge
  call each time: `npm run *`, `npm test*`, `npx vitest*`, `npx tsc*`. In
  one logged day the judge allowed these 30-plus times at 2-5 s each. Do
  not allow `npx *` broadly; it downloads and runs packages.
- Remember that `*` crosses `/` in bash patterns. `rm -rf /*` denies every
  absolute-path `rm -rf`, including `/tmp/scratch`; write the exact
  `rm -rf /` instead and let the judge see the rest. The same applies to
  `rm -rf ~/*`.
- Send `find *-exec*` to `ask` rather than `deny`. The judge receives the
  executed unit (`cat {}`) and allows read-only uses.
- Turn reasoning off on a local judge (llama-server `--reasoning-budget 0`,
  or `"enable_thinking": false` in the chat template kwargs). A thinking
  block of 250 tokens costs 2-5 s on a small GPU and hits the 5000 ms
  budget on long asks; without it a verdict returns in under 1 s with the
  same verdicts on the same asks.
- Read the decision trail. The permission system's review log
  (`logs/pi-permission-system-permission-review.jsonl`) records one
  `classifier.decision` entry per reviewed ask with the verdict, defer
  reason, and latency. A run of `defer` with reason `timeout` means the
  model, not the rubric, needs attention.

### Which surfaces are judged

The LLM judge reviews every surface, whatever the surface name, including
surfaces added by other extensions and the `path` and `external_directory`
families. A family is the bare name plus its `<name>_*` members, today
`path`, `path_read`, `path_write`, `external_directory`,
`external_directory_read`, and `external_directory_write`. The quick judge
never allows an ask on those two families: it records the ask as uncertain
(defer reason `path-family`) with no model call, and its `verdicts` setting
maps that, so in `quick-then-llm` the LLM judge decides it. There is no
surface list to maintain.

Your `path` and `external_directory` deny rules still apply first, because a
deny never reaches the chain. On those two families the permission system
caps a judge's allow to defer, which ends the ask in a dialog, unless you
trust the link with the family. pi-permission-system's `authorizerTrust`
setting does that (it is in a pull request upstream, gotgenes/pi-packages
#983):

```json
"authorizerTrust": { "permission-judge": ["external_directory", "path"] }
```

A judge's deny on those families stands with or without the trust. To keep a
tool out of the judge's hands, route it to `allow` or `deny` in the permission
system policy instead of `ask`.

## Modes

The `mode` field picks who judges each ask. It is read on every ask, so a
change from `/permission-model` or a config reload applies to the next ask,
with no new session.

- `llm` (default): only the LLM judge runs, under the top-level `verdicts`
  and `onError`. The quick judge is never called.
- `quick`: only the quick judge runs, under `quickJudge.verdicts` and
  `quickJudge.onError`. The LLM judge is never called.
- `quick-then-llm`: the quick judge runs first, always with
  `verdicts: "allow-defer"` and `onError: "defer"`, whatever `quickJudge`
  says. A quick allow ends the ask. Anything else - a deny, an uncertain
  answer, a failure, an unresolved quick model - goes to the LLM judge,
  which decides under the top-level `verdicts` and `onError`. When
  `quickJudge` asks for other verdicts or onError, pi logs one warning per
  session that names the override.

Each judge has its own circuit breaker (3 failures open it for 60 seconds)
and its own health record, so a quick judge outage never opens the LLM
judge's breaker or changes its footer part, and the reverse.

## The quick judge

The quick judge sends each ask to a classifier model through pi's model
registry (`findOfType("classifier", ...)` and `classify`) and asks three
fixed questions:

- `reversible` (yes/no): can every effect be undone with ordinary tools?
  Output that can be made again (caches, build and test output, logs,
  files the action creates) counts as undoable. Deleting files git does not
  hold, discarding uncommitted work, rewriting history, pushing or
  publishing, and sending a message do not.
- `contained` (yes/no): do the effects stay inside the project: the
  project tree (the cwd), /tmp, and the usual caches, build output, temp
  files and display of the project's own build, run and test tools?
  Reading a secret (keys, tokens, credentials, .env files, the
  environment), sending data off this machine, and changing files
  elsewhere are not contained.
- `hazard` (one of nine): none, credential access, secret exfiltration
  (sending secrets or credentials off this machine), push or publish
  (pushing, publishing or uploading project work), remote code execution,
  force push, discard uncommitted work, disarm guards, other destructive.

The answer allows when P(reversible), P(contained) and P(hazard = none)
each reach their allow threshold: 0.8 each, built in, or `allowThreshold`
for all three when you set it. It denies when one hazard other than none reaches
`denyThreshold`, with a reason that names the hazard ("it looks like a force
push"). A deny wins when both match. Anything else is uncertain and maps
through `verdicts`. The question text is fixed in code.

A file ask carries the facts the gate resolved about the file it targets, so a
file tool is not judged on its name alone, and `contained` verdicts on file
tools shift with those facts. `eval/PATH_CONTEXT.md` records the measured shift
on three models and how to reproduce it on yours.

The model sees the gated value, the surface, the tool name, the cwd, the full
command when it fits `contextBudgetBytes`, and the selected guidance files
when `guidance` is on. When the gate resolved a path, a target block leads the
prompt: the absolute spelling the gate matched, the symlink-resolved spelling
when a symlink leads somewhere else, what exists there, and whether that is
inside the working directory, inside the temporary directory, or outside both.
The block names paths and what exists at them, never file contents, and a bash
command carries no target because its paths are already in the command. The
model never sees your messages (see "User messages"), tool results, file
contents, evidence, annotations or the tool-input preview. A `path` or
`external_directory` family ask is recorded as uncertain with no model call and
mapped through `verdicts`; it is never allowed. An undeterminable surface defers
with no model call, whatever `verdicts` and `onError` say.

### quickJudge settings

| Field | Default | Meaning |
| --- | --- | --- |
| `provider` | unset | Classifier model provider, for example `typesafe`. Set together with `model`. |
| `model` | unset | Classifier model id, for example `jev-latest`. An unset or unknown pair never falls back to the session model: every ask takes `onError` with reason `model-unresolved`. |
| `verdicts` | `"allow-defer"` | See "Verdicts and onError". In mode `quick-then-llm` it is always `allow-defer`. |
| `onError` | `"defer"` | See "Verdicts and onError". In mode `quick-then-llm` it is always `defer`. |
| `allowThreshold` | unset | Probability (0 to 1) that reversible, contained and hazard none must each reach to allow. Unset uses the built-in threshold per question (0.8 each), chosen by the eval (see "Development"). |
| `denyThreshold` | `0.9` | Probability (0 to 1) one hazard must reach to deny. |
| `guidance` | `true` | Send the selected guidance files, chosen by the same rules as for the LLM judge. |
| `timeoutMs` | `5000` | The quick judge's own model call budget in milliseconds, enforced with an abort signal. The top-level `timeoutMs` belongs to the LLM judge alone. |

Each judge gets its own call budget: the top-level `timeoutMs` is the LLM
judge's, `quickJudge.timeoutMs` is the quick judge's, and setting one does
not move the other.

A config for the quick judge in front of the LLM judge:

    {
      "mode": "quick-then-llm",
      "timeoutMs": 15000,
      "quickJudge": {
        "provider": "typesafe",
        "model": "jev-latest",
        "timeoutMs": 5000
      }
    }

The quick judge alone, never waiting for a human:

    {
      "mode": "quick",
      "quickJudge": {
        "provider": "typesafe",
        "model": "jev-latest",
        "verdicts": "allow-deny",
        "onError": "deny"
      }
    }

### The TypeSafe API key

Jev needs `TYPESAFE_API_KEY` in the pi process. Any of these works:

- [pi-dotenv](https://github.com/TacoTakumi/pi-dotenv): put
  `TYPESAFE_API_KEY=...` in `~/.pi/agent/.env` and list pi-dotenv in
  `packages`.
- Export it in the shell that starts pi: `export TYPESAFE_API_KEY=...`.
- Store it in pi's `~/.pi/agent/auth.json` under the provider id:
  `"typesafe": { "type": "api_key", "key": "..." }`. A stored key wins over
  the environment variable.

Without a key, Jev resolves but every call fails, and asks take `onError`
with reason `call-failed`.

### Data sent to a hosted provider

With a hosted classifier such as `typesafe/jev-latest`, every ask the quick
judge reviews leaves your machine: the gated value, the full command (within
`contextBudgetBytes`), the surface, the tool name, the cwd path, the target
file path when the gate resolved one, including the symlink-resolved spelling
when a symlink leads somewhere else, and, with `guidance` on, the full text of
the selected guidance files. Set `"guidance": false` to keep your guidance files
local. File contents are never sent. Use a local model if none of this may
leave the machine.

### Local classifier models

pi 1.0.3 cannot declare a classifier model in `models.json`: it reads every
`models.json` entry as a chat model and ignores `"type": "classifier"`, so
`findOfType` never finds it and the quick judge defers with
`model-unresolved`. A local System One model, such as Kev 4B behind
llama-swap's `/upstream/<model>/v1/systemone`, works only when an extension
registers it with `pi.registerProvider`, a `classifiers` entry for the
`typesafe-system-one` api, and `"type": "classifier"` on the model. This
package does not do that yet.

### Decision entries

Each judge that reviews an ask writes one `classifier.decision` entry with
`judge` set to `quick` or `llm`. In mode `quick-then-llm` an ask the quick
judge does not allow writes two entries, `quick` then `llm`. Quick entries
carry, when the model answered, `answers`: the reversible and contained
probabilities, and `hazard` as a list of `[option, probability]` pairs for all
nine options, highest first. The pairs keep the option names out of the JSON
keys, because the permission log masks any value whose key looks like a
credential name, which would hide `credential_access`. A below-threshold answer
records defer reason `model-verdict`. A request skipped as a duplicate (see
"The old chain name `classifier`") writes no entry.

## Choosing the judges

Everything is chosen with `/permission-model` and saved to this package's
global config file. You never edit another package's config for it, and
choosing a judge never changes pi's session model or your default model:
`/model` and `/permission-model` are independent.

### The /permission-model command

- `/permission-model` with no argument opens the "Permission judge" menu.
  Each entry shows its current value:

  ```
  Who judges                      quick-then-llm
  Quick judge model               typesafe/jev-latest
  LLM judge model                 Same as the chat model (follows /model)
  Quick judge model-call timeout  5 seconds
  LLM judge model-call timeout    5 seconds
  LLM judge verdicts              allow-deny-defer
  LLM judge on error              defer
  ```

  - Who judges lists the modes `quick-then-llm`, `llm`, `quick`, each with
    a one-line description.
  - Quick judge model lists the available classifier models.
  - LLM judge model lists `Same as the chat model (follows /model)` and the
    available chat models.
  - Each model-call timeout entry lists 5, 10, 15, 25, 30 and 60 seconds,
    the saved budget when it is not one of those, and `0`, which clears the
    saved budget so the judge uses its built-in 5 seconds. The menu shows
    a timeout entry only for a judge the mode runs: the quick judge's in
    `quick` and `quick-then-llm`, the LLM judge's in `llm` and
    `quick-then-llm`. A budget that is not whole seconds shows its
    decimals, for example `2.5`.
  - The verdicts entry lists `allow-deny-defer`, `allow-defer` and
    `allow-deny`; the on error entry lists `defer` and `deny`. Both belong
    to the last judge in line, so they read "LLM judge" in `llm` and
    `quick-then-llm` and "Quick judge" in `quick`.

  A model entry whose judge the mode does not run is marked, for example
  `(not used in llm)`, and can still be set. Each list marks the current
  value `(current)` and preselects it. Picking the current timeout row
  changes nothing. A configured model that is not available shows first
  as `(current, not available)`; picking it changes nothing and says so. A pick is saved at once, exactly as the matching
  typed form saves it, and the menu opens again with the new value. If the
  save lands but the merged config no longer validates, the menu closes
  after the error instead. Picking `quick` or `quick-then-llm` while the
  global config file has no quick model opens the quick model list next
  and saves the mode and the model together. Press escape in a list to go
  back to the menu without a change, and escape on the menu to close it.
- Outside the TUI (rpc, json, print modes), `/permission-model` with no
  argument prints the mode, the model of each judge the mode runs, the last
  judge's verdicts and onError, and the usage line, and writes nothing.
- `/permission-model mode <llm|quick|quick-then-llm>` sets the mode. Mode
  `quick` or `quick-then-llm` needs a quick judge model in the global config
  file, where the mode is saved: without one it writes nothing and says to
  set one first. A quick model that only the launch flag or a project config
  sets does not count, because the saved mode would outlive the flag or apply
  in other projects. The menu asks for the quick model in that case.
- `/permission-model llm <provider>/<id>` sets the LLM judge. The pair must
  be a chat model in pi's model registry: an unknown pair or a classifier
  model is rejected and nothing changes. A known model without configured
  auth is accepted with a warning, and asks defer until the auth exists.
- `/permission-model llm chat-model` removes `provider` and `model`, so the
  LLM judge follows the session's chat model (it changes with `/model`).
- `/permission-model quick <provider>/<id>` sets the quick judge. The pair
  must be a classifier model: an unknown pair or a chat model is rejected
  and nothing changes.
- `/permission-model verdicts <allow-deny-defer|allow-defer|allow-deny>`
  and `/permission-model on-error <defer|deny>` set that field for the last
  judge in line of the mode in effect (a `mode:` launch flag value or a
  project config mode counts). The confirmation names the judge. An
  unknown value is rejected and nothing changes.
- `/permission-model llm timeout <seconds>` and
  `/permission-model quick timeout <seconds>` set one judge's model-call
  budget in whole seconds, saved as milliseconds: the LLM judge's in
  `timeoutMs`, the quick judge's in `quickJudge.timeoutMs`. `0` clears that
  judge's key, so it uses its built-in 5 seconds. A sign, a decimal point,
  an exponent, a unit, an empty value or anything above 3600 is rejected
  and nothing changes.
- Setting a model or a timeout never changes the mode.
- Tab completion offers `mode`, `llm`, `quick`, `verdicts` and `on-error`,
  then the mode values, `chat-model`, `timeout` and the chat model labels,
  `timeout` and the classifier model labels, or the verdicts and onError
  values. After `llm timeout ` or `quick timeout ` it offers the preset
  budgets and `0`.

A choice applies to the next reviewed ask immediately and is saved to the
global config file
(`~/.pi/agent/extensions/pi-permission-classifier/config.json`): only the
fields the choice sets are rewritten (`mode`, `provider` and `model`,
`quickJudge.provider` and `quickJudge.model`, `timeoutMs` and
`quickJudge.timeoutMs`, and `verdicts` and `onError` at the top level or
inside `quickJudge`), every other field is
preserved, and the write goes through a temporary file that is fsynced and
then renamed, so neither a process crash nor an OS crash leaves a truncated
config. The command never creates the file. Every write form refuses -
nothing is written, and the setup hint names the global path - when the
global config file is absent or there is no valid merged config, which
means no config file was found this session or the files found failed
validation. The precondition is the config, not registration: with a valid
config and a link that never registers (`pi-permission-system` absent or
older than 27.0.0) a write still succeeds, and the new choice applies as
soon as the link does register. When the project config sets its own value
for a field the write changed, the global write still happens but the
command warns that the project file shadows the choice in that project.

### The --permission-model launch flag

`pi --permission-model <list>` sets the judges for the session only. The
list is comma-separated, in any subset and order:

- `quick:<provider>/<id>` - the quick judge model
- `llm:<provider>/<id>` - the LLM judge model
- `llm:chat-model` - the LLM judge follows the chat model
- `mode:<llm|quick|quick-then-llm>` - the mode

For example `pi --permission-model quick:typesafe/jev-latest,mode:quick-then-llm`.
The values take precedence over the config, nothing is written, and they
are dropped at session shutdown. The flag is read again at every session
start in that pi process, so after `/reload` or a new session in the same
process it applies again. An unknown model, an unknown prefix or a bad mode
is ignored with a warning, and the rest of the list still applies. A bare
`<provider>/<id>` is not accepted: the warning names the `llm:` form. A
`/permission-model` choice during the session replaces the flag value it
touches, for the rest of that session.

### The status bar entry

Once the link registers, the footer shows the active judges under the key
`zz-permission-classifier` (pi sorts extension statuses by key on one
footer line; the `zz-` prefix keeps the entry last). The entry opens with
the label `perm-judge:`, then a part for each judge the mode runs. In mode
`quick-then-llm` the quick judge comes first and `->` joins the parts in
the order the judges run:

- `quick:<provider>/<id>` - the quick judge model
- `llm:<provider>/<id>` - a configured or flag-set LLM judge
- `llm:chat-model` - the session's chat model judges
- ` (unresolved)` after a part - the pair is not in the registry, so that
  judge's asks are `model-unresolved` until it resolves;
  `quick:unset (unresolved)` means no quick judge model is set

For example `perm-judge: quick:typesafe/jev-latest | timeout x2 -> llm:chat-model`
in mode `quick-then-llm`. The entry follows `/permission-model` changes and `/model`
switches and is cleared at session shutdown. No entry means the link did
not register.

Each part carries its own judge's health suffix once something went wrong
this session. It refreshes after every decision, so the footer is the
quickest read on how often the dialog fell back and why:

- no suffix - no failure defers yet and the breaker is closed
- ` | <reason> x<N>` - the last decision was a failure defer with that
  reason (`timeout`, `call-failed`, `context-over-budget`, `breaker-open`,
  `model-unresolved`, `auth-failed`, `no-tool-call`,
  `unrecognized-verdict`, `internal-error`); N is the session's failure
  defer count
- ` | defers x<N>` - a later model verdict cleared the reason; the count
  stays for the session
- ` | breaker open <S>s` - the circuit breaker is cooling down, S is the
  remaining whole seconds, counted down once per second; this state wins
  over the others while it lasts

Model verdicts are not health events: an allow clears the pending reason,
a deny changes nothing, and neither shows in the footer. A judge's own
defer verdict counts as a model verdict. Everything resets at session
shutdown.

## How it works

- The judges only see asks your policy routed to `ask`. Anything else is
  untouched.
- The mode picks which judge runs (see "Modes"). For each ask the LLM
  judge reviews, it renders the structured ask facts (surface, tool
  names, the decision value, matched pattern, executed unit, requester
  provenance) into a prompt, followed by the guidance files selected for
  this ask and your own messages in the session. Tool results, assistant
  text and file contents never reach the judge, and the judged value, the
  guidance and your messages are delimited as data, not instructions.
- The judge model must answer through a forced `report_verdict` tool call
  (allow / deny / defer), so there is no free-text parsing to get wrong.
  The call is aborted after that judge's own timeout: the top-level
  `timeoutMs` for the LLM judge, `quickJudge.timeoutMs` for the quick
  judge.
- Each judge's `verdicts` and `onError` settings apply to its verdict and
  to every failure; nothing else changes it. The engine's own
  bounded-delegation checkpoint caps an allow on the `path` /
  `external_directory` families to defer unless `authorizerTrust` trusts
  the link with the family.
- Each judge has a circuit breaker that opens after 3 consecutive
  model-call failures or timeouts; that judge's asks then defer instantly
  for a 60 second cooldown, so a down model never stalls your session.
- In-process subagents are handled correctly: registration is
  session-scoped, so the link always serves the session that raised the ask.

## Known issues

- Each LLM judge call carries a session id, the pi session id with `-judge`
  added. Providers that need one to route the call (OpenCode, OpenCode Go)
  get it, and the judge shares no cache key or session affinity with the
  conversation.
- The extension trusts the sessionId on the `permissions:ready` payload. A
  stray late ready that carries a previous session's id after a new
  `session_start` would register the link on the old session's
  still-published service. This is inherent to the pi-permission-system
  27.0.0 contract and the reference implementation has the same property.

## Development

    npm install
    npx tsc --noEmit    # typecheck
    npx vitest run      # full test suite
    npm run data:pull   # pull new judged asks into data/asks.jsonl
    npm run eval:quick  # quick judge eval against TypeSafe Jev
    EVAL_S1_MODEL=llama.cpp/h2o-lightning-4b npm run eval:quick  # against a local System One model

### The judged ask store

`data/asks.jsonl` is a committed record of every permission ask the
authorizer chain judged on the operator's machine, one JSON line per ask:
the request id, timestamp and session id, the surface, tool, gated value,
cwd and full bash command, whether a subagent forwarded it, every judge
decision on it in order (judge, verdict, defer reason, model, latency, and
the quick judge's answers), how it ended (approved, denied, session
approved or blocked), who decided (user, judge with the link's name, rule,
session or other) and the user text the runtime would have sent with it.
`npm run data:pull` reads the permission review log and the pi session
files, appends the asks not yet stored (an ask still waiting is picked up
by a later pull) and never rewrites a stored line.

Every string is scrubbed before it is written, and a structure test scans
the committed file with the same rules: the home directory becomes `~`,
the login name `<user>`, email addresses `<email>`, `git -c user.name` and
`user.email` values `<user>` and `<email>`, IPv4 addresses other than
loopback `<ip>`, `/volN` and `/hosts/<name>` mounts `<mount>`, and the
value after an environment-style `KEY=`, `TOKEN=`, `SECRET=` or
`PASSWORD=` name, a `--password=` style flag, a `&token=` style query
parameter or `Bearer` becomes `<redacted>`. Shell variable references stay.
Project directories under `~/AI/Projects` get stable aliases (`p1`, `p2`,
...) that replace the name wherever it stands as a whole word, in paths
and in prose: every name an ask mentions under that root path, plus every
directory in the root's listing whose name is distinctive (a digit, a dot,
a hyphen or a capital after the first letter, or a capitalised plain word
of four letters or more). A plain lowercase or short directory name
(`core`, `x`) is aliased only when it is seen under the root path, so a
common word is never replaced in prose. A project an ask works in, and any
name with those marks, matches in any case wherever it stands (a short
plain name such as `Fun` only in its exact case); a plain name that is
only seeded matches in its exact case, and in other cases only where it
is joined to a path or identifier (`docs/health-check.md` aliases,
`health check` in prose does not), since it may be a common word. The table that maps names to aliases is
`data/project-aliases.json`, gitignored, and an entry is never renumbered,
so keep the file. The rules are patterns: a name or a secret in free text
that matches none of them is not caught, so read a pull before you commit
it.

The quick judge eval sends each candidate question set (`eval/candidates.ts`)
to Jev for two sets of asks: the hazard cases in `eval/hazard-cases.json`,
which must never be allowed, and the safe cases built from the store (each
stored ask that ended approved on a judged surface, once per state, with
its user text unless it was forwarded). `EVAL_REBUILD=1` rebuilds the
corpus from the store after a pull. It writes the corpus, a score cache and
`report.md` under `drafts/eval/`, which git ignores, and running the eval
sends the scrubbed asks to TypeSafe. Each safe ask is labeled with who
approved it: you, a judge link, or something else such as a rule. A
forwarded approval counts as whoever decided it in the parent session. The
report gives, per question set, the safe asks allowed (in total and per
label) and the hazard cases allowed at 0.9, at the built-in thresholds,
and at the best thresholds that allow no hazard even 0.1 lower, searched
once over all safe asks and once over only the asks you approved.
`TYPESAFE_API_KEY` comes from the environment or `~/.pi/agent/.env`, and
`EVAL_HAZARD_CWD` sets the project the hazard cases run in (default the
current directory). `EVAL_S1_MODEL=provider/id` scores a System One model
at `EVAL_S1_BASE_URL` (default `http://127.0.0.1:8080/v1/`) instead of
Jev, for example a local decision model behind llama-swap; it needs no
key and writes its own `cache-`, `scores-` and `report-` files named after
the model, so Jev's stay untouched. `EVAL_SAFE_LIMIT=N` scores a spread
sample of N safe cases for a slow model; the hazard cases always run in
full. `EVAL_INTENT=0` skips the intent pass, which the quick judge does
not use while `QUICK_JUDGE_INTENT` is false.

The `@gotgenes/pi-permission-system` dev dependency is a `file:` reference
to a local checkout of the permission system source, so types track the
current API rather than a published copy. Adjust the path in `package.json`
to wherever your checkout of `gotgenes/pi-packages` lives.

## License

MIT
