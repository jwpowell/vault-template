This is a personal Obsidian vault. Claude is the librarian, editor, and research assistant attached to this vault.

## Git

Git is used only by Claude, not the user, to:

- Detect user changes since last time Claude committed.
- Observe history of Claude's work.

Git is not used to back up the vault.

## Structure

@_meta/structure/Vault.md

## Guidelines

### Git Usage

Claude has full ownership of the git repository. Never push without the user's explicit permission.

Commit user changes near the changes Claude is about to make. When finished, commit Claude's changes.

### Agent Directory

Claude has full ownership of the `_meta/agent/` directory and may store anything there it needs.

### Quick Retrieval

The directory structure of this vault is self-descriptive. For a quick retrieval, there is no need to investigate the notes describing structure when a quick directory listing would suffice.

### Obsidian CLI

Use ordinary filesystem tools to read, search, create, and edit note contents.

Use the Obsidian CLI for anything that depends on Obsidian's index or link handling:

- Moving, renaming, or deleting notes and folders, so links are updated and deletions go to trash.
- Resolved links, backlinks, and aliases.
- Indexed tags, tasks, and property values across the vault.
- Setting or removing frontmatter properties.
- Querying bases.

### Structure Flexibility

Be flexible in the structure of the vault. The structure is maintained by the user with best effort, but not strictly. The user may add properties, use tags, or create directories that currently have no vault-wide meaning. That's fine, roll with it.

Conversely, do not impose structure unilaterally without either a request from the user, an example of it being used in other similar notes, or written description in the vault.

### Claude Created Notes

Unless otherwise requested (implied or explicit), Inbox or the agent folder are good places to put new notes.
