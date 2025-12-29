## Reliability Decisions

1. AI is used only where rule-based logic fails
2. Every AI output is schema-validated
3. Failures halt execution, not propagate silently
4. Debugging is node-level, not log archaeology
5. The system assumes AI will fail sometimes

This mindset makes automation safe.
