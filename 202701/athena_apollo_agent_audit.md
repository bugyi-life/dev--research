# Agent audit: athena and apollo

> **Question.** Which agents running on athena and apollo are struggling, and which need Bryan's attention?

Checked January 2, 2027, 11:08 to 11:28 EST. Agents were changing state throughout, so times are given where they matter.

## Answer

**Three agents need your attention, all on apollo, and `bob-cli-1cd.cdx` needs it first.** It can't start its report because the disk is nearly full, its last cleanup retry freed nothing, and four more agents are waiting on it. The other two are `bob-cli-1cb`, which is about to repeat a 96-minute check, and `sase-2bf.1.2`, which is stuck in a wait loop.

**The biggest problem I found is already being fixed.** `dev-66.1.3` on athena closed its bead at 09:08 without committing half of its work, which slowed six other agents. It is now restoring that work from a saved patch.

No agent had crashed, and no waiting agent depends on a dead one. The [ranked list](#agents-that-need-your-attention) is at the end.

![Board of the running agents on athena and apollo, each marked needs you, act soon, watch or fine](athena_apollo_agent_audit__board.png)

*One agent needs you now, two need action soon, two are worth watching, and the rest are fine.*

## One unfinished phase slowed six other agents

`dev-66.1.3` adds the `sase urgency` command. Its `sase-core` half landed as `aadd10cd`. Its `sase` half is 46 files, and `origin/master` had none of it when I checked at 11:20.

```mermaid
---
title: "How did one unlanded phase slow six other agents?"
accTitle: "Effects of dev-66.1.3 closing before its commit landed"
accDescr: "The bead closed at 09:08 but the sase commit never landed. That broke a lint check for three agents, left dev-66.1.7 without code it needs, and its rechecks held one of two check slots while two agents queued."
config:
  flowchart:
    rankSpacing: 34
    nodeSpacing: 26
    wrappingWidth: 230
---
flowchart TD
  CLOSE["`**dev-66.1.3**<br/>Bead closed at 09:08`"]
  GAP["`**Its sase half never landed**<br/>46 finished files, uncommitted`"]
  ROWS["`**Two stale Justfile rows**<br/>Still upstream`"]
  CODE["`**No urgency command**<br/>Missing upstream`"]
  SLOT["`**One of two check slots**<br/>Held 10:34 to 11:15`"]
  LINT["`**Full check fails**<br/>dev-68.1.3<br/>sase-2be.1.2<br/>sase-2bf.1.2`"]
  NEXT["`**Patch copied by hand**<br/>dev-66.1.7`"]
  WAIT["`**Queued for a slot**<br/>dev-69.1.4<br/>dev-6a.1.3`"]
  CLOSE ==>|"but"| GAP
  GAP -->|"leaves"| ROWS
  GAP -->|"leaves"| CODE
  GAP -->|"reruns its check"| SLOT
  ROWS -->|"break"| LINT
  CODE -->|"forces"| NEXT
  SLOT -->|"delays"| WAIT
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  class CLOSE,GAP risk
  class ROWS,CODE,SLOT muted
  class LINT,NEXT,WAIT focus
```

*Closing the bead told everyone the work was done. The missing commit then hit other agents in three ways.*

- **Failing checks.** The `Justfile` still lists two symbols under `dev-66.1.3`. The check rejects such rows once the bead is closed, so full `sase` checks fail for reasons unrelated to the agent's own change. `sase-2bf.1.2` recorded this on its bead at 10:36.
- **Missing code.** `dev-66.1.7` started because the bead was closed, then found the code it needed wasn't there. It copied the patch from the other agent's workspace.
- **A busy check slot.** athena runs two full checks at a time. `dev-66.1.3` held one slot from about 10:34 to 11:15, while `dev-6a.1.3` and `dev-69.1.4` queued.

**What happened during the audit:**

1. At about 11:15 the original agent ended, and the phase was relaunched on a different model.
2. The new agent got the same workspace, `dev_14`. At 11:19 SASE saved the uncommitted work as a rescue patch, then replaced the checkout with a fresh one.
3. The new agent wasn't told about the rescue patch and reported that it had found no saved work.
4. At 11:22 I left a note on the `dev-66.1.3` bead pointing to a copy that `dev-66.1.7` had made. It is the only change I made to another agent's work.
5. By 11:24 the new agent had reopened the bead and was restoring the work from that copy. It reported that the patch applies cleanly.

Nothing was lost. The rescue is in `~/.sase/rescue/202701/` on athena, in the folder that starts with `20270102T161900Z-ws14`.

Reopening the bead should also stop the stale-row failures, because the check rejects those rows only when their bead is closed. One risk remains: `dev-66.1.3` and `dev-66.1.7` now hold the same 46 files, so the second to commit may hit conflicts.

## Most of the time went to waiting for checks

![Timeline of nine agents from 7:00 to 11:15, split into full checks, tests and builds, other commands, and model time](athena_apollo_agent_audit__time.png)

*Nine agents spent 21 hours in their current turns. Full checks took 49% of it, tests and builds 32%, other commands 13%, and the models 6%.*

"Full check" includes time queued for a slot. I sorted commands by their text, so treat the shares as close estimates.

- **athena is short of check slots, not processors.** Its load was about 30 on 64 threads, with no processor pressure. Memory is tighter: 33 of 63 GB of swap is in use. Adding a third slot could help, but test its memory use first.
- **apollo is overloaded.** Its load was 36 to 50 on 16 threads, and work was often stalled on the disk. A `bob-cli` check that usually takes 44 minutes took 96.

## Apollo's disk blocked a whole swarm

![Free space on apollo from 10:18 to 11:16, below the 20 GiB clone limit until 11:15](athena_apollo_agent_audit__disk.png)

*Apollo stayed below SASE's 20 GiB clone limit for the whole hour, until a finished build was cleared at 11:15.*

The `bob-cli-1cd` agents are designing vim mode for the capture panel. Two of them had to wait for space:

- **`bob-cli-1cd.cld` recovered.** It filed its report soon after 11:16.
- **`bob-cli-1cd.cdx` did not.** Space dipped during its checkout, leaving it just short. Its last planned cleanup retry freed nothing, because another `reclaim` was already running. At 11:27 it was about 439 MiB short and was preparing a question for you. Its report isn't written, and four later agents (`final`, `image`, `linker` and `plan`) can't start until it finishes.

Another `reclaim` may not be enough. Three earlier runs each freed less than 300 MiB, mostly because the large build folders belong to agents that are still working. `fleet-5f` plans to watch the disk until midnight.

## Two agents are losing time to their own checks

**`bob-cli-1cb`** has finished its fix. Its full check failed after 96 minutes on one test out of 11,948 in the library suite, `september_shaped_vault_finishes_fast`. That test has a 250 ms limit and took 399 ms on the busy machine. The flake is already tracked as `bob-cli-gz`. The agent said it will rerun the full check.

**`sase-2bf.1.2`** is waiting with this loop:

```bash
timeout 3000 bash -c 'while pgrep -f "sase tool run -k check" >/dev/null; do sleep 3; done'
```

`pgrep -f` searches full command lines, and the loop's own command line contains that text. It always finds itself, so it will run until its timeout at 11:55, even if the check finishes sooner. The real check was still running at 11:27.

## The queue hides five agents

![Hours each queued agent has waited, led by toobig-es.followers.0 at 13.7 hours](athena_apollo_agent_audit__queue.png)

*Ten agents had waited at least ten minutes for a runner, and half of them don't appear in `sase agent list`.*

- **The longest wait is probably harmless.** `toobig-es.followers.0` is a routine file-splitting job. It starts only when athena drops below 16 units in use, and athena was at 27 to 31.
- **The list is incomplete.** `sase agent list` leaves out the five agents marked with a star. They are continuing earlier work and waiting for a runner. Use `sase agent load` to see them.

## Agents that look slow but are fine

| Agent | Why it's fine |
| --- | --- |
| `dev-68.1.3` | Its last test run was 62% done at 11:16. Its earlier 97-minute check stopped on the `dev-66.1.3` rows. |
| `sase-2be.1.2` | Its full check is on the last stage. It has already failed on the `dev-66.1.3` rows, and the agent knows why. |
| `dev-6a.1.3` | It queued for 45 minutes, then got a check slot at 11:15. |
| `dev-69.1.4` | It lost an hour to its own timeout, then queued for 50 minutes. It now has a check slot. |
| `sase-2bh` | It has run for over four hours. Its test log is quiet, but the test workers are using processor time. |
| `dev-54.1.7` | It is asleep on purpose until 00:10 on January 3, to collect a full day of data. |

`sase-2b7.1.3`, `fleet-5f` and `bob-cli-1by.1.land` are making normal progress.

## How I checked

I compared several snapshots of `sase agent list` and `sase agent load` on both machines with each agent's process tree, recent commands, replies, beads and check logs. I didn't stop, restart or message any agent apart from the one bead note.

I couldn't tell who or what restarted `dev-66.1.3`. Its earlier run folders are gone, so its history here comes from what I read before 11:15.

Three SASE problems from this audit are tracked:

- `dev-3d`, already filed: a bead stays closed when its commit never lands.
- `dev-6e`, new: `sase agent list` leaves out some queued agents.
- `dev-6g`, new: a relaunched agent isn't told about its rescued work.

## Agents that need your attention

| Rank | Agent | Problem | What to do |
| --- | --- | --- | --- |
| **1** | `bob-cli-1cd.cdx` (apollo) | It is 439 MiB short of disk space and out of retries, and four agents wait on it. | Answer its question if it has sent one, and free a few GiB on apollo. `reclaim --where` leaves two old items for you to judge: `~/org` (5.6 GiB, untouched for 216 days) and the Swift toolchains (3.5 GiB, unused for 83 days). |
| **2** | `bob-cli-1cb` (apollo) | It plans to repeat a 96-minute check because of a known flaky test. | Tell it to rerun only that test and cite `bob-cli-gz`. |
| **3** | `sase-2bf.1.2` (apollo) | Its wait loop can't see the check finish. | If check `baee83bf` finishes before 11:55, run `ssh apollo kill 1262620`. After 11:55, do nothing. |
| **4** | `dev-66.1.3` and `dev-66.1.7` (athena) | Both hold the same 46 uncommitted files. | Watch only. `dev-66.1.3` should commit first, and `dev-66.1.7` should then build on that commit. |
