# Architecture / Architecture

```mermaid
flowchart LR
  U[User] --> C[Android capture]
  C --> D[Local draft]
  D --> N[Local Markdown notes]
  C -. intended .-> V[Offline French speech]
  C -. intended .-> P[Photo and location]
```

Conceptual functional diagram, not a verified implementation trace. Android release candidates are being tested; wake-from-sleep, photo routing and share handling remain unresolved.

Schéma fonctionnel de principe, non une trace d'implémentation vérifiée. Les versions candidates Android sont testées ; réveil depuis la veille, routage photo et partage restent à résoudre.
