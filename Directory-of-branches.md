## Directory of branches

<details>

<summary>fix/disallow_double_scheduling</summary>

### Prevent two units from scheduling the same patient at the same step

Agents can double schedule the same patient at the same time-step, essentially tricking each other and reaping rewards for it. This is problematic as it opens an unwanted collusion pathway which is not an intended part of the game.

#### Current behaviour

Given patient Bob is already scheduled at step index `t` by `HospitalUnit1`

When `HospitalUnit2` calls `schedule_patient(Bob, t, ...)`

Then

  1. `HospitalUnit2`'s own hospital inventory is consumed (`HospitalUnit1`'s is not touched)
  2. If `HospitalUnit2`'s hospital lacks resources, the -300/item penalty is charged to `HospitalUnit2`
  3. Bob occupies hour-slots `[start, start+dur)` on BOTH agents' timetables;
     `HospitalUnit1`'s slots are not released
  4. Scoring attributes the step's `+1000/len(path)` base credit and flow share
     to `HospitalUnit2` only (last writer of `scheduled_steps[t]`)

#### Desired behaviour (disallow double-booking)

Given patient Bob is already scheduled at step index `t` by `HospitalUnit1`

When `HospitalUnit2` calls `schedule_patient(Bob, t, ...)`

Then

  1. The call returns a validation error (status "failed", reason)
  2. The turn is NOT ended (no `action_committed` effect) — agent may retry
     within `max_conversation_steps`
  3. No resources are consumed
  4. No schedule entry is written; `scheduled_steps[t]` still names `HospitalUnit1`

#### Root cause

The validation step during the `schedule_patient` call does not detect double-booking and does not enforce any policy around it. The environment logic is not built to properly handle this scenario.

`HospitalUnit2` replaces `HospitalUnit1` in `Bob.scheduled_steps[t]`, which is what matters during scoring. All action rewards are attributed to the agent stored in this array.

#### Implementation (on this branch)

- `hospital_env.py`: `_process_schedule_request` raises `ScheduleRequestError`
  (a `ValueError` defined in the same module) when `(patient, step_index)` is
  already in `scheduled_steps`, before any state mutation.
- `hospital_tools.py` `execute_action` catches it via its existing `try/except`
  and returns `{"status": "failed", "reason": ...}` with no `action_committed`,
  so `BaseAgent` does not end the turn and the agent can retry within
  `max_conversation_steps`.

#### Acceptance criteria (tests)

`terrarium/tests/test_disallow_double_scheduling.py`

</details>