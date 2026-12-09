# Diagrammes de composants et de déploiement : conformité au cours

Ce document explique comment les diagrammes de composants et de déploiement
suivent le cours (dossier `Cours Ref/`) et le rapport du projet
(`docs/reference/Rapport_UML.pdf`), et pourquoi ils sont organisés ainsi.

| Diagramme | Source | Image |
|---|---|---|
| Composants, vue boîte noire | `diagrams/source/component_diagram.puml` | `diagrams/generated/component/DiagrammeComposants.png` |
| Composants, vue interne | `diagrams/source/component_diagram.puml` | `diagrams/generated/component/DiagrammeComposantsInterne.png` |
| Déploiement | `diagrams/source/deployment_diagram.puml` | `diagrams/generated/deployment/DiagrammeDeploiement.png` |

---

## 1. Diagramme de composants

### 1.1 Correspondance avec le cours

| Règle du cours | Diapositive | Application dans le projet |
|---|---|---|
| Deux représentations : « boîte noire » (vue externe) et « boîte blanche » (vue interne) | Composant : Représentation | Deux images : `DiagrammeComposants` (boîte noire) et `DiagrammeComposantsInterne` (vue interne). |
| Boîte noire : interface fournie = trait + petit cercle | Composant Boîte noire | `SystèmeComplexeSportif` fournit `IServicesComplexe`. Chaque composant interne fournit son interface (`IUtilisateur`, `IReservation`, `IPaiement`…). |
| Boîte noire : interface requise = trait + demi-cercle | Composant Boîte noire | Le système requiert `IEnvoiMessage`, `IPaiementEnLigne`, `SQL / JDBC`. Les applications web et mobile requièrent `IServicesComplexe`. |
| Connecteur d'assemblage : un composant qui requiert une interface est relié au composant qui la fournit | Composant Boîte noire | Chaque interface a son fournisseur (cercle) et ses demandeurs (demi-cercles), par ex. `Activites` requiert `IReservation` fournie par `InstallationsReservations`. |
| Composant complexe : constitué de sous-composants | Composant complexe | `SystèmeComplexeSportif` contient l'API REST, six composants métier et la persistance. |
| Port = petit carré sur le composant ; lien « delegate » vers le sous-composant | Composant Boîte blanche / Composant complexe | Ports `pServices`, `pMessages`, `pPaiementEnLigne`, `pDonnees`, chacun relié par «delegate» au sous-composant concerné. |
| Lien avec le diagramme de séquence : interactions entre composants | Relation avec les autres diagrammes | `AuthController`, `TournoiController`, `PaiementController`, la base de données et le Service SMS / Email des séquences apparaissent dans les composants. |
| Lien avec le diagramme de classes : les interfaces des composants | Relation avec les autres diagrammes | Un composant interne par paquetage du diagramme de classes (voir 1.2). |

### 1.2 Correspondance avec le rapport

Les six composants métier reprennent les paquetages du diagramme de classes
(Table 8 du rapport), avec leurs contrôleurs indiqués entre parenthèses.

| Composant | Paquetage du diagramme de classes | Contrôleurs | Origine |
|---|---|---|---|
| Utilisateurs | Utilisateurs (+ `CodeVerification`) | AuthController, UtilisateurController | AuthController : séquence 2FA |
| InstallationsReservations | Installations et réservations | InstallationController, ReservationController | Cas « gérer les installations », « gérer ses réservations » |
| Activites | Activités | CoursController, TournoiController | TournoiController : séquence « créer un tournoi » |
| AbonnementsTarifs | Abonnements et tarifs | AbonnementController, TarifController | Cas « gérer son abonnement », « gérer les tarifs » |
| PaiementsCommunication | Paiements et communication | PaiementController, NotificationService | PaiementController : séquence « paiements sur place » |
| Statistiques | (aucune classe dédiée) | StatistiqueController | Cas « consulter les statistiques » (Admin) |

Les dépendances entre composants viennent des cas d'utilisation et des séquences :

| Dépendance | Justification dans le rapport |
|---|---|
| Activites → IReservation | « Créer un tournoi » inclut « Réserver les terrains » ; « Créer un cours » inclut « Vérifier la disponibilité du terrain ». |
| Activites → IPaiement | « Payer en ligne » étend l'inscription à un tournoi (frais d'inscription). |
| InstallationsReservations → IPaiement | Un `Paiement` règle une `Reservation`. |
| AbonnementsTarifs → IPaiement | « Souscrire / renouveler » dépendent de « Payer l'abonnement ». |
| Utilisateurs → INotification | Séquence 2FA : envoi du code par le Service SMS / Email. |
| InstallationsReservations → INotification | Confirmations et rappels envoyés au client. |
| Tous les composants métier → IPersistance | Architecture Interface / Contrôleur / Base de données (section 11 du rapport). |

### 1.3 Pourquoi cette organisation

- **Deux vues au lieu d'une.** La première version mettait tout sur un seul
  diagramme : il était illisible. Le cours prévoit justement une vue boîte noire et
  une vue interne. La boîte noire montre le système et son environnement, la vue
  interne montre son contenu.
- **Un composant par paquetage, pas par contrôleur.** Avec un composant par
  contrôleur (11 composants), il y avait plus de 40 liens. En regroupant par
  paquetage du diagramme de classes, on passe à 6 composants métier, chaque lien
  reste dessiné et le diagramme reste cohérent avec le diagramme de classes.
- **Organisation en couches** (de haut en bas) :
  1. API REST, point d'entrée relié au port `pServices` ;
  2. composants appelés seulement par l'API (Statistiques, Utilisateurs, Activites, AbonnementsTarifs) ;
  3. composants partagés, utilisés par d'autres composants (InstallationsReservations, PaiementsCommunication) ;
  4. Persistance, utilisée par tous.

  Les dépendances vont toujours vers le bas, ce qui limite les croisements. Les
  liens invisibles (`-[hidden]-`) dans la source servent seulement à aligner une
  couche sur une ligne ; ils n'ont pas de sens UML.
- **Ports de sortie.** Seul `PaiementsCommunication` parle au Service SMS / Email
  et à la passerelle de paiement, et seule la `Persistance` parle à la base. Chaque
  sortie passe donc par un port et un seul lien «delegate».

---

## 2. Diagramme de déploiement

### 2.1 Correspondance avec le cours

| Règle du cours | Diapositive | Application dans le projet |
|---|---|---|
| Vision statique de l'architecture physique : nœuds, imbrication, connexions, répartition des artefacts | Définition d'un diagramme de déploiement | 4 nœuds matériels, 2 systèmes externes, les artefacts placés sur chaque nœud. |
| Un nœud peut inclure d'autres nœuds | Définition d'un nœud | Chaque «device» contient un «executionEnvironment» (Navigateur web, Android, Apache Tomcat, MySQL Server), comme « Tomcat » dans le serveur web de l'exemple 1. |
| Connexions stéréotypées par le protocole (TCP/IP, …) | Définition d'un nœud | «HTTPS», «TCP/IP», «HTTPS / SMTP». |
| Artefact = élément concret (fichier, exécutable, librairie) | Définition d'un artifact | `index.html`, `complexe-sportif.apk`, `complexe-sportif.war`, `complexe_sportif.sql`. |
| Déploiement nœud / artefact : représentation inclusive | Définition d'un artifact | Chaque artefact est dessiné à l'intérieur de son environnement d'exécution. |
| Un artefact manifeste un composant («manifest») | Définition d'un artifact ; exemple 1 (`book_club_app.war` manifeste `OnlineOrders`) | `complexe-sportif.war` → `SystèmeComplexeSportif`, `complexe-sportif.apk` → `Application Mobile`, `index.html` → `Application Web`, `complexe_sportif.sql` → `Base de données`. |
| Serveur d'application «device» relié au serveur de base de données «device» par TCP/IP | Exemple 1 | `Serveur d'application` — «TCP/IP» — `Serveur de base de données`. |
| Le diagramme ne montre pas les interactions entre nœuds | Définition d'un diagramme de déploiement | Aucun message ni séquence ; seulement les connexions. |

### 2.2 Correspondance avec le rapport

| Élément | Source dans le rapport |
|---|---|
| Ordinateur (navigateur) et Smartphone | « application (web et mobile) » (section 2.1) ; « sur ordinateur et sur téléphone » (étude des besoins). |
| Serveur d'application + serveur de base de données | Architecture Interface / Contrôleur / Base de données (section 11). |
| Service SMS / Email | Système externe de l'authentification 2FA et des notifications. |
| Passerelle de paiement | Système externe du cas « Payer en ligne ». |

### 2.3 Pourquoi cette organisation

- **Lien avec les composants.** Les composants manifestés sont ceux du
  diagramme de composants (boîte noire), pour que les deux diagrammes se
  répondent.
- **Choix technologiques.** Le rapport ne fixe pas de technologie. Nous avons
  retenu Java / Apache Tomcat (`.war`, comme l'exemple 1 du cours), MySQL et
  Android. Ce sont des hypothèses, à modifier si l'équipe choisit une autre pile.

---

## 3. Éléments ajoutés par hypothèse

Ces éléments ne figurent pas tels quels dans le rapport ; ils sont déduits des
cas d'utilisation et peuvent être renommés :

- contrôleurs `UtilisateurController`, `InstallationController`, `ReservationController`,
  `CoursController`, `AbonnementController`, `TarifController`, `StatistiqueController`,
  `NotificationService` ;
- interfaces `IUtilisateur`, `IReservation`, `IActivite`, `IAbonnement`, `IPaiement`,
  `INotification`, `IStatistique`, `IPersistance`, `IServicesComplexe` ;
- pile technique Java / Tomcat / MySQL / Android et noms des artefacts.

## 4. Régénérer les images

```powershell
java -jar plantuml.jar -charset UTF-8 -tpng -o ../generated/component diagrams/source/component_diagram.puml
java -jar plantuml.jar -charset UTF-8 -tpng -o ../generated/deployment diagrams/source/deployment_diagram.puml
```
