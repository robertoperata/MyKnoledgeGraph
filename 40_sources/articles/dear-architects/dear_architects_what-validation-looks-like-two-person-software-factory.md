---
tags:
  - validation
  - ci-cd
  - testing
  - software-factory
  - automation
feature:
type: article
author: Cate
source: https://cate.blog/2026/12/01/what-validation-looks-like-in-a-two-person-software-factory/
date: 2026-12-06
---

# What validation looks like in a two-person software factory

## Sunto

La validazione è sempre stata parte dell'ingegneria del software, ma i team piccoli possono ora costruire sistemi di verifica multi-livello che in passato erano accessibili solo a grandi organizzazioni con team dedicati al tooling. L'autrice descrive come il suo team di due persone riesca a effettuare più di 30 pull request al giorno, con un budget per la CI superiore a quello per l'AI. Il punto chiave è che la validazione non è opzionale: è ciò che permette di muoversi velocemente in modo sostenibile.

Il sistema di validazione descritto è organizzato in cinque strati distinti. Il primo livello è l'**infrastruttura**: ambienti di staging per ogni dipendenza di produzione, deploy testabili per ogni PR, backup e restore, un design system condiviso e monitoring con Sentry e PostHog. Questa base solida permette che tutti i livelli superiori funzionino correttamente.

Il secondo livello sono i **controlli per-PR**: ogni PR deve dimostrare che i suoi test catturano il bug che risolve, e la merge queue ri-verifica queste affermazioni. La suite include test API con database reale, test unitari e browser, test dei componenti Storybook, e decine di guard specifici al repository, ognuno aggiunto dopo un bug passato. Il terzo livello è rappresentato dai **controlli notturni**: race detection, end-to-end completi, vulnerability scan, test di performance, valutazioni AI e rilevamento di schema drift.

Il quarto livello è la **validazione degli epic**: specifiche e slice, feature flags, piani di test in staging e rollout graduali basati sul rischio. Il quinto livello sono i **controlli di release**: commit pinnati, diff visivi con approvazione umana, test di pagamento contro Stripe in test mode, guard di compatibilità dello schema, migrazioni provate con revisione umana dei conteggi delle righe modificate, e verifica post-deploy.

I dati mostrano che le PR mergiate per mese sono cresciute da 31 ad aprile a 931 a novembre 2026, mentre gli hotfix non sono scalati proporzionalmente. Agosto ha evidenziato punti ciechi (7 hotfix su 8 erano difetti durante il lancio della piattaforma). La conclusione dell'autrice è che una volta che l'output dei piccoli task diventa affidabile, il lavoro dell'ingegnere si sposta verso gli epic. I task e gli epic grandi aperti a fine mese sono cresciuti da 35 in agosto a 76 in novembre, che l'autrice identifica come il prossimo collo di bottiglia.
