# Contributing

Contributions are welcome when they improve intent fidelity, voice calibration,
claim discipline, multilingual usefulness, or validation coverage.

## Before opening a pull request

1. Add or update a case in `references/test-cases.md` before changing behavior.
2. Keep author- and brand-specific voices out of the distributed skill.
3. Preserve uncertainty and do not add detector-evasion guarantees.
4. Keep `SKILL.md` concise; place detailed guidance in `references/`.
5. Run the Agent Skill validator and include the result in the pull request.

For behavior changes, include a before/after case and explain which supplied
fact, limit, commitment, or voice signal supports every material edit. Label
illustrative examples as illustrative; do not present them as user evidence.

Do not submit private writing samples, personal voice profiles, secrets, or
content you do not have permission to publish.
