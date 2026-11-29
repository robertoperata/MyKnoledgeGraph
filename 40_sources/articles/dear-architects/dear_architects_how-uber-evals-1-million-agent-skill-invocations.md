---
tags:
  - ai-agents
  - skill-evaluation
  - software-factory
  - llm-engineering
  - platform-engineering
feature:
type: article
author: Andrew Mager, Jason Varbedain, Uday Kiran Medisetty
source: https://www.uber.com/gb/en/blog/optimizing-ubers-agent-skills/
date: 2026-11-29
---

# How Uber Evals 1 Million Agent Skill Invocations a Month

## Sunto

Uber ha costruito un'infrastruttura di valutazione per le *skill* degli agenti AI alla scala di un milione di invocazioni mensili. Una skill è un file Markdown che insegna a un agente AI come svolgere un compito specifico — ad esempio, creare una pull request, interrogare un data warehouse, o preparare una presentazione settimanale sulle vendite. Questo approccio alle skill come unità fondamentale di istruzione per gli agenti rappresenta uno dei building block centrali della "software factory" di Uber.

Le skill sono organizzate in un repository Git condiviso con tre livelli: Domain (specializzate per team), Core (trasversali a tutta l'azienda), e Always-on (sempre attive per ogni agente). La distribuzione avviene tramite un unico CLI chiamato `aifx`, che consegna le stesse skill a più agenti diversi. Le skill si caricano in fasi — solo i metadati brevi sempre, il corpo quando vengono eseguite, gli script on-demand — in modo che migliaia di skill rimangano economicamente sostenibili da mantenere in memoria.

Il cuore dell'articolo riguarda il sistema di valutazione. Gli eval funzionano meglio quando i tassi di successo si attestano tra il 70% e il 90%: un risultato al 100% indica spesso che l'eval non sta catturando differenze significative. I test di ablation hanno dimostrato che le skill portano più valore quando danno agli agenti accesso a informazioni non facilmente reperibili altrove — documenti interni, query su data warehouse. In un test specifico sulle query al warehouse, le sessioni con la skill attiva hanno effettuato il 13% di chiamate agli strumenti in meno, avuto sei volte meno errori nelle chiamate, e richiesto il 31% di tempo in meno.

Una funzionalità innovativa è il "Code Mode", che sostituisce i passaggi LLM pesanti in termini di strumenti con script. Il risparmio di token è drastico: in un test con una query su 50 righe, l'uso di strumenti installati ha consumato circa 1,4 milioni di token contro circa 900 con il Code Mode. Gli agenti stessi contribuiscono al miglioramento del sistema attraverso i "papercut": report di bug strutturati che segnalano problemi come file temporanei condivisi tra pull request concorrenti o disallineamenti di unità (secondi vs. millisecondi) nelle API di deployment.

L'approccio di Uber mostra come le skill si siano evolute dall'essere semplicemente scritte all'essere valutate e manutenute come artefatti software di prima classe. I problemi aperti includono la valutazione di workflow rari ma ad alto impatto, e le direzioni future comprendono A/B testing delle skill, compilazione per modello specifico, analisi delle tracce, raccomandazione automatica di skill e un task router.

## Codice

La skill viene installata come plugin (gruppo di skill correlate):

```bash
aifx plugin add data-analyst
```

Una singola skill si installa così:

```bash
aifx skill add analyze
```
