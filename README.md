# Bureau-TI

Marketplace personnelle de plugins [Claude Code](https://claude.com/claude-code). Elle contient pour l'instant un seul plugin, `bureau-it` : un Bureau de développement de 34 agents spécialisés (direction, architectes, analystes, développeurs, qualité, documentation, spécialistes) coordonnés par un orchestrateur.

## Installation

Dans Claude Code :

```
/plugin marketplace add nicolaslallier/Bureau-TI
/plugin install bureau-it@bureau-ti
```

## Migration depuis bureau-dev

Le plugin s'appelait avant `bureau-dev`. Si l'ancien reste installé à côté de `bureau-it`, les 34 rôles apparaissent en double (`bureau-dev:*` et `bureau-it:*`) et on risque de lancer la mauvaise copie. Désinstalle-le d'abord :

```
/plugin uninstall bureau-dev@<marketplace-d-origine>
/plugin uninstall bureau-dev@bureau-dev        # exemple : marketplace locale nommée bureau-dev
/plugin marketplace remove bureau-dev          # facultatif : retire l'ancienne marketplace
/plugin install bureau-it@bureau-ti
```

Si `claude plugin list` affiche `bureau-dev@synced`, le plugin vient de ton compte claude.ai et l'app de bureau le resynchronise : retire-le dans les réglages des plugins de claude.ai (ou de l'app), pas seulement en ligne de commande.

Mets ensuite à jour les notes, scripts et alias qui citent l'ancien nom : `bureau-dev:<rôle>` devient `bureau-it:<rôle>`, `/bureau-dev:bureau` devient `/bureau-it:bureau` et `claude --agent bureau-dev:orchestrateur` devient `claude --agent bureau-it:orchestrateur`.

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
  skills/bureau/references/        Consignes détaillées, lues au besoin
  README.md                        Documentation du plugin
LICENSE
```

## Publier une nouvelle version

1. Modifier le plugin dans `plugins/bureau-it/`.
2. Incrémenter `version` dans `plugins/bureau-it/.claude-plugin/plugin.json` **et** dans `.claude-plugin/marketplace.json` (les deux doivent rester identiques).
3. Valider avec `claude plugin validate .`, commiter et pousser.
4. Côté client : `/plugin marketplace update bureau-ti`, puis mise à jour du plugin.
