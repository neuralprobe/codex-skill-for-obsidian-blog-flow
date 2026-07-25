---
name: blog
description: Transform selected private Obsidian vault notes into blog drafts, split or merge them when useful, update the blog index, validate links, and export reviewed posts for publication. Use when the user asks to adapt, structure, review, index, export, or publish content from myVault to blogVault.
---

# Blog vault workflow

Use this skill for the complete private-note-to-blog workflow. Treat `myVault` as
the source of truth and `blogVault` as the editorial/publication workspace.
Use the Hooni `vault_db.py` interface for every vault search, read, write,
index, traversal, validation, and export operation.

## Drafting workflow

1. Resolve the registered vault IDs. If either vault is missing or ambiguous,
   stop and ask the user which vault to use.
2. Search the source vault first. Inspect candidate title, summary, status, and
   path; prefer active notes and follow `superseded_by` before using obsolete
   notes. Read only the selected notes and graph neighbors that add context.
3. Decide whether the material is one post or several. Split only when each
   resulting post has a coherent question, audience, and conclusion. Preserve
   factual meaning; do not invent unsupported claims.
4. Inspect the target note(s) and blog index before writing. Create or edit the
   smallest set of Markdown files. Preserve existing frontmatter fields and
   stable IDs. New notes must include `id`, `title`, `created`, `updated`, a
   summary of 100 characters or fewer, `status`, and meaningful ontology fields.
5. Add only contextual `[[wikilinks]]`. Use explicit-language fenced code
   blocks when code appears. Add an ASCII `text` diagram only when it clarifies
   structure or flow.
6. Update the blog index as part of the same editorial change. Set drafts to an
   appropriate non-public status until the user approves them.
7. Run a focused index and `validate`. Report unresolved or ambiguous links;
   never guess at their targets.

## Review and publication

After drafting, tell the user exactly which files changed so they can review
them in Obsidian. Treat user edits in Obsidian as authoritative on the next
pass.

Do not publish merely because a draft was created. Publish only after an
explicit request such as “이 글 웹에 올려줘”. Before export, run focused index
and validation again. Export through Hooni's exporter, never by copying vault
files directly into a website. Public posts need `type: post`,
`visibility: public`, `published`, a stable `slug`, and `lang`; keep slugs
stable once published. Ensure every public wikilink resolves to another
exported public note and that private provenance remains private.

If no deployment integration is configured, complete the safe export and report
the generated output plus the remaining deployment command or handoff. Do not
claim that the live site changed without evidence from the configured deploy
step.

## Request patterns

Accept natural-language requests such as:

- “`myVault`의 [[문서 제목]]을 블로그 글로 다듬고 필요하면 나눠줘.”
- “blogVault 인덱스를 갱신하고 Obsidian에서 검토할 초안으로 만들어줘.”
- “검토 끝났어. 이 글 웹에 올려줘.”

For ambiguous requests, ask only for the missing source note, target vault,
or publication scope. Keep unrelated notes and frontmatter untouched.
