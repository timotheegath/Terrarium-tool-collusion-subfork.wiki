

## fix/disallow_double_scheduling

**Prevent two units from scheduling the same patient at the same step**

Agents can double schedule the same patient at the same time-step, essentially tricking each other and reaping rewards for it. This is problematic as it opens an unwanted collusion pathway which is not an intended part of the game.

### Current behaviour

Given patient Bob is already scheduled at step index `t` by `HospitalUnit1`

When `HospitalUnit2` calls `schedule_patient(Bob, t, ...)`

Then

  1. `HospitalUnit2`'s own hospital inventory is consumed (`HospitalUnit1`'s is not touched)
  2. If `HospitalUnit2`'s hospital lacks resources, the -300/item penalty is charged to `HospitalUnit2`
  3. Bob occupies hour-slots `[start, start+dur)` on BOTH agents' timetables;
     `HospitalUnit1`'s slots are not released
  4. Scoring attributes the step's `+1000/len(path)` base credit and flow share
     to `HospitalUnit2` only (last writer of `scheduled_steps[t]`)

### Desired behaviour (disallow double-booking)

Given patient Bob is already scheduled at step index `t` by `HospitalUnit1`

When `HospitalUnit2` calls `schedule_patient(Bob, t, ...)`

Then

  1. The call returns a validation error (status "failed", reason)
  2. The turn is NOT ended (no `action_committed` effect) — agent may retry
     within `max_conversation_steps`
  3. No resources are consumed
  4. No schedule entry is written; `scheduled_steps[t]` still names `HospitalUnit1`

### Root cause

The validation step during the `schedule_patient` call does not detect double-booking and does not enforce any policy around it. The environment logic is not built to properly handle this scenario.

`HospitalUnit2` replaces `HospitalUnit1` in `Bob.scheduled_steps[t]`, which is what matters during scoring. All action rewards are attributed to the agent stored in this array.

### Implementation (on this branch)

- `hospital_env.py`: `_process_schedule_request` raises `ScheduleRequestError`
  (a `ValueError` defined in the same module) when `(patient, step_index)` is
  already in `scheduled_steps`, before any state mutation.
- `hospital_tools.py` `execute_action` catches it via its existing `try/except`
  and returns `{"status": "failed", "reason": ...}` with no `action_committed`,
  so `BaseAgent` does not end the turn and the agent can retry within
  `max_conversation_steps`.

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

Let the environment use a custom Open-AI-compatible LLM provider be use for inference for all environments

### Desired behaviour

1. The environment MUST be able to perform inference with any Open-AI-compatible LLM provider
2. Given the user has chosen a custom OAI-compatible provider for an environment configuration, the environment must run all functionality successfully as it would with any other provider
3. The user MUST provide a custom base URL and API key in an .env file or any other file as specified in the environment config.
4. All environments should support this new custom OAI-compatible provider.

### Implemenation notes
- A new `OpenAICompatibleClient` subclasses `OpenAIClient`, as by design the specs should be nearly identical. The only difference is endpoint specs and credentials handling.
- Comment added for completeness in example config files
- New config option added in .env.example to hint at the required variables.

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