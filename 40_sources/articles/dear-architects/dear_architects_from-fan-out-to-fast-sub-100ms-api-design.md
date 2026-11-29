---
tags:
  - latenza
  - distributed-systems
  - api-design
  - performance
  - resilienza
feature:
type: article
author: Saranya Vedagiri
source: https://www.infoq.com/presentations/sub-100ms-latency-distributed-systems/
date: 2026-11-29
---

# From Fan-Out to Fast: Sub-100ms API Design in Distributed Systems

## Sunto

Saranya Vedagiri, Staff Engineer presso eBay, presenta in questa talk da QCon London (pubblicata il 27 novembre 2026, durata 49:52) le tecniche per progettare API distribuite resilienti e a bassa latenza sotto i 100ms. L'approccio si basa sull'esperienza pratica a scala eBay e introduce concetti come i latency budget per hop, i tradeoff dell'async fan-out, e i pattern di resilienza che mantengono i flussi veloci sotto traffico reale.

Il concetto centrale è quello dei **latency budget per hop**: dividere il percorso della richiesta in segmenti e assegnare un limite di tempo a ciascuno. L'esempio della presentazione alloca circa 10ms per il bordo (TLS, routing), 5ms per il gateway (autenticazione, throttling), 30ms per la logica applicativa, e un buffer di 10-15ms, con un budget separato per l'accesso ai dati. Questo approccio rende la latenza un vincolo progettuale esplicito piuttosto che una conseguenza emergente.

Le fonti nascoste di latenza includono hop di rete (handshake TLS, DNS, pool di connessioni), serializzazione di payload grandi, cache miss, query database mal formate, contesa su thread e code, dipendenze lente, e logging pesante o scarsa copertura di tracing. La latenza di coda è particolarmente insidiosa: le medie possono sembrare buone mentre i p99 degli utenti vanno in timeout. Alla scala di eBay, anche un tasso di errore sotto l'1% influisce su milioni di chiamate. Un incident reale citato nella presentazione ha rivelato una mappa che restituiva migliaia di chiavi a 400+ applicazioni: ridurre il payload size, correggere la disciplina dei retry (solo chiamate idempotenti, timeout brevi per tentativo), e isolare i thread pool per downstream hanno risolto il problema.

Le strategie di scaling e resilienza includono: async fan-out per decidere quali downstream devono essere sincroni e quali possono girare in background o come eventi fire-and-forget; sizing dei thread pool con la formula `core × (1 + tempo_attesa / tempo_servizio)` per lavoro I/O-bound; e applicazione di Little's Law per stimare la concorrenza. Per la cache, Vedagiri distingue quattro strategie di invalidazione (TTL, event-based, version-based, stale-while-revalidate) e classifica i dati in pubblici, interni, confidenziali e ristretti — i dati ristretti come SSN non devono mai essere messi in cache.

La presentazione si chiude con un approccio culturale: la latenza deve essere un topic ricorrente in planning e retrospettive, i load test in staging non vanno sopravvalutati, i rollout devono essere graduali o con traffic mirroring, e gli alert devono essere azionati e non lasciati ad accumularsi. Il "48-hour playbook" proposto è: identificare un flusso end-to-end, mappare la latenza per hop, impostare i budget, misurare prima e dopo, eliminare o parallelizzare le chiamate non necessarie. Le direzioni future includono adaptive routing, cache warming predittivo assistito da AI, e edge-native execution.
