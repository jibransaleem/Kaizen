# Adaptive Multi-Goal Learning Planner Agent — Technical Build Doc

## 1. Product Summary

An agent that takes one or more user goals (with deadlines, time budgets, and constraints), decomposes each into sub-problems, builds a day-by-day plan, and **adaptively replans** based on daily check-ins — including arbitrating time across *multiple competing goals* running in parallel.

**Core differentiators (build these to make it more than a to-do app):**
- Multi-goal time arbitration ("borrow time from goal B when goal A slips")
- What-if simulator (drag a slider, see replanned timeline live)
- Micro-content generation per daily task (not just "study ML today")

---

## 2. Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Orchestration | LangGraph | Stateful, cyclic graphs — needed for daily loop + replanning |
| Persistence | `SqliteSaver` (not `InMemorySaver`) | Plans span weeks/months, must survive restarts |
| LLM (planning/reasoning) | Gemini 2.0 Flash | More reliable structured output than Groq for this use case |
| LLM (fast/cheap tasks) | Groq `llama-3.3-70b-versatile` | Use for low-stakes generation (e.g. daily motivational text), not structured extraction |
| Backend | FastAPI | Async endpoints, streaming daily updates |
| DB (user data, plans, check-ins) | SQLite → Postgres later | Start simple, matches SqliteSaver |
| Frontend | React/Next.js | Needed for "today" screen, timeline viz, what-if slider |
| Scheduling triggers | APScheduler or cron | Daily check-in prompts, weekly review triggers |

---

## 3. State Schema (LangGraph `State`)

```python
from typing import TypedDict, Literal
from datetime import date

class SubGoal(TypedDict):
    id: str
    parent_goal_id: str
    title: str                      # e.g. "ML fundamentals"
    current_level: int              # 1-5 self-rated mastery
    priority_score: float           # computed: deadline_proximity * importance * gap
    daily_budget_minutes: int
    status: Literal["active", "paused", "done"]

class DailyTask(TypedDict):
    date: date
    sub_goal_id: str
    title: str
    content: str                    # micro-generated explainer/questions
    mode: Literal["normal", "fast"]
    completed: bool
    effort_rating: int | None       # 1-5, filled at check-in
    confidence_rating: int | None   # 1-5

class Goal(TypedDict):
    id: str
    raw_input: str
    deadline: date | None
    max_hours_per_day: float
    sub_goals: list[SubGoal]

class PlannerState(TypedDict):
    user_id: str
    thread_id: str                  # one per user or per goal-set
    goals: list[Goal]
    daily_tasks: list[DailyTask]
    mode: Literal["normal", "fast"]
    last_checkin: dict
    replan_reason: str | None
```

---

## 4. Graph Structure (Nodes & Edges)

```
intake
  → decompose_goals
  → allocate_time_across_subgoals
  → plan_week
  → [daily loop]
       daily_checkin → adjust_plan → (loop back to daily_checkin, or exit at week end)
  → weekly_review
  → replan_week (loop back to plan_week)
```

### Node responsibilities

1. **intake** — parse raw goal text, ask clarifying questions if vague (implicit sub-goal detection). Output: structured `Goal` objects.
2. **decompose_goals** — split each goal into `SubGoal`s (e.g. "ML prep" → ML fundamentals, math refresher).
3. **allocate_time_across_subgoals** — the arbitration engine. Computes `priority_score` per sub-goal, splits `max_hours_per_day` across active sub-goals. This is your key differentiator — build it carefully.
4. **plan_week** — generates `DailyTask`s for the next 7 days per sub-goal, respecting prerequisite ordering (don't schedule "backprop" before "gradient descent").
5. **daily_checkin** — user reports done/partial/skipped + effort/confidence. Cheap tap UI, not free text.
6. **adjust_plan** — absorbs missed days into future days, flags if a sub-goal is falling behind pace.
7. **weekly_review** — summary of completed vs slipped, detects patterns (e.g. always missed Mondays).
8. **replan_week** — regenerates next week's plan using updated `current_level` and pace data.

**Fast mode logic**: triggered when `days_left < threshold` for a sub-goal (define threshold explicitly, e.g. `<7 days`). Fast mode selects top-2 tasks by `priority_score`, not a fixed count.

---

## 5. Persistence & Fault Tolerance (your current study area — apply directly here)

- Use `SqliteSaver` with `thread_id = f"user_{user_id}_goalset_{goalset_id}"`
- Wrap LLM-calling nodes (decompose, plan_week, replan_week) with `RetryPolicy` — these are the ones most likely to hit Groq's `tool_use_failed`
- On crash/restart: resume with `graph.invoke(None, config)` — critical for the daily loop since it runs unattended over weeks
- Checkpoint after every node, not just at loop boundaries, so a crash mid-daily-checkin doesn't lose the day's data

---

## 6. Feature Roadmap

### MVP (build first)
- [ ] Single user, 2–3 concurrent goals
- [ ] Goal intake with clarifying questions for vague input
- [ ] Decompose → allocate → plan_week (linear, no loop yet)
- [ ] Daily "today" screen — one task shown, not full plan
- [ ] Manual complete/skip check-in (no rating yet)
- [ ] Missed-day absorption logic
- [ ] SqliteSaver persistence + thread_id per user

### V2 (adaptive loop)
- [ ] Effort/confidence rating at check-in
- [ ] Mastery-level tracking per sub-goal (feeds pacing)
- [ ] Weekly review + auto-replan
- [ ] Fast mode with explicit critical-threshold definition
- [ ] Priority scoring formula for multi-goal arbitration
- [ ] "Why did the plan change" explanation shown to user (trust/transparency)

### V3 (differentiators)
- [ ] What-if simulator (slider → live replan preview)
- [ ] Auto-rebalance suggestions across goals ("borrow 20 min from English?")
- [ ] Micro-content generation per task (explainer + practice Qs, not just a title)
- [ ] Spaced repetition for topics needing retention
- [ ] Prerequisite-chain detection (auto-ordering)
- [ ] Calendar import for real time-budget awareness
- [ ] Streaks, progress bars, weekly recap notifications
- [ ] "5-minute version" of tasks for low-willpower days

---

## 7. Build Order (step-by-step)

1. **Define schemas** — `Goal`, `SubGoal`, `DailyTask`, `PlannerState` (section 3)
2. **Build `intake` + `decompose_goals` nodes** — test with your own example inputs (ML+DSA prep) first, no LangGraph yet, just functions
3. **Wire into LangGraph** — linear graph: intake → decompose → allocate → plan_week. Add `SqliteSaver`.
4. **Add `RetryPolicy`** to LLM nodes, deliberately test Groq failure cases you've already seen (`tool_use_failed`)
5. **Build FastAPI endpoints** — `/goals` (create), `/today` (get today's task), `/checkin` (submit)
6. **Build minimal frontend** — just the "today" screen first, nothing else
7. **Add the daily loop** — `daily_checkin → adjust_plan` as a cycle with conditional edge (exit after 7 days → weekly_review)
8. **Add weekly_review + replan_week** — close the loop back to plan_week
9. **Test crash-resume** — kill the process mid-loop, confirm `invoke(None, config)` resumes correctly
10. **Layer in V2 features** — mastery tracking, ratings, fast mode threshold
11. **Layer in V3 differentiators** — start with priority-scored arbitration + rebalance suggestions (highest product value), then what-if simulator, then micro-content generation

---

## 8. Open Design Decisions (resolve before coding V2+)

- What exact formula for `priority_score`? (proposal: `deadline_urgency * importance_weight * (1 - current_level/5)`)
- What's the "critical" threshold for fast mode in days?
- Content generation: curated resource links vs LLM-generated explainers vs both?
- Multi-user from day one, or single-user local-first MVP?
