---
tags:
  - mongodb
  - database-mirroring
  - testing-in-production
  - proxy
  - stripe
  - sharding
feature:
type: article
author: Sujay Venaik, Shivam Bansal, Cara Mecozzi (Stripe)
source: https://stripe.dev/blog/database-mirroring-how-stripe-tests-database-changes-with-production-traffic
date: 2026-12-20
---

# Database Mirroring: How Stripe tests database changes with production traffic

## Sunto

La piattaforma DocDB di Stripe gestisce MongoDB multi-tenant su oltre 2.000 shard. I test in staging con traffico sintetico non rivelano come una modifica (versione, parametri, hardware) si comporti sotto il carico reale di ogni shard. Stripe ha quindi costruito "Database Mirroring": le richieste reali supportate vengono copiate in modo asincrono da uno shard sorgente a uno shard mirror indipendente. Le applicazioni ricevono risposte solo dalla sorgente, mentre gli ingegneri possono modificare liberamente il mirror.

Il bootstrap del mirror parte da uno snapshot point-in-time. Un "seed node" ha il catalogo riscritto per ottenere una nuova identità; i file vengono poi copiati a catena anziché direttamente dal seed, con un throughput per nodo circa 4,5 volte superiore. Seguono catch-up dell'oplog e sincronizzazione degli indici; il mirroring parte quando il lag di replica è sotto 2–3 secondi. Uno shard da circa 20 TB è stato preparato in circa nove ore invece che in giorni.

Il routing è gestito dal database proxy, quindi le applicazioni non cambiano: il proxy riscrive il nome del database su una copia della richiesta e la invia al mirror in background, registrando latenza ed errori senza impatto sull'applicazione. Per i cursori mappa gli ID sorgente su quelli del mirror, in modo che `getMore` prosegua correttamente; se la mappatura manca, l'operazione shadow viene saltata e il motivo registrato. Ogni transazione mirrorata ha una sessione e un worker dedicato che inoltra le operazioni in ordine fino a commit o abort, con timeout e pulizia.

Un effetto collaterale importante: le scritture mirrorate generano voci di oplog che i sistemi CDC potrebbero interpretare come eventi reali; per questo sono taggate e filtrate dal CDC condiviso. Due casi d'uso: dimensionare istanze più piccole (con riduzione dei costi su diversi shard) e abbassare `eviction_dirty_target` solo sul mirror per avere più margine durante i burst di scrittura senza aumentare la latenza. Sviluppi futuri: mirroring selettivo per collezione e test di co-locazione dei workload.

## Immagini

![Mappatura degli ID dei cursori](https://stripe.dev/images/database-mirroring-how-stripe-tests-database-changes-with-production-traffic/image1.png)
![Worker per transazione](https://stripe.dev/images/database-mirroring-how-stripe-tests-database-changes-with-production-traffic/image2.png)
![Mirroring tramite proxy](https://stripe.dev/images/database-mirroring-how-stripe-tests-database-changes-with-production-traffic/image3.png)
![Timeline di bootstrap e catch-up](https://stripe.dev/images/database-mirroring-how-stripe-tests-database-changes-with-production-traffic/image4.png)
