# Développement et tests

## Publier une version
1. Modifier les fichiers concernés.
2. Mettre à jour le numéro de version dans `donnees.js`, `sw.js`, `version.json` et `index.html`, puis ajouter une ligne dans `MISE-A-JOUR.txt`.
3. Recalculer les empreintes et **signer** avec l'outil privé KVES (clé privée hors du dépôt, voir `outils/LISEZ-MOI.txt`).
4. Envoyer sur `main`. GitHub Pages publie en 1 à 3 minutes.

## Tests en local
```
cd tests
npm ci
npx playwright install chromium
node run.js
```
Plus de 70 suites Playwright vérifient les textes, le chiffrement, les calculs fiscaux, les PDF et les écrans.

## Vérification automatique (GitHub Actions)
| Workflow | Quand | Ce qu'il vérifie |
|---|---|---|
| **Verification** | chaque envoi, chaque PR, chaque lundi | signature (`outils/verifier.js`) puis tous les tests (Node 22) |
| **CodeQL** | chaque envoi, chaque PR, chaque lundi | failles dans le JavaScript et les workflows |
| **Dependabot** | chaque semaine | mises à jour des actions GitHub et de Playwright |

Si un workflow est rouge, ouvre-le dans l'onglet **Actions** : la ligne `ECHEC :` indique le test en cause.
