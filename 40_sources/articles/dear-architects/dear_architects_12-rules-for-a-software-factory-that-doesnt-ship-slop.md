---
tags:
  - software-factory
  - ai-agents
  - code-quality
  - llm-engineering
  - ingegneria-del-software
feature:
type: article
author: Dex Horthy
source: https://youtu.be/-NFMsM2y0Vk
date: 2026-11-29
---

# 12 Rules for a Software Factory That Doesn't Ship Slop

## Sunto

Dex Horthy di Factory presenta in questo talk le 12 regole per costruire una software factory che non produca "slop" — codice generato dagli agenti AI che appare funzionante ma è di bassa qualità, mal strutturato, o non manutenibile. Il punto di partenza è lo *Slop Code Bench*, un nuovo benchmark che misura quanto bene gli agenti AI evolvono una codebase nel tempo (non solo completano task isolati). I migliori modelli attuali ottengono circa il 16% su questo benchmark — un risultato che rivela un gap significativo tra la capacità di generare codice sintatticamente corretto e quella di mantenere qualità su archi temporali lunghi.

La tesi principale di Horthy è che le software factory non sono un concetto nuovo: sono buona ingegneria del software con gli agenti AI che svolgono il lavoro di costruzione. Le pratiche ingegneristiche consolidate — test, revisione del codice, continuous integration, gestione del debito tecnico — rimangono valide e necessarie. Ciò che cambia è la scala: con gli agenti che producono decine di PR al giorno, le pratiche manuali non scalano e occorre automatizzare la governance della qualità come parte del processo di delivery.

Le 12 regole toccano aspetti come la definizione di metriche di qualità misurabili automaticamente, la struttura dei repository per favorire la testabilità e la manutenibilità, la gestione delle dipendenze tra servizi, e la creazione di eval suite che riflettano i casi d'uso reali piuttosto che benchmark artificiali. Un tema ricorrente è la distinzione tra codice che "passa i test" e codice che "evolve bene": un agente che riesce a fare il task A ma nel farlo rompe silenziosamente l'invariante che supporta il task B è una fonte di debito tecnico nascosto e accumulato.

Il contributo più originale del lavoro è introdurre la metrica del "throughput qualitativo" come contrappeso alla velocità di shipping. L'aumento del throughput degli agenti AI non è di per sé positivo se è accompagnato da un calo silenzioso della qualità. La software factory deve essere progettata per rendere visibili questi segnali in tempo reale — non attraverso audit manuali post-hoc, ma tramite metriche continue integrate nel processo di CI/CD.
