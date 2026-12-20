---
tags:
  - ai-native-sdlc
  - claude-code
  - software-delivery
  - code-review
  - engineering-metrics
feature:
type: article
author: Louis Claxton, Reshmi Krishna, Bernard Park
source: https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start
date: 2026-12-20
---

# The path to an AI-native SDLC: where and how to start

## Sunto

L'articolo accompagna il playbook "AI-native SDLC" e risponde a come avviare la transizione. L'IA accelera la scrittura del codice, ma i guadagni si perdono se review e rilascio restano lenti. Il consiglio è individuare la fase in cui il lavoro attende più a lungo, risolvere quel collo di bottiglia con un solo team e poi passare al successivo.

Prerequisiti: uso settimanale di Claude Code su lavoro reale; agenti con accesso a codebase e ticket, con mappa del repo e istruzioni condivise; telemetria delle sessioni esportata nel monitoraggio esistente; accessi limitati degli agenti prima di aumentarne l'autonomia; test e build eseguibili con un solo comando; un responsabile diretto e un champion senior.

Passo 1: concordare i target, con una metrica di velocità e una di qualità (ad esempio giorni mediani da ticket a deploy e tasso di regressioni), classificando le modifiche in esplorazione, routine e critiche per calibrare la review, e costruendo un piccolo eval set da incidenti, revert e bug mancati. Passo 2: mappare il percorso dall'idea alla produzione e misurare le attese in ogni fase (pianificazione, design, build e test, deploy, manutenzione), scegliendo la più lunga.

Passo 3: applicare il cambiamento a una feature reale con un piccolo team, dati mascherati e almeno 10 casi di accettazione; testare i nuovi agenti in shadow mode confrontandoli con le decisioni umane ed estendere solo se la velocità migliora e i revert restano stabili. Poi condividere uno standard tra i team con plugin e impostazioni gestiti da owner nominati. Risolto un collo di bottiglia ne emerge un altro, spesso test e CI.

## Immagini

![Animazione dei colli di bottiglia SDLC](https://assets.claude.com/e06aa338c47e34675821feb136bfa08c9494c038.gif)
![Panoramica dei tre passi](https://assets.claude.com/b4b0f7cccf71c3fe4de56d7b8e7e831746480565.png)
![Tre livelli di rischio](https://assets.claude.com/e1f48a39ea7300e27e9cc7cde17a246f550807f7.png)
![Collo di bottiglia per fase](https://assets.claude.com/6e87fe684a0d638014ae2a7f9205b4af408c9d37.png)
![Chi fa cosa in un SDLC AI-native](https://assets.claude.com/518503145eb631ee8c3c81c423694f0600216e79.png)
![Tre modi per testare un agente](https://assets.claude.com/5203a5b59b0831064286980f2756027c94051433.png)
