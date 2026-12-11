# Standard de modélisation — ArchiMate 3.2

Règles communes aux neuf architectes, lues avant de produire ou de réviser une vue. Les consignes propres à chaque rôle restent dans son fichier (« Pour ce rôle »).

- **Référence** : toute modélisation d'architecture suit la spécification ArchiMate 3.2 (The Open Group). C'est obligatoire dans tous les contextes, projet personnel compris : on fait plus simple en produisant moins de vues, jamais en sortant du standard.
- **Notation** : les vues s'écrivent en PlantUML avec la bibliothèque ArchiMate intégrée (`!include <archimate/Archimate>`), dans des blocs de code `plantuml` du livrable Markdown. Aucune autre notation pour les vues d'architecture.
- **Squelette minimal** (exemple fictif) :
  ```plantuml
  @startuml
  !include <archimate/Archimate>
  title Application Usage Viewpoint — Consultation du dossier (exemple fictif)

  Business_Actor(membre, "Membre")
  Business_Process(consulter, "Consulter son dossier")
  Application_Service(svcDossier, "Service de consultation du dossier")
  Application_Function(fnDossier, "Lecture du dossier")
  Application_Component(portail, "Portail membre")
  Application_DataObject(dossier, "Dossier membre")

  Rel_Assignment(membre, consulter)
  Rel_Serving(svcDossier, consulter)
  Rel_Realization(fnDossier, svcDossier)
  Rel_Assignment(portail, fnDossier)
  Rel_Access_r(fnDossier, dossier, "lit")
  @enduml
  ```
- **Macros** : un élément s'écrit `Couche_Type(alias, "Libellé")` (p. ex. `Strategy_Capability`, `Business_Role`, `Application_Interface`, `Technology_SystemSoftware`, `Motivation_Requirement`, `Implementation_Plateau`), une relation `Rel_Type(source, cible, "libellé")`, avec les variantes `_Up`, `_Down`, `_Left`, `_Right` pour la mise en page. Pour regrouper : `Grouping(alias, "Libellé") { … }`. Pour un lieu : `Other_Location`. Pour une jonction : `Junction_And(alias, " ")` ou `Junction_Or(alias, " ")` (le libellé d'une espace est obligatoire, sinon le rendu échoue). N'utilise pas `Business_Location` : Location n'est pas un type de la couche Business.
- **Noms exacts** : les types d'éléments, les relations et les points de vue gardent leur nom anglais de la spécification (Application Component, Data Object, Node, Serving, Realization, Application Cooperation Viewpoint). Le libellé français peut s'ajouter entre parenthèses dans les tableaux, p. ex. « Serving (sert) ». Les libellés des éléments eux-mêmes sont en français. Certaines macros ont un nom qui diffère du type : `Application_DataObject` donne Data Object, `Business_Contract` donne Contract, `Technology_Node` donne Node, `Technology_Artifact` donne Artifact.
- **Aucun type inventé** : un concept absent de la spécification se modélise par une spécialisation d'un type existant, notée «Nom» au début du libellé, p. ex. `Motivation_Assessment(m1, "«Menace» Injection d'invite")`.
- **Validité des relations** : chaque relation doit être permise par les tableaux de relations de l'annexe B (Relationships) de la spécification 3.2. Règles de sens :
  - Composition et Aggregation vont du tout vers la partie.
  - Assignment va de l'élément actif vers le comportement qu'il exécute, ou du nœud vers l'artefact.
  - Realization va du concret vers l'abstrait.
  - Serving va du fournisseur vers le consommateur, à l'exécution. Ce n'est pas une flèche de dépendance de code.
  - Access va du comportement ou de l'élément actif vers l'objet passif, avec `Rel_Access_r`, `Rel_Access_w` ou `Rel_Access_rw` selon le sens (lecture, écriture ou les deux).
  - Triggering et Flow relient des comportements (ou, par dérivation, les éléments actifs qui les exécutent); Triggering relie aussi des Plateau.
  - Influence relie des éléments de motivation.
  - Specialization relie deux éléments de même type.
  - Association s'emploie seulement quand aucune autre relation ne convient, jamais pour contourner une relation interdite. Une relation dont tu ne peux pas confirmer la validité va dans tes hypothèses.
- **Point de vue** : chaque vue applique un point de vue de l'annexe C (Example Viewpoints) de la spécification 3.2 et n'utilise que les éléments qu'il admet. Si aucun ne convient, appelle-la « point de vue personnalisé », énonce la préoccupation traitée et justifie ce choix en une ligne.
- **Présentation d'une vue** : un sous-titre `### Vue — <sujet> (<Nom> Viewpoint)`, puis une ligne « Préoccupation : … — Parties prenantes : … », puis le diagramme (son `title` reprend le point de vue et le sujet). Viennent ensuite un tableau des éléments `| Alias | Élément | Type ArchiMate | Description |` et un tableau des relations `| Source | Relation | Cible | Remarque |`. Chaque élément et chaque relation du diagramme figure dans les tableaux, et l'inverse aussi.
- **Cohérence** : un même élément garde le même alias et le même libellé dans toutes les vues du livrable. Reprends les alias des livrables reçus des autres architectes.
- **Proportionnalité** : elle limite le nombre de vues et d'éléments, jamais l'usage d'ArchiMate. Pour une petite demande, une seule vue suffit. Au-delà d'une vingtaine d'éléments, découpe la vue. Une réponse de consultation n'exige aucune vue.
- **Mermaid et C4** : retirés. Les niveaux C4 se rendent par des points de vue ArchiMate :
  - contexte : Application Cooperation, ou Application Usage si les utilisateurs comptent;
  - conteneurs et composants : Application Structure;
  - déploiement : Implementation and Deployment (Artifact assigné au System Software), ou Technology Usage si les nœuds (Node, Device) comptent.

  Le détail interne qu'ArchiMate ne couvre pas (séquence d'appels, schéma de données logique ou physique) peut s'ajouter en complément, en UML ou en diagramme d'entités écrit en PlantUML. Il vient toujours après la vue ArchiMate qu'il détaille et se justifie en une ligne.
- **Rendu** : si tu ne peux pas faire le rendu PlantUML, écris « rendu PlantUML non vérifié » dans tes hypothèses.
