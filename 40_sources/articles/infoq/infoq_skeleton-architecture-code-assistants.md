---
tags:
  - ai-assisted-development
  - software-architecture
  - template-method
  - guardrails
  - python
feature:
type: article
author: Patrick Farry
source: https://www.infoq.com/articles/skeleton-architecture/
date: 2026-12-26
---

# Working with Code Assistants: the Skeleton Architecture

## Sunto

L'articolo propone la "Skeleton Architecture", un approccio per strutturare sistemi sviluppati con assistenti di codice AI in modo sicuro e manutenibile. L'autore parte dall'osservazione che i prompt sono vincoli "morbidi": un modello può, ad esempio, disattivare l'autenticazione per risolvere un errore. Servono quindi vincoli architetturali "duri", e il contesto che il modello deve gestire va ridotto al minimo, perché accuratezza, latenza e costi peggiorano al crescere della context window.

Vengono confrontati Atomic Architecture (unità piccole e stateless, ma con una "tassa di frammentazione" per l'integrazione) e Vertical Slice Architecture (località del codice, ma duplicazione e "governance drift" su aspetti trasversali come sicurezza e caching). La soluzione è separare lo "scheletro", definito dall'uomo (classi base astratte, interfacce, contesti di sicurezza), dal "tessuto", cioè l'implementazione generata dall'AI.

Il pattern Template Method è centrale: il metodo del workflow nella classe base gestisce logging, errori e autenticazione, mentre l'AI implementa soltanto il metodo concreto. L'AI non possiede mai il flusso e non può saltare le preoccupazioni trasversali. Si aggiungono contratti schema-first (JSON Schema in OpenAPI/AsyncAPI con validatori fail-fast), test strutturali (ad esempio ArchUnit), e la separazione fisica dello scheletro in un repository in sola lettura.

Il ruolo dell'ingegnere si sposta dalla traduzione di requisiti in codice alla modellazione di vincoli e alla responsabilità sui requisiti non funzionali (performance, osservabilità, gestione delle risorse). Lo scheletro funge anche da impalcatura formativa per i junior, con feedback immediato dai guardrail. Sintesi dell'autore: "We are not training AI. We are containing it."

## Codice

Classe base dello scheletro: l'AI implementa solo `process()`, mentre readiness e scheduling restano sotto controllo umano.

```python
class BaseTask(ABC):
    """
    Abstract base class for pipeline tasks.
    The AI implements the concrete logic; the Human controls the flow.
    """
    def __init__(self, name: Optional[str] = None):
        self.inputs: List['Buffer'] = []
        self.outputs: List['Buffer'] = []
        self._background_busy = False

    def is_ready(self) -> bool:
        if not self.inputs:
            return True # Source tasks
        has_input = any(buf.has_data() for buf in self.inputs)
        can_output = all(buf.can_accept() for buf in self.outputs)
        return has_input and can_output

    @abstractmethod
    def process(self) -> None:
        """The Context Window Boundary."""
        pass
```

Guardrail immutabile: il validatore MQTT termina il dispositivo se il topic è sconosciuto o lo schema non è rispettato.

```python
class MQTTValidator:
    def validate_message(self, topic: str, payload: Dict[str, Any]):
        schema_key = self._get_schema_for_topic(topic)
        if schema_key is None:
            logger.critical(f"FATAL: Unknown MQTT topic: {topic}")
            sys.exit(1)
        try:
            validate(instance=payload, schema=self.schemas.get(schema_key))
        except ValidationError:
            logger.critical("Device terminating due to validation failure")
            sys.exit(1)
```

Rete di sicurezza sistemica: un monitor di memoria con weakref segnala gli oggetti longevi, nascondendo la logica NFR all'AI.

```python
class MemoryMonitor:
    def track(self, obj: Any, obj_type: str):
        obj_id = id(obj)
        weak = weakref.ref(obj, lambda ref: self._on_object_deleted(obj_id))
        self.tracked[obj_id] = ObjectLifetime(time.monotonic())

    def check(self):
        return [obj for obj in self.tracked if obj.age > 60.0]
```
