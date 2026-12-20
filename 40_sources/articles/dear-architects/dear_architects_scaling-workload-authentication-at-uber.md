---
tags:
  - zero-trust
  - spiffe-spire
  - service-mesh
  - envoy
  - mtls
  - ebpf
feature:
type: article
author: Prasad Borole, Chirag Kapadia, Yangmin Zhu (Uber)
source: https://www.uber.com/us/en/blog/scaling-workload-authentication/
date: 2026-12-20
---

# Scaling Workload Authentication at Uber

## Sunto

Uber gestisce oltre 7.500 microservizi, 7.500 istanze di storage e più di 500.000 job analitici al giorno, in Go, Java e Python con protocolli gRPC, TChannel e REST. Seguendo i principi Zero Trust, ogni connessione tra servizi deve essere autenticata e autorizzata di default. Oggi vengono emessi circa 40 milioni di certificati di workload al giorno, con oltre 2 miliardi di connessioni autenticate.

La prima fase era basata su librerie nei middleware RPC di Go e Java: certificati X.509 da SPIRE, token lato chiamante e verifica delle policy (Charter) lato destinatario. I limiti: migliaia di ingegneri dovevano modificare il codice, gli upgrade erano difficili, le implementazioni divergevano tra linguaggi e molti sistemi open source non si integravano. La seconda fase sposta l'autenticazione nell'infrastruttura con un service mesh Envoy a Layer 4: un Envoy Manager locale all'host distribuisce i certificati via SDS e traduce le policy Charter in filtri RBAC. Il traffico in uscita è reindirizzato in modo trasparente (nftables ed eBPF); un class_id cgroup a 32 bit per workload viene copiato in SO_MARK, così Envoy risale al workload d'origine e stabilisce mTLS.

Per supportare workload eterogenei (Kubernetes, sistemi stateful, Spark/Flink su YARN, ML, CI Buildkite) Uber ha standardizzato il modello di identità (umano, servizio, service account, on-behalf-of-human) e l'etichetta `com.spiffe.id`, con bridge SPIRE specifici per piattaforma. Il problema del ritardo di propagazione dell'identità (p99 > 30 s) è stato risolto con un SVID Manager che prepara SVID a vita breve prima dell'avvio del pod (circa 600 ms) e con un readiness gate che trattiene il container finché SVID e configurazione Envoy sono pronti.

Sul lato SPIRE, il collo di bottiglia era il volume di scritture (write amplification) dovuto al churn delle registrazioni: Uber evita scritture invariate, distribuisce gli aggiornamenti nel tempo e pulisce le voci obsolete (una distribuzione ne aveva accumulate 1,4 milioni). Ha adottato la cache in memoria basata su eventi di SPIRE, collaborando con la community per correggere eventi persi. Lezioni: spostare l'autenticazione nell'infrastruttura, rendere l'identità pronta insieme al workload e trattarla come infrastruttura critica (disponibilità, latenza, upgrade, rollback).

## Immagini

Le immagini dell'articolo (architettura a librerie, flusso del service mesh, associazione SO_MARK, workflow SVID Manager, flusso di aggiornamento della cache SPIRE) sono disponibili nella pagina originale.
