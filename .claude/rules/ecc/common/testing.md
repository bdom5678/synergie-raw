# Tests

Ce dépôt n'a pas de suite de tests ; on teste en proportion du risque, sans seuil de couverture.

## Quand écrire un test

- Calculs et transformations de données dans `outils/*.py` (relances, délais, export CSV, chiffrement) : ajouter un test pytest quand on les modifie.
- Correction de bug : écrire d'abord un test qui reproduit le bug, puis corriger.
- Mise en page ou texte seul : vérifier à l'œil (capture d'écran), pas besoin de test.

## Forme

- Structure Arrange / Act / Assert.
- Noms de tests qui décrivent le comportement attendu.
- Corriger le code, pas le test (sauf si le test est faux).
