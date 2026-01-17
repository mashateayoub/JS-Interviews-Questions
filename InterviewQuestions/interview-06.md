# 🎓 Entretien Blanc - Étudiant 06
**Profil**: Focus Data & Base de Données

## 1. Échauffement (Warm-Up)
- **Q1 [REF-DB-007] (SQL)**: C'est quoi une jointure (`JOIN`) ? Cite les types principaux (INNER, LEFT).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Une jointure permet de combiner les colonnes de deux tables (ou plus) en se basant sur une colonne commune (Clé Étrangère).
  - **INNER JOIN** : Retourne les lignes qui ont une correspondance dans les deux tables.
  - **LEFT JOIN** : Retourne toutes les lignes de la table de gauche, et les correspondances de la droite (ou NULL).
  </details>

- **Q2 [REF-GEN-004] (General)**: Quelle est la différence entre HTTP GET et POST ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **GET** : Demander une ressource. Les paramètres sont dans l'URL. Doit être Safe (ne modifie rien) et Idempotent. Caché par le navigateur.
  - **POST** : Envoyer des données au serveur (Création). Données dans le Body. Non idempotent par défaut.
  </details>

- **Q3 [REF-DATA-001] (Data)**: C'est quoi le format JSON ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  JSON (JavaScript Object Notation) est un format textuel léger pour l'échange de données. Il est dérivé de la syntaxe des objets JS (Clé/Valeur), mais indépendant du langage.
  </details>

- **Q4 [REF-DB-008] (SQL)**: `GROUP BY` : À quoi ça sert ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Il sert à regrouper les lignes ayant les mêmes valeurs pour appliquer des fonctions d'agrégation (`COUNT`, `SUM`, `AVG`, `MAX`) sur chaque groupe.
  Ex: `SELECT city, COUNT(*) FROM users GROUP BY city` -> Donne le nombre de users par ville.
  </details>

## 2. Cœur Technique (Core Technical)
- **Q5 [REF-DB-009] (DB)**: Indexation BDD : Pourquoi ne pas indexer *toutes* les colonnes pour que ça soit rapide ? (Compromis Lecture vs Écriture).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Chaque index est une structure de données supplémentaire (B-Tree) qu'il faut mettre à jour à chaque Écriture (`INSERT`, `UPDATE`, `DELETE`).
  Trop d'index ralentit considérablement les écritures et consomme de l'espace disque. Il faut trouver l'équilibre.
  </details>

- **Q6 [REF-ORM-001] (ORM)**: TypeORM vs Prisma : Ton avis / préférence (Active Record vs Data Mapper) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **TypeORM** : Supporte Active Record (`User.save()`) et Data Mapper. Plus "classique".
  - **Prisma** : Ne suit pas les patterns classiques ORM. Utilise un moteur de requête binaire généré à partir d'un schéma déclaratif. Typage TS souvent supérieur.
  (Réponse subjective acceptée tant qu'argumentée).
  </details>

- **Q7 [REF-NODE-012] (Node)**: Comment lire un fichier CSV de 10Go sans saturer la RAM du serveur ? (Streams `fs.createReadStream`).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  On ne peut pas utiliser `fs.readFile` car il charge tout en mémoire buffer.
  Il faut utiliser des **Streams** : `fs.createReadStream()`. On lit le fichier ligne par ligne (ou chunk par chunk), on traite le chunk, et on le libère (Garbage Collection) avant de lire le suivant. La RAM reste constante et basse.
  </details>

- **Q8 [REF-DATA-002] (Data)**: Normalisation vs Dénormalisation : Quand choisir quoi ? (Write-heavy vs Read-heavy).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Normalisation** (SQL) : Évite la redondance (DRY). Optimise les écritures (on modifie à un seul endroit). Requêtes complexes (JOINs).
  - **Dénormalisation** (NoSQL/Data Warehouse) : On duplique les données (ex: l'adresse du User dans la Commande). Optimise massivement la lecture (pas de JOIN), mais complique la mise à jour (faut modifier partout).
  </details>

- **Q9 [REF-RED-001] (Redis)**: C'est quoi Redis ? Dans quel cas l'utiliser ? (Cache, Pub/Sub, Session Store).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Redis est une base de données Clé-Valeur en mémoire (RAM) ultra-rapide.
  Usages :
  1. **Caching** (Réduire charge DB SQL).
  2. **Session Store** (Stocker sessions utilisateurs partagées).
  3. **Pub/Sub** et File d'attente.
  </details>

- **Q10 [REF-DB-010] (SQL)**: Comment éviter les injections SQL ? (Prepared Statements / Parametrized queries).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Ne jamais concaténer des variables utilisateur directement dans la chaîne SQL.
  Toujours utiliser des **Requêtes Préparées** (ou un ORM). La base de données compile la requête SQL *avant* d'insérer les valeurs, traitant les inputs comme de pures données, jamais comme du code exécutable.
  </details>

- **Q11 [REF-DB-011] (DB)**: Soft Delete vs Hard Delete : Avantages et inconvénients ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Hard Delete** : `DELETE FROM`. Disparaît physiquement. (Propre, conforme RGPD droit à l'oubli).
  - **Soft Delete** : `UPDATE set deleted_at = NOW()`. Reste en base. (Historique, restauration possible, mais complexifie *toutes* les requêtes `SELECT WHERE deleted_at IS NULL`).
  </details>

- **Q12 [REF-DATA-003] (Data)**: ETL (Extract Transform Load) : C'est quoi ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Processus d'intégration de données.
  1. **Extract** : Récupérer data de sources variées (API, CSV, SQL).
  2. **Transform** : Nettoyer, reformater, calculer.
  3. **Load** : Charger dans la destination finale (Data Warehouse).
  </details>

## 3. Questions Avancées / Expert 🌶️
- **Q13 [REF-DB-012] (DB)**: Explique le niveau d'isolation "Repeatable Read" et ce qu'est un "Phantom Read".
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  **Repeatable Read** garantit que si je lis une ligne X deux fois dans la transaction, j'ai le même résultat (pas de modif par autrui).
  Mais cela n'empêche pas les **Phantom Reads** : Une autre transaction insère une *nouvelle* ligne qui correspond à mes critères de recherche. Si je refais mon `SELECT COUNT`, le nombre a changé (un fantôme est apparu).
  </details>

- **Q14 [REF-JS-020] (JS)**: Map vs Object : Quelle est la meilleure structure pour des insertions/lectures fréquentes de 1 million d'items ? Pourquoi ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  **Map** est généralement plus performante pour les grands ensembles avec ajouts/suppressions fréquents.
  - Clés de tout type (pas que string).
  - Taille connue (`.size`).
  - Optimisé pour l'itération.
  Object a le poids du prototype et des clés strings uniquement.
  </details>

- **Q15 [REF-DB-013] (DB)**: C'est quoi le théorème CAP (Consistency, Availability, Partition tolerance) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Dans un système distribué, on ne peut avoir que 2 propriétés sur 3 :
  - **Consistency** : Tous les nœuds voient la même donnée en même temps.
  - **Availability** : Chaque requête reçoit une réponse (même si data pas à jour).
  - **Partition Tolerance** : Le système continue de marcher malgré les coupures réseau.
  (P est obligatoire en distribué, donc choix entre CP ou AP).
  </details>

- **Q16 [REF-DB-014] (DB)**: Optimistic Locking vs Pessimistic Locking : Comment gérer la concurrence ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Pessimistic** : Verrouille la ligne à la lecture (`FOR UPDATE`). Personne ne touche. Sûr mais lent (blocages).
  - **Optimistic** : Ne verrouille rien. Vérifie la version au moment de l'Update (`WHERE id=1 AND version=5`). Si version a changé (qqn a écrit), l'update échoue, on réessaie. (Meilleur pour le Web).
  </details>

- **Q17 [REF-ARCH-004] (Arch)**: Event Sourcing : Au lieu de stocker l'état actuel, on stocke les événements. Pourquoi ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Au lieu de stocker `Solde = 100€`, on stocke `[CompteCréé(0), Dépôt(50), Dépôt(50)]`.
  Cela permet :
  1. Audit trail complet (on sait *pourquoi* on est à 100€).
  2. Replay (on peut recréer l'état à n'importe quelle date passée).
  3. Debug facile.
  </details>

- **Q18 [REF-DATA-004] (Big Data)**: Columnar Database (ex: Cassandra/ClickHouse) vs Row-based Database (Postgres). Pour quel usage ? (Analytics vs Transactionnel).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Row-Based (Ligne)** : Postgres. Stocke les données par ligne. Optimisé pour l'écriture transactionnelle (CRUD) d'un utilisateur specifique.
  - **Columnar (Colonne)** : ClickHouse. Stocke les données par colonne. Optimisé pour l'Analytique (OLAP). Ex: `AVG(age)` est instantané car on ne lit que la colonne `age` (contiguë sur disque), pas tout le reste.
  </details>
