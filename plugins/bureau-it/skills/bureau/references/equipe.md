# L'équipe du Bureau

À présenter quand la personne demande qui compose le Bureau. Les agents se lancent sous leur nom complet `bureau-it:<nom>`.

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
