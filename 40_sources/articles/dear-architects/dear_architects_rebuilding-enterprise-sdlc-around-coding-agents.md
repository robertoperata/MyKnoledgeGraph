---
tags:
  - coding-agents
  - software-engineering
  - sdlc
  - agile
  - experience-report
feature:
type: article
author: Remo H. Jansen
source: https://arxiv.org/abs/2612.15607v1
date: 2026-12-13
---

# Rebuilding an Enterprise Software Development Lifecycle Around Coding Agents

## Sunto

Questo paper (arXiv:2612.15607v1) è un experience report industriale su Broker WorkBench, una piattaforma di placement assicurativo e riassicurativo per il mercato di Londra. Il team ha abbandonato un processo Scrum orientato alle stime per passare a un lifecycle continuo e assistito dagli agenti, abilitato dagli agenti LLM di coding che "riducono drasticamente il costo marginale di generare software". I risultati riportati sono impressionanti: consegna circa dodici mesi prima del previsto e costi pari a circa il 60% del team più grande che avrebbe dovuto sostituire.

Il paper descrive quattro pratiche fondamentali che hanno guidato la trasformazione. Prima, agenti specializzati per ruolo hanno assunto le responsabilità tradizionali di delivery: refinement, sizing, status reporting e traceability. Le cerimonie che gli agenti hanno dimostrato essere prive di valore residuo sono state ritirate anziché automatizzate. Seconda, la "executable discovery": gli esperti di dominio costruiscono prototipi usa e getta, e una pipeline agentiziale li trasforma in backlog item orientati al comportamento.

Terzo, stima e sprint planning sono stati sostituiti da un flusso pull continuo e da outcome tracking, eliminando gran parte delle cerimonie Agile tradizionali. L'argomento chiave degli autori è che molte cerimonie Agile sono un "proxy per la comunicazione umana a bassa larghezza di banda" e che quando costruire un prototipo costa meno di stimarlo, quel proxy perde la sua giustificazione.

Quarto, un modello di qualità centrico sulla verifica usa vincoli verificabili automaticamente (tipi statici, schema, motore di regole, test automatizzati) come gate principale di correttezza, integrato da revisione umana e agentiziale risk-based. Gli autori sono espliciti sul fatto che si tratta di osservazioni su un singolo caso non controllato e includono una discussione sulle minacce alla validità.

## Immagini
