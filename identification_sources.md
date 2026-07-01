# Note d'identification des sources — Acerox Métallurgie

> Document remis à **Sébastien Marchand** (chef de projet industrialisation
> Acerox). **2-3 pages max.** Public : décideur métier non-technique —
> langage courant, pas de jargon scikit-learn ou SQL.
> Auteur : `JulienD` — Date : `30/06/2026`

## 1. Contexte

Acerox est une entreprise travaillant dans le secteur de la Métallurgie. Elle emploie 800 salariés et possède 3 sites de production.

L'entreprise dispose déjà d'un modele de prédiction de defauts qualite. Le chef de
projet industrialisation souhaite enrichir ce modèle en utilisant de nouvelles
sources afin d'ameliorer l'anticipation des risques de non-conformite. La priorité est donnée au site de Roubaix sur le quel le modèle fonctionne moins bien.

Cette note est une analyse préliminaire qui vise a identifier les sources disponibles, leur qualite initiale et les
risques associes avant d'envisager la phase de
modelisation.


## 2. Demande métier reformulée

> 1 paragraphe — ce que Sébastien veut **vraiment**, distingué de ce qu'il
> a *dit*. Reformulation en termes de décision métier à améliorer.

Ce que Sebastien a exprime :

- Les trois sites fonctionnent sur des principes proches, avec une IT est centralisée à Lyon.
- L'objectif prioritaire est de reduire de 20% les non-conformites sur le site de Roubaix.
- Le coût d'un défaut non détecté est supérieur au coût d'une fausse alerte.
- L'enjeu est de passer d'une détection avec alerte à une analyse prédictive des besoins de maintenance.

Reformulation :

Acerox cherche à améliorer la fiabilité de son modèle, notamment sur le site de Roubaix, et souhaite le rendre capable de lever des alertes au plus tôt pour pouvoir plannifier les opérations de maintenance sans subir d'arrêt de ligne de production non prévu.

## 3. Inventaire des sources

> Une ligne par source que **vous** avez identifiée (fichiers reçus +
> ce que vous découvrez en explorant les données). Le nom exact du fichier
> fait partie de l'inventaire à dresser.

| Source | Format | Volume | Fréquence | Qualité observée | Risques RGPD | Pertinence métier |
|---|---|---|---|---|---|---|
| capteurs_iot.csv | CSV | ~50 000 lignes, 7 colonnes | ~5 minutes, période avril 2026 | Peu de manquants (vibration ~1,5%), Lyon a 2 fois moins de mesures que les 2 autres sites | Pas d'identifiant nominatif à vérifier lors du croisement avec lmes autres sources | Forte : grandeurs physiques utiles pour détecter une dérive ou un défaut machine |
| erp_export.json | JSON structuré | ~2 000 ordres | quelques heures, période avril 2026 | Données exploitables, 9 features métier, 5% de valeurs manquantes sur ouvrier_id | ouvrier_id peut permettre l'identification d'un operateur, à voir suppression/pseudonymisation | Forte : contient les ordres de fabrication, permet de rapporter les autres données à une opération unique |
| logs_machines.log | Texte semi-structure parsable (timestamp, site, ligne, niveau, evenement) | Environ 30 000 lignes, 5 features | < à 1H, période avril 2026 | Facilement parsable avec une expression régulière, niveau INFO/WARN/ERROR disponible, informations écrite par le système de pilotage machine potentiellement non directement corrélé à la machine de mesure | Pas de donnée personnelle explicite, risque de recoupement avec le fichier erp en utilisant l'heure et la machine | Forte : apporte des signaux d'incidents complémentaires des capteurs |

## 4. Recommandations

> 3-5 puces. Quelles sources ingérer en priorité ? Lesquelles écarter et
> pourquoi ?

- Utiliser erp_export.json comme référence d'analyse pour un groupement par ordre
- Utiliser capteurs_iot.csv pour les données capteurs qui alimenteront le modèle de prédiction
- Utilisation éventuelle des logs si les messages WARN/ERROR caractérisent une alerte machine ou un arrêt de la ligne de prduction lié à une non conformité
- Supprimer le champ ouvrier_id s'il n'est pas nécessaire au traitement, sinon pseudonymisation forte et usage justifié.
- Mettre en place un contrôle qualité avant modelisation : complétude et cohérence temporelle, homogénéité entre les sites/lignes

## 5. Points à clarifier avec Sébastien

> 3-5 questions ouvertes restantes — preuve de lucidité sur ce qu'on ne
> sait pas encore.

1. Comment identifier un défaut dans les données actuelles?
2. Pourquoi le site de Lyon est-il sous-représenté? Est-ce lié à la période, est-ce structurel ou un problème de collecte?
3. Si on souhaite utiliser le fichier log, les libellés des messages sont ils uniformisés entre sites?
4. L'analyse préliminaire montre que la ligne L4 n'est présente que sur le site de Roubaix. Etait-elle déjà en place lors de la création du modèle actuellement en production? Modèle spécifique peut-être envisageable si généralisation compliquée
5. Le parmètre ouvrier_id est-il utile pour le traitement ?

## 6. Limites de cette note

> Ce qu'on n'a **pas** fait, et qu'il faudrait faire plus tard.

- Pas d'EDA complète, il faudra compléter l'analyse de la qualité des données
- Vérification de la robustesse du parsing logs sur des periodes plus longues
- Evaluation du modèle actuel sur une base de validation, évaluation de la capacité à prédire les défauts

---

*Note produite par JulienD, 01/07/2026, dans le cadre du brief M3-B1 ATOS.*
