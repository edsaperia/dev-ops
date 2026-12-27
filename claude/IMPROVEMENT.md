# The daily improvement review

How the dev-ops coordinator keeps looking for ways to make the work faster and better, across every project (2026-10-02: *regularly think about how you can improve efficiency and quality based on the work we are doing*). The record is the improvement log, [`owner/IMPROVEMENT-LOG.md`](../owner/IMPROVEMENT-LOG.md).

Three parts, each needed: the same **numbers** every day, so a trend shows; a **friction log** written the moment something goes wrong, so nothing waits on memory; and every adopted change carrying a **prediction and a date to check it**, so each change is either confirmed or undone, never just left in place.

## 1. The friction log: write it as it happens

Whenever something costs time or quality, the dev-ops coordinator appends one line to the log's *Friction* table that same turn. Examples: a wait nobody could see, a re-run, a red on `main`, a refusal, the owner correcting us, or a bug the owner found that a check should have caught. Each line gives the date, what happened, the cost (minutes, or what the owner had to do) and the cause if it is known. Good surprises go in too, such as a check that caught a real bug, so the review sees what is worth keeping. Another coordinator's friction goes in when dev-ops learns of it.

## 2. The daily numbers

Measured for the 24 hours to the review, per project with work that day, from GitHub (the owner's particulars are in `owner/PAGE.md`), every project counted the same way, and written as one row of the log's *Numbers* table. The log's older columns measured from the retired questions page (the owner's answers, items asked of them, mis-shaped writes, overdue in-flight items) are left as — from 2026-12-07. On a quiet day (no merges, nothing red, no friction, no change made) no row and no pull request is written that day; the report in the session is one line, and the next row written covers the quiet days since the last one (2026-11-09, C23):

| Number | How | Why |
|---|---|---|
| PRs merged | merged PRs in the window | throughput |
| Open → merged, median and worst | PR `created_at` → `merged_at` | lead time; small PRs should be well under 2 h |
| Merge-main commits | commits titled *Merge main …* / *Merge remote-tracking branch 'origin/main' …* on PR branches | re-run waste |
| Deploy wait on `main` | for each push run on `main`: the `ci` job's `started_at` − the run's `created_at`; written only when a wait is over 2 min (2026-10-05, C14) | machine queue |
| Reds on `main` | push runs on `main` (CI and Sprint) not `success` | escaped defects |
| Bugs the owner found | issues or notes from the owner reporting something broken | quality as the owner sees it |

A subagent (Opus) may gather the numbers; the coordinator checks them before they are written.

## 3. The review, daily

CI threshold crossings also trigger a review when observed, without waiting for
the daily review. Follow [CI efficiency](../CI-EFFICIENCY.md): each 10-minute
threshold resets only after a cause is corrected and comparable completed CI
finishes below it. The daily review checks open reviews, reset evidence and
predictions; it does not create duplicate reviews for unchanged crossings.

1. **Check predictions due.** Each row of the *Changes* table whose check date has come: compare the numbers with the prediction and write the result. *Holds*: keep it. *Missed*: find out why and either fix it or propose undoing it. A change is never left unexamined.
2. **Write today's numbers** and compare them with the last few rows. Each coordinator holds its own asks in its own session, so the review does not chase them (2026-12-07, with the questions page retired).
3. **Read the friction log since the last review.** Group it by cause; a cause seen twice is a candidate.
4. **Choose at most two improvements.** Rank by time or quality saved, against what each costs and risks. Prefer removing a step over adding one, and a measurement over a guess. Never take a check away unless a number shows it costs more than it catches.
5. **Act.**
   - A change within dev-ops's own rules, or one the owner has already chosen, is made straight away.
   - Anything else goes to the owner as a question in the dev-ops coordinator's session, one change per question, with its prediction and check date in the background.
   - Every change, adopted or proposed, gets a row in *Changes*.
6. **Sweep finished builders.** Archive any builder session whose PRs are all merged or closed and that has been idle a day (CONVENTIONS.md, *A finished builder is archived*), and count them in the report.
7. **Report** in the dev-ops coordinator's session: the headline numbers, what changed, what was checked, and the questions raised. Send the owner a phone notification (the PushNotification tool) only on days something needs them. On a quiet day the report is one line, and no notification is sent.

**Monday's review also looks back a week**: it reads the trend across the week's rows and the week's friction as a whole, and trims anything in the method that has not earned its keep.

## Cost

The review runs once a day as a scheduled Routine that wakes the dev-ops coordinator, at a time set so the report is waiting when the owner starts (the time and the Routine's id are in `owner/PAGE.md`). The owner asked for it, which makes it the one exception to *a coordinator schedules no check-ins of its own*. Expect one turn of the coordinator and one subagent a day; quiet days cost less. The Routine is bound to the dev-ops coordinator's session: a replacement session re-creates it (`create_trigger`, the prompt in the log's header) and deletes the old one.
