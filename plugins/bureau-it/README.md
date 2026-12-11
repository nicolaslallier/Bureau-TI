# Bureau de développement (bureau-it)

Une équipe de 34 agents spécialisés, rédigés en français, qui couvre le cycle complet de développement.

## Installation

```
/plugin marketplace add nicolaslallier/Bureau-TI
/plugin install bureau-it@bureau-ti
```

## Utilisation

- `/bureau-it:bureau <ta demande>` — fait passer la demande par le bureau : l'orchestrateur choisit les rôles, puis chaque agent intervient à son tour.
- `claude --agent bureau-it:orchestrateur` — démarre Claude Code avec l'orchestrateur comme agent principal : il planifie puis lance lui-même les autres agents.
- « Fais la rétrospective du bureau » — l'auditeur révise le travail des agents sur un dossier et te propose des améliorations au Bureau. Il ne modifie rien lui-même.
- Ou appelle un rôle directement : « demande à l'architecte de données de… », « fais réviser ça par le reviewer ».

### Consultations entre agents

Un agent peut poser une question à un autre rôle pendant son mandat : un dev demande une précision à un architecte, le chef de projet interroge le PO. L'essentiel des règles est dans la section « Règles communes » de chaque agent, et la procédure complète dans `skills/bureau/references/consultation.md` :

- la consultation sert à obtenir une réponse, pas à déléguer le livrable;
- l'agent consulté répond brièvement, ne modifie aucun fichier et ne consulte personne d'autre (pas de chaîne ni de boucle);
- trois consultations au maximum par mandat;
- chaque remise liste les consultations faites, et toute contradiction remonte à l'orchestrateur.

Ces garde-fous sont des consignes, pas des blocages techniques. L'imbrication dépend aussi de `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` (3 par défaut, ce qui suffit).

### Si l'orchestrateur dit qu'il ne peut pas lancer d'agent

L'orchestrateur lance les autres rôles avec l'outil `Agent`, déclaré dans son en-tête. S'il répond qu'il n'a que des outils de lecture :

1. Vérifie la version installée du plugin dans Claude Code (`/plugin`) : il faut qu'il soit à jour et que l'ancien `bureau-dev` ne soit plus installé (voir la note de migration du README du dépôt). Une copie plus ancienne n'a pas l'outil `Agent`.
2. Mets Claude Code à jour (`claude update`). L'outil s'appelait `Task` avant la version 2.1.63.
3. Vérifie que `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` n'est pas à `1` et qu'aucune règle `permissions.deny` ne bloque `Agent`.
4. En attendant, `/bureau-it:bureau <ta demande>` fonctionne dans n'importe quelle session : c'est la session principale qui lance les agents.

### TDD strict et plugin superpowers

Les cinq développeurs (`dev-backend`, `dev-frontend`, `dev-donnees`, `dev-devops`, `dev-ia`) travaillent en TDD strict : un test vu en échec pour la bonne raison avant toute ligne de code de production, puis le code minimal, puis la refactorisation au vert. Un bogue commence par un test qui le reproduit. Chaque remise de dev contient une ligne « Preuve TDD » (test, échec observé, passage au vert, suite exécutée, exceptions justifiées) que le reviewer contrôle : un comportement sans test est un constat Bloquant.

Les devs chargent eux-mêmes les skills du plugin [superpowers](https://github.com/obra/superpowers) : `test-driven-development`, `systematic-debugging` (cause racine avant tout correctif) et `verification-before-completion` (rien n'est « terminé » sans preuve exécutée). Installe-le pour en profiter :

```
/plugin install superpowers@claude-plugins-official
```

Sans superpowers, les devs appliquent les mêmes règles telles qu'écrites dans leur fichier et le signalent dans leur remise.

Les agents s'adaptent à trois contextes : assurance (travail), projet personnel, générique.

## L'équipe

### Direction

| Agent | Rôle | À utiliser pour |
|---|---|---|
| `sponsor` | Sponsor | Charte d'initiative (1 page) : objectif, bénéfices mesurables, contraintes, critères de succès |
| `product-owner` | Product Owner (PO) | Backlog priorisé |
| `chef-de-projet` | Chef de projet (PM) | Plan de projet et échéancier par jalons |
| `orchestrateur` | Orchestrateur | Plan d'orchestration (tableau : étape, rôle, mandat, intrants, livrable, parallèle?, point de contrôle) |

### Architecture

| Agent | Rôle | À utiliser pour |
|---|---|---|
| `architecte-entreprise` | Architecte d'entreprise | Analyse d'alignement (capacités touchées, applications touchées, écarts aux principes) |
| `architecte-affaires` | Architecte d'affaires | Carte de capacités (niveaux 1 à 3, vue ArchiMate 3.2 Capability Map) avec évaluation de maturité |
| `architecte-solution` | Architecte de solution | Document d'architecture de solution (contexte, structure applicative, déploiement — vues ArchiMate 3.2 en PlantUML) |
| `architecte-logiciel` | Architecte logiciel | Conception logicielle (modules et dépendances en vue ArchiMate 3.2 Application Structure; diagrammes de séquence UML en PlantUML au besoin) |
| `architecte-donnees` | Architecte de données | Modèles de données (vue ArchiMate 3.2 Information Structure, diagrammes ER en PlantUML, dictionnaire de données) |
| `architecte-integration` | Architecte d'intégration | Carte des flux d'intégration (vue ArchiMate 3.2 Application Cooperation) |
| `architecte-securite` | Architecte de sécurité | Modèle de menaces (actifs, menaces, contrôles, risque résiduel) |
| `architecte-infrastructure` | Architecte d'infrastructure et infonuagique | Architecture de déploiement (vues ArchiMate 3.2 Technology et Implementation and Deployment, environnements, dimensionnement) |
| `architecte-ia` | Architecte IA | Architecture IA (flux de données, modèles, composants de récupération, garde-fous — vues ArchiMate 3.2 en PlantUML) |

Les neuf architectes modélisent en ArchiMate 3.2, en PlantUML (`!include <archimate/Archimate>`), dans tous les contextes, projets personnels compris.

### Analyse

| Agent | Rôle | À utiliser pour |
|---|---|---|
| `analyste-affaires` | Analyste d'affaires | Énoncé du besoin et des objectifs mesurables |
| `analyste-fonctionnel` | Analyste fonctionnel | Spécification fonctionnelle détaillée |
| `analyste-organique` | Analyste organique (technique) | Analyse d'impact (fichiers, modules, tables, interfaces touchés) |
| `analyste-donnees` | Analyste de données | Rapport de profilage et de qualité |
| `analyste-processus` | Analyste de processus | Diagrammes de processus actuel et cible |
| `analyste-securite` | Analyste de sécurité et conformité | Registre des risques de sécurité |
| `analyste-ux` | Analyste UX | Personas et parcours utilisateur |

### Développement

| Agent | Rôle | À utiliser pour |
|---|---|---|
| `dev-backend` | Développeur backend | Code fonctionnel et testé |
| `dev-frontend` | Développeur frontend | Composants et écrans fonctionnels |
| `dev-donnees` | Développeur de données | Pipelines et scripts SQL |
| `dev-devops` | Développeur DevOps | Pipelines CI/CD |
| `dev-ia` | Développeur IA | Code du pipeline IA |

### Qualité

| Agent | Rôle | À utiliser pour |
|---|---|---|
| `reviewer` | Reviewer | Rapport de revue : constats classés Bloquant / Important / Mineur, chacun avec fichier:ligne, scénario d'échec concret et correction suggérée |
| `testeur` | Testeur | Plan de tests et matrice de couverture exigence → test |

### Documentation

| Agent | Rôle | À utiliser pour |
|---|---|---|
| `redacteur` | Rédacteur technique (Writer) | README et guides |

### Spécialistes

| Agent | Rôle | À utiliser pour |
|---|---|---|
| `specialiste-devops` | Spécialiste DevOps | Diagnostic et avis d'expert sur CI/CD, conteneurs, déploiement et observabilité |
| `specialiste-git` | Spécialiste Git | Branches, conflits, historique, récupération, PR et conventions Git/GitHub |
| `specialiste-reseau` | Spécialiste réseau | DNS, routage, pare-feu, VPN, proxy inverse, TLS, réseaux Docker : diagnostic et conception |
| `specialiste-apple` | Spécialiste Apple | macOS, Apple Silicon, launchd, permissions, Xcode et signature : administration et dépannage |
| `specialiste-infra` | Spécialiste infrastructure | Serveurs, stockage, sauvegardes et restauration, capacité, exploitation au quotidien |

### Amélioration continue

| Agent | Rôle | À utiliser pour |
|---|---|---|
| `auditeur` | Auditeur du Bureau | Rétrospective : révision du travail des agents et propositions d'amélioration du Bureau (rôles, consignes, parcours) |

## Modèles et niveaux de raisonnement

Réglés dans l'en-tête de chaque agent (`model`, `effort`).

| Rôles | Modèle | Niveau |
|---|---|---|
| Orchestrateur, architectes, reviewer, auditeur | `inherit` (celui de la session) | `high` |
| Sponsor, spécialistes (DevOps, Git, réseau, Apple, infrastructure) | `sonnet` | `medium` |
| PO, chef de projet, analystes, développeurs, testeur, rédacteur | `sonnet` | `medium` |

## Personnalisation

Chaque agent est un fichier dans `agents/`. Les règles partagées essentielles (langue, contextes, format de remise) sont répétées à la fin de chaque fichier. Les parcours types sont dans `skills/bureau/SKILL.md`.

Les consignes détaillées sont dans `skills/bureau/references/`, et ne sont lues qu'au besoin :

| Fichier | Contenu | Lu par |
|---|---|---|
| `boucles-et-controles.md` | Étapes 4 à 6 du déroulement en version complète (exécution, points de contrôle, boucles de correction) | la session principale, avant une correction, une question ou une contradiction |
| `consultation.md` | Procédure complète de consultation entre rôles | un agent, avant sa première consultation |
| `archimate.md` | Standard ArchiMate 3.2 commun aux neuf architectes | un architecte, avant de produire ou de réviser une vue |
| `equipe.md` | Présentation de l'équipe | la session principale, quand on demande qui compose le Bureau |

## Économie de tokens

Le Bureau est conçu pour ne charger que ce qui sert :

- les descriptions d'agents tiennent en une phrase, sans exemples : elles sont chargées dans toutes les sessions;
- les consignes longues sont dans `references/` et ne sont lues qu'au moment où elles servent;
- un parcours type de trois rôles ou moins est planifié directement par la session principale, sans orchestrateur;
- les remises circulent par leur chemin de fichier (`docs/bureau/<initiative>/remises/`), pas recopiées dans les mandats;
- une contre-revue porte sur le diff et la liste des constats, pas sur tout le livrable;
- l'auditeur part des remises et n'interroge les transcriptions que de façon ciblée;
- le `reviewer` est désactivé par défaut : il n'entre dans un plan que si tu le demandes (« fais réviser ça par le reviewer », « avec revue »).

### Auto-compactage

Chaque agent fixe son seuil d'auto-compactage dans son en-tête (`autoCompactWindow`, Claude Code 2.1.296 ou plus récent) :

- les 33 rôles spécialistes : **300 000 tokens**;
- l'orchestrateur : **500 000 tokens**.

Claude Code applique le plus bas entre ce seuil, la fenêtre du modèle et le seuil de la session : le champ ne fait que *baisser* le seuil. Deux conséquences :

- les 500 000 tokens de l'orchestrateur ne valent que si la session est elle-même réglée au moins à 500 000 (le réglage automatique des modèles à 1M tourne autour de 400 000);
- lancé comme agent principal (`claude --agent bureau-it:orchestrateur`), l'orchestrateur ignore son en-tête : c'est le réglage de la session qui compte.

Pour que l'orchestrateur compacte à 500 000 tokens, règle la session en conséquence, pour un lancement :

```bash
claude --agent bureau-it:orchestrateur --autocompact 500k
```

ou de façon durable, dans `~/.claude/settings.json` : `"autoCompactWindow": 500000`. Les spécialistes restent à 300 000 dans tous les cas.

Vérifie aussi que l'ancien plugin `bureau-dev` n'est plus installé (voir la note de migration du README du dépôt) : sinon, les 34 descriptions sont chargées en double dans chaque session.
