---
tags:
  - redis
  - ai-agents
  - context-engineering
  - memory
  - agent-infrastructure
feature:
type: article
author: Simba Khadder
source: https://redis.io/blog/the-next-chapter-of-redis-iris-what-agents-need-to-work-in-the-real-world/
date: 2026-12-13
---

# The Next Chapter of Redis Iris: What Agents Need to Work in the Real World

## Sunto

La maggior parte degli agenti AI funziona bene nelle demo ma fallisce in produzione. I problemi ricorrenti sono sempre gli stessi: ogni volta l'agente riparte da zero, ricorda le cose sbagliate e dimentica quelle importanti, lavora con contesto incompleto, e risolve problemi da €5 con costi da €500 bruciando token su informazioni che già conosce.

Redis Iris è presentato come il layer dell'AI stack che si posiziona tra l'agente e i dati/strumenti di cui ha bisogno per agire. È costruito attorno a quattro principi: **Navigable** (il contesto crea sistemi navigabili, non silos), **Adaptive** (la memoria selettiva mantiene rilevante il contesto), **Efficient** (riduzione dei token ridondanti), **Compounding** (il contesto migliora continuamente nel tempo).

Iris offre sei capability composabili in un unico runtime engine: **Intent Router** (classifica l'intenzione dell'utente per costruire workflow adattativi), **Agent Playbooks** (definisce quali risposte sono stabili e riutilizzabili vs. quali richiedono dati freschi, con learning loop), **Redis Agent Memory** (organizza le memorie in gerarchie, supporta MemoryETL, gestisce PII con capacità di "dimenticare"), **Context Gateway** (punto di ingresso unico a tutte le sorgenti di contesto con identità e autorizzazione), **Lens** (audit trail di ogni outcome per la tracciabilità), **Agent Mesh** (stream SSE durevoli per comunicazione A2A affidabile).

Un esempio concreto mostra un agente di customer support che risponde alla domanda "Qual è l'addebito sul mio conto?": Intent Router classifica l'intento, Playbooks trova la procedura approvata per addebiti sospetti, Agent Memory recupera la storia del cliente, Context Gateway consolida il contesto da sistemi multipli, e Lens registra l'audit trail dell'intera operazione. In meno di due minuti la carta è bloccata, il rimborso provvisorio applicato e la contestazione aperta.

Il cambio di prospettiva proposto da Redis è: da "possiamo costruire un agente?" a "possiamo operare un agente che sia affidabile, spiegabile e sempre più prezioso nel tempo?".

## Immagini

![Architettura di riferimento Redis Iris: un engine, sei capability](https://cdn.sanity.io/images/sy1jschh/production/d077d7b87399a8856eabb06bfdc8bcf2120d5265-893x570.svg)

![Figura 2: Agente chatbot di customer service che utilizza Redis Iris](https://cdn.sanity.io/images/sy1jschh/production/bb4ee8d0ed83b162a38ef88d4702cdaf11d56fc9-960x540.png)
