# Architecture

Application web installable (PWA), sans serveur ni dépendance externe. Les scripts classiques partagent une même portée globale.

## Ordre de chargement (`index.html`)
`theme-init.js` → textes (`langues.js`, `lang-en.js`, `lang-ar.js`, `lang-ary.js`) → `donnees.js` (version, règles légales) → `qr.js` → `signature.js` → `securite.js` (chiffrement) → `app-noyau.js` (état, coffre, sauvegarde) → `pdf.js` → `app-vues.js` → aides (`aide*.js`) → écrans (`app-factures.js`, `app-declarations.js`, `app-depenses.js`, `app-encaissements.js`, `app-reglages.js`) → `app-maj.js`.

Les règles fiscales par année (`regles-AAAA.js`) sont chargées au démarrage. Chaque fichier est listé dans `SIGNATURE-KVES.txt` et dans le cache de `sw.js`.

## Données
- Un **coffre unique chiffré** dans IndexedDB (`amk-v1-db`, clés `vault` et `vault.bak`).
- Chiffrement : PBKDF2-SHA256 (600 000 itérations) → clé qui protège une clé de données AES-256-GCM. Une clé de récupération protège la même clé de données.
- Montants stockés en **centimes**.
- Seuls des réglages non sensibles sont dans `localStorage` (préfixe `amk.`).

## Écrans
Chaque écran du menu Plus est une fonction de l'objet `subs`, appelée par `nav('more','nom')`. Tout texte affiché passe par `esc()`. La CSP interdit les scripts et styles en ligne.

## Textes
Toute chaîne visible est dans `langues.js` (français, référence), avec son équivalent dans `lang-en.js`, `lang-ar.js` et `lang-ary.js`. Les factures et récapitulatifs restent en français.

## Hors ligne et mises à jour (`sw.js`)
Le cache est versionné (`amk-vX.Y.Z`). La signature est écrite en dernier pour ne jamais valider un cache incomplet. Une nouvelle version n'est servie qu'après acceptation (message `accept`).

## Règles légales
`donnees.js` (`REGLES`) : chaque règle porte sa source (article) et un indicateur « vérifié » ou « à vérifier ».
