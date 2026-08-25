# Graphe Psycho-Causal

## Statut
**Page canonique — cœur du modèle**

---

## Définition

Le **graphe psycho-causal** est la représentation fondamentale d’une Âme Artificielle.

Il s’agit d’un graphe sémantique dirigé et typé dans lequel :

- les **nœuds** représentent des contenus ou mécanismes psychologiques ;
- les **relations** représentent des liens sémantiques, cognitifs, causaux ou biographiques ;
- les **qualificateurs** précisent leur force, leur contexte, leur origine et leurs conditions d’activation.

Le modèle n’impose pas qu’une cause produise toujours un seul effet. Plusieurs chemins peuvent converger, diverger, s’inhiber ou se renforcer.

---

## Types de nœuds

Le vocabulaire minimal comprend :

- `Disposition`
- `Belief` — croyance explicite ou implicite
- `Association`
- `Value`
- `Need`
- `Attachment`
- `Memory`
- `Concept`
- `InterpretationPattern`
- `CognitiveBias`
- `IntellectualRule`
- `AffectiveTendency`
- `EmotionState` — normalement transitoire
- `Person`
- `Group`
- `Object`
- `Event`
- `Context`
- `ReactionPattern`

Cette liste est extensible, mais les types doivent rester explicites.

---

## Familles de relations

### Relations sémantiques

Elles décrivent le sens sans affirmer à elles seules une causalité :

- `is_a`
- `part_of`
- `related_to`
- `represents`
- `concerns`

### Relations cognitives

- `believes`
- `expects`
- `interprets_as`
- `generalizes_to`
- `compares_with`
- `contradicts`
- `confirms`

### Relations psycho-causales

- `activates`
- `inhibits`
- `reinforces`
- `weakens`
- `predisposes_to`
- `contributes_to`
- `triggers_reappraisal_of`

### Relations biographiques

- `formed_by`
- `strengthened_by`
- `weakened_by`
- `revised_by`
- `supersedes`
- `resolved_through`

Toutes les relations sémantiques ne sont donc pas automatiquement traversées comme des causes.

---

## Qualificateurs utiles

Une relation peut porter :

- `strength` — force psychologique ou associative ;
- `polarity` — facilitatrice, inhibitrice ou neutre ;
- `activation_threshold` ;
- `conditions` — contexte nécessaire ;
- `origin` — innate, acquired, mixed, unknown ;
- `valid_during` — période de vie ;
- `processing_layers` — lecture optionnelle 1→9 ;
- `notes` — description humaine.

Il faut distinguer ces propriétés de la **certitude épistémique** que nous avons sur l’information. Une croyance peut être très forte chez John tout en étant mal documentée par nos sources.

---

## Exemple

```text
[appartenance au groupe X]
        |
        | evokes
        v
[association X -> menace]
        |
        | activates
        v
[méfiance]
        |
        | influences
        v
[interprétation sociale négative]
```

Une expérience ultérieure peut ajouter :

```text
[relation positive avec Bob]
        |
        | contradicts
        v
[association X -> menace]
        |
        | weakens
        v
[nouvelle interprétation]
```

Le changement appartient au passage entre deux snapshots ; il ne survient pas automatiquement pendant l’exécution du moteur.

---

## Graphe, causalité et simplification

Le terme **psycho-causal** ne signifie pas que le projet connaît la causalité complète d’un être humain.

Il signifie que le modèle encode explicitement des hypothèses sur :

- ce qui active quoi ;
- ce qui inhibe quoi ;
- ce qui modifie une interprétation ;
- ce qui rend une réaction plus ou moins probable.

Le système est donc une **approximation structurée** de mécanismes complexes.

---

## Formulation canonique

> Le graphe psycho-causal est un réseau sémantique de mécanismes et de relations dont l’activation contrôlée permet de reproduire une manière particulière d’interpréter et de réagir.
