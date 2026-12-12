# Analyse des ventes automobiles — Qlik Sense

Application analytique **Qlik Sense** (Qlik Cloud) réalisée dans le cadre du **BUT Science des données, parcours VCOD**, à l'IUT de Roubaix (sujet d'examen d'entraînement).

À partir de 10 fichiers Excel décrivant l'activité d'un concessionnaire (clients, commandes, produits, employés…), l'application modélise les données, résout une boucle dans le modèle associatif et restitue l'activité dans trois tableaux de bord : **Clients**, **Employés** et **Ventes**.

![Feuille Analyse Clients](captures/analyse-clients.jpg)

## Chiffres clés

| Indicateur | Valeur |
|---|---|
| Chiffre d'affaires total | **108 431 600 €** |
| Nombre de ventes (commandes) | **305** |
| Clients | **35** |
| Période couverte | **2003 – 2006** |

## Compétences mobilisées

- **Script de chargement Qlik** : `LOAD … FROM` depuis Excel, renommage des champs, champs calculés
- **Modélisation associative** : clés communes, suppression des clés synthétiques, **résolution d'une boucle**
- **Mesures maîtres** et dimensions hiérarchiques (*drill-down*)
- **Data visualisation** : KPI, tableau avec mise en forme conditionnelle, carte, Top / Flop, nuage de points, courbes, treemap
- **Filtres** : volets Calendrier (Année, Mois, Jour) et Géographique (Pays, Région, Ville du client) sur chaque feuille

## Les données

Dix fichiers Excel (dossier [`data/`](data/)) :

| Fichier | Contenu | Lignes |
|---|---|---|
| CLIENT | Clients, ville, région, vendeur attitré | 35 |
| COMMANDE | Commandes et date | 305 |
| COMMANDE_LIG | Lignes de commande (produit, quantité, couleur) | 438 |
| PRODUIT | Modèles de voitures, prix, famille, pays de fabrication | 11 |
| FAMILLE | Sport, Familiale, 4x4, Monospace, Citadine | 5 |
| PAYS | Pays | 17 |
| REGION | Régions et leur pays | 11 |
| COULEUR | Couleurs | 8 |
| EMPLOYE | Employés (vendeurs) | 20 |
| QUALITE | Qualifications des employés | 8 |

## Modélisation

Le script ([`script/load_script.qvs`](script/load_script.qvs)) est découpé en **une section par fichier Excel**, précédée d'une section `Main` (formats français, variable de chemin).

Principaux traitements :

- **CLIENT** : nouveau champ `Client` = `PNOM & ' ' & NOM`
- **COMMANDE** : champs `Année`, `Mois` et `Jour` calculés à partir de `COMM_DATE`
- **EMPLOYE** : `EMP_ID AS VENDEUR`, pour relier chaque employé aux clients qu'il suit
- Tous les champs `NOM` sont renommés (`Produit`, `Famille`, `Couleur`…) pour éviter les **clés synthétiques**

### Résolution de la boucle

La table **PAYS** a deux rôles : le pays où **habite le client** (via REGION) et le pays où **le produit est fabriqué** (via PRODUIT). Reliée aux deux, elle ferme une boucle CLIENT → COMMANDE → COMMANDE_LIG → PRODUIT → PAYS → REGION → CLIENT.

Solution : charger PAYS **deux fois**, sous deux noms de champs différents.

```qlik
PAYS_CLIENT:
LOAD PAYS_ID AS PAYS_CLIENT_ID, NOM AS [Pays client]
FROM [lib://DataFiles/EXAMEN_PAYS.xlsx] (ooxml, embedded labels, table is PAYS);

PAYS_FABRICATION:
LOAD PAYS_ID AS PAYS_FAB_ID, NOM AS [Pays fabrication]
FROM [lib://DataFiles/EXAMEN_PAYS.xlsx] (ooxml, embedded labels, table is PAYS);
```

### Modèle obtenu

```mermaid
graph LR
    QUALITE -- QUAL_ID --- EMPLOYE
    EMPLOYE -- VENDEUR --- CLIENT
    CLIENT -- REG_ID --- REGION
    REGION -- PAYS_CLIENT_ID --- PAYS_CLIENT
    CLIENT -- CLT_ID --- COMMANDE
    COMMANDE -- COMM_ID --- COMMANDE_LIG
    COMMANDE_LIG -- COUL_ID --- COULEUR
    COMMANDE_LIG -- PROD_ID --- PRODUIT
    PRODUIT -- FAM_ID --- FAMILLE
    PRODUIT -- PAYS_FAB_ID --- PAYS_FABRICATION
```

11 tables, **aucune boucle, aucune clé synthétique**.

## Mesures

| Mesure maître | Expression |
|---|---|
| Chiffre d'affaires | `Sum(PRIX * LC_QUANT)` |
| Nombre de ventes | `Count(DISTINCT COMM_ID)` |
| Nombre de clients | `Count(DISTINCT CLT_ID)` |

Le chiffre d'affaires multiplie, **ligne de commande par ligne de commande**, le prix du produit (table PRODUIT) par la quantité (table COMMANDE_LIG), puis additionne le tout. Les deux tables sont associées par `PROD_ID`.

## Tableaux de bord

### Analyse Clients

![Analyse Clients](captures/analyse-clients.jpg)

- **Chiffre d'affaires par client** avec mise en forme conditionnelle : vert si CA ≥ 5 000 000 €, rouge si CA ≤ 1 000 000 €
  ```qlik
  If(Sum(PRIX*LC_QUANT) >= 5000000, RGB(0,150,70),
     If(Sum(PRIX*LC_QUANT) <= 1000000, RGB(210,40,40)))
  ```
- **Carte** du nombre de clients par pays (couche de zones, couleur par mesure)
- **KPI** : nombre de ventes et chiffre d'affaires

### Analyse Employés

![Analyse Employés](captures/analyse-employes.jpg)

- **Top 3** des employés par nombre de ventes (limite de dimension : 3 premières valeurs)
- **Flop 3**, calculé parmi les employés ayant réalisé au moins une vente :
  `Aggr(If(Count(DISTINCT COMM_ID) > 0, Employé), Employé)`
- **Nuage de points** chiffre d'affaires × nombre de ventes par employé

### Analyse Ventes

![Analyse Ventes](captures/analyse-ventes.jpg)

- **Évolution du CA** par Année puis Mois (dimension hiérarchique *drill-down*)
- **Comparaison du CA mensuel par année** (une courbe par année)
- **Treemap** du CA par famille de produit puis par produit

## Reproduire le projet

1. Dans Qlik Cloud, créer une application et importer les fichiers du dossier `data/` dans **DataFiles**.
2. Coller le contenu de `script/load_script.qvs` dans l'**Éditeur de chargement de données** et lancer le chargement.
3. Créer les mesures maîtres ci-dessus, puis les trois feuilles.

## Auteur

**Ahmed Sylla** — étudiant en BUT Science des données (VCOD), IUT de Roubaix
[Portfolio](https://ahmad7-git.github.io/) · [LinkedIn](https://www.linkedin.com/in/ahmed-sylla-897848250)
