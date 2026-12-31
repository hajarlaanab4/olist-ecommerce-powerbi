# Tableau de bord Power BI : ventes e-commerce Olist

Analyse d'environ 99 000 commandes réelles passées au Brésil entre 2016 et 2018.

## Objectif
Comprendre ce qui porte les ventes et suivre la qualité de livraison et la satisfaction client.

## Aperçu
### Vue d'ensemble
![Vue d'ensemble](page1.png)

- Chiffre d'affaires de 13,59 M (hors frais de port) pour un panier moyen de 136,68
- Beauté-santé (1,3 M) et montres-cadeaux (1,2 M) sont les deux premières catégories
- La carte de crédit représente 78 % des montants payés

### Produits et vendeurs
![Produits et vendeurs](page2.png)

- 3 095 vendeurs et 2,25 M de frais de port
- Le linge de maison (bed_bath_table) est la catégorie qui vend le plus d'articles
- Panier moyen et note moyenne comparés par catégorie

### Livraison et avis
![Livraison et avis](page3.png)

- 7,9 % des commandes sont livrées en retard
- L'Alagoas (23,0 %) et le Maranhão (18,9 %) sont les États les plus touchés
- La note moyenne est de 4,09/5, et la note 5 est de loin la plus fréquente

## Télécharger le fichier Power BI
[Télécharger le tableau de bord (.pbix, 34,5 Mo)](https://github.com/hajarlaanab4/olist-ecommerce-powerbi/releases/download/v1.0/Dashbord-oliste-3troispage.pbix)

## Démarche
1. **Power Query** : import de 8 fichiers CSV, nettoyage et typage des colonnes
2. **Modélisation** : schéma en étoile avec une table Calendrier
3. **DAX** : chiffre d'affaires, panier moyen, note moyenne, taux de retard
4. **Rapport** : 3 pages interactives avec filtres et navigation

## Outils
Power BI Desktop, Power Query, DAX

## Données
[Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## Auteur
Hajar Laanab
