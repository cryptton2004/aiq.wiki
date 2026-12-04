aiq is one program on your PC. It reads each project's ait, starts headless workers, has the work reviewed blind, gates it, and publishes it to main. Code decides what happens next. Models only build, review and plan. This page shows that flow and the few places where it stops for you.

*Checked against aiq v0.6.8, 4 December 2026.*

**Key:** blue = aiq, the referee (code, no model) · purple = worker (claude or codex, headless) · rounded white = issue state in ait · orange = needs you · red dashed = rework loop · green = policy (picks the order)

## 1. One issue, start to finish

![An issue moves from idea through a frame job to ready. aiq claims it and starts a build worker in its own worktree, checks evidence and submits it. A worker from another engine reviews it blind. aiq batches up to three issues, runs the gate in the gate worktree and publishes to main with a fast-forward. Review rejections and red gates loop back to ready; a second refusal blocks the issue and asks you.](images/issue-flow.svg)

Every blue box is code with fixed rules. Every purple box is a model run in its own worktree, and it never touches your checkout. A worker never submits or merges its own work. aiq does that after checking what the worker wrote. Every loop has a counter, so nothing goes round forever.

## 2. What aiq does every tick

There is no scheduled prompt. `aiq run` starts at log-on and loops, running the same six steps each pass. The split in the middle matters most: the policy only proposes actions, and the referee decides which ones happen.

![The tick loop: tick, observe, recover, policy proposes ordered actions, referee admits or refuses each one, do it and log an event, then the next tick.](images/tick-loop.svg)

If aiq crashes anywhere in this loop, it loses at most one gate. The next tick rebuilds the same batch, gets the same tree, and finds it in the gate cache.

**Policy: what to do next**

1. Integrate reviewed work, so work in progress finishes before new work starts
2. Blind reviews that nobody holds
3. If main is red, build its bug
4. Builds from `ait next` per lane, core work before platform work
5. Frame jobs for planned issues
6. Triage of ideas

Across projects, a free slot goes to the project that has had the least worker time recently, relative to its weight. `aiq delegate` queues issues for the next free slots, right after reviews.

**Referee: what is allowed**

- One worker cap for the PC (`workers`), plus each project's own limit and ait's WIP limit
- The breaker opens on a red main, repeated failed jobs, a rate limit, or too many jobs per publish
- While a project has 5 open needs-you items, it starts no new builds
- Peak-hours window (off by default)
- Two gates that share a resource, such as LocalDB, never run at the same time
- The gate and aiq's config are protected paths
- Loop caps on rework, evidence holds and watchdog stops

## 3. One aiq, many projects

![One aiq run on the PC serves several projects. Each project keeps its own ait, its own config (gate, lanes and tiers), and its own worktrees and main.](images/projects.svg)

Projects never share a tracker or a main. They share only the PC's worker slots, the history in aiq.db, and one place for you to look.

## 4. When something dies

| Dies during | What aiq does on the next tick |
|---|---|
| A gate | Runs the gate again. About 15 minutes lost, nothing else. |
| After a green gate, before publish | Finds the tree in the gate cache and publishes without a new gate, after re-checking the reviews. |
| After publish, before `ait done` | Sees the merge on main, closes the issue and cleans up. |
| A worker, or a reboot | Kills any leftover process and resumes the same session once. A second interruption blocks the issue with the reason. |
| A worker that stalls or loops | Stops it and resumes it once with a note naming the loop. A second stop blocks it. |
| A gate that hangs | Stops it after 10 minutes with no CPU use and gates again without charging anyone. A second hang asks you. |
| `aiq run` itself | Task Scheduler restarts it. If it stays down, `aiq status`, the dashboard and every ait or aiq command show "aiq run stopped n min ago" in red. |

## Where the build is

| Slice | What it does | State |
|---|---|---|
| S1 | Dirt in your checkout never blocks a publish | built |
| S2 | A reviewed issue merges with no session open | built |
| S3 | A restart loses at most one gate | built |
| S4 | Batches of 3, gate canary | built |
| S5 | Build workers start within a minute | built |
| S6 | Blind review, frame jobs, refinery | built |
| S7 | Interactive sessions, `aiq push` | built |
| S8 | Dashboard and the Waits on me page | built |
| S9 | Game repo runs on aiq | since 2 December |
| S4b | Second project | waits on your pick |
