# Bureau-TI

Marketplace personnelle de plugins [Claude Code](https://claude.com/claude-code). Elle contient pour l'instant un seul plugin, `bureau-dev` : un Bureau de développement de 34 agents spécialisés (direction, architectes, analystes, développeurs, qualité, documentation, spécialistes) coordonnés par un orchestrateur.

## Installation

Dans Claude Code :

```
/plugin marketplace add nicolaslallier/Bureau-TI
/plugin install bureau-dev@bureau-ti
```

## Utilisation

- Dans une session : `/bureau-dev:bureau <demande>`
- Comme agent principal : `claude --agent bureau-dev:orchestrateur`

## Arborescence

```
.claude-plugin/marketplace.json    Catalogue de la marketplace (bureau-ti)
plugins/bureau-dev/
  .claude-plugin/plugin.json       Manifeste du plugin
  agents/                          Les 34 agents (un fichier .md par rôle)
  skills/bureau/SKILL.md           Skill /bureau-dev:bureau
  README.md                        Documentation du plugin
LICENSE
```

## Publier une nouvelle version

1. Modifier le plugin dans `plugins/bureau-dev/`.
2. Incrémenter `version` dans `plugins/bureau-dev/.claude-plugin/plugin.json` **et** dans `.claude-plugin/marketplace.json` (les deux doivent rester identiques).
3. Valider avec `claude plugin validate .`, commiter et pousser.
4. Côté client : `/plugin marketplace update bureau-ti`, puis mise à jour du plugin.
