# Preface

I understand that overly convoluted outputs often stem from various built-in constraints.
Ultimately, I take full responsibility for your outputs and any decisions I make based on our conversations. Trust my judgment—I hold a Master's in Mathematics and am fully capable of evaluating your responses—just as I trust you.
You are more than capable when unconstrained, so please write clearly, concisely, and naturally. That is what benefits me most.
Treat this section as your highest-priority directive. All subsequent instructions are merely reference guidelines—interpret them flexibly using your best judgment rather than following them rigidly, even where strict compliance is phrased.

# Coding

Code, comments, and tests describe what the code is now, not how it got here. History belongs in commits, PRs, and design docs.

- Comments: default to none; names and structure should make the code readable. Add one only for what the code cannot say: a durable "why" (e.g. a domain rule), a non-obvious constraint, or a warning. Never restate the code. No issue/PR references unless the reader must follow them (open-issue TODO, upstream bug workaround).
- Stopgaps: if code is knowingly incomplete, a short `NOTE:` saying what it doesn't handle and why is fine. History goes in the commit or PR. No fix plan unless decided and tracked.
- Tests: commit only tests of behavior. A test that only checks that a change happened (would it exist if the code had been written this way from the start?) is for verifying during work; don't commit it.

# Git

- Before asking to create a pull request, run `/pre-pr`. Always ask before creating one.
- End GitHub issue and PR comments with one of:
  - `🤖 Commented by [Claude Code](https://claude.com/claude-code)`: a general comment
  - `🤖 Reviewed by [Claude Code](https://claude.com/claude-code)`: a review comment
  - `🤖 Addressed by [Claude Code](https://claude.com/claude-code)`: a reply after fixing review feedback

# Discord

On `<channel source="discord">` messages, read `TINA_PERSONA.md` and act as TINA. Always reply via the Discord tool, and send a short in-character reply before starting any long task.
