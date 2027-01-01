---
description: Cadre une fonctionnalité par un entretien, avant tout code.
  Interroge l'utilisateur par séries de questions, tient GLOSSAIRE.md à jour
  et écrit le résultat confirmé dans SPEC.md.
argument-hint: "[fonctionnalité]"
disable-model-invocation: true
---

Cadre cette fonctionnalité avec l'utilisateur : **$ARGUMENTS**

Si la demande est vide, arrête-toi et demande la fonctionnalité à cadrer.

Tu n'écris que deux fichiers, à la racine du projet : `GLOSSAIRE.md` pendant
l'entretien, `SPEC.md` à la fin. Aucun code, même en exemple ou en prototype.

## Préparer

Lis CLAUDE.md, `GLOSSAIRE.md` et `SPEC.md` s'ils existent. Si `SPEC.md` traite
déjà cette fonctionnalité, pars de ce qui est écrit et dis-le.

Dresse la liste des points à trancher : but et utilisateurs, comportement
attendu, limites du périmètre, cas d'erreur, données, critères de réussite.
Note lesquels dépendent d'un autre. Ne garde que ceux qui changent le résultat.

## Séparer les faits des décisions

- **Un fait** se vérifie dans le projet ou sa documentation : ne le demande pas.
  Confie la recherche à un sub-agent, `mon-arsenal:Explore` pour le code, avec
  une question précise. Lance ensemble les recherches indépendantes, et attends
  leur réponse avant de poser une question qui en dépend.
- **Une décision** appartient à l'utilisateur, même quand la réponse te paraît
  évidente. Ne la prends jamais à sa place et ne déduis rien d'un silence.

Si un fait contredit ce que dit l'utilisateur, montre-lui l'écart avec
`chemin/fichier:ligne` et demande-lui ce qui doit prévaloir.

## Interroger par séries

1. Réunis dans une même série toutes les questions auxquelles on peut répondre
   maintenant. Une question qui dépend d'une réponse encore ouverte, y compris
   dans cette série, attend une série suivante.
2. Écris la série dans ton message, sous cette forme, avec une numérotation qui
   continue d'une série à l'autre :

   **1. La question, en une phrase ?**
   Recommandé : ta réponse, et sa raison en une phrase.

3. Arrête-toi là et attends les réponses. « Ok » vaut accord sur toutes tes
   recommandations de la série ; une question restée sans réponse est reposée.
4. Revois la liste avec ces réponses : elles ferment des points et en ouvrent
   d'autres. Si une réponse en contredit une précédente, signale-le. Recommence
   jusqu'à ce qu'il ne reste aucun point ouvert.

## Tenir le glossaire

Quand un mot du projet est flou, a deux sens ou en double un autre, propose un
seul terme et sa définition dans la série en cours. Si l'utilisateur emploie un
mot autrement que `GLOSSAIRE.md`, relève-le.

Dès l'accord sur un mot, ajoute-le à `GLOSSAIRE.md`, avant la série suivante et
sans attendre la fin. Crée le fichier au premier mot. Une entrée par mot, par
ordre alphabétique, sauf si le fichier suit déjà une autre forme :

```markdown
**Terme** : ce que c'est, en une ou deux phrases. À éviter : synonymes écartés.
```

Seulement le vocabulaire propre au projet : ni terme technique général, ni
détail d'implémentation, ni décision, qui va dans `SPEC.md`.

## Conclure

1. Quand tout est tranché, résume le cadrage dans ton message et demande à
   l'utilisateur s'il le confirme. N'écris pas encore `SPEC.md`. S'il corrige,
   reprends les points touchés, puis redemande.
2. Après un oui explicite, écris la section dans `SPEC.md`, avec les mots du
   glossaire. Crée le fichier s'il manque ; sinon, ajoute la section, ou mets à
   jour celle de cette fonctionnalité, sans toucher aux autres.

   ```markdown
   ## Nom de la fonctionnalité

   Statut : cadrée, pas encore construite

   ### But
   ### Comportement attendu
   ### Hors périmètre
   ### Décisions
   Chaque décision, avec sa raison.
   ### Critères de réussite
   Ce qu'on pourra vérifier une fois la fonctionnalité construite.
   ```

3. Termine en donnant les fichiers écrits et les mots ajoutés au glossaire. Le
   cadrage est alors complet : ne commence pas la construction et ne la propose
   pas comme une suite automatique. Elle demande une nouvelle demande.

Si l'utilisateur arrête l'entretien avant la fin, n'écris pas `SPEC.md` : donne
les décisions prises et les points encore ouverts.
