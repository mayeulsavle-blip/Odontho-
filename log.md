# Log

Append-only chronological record of all wiki operations.

Quick parse: `grep "^## \[" log.md | tail -10`

---

## [2026-05-08] ingest | T.6 Respiratory System – Physiotherapy (Parts 1 & 2, 2026)

- Source: raw/respiratory-system-physiotherapy.pdf (PDF, 4.4 MB, 864 lignes extraites)
- Pages créées:
  - wiki/sources/respiratory-system-physiotherapy.md
  - wiki/concepts/pulmonary-ventilation.md
  - wiki/concepts/gas-diffusion.md
  - wiki/concepts/oxygen-transport.md
  - wiki/concepts/co2-transport.md
  - wiki/concepts/respiratory-regulation.md
  - wiki/concepts/pulmonary-volumes.md
- Pages mises à jour: wiki/overview.md, index.md
- Notes: Cours complet de physiologie respiratoire (kinésithérapie). Couvre les 4 processus : ventilation, diffusion, transport O₂/CO₂, régulation. Lacunes identifiées : valeurs numériques de référence spirométriques, valeurs PO₂/PCO₂ normales, pathologies, effet Haldane.

## [2026-05-07] admin | Wiki initialized

- Files created: CLAUDE.md, index.md, log.md
- Directory structure defined: raw/, wiki/entities/, wiki/concepts/, wiki/sources/, wiki/analyses/
- Notes: Initial setup. No sources ingested yet. Wiki is ready for first ingest.
