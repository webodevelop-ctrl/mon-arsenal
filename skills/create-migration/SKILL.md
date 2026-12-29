---
description: Génère un fichier de migration SQL horodaté dans migrations/
  pour un changement de schéma, à partir du schéma réel de la base.
  N'applique jamais la migration.
argument-hint: "\"[changement]\""
arguments: [changement]
disable-model-invocation: true
context: fork
background: false
---

Écris la migration SQL pour ce changement de schéma : **$changement**

Demande complète, si elle a été saisie sans guillemets : $ARGUMENTS

Si la demande est vide, arrête-toi et demande le changement voulu.

1. Inspecte le schéma réel avec le serveur MCP `postgres` :
   - `search_objects` pour les schémas, tables, colonnes, index et contraintes ;
   - `execute_sql` seulement si cela ne suffit pas, et uniquement pour des
     `SELECT` sur `information_schema` ou `pg_catalog`.
   Si le serveur est absent ou injoignable, arrête-toi et signale-le, sans
   écrire de fichier : ne déduis jamais le schéma du code.
2. Lis CLAUDE.md s'il existe, puis les routes existantes et leur validation.
   Relève les champs attendus, leurs types, leur caractère obligatoire et les
   conventions de nommage. S'il n'y a pas de routes, signale-le et continue.
3. Compare la demande, le schéma et les routes. Si le changement est déjà en
   place, ou trop ambigu pour choisir une table, une colonne ou un type,
   arrête-toi et explique ce qui manque. Signale les autres écarts entre
   routes et schéma sans les ajouter à la migration.
4. Regarde les fichiers de `migrations/` : suis leur style et repère une
   migration en attente qui ferait déjà ce changement. Crée le dossier
   s'il n'existe pas.
5. Obtiens l'horodatage avec `date -u +%Y%m%d%H%M%S`, puis écris
   `migrations/<horodatage>_<description_en_snake_case>.sql`, sans accents
   dans le nom, sous cette forme :

   ```sql
   -- up
   ALTER TABLE exemple ADD COLUMN champ text;

   -- down
   ALTER TABLE exemple DROP COLUMN champ;
   ```

Règles pour le fichier :
- `-- up` et `-- down` apparaissent une seule fois chacun, dans cet ordre,
  seuls sur leur ligne, sans indentation ni texte à la suite. Tout autre
  commentaire va sur sa propre ligne.
- `-- down` annule exactement `-- up`, dans l'ordre inverse. Si des données
  sont perdues dans un sens ou dans l'autre, indique-le en commentaire SQL.
- Tiens compte des lignes existantes : une colonne `NOT NULL` ajoutée à une
  table qui peut contenir des données exige un `DEFAULT` ou un remplissage
  préalable.
- N'écrase et ne modifie aucune migration existante.

Interdits :
- N'applique jamais la migration, même en partie, même pour la tester, même
  dans une transaction annulée : ni par `execute_sql`, ni par `psql`, ni par
  un script ou un outil de migration.
- N'envoie à `execute_sql` aucune instruction d'écriture ou de DDL
  (`INSERT`, `UPDATE`, `DELETE`, `CREATE`, `ALTER`, `DROP`, `TRUNCATE`…).
- Ne lis pas `.env` ni `secrets/`.

Termine par un compte rendu : chemin du fichier, SQL produit, état du schéma
constaté, écarts avec les routes et risques (perte de données, verrous).
Précise que la migration n'a été ni appliquée ni testée et qu'elle reste à
relire puis à appliquer par l'utilisateur.
