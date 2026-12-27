---
tags:
  - architecture-trends
  - agentic-ai
  - harness-engineering
  - ai-gateway
  - post-quantum
  - sovereign-cloud
feature:
type: article
author: Rafał Gancarz, Thomas Betts, Leela Kumili, Daniel Bryant, Eran Stiller, Matt Foster
source: https://www.infoq.com/articles/architecture-trends-2026/
date: 2026-12-27
---

# InfoQ Software Architecture and Design Trends Report - 2026

## Sunto

Il report InfoQ 2026 sulle tendenze di architettura software afferma che l'AI influenza ormai consegna, architettura e operatività. L'agentic AI è passata dal semplice RAG al context engineering e poi all'harness engineering. Emergono anche nuove minacce di sicurezza legate ad AI e calcolo quantistico, e la ridefinizione delle strategie cloud per ragioni geopolitiche e di conformità.

Tra gli "Innovators" compaiono gli AI Gateway (proxy in uscita che governano il traffico degli agenti verso LLM e tool: sicurezza, costi, load balancing, osservabilità), l'harness engineering (assemblaggio del contesto, memoria, orchestrazione dei tool, verifica, valutazione), la valutazione continua dell'AI (modelli, prompt e indici cambiano il comportamento senza modifiche al codice), le minacce AI/quantum e la crittografia post-quantistica ("harvest now, decrypt later"), le AI Software Factories, il cloud sovrano e CALM (Architecture as Code, specifica FINOS).

Tra gli "Early Adopters": architettura del contesto e della conoscenza (provenienza, freschezza, permessi), architetture agentiche in produzione (l'agente guida workflow circoscritti, l'applicazione applica permessi, approvazioni e recovery), protocolli di interoperabilità MCP e A2A, Spec-Driven Development e Durable Execution (con idempotenza, consistenza e compensazione ancora a carico degli architetti). Small Language Models, Green Software e Privacy Engineering passano a questo gruppo.

Variazioni di adozione: in Early Majority passano Socio-Technical Architecture, Data-Driven Architecture, Edge Computing, RAG e AI-Assisted Development; in Late Majority ADR, LLM, OpenTelemetry e Platform Architecture. Sono rimossi dal grafico Functional Programming, Serverless, Reactive Programming, HTTP/2 e gRPC, Event Sourcing. La conclusione: bilanciare i guadagni di produttività con le sfide socio-tecniche, di sicurezza e di costo.

## Immagini

![Grafico di adozione architetture 2026](https://imgopt.infoq.com/fit-in/3000x4000/filters:quality(85)/filters:no_upscale()/articles/architecture-trends-2026/en/resources/1architecture-design-graph-2026-1797936300844.jpg)

![Grafico di adozione architetture 2025](https://imgopt.infoq.com/fit-in/3000x4000/filters:quality(85)/filters:no_upscale()/articles/architecture-trends-2026/en/resources/1architecture-design-graph-2025-1797936299123.jpg)
