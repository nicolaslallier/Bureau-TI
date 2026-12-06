# Bureau-TI

Marketplace personnelle de plugins [Claude Code](https://claude.com/claude-code). Elle contient pour l'instant un seul plugin, `bureau-it` : un Bureau de développement de 34 agents spécialisés (direction, architectes, analystes, développeurs, qualité, documentation, spécialistes) coordonnés par un orchestrateur.

## Installation

Dans Claude Code :

```
/plugin marketplace add nicolaslallier/Bureau-TI
/plugin install bureau-it@bureau-ti
```

## Utilisation

- Dans une session : `/bureau-it:bureau <demande>`
- Comme agent principal : `claude --agent bureau-it:orchestrateur`

## Arborescence

```
.claude-plugin/marketplace.json    Catalogue de la marketplace (bureau-ti)
plugins/bureau-it/
  .claude-plugin/plugin.json       Manifeste du plugin
  agents/                          Les 34 agents (un fichier .md par rôle)
  skills/bureau/SKILL.md           Skill /bureau-it:bureau
  README.md                        Documentation du plugin
LICENSE
```

## Publier une nouvelle version

1. Modifier le plugin dans `plugins/bureau-it/`.
2. Incrémenter `version` dans `plugins/bureau-it/.claude-plugin/plugin.json` **et** dans `.claude-plugin/marketplace.json` (les deux doivent rester identiques).
3. Valider avec `claude plugin validate .`, commiter et pousser.
4. Côté client : `/plugin marketplace update bureau-ti`, puis mise à jour du plugin.
