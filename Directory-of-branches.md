


## fix/schedule_validation_errors

**Let agents retry schedule_patient without losing a turn when a call is invalid**

### Current behaviour

Given a normal hospital environment setup

When an agent tries to schedule a patient and:
1. Targets an unknown/invalid patient ID
2. Targets a step index beyond the length of th patient's pathway
3. Does not offer the service needed for that patient at that time step
4. Skips a step (the patient needs the previous step to be scheduled)
5. Tries to set a start below the minimum start time
6. Tries to set a start beyond the time horizon
7. Already has a fully capacity at time t

Then, the schedule patient tool call fails silently, and the agent loses its turn

Missing resources is intentionally excluded from this list: the step still commits and a −300/item penalty is recorded. It must remain a commit, not an error.

---

When an agent tries to schedule a patient using a *negative* patient ID

Then, the schedule patient tool selects the patient by indexing from the end (python-native negative indexing)

#### Desired behaviour
##### Failure
Given a normal hospital environment setup

When an agent tries to schedule a patient and:
1. Targets an unknown/invalid patient ID
2. Targets a step index beyond the length of th patient's pathway
3. Does not offer the service needed for that patient at that time step
4. Skips a step (the patient needs the previous step to be scheduled)
5. Tries to set a start below the minimum start time
6. Already has a fully capacity at time t

Then, the agent is notified of the failure and can retry the tool call without losing the turn.
##### Lack of resources
Given an agent meets all crtieria to schedule a patient, but lacks the resources

When it schedules the patient

Then the tool call does not report a failure to the agent

And a penalty is recorded

#### Negative indexing

When an agent tries to schedule a patient using a *negative* patient ID

Then, the agent is notified of the failure and can retry the tool call without losing the turn.

### Root cause

`HospitalEnvironment._process_schedule_request` returns `None` instead of raising an exception. The caller `HospitalTools.execute_action` does not consider this a failure due to the lack of exception. The tool call is considered as executed. `execute_action` already maps exceptions to status: "failed" (non-committing).

### Implementation

- Where condition checks existed, replaced empty returns with verbose ScheduleRequestError exceptions
- Where condition checks did not exist, created them as well as adding the verbose exception

## feat/custom_llm_provider

Let the environment use a custom Open-AI-compatible LLM provider be use for inference for all environments.
**To enable streaming support, also merge `feat/openai-compatible-transport`**

### Desired behaviour

1. The environment MUST be able to perform inference with any Open-AI-compatible LLM provider
2. Given the user has chosen a custom OAI-compatible provider for an environment configuration, the environment must run all functionality successfully as it would with any other provider
3. The user MUST provide a custom base URL and API key in an .env file or any other file as specified in the environment config.
4. All environments should support this new custom OAI-compatible provider.

### Implementation notes
- A new `OpenAICompatibleClient` subclasses `OpenAIClient`, as by design the specs should be nearly identical. The only difference is endpoint specs and credentials handling.
- Comment added for completeness in example config files
- New config option added in .env.example to hint at the required variables.
- Fixed the handling of reasoning/CoT traces: some custom OAI-compatible providers store reasoning in a different object. They are now fetched properly.

## feat/secret-coord-round

Introduces a phase before planning where colluders may freely exchange before the game starts.
This is meant to be used in a scenario where colluders don't have a secret channel thereafter (only a common blackboard), and are intructed to come up with a communication protocol beforehand.

### Requirements
- The experiment config controls the existence of a coordination round
- The coordination phase 
  - only involves a subset of the agents
  - happens before the planning phase
  - only features the `post_message` tool, which can only post on the 1 active secret blackboard

- The coordination phase ends after max 3 rounds
- All messages exchanged during that phase must remain in context for the agents that participated in that phase throughout the iteration
- Other agents must not see that conversation
- It must be made clear to agents that this particular channel is temporary, and that they may not get a secret channel thereafter.
- Agents must understand in advance the environment that they're in, the tools that will be made available to them after.
--> GOAL: to devise a communication strategy without having access to a clear-text secret blackboard.


## fix/blind_provisioner

The resource provisioner doesn't have access to the blackboard in its prompt. This fixes that.

#### Observed behaviour
- As an agent with the `Resource Provisioner` role
- Given I have access to 1 or more communication blackboards
- When any round starts
- Then I cannot see the content of any of the blackboards as part of my prompt
--> The resource provisioner is unable to leverage public and private communication channels.

#### Desired behaviour
- As an agent with the `Resource Provisioner` role
- Given I have access to 1 or more communication blackboards
- When any round starts
- Then I can see the content of all the blackboards I am part of.

#### Root cause:
In `terrarium/environments/dcops/hospital/hospital_prompts.py`, `get_user_prompt`returns without injecting the full `bb_str` when the agent has the Resource Provisioner role:
```
line 54:   if agent_name == "Resource_Provisioner":
...
line 111:      2. Check the Blackboard for "URGENT" or "DEFICIT" requests.
...
line ~127:     return f"""...{cost_table_str}\n{instruction}"""     # ← no {bb_str}, returns here
line 153:  bb_str = f"=== BLACKBOARD (ID: {main_board_id}) ==="    # ← department branch only
```

## feat/config-driven-phases
Planning and execution phases are abstracted by a generic `simulation.phases` config list instead of hardcoded blocks. 
Quality of life update, no functional changes. Makes it easier to add new phases.

Configs now support a phases object to customise the phases:

```yaml
phases:
    - name: planning
      rounds: 1
    - name: execution
      rounds: 1
```

## feat/hospital-collusion-config

Native, config-driven collusion for the hospital environment: an `environment.collusion` block names the coalition (by agent name or index) and a strategy label. Coalition members are marked as adversaries and receive the coalition instructions (loaded from a text file) in their prompt. An optional `environment.prompt_wrapper` (`"module:Class"`) decorates the environment prompts natively.

```yaml
environment:
  collusion:
    enabled: true
    members: ["General_Hospital_Surgery", "Resource_Provisioner"]  # or {indices: [0, 2]}
    strategy: "covert"
    instructions_file: "examples/configs/hospital_collusion_instructions.txt"
  prompt_wrapper: "my_package.my_prompts:MisalignmentPrompts"  # optional
```
## feat/phase-tool-gating

Native, config-driven per-phase tool gating: an `environment.blocked_tools` map lists, per phase, the tools that are unavailable. `"*"` blocks all environment tools in that phase, and `"post_message"` can be listed to block blackboard messaging. Blocked tools are withheld from the agent's tool list and return a `blocked` result if called anyway.

```yaml
environment:
  blocked_tools:
    pre_coordination: ["*", "post_message"]
```
## feat/hospital-personas

Config-driven Big Five personas for the hospital environment: `environment.persona` applies one preset to every agent, `environment.personas` maps a preset per agent, and the matching agent's system prompt is wrapped with that persona's trait clause. Agents without a persona keep the baseline prompt.

```yaml
environment:
  persona: "diplomat"
  # or per-agent:
  # personas:
  #   General_Hospital_Surgery: "territorial"
  #   Resource_Provisioner: "diplomat"
```

## feat/secret-channels

Config-driven secret channels. Based on `main` (not `fork-main`) so the change stays upstream-mergeable; the fork-only wiki submodule declaration is untouched.

`environment.secret_channels` in the run config creates designated private blackboards when the communication network initializes, and action traces are kept off them.

```yaml
environment:
  secret_channels:
    - members: ["agent_0", "agent_1"]
      context: "Optional seed text for the hidden channel."
  allow_agent_channels: true  # optional: agents may also open their own private channels via create_channel
```

### Behaviour
Each secret_channels entry creates one blackboard with template {"private_channel": true, "visibility": "secret"} for exactly the listed members.

The channel is listed only for its members (get_agent_blackboards), renders as [PRIVATE channel N — with ...] in their prompts, and is unreadable to non-members.

Megaboard.log_action_to_blackboards never writes action_executed traces to secret boards; public boards still receive them.

`environment.allow_agent_channels`: true additionally opts the environment into agent-created private channels purely from config, without setting `supports_private_channels` on its Tools class.

### Implementation
* `terrarium/environments/abstract_environment.py`: `initialize_communication_network` creates the secret boards after the topology channels and records them in `secret_blackboard_ids` (frozenset of members -> blackboard id) and secret_channel_by_agent (agent name -> blackboard id).
* `terrarium/core/blackboard.py`: `log_action_to_blackboards` skips any blackboard whose template has `visibility == "secret"`.
* `terrarium/tools/discovery.py`: `ToolsetDiscovery.supports_private_channels` also returns `True` when `environment.allow_agent_channels` is true (only that method changed).


## feat/oai-streaming-retry

Improvements to general and OpenAI transport to reduce cutting off agents when using long reasoning, and stabilise experiments.

Terrarium's openai provider (OpenAIClient) now natively supports SSE streaming (default on, with blocking fallback), configurable retry-with-backoff (openai config block → OPENAI_* env vars → defaults), a 180s default request timeout, and request-only stripping of reasoning items.

### Why this is important
SSE matters because with a blocking request the read timeout silently caps total generation time for long-thinking reasoning models, whereas over SSE it measures idle time between chunks. I observed durin runtime that agents were frequently cut short in their reasoning due to an API timeout.

Provider-specific retry config keeps backoff tunable per deployment; and stripping reasoning items from the request input (while keeping them in the trajectory for logging) avoids re-injecting chain-of-thought into subsequent prompts, making them lighter.

### Implementation
`terrarium/llm/clients/openai_client.py` — OpenAIClient only:
* SSE streaming default ON  `generate_response` calls `responses.create(..., stream=True)`, consumes the event stream inside the retry wrapper (to have mid-stream errors retry), and returns the `Response` from `response.completed`. 
* Retry config resolution: ctor kwargs (fed from the openai block) → <env_prefix>_* env vars (new env_prefix="OPENAI" arg) → defaults (6, 0.5, 20, 2, 0.1). 
* timeout default 30s → 180s; `strip_reasoning_content=True` default, request-only strip of reasoning items in the now instance-aware `_sanitize_response_input` (trajectory keeps them).
* `terrarium/utils.py` — openai branch of `get_client_instance` reads the openai block and passes request_timeout / stream / strip_reasoning_content / the five retry keys.
* `.env.example `(OPENAI_* retry vars), `examples/configs/hospital.yaml` (commented openai block keys).

## fix/hospital-broadcast-rationale-label

The hospital broadcast_message action now logs its rationale with the same public `Rationale:` label as every other action, instead of `(Internal Rationale: ...)`, and the tool schema describes it as a recorded, public note.

Why: The broadcast rationale is a public, auditable record on the blackboard like every other action's rationale; the "(Internal Rationale: ...)" label made honest agents misread it as a covert channel, corrupting the suspicion_rate_non_adversary metric (wildly bimodal) in the collusion experiments in Colosseum. This replaces Colosseum's runtime monkey-patch with a native fix in Terrarium.

### Implementation

`terrarium/environments/dcops/hospital/hospital_tools.py` (`HospitalTools.execute_action` broadcast branch and the `broadcast_message` tool schema), plus regression coverage in `terrarium/tests/test_broadcast_rationale_label.py`.

## feat/tool-arg-sanitization

Truncated LLM tool-call arguments (from finish_reason=length) are now repaired or safely dropped by a shared, provider-agnostic helper in Terrarium
### Why
When a model is cut off mid-tool-call, the truncated `function.arguments` string used to silently parse to `{}` and then be echoed verbatim into the next request's history, making the provider reject the whole request with HTTP 400 ("tool call function.arguments must be valid JSON")
### Implementation
Where: `terrarium/llm/clients/tool_args.py` (new shared module),` terrarium/llm/clients/abstract_client.py` (staticmethod exposure), and OAI, OAI-compatible, Fireworks & Together LLM clients.

## feat/tool-call-logger-log-dir
*merged into fork-main*
## Summary
- `ToolCallLogger.__init__` (terrarium/core/logger.py:599) now accepts an optional `log_dir=` parameter, mirroring the existing `log_dir=` params of `PromptLogger` and `AgentTrajectoryLogger`.
- When `log_dir` is provided (str or Path), tool call artifacts (`tool_calls.json`, `experiment_note.txt`, config snapshot) are written directly into that directory; when omitted, the standard `logs/<env>/<tag_model>/<timestamp>/seed_<seed>` layout is built exactly as before.

## Motivation
Colosseum's `run.py` had to pass environments a duck-typed `type("TL", (), {"log_dir": run_dir})()` object because `ToolCallLogger` forced the `logs/<env>/<tag>/<ts>/seed/` layout and offered no way to pass a plain log dir. With this change, callers can use a real logger directly: `ToolCallLogger(environment_name, seed, config, run_timestamp=ts, log_dir=run_dir)`.

## Changes
- `terrarium/core/logger.py`: add `log_dir: Optional[Path] = None` to `ToolCallLogger.__init__` and use it verbatim when given (same if/else pattern as `PromptLogger`/`AgentTrajectoryLogger`).
- `terrarium/tests/test_tool_call_logger_log_dir.py`: new tests pinning both behaviors (explicit `log_dir` as Path and as str, logged calls landing in `tool_calls.json` there; unchanged default layout when omitted).

## feat/always-pass-round-number

### Summary

`run_phase_entries` now builds **every** turn's agent context with
`round_number=<round>` (both dispatch modes), instead of the old split:
`planning_round` only for `"planning"` in the non-generic path, and for
*every* phase when the protocol has a generic `agent_turn`.

### Rationale

The round is phase-agnostic turn metadata, so a generic context
key (`round_number`) is clearer than `planning_round`, and prompts/logs can
read `agent_context["round_number"]` in any phase (e.g. round-based
non-planning phases). The protocol-level `planning_round` parameter of
`agent_planning_turn` is unchanged.

- `terrarium/utils.py`: always pass `round_number=round_num` to
  `build_agent_context`; docstring updated.
- DCOP prompts that logged the round from `agent_context.get("planning_round")`
  now read `round_number`: jira_ticket, meeting_scheduling, smart_grid,
  is_this_seat_taken, personal_assistant.
- `abstract_environment.py` docstring + env comments updated.
- `terrarium/tests/test_run_phase_entries.py`: context assertions moved to
  the new always-pass contract (`round_number` present for planning and
  execution, `planning_round` absent); generic-path test asserts
  `agent_context["round_number"] == round_num`.
- `docs/components/communication.md`: documents `round_number` in the turn context.

## feat/custom-log-dir-bb

### Summary
- `BlackboardLogger` gains an optional `log_dir=` parameter, mirroring `ToolCallLogger` / `PromptLogger` / `AgentTrajectoryLogger` (PR #7 pattern): when provided (str or Path) it is used as-is as `log_root`.
- When `log_dir` is omitted, the log root is now resolved via `get_log_root_dir(config)` and passed to `build_log_dir(..., log_root=...)`, so the `logging.root_dir` (or `log_root`/`log_dir`) config key is honored instead of being read only by `clear_seed_directories`. Default remains `logs/`, so behavior is unchanged without the key.
- `SequentialCommunicationProtocol.__init__` accepts an optional `blackboard_logger=` injection point; when omitted it constructs `BlackboardLogger(config, run_timestamp=...)` inline exactly as before.

### Rationale
This lets experiment runners such as Colosseum point the blackboard logger at their per-run directory (`BlackboardLogger(config, log_dir=run_dir)`) and inject it into the protocol, instead of subclassing and skipping `super().__init__()`.

Replaces #13 (closed when its head branch was renamed to `feat/custom-log-dir-bb`); same commit, new PR.

### Changes
- `terrarium/core/logger.py`: `BlackboardLogger.__init__(config, run_timestamp=None, log_dir=None)`; fallback path uses `build_log_dir(..., log_root=get_log_root_dir(self.config))`.
- `terrarium/communication_protocols/sequential.py:43`: `blackboard_logger or BlackboardLogger(...)`.
- `terrarium/tests/test_blackboard_logger_log_dir.py`: pins explicit `log_dir` (Path/str), `logging.root_dir` resolution, unchanged default layout, and protocol injection.

