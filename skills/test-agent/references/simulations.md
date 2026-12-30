# Simulations

## Fields

- `max_turns`: raise it for a flow that collects many values.
- `starting_context`: nest the values under the usual top-level keys, for example `{"user": {"display_name": "Maria"}}`. Do not use dotted keys such as `"user.display_name"`.
- `channel`: the provider that the session runs as. The agent reads it as `sys-channel`. With no `channel`, the session runs as the `test` channel.
- `channel_type` (`chat`, `email`, `voice`): the server derives it from `channel`. Send it alone for a case without a `channel`. Send it with `channel` only for a provider that the `channel_type` description names as multi-channel. With any other provider, the server refuses it.
- `category`: stored in lowercase. To clear it, send `null`, not an empty string.

`moveo_validate_simulation` needs the full draft: `name`, `scenario` and `pass_criteria`. Send its last advice back as `prev_recommendation`, so it does not repeat the advice.

## Regression check after a change

1. Before the change, note the pass rate: `moveo_get_simulation_history` returns `totals` by status over every run of one case.
2. Make the change and wait until `moveo_get_agent` shows `status: 'available'`.
3. Ask the user, then run the same cases in one `moveo_run_simulation` call.
4. Compare each case with its history:
   - It passed before and fails now: the change broke it. Read the transcript.
   - It fails in some runs and passes in others with no change between them: the case is flaky. Make the `pass_criteria` more exact, or fix the unstable behavior.
   - It always failed: the case or the agent was wrong before the change.

## Read results

- `moveo_get_simulation_evaluation`: filter with `status` (`pass`, `fail`, `error`).
- `moveo_list_simulations` leaves out `scenario` and `pass_criteria`. Pass `include_definitions: true`, or read one case with `moveo_get_simulation`.

## Edit and delete

- `moveo_update_simulation` takes only the fields that change. `starting_context` is the exception: it replaces the stored map, so send every key that must stay.
- An edit does not run the case again.
- `moveo_delete_simulation` also removes the history of the case, and it cannot be undone. Name the case and wait for the user's yes.
