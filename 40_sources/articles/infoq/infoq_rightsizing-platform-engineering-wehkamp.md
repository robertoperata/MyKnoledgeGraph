---
tags:
  - platform-engineering
  - golden-paths
  - gitops
  - kubernetes
  - terraform
  - argocd
feature:
type: article
author: John Keates
source: https://www.infoq.com/articles/rightsizing-platform-engineering/
date: 2026-12-26
---

# Rightsizing Platform Engineering: Building the Platform Your Organization Actually Needs

## Sunto

John Keates racconta come Wehkamp, grande department store online olandese, abbia fatto evolvere la propria internal developer platform passando da rilasci trimestrali a circa cento rilasci al giorno. Con la crescita dell'ownership dei team è cresciuto anche il toil operativo: le richieste di risorse (database, dischi) erano un collo di bottiglia e i team scrivevano automazioni Terraform o Ansible proprie, con tagging, controllo accessi e deprovisioning incoerenti.

La prima risposta è stata un self-service tramite chatbot che generava pull request da moduli Terraform preconfigurati, applicate con Atlantis in circa un minuto. Per definire il perimetro della piattaforma, il team ha usato due assi (delivery tecnico e livello di collaborazione) e ha distinto risorse "consume-only" (cloud, osservabilità) da risorse "multiparty" (messaggistica, traffico), con Kafka come esempio: topic multiparty, broker consume-only.

Il modello operativo si basa su golden path, "apply or explain" per le deviazioni, GitOps con pull request e possibilità di "break glass", Helm chart standard e ArgoCD ApplicationSets. Default di sicurezza: nessuna esposizione di default, WAF e mTLS obbligatori, metodi HTTP non sicuri da abilitare esplicitamente. Mesos è stato sostituito da Kubernetes e i gateway custom da Istio.

Cosa non ha funzionato: un portale completo con RBAC complesso ha aumentato il carico cognitivo e Backstage, tentato più volte, richiedeva capacità di manutenzione non disponibile. La conclusione è dimensionare la piattaforma su cultura, colli di bottiglia e capacità di manutenzione, trattandola come un prodotto in evoluzione.

## Immagini

![Workflow self-service basato su template](https://imgopt.infoq.com/fit-in/3000x4000/filters:quality(85)/filters:no_upscale()/articles/rightsizing-platform-engineering/en/resources/237figure-1-1787296953967.jpg)

![Equilibrio fra dettagli tecnici e collaborazione](https://imgopt.infoq.com/fit-in/3000x4000/filters:quality(85)/filters:no_upscale()/articles/rightsizing-platform-engineering/en/resources/179figure-2-1787296953967.jpg)

![Equilibrio fra autonomia e requisiti](https://imgopt.infoq.com/fit-in/3000x4000/filters:quality(85)/filters:no_upscale()/articles/rightsizing-platform-engineering/en/resources/147figure-3-1787296953967.jpg)

![Collocazione degli esempi nel modello di governance](https://imgopt.infoq.com/fit-in/3000x4000/filters:quality(85)/filters:no_upscale()/articles/rightsizing-platform-engineering/en/resources/104figure-4-1787296953967.jpg)

![Sforzo e prova di necessità crescenti per le scelte divergenti](https://imgopt.infoq.com/fit-in/3000x4000/filters:quality(85)/filters:no_upscale()/articles/rightsizing-platform-engineering/en/resources/76figure-5-1787296953967.jpg)

![Interfaccia per building block di livello superiore](https://imgopt.infoq.com/fit-in/3000x4000/filters:quality(85)/filters:no_upscale()/articles/rightsizing-platform-engineering/en/resources/54figure-6-1787296953967.jpg)
