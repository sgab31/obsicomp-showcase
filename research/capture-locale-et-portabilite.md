# ObsiComp — capture locale et portabilité des connaissances

Note de conception publique adaptée du contrat documentaire du 8 octobre 2026 et de l'état technique historique de la version 1.2. La vitrine décrit séparément les versions candidates plus récentes.

## Enjeu

Capturer des idées, tâches et ressources depuis un téléphone sans imposer un service distant ni un format propriétaire. Le document Markdown reste la source de vérité ; l'index mobile doit pouvoir être reconstruit.

## Architecture fonctionnelle

```mermaid
flowchart LR
  U[Capture clavier ou voix] --> D[Brouillon éditable]
  D --> V[Validation et écriture ciblée]
  V --> M[Documents Markdown locaux]
  M --> I[Index local reconstruisible]
  I --> L[Recherche et consultation]
```

L'accès aux documents passe par le mécanisme Android de sélection de fichiers et de dossiers. Le projet distingue les formes de capture : tâche, idée, ressource à consulter. Les titres vocaux proposés localement restent éditables.

## Garanties de conception

Préserver les métadonnées et le contenu non concerné. Relire le document avant écriture, refuser une cible ambiguë, rendre le conflit visible et ne pas déduire une destination du seul nom d'un fichier. L'index local sert à la consultation ; il n'est pas un second corpus canonique.

## Évaluation

Le dossier historique rapporte des tests sur des documents fictifs et des tests unitaires. Ils ne remplacent pas une validation sur téléphone, ni une vérification de la dictée hors ligne, des permissions, du réveil, du partage et de la persistance. Les objectifs sans services Google et sans permission Internet nécessitent une vérification sur la version livrée.

Sources : contrat de vault et état technique du prototype ; [état public](../STATUS.md) et [architecture](../ARCHITECTURE.md). Aucun contenu de notes personnelles ni chemin d'accès privé n'est publié.
