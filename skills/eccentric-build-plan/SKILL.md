---
name: eccentric-build-plan
description: Create, inspect, revise, or propose changes to Eccentric training plans, workouts, exercises, sets, progression rules, equipment, Kaatsu conditions, and custom Voltra curves. Use when a user asks to build a program, change their split, adjust exercises or prescriptions, or prepare coach-to-athlete plan changes. Do not use for logging completed workouts.
---

# Build an Eccentric Plan

Build from the user's actual Eccentric library and current plan version. Preserve intent and make writes deliberate.

## Inspect first

1. Call `whoami`; use `list_accounts` when account choice is unclear.
2. Call `list_plans`, then `get_plan` for the plan being discussed.
3. Call `list_exercises` and `list_equipment` before choosing movements, equipment, modes, or conditions.
4. Use `get_movement_demo` when execution details affect exercise selection. Clearly distinguish verified guidance, generated guidance, real footage, and illustrations.
5. For custom Voltra curves, call `list_custom_curves` before saving or deleting one.

## Choose the write path

- Use `create_plan`, `rename_plan`, `add_workout`, and `rename_workout` for plan structure.
- Prefer `bulk_add_planned_sets`, `bulk_delete_planned_sets`, and `bulk_reorder_planned_sets` for coordinated edits. Use IDs from one fresh `get_plan` result.
- Use `edit_planned_set` for a focused partial change. Send only changed fields.
- Use `create_exercise` only when the exercise library lacks the needed movement.
- For a coach suggesting changes to an athlete, prefer `propose_plan_changes` so the athlete can review them. Inspect existing proposals first with `list_proposals`.

## Safety and confirmation

Before changing data, summarize the intended change and obtain confirmation unless the user explicitly asked for that exact write in the current message. Always confirm before archiving a plan, deleting sets or a custom curve, replacing a custom curve, or responding to a proposal on the owner's behalf.

After any write, re-read the affected plan or curve list and report the confirmed result. If a plan changed concurrently, fetch the current plan and explain the conflict instead of retrying blindly.

Treat training advice as a recommendation, not medical care. State assumptions, keep load and progression changes conservative when history is sparse, and never claim a recovery signal caused an outcome.
