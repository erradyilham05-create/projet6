# Rapport de Projet : Normalisation et Structuration de la Base de Données Superstore 📊

## 1. Objectif du Projet

L'objectif principal était de transformer un fichier CSV "plat" (où toutes les données sont mélangées et répétées) en une base de données relationnelle **PostgreSQL** optimisée, respectant la  **3ème Forme Normale (3NF)** . Cette structure garantit l'intégrité des données, élimine les redondances et facilite les analyses futures.

---

## 2. Étapes de Réalisation

### 1️⃣ Création de la Base et Connexion Sécurisée

La connexion entre Python et PostgreSQL a été établie via `SQLAlchemy`.

* **Gestion du trafic :** Nous avons configuré un "Pool de connexions" pour limiter le nombre d'accès simultanés, évitant ainsi l'erreur fatale  *"Too many clients"* .
* **Sécurité :** L'utilisation de gestionnaires de contexte (`with engine.connect()`) garantit que chaque connexion est fermée automatiquement, même en cas d'erreur dans le script.

### 2️⃣ Conception du Modèle Relationnel (Schéma 3NF)

Le dataset a été éclaté en **7 tables distinctes** pour supprimer les répétitions inutiles :

* **Tables de Référence :** `Regions`, `Categories`, `Customers`.
* **Tables Hiérarchiques :** `Sub_Categories` (liée aux catégories).
* **Tables Opérationnelles :** * `Products` (lié aux sous-catégories).
  * `Orders` (centralisant les informations de commande, liées aux clients et régions).
  * `Order_Items` (contenant les détails financiers : ventes, profits, quantités).

### 3️⃣ Chargement et Normalisation (ETL)

Le processus de chargement a suivi une logique de dépendance :

* **Extraction :** Utilisation de Pandas pour isoler les valeurs uniques de chaque entité.
* **Mapping des Clés :** Pour chaque table dépendante (ex: Produits), le script a récupéré les identifiants (IDs) générés par la base de données pour assurer un lien parfait entre les tables (Clés Étrangères).
* **Nettoyage :** Conversion des formats de date et formatage des colonnes numériques pour une insertion propre.

### 4️⃣ Transformations Complémentaires et Vues Analytiques

Pour simplifier le travail de visualisation (Semaîne prochaine), nous avons créé des **Vues SQL** qui pré-calculent les indicateurs clés :

* **View_Sales_Metrics :** Calcule automatiquement le total des ventes par produit, région et catégorie. Elle évite d'avoir à réécrire des jointures complexes.
* **View_Profit_Analysis :** Analyse la rentabilité moyenne par commande et par segment de client. Ces métriques sont désormais accessibles d'un simple clic dans la base de données.
