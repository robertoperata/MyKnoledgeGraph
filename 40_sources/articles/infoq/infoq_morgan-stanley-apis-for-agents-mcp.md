---
tags:
  - mcp
  - api-architecture
  - architecture-as-code
  - ai-agents
  - kubernetes
  - a2a
feature:
type: article
author: Jim Gough, Andreea Niculcea
source: https://www.infoq.com/presentations/mcp-calm-api-architecture/
date: 2026-12-26
---

# APIs for Agents: Rethinking API Programs in the MCP Era

## Sunto

Il talk, presentato a QCon London da Jim Gough e Andreea Niculcea di Morgan Stanley, descrive come il programma API della banca sia stato ripensato per essere pronto per gli agenti AI. L'approccio combina Model Context Protocol (MCP) e Agent-to-Agent (A2A) con CALM, progetto open source FINOS di Architecture as Code. Secondo i relatori, oltre 110 API sono già in produzione con questo metodo.

MCP espone tre primitive (tool, prompt, risorse). La complessità reale, però, non sta nel protocollo ma nell'orchestrazione degli agenti: selezione dei tool, descrizioni sovrapposte e costo in token di definizioni e risposte verbose. CALM descrive le architetture tramite JSON schema, con CLI, pattern riutilizzabili, template e un CALM Hub versionato; i "controls" legano i requisiti non funzionali alle configurazioni e li fanno rispettare.

Le demo mostrano un server MCP su minikube, guardrail applicati a livello API (non nel server MCP, così valgono per tutti i consumer), gate di deployment con `calm-validate` (validazione JSON schema e Spectral), aggiornamenti di piattaforma applicati senza azioni degli utenti e un adapter A2A con agent card per il coordinamento fra agenti.

Sul piano operativo, gli agenti generano chiamate concatenate, ripetute e parzialmente fallite, per cui il capacity planning basato su richieste al secondo non basta più. La governance è nella pipeline di deploy invece che nelle revisioni manuali: il tempo al primo API è sceso da circa sei mesi a una o due settimane.

## Codice

Comandi citati nella demo di deployment e validazione dell'architettura.

```bash
kubectl apply
calm-validate
kubectl describe
```
