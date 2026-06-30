# Schéma des flux de données — Acerox Métallurgie

> Schéma Mermaid à compléter. Doit montrer :
> - **Sources** (capteurs IoT, ERP, logs, *bonus PDF*)
> - **Ingestion** (à concevoir en M3-B2)
> - **BDD pivot** (à modéliser en M3-B2)
> - **Modèle existant** Acerox (placeholder, hors-sujet ici)
>
> Légende explicite : qui produit, qui consomme, contraintes.

## Schéma

```mermaid
flowchart LR
    %% TODO — Compléter avec tes 3 sources retenues + 1 bonus si traité

    capteurs_iot.csv[📡 <br/>Structuré<br/>50 000 lignes<br/>timestamp, site, LP, T°, vibrations, débit<br/>Fréquence 4 à 8 minutes<br/>]
    erp_export.json[📋 <br/>Structuré / dictionnaire clés/valeurs<br/>2 000 lignes<br/>timestamp, ouvrier_id 🔒 , site, n° d'ordre, statut demande, quantité<br/>Fréquence ~3H<br/>]
    logs_machines.log[📝 <br/>Semi structuré, parsable<br/>30 000 lignes<br/>timestamp, site, nature : INFO / WARN / ERROR<br/>Fréquence 1 à 2 minutes minutes<br/>]

    INGEST[🔄 Ingestion<br/>à concevoir en M3-B2]
    BDD[(🗄️ BDD pivot<br/>SQLite)]
    MODEL[🧠 Modèle existant Acerox<br/>prédiction défauts qualité]

    capteurs_iot.csv --> INGEST
    erp_export.json --> INGEST
    logs_machines.log --> INGEST
    INGEST -->|normalisation + dédup| BDD
    BDD -->|consommée par| MODEL

    classDef source fill:#e1f5ff,stroke:#0277bd
    classDef tofix fill:#fff4e1,stroke:#c97a00,stroke-dasharray: 5 5
    class SRC1,SRC2,SRC3 source
    class INGEST tofix
```

## Légende

- **Producteur** : 
  - Capteurs industriels (température, vibration, débit)
  - Machine de pilotage générant des logs (INFO/WARN/ERROR)
  - ERP produisant les ordres de fabrication

- **Consommateur final** :
  - Analystes métier
  - Outils de reporting
  - Modèle IA de détection d'anomalies ou de prédiction des suspensions d'ordres

- **Contraintes critiques** (fréquence / RGPD / qualité) :
  - Fréquences d'échantillonnage très différentes entre capteurs, logs et ordres
  - La période temporelle est identique mais la fréquence d'échantillonage est différente : nécessité d'aligner les données temporellement avant analyse
  - Faible nombre d'ordres (≈ 2 000) par rapport au volume de mesures capteurs et de logs, à voir en fonction du modèle choisi
  - Contrôle de la qualité des données (données manquantes, doublons dans les timestamp)
  - Présence d'un identifiant d'opérateur dans le json pouvant être asscoié aux données des 2 autres sources  nécessitant une vigilance RGPD
  - Seul le site de Roubaix possède la ligne de production 4, ce qui pourrait expliquer un défaut du modèle actuel sur ce site. En cas de nouvel entraînement il faudra prendre cette donnée en compte --> création d'un modèle spécifique?

## Décisions associées


- Source(s) retenues en priorité :
  - ERP : source utilisée comme référentiel d'analyse (1 ligne = 1 ordre).
  - Logs machines : permettent de caractériser les incidents, alertes et erreurs survenus pendant les ordres.
  - Données capteurs IoT : apportent des indicateurs de fonctionnement des équipements (température, vibration, débit).

- Source(s) écartées :
  - Aucune source écartée. Les trois sources sont complémentaires et couvrent le même périmètre temporel.
  - Les données capteurs et logs ne sont pas utilisées comme référentiel principal en raison de leur granularité beaucoup plus élevée que celle des ordres de production.

- Source bonus (PDF) traitée ? Non évalué.

---

*Schéma produit par <JulienD>, <30/06/2026>, dans le cadre du brief M3-B1 ATOS.*
