# Breadcrumb

[Home](../README.md) > [Docs](README.md) > [Game Design Document (GDD)](GDD.md)

---

# GDD — Mediterranean Atomic Tales: The Sunken Lands

**Ultimo aggiornamento:** 2026-11-29  
**Stato:** bozza

## Scopo del documento

Questo documento sintetizza il Game Design Document completo: gameplay, progressione, UI/UX, level design, milestones e relazioni tra i sistemi. È il riferimento centrale per il team di sviluppo e per l'allineamento tra i diversi documenti (HIGH_CONCEPT, WORLD_AND_LORE, GAMEPLAY_MECHANICS, FEASIBILITY_AND_SCOPE).

---

## 1. Game Design Document Overview

- **Genere:** RPG open world in prima persona, survival, biopunk leggero.
- **Target:** Giocatori di RPG e survival, fan di Fallout e ambientazioni post‑apocalittiche italiane.
- **Core Vision:** Unire esplorazione narrativa stile Fallout con survival estrema in ambiente arido, un sistema di crafting basato su Eliobionti e una trama centrale di identità sintetica.

---

## 2. Core Gameplay Loop

1. **Esplora** il Deserto Adriatico (dune, rovine, micro‑ambienti).
2. **Raccogli** risorse: plastica, alluminio, legno, viti, adesivo, ingranaggi, Eliobionti.
3. **Crafta** al Player Home o nei banchi da lavoro: armi, moduli energia, equipaggiamento.
4. **Gestisci** energia bioelettrica (biopannelli, bionuclei, biocelle) e risorse idriche.
5. **Scegli** alleanze con fazioni locali o potenze fuori mappa.
6. **Scopri** l'identità sintetica del protagonista e prendi decisioni che influenzano il finale.

---

## 3. Fazioni e Relazioni

- **Venezia, Abbazia di Pomposa, Porto Garibaldi, Porto Corsini, Ravenna, Popolo del Deserto** – ciascuna con obiettivi autonomi e meccanismi di reputazione.
- **Ferrara** – potenza fuori mappa con conflitto latente (guerra fredda); controlla un avamposto limitato sulla costa.  
- **Bologna** – avamposto locale nella zona bolognese, sede dell'Università di Bologna; non è una fazione giocabile completa.

---

## 4. Livello di Difficoltà e Scalabilità

- **Difficoltà base:** Media (Fallout 4‑like).  
- **Scalabilità:**  
  - **Easy:** Riduci dune, aumenta acqua, riduci penalità di fame.  
  - **Hard:** Aggiungi tempeste di polvere, riduci rifornimenti, aumentare penalità di caldo.  
  - **Hardcore:** Nessun HUD, risorse estremamente scarse, permadeath per il protagonista.

---

## 5. Decisione di progettazione in corso

- Il progetto è in fase di progettazione del gioco finale.
- Lo scope non verrà ridotto per semplificare l'implementazione.
- Le decisioni di design devono descrivere il gioco completo, incluse fazioni, meccaniche e contenuti previsti.
- L'implementazione seguirà un approccio bottom-up: più prototipi limitati e incrementali, ciascuno con obiettivi chiari.
- I prototipi servono a validare singoli sistemi, non a definire lo scope finale.

## 6. Milestone & Scadenze (Timeline)

| Milestone | Scadenza | Contenuto |
|---|---|---|
| **MVP Core Loop** | 2026‑12 | Mappa 1×1 km, esplorazione base, crafting base, primo obiettivo |
| **MVP Fazioni** | 2027‑03 | 3 fazioni con missioni base, reputazione semplice |
| **MVP Crafting** | 2027‑06 | Sistema completo di crafting con Eliobionti, biopannelli, armi modificate |
| **MVP Finale** | 2027‑09 | Finali apparenti (Porto Corsini) + primo finale reale (scoperta sintetico) |
| **Polish & Polish** | 2027‑12 | Bug‑fix, ottimizzazione, documentazione finale |

---

## 7. UI/UX Considerations

- **HUD:** Minimalista, solo barra energia bioelettrica, barra idrica, mappa mini.
- **Inventory:** Grid con icone di risorse e equipaggiamento, filtri per "bioelettrico", "materiali", "munizioni".
- **Dialogue System:** Albero di scelte con conseguenze permanenti (reputazione, accesso a zone).

---

<small>Breadcrumb aggiunta in alto. File vivo: sviluppare nei prossimi sprint.</small>