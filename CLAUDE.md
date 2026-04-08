# Spec-First Development Rules

Before implementing any feature:
1. Write a spec first (use templates in /templates/)
2. Define acceptance criteria using Given/When/Then
3. List edge cases and non-goals
4. Get the spec reviewed before coding

## Spec Template
Use the feature spec template at templates/feature-spec.md

## When AI generates code:
- AI must follow the spec exactly — no surprise features
- AI must not change field names or add fields not in the spec
- AI must handle all edge cases listed in the spec
- Each PR should reference the spec it implements

Learn more: https://spec-coding.dev
