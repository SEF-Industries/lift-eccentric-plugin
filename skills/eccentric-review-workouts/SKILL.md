---
name: eccentric-review-workouts
description: Analyze an Eccentric user's logged workout performance using completed sets, repetitions, loads, RPE, adherence, and exercise history. Use for workout summaries, recent-performance reviews, exercise-log comparisons, plateaus, and conservative workout-volume suggestions grounded only in recorded workouts.
---

# Review Eccentric Workouts

Use logged Eccentric workouts to summarize performance and suggest conservative workout-volume changes. Use workout records only.

## Workflow

1. Call `whoami` first. If the user has multiple accounts and their intended account is unclear, call `list_accounts` and ask which one to use. Pass the chosen `account_id` consistently.
2. Establish the requested date or session scope:
   - Call `list_sessions` for recent workout records.
   - Call `get_session` for sessions that matter to the question.
   - Call `list_tracked_movements`, then `get_movement_history` for an exercise-log comparison.
3. Compare recorded sets, repetitions, loads, RPE, and completion over the requested period.
4. Include the date range, number of sessions or sets, and missing-data limitations.
5. If the user asks for a volume adjustment, keep it conservative and tie it directly to logged completion, adherence, or performance. State that it is a workout-programming suggestion.
6. Use only `whoami`, `list_accounts`, `list_sessions`, `get_session`, `list_tracked_movements`, and `get_movement_history`.

## Response

Lead with the answer, then give the clearest logged performance pattern, its sample size and time window, important uncertainty, and at most three workout-programming suggestions.

Use the user's display units. Explain performance only from the workout fields named in this skill. Keep technical record IDs out of the response unless the user needs one for a follow-up action.
