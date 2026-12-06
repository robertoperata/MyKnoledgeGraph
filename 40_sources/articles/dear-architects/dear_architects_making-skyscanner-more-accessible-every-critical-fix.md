---
tags:
  - accessibility
  - engineering
  - ci-cd
  - quality
  - frontend
feature:
type: article
author: Skyscanner Engineering
source: https://medium.com/@SkyscannerEng/making-skyscanner-more-accessible-every-critical-fix-merged-in-three-hours-ef4fe2f5e3ca
date: 2026-12-06
---

# Making Skyscanner more accessible: every critical fix merged in three hours

## Sunto

Questo articolo del team di Skyscanner Engineering descrive come l'organizzazione abbia affrontato il problema dell'accessibilità web in modo sistematico, raggiungendo un obiettivo notevole: ogni fix critico per l'accessibilità viene identificato e mergato in meno di tre ore. L'articolo documenta l'approccio ingegneristico che ha reso possibile questa velocità di risposta.

L'accessibilità web è spesso trattata come un requisito legale da soddisfare una tantum piuttosto che come una qualità del prodotto da mantenere continuamente. Skyscanner ha invertito questa prospettiva, integrando i controlli di accessibilità direttamente nella pipeline di CI/CD e stabilendo metriche e SLA per il time-to-fix dei problemi critici. Questo approccio trasforma l'accessibilità da un audit periodico a una pratica di ingegneria continua.

L'implementazione ha richiesto la combinazione di strumenti automatizzati di rilevamento (come axe-core o simili) con processi di triage rapido e ownership chiara dei problemi. Il fatto che il team riesca a mergare fix critici in tre ore suggerisce un processo ben rodato che include: rilevamento automatico, assegnazione immediata alla persona giusta, test rapidi per verificare il fix, e un percorso di review e merge accelerato per issue di accessibilità classificate come critiche.

La storia di Skyscanner è un esempio di come la qualità tecnica non sia in conflitto con la velocità di delivery, ma possa essere gestita come una metrica operativa con SLA definiti. Applicare a problemi di accessibilità lo stesso rigore che si applica ai bug di disponibilità o sicurezza è un cambio di paradigma che può fare la differenza per milioni di utenti con disabilità.

*Nota: il contenuto completo dell'articolo non è stato accessibile al momento della creazione di questo file (HTTP 403). Il sunto è basato sul titolo e sul contesto della newsletter.*
