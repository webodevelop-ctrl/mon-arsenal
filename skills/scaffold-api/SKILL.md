---
description: Génère un endpoint d'API (routes, validation, fichier de test)
  pour une ressource. À utiliser quand on demande de créer un endpoint, une
  route ou une API (« crée une API pour X », « il me faudrait un endpoint qui… »).
argument-hint: "[ressource]"
arguments: [ressource]
---

Crée l'endpoint d'API pour la ressource **$ressource** dans ce projet :

1. Lis CLAUDE.md, package.json, la configuration TypeScript si présente, et un
   endpoint existant s'il y en a un. Relève le framework HTTP, la bibliothèque
   de validation, l'accès aux données, le runner de test et l'état du schéma
   (modèle déclaré, migration présente, migration appliquée).
2. Génère les fichiers à l'emplacement et dans le style du projet, en
   TypeScript si le projet l'utilise, sinon en JavaScript :
   - **Routes** : lister, lire, créer, modifier, supprimer, sauf si la demande
     en précise moins. Codes HTTP explicites : 200, 201, 204, 400 si l'entrée
     est invalide, 404 si la ressource est introuvable.
   - **Validation** : dans son propre module, appliquée au corps et aux
     paramètres avant tout accès aux données. Reprends les champs du modèle
     existant ; s'il n'y en a pas, demande-les au lieu de les inventer.
   - **Accès aux données** : isolé derrière des fonctions injectables, pour
     pouvoir être remplacé par un double dans les tests.
   Sans convention existante : `api/$ressource/routes`, `validation` et
   `donnees`, avec l'extension du projet.
3. Ajoute le test adjacent avec le runner du projet :
   - validation : entrées valides, champs manquants, mauvais types ;
   - routes : succès, 400 et 404, avec un double de l'accès aux données ;
   - vraie base : seulement si le schéma est appliqué sur une base de test.
     Sinon, n'écris que les tests avec doubles.
4. Lance les tests et rapporte leur résultat réel. Si le runner ou une
   dépendance est absent, fournis le test comme exemple non exécuté et signale
   ce qui manque.

Règles :
- Nom de la ressource, casse et langue des identifiants : ceux du projet.
- Si un endpoint existe déjà pour cette ressource, arrête-toi et signale-le
  au lieu d'écraser.
- N'installe aucune dépendance et n'applique aucune migration sans accord :
  donne la commande à lancer.
- Des tests passés avec des doubles ne valident pas l'intégration. Tant que le
  schéma n'est pas appliqué, écris « intégration non vérifiée » dans le
  compte rendu et indique la migration restante.
- Ne lis pas `.env` ni `secrets/` ; cite seulement le nom des variables
  attendues par le code.
