# Notes d'entretien — Sébastien Marchand (Acerox)

> Notes prises au fil de l'eau pendant l'entretien fictif 9h30-10h00.
> **5 catégories à pré-remplir** avant l'entretien. Tu complètes au fil
> de l'eau. Distinction explicite *dit* (ce que Sébastien a effectivement
> formulé) vs *interprété* (ta lecture).
>
> Conservé en livrable du brief.

**Date** : `<30/06/2026>` — **Durée** : 30 min — **Présents** : Sébastien Marchand (chef de projet industrialisation Acerox) + `<Julien D>` (FastIA)

---

## 1. Besoin métier

> Quelle décision Sébastien veut-il améliorer ? Quel KPI métier ?

**Dit** : Etre capable de prédire les défauts qualités pour anticiper lmes maintenances, sachant que la non détection d'un défaut est plus coûteuse que les faux positifs. Objectif : -20% de défaut non détecté sur le site de Roubaix

**Interprété** : Trouver ce qui ne fonctionne pas dans le modèle actuel pour le site de Roubaix et évaluer le degré d'anticipation que permet le modèle

## 2. Sources et formats

> Qu'a-t-il à disposition ? Où ? Sous quel format ?

**Dit** : 3 sources de données sous 3 formats différents issues des capteurs sur les machines, du système de pilotage des machines et de l'ERP. Les acqisitions sont continues à une fréquence inconnue. Aucune idée sur le format des logs machine

**Interprété** : A voir le format des logs, sont ils suffisamment structurés pour être parsés. 

## 3. Volumétrie et fréquence

> Combien de données ? À quelle cadence arrivent-elles ?

**Dit** : acquisition continue (1 mesure par seconde capteur) / pas d'info pour les logs machine. Les 3 sites sont identiques.

**Interprété** : vérifier la temporalité des données et l'homogénéité entre site/lignes de production

## 4. Contraintes (RGPD, sécurité, propriété)

> Quelles obligations légales ? Qui possède les données ? Quels accès
> sécurisés ?

**Dit** : données stockées en interne, pas de cloud. Il y a un identifiant opérateur pour un suivi des opérateurs sur la ligne. 

**Interprété** : risque RGPD sur l'id opérateur, à vérifier croisement de données qui pourrait propager le risque à d'autres données

## 5. Critères de succès

> Comment Sébastien saura-t-il qu'on a réussi ?

**Dit** : -20% de défaut sur le site de Roubaix

**Interprété** : Comment quantifier le résultat? Le modèle actuel permet-il d'avoir ce genre de KPÏ? Voir si on trouve dans les données, des spécificités sur le site de Roubaix

---

## Questions restées sans réponse

> Notes-le honnêtement — c'est précieux pour la note d'identification.

Comment sont caractérisées les défauts de qualité?
Ces défauts sont ils accessibles dans le dataset?
Le modèle a-t-il une base de test permettant de caractériser sa précision et son recall?

## Mes impressions à chaud (10 min après)


---

*Notes d'entretien produites par <ulien D, 30/06/2026.*
