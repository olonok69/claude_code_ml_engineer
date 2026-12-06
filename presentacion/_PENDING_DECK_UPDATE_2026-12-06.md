# Pending deck update — methodology revision 2026-12-06.3

The decks were **not** rebuilt for this revision: the build is two steps per language
(`build_pptx.py` then `merge_manual_slides.py`) and the slide counts (40 = 37 generated + 3 manual)
are deliberate. This file lists the text that should change, so the next rebuild can apply it in one
pass. What changed and why: `docs/ai-agents-code-methodology/METHODOLOGY_REVISION.md`.

How to apply: edit the Spanish string in `presentacion/build_pptx.py`, then replace the matching
**key** in `presentacion/translations_en.py` (the key is the full Spanish line as emitted, including any
`▸  ` prefix) and its English runs. Rebuild both languages; `--lang en` lists any line it could not
translate. No slide is added or removed, so `MANUAL_AT` in `merge_manual_slides.py` does not change.

## 1. Parte 2 · 08 — "El flujo real de 11 etapas" (`stages` list)

| Stage | Current (ES — the translation key) | New ES | New EN |
|---|---|---|---|
| 6 | `Implementar: TDD RED → GREEN, mínimo` | `Implementar: RED congelado → GREEN, mínimo` | `Implement: frozen RED → GREEN, minimal` |
| 11 | `Revisión bot + persistir lecciones` | `Revisión bot + persistir (items de conocimiento)` | `Bot review + persist (knowledge items)` |

Why: the new guardrail "the author does not move its own goalposts" (RED assertions frozen; the
test-integrity gate) and step 11 Persist now writing one knowledge item per file, with its domain.
Both labels must still fit the 5.1-inch label box at 11.5 pt — check by eye after the rebuild.

## 2. Parte 2 · 11 — "Sincronizar máquinas (B): compartir sobre S3" (panel "Las reglas que lo hacen seguro")

| Current (ES key) | New ES | New EN runs |
|---|---|---|
| `▸  Versionado = 30 días, no merge · protege pull Y push` | `▸  Versionado = 30 días, no merge · guardia v2: cada fichero, pull Y push` | `("▸  ", "Versioning = 30 days, not a merge · guard v2: every file, pull AND push")` |

Optional, same slide, coral panel "Lo específico de los agentes: la máquina tiene rol" — append a third
bullet only if it fits the 1.32-inch panel (otherwise leave as is):

- ES: `Conflicto (push exit 4 / pull exit 6) = fusionar + --mark-merged, nunca --allow-clobber`
- EN: `Conflict (push exit 4 / pull exit 6) = merge + --mark-merged, never --allow-clobber`

## 3. Parte 3 · 12d — "Cómo se usa — y dónde se engancha" (code block)

| Current (ES key) | New ES | New EN |
|---|---|---|
| `/kg-refresh        # reconstruir (barato)` | `/kg-refresh        # reconstruir (publisher, ~1 h)` | `/kg-refresh        # rebuild (publisher, ~1 h)` |

Why: "cheap" was wrong — a refresh costs about an hour and ~100 naming judgements, runs only on the
publisher, and only a third to a half of the hand-authored community names survive it.

## 4. Cierre — "De asistente a sistema" (`cards2`, card 7)

| Current (ES key) | New ES | New EN |
|---|---|---|
| `Starter-kit probado en Copilot; machine-sync con guardrails.` | `Starter-kit probado en Copilot; registro compartido con guardia v2.` | `Starter-kit proven on Copilot; shared record with guard v2.` |

## 5. Speaker guides (not the deck)

`GUIA_PRESENTACION.md` / `_EN.md` narrate the slides above. When the deck is rebuilt, add one spoken
line to each of the three slides:

- Flow (§08): *"Desde diciembre, cuando un test está en RED queda congelado: si el agente lo afloja para
  ponerlo verde, una puerta lo para y solo el humano lo aprueba."* / *"Since December, once a test is
  RED it is frozen: if the agent loosens it to go green, a gate stops it and only the human can approve
  it."*
- S3 (§11B): *"El guardia protege cada fichero en las dos direcciones; un conflicto se fusiona, no se
  gana."* / *"The guard protects every file in both directions; a conflict is merged, not won."*
- Graph (§12d): *"Refrescar el grafo no es barato: una hora y unos cien nombres, solo en el
  publisher."* / *"Refreshing the graph is not cheap: an hour and about a hundred names, publisher
  only."*

## Not changing

Slide counts, the three manual slides, the Part 1 slides, the Copilot transfer slide (its five rules
are unchanged) and the graph figures (507 nodes · 35 communities describe the course's own sample
graph, not the production one).
