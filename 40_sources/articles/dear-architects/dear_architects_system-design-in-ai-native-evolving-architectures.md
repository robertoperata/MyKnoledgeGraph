---
tags:
  - system-design
  - ai-native
  - architecture-drift
  - adr
  - technical-debt
  - podcast
feature:
type: article
author: Mandeep Singh (host Olimpiu Pop, InfoQ)
source: https://www.infoq.com/podcasts/evolving-architectures-avoiding-drift-iterating/
date: 2026-12-27
---

# System Design in AI Native: Evolving Architectures, Avoiding Drift & Iterating

## Sunto

Nel podcast InfoQ, Mandeep Singh (autore di *System Design on AWS*) sostiene che il system design conta più che mai nell'era AI: generare codice è economico, quindi il collo di bottiglia diventa la qualità delle decisioni architetturali, i trade-off e i costi. Gli ingegneri devono conoscere abbastanza system design da valutare le opzioni proposte da un tool AI.

Il principio centrale è che "il design non è mai definitivo". Gli startup dovrebbero minimizzare costo e complessità iniziali, come Levels.fyi, nato con Google Forms, Google Sheets come database e AWS Lambda, e poi passato a PostgreSQL con la crescita. I colli di bottiglia si affrontano quando emergono, e i punti di rottura noti si tracciano come debito tecnico. I servizi cloud gestiti riducono l'operatività ma creano lock-in e rischio di dismissione; meglio software open source collaudato, ricordando che non è gratuito.

L'architecture drift, cioè lo scostamento graduale tra sistema implementato e design originale, è accelerato dall'AI quando chi la usa non comprende vincoli e requisiti non funzionali. Contromisure: design document, ADR che registrano opzioni, decisione e motivazioni (e quando rivederla), review umane con automazione dei controlli ricorrenti, linter e CALM in CI/CD per far rispettare le regole di interazione tra componenti.

Sui sistemi legacy, si consiglia di implementare le nuove funzionalità seguendo i pattern esistenti e migliorare l'architettura in seguito, senza riscritture preliminari. Osservabilità e scalabilità sono questioni di design, non solo di SRE. Infine, i consigli trovati online vanno valutati con spirito critico e sperimentati nel proprio contesto.

## Immagini

![Mandeep Singh](https://res.infoq.com/podcasts/evolving-architectures-avoiding-drift-iterating/en/mediumimage/intervieewee-1797585649692.jpeg)
