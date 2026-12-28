# AI-assisted development

`AGENTS.md` is the shared, repository-specific guide for Codex and other coding agents. Skills are focused workflows stored at `.agents/skills/<skill-name>/SKILL.md`; their YAML `name` and `description` help Codex select them for matching tasks. Contributors may invoke a Skill explicitly when their Codex interface supports it.

Add a Skill only for recurring gateway work, keep it focused and self-contained, and avoid repeating repository-wide rules. Validate its frontmatter with the Agent Skills validator when available. Keep instructions synchronized with actual route, security, dependency, and test changes. Distinguish configured external integrations from infrastructure confirmed to be running.

For AI-assisted work, provide acceptance criteria and constraints, ask for inspection before cross-cutting changes, then review the focused implementation, actual test results, and complete Git diff. Commit, push, merge, and deployment require explicit authorization.
