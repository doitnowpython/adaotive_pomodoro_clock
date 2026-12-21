# Adaptive Pomodoro Clock

Plan focus sessions around the time you have, record what you did, and pick up a task where you left off. The clock runs locally with Python, PySide6 and SQLite.

**21 December 2026 · Active development · [Reviewed revision 310dfc1](https://github.com/doitnowpython/adaotive_pomodoro_clock/tree/310dfc152f8e7242975c5c5f1cf334cdac4d9a77)**

[Run the clock](#run-the-clock) · [Task Notes](#task-notes) · [Remaining features](#remaining-features) · [Known issues](#known-issues) · [Design decisions](#design-decisions)

## What works today

| Area | Current behaviour |
| --- | --- |
| Focus and breaks | Preview a plan, start, pause, resume, skip a session or reset. Use Compact mode, an always-on-top window, a chime and desktop notifications. |
| Changing plans | See expected and latest finish times. If the remaining plan no longer fits, review a shorter schedule before applying it. |
| Interruptions | After a break, the next focus waits for you. A delayed return can trigger a review with an optional reason and a choice to continue, wait or replace the plan. |
| Tasks and drafts | Save remarks against an existing or new task. Pending sessions queue up. The clock saves draft text and the selected task between launches. |
| Task Notes | Open notes without starting a timer. Read prior remarks, edit working notes, organise groups, trace sources, merge notes, use Trash and assign older remarks. |
| History | Review the latest 20 sessions, their saved remarks, today's focus summary and recent interruption decisions. |

**Next feature — complete and reopen tasks.** The database already stores an active or completed status. The controls for changing that status are still pending. Finishing a focus block or a whole plan leaves the task active.

The clock already adjusts schedules to fit a deadline. Personalised focus lengths and recovery suggestions are [planned](#remaining-features).

## Run the clock

The development setup uses Python 3.12 on Linux Mint Cinnamon with X11. The following commands use a Linux shell. Windows setup and packaging still need verification.

```bash
git clone https://github.com/doitnowpython/adaotive_pomodoro_clock.git
cd adaotive_pomodoro_clock
python3 -m venv clock_env
source clock_env/bin/activate
python -m pip install PySide6
python main.py
```

Keep [the session chime](sound/session_chime.wav) in its existing location. Notifications depend on desktop system-tray support. Dependency versions are currently unpinned.

### Your first plan

1. Set **Focus**, **Break** and **Available** in minutes. The initial values are 25, 7 and 90. Available time includes breaks.
2. Click **Preview plan**. With the defaults, the clock schedules three 25-minute focus blocks and two 7-minute breaks. That uses 89 minutes and leaves one minute unused.
3. Click **Start!**. A scheduled break begins automatically when focus ends. Click **Start Focus** after the break when you are ready. The clock stops at the end of the plan.
4. In the work log, choose an existing task or enter a new name, add remarks and click **Save log**. If another focus session is waiting, the form advances to it.
5. Open **History** to review the latest records. Select a session and choose **View Notes** to read its original remarks. Use **Refresh** to update the daily summary and **View Interruptions** to see earlier reviews.

**Pause** freezes active time. **Resume** checks whether the unfinished schedule still fits. **Skip Session** records the time actually spent. **Reset plan** asks for confirmation and does not record the current block as an interrupted session.

## Task Notes

Open **Task Notes** from the expanded clock at any time. The work log also gives access to the same tools after focus. When a log is pending, **Return to session log** brings back the draft and its task selection.

A **session remark** records what happened during one session. A **working note** is editable material you can keep using across days. For example, copy a remark about Python generators, add a practice question to the copy and put it in a Python group. The original dated remark stays in History.

| To do this | Use these controls |
| --- | --- |
| See previous work | Select a task to load its saved remarks across days, including records older than the latest 20 sessions. |
| Write a note | Choose **Add working note** or **Edit working note**. An independently written note starts without a source. |
| Reuse a remark | Select a non-empty remark and click **Create working note from remark**. The copy starts in **Ungrouped**. **View sources** shows the original remark and any linked session and save time. |
| Organise notes | Create or rename a group, filter by group, or use **Move to group**. Deleting a group leaves its active and trashed notes ungrouped. |
| Combine notes | Choose **Merge working notes**, select at least two notes from the same task, then **Build preview**. Edit the result and save or cancel. |
| Recover a note | Use **Move to Trash**, then **View trash** and **Restore selected note**. Trash is scoped to the selected task. |

A saved merge keeps each source link once and moves the input notes to Trash in the same database transaction. If all inputs share a group, the result stays there. Mixed groups produce an ungrouped note. Cancelling leaves the original notes untouched.

### Assign an older remark

Older records may have a typed task name but no task ID. Matching names do not trigger automatic assignment.

1. Open **Task Notes → Unassigned Notes**. Review the original task name, remarks, session ID and date where available.
2. Choose the destination from the active tasks and click **Assign to selected task**.
3. Check the destination in the confirmation prompt. **No** leaves the record unchanged. **Yes** sets only `work_logs.task_id`, removes the entry from the list and updates the count.
4. Select the destination task to see the remark in its history. If it was already selected, switch away and back to refresh the view.

Assignment preserves the original task text, remark, session link and timestamp. A missing session stays unlinked. This screen cannot reassign an already linked remark. The count shows how many records still need a decision. You can leave entries unassigned.

## Remaining features

### Next checkpoint — task completion

- [ ] Allow the user to explicitly mark an active task as completed.
- [ ] Remove completed tasks from active choices, including the Unassigned Notes destination list. Protect any pending draft that refers to the task.
- [ ] Provide a completed-task view with access to earlier remarks, notes and sources.
- [ ] Reopen a completed task under its existing ID. Verify the status survives a restart and that no session, note, source link or focus total changes.

Completing a recurring task for one day is a separate future action. Completing a plan must never silently complete a task.

### Standalone clock roadmap

| Area | What remains |
| --- | --- |
| Task workflow | Choose or create a task before focus. Offer Continue, Switch and Complete after focus. Track daily completion for recurring tasks. |
| Task details | Add category, activity, methods, difficulty, mental and physical effort, optional progress, findings, pending work and a next action. |
| Task totals and history | Count each timed session once across days, even when several remarks or source links refer to it. Browse beyond 20 sessions and filter by date or task. |
| Recovery and reliable saves | Reconcile timer snapshots with SQLite after a forced stop. Prevent missing or duplicate sessions, recover failed writes, handle older drafts and address the [known issues](#known-issues). |
| Sleep, lock and pauses | Reconcile elapsed schedules on wake, distinguish time away from confirmed work, record start/end and pause times, and review long pauses. |
| Alarms | Add a pre-focus duration and finish reminder, optional phone backup prompt, repeating chime, volume control and **Stop alarm**. |
| Scheduling | Add an optional finish-by time, a choice to fit the original expected finish, earlier deadline warnings, and a record of deferred work and revisions. |
| Adaptive focus and recovery | Use task demands, recent activity and user feedback to suggest focus lengths, longer breaks and suitable next tasks. Decide the minimum-break policy. |
| Excel | Export sessions and notes, define an import format and validate imports before writing. |
| Feedback and reminders | Add gentle companion feedback, next-action reminders and a ten-minute review prompt. The exact prompt and timing still need a decision. |
| Desktop usability | Show the current time alongside the countdown, review the requested six-second resume delay, simplify the notes window and verify Windows operation. |
| Setup and maintenance | Pin dependencies, add a launcher, separate UI and database logic, move startup diagnostics into tests and prepare a release. |
| Local family profiles | Separate tasks, history, preferences and feedback by user on one installation. [Family Planner integration](#family-planner-boundary) comes later. |

## Known issues

These observations apply to the reviewed revision. A successful save and an immediate display refresh are separate checks.

| Issue | Effect and next check |
| --- | --- |
| Assignment refresh | `assign_selected_remarks()` compares the task name from `currentText()` with a numeric task ID. Use `currentData()` and check that the already selected destination refreshes immediately. |
| Empty remarks and selection | Fix the literal fallback text in `refresh_task_remarks()` and render the full list after the loop, including when all remarks are empty. Correct the misspelled message-box call in the copy handler so a missing selection displays guidance. |
| Older drafts | Drafts missing the `task_id` key can fail to restore. Use an optional lookup and keep the saved name and text. An unavailable ID already falls back to an editable name. |
| Duplicate task names | The work-log save flow reuses active names with SQLite `NOCASE`. Direct task creation and concurrent saves lack a database-wide uniqueness guarantee. |
| Unexpected shutdown | Previous tests found countdown differences of 2–7 seconds and occasionally over 10 seconds. The five-second snapshot interval does not guarantee a maximum loss. Compare elapsed values before and after forced stops, especially at block transitions. |
| Write failures | SQLite and QSettings save separately. A locked database or an interrupted write can leave a session unsaved. Durable retry and reconciliation are pending. |
| Review dismissal | Closing a waiting review with X or Escape leaves focus stopped and saves no answer. That wait does not prompt again automatically. |

## Design decisions

### Plan timing and deadlines

The planner uses whole minutes. It shortens the final focus when needed and only adds a full break when another focus can follow. The controls allow 1–180 minutes of focus, 1–120 minutes of break and 1–1,440 available minutes.

| Time | Calculation |
| --- | --- |
| Expected finish | Current time plus the remaining scheduled time if work continues now |
| Latest finish | Original start plus 1.5 times the requested duration, fixed at first start |
| Earlier limit, planned | The earlier of the fixed latest finish and a user-supplied availability limit |

For a four-hour plan starting at 10:00 with four hours of scheduled blocks, the expected finish is 14:00 and the latest finish is 16:00. A 30-minute delay moves the expected finish to 14:30. The latest finish stays at 16:00. Unused minutes reduce the expected duration but leave the original allowance intact.

Pauses, extra waiting and closed-app time consume the real-world window. Active time uses `time.monotonic()` and excludes explicit pauses. Reopening an unfinished plan restores it paused with its original deadline. The current plan display shows full block lengths, while the countdown shows the remaining part of the current block.

If the schedule no longer fits, **Start** or **Resume** opens a revised-plan review. Inspect the schedule and excluded focus time under **Show Details**. Cancel keeps the plan paused. **Apply and resume** checks that the plan and elapsed time still match the preview and that the proposal still fits. A stale proposal must be reviewed again.

Revision preserves completed blocks and work already spent in the current block. It shortens or removes unfinished blocks, omits trailing breaks and does not propose a newly shortened focus remainder below one minute. An unchanged focus may have less than a minute left. If nothing fits, leave the plan paused or explicitly replace it. Removed work is not yet saved as a deferred task.

**Planned safeguards**

- Offer an optional earlier finish time or available duration. If the initial plan exceeds it, ask the user to adjust the plan before starting.
- Preserve session lengths when they fit. Offer fitting the original expected finish as a separate choice. Ask before shortening, deferring or replacing work.
- Request a decision as soon as a deadline requires one, even before the normal post-break review. At the ceiling, preserve unfinished work for review and prevent further starts in that plan.
- Preserve the original ceiling through delays, restarts and repeated interruptions. Only an explicit replacement plan establishes a new window.

### Waiting after a break

The app records when waiting begins and includes time spent with the app closed. It waits for an explicit start before the next focus. A hidden buffer determines when to ask about a delay. It adds no scheduled break time.

| Scheduled break | Extra waiting before review |
| --- | --- |
| Up to 10 minutes | 10 minutes |
| 15 minutes | 10 minutes 30 seconds |
| 30 minutes | 12 minutes |
| 60 minutes | 15 minutes |
| 120 minutes | 18 minutes |

The clock interpolates extra minutes between these points. Breaks over 120 minutes would need a new rule. A future adaptive buffer should be bounded, resettable and user-controlled. Repeated overruns alone should never cause indefinite increases.

The review appears once per wait. Provide an optional reason and choose **Continue plan**, **Keep waiting** or **Create a new plan**. Replacement requires confirmation and keeps saved records and pending notes. The extra time in **History → View Interruptions** measures the delay at submission, so it may be shorter than the eventual wait.

### Sleep, lock and alarm design

These behaviours are planned. The clock must leave system power settings unchanged, run without elevated privileges and never schedule a laptop wake-up.

1. Before focus, show the planned duration and expected finish. Offer a phone backup reminder if the laptop may sleep. Start only after confirmation.
2. On wake, reconcile the active focus and its immediately following scheduled break against real timestamps. If the break is still running, show the remainder. If it ended, calculate extra waiting from its scheduled end. Never invent a missing break or run through additional focus blocks.
3. Stop before the next focus and wait for the user. Track elapsed schedule time separately from confirmed work, without double-counting overlapping sleep, waiting and breaks.
4. Respect the original deadline. Present a pending review when the user can interact after unlocking. A long manual pause needs its own threshold and optional reason.
5. A suspended laptop cannot sound an alarm. While locked and awake, support an adjustable repeating chime with a dismissal control. Dismissal must leave the next focus stopped. Prevent repeated callbacks from producing duplicate alarms or reviews.

### Task details and adaptive recovery

Proposed categories include Learning, Work, Home, Shopping/Admin and Personal. Activities include learning, practising or creating, researching or deciding, organising or cleaning, and reflecting. A task can use several methods, such as video/audio, reading, writing/typing and hands-on work. Keep progress optional for open-ended activities.

- Ask for separate mental and physical effort ratings. Consider concentration, screen exposure, hand use, posture, standing or walking, lifting or repetition, and emotional demands.
- Let the user report **Okay**, **Tired** or **Pain/discomfort** and identify more than one affected area. Distinguish a need for rest from difficulty restarting.
- Use feedback, workload and priorities to suggest a break or a different task. Keep the current task and next action available for a return. Avoid endless switching and never shorten future breaks simply because someone came back late.
- Keep pause and stop controls available. If discomfort is reported, pause the relevant demanding activity. An expired timer alone cannot establish readiness. Suggestions are optional productivity aids and carry no medical assessment.

### Family Planner boundary

Basic profiles on one device are a standalone goal. They do not provide strong access control. First validate the clock, then complete and accept the separately scoped Family AI Planner V1. Any integration requires its own design for identity, permissions, task ownership, synchronisation and shared scheduling.

In that future design, the planner could use appointments and household priorities to suggest availability and manage approved assignments. The clock would run focus sessions and report progress using stable identifiers. The current roadmap leaves the locked Family Planner V1 scope unchanged.

## Storage and development

[main.py](main.py) runs the PySide6 interface, timer, plan and notes dialogs. [database.py](database.py) handles SQLite setup and most queries. [history_window.py](history_window.py) displays history, summaries and interruption reviews. [database_fetch.py](database_fetch.py) is a development helper with a machine-specific database path.

| SQLite table | What it stores |
| --- | --- |
| `sessions_records` | Focus and break outcomes, planned and active seconds, and the save timestamp |
| `tasks` | Stable task IDs, names, active/completed status and creation times |
| `work_logs` | Original task text and remarks, optionally linked to a session and a task |
| `task_notes` | Editable content, task and optional group IDs, timestamps and a soft-delete marker |
| `task_note_groups` | Per-task group names with case-insensitive uniqueness within each task |
| `task_note_sources` | Unique pairs of working-note and original work-log IDs |
| `break_reviews` | Waiting-period ID, optional reason, decision, extra seconds and submission time |

**Time accounting.** A save timestamp is not an exact start time. The daily summary attributes a session's full duration to its save date in IST, even across midnight. It includes actual time in completed and skipped focus sessions and excludes breaks and the running block. The summary updates when History opens or refreshes.

**Local data.** The app creates `pomodoro.db` beside the source files. Qt QSettings stores preferences, approximate window position, compact mode, pending drafts, the session queue and recovery snapshots separately. Draft text autosaves after roughly 500 ms without typing. Queue changes save immediately. Back up both stores to preserve the complete state. The app has no cloud sync.

Keep local records and environments out of Git. Suggested root `.gitignore` entries are shown below. Check `git status` because ignore rules do not untrack existing files.

```gitignore
pomodoro.db*
clock_env/
.venv/
__pycache__/
*.py[cod]
```

### Verification

Run the [source-link regression test](test_note_sources.py) from the repository root. It uses a temporary database and checks that a copied remark retains its source ID, text and session ID.

```bash
python -m unittest -v test_note_sources
```

For a manual check, open a draft, browse a different task in **Task Notes**, then return to the session log. Verify the original name, selection and draft text. For assignment checks, use a disposable database or a remark you intend to assign. Cancel first, then confirm, reopen the clock and check both the unassigned list and the destination history.

The December checkpoint confirmed that one assignment survived a restart. A separate database check verified that the original task text, remark, session link and timestamp stayed intact. Timer accuracy after a forced stop still requires separate testing.

### Earlier checkpoints

- **Through 28 October 2026** — Saved settings and drafts, interruption reviews, fixed plan deadlines, revised plans and reusable task selection. Normal pause, close and reopen preserved the revised plan and deadline.
- **Late October–December 2026** — Working notes, groups, Trash, source links, editable merges, independent Task Notes access and explicit assignment of legacy remarks.

The [previous README](https://github.com/doitnowpython/adaotive_pomodoro_clock/blob/310dfc152f8e7242975c5c5f1cf334cdac4d9a77/README.md) preserves the full earlier design and October effort estimates. Those estimates covered work that has since shipped and should not be used as remaining hours. See also the [22 October archive](README_2026-10-22.md) and the [earlier project checkpoint](Pomodoro_Clock_Project_Checkpoint.md).
