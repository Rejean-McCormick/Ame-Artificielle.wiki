# Implémentation de référence

Le projet contient maintenant une implémentation minimale du modèle Soul Graph décrit dans ce wiki.

## Ce qui est implémenté

- `SoulNode`, `SoulEdge`, `SoulGraph` et `SoulSnapshot` immuables ;
- activation déterministe et bornée des relations causales ;
- inhibition et renforcement ;
- dérivation d'un état affectif transitoire ;
- tendances de réaction structurées ;
- création explicite de snapshots biographiques ultérieurs ;
- `TraitVector` comme projection dérivée ;
- propositions symboliques marquées comme hypothèses ;
- numérologie comme source d'hypothèses ;
- adaptateur de forme Kristal v5 / `Structured Epistemic State` ;
- sécurité applicative séparée du modèle de personnalité.

## Ce qui demeure minimal

L'analyse du stimulus utilise actuellement des IDs explicites et un ancrage lexical simple. Le rendu textuel sert principalement au debug. L'imitation fine d'une personne réelle demandera une couche de résolution sémantique et un renderer de voix/persona beaucoup plus riches.

La carte du ciel n'a pas de calculateur normatif dans ce dépôt. Elle passe par une interface de propositions symboliques afin de ne pas inventer silencieusement des règles astrologiques qui n'ont pas encore été spécifiées ou testées.

## Principe conservé

`react()` ne modifie jamais le Soul Snapshot. Toute évolution de personnalité passe par la création explicite d'un autre snapshot lié au précédent.
