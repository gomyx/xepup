# tipaj design notes

These design notes explain why tipaj keeps its collate watch report sorted, small and free of runtime dependencies.

Scope: collate watch for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- NULL comparisons need IS NULL, not =, so the parser treats that case explicitly.
