# Sécurité

## Dans l'application
- **Hors ligne** : aucune donnée n'est envoyée sur Internet.
- **Chiffrement** : PBKDF2-SHA256 (600 000 itérations) puis AES-256-GCM. Le mot de passe maître est facultatif ; une clé de récupération protège les sauvegardes.
- **CSP stricte** : aucun script, style en ligne ni connexion externe.
- **Verrouillage automatique** après 5 minutes d'inactivité.
- **Signature Ed25519** : `SIGNATURE-KVES.txt` liste l'empreinte SHA-256 de chaque fichier, `SIGNATURE-KVES.sig` la signe. Plus > Vérifier l'application recalcule tout.

## Dans le dépôt GitHub
- Détection des secrets et **protection à l'envoi** actives.
- Alertes et mises à jour de sécurité **Dependabot** actives.
- Analyse **CodeQL** à chaque modification.
- Règle **Protection main** : suppression et écrasement de l'historique interdits.
- Double authentification sur le compte propriétaire.

## Signaler une faille
Onglet **Security** > **Report a vulnerability** (signalement privé). Ne jamais publier de données comptables dans une demande publique.
