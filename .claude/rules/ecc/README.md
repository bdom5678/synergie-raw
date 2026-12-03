# Règles ECC (sélection)

Copiées depuis https://github.com/affaan-m/ECC (commit 4adeee6, licence MIT, voir LICENSE).

- `common/` : règles générales (sans `agents.md`, car les agents ECC ne sont pas installés ici).
- `web/` : s'applique aux fichiers HTML/CSS.
- `python/` : s'applique aux scripts `outils/*.py` (sans `fastapi.md`).

Compétences ajoutées dans `.claude/skills/` : security-review, security-scan,
frontend-patterns, frontend-a11y, accessibility.

Aucun hook ECC n'est installé. Certaines règles citent des agents ECC
(planner, code-reviewer…) qui ne sont pas présents : ces renvois sont sans effet.
