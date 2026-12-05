---
name: mochicli
description: Read and write Mochi.cards spaced repetition (SRS) flashcards through the `mochicli` command-line tool. Use when the user asks to find, list, search, create, edit, tag, move, archive, trash or restore Mochi cards or decks, turn notes into flashcards, check due cards or review stats, or mentions Mochi, mochi.cards, spaced-repetition cards in Mochi, or `mochicli`.
---

# mochicli

[Mochi](https://mochi.cards) is a spaced repetition (SRS) flashcard app. `mochicli` is a CLI for its API; use it instead of calling the API directly.

## Setup

- Check `command -v mochicli`. If it is missing, tell the user it is not installed. It installs with `cd ~/Code/mochicli && go install .`
- The API key comes from the Keychain item `mochi-api-key` or `MOCHI_API_KEY`. Never print the key or pass it as a flag.
- `mochicli help all` prints the full reference. `mochicli help <command>` covers one command.

## Conventions

- Exit codes are 0 for success, 1 for a business error and 64 for a usage error.
- Output:
  - Reads print TSV. Use `--format json` and `--fields` for parsing; errors are then JSON on stdout too.
  - Writes print nothing on success. Creates print the new id, and `--batch` prints one row per card.
- Decks are addressed by id, by full path (`Lang/Japanese`, with a `/` inside a name written as `\/`), or by a case-insensitive path suffix (`Japanese`).
  - An ambiguous suffix fails and lists the candidates. Retry with the id.
  - `decks trash` and `decks move` accept only the id or the full path.
  - Trashed decks are found by id only.
- Cards are addressed by id only. Find ids with `cards search` or `cards list`.
- Card content is Markdown:
  - A line containing only `---` separates front and back.
  - `{{...}}` marks a cloze.
  - Attachments are referenced as `![](@media/<file>)`.
- Text options are literal, so LaTeX such as `\theta` survives. `-e`/`--escapes` turns `\n` into a newline. For multi-line content, prefer stdin with a quoted heredoc (`<<'EOF'`).
- `cards create` without `--deck` fails unless `default_deck` is set in `~/.config/mochicli/config.toml`.

## Reading

```bash
mochicli decks list --tree
mochicli cards list --deck Lang/Japanese --recursive --fields id,name,tags   # live
mochicli cards cat <id>                       # raw Markdown
mochicli cards cat <id> --format json         # {id, content, fields, hash}
mochicli due --deck Lang/Japanese
```

Some reads use a local cache: `cards search`, `cards list` without `--deck`, and `stats`.

- With no cache they fail with code `no_cache`. Run `mochicli sync`, or pass `--max-age 1h` to sync when the cache is missing or older than that.
- A sync fetches every card. When you know the deck, prefer the live `cards list --deck`.
- `cards search <q> --live --deck <deck>` skips the cache.

## Writing

Before editing an existing card:

1. Read it with `cards cat <id> --format json` and keep its `hash`. The hash covers content, fields and manual tags.
2. Pass `--if-hash <hash>` on the write. A `conflict` error means the card changed; read it again and retry. The check is best effort, because the API has no conditional writes.
3. Use `--dry-run` to preview any write.

```bash
mochicli cards create --deck Math --tag arithmetic <<'EOF'
What is 2+2?
---
{{4}}
EOF
mochicli cards edit <id> --find 'Paris' --replace 'Rome' --if-hash <hash>
mochicli cards append <id> --content 'Extra note' --if-hash <hash>
mochicli cards overwrite <id> --if-hash <hash> < new.md
mochicli cards tag add <id> geography europe --if-hash <hash>
mochicli cards move <id> --deck Archive
mochicli cards archive <id>                  # undo: cards unarchive
mochicli cards trash <id>                    # undo: cards restore <id>
mochicli decks create Japanese --parent Lang
```

### Batch create

Batch create reads one JSON object per line from stdin. A line may set its own `"deck"`, or `"template"` with `"fields"`. More than 25 cards needs `--yes`.

```bash
mochicli cards create --batch --deck Math <<'EOF'
{"content": "Q1\n---\nA1", "tags": ["x"]}
{"content": "Q2\n---\nA2"}
EOF
```

Each output row is `index, status, id, error`. If any line fails, the command exits 1 with code `partial`; re-run only the failed lines.

### Templates and attachments

- Template cards take `--template <id>` and `--field <field-id>=<value>`. Get the field ids from `templates show <id>`.
- `cards attachments add <id> --filename x.png < x.png` uploads a file and prints its stored name. It does not reference the file in the card, so follow it with `cards append <id> --content '![](@media/x.png)'`.

## Guardrails

Ask the user before any of these:

- Passing `--force` to drop an `@media/` reference.
- `cards attachments rm`, which deletes the file permanently.
- `decks trash`. Run it with `--dry-run` first to see how many cards and subdecks it affects; more than 25 also needs `--force`.

Other behavior to know:

- `cards edit` is all-or-nothing:
  - Each `--find` must match exactly once, unless `--all` is given.
  - An edit that would split a `{{cloze}}` is refused.
- `cards trash` moves the card into a trashed deck named "mochicli trash", because the API can't trash a single card.
- A trashed deck can only be restored in the Mochi app.
- Every write is logged to `~/Library/Application Support/mochicli/writes.jsonl` with the record's previous state.

## MCP mode

`mochicli mcp-server` serves one tool per command over stdio.

- Each tool takes `{"args": [...], "stdin": "..."}`.
- Reads default to JSON.
- Writes return the record they wrote.
- Writes that change content or tags require `--if-hash`.
