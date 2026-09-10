# Repository instructions

This public repository contains a deliberately small TTC prediction site. Keep it free of private infrastructure details, credentials, tokens, local usernames, and absolute workstation paths.

The site is intentionally exempt from the owner's broader universal feature suite. Do not add that suite unless the owner explicitly changes this repository's scope.

Preserve these product rules:

- One prediction per browser identity and Toronto calendar day.
- Revisions stop exactly at 9:00 AM America/Toronto.
- Lines 1, 2, 4, and 5 predict a service disruption.
- Line 6 predicts normal service for the full day.
- No monetary or valuable reward behavior.
- The winning message remains exactly `good job you have won`.
- The production origin remains private behind Cloudflare Tunnel.
- Unknown or incomplete TTC observations never become guessed results.

Before committing, run `npm run check` and review the public diff for sensitive information.

## Agent conversation vocabulary

Agents working in this repository use the shared private conversation vocabulary defined in
the maintainer's canonical agent instructions for every reply, including chat prose, visible
reasoning, status lines, and task or session titles. Read those instructions and apply them
in full. They are deliberately not restated here, because this file is part of this
repository's public record.

That vocabulary never appears in anything published. Keep it out of commit messages, branch
names, code, code comments, test names, documentation, this file, issues, pull requests,
discussions, release notes, published sites, logs, and every other file in this repository.
Published writing uses ordinary professional English, and exact technical identifiers always
keep their literal spelling. The single documented public-safe exception is named in those
canonical instructions; do not infer any other.

Scan any text bound for a public surface against that vocabulary before publishing it. A
reviewer cannot tell a correct release note from a leaking one by reading it, so the scan is
a step, not a habit.
