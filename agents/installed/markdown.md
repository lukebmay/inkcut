---
title: Markdown
order: 90
---

# Markdown

When to use: Writing or editing markdown docs, plans, tasks, or README prose.

## Lists

- Numbered: always `1.` (easy reorder)
- Unordered: `-` (not `*`)

## Headings

- Hierarchy `#` → `##` → `###` — no skipped levels
- No trailing colons in headings

## Code

- Fenced blocks with a language tag when possible
- Avoid indented (4-space) code blocks
- A fenced shell example uses the language tag `bash`. Write the
  example so it runs in bash and in zsh, because markdown
  highlighters rarely color zsh. Use the tag `zsh` only when the
  example uses syntax bash does not accept. The sentence before
  that fence says the example is zsh-only.

## Links

- Descriptive text; raw URLs only when the URL itself should be readable
- Prefer relative links inside the repo

## Format

- Soft wrap ~80–100 cols
- `**bold**` / `*italic*`
- `---` sparingly
- Tasks: `- [ ]` / `- [x]`
