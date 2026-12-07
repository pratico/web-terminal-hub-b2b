<img width="1063" height="794" alt="image" src="https://github.com/user-attachments/assets/7fd0b999-3f1d-4430-8953-328f4ba72c01" /># Web Terminal Hub — Local Linux Process, Bash Session & Real-Time System Orchestrator

🇬🇧 / 🇺🇸 **ENGLISH** | [🇮🇹 Vai alla versione in Italiano](#-italiano)

[![Portfolio](https://img.shields.io/badge/Portfolio-antoniangeloflore.com-0d6efd?style=flat-square)](https://antoniangeloflore.com)
[![Stack](https://img.shields.io/badge/Stack-Node.js%20%7C%20Vue%203%20TS%20%7C%20Socket.IO%20%7C%20Linux%20Bash-198754?style=flat-square)](https://github.com/pratico)
[![Architecture](https://img.shields.io/badge/Architecture-Local--First%20Island%20Hub-dc3545?style=flat-square)](https://antoniangeloflore.com)

## Product Overview

**Web Terminal Hub** is a local-first operational productivity hub built for **Linux environments** (requiring a native **Bash shell**), engineered to let developers, sysadmins, and single-operator SaaS founders manage multiple local microservices, daemons, recurring Bash commands, and live system telemetry from a single centralized browser interface.

It combines a deterministic **Node.js + Express + `node-pty` + `xterm.js`** terminal workspace with a collapsible, aaPanel-style **Vue 3 + TypeScript + Chart.js** real-time monitoring dashboard mounted in **Island Architecture**—delivering live CPU/RAM trends, active TCP port discovery, and instant process control without bloating or interfering with native shell streams.

**Target Audience:** Single-operator B2B SaaS builders, technical agencies, DevOps/operations teams, and SMEs looking to eliminate CLI friction and monitor complex multi-app environments with minimal cognitive load.

## The Problem Solved

Managing multiple local Node.js, Python, or PHP services on a Linux workstation creates daily operational bottlenecks:

- **Repetitive manual CLI typing:** Re-typing startup flags, log tailing commands, and Git/sync sequences dozens of times a day wastes time and introduces human typos.
- **Scattered, untracked terminal sessions:** Switching back and forth across dozens of open terminal tabs to check which service is running drains focus and slows down debugging.
- **Zero visibility on active ports and resource spikes:** Spotting which local app is bound to which port or causing CPU/RAM spikes normally requires running separate CLI tools (`htop`, `ss`, `ps`).
- **Context loss across restarts:** System reboots or interrupted work sessions force the operator to manually reconstruct the entire local workspace from scratch.

**Web Terminal Hub** eliminates these frictions at the root: recurring Bash commands become reusable one-click assets, live system metrics and listening ports are surfaced in a **Vue 3 + TypeScript** dashboard, and session states persist atomically on disk with zero external database overhead.

<img width="1063" height="794" alt="image" src="https://github.com/user-attachments/assets/9e98e6fd-97de-4978-8f2b-00f81357418d" />
**Dashboard overview (interface localized in Italian for the domestic market).**

## Operator Workflow

1. **Local Hub Launch:** Start the lightweight Node.js service on your Linux machine and open the control dashboard in your local browser.
2. **Real-Time System & Port Telemetry (Vue 3 + TS):** Monitor live CPU %, RAM usage, Load Average, uptime, 60-second Chart.js trends, and active listening TCP ports resolved directly to their project folder names via Linux `/proc`.
3. **Session & Project Organization:** Create, label, color-group, and drag-and-drop terminal sessions by application, microservice, or environment—with a collapsible sidebar and one-click expand/collapse across all terminals.
4. **One-Click Process & Command Control:** Launch custom commands (e.g., `npm run dev`), trigger `Ctrl+C` interrupts, or jump directly to any shell straight from the Vue 3 dashboard.
5. **Atomic JSON State Persistence:** Session metadata, working directories, command presets, colors, and terminal heights are persisted atomically on local JSON storage—zero external DB required.

## Key Features & Operational Benefits (ROI)

- **aaPanel-Style Live Dashboard (Vue 3 + TypeScript + Chart.js):** Real-time CPU/RAM KPI cards, 60s rolling line chart, and active listening ports sorted by startup time or port number.
- **Isolated Socket.IO Multi-Namespace Telemetry (`/metrics`):** System metrics stream over a dedicated Socket.IO namespace throttled to 2s (only when clients are connected), keeping high-throughput `xterm.js` terminal streams completely unaffected.
- **Linux `/proc` App Discovery:** Automatically resolves listening TCP ports to their actual project directory name and process startup timestamp without root privileges or extra npm dependencies.
- **Centralized Multi-App Control & Quick Actions:** Filter dozens of shells in real time, jump directly to any terminal, send `Ctrl+C` (`SIGINT`), or execute quick commands (`npm run dev`) with a single click.
- **Zero-DB Atomic Persistence:** Local atomic writes preserve sessions, custom colors, layout order, and reusable command presets across restarts.
- **Island Architecture (Zero Bloat):** The Vue 3 + TypeScript dashboard is compiled via Vite into `/public/vue/` and mounted cleanly on an isolated DOM node, preserving instant responsiveness and full separation of concerns.

## High-Level Technology Stack

- **Backend & Shell Orchestration:** Node.js, Express 5, `node-pty`, Socket.IO (multi-namespace `/` and `/metrics`), native Linux `/proc` & `ss` telemetry, atomic JSON persistence.
- **Real-Time Dashboard (Island Architecture):** Vue 3 (Composition API, `<script setup lang="ts">`, `<Teleport>`, `<style scoped>`), TypeScript, Vite, Chart.js.
- **Terminal & Workspace UI:** `xterm.js` (`xterm-addon-fit`), OSC 133 shell busy/idle detection, Bootstrap 5.
- **Runtime Environment:** Linux (Ubuntu, Linux Mint, Debian) + native Bash shell (`/bin/bash`).

## Requirements

- **Linux** Operating System (Ubuntu, Linux Mint, Debian, or compatible)
- **Bash Shell** (`/bin/bash`)
- **Node.js** (v18+ recommended)

## Confidentiality Notice & B2B Inquiries

🔒 **Proprietary Software Asset (All Rights Reserved)**: This repository serves as a functional and architectural showcase within the Professional Portfolio (https://antoniangeloflore.com — **note:** *video pitches are currently in Italian; both the portfolio portal and B2B technical delivery are available in English*). For operational security and NDA compliance, the source code and internal packaging are not publicly exposed.

🤝 **Custom B2B Pipelines & White-Label Inquiries:** Available for custom ETL/outreach automation, white-label SaaS licensing, and asynchronous technical consultations (no calls required). Connect via [antoniangeloflore.com](https://antoniangeloflore.com) or [LinkedIn](https://www.linkedin.com/in/antoniangelo-f-30003622/).

---

<a name="-italiano"></a>
## 🇮🇹 ITALIANO

# Web Terminal Hub — Orchestratore Locale di Processi Linux, Sessioni Bash e Monitor Real-Time

## Panoramica del Prodotto

**Web Terminal Hub** è uno strumento di produttività operativa **local-first** progettato per ambienti **Linux** (con **shell Bash** attiva), pensato per consentire a sviluppatori, sistemisti e founder tecnici di gestire molteplici applicazioni locali, microservizi, comandi ricorrenti e telemetria di sistema da un'unica interfaccia browser centralizzata.

L'applicazione unisce uno spazio di lavoro multi-terminale deterministico (**Node.js + Express + `node-pty` + `xterm.js`**) a una dashboard di monitoraggio real-time collassabile in stile aaPanel costruita in **Vue 3 + TypeScript + Chart.js** con approccio **Island Architecture**: grafici live CPU/RAM, rilevazione porte TCP attive e controllo rapido dei processi senza appesantire né interferire con i flussi dei terminali.

**Destinatari:** Sviluppatori e founder SaaS che gestiscono più applicazioni in autonomia, PMI, agenzie digitali e team operativi che vogliono ridurre il carico cognitivo e governare uno stack multi-servizio con la velocità di un intero team.

## Il Problema Risolto

Chi lavora quotidianamente su workstation Linux con molteplici servizi Node.js, Python o PHP si scontra ogni giorno con gli stessi attriti:

- **Comandi digitati a mano decine di volte al giorno:** ridigitare flag di avvio, comandi di ispezione log e sequenze operative fa perdere tempo ed espone a errori manuali.
- **Sessioni di lavoro sparse e non tracciate:** saltare continuamente da una scheda all'altra del terminale per capire quale servizio sia attivo consuma attenzione e rallenta il debug.
- **Mancanza di visibilità su porte attive e picchi risorse:** capire quale progetto occupa una porta o sta saturando CPU/RAM richiede normalmente utility separate (`htop`, `ss`, `ps`).
- **Perdita di stato dopo riavvii o interruzioni:** ogni riavvio costringe a ricostruire manualmente da zero l'intero contesto dei terminali aperti.

**Web Terminal Hub** elimina questi attriti alla radice: i comandi Bash ricorrenti diventano risorse riutilizzabili con un clic, la telemetria live è integrata nella dashboard **Vue 3 + TypeScript** e lo stato persiste in modo atomico su JSON senza bisogno di database esterni.

<img width="1063" height="794" alt="image" src="https://github.com/user-attachments/assets/1e7b4046-b816-45ac-ba9f-67d2feefa0cf" />

## Come Funziona (Flusso Operativo Utente)

1. **Avvio dell'hub locale:** L'operatore avvia il servizio Node.js sulla propria macchina Linux e apre la dashboard di controllo nel browser locale.
2. **Monitoraggio Sistema e Porte Live (Vue 3 + TS):** Visualizza in tempo reale CPU %, RAM, Load Average, uptime, trend a 60 secondi su Chart.js e porte TCP in ascolto risolte al nome reale della cartella progetto tramite `/proc`.
3. **Organizzazione delle sessioni:** Le sessioni vengono create, etichettate, raggruppate per colore e riordinate tramite drag-and-drop, con sidebar collassabile e comando unico per comprimere/espandere tutti i terminali.
4. **Controllo rapido processi e comandi:** Dalla dashboard Vue 3 è possibile filtrare le shell, saltare subito al terminale desiderato, inviare `Ctrl+C` (`^C`) o lanciare comandi rapidi personalizzabili (es. `npm run dev`) con un clic.
5. **Persistenza atomica su JSON:** Configurazioni, directory di lavoro, colori, altezze e preset dei comandi vengono salvati atomicamente su disco, senza dipendenze da database esterni.

## Funzionalità Principali & Vantaggi Operativi (ROI)

- **Dashboard Live stile aaPanel (Vue 3 + TypeScript + Chart.js):** Card KPI in tempo reale per CPU/RAM/Load/Shell, grafico a linee scorrevole sugli ultimi 60 secondi e lista porte attive ordinabile per orario di avvio o numero porta.
- **Telemetria Socket.IO Isolata (`/metrics`):** Canale WebSocket dedicato con throttling a 2 secondi (attivo solo con client connessi), totalmente separato dal traffico `xterm.js` dei terminali.
- **Rilevazione App via Linux `/proc`:** Associa automaticamente ogni porta in ascolto alla cartella del progetto e all'orario di avvio del processo senza privilegi root né librerie esterne.
- **Controllo Multi-App con Azioni Rapide:** Ricerca istantanea tra decine di shell, salto diretto al terminale, invio `Ctrl+C` ed esecuzione immediata di comandi salvati o rapidi.
- **Persistenza Atomica Zero-DB:** Salvataggio sicuro su file JSON locali per riprendere immediatamente il lavoro dopo ogni riavvio.
- **Island Architecture:** La dashboard Vue 3 + TypeScript è compilata con Vite in `/public/vue/` e montata in isolamento, garantendo zero collisioni CSS/JS e massima reattività.

## Tecnologie Utilizzate (Ad Alto Livello)

- **Backend & Orchestrazione Shell:** Node.js, Express 5, `node-pty`, Socket.IO (multi-namespace `/` e `/metrics`), telemetria nativa Linux (`os`, `/proc`, `ss`), persistenza atomica JSON.
- **Dashboard Real-Time (Island Architecture):** Vue 3 (Composition API, `<script setup lang="ts">`, `<Teleport>`, `<style scoped>`), TypeScript, Vite, Chart.js.
- **Workspace Terminali:** `xterm.js` (`xterm-addon-fit`), rilevazione stato shell `OSC 133`, Bootstrap 5.
- **Ambiente:** Linux (Ubuntu, Linux Mint, Debian) + Bash (`/bin/bash`).

## Requisiti

- Sistema operativo **Linux** (Ubuntu, Linux Mint, Debian o compatibili)
- **Bash Shell** (`/bin/bash`)
- **Node.js** (v18+ consigliata)

## Nota di Riservatezza & Contatti B2B

🔒 **Asset Software Proprietario (Tutti i diritti riservati):** Questo repository ha finalità di presentazione funzionale e architetturale per il Portfolio Professionale ([https://antoniangeloflore.com](https://antoniangeloflore.com)). Per ragioni di sicurezza operativa (orchestrazione shell locale) e accordi di riservatezza (NDA), il codice sorgente e le specifiche infrastrutturali non sono esposti pubblicamente.

🤝 **Automazioni B2B su Misura & Collaborazioni:** Disponibile per architetture backend/ETL personalizzate, tool operativi asincroni e licenze White-Label (operatività asincrona senza call).
* **Portfolio & Video Pitch Tecnici:** [https://antoniangeloflore.com](https://antoniangeloflore.com)
* **Contatto diretto su LinkedIn:** [LinkedIn](https://www.linkedin.com/in/antoniangelo-f-30003622/).
