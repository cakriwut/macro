# Path-scoped rules

Rules are short, enforceable instructions for code in a specific area. They
complement—not duplicate—the root guide and coding baseline.

## Add or change a rule

1. Confirm the invariant from code, tests, or an owner-approved architecture
   decision. State the failure it prevents.
2. Put it in the narrowest rule that covers every affected file. Use a global
   rule only for a requirement every task must know.
3. Prefer naming the existing helper, source of truth, or established pattern.
   Say what to do and what to avoid.
4. Add or update a test, lint, type constraint, or repository check when the
   invariant can be enforced mechanically.
5. Link longer rationale and catalogs in `docs/`; keep the rule concise.
6. Check for overlap and contradictions with existing guidance and update the
   canonical rule rather than creating a duplicate.

## Template

Use [`../templates/rule.md`](../templates/rule.md). Its frontmatter is an
example for clients that support `paths` and `alwaysApply`; adapt it to the
agent clients supported by the project.

## Rule review

- Paths are narrow, valid, and match the files that need the rule.
- The rule is actionable and contains no unverified assumptions.
- Its check is executable or describes a concrete review step.
- No production-only secrets, personal data, or sensitive customer examples
  appear in it.
- The applicable check runs in local validation or CI where practical.
