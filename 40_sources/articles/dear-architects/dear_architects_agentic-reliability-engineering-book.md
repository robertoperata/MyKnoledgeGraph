---
tags:
  - ai-agents
  - reliability-engineering
  - software-architecture
  - site-reliability
feature:
type: article
author: Dear Architects
source: https://www.amazon.com/Agentic-Reliability-Engineering-Building-Systems/dp/B0GZ6VV376
date: 2026-12-13
---

# Agentic Reliability Engineering: Building Reliable AI Systems

## Sunto

Questo link dalla newsletter Dear Architects rimanda al libro "Agentic Reliability Engineering: Building Systems" (ASIN: B0GZ6VV376) disponibile su Amazon. Il titolo del libro suggerisce una trattazione dei principi di reliability engineering applicati ai sistemi basati su agenti AI.

L'Agentic Reliability Engineering è un tema emergente che combina le pratiche consolidate del Site Reliability Engineering (SRE) con le sfide specifiche dei sistemi agentico-AI: non-determinismo, gestione del contesto, latenza variabile delle chiamate LLM, costi operativi legati ai token, e la necessità di meccanismi di fallback robusti quando gli agenti falliscono o producono output inaspettati.

I sistemi AI agentici introducono nuove classi di failure mode rispetto ai sistemi software tradizionali: allucinazioni dell'LLM, deriva del contesto nelle sessioni lunghe, loop infiniti di tool calling, e comportamenti emergenti non previsti durante il design. Un framework di reliability engineering per questi sistemi deve affrontare la misurazione della qualità degli output (oltre alla semplice disponibilità del servizio), la progettazione di evaluation suite che fungano da test di regressione comportamentali, e la definizione di SLO significativi per sistemi non deterministici.

Il libro si posiziona come risorsa di riferimento per gli ingegneri che devono portare in produzione sistemi agentici e mantenerli nel tempo, colmando il gap tra i pattern emergenti dello sviluppo AI e le pratiche consolidate di operations software.
