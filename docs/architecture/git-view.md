# Git view

`apps/onegit/internal/gitview` is Onegit's internal repository view built on NSGo. Onegit owns the window, multi-repository sidebar, title-bar layout and external integrations; `gitview` owns its sync toolbar, utility menu, refs pane, content views, dialogs and Git operations.

## Host integration

`gitview` never talks directly to Onegit's window or storage. Instead, Onegit constructs a `View` with injected callbacks and binds it to a long-lived engine scope:

- **Engine dispatch (`Dispatch`):** required callback (`Scope.Post`) through which all background Git, LFS, hosting and stats results return to the engine thread.
- **State and refresh (`State`, `OnState`, `Invalidate`, `OnWrite`):** persisted view preferences round-trip through the host's `state.yaml`, `Invalidate` triggers title-bar updates, and `OnWrite` notifies the host to reload worktrees (`OpWorktree`) or sidebar tracking counts.
- **Navigation and platform hooks:** worktree switching (`OpenWorktree`), opening submodules (`OpenRepository`), file/URL openers, editors/terminals, patch pickers, external diff/merge tools and Custom Commands all cross injected callbacks so tests stub them cleanly.
- **Test seams:** Git environment, LFS runner and hosting PR client factory are injectable so tests run against temporary repositories without network calls or real CLIs.

## Layout and core interactions

The view splits into a refs pane on the left and a content area on the right, paired with two title-bar pieces exported to the host: `ToolbarCompact` (Fetch, Pull, Push, Stash with narrow-window icon collapse) and `ToolbarUtilities` (contextual Activity indicator plus the unified Repository Actions menu).

- **Refs pane:** groups Current changes, All commits, optional Pull Requests and Git LFS entries, Worktrees (when more than one exists), Pinned refs, Branches, Remotes, Tags, Stashes and Submodules. Branch and tag headings control sorting, hiding and graph filtering.
- **Navigation rule:** double-clicking a worktree or a branch checked out in another worktree delegates to `OpenWorktree` rather than running `git checkout`. Double-clicking other refs or commits opens checkout; double-clicking a stash opens apply.
- **Changes and diffs:** splits unstaged and staged files with tree/flat lists, inline/split/swipe diffs, line/hunk staging and discard, `.gitignore` rules, patch checks and per-worktree commit drafts.
- **History and inspection:** renders the revision graph or reflog via `base/commitgraph` with avatars, bisect pills, Quick Find, history search, ref filtering, file history/blame, compare views and clickable issue links.
- **Operations and conflicts:** stopped merges, rebases, cherry-picks, reverts, squashes and Git Bisect show a top banner with continue/abort actions. Interactive rebase reorders commits before running; conflicts open a 3-way resolver or external merge tool.

## Subsystem integration

Specialized features live in sibling internal packages and plug into `gitview` dialogs and menus without leaking UI state back into those packages:

- `internal/gitflow` executes Git Flow init and feature/release/hotfix workflows over `git` config and commands.
- `internal/gitlfs` detects LFS locally without network access and drives tracked patterns, files and lock management.
- `internal/hosting` parses remote URLs, generates issue tracker links and backs the Pull Requests view through `gh`/`glab` with web fallbacks.
- `internal/gitstats` aggregates commit statistics and repository benchmarks off-engine.

## Concurrency and safety boundaries

- Components perform no I/O while building. All Git, LFS, hosting CLI and statistics work runs off-engine.
- Every read carries a generation counter so responses for an older path, worktree or reload are silently dropped on arrival.
- Write operations serialize one at a time per worktree and record command output and exit state in an in-memory bounded Activity Log supporting mid-run cancellation.
- Network and background Git commands run with `GIT_TERMINAL_PROMPT=0` so missing credentials fail immediately instead of hanging.
- Writes execute only from explicit user actions, except remotes configured to auto-fetch when opening a worktree. Conflict resolution and external merges save or stage changes only on explicit confirmation.
- The view never polls, watches files or checks out branches on its own.
