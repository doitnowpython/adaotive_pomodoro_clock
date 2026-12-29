# Adaptive Pomodoro Clock

**My Focus Clock** is a local Python desktop app for planning focus sessions, taking breaks and tracking work by task. Choose a task before starting a plan. When a focus block ends, the clock opens a work log with that task selected. You can save a short remark, turn it into a working note and return to it in a later session.

Built with **PySide6**, **SQLite** and **Qt QSettings**. The clock runs locally without an account or server.

[Run the clock](#run-the-clock) · [First session](#first-session) · [Tasks and notes](#tasks-and-notes) · [Timing rules](#timing-rules) · [Restart and recovery](#restart-and-recovery) · [Roadmap](#roadmap)

## Current checkpoint

As of [27 December 2026, commit 42b7324](https://github.com/doitnowpython/adaotive_pomodoro_clock/tree/42b7324e38fa9dafca3a1af7168a87c32687c5bc), the clock remembers the selected focus task and the tasks associated with queued session logs across normal restarts.

**Next checkpoint** — Offer **Continue**, **Switch** or **Complete** after a focus block. Today, the task selected at the start carries through the plan. You can change the task for an individual work log or explicitly complete a task in **Task Notes**.

## Run the clock

The development setup uses Python 3.12 on Linux Mint Cinnamon with X11. From a Linux terminal, clone the repository and install PySide6 in a virtual environment.

```bash
git clone https://github.com/doitnowpython/adaotive_pomodoro_clock.git
cd adaotive_pomodoro_clock
python3 -m venv clock_env
source clock_env/bin/activate
python -m pip install PySide6
python main.py
```

If you already have the project, open its directory, activate your existing environment and run `python main.py`. Keep [the chime file](sound/session_chime.wav) in the `sound` directory. Desktop notifications depend on system tray support. Windows setup and packaging still need verification.

## First session

1. Set **Focus**, **Break** and **Available** in minutes. Available time includes breaks. The defaults are 25, 7 and 90 minutes. The clock remembers your last settings.
2. Click **Preview plan** to see how the focus blocks and breaks fit. The preview shows unused time.
3. Click **Start!**. Choose an active task or select **Create a new task**, type a name and click **Start Focus**. Cancel leaves the timer stopped.
4. When focus ends, a scheduled break starts automatically. Check the preselected task in the work log, enter **Findings and remarks**, then click **Save log**. You can leave a draft and return later.
5. After a break, click **Start Focus** when ready. The timer stops after the last block. Finishing the plan leaves the task active.

### Timer controls

| Control | What happens |
| --- | --- |
| Pause / Resume | Pause stops counting active time. Resume checks whether the remaining plan still fits the original deadline. |
| Skip Session | End the current block early and record its actual time as skipped. A saved skipped focus block also opens the work log. |
| Reset plan | After confirmation, clear the schedule and selected focus task. This discards the current block without logging its elapsed time. Saved work logs and pending drafts remain. |
| Compact | Switch between the smaller timer and the expanded controls. The clock stays on top. |
| History | Browse the latest 20 sessions, view original notes and interruption decisions, and refresh today's focus summary. |
| Task Notes | Browse and manage tasks and working notes without starting a timer. |

## Tasks and notes

### Choosing, completing and reopening a task

The task picker lists active tasks. Entering a name that matches an active task reuses its ID using SQLite's case-insensitive `NOCASE` comparison. To resume the history of a completed task, reopen it before starting a plan. Typing its name can create a new task with a different ID.

- **Complete Task** — Select an active task in **Task Notes** and confirm. It leaves the active list. If the current session draft uses that task, save the draft first.
- **Completed tasks** — Review previous remarks, working notes, groups and source references in a read-only preview.
- **Reopen Task** — Confirm to return the same task ID to the active list with its history intact. Choosing **No** leaves it completed.

### Session remarks and working notes

A **session remark** records what you did during one focus block. A **working note** is an editable note attached to a task. For example, you can copy a remark about Python generators into a working note and expand it over several days. The original remark remains in History.

| Goal | How to do it |
| --- | --- |
| Review earlier sessions | Select a task in **Task Notes** to see its saved remarks across days, including older sessions outside the History window. |
| Write or reuse a note | Choose **Add working note**, **Edit working note** or **Create working note from remark**. Copied remarks start in Ungrouped. |
| Trace a note | **View sources** shows the original remarks and available session details. Independently written notes can have no sources. |
| Organise notes | Create or rename groups, filter by group and move notes. Deleting a group leaves its active and trashed notes ungrouped. |
| Merge notes | Select at least two working notes from one task and build a preview. Saving keeps distinct source links and moves the originals to Trash. Notes in the same group retain it. Mixed groups produce an ungrouped note. |
| Recover a note | Open **View trash** for the selected task, preview the note and choose **Restore selected note**. |
| Link an older remark | Open **Unassigned Notes**, choose an active task and confirm **Assign to selected task**. This adds a task ID while preserving the original text and session link. |
| Return to a draft | Use **Return to session log** after browsing other tasks. The previous draft and selection are restored. |

## Timing rules

### Planning within available time

The clock shortens a final focus block when needed. It schedules a full break only when there is time for another focus block afterwards. With 25-minute focus and 7-minute breaks, the planner produces these schedules.

| Available | Blocks in minutes | Used | Unused |
| --- | --- | ---: | ---: |
| 90 min | Focus 25 → Break 7 → Focus 25 → Break 7 → Focus 25 | 89 min | 1 min |
| 50 min | Focus 25 → Break 7 → Focus 18 | 50 min | 0 min |
| 20 min | Focus 20 | 20 min | 0 min |

### Plan deadline

**Expected finish** is the current time plus the scheduled time remaining. **Latest finish** is fixed when the plan starts, at the original start time plus 1.5 times the requested available time. Pauses, waiting and time with the app closed use up that window. They do not count as active focus time.

For example, a one-minute plan has a 90-second window. Pausing it for more than 30 seconds can prevent the full remaining block from fitting, even if the countdown was restored correctly.

When the remaining schedule no longer fits, **Review before continuing** opens a revised plan. Use **Show Details** to inspect the proposal. **Apply and resume** is available only when a valid proposal exists. The clock checks the deadline again before applying it. **Cancel** keeps the timer paused. If nothing fits, **Skip Session** records elapsed time for the current block. **Reset plan** discards the unfinished block.

### Waiting after a break

The clock waits for you to start the next focus block. The extra waiting allowance determines when to ask about a delay. It does **not** extend the plan deadline or lengthen the scheduled break.

| Scheduled break | Extra wait before review |
| --- | --- |
| Up to 10 min | 10 min |
| 15 min | 10 min 30 sec |
| 30 min | 12 min |
| 60 min | 15 min |
| 120 min | 18 min |

For intermediate break lengths, the clock interpolates between the adjacent values. The review offers **Continue plan**, **Keep waiting** or **Create a new plan**, with an optional reason. See **History → View Interruptions** for previous decisions.

## Restart and recovery

The clock saves two kinds of state separately so an unfinished plan and a pending work log can refer to different tasks.

| Saved state | Behaviour on reopening |
| --- | --- |
| Timer and focus task | An unfinished plan returns paused with its elapsed time and original deadline. The clock looks up the saved task ID in the active task list. A missing or inactive task leaves the selection unset. |
| Draft and pending sessions | The oldest pending session opens first with its saved draft. Saving that log advances to the next waiting session and selects its associated task when available. |

The clock saves the timer approximately every five seconds and on normal exit. A forced shutdown can lose recent changes. SQLite session writes and QSettings snapshots are separate operations. Recovery after a crash at a block transition still needs testing.

### Quick restart check

1. Set **Focus** to 1 minute, **Break** to 5 minutes and **Available** to 5 minutes. This creates one focus block with enough spare time for a restart.
2. Pick an active task, pause after 15 seconds, close normally, reopen and resume. When focus finishes, check that the work log selects the same task.
3. Type a draft and close the log without saving. Reset the finished plan, pick a different task and complete a second block.
4. Close the app normally with both logs pending. Reopen it, check the first draft and save it. The next log should select the second task.

## Project files and local data

| File | Purpose |
| --- | --- |
| [main.py](main.py) | Desktop UI, timer, schedule, work log, task dialogs and restart state |
| [database.py](database.py) | SQLite schema, task management, session records, working notes and interruption reviews |
| [history_window.py](history_window.py) | Session history, daily summary, notes and interruptions |
| [database_fetch.py](database_fetch.py) | Development helper with a machine-specific path. Check the path before running it. |
| [test_note_sources.py](test_note_sources.py) | Regression test for copying a remark and keeping its source link |
| [sound/session_chime.wav](sound/session_chime.wav) | Session transition sound |

**SQLite** stores records in `pomodoro.db` beside the Python files. The tables are `sessions_records`, `tasks`, `work_logs`, `task_notes`, `task_note_groups`, `task_note_sources` and `break_reviews`. The daily summary uses the save date in IST. It counts actual seconds from saved completed and skipped focus sessions and excludes breaks.

**QSettings** uses the organisation `PiyushApps` and application `AdaptivePomodoroClock`. It stores preferences, window state, the paused or running plan, the selected task ID, the current draft and pending task associations. Back up both stores with the app closed to preserve records and unfinished work. Keep the database, backups and virtual environment out of Git.

Run the source-link test from the repository root. It uses a temporary database.

```bash
python -m unittest -v test_note_sources
```

## Roadmap

### Next checkpoint

- [ ] **Continue** with the same task after a focus block.
- [ ] **Switch** the next focus block to another task while keeping the previous log attached to its original task.
- [ ] **Complete** the current task after confirmation, protecting unsaved remarks.

### Options for an overdue plan

- [ ] **Revise remaining plan** — Keep the existing preview. Explain why a shorter plan is unavailable when no work fits.
- [ ] **Extend deadline and resume** — Show the proposed deadline and ask for approval before starting a replacement plan. Preserve elapsed focus time, the task and pending logs.
- [ ] **End plan and save progress** — Record elapsed work once, retain pending notes and leave unfinished tasks open.

### Further desktop work

- [ ] Track daily completion for recurring tasks. Add categories, activity, effort, difficulty, optional progress and the next action.
- [ ] Calculate task totals across days without double-counting a session. Add date and task filters, longer history, Excel export and validation for imported rows.
- [ ] Improve recovery after failed writes, abrupt shutdowns, sleep, screen locks and long pauses.
- [ ] Add a user-selected finish time, earlier deadline warnings and review of deferred work.
- [ ] Use work patterns and feedback to suggest focus lengths, rest periods and longer breaks.
- [ ] Show the current time alongside the countdown, add a six-second resume countdown and improve alarm controls.
- [ ] Decide when to show the ten-minute review reminder for longer breaks. Keep it separate from the post-break delay review.
- [ ] Simplify the work log, verify Windows support and package the desktop application.

The current app runs on one computer. Shared access from phones and other devices is a later project milestone.
