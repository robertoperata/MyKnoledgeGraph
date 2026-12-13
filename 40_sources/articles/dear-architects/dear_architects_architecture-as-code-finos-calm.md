---
tags:
  - architecture-as-code
  - finos-calm
  - software-architecture
  - ai-agents
  - governance
feature:
type: article
author: Akshar Prabhu Desai
source: https://www.infoq.com/articles/architecture-as-code-finos-calm/
date: 2026-12-13
---

# Architecture as Code for the Agentic AI Era: Lessons from FINOS CALM

## Sunto

I diagrammi architetturali disegnati a mano diventano obsoleti poco dopo il deployment, e una pipeline di build non può validare un'immagine. Gli agenti AI di codifica aggravano il problema perché vedono solo la loro finestra di contesto e ottimizzano localmente, potendo aggiungere connessioni non approvate o produrre pull request difficili da revisionare.

FINOS CALM (Common Architecture Language Model) risolve questo problema definendo l'architettura come JSON versionato, validato tramite JSON Schema (Draft 2020-12) e linting con Spectral. Il modello ha cinque elementi fondamentali: nodi, relazioni, flussi, controlli e metadati/ADR. La governance è suddivisa in tre livelli: un meta-schema che definisce la grammatica, i pattern scritti dal team di architettura centrale, e le architetture che descrivono sistemi specifici.

Il flusso di lavoro tipico prevede che un pattern bancario richieda un controllo TLS 1.3 con mutual TLS. Se un agente AI aggiunge un database senza quel controllo, `calm validate` fallisce. Solo una configurazione TLS conforme supera la validazione, producendo una diff piccola e auditabile per i revisori umani.

CALM supporta due modalità di sincronizzazione: *top-down* (generazione di skeleton, documentazione e configurazioni infrastrutturali dal modello) e *bottom-up* (file di architettura in Git con `calm validate` come gate di pull request nella CI tramite GitHub Actions). La soluzione complementa strumenti come Structurizr/C4, ArchiMate e Backstage, risultando particolarmente utile in ambienti multi-team, regolamentati o con uso intensivo di agenti AI.

Tra i limiti: costo iniziale di authoring degli schema, rilevamento della deriva codice-modello ancora immaturo, ed ecosistema in evoluzione. I passi consigliati per iniziare sono: modellare un confine critico di servizio, trasformare una regola di review board in un pattern e requisito di controllo, e collegare `calm validate` alla CI e al workflow dell'agente di codifica.

## Immagini

![Figura 1: Come CALM governa lo sviluppo agentico dalla definizione del pattern alla validazione CI](https://imgopt.infoq.com/fit-in/3000x4000/filters:quality(85)/filters:no_upscale()/articles/architecture-as-code-finos-calm/en/resources/265figure-1-1796308408893.jpg)

## Codice

Pattern file che definisce i requisiti strutturali per un servizio di pagamento:

```json
{
  "$schema": "https://calm.finos.org/release/1.2/meta/calm.json",
  "$id": "https://calm.bank.example/patterns/payment-service.pattern.json",
  "type": "object",
  "properties": {
    "nodes": { "type": "array", "minItems": 2 },
    "relationships": { "type": "array", "minItems": 1 },
    "controls": {
      "type": "object",
      "required": ["tls-encryption"]
    }
  },
  "required": ["nodes", "relationships", "controls"]
}
```

Requisito di controllo TLS con mutual authentication:

```json
{
  "$schema": "https://calm.finos.org/release/1.2/meta/control-requirement.json",
  "$id": "https://calm.bank.example/controls/tls-requirement.json",
  "control-id": "tls-encryption",
  "name": "Transport Layer Security Policy",
  "description": "Requires TLS 1.3 with mutual authentication for database connections",
  "type": "object",
  "properties": {
    "min-tls-version": { "const": "1.3" },
    "mutual-tls": { "const": true }
  },
  "required": ["min-tls-version", "mutual-tls"]
}
```

Architettura conforme con il blocco dei controlli TLS:

```json
{
  "$schema": "https://calm.bank.example/patterns/payment-service.pattern.json",
  "nodes": [
    {
      "unique-id": "api-gateway",
      "node-type": "service",
      "name": "API Gateway",
      "interfaces": [{ "unique-id": "gateway-https", "host": "api.bank.internal", "port": 443 }]
    },
    {
      "unique-id": "ledger-db",
      "node-type": "database",
      "name": "Ledger Database",
      "interfaces": [{ "unique-id": "ledger-jdbc", "host": "db.bank.internal", "port": 5432 }]
    }
  ],
  "relationships": [
    {
      "unique-id": "gateway-to-ledger",
      "protocol": "JDBC",
      "relationship-type": {
        "connects": {
          "source": { "node": "api-gateway" },
          "destination": { "node": "ledger-db", "interfaces": ["ledger-jdbc"] }
        }
      }
    }
  ],
  "controls": {
    "tls-encryption": {
      "description": "Enforce TLS 1.3 with mutual authentication for payment database connections",
      "requirements": [
        {
          "requirement-url": "../controls/tls-requirement.json",
          "config": { "min-tls-version": "1.3", "mutual-tls": true }
        }
      ]
    }
  }
}
```

GitHub Actions workflow per il gate di validazione CALM nella CI:

```yaml
name: CALM Architecture Gate
on: [pull_request]
jobs:
  validate-architecture:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '24'
      - run: npx --yes @finos/calm-cli validate \
          -p patterns/payment-service.pattern.json \
          -a architectures/payment-service.architecture.json \
          -f pretty
```

Comandi CLI CALM principali:

```bash
calm validate -p patterns/payment-service.pattern.json -a architectures/payment-service.architecture.json -f pretty
calm generate -p pattern.json -o arch.json
calm workspace check
calm init-ai
```
