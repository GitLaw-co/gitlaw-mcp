# Changelog

## 1.1.0 - 2026-12-18

- Target GitLaw's direct-edit tool set: `read_document` replaces `get_document`,
  `apply_operations` is new, and `delegate` replaces `ask`, `draft_document` and
  `edit_document`.
- `GEMINI.md` usage rules: read with `read_document`, edit with `apply_operations` against its
  `revision`, handle `STALE_REVISION` and `EDIT_REFUSED`, direct edits by default and
  `track_changes` on request, `delegate` for legal judgement, reviews, plain-language changes and
  drafting.
- Skills `review-contract` and `draft-and-sign` use the new tools and parameters.
- README: tool table matches the server's 28 tools (`import_docx` corrected to `import_file`);
  Codex CLI setup notes that `apply_operations` and `delegate` ask for approval, and how to
  approve them for headless runs.

## 1.0.0 - 2026-11-09

- Claude Code plugin and marketplace connecting to GitLaw's hosted MCP server over OAuth.
- Gemini CLI extension with `GEMINI.md` usage rules.
- Skills: `review-contract` and `draft-and-sign`.
- Setup guides for Claude.ai, Claude Desktop, ChatGPT, Cursor, VS Code and Codex.
