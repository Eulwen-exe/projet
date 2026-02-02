# PROJET FINAL : Système de gestion d'inventaire PyInventory

## Objectifs

- Intégrer **TOUS** les concepts POO vus cette semaine
- Appliquer les design patterns Singleton, Factory et Observer
- Livrer un projet professionnel fonctionnel

## Cahier des charges

Finalisez le système de gestion d'inventaire PyInventory avec les fonctionnalités suivantes :

### 1. Architecture des produits (héritage + classes abstraites)

- Classe abstraite `Produit` avec méthodes abstraites (Jour 3)
- Classes concrètes : `ProduitPhysique`, `ProduitNumerique`, `ProduitPerissable`
- Factory `ProduitFactory` pour créer les produits

### 2. Gestion des catégories (encapsulation + propriétés)

- Classe `Categorie` avec attributs protégés (Jour 2)
- Propriétés pour `nom`, `description`
- Liste des produits de la catégorie

### 3. Gestionnaire d'inventaire (Singleton + Observer)

- Classe `GestionnaireInventaire` en Singleton
- Catalogue de tous les produits
- Système d'observateurs pour les alertes
- Méthodes : `ajouter_produit()`, `rechercher()`, `lister_stock_bas()`

### 4. Méthodes spéciales (Jour 4)

- Surcharge d'opérateurs pour comparer les produits
- `__str__`, `__repr__`, `__len__` sur le gestionnaire
- `__getitem__` pour accéder aux produits par référence

### 5. Interface console complète

```
===== PyInventory - Gestion d'Inventaire =====
1. Ajouter un produit
2. Rechercher un produit
3. Modifier le stock d'un produit
4. Afficher les alertes de stock bas
5. Afficher les produits périmés/expirant bientôt
6. Calculer la valeur totale de l'inventaire
7. Exporter l'inventaire (JSON)
8. Statistiques
0. Quitter
Choix : _
```