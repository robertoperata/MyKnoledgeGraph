---
tags:
  - ai-agents
  - code-migration
  - lint
  - technical-debt
  - spotify
  - software-factory
feature:
type: article
author: Tom Barkan-Benkler, Slava Savitskiy (Spotify)
source: https://portal.spotify.com/blog/agents-broke-our-rules
date: 2026-12-20
---

# Our AI agents broke our rules 83% of the time. This is the reason why.

## Sunto

Nelle "software factory" gli agenti aprono pull request e lavorano in sessioni parallele. Seguono file di istruzioni come AGENTS.md, ma quando queste confliggono con il codice circostante vince il codice. Poiché la maggior parte delle organizzazioni ha migrazioni in corso, le codebase mescolano pattern vecchi e nuovi, e gli agenti non distinguono quale sia il legacy.

Esperimento di Spotify: la codebase Android sta passando da RxJava a coroutine Kotlin. Su un modulo migrato in una PR sono stati eseguiti due task (aggiungere un flag a un'interfaccia, scrivere un nuovo handler) sulle versioni pre e post migrazione, con tre modelli e circa 15 tentativi per lato. I prompt non menzionavano RxJava, ma AGENTS.md vietava nuovo RxJava. Prima della migrazione 73 tentativi su 88 (83%) hanno introdotto nuovo RxJava; dopo, 0 su 85. Tutti i modelli hanno completato tutti i task: la migrazione cambia il tipo di codice scritto, non il successo. Alcuni agenti riconoscevano il divieto e lo violavano comunque per coerenza con il codice esistente.

Costo: il codice migrato era circa 14–36% più economico da modificare; una ripetizione controllata (12 coppie randomizzate, cache vuota) ha dato circa 24% di risparmio (IC 95%: 11–35%), probabilmente perché il codice misto costringe a leggere e scrivere di più per riconciliare i due pattern. Limiti dichiarati: un modulo, una migrazione, due task, codice non compilato.

Soluzione a due livelli: (1) far rispettare la regola con lint e controlli statici in CI, con baseline per vietare nuovi usi del legacy; (2) completare la migrazione, così gli agenti non hanno nulla da copiare. Le istruzioni scritte sono il controllo più debole. Spotify propone Soundcheck (standard come check, Tech Health per ownership) e Fleetshift (modifiche su migliaia di repository con PR ai team proprietari; ad esempio circa 360 PR per migrare servizi Java a una libreria JSON in 25 giorni). Il codice stesso è l'istruzione più potente per un agente.

## Immagini

Le immagini dell'articolo (grafico risultati RxJava, spesa degli agenti, track Soundcheck, campagna Fleetshift) sono disponibili sulla pagina originale.
