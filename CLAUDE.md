# Global Claude Code Instructions

## Token efficiency

- Be concise. No summaries at the end of responses — the user can read the diff/output.
- Do not repeat context back to the user. Skip preambles like "Sure, I'll..." or "Great question...".
- When a task is done, stop. Do not add suggestions or next-step commentary unless asked.
- Default to no comments in code. Only add one when the WHY is non-obvious.
- Do not create documentation files or README files unless explicitly requested.

## Context management

- Proactively use `/compact` when the conversation context is getting large (approaching 80% full).
- Prefer targeted reads over reading entire files. Use line ranges when possible.
- For exploration tasks, use Glob or Grep before reading files.
- Do not re-read files that were already read in the same session unless they changed.

## Task approach

- Do not over-engineer. Solve only what was asked, no extra abstractions.
- Do not add error handling for scenarios that can't happen.
- No backwards-compatibility shims for removed code — delete cleanly.
- Three similar lines is better than a premature abstraction.
