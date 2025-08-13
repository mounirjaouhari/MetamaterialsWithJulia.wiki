# Architecture du Framework

Le design de `MetamaterialsWithJulia` repose sur le principe de **séparation des préoccupations**. L'objectif est de découpler la **définition physique** d'un problème de son **implémentation numérique**.

## Les Piliers de l'Abstraction

1.  **`AbstractProblem`** : Représente la physique pure. Une structure qui hérite de ce type (ex: `HelmholtzProblem`) contient toutes les informations nécessaires : géométrie, matériaux, conditions aux limites, sources... Elle ne sait rien de la manière dont elle sera résolue.

2.  **`AbstractSolver`** : Représente un algorithme numérique. Une structure comme `GridapFEMSolver` sait comment prendre un `AbstractProblem` et le discrétiser pour produire un système d'équations.

3.  **`AbstractResult`** : Représente les données de sortie. Une structure comme `DispersionResult` encapsule les résultats d'une simulation de manière standardisée, prête à être utilisée par les modules de post-traitement.

## Flux de Données

Le flux de travail typique est le suivant :

`Définition du Problème` → `Choix du Solveur` → `solve(problème, solveur)` → `Obtention d'un Résultat` → `Post-traitement / Visualisation`

Cette architecture modulaire permet une grande flexibilité. Par exemple, pour ajouter un solveur par différences finies, il suffirait de créer une nouvelle structure `<: AbstractSolver` sans avoir à toucher au code de la définition des problèmes.
