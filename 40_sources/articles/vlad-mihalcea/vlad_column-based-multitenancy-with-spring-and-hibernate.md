---
tags:
  - hibernate
  - multitenancy
  - spring
  - tenant-id
  - jpa
feature:
type: article
author: Vlad Mihalcea
source: https://vladmihalcea.com/column-based-multitenancy-spring-hibernate/
date: 2026-12-29
---

# Column-based multitenancy with Spring and Hibernate

## Sunto

L'articolo mostra come implementare la strategia di multitenancy basata su colonna (discriminator) in un'applicazione Spring usando l'annotazione `@TenantId` di Hibernate. Hibernate supportava già le strategie basate su catalogo e su schema tramite un `MultiTenantConnectionProvider` personalizzato, ma mancava il supporto alla strategia a colonna, ora coperto da `@TenantId`.

Nel modello a colonna tutti i tenant condividono lo stesso schema e ogni tabella contiene una colonna che identifica il tenant proprietario del record. Il vantaggio è un unico `DataSource` e un unico connection pool, senza routing per tenant; lo svantaggio è che il database non impone l'isolamento, quindi ogni query deve filtrare per tenant. Si consiglia di far iniziare gli indici con `tenant_id`.

Il mapping avviene tramite una `@MappedSuperclass` (`TenantAware`) con un campo `tenantId` annotato `@TenantId`, estesa da entità come `Post` e `PostComment`. Hibernate valorizza automaticamente la colonna in fase di persist e aggiunge la condizione sul tenant alle query sulle entità. Il tenant corrente è fornito da un `CurrentTenantIdentifierResolver`, nell'esempio basato su `ThreadLocal`, e va impostato prima dell'inizio del metodo `@Transactional`, perché Hibernate lo legge all'apertura della Session. Quando nessun tenant è impostato, il resolver restituisce un tenant "unknown" senza dati e non `null`, che farebbe fallire Spring Data JPA all'avvio.

I test mostrano che inserimenti, letture, join e lookup per ID sono filtrati; un update massivo su record di un altro tenant modifica zero righe; un tenant "root" non applica filtri; tentare di persistere un'entità con tenant diverso genera `PropertyValueException` (incapsulata in `DataIntegrityViolationException`). Le query SQL native non sono filtrate e devono includere manualmente la condizione sul tenant; anche i delete massivi sono filtrati, quindi la pulizia dei test va eseguita come tenant root.

In sintesi `@TenantId` rende semplice la multitenancy a colonna, ma richiede disciplina: impostare il tenant prima della transazione, filtrare esplicitamente le query native e progettare indici con `tenant_id` in testa.
