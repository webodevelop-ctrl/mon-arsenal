# mon-arsenal

Un plugin Claude Code qui réunit des skills, des agents et des hooks pour générer, relire, tester et sécuriser un projet JavaScript.

## Contenu

### Skills

| Skill | Rôle | Déclenchement |
| --- | --- | --- |
| `/mon-arsenal:entretien` | Cadre une fonctionnalité en t'interrogeant, tient `GLOSSAIRE.md` et écrit `SPEC.md`, sans aucun code | Par toi seulement |
| `/mon-arsenal:audit-security` | Cherche les secrets en dur et vérifie l'hygiène des fichiers d'environnement | Par toi ou par Claude |
| `/mon-arsenal:scaffold-api` | Génère un endpoint d'API : routes, validation et tests | Par toi ou par Claude |
| `/mon-arsenal:scaffold-component` | Génère un composant React et son test | Par toi ou par Claude |
| `/mon-arsenal:create-migration` | Écrit une migration SQL horodatée, sans jamais l'appliquer | Par toi seulement |
| `/mon-arsenal:deploy-stage` | Déroule le déploiement vers le staging, à blanc si `deploy.staging.json` est absent | Par toi seulement |

`entretien` reprend des idées des skills [`grilling`](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md) et [`domain-modeling`](https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/SKILL.md) de Matt Pocock.

### Agents

| Agent | Rôle |
| --- | --- |
| `mon-arsenal:Explore` | Cherche et lit le code sans rien changer |
| `mon-arsenal:code-reviewer` | Relit le code en lecture seule et classe les problèmes par priorité |
| `mon-arsenal:security-auditor` | Audite la sécurité du code, sans le modifier |
| `mon-arsenal:accessibility-checker` | Vérifie l'accessibilité des composants UI, en lecture seule |
| `mon-arsenal:test-writer` | Écrit et lance les tests manquants |

`mon-arsenal:Explore` s'appelle par son nom complet. Il ne remplace pas l'agent `Explore` intégré à Claude Code : les deux coexistent.

### Hooks

| Événement | Effet |
| --- | --- |
| Avant une écriture (`Write`, `Edit`) | Bloque l'écriture dans les fichiers `.env` |
| Avant un `git commit` | Refuse le commit s'il reste un `TODO` ou un `FIXME` dans les fichiers JS, TS ou SQL |
| Après une écriture (`Write`, `Edit`) | Reformate le fichier avec Prettier |
| Quand Claude attend | Affiche une notification sur le bureau |
| Quand Claude s'arrête | Vérifie qu'il n'annonce pas de travail restant |

## Prérequis

- **`jq` sur la machine** : les hooks d'écriture s'en servent pour lire le chemin du fichier. Sans lui, l'écriture dans `.env` n'est pas bloquée et le formatage ne se fait pas.
- **Prettier installé dans le projet**, pour le hook de formatage : `npm install --save-dev prettier`. Sans lui, le hook signale une erreur, mais l'écriture est conservée.
- **macOS ou Linux pour les notifications** : `osascript` sur macOS (déjà présent), `notify-send` sur Linux. Ailleurs, aucune notification ne s'affiche.

## Installation

Dans Claude Code :

```text
/plugin marketplace add webodevelop-ctrl/mon-arsenal
/plugin install mon-arsenal@mes-plugins
```

Pour toute une équipe, une fois la marketplace ajoutée, depuis un terminal à la racine du projet :

```bash
claude plugin install mon-arsenal@mes-plugins --scope project
```

Le plugin est alors inscrit dans le `.claude/settings.json` du projet, à commiter pour le partager.

## Ce qui reste dans chaque projet

Le plugin ne contient ni permissions ni serveurs MCP. Chaque projet garde les siens :

- **Permissions** : dans `.claude/settings.json`. Par exemple, le plugin bloque l'écriture dans `.env`, mais pas sa lecture ; pour l'interdire, ajoute `Read(./.env)` à `permissions.deny`.
- **Serveurs MCP** : dans `.mcp.json`. `create-migration` a besoin d'un serveur nommé `postgres` et s'arrête s'il est absent.
