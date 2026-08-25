# Snapshots et Évolution

## Statut
**Page canonique**

---

## Principe

Une personne change dans le temps, mais l’Âme Artificielle ne s’auto-met pas à jour pendant une conversation.

Le projet représente l’évolution par une suite de **Soul Snapshots immuables**.

```text
John @ 18 ans -> John @ 30 ans -> John @ 45 ans
```

La flèche ne représente pas un apprentissage automatique du moteur. Elle représente une transformation **décrite explicitement** lors de la construction du nouveau snapshot.

---

## Pourquoi des snapshots

Cette approche permet :

- de reproduire un âge précis ;
- de comparer deux périodes de vie ;
- de retracer les causes proposées d’un changement ;
- de conserver la provenance ;
- de tester la cohérence historique ;
- d’éviter qu’une conversation fictive modifie silencieusement le modèle d’une personne réelle.

---

## Transformation biographique

Une transformation biographique décrit ce qui a changé et pourquoi.

Exemples :

- croyance abandonnée ;
- croyance reformulée ;
- association affaiblie ;
- valeur renforcée ;
- nouvel attachement ;
- stratégie intellectuelle acquise ;
- événement traumatique ;
- expérience corrective ;
- maturation ou changement de contexte.

---

## Exemple : révision d’un préjugé

Snapshot initial :

```text
Groupe X -> association négative -> méfiance
```

Événement biographique :

```text
Bob appartient à X
John et Bob ont une forte compatibilité
expériences positives répétées
```

Révision :

```text
expérience avec Bob
  contradicts -> généralisation négative

réévaluation intellectuelle
  weakens -> association X -> menace
```

Snapshot ultérieur :

```text
appartenance à X
  n’active plus automatiquement -> méfiance
```

Le modèle ne suppose pas qu’une seule amitié produit nécessairement ce résultat chez tout humain. Il encode explicitement que, **dans la biographie modélisée de ce sujet**, cette série d’expériences a été considérée comme causalement importante.

---

## Identité et continuité

Deux snapshots différents représentent la même personne historique si leur identité de sujet est commune, même si leur contenu psycho-causal diffère.

Il faut donc distinguer :

- `person_id` — identité de la personne modélisée ;
- `snapshot_id` — identité du modèle à une période ;
- `valid_during` — période représentée ;
- `derived_from_snapshot` — relation de filiation technique ;
- les assertions biographiques — explication psycho-causale du changement.

---

## Formulation canonique

> L’évolution d’une personnalité est représentée par plusieurs snapshots immuables d’une même personne. Les différences entre snapshots sont expliquées par des transformations biographiques explicites ; elles ne sont pas apprises automatiquement pendant l’interaction.
