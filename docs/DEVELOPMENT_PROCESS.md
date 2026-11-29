# Development Process – Mediterranean Atomic Tales: The Sunken Lands

**Document purpose**  
Questo documento descrive il processo di sviluppo standard dell’industria videoludica, adattato al progetto MAT:TSL. È pensato per guidare il team dalla fase di ideazione fino al lancio e al post‑launch, definendo fasi, deliverable, ruoli e strumenti chiave.

---

## 1. Overview

| Elemento | Descrizione |
|----------|-------------|
| **Obiettivo principale** | Realizzare un action RPG open‑world in prima persona ambientato in un’Italia post‑apocalittica, con meccaniche di survival, crafting e narrazione centrica. |
| **Fase attuale** | Pre‑produzione (definizione del design, prototipi graybox, validazione tecnica). |
| **Referenti** | *GDD*, *FEASIBILITY_AND_SCOPE.md*, *BRAINSTORMING_ARCHIVE.md*. |
| **Documenti di riferimento** | HIGH_CONCEPT.md, WORLD_AND_LORE.md, GAMEPLAY_MECHANICS.md. |
| **Principali artefatti** | Game Design Document, Prototipi graybox, Asset pipeline, QA plan, Release checklist. |

---

## 2. Phase 1 – Concept & Ideation  

| Sub‑step | Attività | Output | Durata tipica |
|----------|----------|--------|---------------|
| **2.1 Idea generation** | Brainstorming su meccaniche core, tema, USP, riferimento a titoli (Fallout 4). | Idea brief, lista di feature “must‑have”. | 1‑2 settimane |
| **2.2 Market & feasibility research** | Analisi di mercato, benchmark di giochi simili, verifica licenze e compatibilità Godot 4.7.2. | Report di fattibilità, lista di rischi tecnici. | 1‑2 settimane |
| **2.3 High Concept** | Redazione di logline, elevator pitch, 4‑5 pilastri di gameplay, USP. | HIGH_CONCEPT.md (logline, USP, target audience). | 1 settimana |
| **2.4 Stakeholder review** | Condivisione con il team, raccolta feedback, eventuale revisione. | Versione approvata del High Concept. | 1 settimana |

**Deliverable finale**: *Concept Package* (High Concept, Pitch Deck, Idea brief).

---

## 3. Phase 2 – Pre‑production  

| Sub‑step | Attività | Output | Durata tipica |
|----------|----------|--------|---------------|
| **3.1 Game Design Document (GDD) v1** | Definizione di tutti i sistemi (core loop, progressione, UI/UX, level design, fasi narrative). | GDD v1 (documento completo). | 4‑6 settimane |
| **3.2 Technical Design Document (TDD)** | Scelta del motore, architettura di code, dipendenze, pipeline di asset, toolchain. | TDD (diagrammi, specifiche tecniche). | 2‑3 settimane |
| **3.3 Art Bible** | Definizione di stile visivo, palette colori, tipologia di asset (ambienti, personaggi, UI). | Art Bible (PDF/MD). | 2‑3 settimane |
| **3.3 Prototipo graybox** | Implementazione di un prototipo minimale con: <br>• Movimento FPS base <br>• Primo banco crafting <br>• Avamposto di partenza (Bologna) <br>• Una fazione (Porto Corsini). | Prototipo playable (1×1 km). | 4‑6 settimane |
| **3.4 Vertical Slice plan** | Definizione di cosa includere nella vertical slice (arte, audio, gameplay, UI). | Vertical Slice spec (lista di asset, funzionalità). | 1 settimana |
| **3.5 Roadmap & Milestones** | Creazione della roadmap con milestone (MVP Core Loop, MVP Fazioni, MVP Crafting, MVP Finale). | Roadmap iniziale (vedi file ROADMAP.md). | 1 settimana |

**Deliverable finale**: *Pre‑production Package* (GDD, TDD, Art Bible, Prototipo graybox, Roadmap).

---

## 4. Phase 3 – Production  

| Sub‑step | Attività | Output | Durata tipica |
|----------|----------|--------|---------------|
| **4.1 Asset creation** | Modellazione 3D, texturing, animazione, creazione di ambienti, personaggi, UI, effetti particellari. | Asset library (meshes, textures, rigs, animazioni). | 12‑24 mesi (a seconda della scala). |
| **4.2 Gameplay programming** | Implementazione di: <br>• Core loop (esplora, raccogli, crafta, gestisci energia) <br>• Sistema di energia bioelettrica <br>• Classi sintetiche (Bioelettrica, Tossica, Mutageno) <br>• Sistema di crafting e inventory <br>• AI delle fazioni e NPC. | Codice sorgente funzionante per i sistemi core. | 12‑18 mesi |
| **4.3 Level design** | Costruzione di livelli (zone desertiche, rovine, insediamenti) con layout, scripting di eventi, posizionamento di oggetti e nemici. | Map editor files, livelli testabili. | 6‑12 mesi |
| **4.4 Audio & sound design** | Creazione di colonne sonore, effetti sonori, voice‑over, integrazione audio engine. | Asset audio, mix finale. | 6‑9 mesi |
| **4.5 UI/UX implementation** | Realizzazione dell’HUD, menù, inventory grid, dialoghi, sistemi di scelta. | UI mockup → UI final, integrazione con engine. | 4‑6 mesi |
| **4.6 QA & Playtesting interno** | Test di playability, bug tracking, bilanciamento preliminare. | Report di bug, lista di priorità. | Continuo (sprint). |

**Deliverable finale**: *Alpha Build* (feature complete, ma con asset grezzi e bilanciamento preliminare).

---

## 5. Phase 4 – Alpha  

| Sub‑step | Attività | Output | Durata tipica |
|----------|----------|--------|---------------|
| **5.1 Feature Complete** | Tutte le meccaniche progettate sono implementate (anche se buggate). | Alpha Build (tutte le feature presenti). | 2‑6 mesi |
| **5.2 Internal QA** | Test sistematico, regression testing, ottimizzazione performance. | Bug database, lista di problemi critici. | 1‑2 mesi |
| **5.3 Closed Beta (internal/external)** | Test con piccolo gruppo di tester (team, community chiusa). | Feedback su usabilità, bug, bilanciamento. | 1‑2 mesi |
| **5.4 Iterazione** | Correzione bug critici, ottimizzazione, raffinamento gameplay. | Alpha Build aggiornato (Alpha 2). | 1‑3 mesi |

**Deliverable finale**: *Alpha Release Candidate* (feature complete, bug critico risolto).

---

## 6. Phase 5 – Beta  

| Sub‑step | Attività | Output | Durata tipica |
|----------|----------|--------|---------------|
| **6.1 Content Complete** | Tutti gli asset finali (arte, audio, livelli) sono integrati. | Beta Build (asset finali). | 2‑4 mesi |
| **6.2 Closed Beta** | Test con un gruppo più ampio (community, streamer). | Report di bug, metriche di performance. | 1‑2 mesi |
| **6.2 Open Beta (opzionale)** | Rilascio pubblico limitato per raccogliere più feedback. | Beta Build pubblico, piano di comunicazione. | 1‑2 mesi |
| **6.2 Iterazione** | Fix di bug, bilanciamento finale, ottimizzazione. | Beta Build finale (Beta 2). | 1‑3 mesi |

**Deliverable finale**: *Beta Release Candidate* (tutto il contenuto è completo, bug critico risolto).

---

## 7. Phase 6 – Gold / Release Candidate  

| Sub‑step | Attività | Output | Durata tipica |
|----------|----------|--------|---------------|
| **7.1 Certification** | Verifica di conformità a piattaforme (Steam, GOG, console), build finale per ciascuna piattaforma. | Build Gold Master per ogni piattaforma. | 2‑4 settimane |
| **7.2 Day‑One Patch** | Preparazione di patch per problemi riscontrati in fase di testing finale. | Patch Day‑One. | 1‑2 settimane |
| **7.3 Marketing & PR** | Trailer, screenshot, press kit, campagne social, pre‑order (se previsto). | Materiale marketing, calendario lancio. | 1‑2 mesi |
| **7.4 Release Readiness Checklist** | Verifica di tutti i checklist (build, certificazione, localizzazione, supporto). | Checklist completata, firma di release. | 1 settimana |

**Deliverable finale**: *Gold Master* (build definitiva, pronta per il lancio).

---

## 8. Phase 7 – Launch  

| Attività | Descrizione |
|----------|-------------|
| **Lancio** | Pubblicazione su Steam/GOG/console, attivazione della pagina store, monitoraggio live. |
| **Supporto post‑lancio** | Hotfix immediati, monitoraggio telemetria (crash, FPS, retention). |
| **Comunità** | Aggiornamenti regolari, Q&A, eventi in‑game. |

---

## 9. Phase 10 – Post‑Launch & Live Ops  

| Attività | Descrizione |
|----------|-------------|
| **Patch & Update** | Rilascio di patch per bug, bilanciamento, contenuti aggiuntivi. |
| **DLC / Espansioni** | Nuovi contenuti (missioni, mappe, fazioni) per estendere la vita del gioco. |
| **Community Management** | Interazione con la community, gestione forum, social media. |
| **Retention & Monetization (se previsto)** | Eventi stagionali, cosmetici (se compatibile con CC0). |

---

## 10. Ruoli & Responsabilità (RACI)

| Ruolo | Responsabilità principali |
|--------|---------------------------|
| **Lead Game Designer** | Definisce il design, approva milestone, gestisce il GDD. |
| **Producer** | Pianifica timeline, gestisce budget, coordina team. |
| **Programmer (Lead)** | Guida l’architettura tecnica, supervisiona coding. |
| **Artist Lead** | Guida arte, texture, animazione, UI. |
| **Audio Lead** | Gestisce sound design, colonna sonora. |
| **QA Lead** | Pianifica test, gestisce bug tracker. |
| **Community Manager** | Gestisce comunicazione pre‑ e post‑lancio. |

---

## 11. Tools & Pipeline

| Area | Strumenti consigliati |
|-------|----------------------|
| **Version control** | Git (GitHub/GitLab) – branch per feature, release, hotfix. |
| **Project management** | JIRA / Trello / Notion – board per task, milestone, sprint. |
| **Design docs** | Markdown (repo), Google Docs per versioni condivise. |
| **Prototyping** | Godot 4.7.2, scene files, GDScript, editor di level. |
| **Asset pipeline** | Blender (model), Substance Painter (textures), Audacity / FMOD / Wwise (audio). |
| **Testing** | Unit tests (GDScript), Playtest sessions, bug tracker (YouTrack, Linear). |
| **CI/CD** | GitHub Actions per build automatiche (PC, console). |
| **Analytics** | Unity Analytics (se usato) o custom telemetry (Godot). |

---

## 12. Milestones & Deliverables Overview

| Milestone | Descrizione | Data stimata (es.) |
|-----------|-------------|--------------------|
| **M1 – Concept Approved** | High Concept + Pitch Deck | 2026‑12‑15 |
| **M2 – GDD v1 Completed** | Game Design Document completo | 2027‑01‑31 |
| **M3 – Prototype Graybox** | 1×1 km playable, core loop testato | 2027‑03‑15 |
| **M4 – Vertical Slice** | Arte, audio, gameplay base completi | 2027‑06‑30 |
| **M5 – Alpha Release** | Feature complete, bug critico risolto | 2027‑09‑30 |
| **M6 – Beta Release** | Contenuto completo, beta test avviato | 2027‑12‑15 |
| **M7 – Gold Master** | Build finale certificata | 2028‑03‑15 |
| **M8 – Launch** | Rilascio su piattaforme | 2028‑04‑01 |
| **M9 – Post‑Launch 3 mesi** | Prime patch, monitoraggio live | 2028‑07‑01 |

---

## 12. Risk Management & Iteration

* **Scope creep** – mitigato da definizione chiara di “Out of Scope” (FEASIBILITY_AND_SCOPE.md) e da revisione periodica delle milestone.  
* **Compatibilità plugin Godot 4.7.2** – verificata nella checklist (FEASIBILITY_AND_SCOPE.md, §4).  
* **Bottleneck Eliobionti** – mitigazione tramite diversificazione di risorse (acqua, materiali, influenza fazione).  
* **Iterazione** – cicli di playtesting ogni 4‑6 settimane, backlog di bug prioritizzato (P1‑P3).  

---

*Fine del documento.*  

**Nota:** questo file è stato creato in conformità alle regole di sicurezza e gestione del filesystem (scrittura solo in `/tmp/tsl-agent/` o in directory di progetto con autorizzazione).  

---

**Prossima azione:** vorrei proporre un file di *roadmap* per tenere traccia dello stato di completamento delle fasi descritte. Vuoi che lo crei ora (file `docs/ROADMAP.md`)?