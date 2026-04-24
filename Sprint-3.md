# Sprint 3 Deliverable


# Caching strategies

## Usage Analytics Caching strategy

```mermaid
flowchart TD
    A([App startup]) --> B[FeatureUsageDAO.init\nAbre DB en el main isolate]
    B --> C[_loadPersistedQueue\nLee eventos guardados del DB]
    C --> D[_eventQueue en memoria\nCola en RAM del isolate]
    D -->|nuevo evento| E[handleEvent\nAgrega a _eventQueue]
    E --> F[_persistEvent\ndao.insert → SQLite]
    F -->|timer tick| G[_flushQueue\nPOST /analytics/events]
    G -->|éxito| H[dao.deleteAll\nLimpia la DB]
    G -->|error| I[Eventos quedan en DB\nReintento próximo tick]
    I -.->|próximo tick| G
```

**Capa 1 - Persistencia inmediata**: Cada vez que llega un evento, se guarda en SQLite al instante via dao.insert(). Así si el app se cierra inesperadamente, ningún evento se pierde.
**Capa 2 - Cola en memoria**: _eventQueue es solo un espejo en RAM para saber qué enviar en el próximo flush, sin tener que releer la DB.
**Capa 3 - Flush periódico con rollback**: Cada X segundos intenta enviar todo al backend. Si falla, los eventos ya están en DB y simplemente se reintenta en el próximo tick. Si tiene éxito, limpia la DB con deleteAll().