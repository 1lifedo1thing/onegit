# Project discovery

Project discovery builds the unified sidebar from one optional parent directory plus any manually added, cloned or initialized repositories. It scans once per startup or directory change, caches results per parent directory and never watches files or polls.

## Scanning

The scan walks the parent directory off-engine and confirms each candidate with `git` to resolve its real repository root.

- Recognized: regular repositories, linked worktrees, initialized submodules and bare repositories.
- Skipped: `.git` internals, symlinked directories, plain folders and invalid `.git` entries.
- Recursion stops at the first valid repository so nested repositories and submodules are not listed as separate roots.
- Each Git check has a timeout; changing the parent directory or closing the window cancels the scan.
- Only repositories and ancestor folders leading to them are retained, keyed by path rather than display name.

Scans run silently with no progress text. A failed subdirectory keeps already discovered projects and reports the first error.

## Manual repositories

Add, Clone and Initialize actions in the sidebar header and Quick Launch work without requiring a parent directory.

- Each action validates or runs `git` off-engine, supports cancellation for cloning, and surfaces errors as toasts.
- Manually added repositories persist separately in `state.yaml`, deduplicate against scanned trees by path, prune only when confirmed missing on disk, and participate in pinning, groups, icons, selection restore, Quick Launch and Remove/Undo.

## Cache and merging

Scanned trees cache per parent directory so switching directories restores each tree independently. Scan results merge on the engine goroutine by path.

- New nodes are added while existing nodes keep their expansion, pinning, group and icon metadata.
- Confirmed missing paths drop along with empty ancestor folders; an unavailable parent directory (such as an unmounted volume) preserves its cache.
- A stale scan for a previous parent directory never overwrites the current one.

State persists after merges, metadata changes (pin, group, icon, manual repository, expansion) and normal window close.

## Sidebar tracking counts

Visible non-removed, non-bare repositories show ahead/behind badges (`↑N ↓M`) for their active worktree (falling back to the repository root), along with cached hosting metadata used by sidebar menus.

- Queries run off-engine in a bounded worker pool with a clean, non-interactive, lock-free Git environment and per-command timeouts, cancelling on root change or window close.
- Results stay strictly in memory and update rows through a dedicated revision signal so badges refresh without rebuilding the sidebar tree.
- Refreshes trigger only on startup/cache restore, scan merge, project/worktree switch, Git view writes and manual sidebar refresh.

## Sidebar groups and drag-and-drop

The sidebar presents collapsible groups in order: Pinned first, then user groups and Ungrouped Projects in the user's order.

- Pinned and user groups show flat lists sorted case-insensitively by name, then full path; Ungrouped Projects keeps the scanned folder hierarchy (hiding folders that only lead to pinned or grouped projects) plus ungrouped manual repositories.
- Pinning overrides group membership without erasing it, so unpinning returns a project to its group; deleting a group returns its projects to Ungrouped Projects.
- Groups are a projection over cached nodes and never alter underlying tree structure, selection or expansion.
- Dragging group headers reorders user groups while keeping Pinned first; dragging a project row pins or moves it across groups.

Group definitions and collapse state persist per parent directory, while Pinned and Ungrouped collapse state shares across directories. Folders toggle open on click and are never selected.

## Context menus, icons and removal

Folder menus open the folder in the system file manager. Repository menus additionally offer pinning, group assignment, image or emoji icons, icon reset and removal.

- Image and emoji icons are mutually exclusive; invalid or unreadable images show a toast and fall back to the placeholder tile.
- Removing a project hides it from all groups, Quick Launch and selection fallback without touching files on disk, persisting until undone via toast or restored via Restore Removed Projects.

## Quick Launch

Quick Launch (`⌘P`) searches every visible scanned and manual repository (including collapsed ones, excluding removed ones) by name and path, alongside repository actions, enabled repository-scoped Custom Commands and key settings shortcuts.

NSGo's `ui.CommandDialog` owns filtering, keyboard navigation and focus, clearing an active query on Escape before closing. It never opens over Settings or native pickers.
