---
name: eccentric-manage-workouts
description: Manage Eccentric workout execution and scheduling. Use to view upcoming workouts, schedule or unschedule training, log completed sessions, import Voltra CSV data, resolve imported workout matches, edit session details, reopen a session for import, add review comments, or record body measurements. Do not use for plan design or trend analysis.
---

# Manage Eccentric Workouts

Use the Eccentric MCP tools to manage the user's training record without inventing missing values.

## Start with context

1. Call `whoami`; use `list_accounts` if account choice is unclear.
2. For scheduling, call `list_schedule` and `list_plans`, then `get_plan` to resolve the intended workout.
3. For session work, call `list_sessions` or `list_pending_reconciles`, then fetch the relevant detail.

## Scheduling

- Use `schedule_workout` for one date and `schedule_recurring` for a weekly series.
- Preserve the user's timezone. If a time is given without a timezone and it cannot be inferred safely, ask.
- Before `unschedule_workout`, identify the exact entry and confirm unless the user explicitly requested its removal.

## Logging and Voltra import

- Use `log_session` only with values the user supplied or explicitly confirmed. Do not infer completed reps, load, RPE, or notes.
- Use `import_voltra` when the user supplies CSV content. Then call `get_reconcile`, explain uncertain or unmatched sets in plain language, and collect decisions before `resolve_reconcile`.
- Use `undo_reconcile` or `reopen_session_for_import` only after explaining the effect and confirming.
- After a write, call `get_session` or the relevant list tool to verify the saved result.

## Session maintenance

- Use `rename_session` and `update_session_details` for targeted edits.
- Use `add_comment` only when the user asked to post the comment.
- Treat `discard_session` and `delete_session` as destructive. State exactly which session will be removed, explain whether it is a draft or finalized session, and obtain confirmation immediately before the call.
- Record bodyweight with `log_bodyweight` and circumference or body-fat measurements with `log_body_composition` only when the user explicitly asks and has access to private recovery data.

Use plain training language in user-facing responses. Do not expose internal status names, capability keys, database terminology, or record IDs unless an ID is necessary to disambiguate an action.
