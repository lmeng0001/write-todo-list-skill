---
name: write-todo-list-file
description: "Write a short to-do list to a plain-text .txt file — use whenever the user asks to \"make a to-do list\", \"jot my tasks into a text file\", \"save my todo list to Notepad / a .txt\", or wants a numbered plain-text checklist with a heading. Handles any number of items, not just three."
allowed-tools:
  - Write
  - Read
---

# Write a numbered to-do list to a plain-text file

## When to use

Use this skill when the user wants their tasks written into a simple text file: "make a to-do list", "jot my tasks into a text file", "save my todo list to Notepad / a .txt", or "give me a numbered checklist". Works for any number of items, in any language.

## Procedure

### 1. Collect the to-do items and target path (calculation)

Pull the to-do items from the user's request — they may be given as a sentence, a bullet list, or a comma-separated run. Do not invent, merge, reword, or reorder tasks beyond what the user listed; if they gave one item, the list has one item.

- If no items were provided, ask for them and stop until you have them.
- If no file path was specified, pick a clear name such as `todo.txt` in the current working directory, and tell the user the path you chose.

Also decide whether an existing file may be overwritten — only if the user explicitly asked for that.

### 2. Format the list (calculation)

Build the file body as:

```
今日待办
1. <item 1>
2. <item 2>
...
```

Rules:
- The heading `今日待办` goes on its own first line.
- One item per line, numbered sequentially starting at 1, in the user's original order and exact wording.
- No bullets, decoration, blank lines between items, or trailing commentary — keep it a plain, readable list.
- End the file with a single trailing newline.

### 3. Write the text file (action)

Write the formatted list to the target `.txt` path in a single file-write operation. If a file already exists there and the user did not ask to replace it, write to a non-colliding name (e.g. `todo-2.txt`) instead of clobbering it, and mention the rename.

### 4. Verify the saved file (calculation)

Read the file back and check:
- The `今日待办` heading is the first line.
- Every item appears exactly once, in order, with correct sequential numbering.
- Encoding round-trips cleanly (non-Latin characters, such as Chinese, are intact).

Then report the saved path and the item count, and flag any item that is missing or was altered.

## Edge cases

- **No items:** ask for them; do not produce an empty or placeholder list.
- **Duplicate items:** keep both occurrences in order — the user listed them intentionally.
- **Write fails** (missing directory, permissions): report the error, suggest a writable path, and retry there rather than silently skipping the write.
- **User asks for plain lines without numbers:** drop the numbering but keep the heading and one item per line.
