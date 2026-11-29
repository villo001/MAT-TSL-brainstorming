# Documentazione Tecnica - Mediterranean Atomic Tales: The Sunken Lands

## Home documentazione su GitHub Pages

<https://villo001.github.io/MAT-TSL-brainstorming/>

## Stack Tecnologico
- **Engine:** Godot Engine 4.7.2 (target)
- **Modelli AI:** OpenRouter / Modelli Gratuiti
- **Licenza:** CC0 1.0 Universal (design IP‑safe)
- **Ambientazione:** Italia post‑apocalittica, 2287

## Configurazione Jekyll
- **File di configurazione:** `_config.yml` (radice)
- **Layout predefinito:** `default`
- **Front matter richiesto:** `layout: default` e `title:` per ogni pagina
- **Include:** `docs`, `_layouts`, `_config.yml`
- **Esclusioni:** `README.md`, `ROADMAP.md`, `LICENSE`, `AGENTS.md`, `temp/`, `qqq*`

## Workflow di Build (GitHub Actions)
- `.github/workflows/jekyll-gh-pages.yml`
- `actions/checkout@v5`
- `actions/configure-pages@v6`
- `actions/jekyll-build-pages@v1`
- `actions/upload-pages-artifact@v3`
- `actions/deploy-pages@v5`

## Struttura dei Documenti (docs/)
- `docs/HIGH_CONCEPT.md`
- `docs/WORLD_AND_LORE.md`
- `docs/GAMEPLAY_MECHANICS.md`
- `docs/FEASIBILITY_AND_SCOPE.md`
- `docs/GDD.md`
- `docs/BRAINSTORMING_ARCHIVE.md`
- `docs/ROADMAP.md`
- `docs/index.md` (homepage)

## Navigazione Rapida
- [Logline e Pilastri](docs/HIGH_CONCEPT.md#logline)
- [Ambientazione e Lore](docs/WORLD_AND_LORE.md#ambiente-italiana)
- [Meccaniche di Gioco](docs/GAMEPLAY_MECHANICS.md#core-loop)
- [Analisi di Fattibilità e Scope](docs/FEASIBILITY_AND_SCOPE.md#rischi--criticità)
- [Game Design Document](docs/GDD.md#gdd--mediterranean-atomic-tales-the-sunken-lands)
- [Archivio Brainstorming](docs/BRAINSTORMING_ARCHIVE.md)
- [Roadmap](docs/ROADMAP.md)

## Note Importanti
- Non ridurre lo scope del progetto: tutte le fasi di design descrivono il gioco completo.
- L'implementazione seguirà un approccio bottom‑up: più prototipi limitati e incrementali.
- I prototipi servono a validare singoli sistemi, non a definire lo scope finale.
