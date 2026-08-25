# Carte du Ciel et Hypothèse de Différenciation

## Statut
**Hypothèse expérimentale — non établie**

---

## Idée

Le projet pose l’hypothèse qu’une **carte du ciel natal** pourrait fournir une grille utile pour représenter ou prédire certaines différences individuelles.

Cette proposition n’est pas utilisée comme fait acquis. Elle doit être testée contre :

- des profils biographiques ;
- des évaluations indépendantes ;
- des baselines aléatoires ;
- des modèles sans information astrologique ;
- des tests en aveugle.

---

## Place dans l’architecture

La carte natale ne produit pas directement une personnalité complète.

Le pipeline conceptuel est :

```text
Natal Chart
   -> features structurées
   -> règles d’interprétation déclarées
   -> hypothèses de dispositions
   -> Soul Graph proposé
   -> comparaison aux observations
```

Une hypothèse peut être retenue, affaiblie, rejetée ou laissée indéterminée.

---

## Pourquoi Kristal est utile

Le projet doit pouvoir conserver simultanément :

- « le modèle astrologique propose X » ;
- « la biographie documente Y » ;
- « X et Y concordent » ou « X et Y divergent » ;
- le niveau de certitude et la provenance de chaque assertion.

Cela évite de transformer une hypothèse symbolique en vérité implicite.

---

## Principe de validation

Le test principal ne devrait pas être :

> Est-ce que l’astrologie semble plausible ?

mais :

> Est-ce qu’un modèle utilisant ces features prédit ou discrimine mieux certains aspects d’une personnalité qu’un modèle de contrôle, dans un protocole reproductible et aveugle ?

---

## Formulation canonique

> La carte du ciel est une hypothèse de différenciation des dispositions individuelles. Elle peut proposer des structures au Soul Graph, mais sa valeur doit être évaluée expérimentalement et son statut doit rester explicite.
