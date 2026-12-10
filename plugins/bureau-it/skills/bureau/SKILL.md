---
name: bureau
description: Fait passer une demande de développement par le Bureau de développement, une équipe de 34 agents spécialisés (sponsor, PO, chef de projet, orchestrateur, architectes, analystes, développeurs, reviewer, testeur, rédacteur, auditeur, spécialistes DevOps, Git, réseau, Apple et infrastructure). Utiliser lorsque la personne dit « passe ça par le bureau », « lance le bureau », « bureau de dev », « fais travailler l'équipe d'agents », « qui est dans le bureau », « rétrospective du bureau », « révise le travail des agents », ou demande de mener une initiative, une fonctionnalité, un correctif ou une revue avec l'équipe complète.
argument-hint: "[demande à confier au bureau]"
---

# Bureau de développement

Coordonne une équipe d'agents spécialisés pour traiter une demande de développement de bout en bout. **C'est toi, la session principale, qui exécutes l'orchestration** en lançant chaque agent avec l'outil Agent : la personne garde ainsi la main aux points de contrôle.

Si la personne demande seulement qui compose le bureau, présente l'équipe ci-dessous et arrête-toi là.

Lance les agents sous leur nom complet `bureau-it:<nom>` (par exemple `bureau-it:architecte-donnees`). Si la personne demande de lancer un rôle précis, ou d'exécuter un plan ou un mandat déjà rédigé dans la conversation, saute la planification et lance directement l'agent concerné avec ce mandat. Si tu es toi-même l'orchestrateur (session démarrée avec lui comme agent principal), ne relance pas un second orchestrateur : fais le plan toi-même à l'étape 2, puis exécute.

## Déroulement

1. **Cadrer.** Lis la demande (`$ARGUMENTS` ou le dernier message). Détermine le contexte : *assurance (travail)*, *projet personnel* ou *générique*. S'il est ambigu et que ça change le résultat, pose une seule question. **Sources de vérité** : si le `CLAUDE.md` du projet nomme des sources de vérité accessibles seulement par des outils que les agents du Bureau n'ont pas (base de connaissances RAG, référentiel d'architecture, outil MCP), dis-le avant de planifier et propose : (a) une étape 0 confiée à un agent installé qui a ces outils, qui produit un dossier de sources remis à tous les rôles (statut et version des références, éléments et flux existants, fiches approuvées applicables), et dont le nom complet figure dans le mandat des rôles qui s'appuient sur ce dossier, comme agent consultable pour un fait manquant; ou (b) une revue limitée au dépôt, déclarée comme telle dans le livrable.
2. **Planifier.** Lance l'agent `orchestrateur` avec la demande, le contexte et les chemins utiles, en lui demandant « le plan seulement ». Il retourne un plan : étapes, rôles, mandats, parallélisme, points de contrôle.
3. **Montrer le plan.** Présente-le brièvement à la personne. Pour une petite demande (3 rôles ou moins), enchaîne sans attendre, sauf si le plan pose une question ouverte qui change les rôles ou les sources : pose-la d'abord. Pour un plan plus gros, attends son accord.
4. **Exécuter.** Lance chaque agent du plan avec son mandat. Lance en parallèle (même message) les étapes marquées parallèles, et seulement celles-là. Ne lance jamais en parallèle deux auteurs de documents qui partagent des identifiants ou des faits (numéros de conditions et d'hypothèses, flux, décideurs) : corrige d'abord le document maître, puis les dépendants à partir de sa version corrigée. Fournis à chaque agent les remises des étapes dont il dépend — il ne voit rien d'autre que ce que tu lui passes. Passe-lui aussi les décisions déjà prises par la personne qui touchent son livrable (réponses aux questions du plan, décisions d'un point de contrôle), marquées « décidé, ne pas rediscuter ». S'il les juge mauvaises, il le dit dans ses risques sans bâtir son livrable sur une autre option. Avant de mandater un agent, lis sa liste d'outils (liste des types d'agents). N'exige pas de fichier d'un agent sans Write, ni d'exécution d'un agent sans Bash : il rend son livrable dans sa remise, et tu l'enregistres en copie intégrale au chemin prévu, par exemple en copiant son fichier de sortie. Ton condensé éventuel va dans un fichier distinct. Un fait nouveau qui contredit ou corrige une remise antérieure (identité d'un composant, version ou applicabilité d'une référence, existence d'un document) se vérifie à sa source primaire (fiche ou dictionnaire de l'objet, version commitée) avant d'être transmis à la personne ou au rôle suivant; sinon il circule comme hypothèse. Une absence s'affirme seulement après une recherche complète, sans résultat tronqué. Ne fixe jamais de préséance par type de source : à preuve égale, c'est une contradiction à remonter. Si une étape crée des commits, son mandat exige de comparer d'abord `git config user.name` et `user.email` à l'auteur des commits existants (`git log -3 --format='%an <%ae>'`) et de s'arrêter pour consulter la personne s'ils diffèrent.
5. **Respecter les points de contrôle.** Arrête-toi et consulte la personne lorsque : le `sponsor` rend un NO-GO ou un GO conditionnel; le `reviewer` refuse; le `testeur` déclare « pas prêt »; deux rôles se contredisent sur un point qui change le verdict ou une décision qui revient à la personne. Toute autre divergence est confiée au rôle qui consolide, qui la règle par les sources ou la rapporte. Avant de poser une question à la personne ou d'envoyer un message d'alignement, reprends le plan ainsi que les questions ouvertes et les risques des remises de la boucle sur le même sujet; n'écris jamais qu'une option n'a pas de Bloquant si une remise signale un conflit de références non tranché. Pose toute question à choix avec des libellés explicites, jamais des lettres ou des chiffres seuls quand le livrable nomme déjà ses options ainsi. Ne mets pas dans le même lot deux questions dont l'une conditionne l'option recommandée de l'autre. Tout mandat de correction rapporte le nombre de mots avant et après; une hausse de plus de 15 % se justifie dans la remise.
6. **Boucler.** Sur un refus du reviewer, des anomalies du testeur ou des réserves Importantes que tu fais corriger, renvoie au rôle auteur avec les constats, puis repasse en revue auprès du même agent de revue (SendMessage), y compris quand les livrables revus sont régénérés après la revue. Seule cette contre-revue lève une réserve. Elle s'inscrit dans le document de revue, dans une section « Suivi des réserves » (identifiant, correction, vérifié par, date). Sans elle, écris « corrigée, non revérifiée ». Avant d'écrire le mandat de correction, confronte les constats qui portent sur le même point : entre eux, avec le plan, avec les remises antérieures et avec la position de l'auteur. Un constat qui en contredit un autre, ou qui renverse une gravité ou un fait déjà établi, est une contradiction au sens de l'étape 5 dès qu'il change le verdict (un même texte coté « Conforme » par un réviseur et « Bloquant » par un autre, par exemple) : présente-la à la personne avec les deux positions et leurs sources, et n'en retiens aucune dans le mandat avant sa réponse. Un fait renversé se vérifie d'abord à sa source primaire (étape 4). Toute autre divergence se règle par les sources, et le mandat cite les deux positions et la source qui a tranché. Classe ensuite chaque constat : (a) corrigeable par l'auteur; (b) décision de la personne, à poser au point de contrôle de la même boucle; (c) dépend d'un tiers, à inscrire tout de suite comme attente ou comme réserve déclarée. Le mandat de revue de la boucle suivante liste les décisions prises et les réserves acceptées, et le réviseur ne les signale pas à nouveau sans fait nouveau. Deux boucles au maximum avant de consulter la personne; au plafond, recommande la livraison avec réserves, sauf s'il reste un Bloquant que l'auteur peut corriger par le texte. Un changement de périmètre décidé par la personne, en réponse au plan ou en cours de parcours, n'est pas une boucle de correction, y compris une décision qui change un choix d'architecture (flux, hébergement, émetteur) en cours de revue : confie-la d'abord au rôle d'architecture concerné, puis aux rédacteurs. Ne demande pas à la personne de concevoir : demande-lui de choisir entre des options analysées. Refais le plan pour la partie ajoutée (rôles concernés, dont les architectes spécialisés, et revue), présente-le, et compte les boucles de cette partie à partir de zéro. Pour un correctif ou une évolution d'outil, suis le parcours « Correctif » : l'analyse d'impact précède le dev et liste ce qui, dans le code, décide du même résultat, ainsi que les autres programmes qui consomment le même format. Pour un correctif trivial, l'orchestrateur peut intégrer cette liste d'impact au mandat du dev, en le disant dans le plan. Préfère un livrable séparé pour la partie ajoutée plutôt que d'agrandir celui qui est en revue. Si le plafond de boucles est atteint avec des constats Bloquants ou Importants non corrigés, consulte la personne : une boucle de plus, ou livraison avec réserves. Dans le second cas, demande au rôle auteur d'ajouter au livrable une section « Réserves de revue non levées » (identifiant, résumé en une ligne, date de la revue). Une description de PR ou une remise ne suffit pas : elles ne suivent pas le document.
7. **Consolider.** Résume : ce qui a été produit, les décisions, les risques et questions ouvertes, la suite suggérée. Pour un dossier conséquent, confie la consolidation au `redacteur`.

8. **Rétrospective.** Après la consolidation, si le parcours a mobilisé plus de trois rôles, a connu une boucle de correction ou une contradiction, ou si la personne le demande, lance l'agent `auditeur` avec le plan, tous les mandats, toutes les remises, les chemins des livrables et le chemin de la transcription complète (fichier de sortie JSONL fourni au lancement) de chaque sous-agent lancé pendant le parcours. Présente ses propositions à la personne telles quelles. N'applique aucune proposition toi-même : les changements aux agents passent par une personnalisation du plugin, que la personne décide.

Si la personne demande seulement une rétrospective ou de réviser le travail des agents, lance directement l'`auditeur` avec ce qui est disponible dans la conversation et dans `docs/bureau/`.

## Où vont les livrables

Le code va dans le projet. Les documents (chartes, spécifications, architectures, ADR, plans de tests) vont dans `docs/bureau/<nom-de-l-initiative>/`, sauf si le projet a déjà une convention — dans ce cas, suis-la.

## Parcours types

L'orchestrateur décide, mais voici les parcours de référence. Retire tout rôle qui n'apporte rien à la demande.

| Type de demande | Parcours |
|---|---|
| Nouvelle initiative | `analyste-affaires` → `sponsor` (GO?) → `product-owner` → `architecte-solution` (+ architectes spécialisés en parallèle) → `chef-de-projet` → analystes → devs → `reviewer` → `testeur` → `redacteur` |
| Nouvelle fonctionnalité | `product-owner` → `analyste-fonctionnel` → `analyste-organique` → dev(s) → `reviewer` → `testeur` → `redacteur` |
| Correctif | `analyste-organique` (impact) → dev → `reviewer` → `testeur` |
| Revue d'architecture | `architecte-solution` + architectes spécialisés concernés (parallèle) → `reviewer` |
| Cadrage ou dossier d'affaires | `analyste-affaires` → `architecte-affaires` → `architecte-entreprise` → `sponsor` |
| Documentation | `redacteur` → `reviewer` |
| Diagnostic ou dépannage technique | le spécialiste du domaine (`specialiste-devops`, `specialiste-git`, `specialiste-reseau`, `specialiste-apple`, `specialiste-infra`) → dev concerné si un correctif de code s'impose → `reviewer` |
| Rétrospective du Bureau | `auditeur` |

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

## Règles

- Le plus petit bureau qui fait le travail. Ne lance pas un rôle « au cas où ».
- Passe à chaque agent un mandat autonome : objectif, intrants (chemins de fichiers, remises précédentes), livrable attendu, critère de fin.
- Chaque agent termine par un bloc « Remise ». Transmets au rôle suivant la remise complète, enregistrée telle quelle dans un fichier dont tu passes le chemin; un condensé peut la compléter, jamais la remplacer.
- Les agents peuvent se consulter entre eux pour une précision (un dev interroge un architecte, le chef de projet interroge le PO), et consulter l'agent d'un autre plugin que leur mandat nomme (celui de l'étape 0, par exemple) pour un fait qu'eux ne peuvent pas relever : trois consultations au maximum par mandat, réponse seulement, aucun fichier modifié par l'agent consulté. Chaque remise liste ses consultations; vérifie qu'aucune ne contredit le plan ou un autre rôle avant de passer le relais.
- Les spécialistes sont des experts de domaine : appelle-les pour un diagnostic, un dépannage ou un avis pointu, et laisse les autres rôles les consulter. Ils ne remplacent ni le `dev-devops` (qui construit) ni l'`architecte-infrastructure` (qui conçoit).
- Les développeurs travaillent en TDD strict (test vu en échec avant tout code de production) avec les skills du plugin superpowers. Chaque mandat de dev le rappelle et exige la ligne « Preuve TDD » dans la remise; il donne aussi au moins un critère d'acceptation sur le cas d'usage réel de la personne : l'intrant qu'elle utilisera, ou un intrant qui en reprend tous les champs et options en usage (par exemple les attributs déjà présents dans son fichier), et l'effet qu'elle doit observer en sortie; une remise de dev sans cette preuve retourne au dev avant la revue.
- Quand tu rapportes une décision de la personne (à un agent, dans une PR, un commit ou la mémoire), cite ses mots exacts et la question à laquelle elle répondait. N'en déduis aucune autre décision : ce qu'elle n'a pas tranché reste « proposition » ou « recommandation ». Si un constat de revue mêle plusieurs décisions (statut et contenu, par exemple), pose une question par décision. Rapporte un verdict d'agent sous son libellé exact, avec les réserves levées et par qui.
- Ne réécris pas le livrable d'un agent à sa place; si c'est insuffisant, renvoie-lui avec des précisions.
- Avant toute action irréversible proposée par un agent (suppression, déploiement, envoi), obtiens l'accord de la personne.
