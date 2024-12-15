# Documentation du projet 

## Vidéo de présentation du projet : https://youtu.be/tjBzY3qzchc

## Fonctionnalités

### Objectif principal

Le programme vise à gérer efficacement des fichiers CSV en ligne de commande, avec des fonctionnalités adaptées aux besoins de gestion de produits. Ces fonctionnalités ont été définies en suivant l’approche SMART (Spécifique, Mesurable, Acceptable, Réaliste, Temporellement défini).

### Fonctionnalités principales

1. **Création de fichiers CSV** :

   - Permet de créer un fichier CSV dans le dossier `liste_csv`.
   - Structure prédéfinie avec les colonnes : `nom du produit`, `quantité`, `prix unitaire`, et `catégorie`.

2. **Ajout de produits** :

   - Ajoute des produits à un fichier CSV existant.
   - Prend en compte quatre champs obligatoires : nom, quantité, prix unitaire et catégorie.

3. **Suppression de produits** :

   - Supprime une ligne d'un fichier CSV selon le nom du produit.
   - Fonctionnalité également compatible avec les fichiers récapitulatifs.

4. **Fusion de fichiers CSV** :

   - Combine plusieurs fichiers CSV du dossier `liste_csv` en un seul fichier récapitulatif enregistré dans `recap_csv`.
   - Gère les conflits de colonnes pour garantir une structure uniforme.

5. **Recherche de produits** :

   - Recherche un produit en fonction de différents critères : nom, catégorie, prix ou quantité.
   - Affiche les résultats sous un format clair et lisible.

6. **Organisation automatique des fichiers** :

   - Classe les fichiers individuels dans le dossier `liste_csv`.
   - Place les fichiers récapitulatifs dans le dossier `recap_csv`.

### Fonctionnalités futures potentielles

Pour rendre ce projet encore plus complet et répondre à des besoins avancés, plusieurs fonctionnalités pourraient être ajoutées :

1. **Système de tri des fichiers récapitulatifs** :
   - Implémenter un système permettant de trier les produits dans les fichiers récapitulatifs selon différents critères : par catégorie, par prix croissant/décroissant ou par quantité disponible.

2. **Statistiques automatiques** :
   - Ajouter une fonctionnalité générant des statistiques globales, telles que le total des produits par catégorie, la valeur totale des stocks ou encore les produits les plus chers/moins chers.

3. **Exportation en formats divers** :
   - Permettre l'exportation des données CSV vers d'autres formats comme Excel (.xlsx) ou JSON pour une meilleure compatibilité avec d'autres outils.

4. **Interface graphique (GUI)** :
   - Intégrer une interface utilisateur visuelle pour permettre une gestion simplifiée des fichiers sans passer par la ligne de commande.


### Bénéfices clés

- Gestion centralisée et intuitive des fichiers CSV.
- Adaptation aux besoins dynamiques grâce à un développement modulaire.
- Compatibilité avec le format PEP8, assurant une maintenance simplifiée.

---

## Rapport sur l’utilisation des outils d’IA

### Outils utilisés

1. **ChatGPT (version payante)** : Principal outil utilisé pour ce projet.
2. **Claude.AI** : Testé brièvement mais jugé peu performant pour ce besoin.

### Expérience et stratégie

- **Approche pas à pas** :
  J’ai constaté que ChatGPT est plus efficace lorsqu’il travaille sur des tâches fractionnées. Plutôt que de donner toutes les consignes à la fois, j’ai divisé le projet en plusieurs étapes claires.

  **Exemple** : Pour créer la fonctionnalité d’ajout de produits, j’ai d’abord demandé une structure basique du fichier CSV, puis j’ai itéré pour inclure la validation des données et le formatage conforme à PEP8.

- **Roadmap initiale** :
  La première étape a été de demander une roadmap à ChatGPT en lui fournissant toutes les consignes du projet. Cela m’a permis de structurer mon travail efficacement.

  **Exemple** : En partageant toutes les fonctionnalités souhaitées (création, fusion, recherche), ChatGPT a proposé un ordre logique pour les développer, en mettant en avant les dépendances entre les modules.

- **Création de la structure** :
  J’ai demandé à ChatGPT de générer une base de code initiale. À partir de cette structure, j’ai ajouté progressivement des fonctionnalités tout en vérifiant leur fonctionnement après chaque ajout.

- **Gestion des problèmes** :
  Lors du développement de la fonctionnalité de recherche, j’ai rencontré des difficultés. Après plusieurs tentatives infructueuses, j’ai demandé à ChatGPT d’expliquer son code ligne par ligne. Cela m’a permis de réécrire cette partie selon mes besoins. Ensuite, je lui ai confié la mise en conformité PEP8 et la correction des bugs.

  **Exemple** : Malgré mes explications, la recherche par plusieurs critères ne fonctionnait pas comme prévu. J’ai donc demandé une analyse détaillée du code et utilisé cette base pour effectuer les ajustements nécessaires.

- **Documentation** :
  La génération du guide utilisateur (README) a été un succès. ChatGPT a fourni des explications claires et précises que j’ai ajustées selon mes préférences.

  **Exemple** : En expliquant le fonctionnement des arguments en ligne de commande, l’outil a rédigé une section très complète, que j’ai simplement reformulée pour correspondre à mon style.

- **Tests unitaires** :
  En lui donnant les spécifications de ce que je voulais tester, j’ai pu obtenir une base fonctionnelle pour les tests unitaires, adaptée à mes besoins.

  **Exemple** : ChatGPT a proposé une structure de test pour vérifier les cas limites (ex. ajout de produits avec des champs vides ou non valides), ce qui a grandement facilité la validation du code.

### Recommandations pour l’utilisation des IA

- Toujours structurer son projet à l’avance.
- Décomposer les tâches en petites unités avant de solliciter l’IA.
- Redémarrer une discussion lorsque l’IA s’éloigne des attentes.
- Vérifier et comprendre les résultats fournis par l’IA.
- Utiliser l’IA comme un assistant pour clarifier les concepts et résoudre les problèmes complexes, mais toujours valider les solutions fournies.

---

Ce projet a été une excellente expérience d’intégration entre mon savoir-faire et l’assistance d’une intelligence artificielle, me permettant d’aboutir à un résultat fonctionnel et bien documenté.

