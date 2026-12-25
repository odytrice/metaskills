---
name: project-status
description: Group every not-done issue by how the items relate and summarize each group. Use for a project status, board overview, backlog map, open-work landscape, or "what is left" question.
---

# Project Status

Read-only analysis: no issue, label, board, or code writes. Report in the conversation; write `Docs/status/YYYY-MM-DD-project-status.md` only when the user asks for a file.

From `AGENTS.md`: **§ Project Overview** (product areas), **§ Code Layout & Tech Stack** (subsystems), **§ Repositories** (app repo), **§ Project Board** (owner/org, project number, status names, which option is done). Explicit `board: none`: open issues are the population, status is not reported, and no board link is shown. Missing/incomplete facts or sections: name them and stop.

## Process

1. **Scope**: all not-done items by default. With a board, the board is the population: open app-repo issues currently on it, minus the done option. Open issues not on the board (removed, archived, or never added) are out of scope: report only their count, never list, group, or flag them as anomalies; a relation to one may be noted as `#n (off board)`. `board: none`: all open issues in the app repo. Exclude `pull_request` entries. The user may narrow by label, milestone, status, assignee, or issue list. Closed issues are done regardless of board status; report closed-but-not-done board items as anomalies, not group members.
2. **Gather** completely:

   ```sh
   gh api --paginate 'repos/<owner>/<repo>/issues?state=open&per_page=100'
   gh api --paginate 'repos/<owner>/<repo>/issues/<number>/sub_issues?per_page=100'
   gh api --paginate 'repos/<owner>/<repo>/issues/<number>/comments?per_page=100'
   ```

   Board items and statuses: `issue-plan` § Board Status Transitions' complete lookup (returned count = `totalCount`; archived items are already excluded), filtered to consuming-repo Issues and matched by canonical URL. Drop open issues with no match before reading sub-issues or comments. Fetch sub-issues for every in-scope item whose `sub_issues_summary.total` > 0. Read comments only where the body leaves relations unclear (plan ledgers, "blocked by" notes). Incomplete enumeration: stop and say what is missing; never group a sample as the whole.
3. **Relate** items by the strongest signal, in this order:
   - parent/sub-issue hierarchy
   - explicit references: `#n`, issue URLs, "blocks", "blocked by", "depends on", "duplicate of"
   - shared milestone
   - shared label, product area (§ Project Overview), or subsystem (§ Code Layout; a quick path search only when titles name files)
   - the same user-visible outcome or the same root cause in title/body

   Record the signal behind every link; never infer relations from vague wording.

4. **Group**: linked items share a group. Split a group that mixes unrelated outcomes even when it shares a label; name each group by outcome, not by label. Each item has one primary group; note cross-group links. Unrelated items stay in a final **Standalone** list, never forced into a group. Keep groups at roughly 2 to 10 items; sub-group larger clusters.
5. **Report**, groups ordered by blocking impact then size:

   ```md
   # Project Status - YYYY-MM-DD
   Board: https://github.com/orgs/<org>/projects/<n>  (omit this line when board: none)
   ## Summary
   Totals: items, groups, standalone, anomalies, open issues off board (count only; omit when board: none). One-paragraph landscape.
   ## <Group name> (n items)
   Why related: <signal(s)>
   Summary: two to four sentences: outcome, current state, dependencies, blockers, risk.
   - #n title [status] [labels/milestone]: one-line role in the group
   ## Standalone (n)
   ## Anomalies
   Closed-but-not-done, likely duplicates, stale (no update in 90+ days), unassigned high-priority.
   ## Suggested next steps
   Groups worth `backlog-refine` or `burndown`, in dependency order.
   ```

Link every issue; counts are complete reads, never estimates. The board link derives from § Project Board's owner and number: `https://github.com/orgs/<owner>/projects/<number>` for an org, `https://github.com/users/<owner>/projects/<number>` for a user. No secrets/token values. Recommendations only: never close, relabel, merge, or transition anything.
