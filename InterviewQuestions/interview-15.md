# 🎓 Entretien Blanc - Étudiant 15
**Profil**: Fullstack Potentiel Senior

## 1. Échauffement (Warm-Up)
- **Q1 [REF-ARCH-015] (Arch)**: Différence entre SSR (Server Side Rendering) et SSG (Static Site Generation) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **SSR** (Dynamique) : Page générée au moment de la requête (`getServerSideProps`). Données toujours fraîches. Serveur Node requis.
  - **SSG** (Statique) : Page générée au moment du Build (`getStaticProps`). Fichiers HTML statiques servis par CDN. Très rapide, mais données potentiellement périmées (besoin de Revalidation ISR).
  </details>

- **Q2 [REF-GEN-011] (General)**: C'est quoi le Cloud (AWS/Azure) pour toi ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est la location de ressources informatiques (Serveurs, BDD, Stockage) à la demande via Internet.
  Modèle OpEx (On paye ce qu'on consomme) vs CapEx (On achète le serveur). Offre des services managés (PaaS) qui évitent de gérer l'OS.
  </details>

- **Q3 [REF-TOOLS-005] (Git)**: Gitflow vs Trunk Based Development ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Gitflow** : Complexe (Master, Develop, Feature, Release, Hotfix). Bien pour les releases versionnées lentes.
  - **Trunk Based** : Tout le monde commit sur `main` (ou branches très courte vie). Déploiement continu. Nécessite une bonne CI et des Feature Flags. Préféré par le DevOps moderne.
  </details>

- **Q4 [REF-GEN-012] (General)**: IP v4 vs IP v6 ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **IPv4** : Adresses 32-bit (ex: 192.168.1.1). Épuisement des adresses mondiales.
  - **IPv6** : Adresses 128-bit (ex: 2001:0db8...). Espace quasi infini. Plus sécurisé et efficace nativement, mais adoption lente.
  </details>

## 2. Cœur Technique (Core Technical)
- **Q5 [REF-JS-054] (NestJS)**: L'architecture Hexagonale ou Clean Architecture dans Nest : Comment organiser le code ? (Domain, Infrastructure, Application).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  On sépare en modules :
  - **Domain** : Entités pures, Règles métier. Aucune dépendance Framework (ni Nest, ni TypeORM).
  - **Application** : Use Cases (Services) qui orchestrent le domaine.
  - **Infrastructure** : Implémentation concrète (Repositories TypeORM, API Controllers, Adapters).
  L'Infras dépend de l'App qui dépend du Domaine.
  </details>

- **Q6 [REF-REACT-027] (React)**: React Server Components (RSC) : Quel est le changement de paradigme ? (Pas de JS client).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Les RSC s'exécutent **uniquement** sur le serveur.
  Contrairement au SSR (qui envoie du HTML + hydration JS), les RSC n'envoient **aucun JS** au client pour leur logique.
  Réduit drastiquement la taille du bundle. Ils peuvent accéder directement à la DB.
  </details>

- **Q7 [REF-OPS-007] (DevOps)**: C'est quoi Docker Compose et quand l'utiliser ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Outil pour définir et lancer des applications multi-conteneurs.
  Idéal en **Développement** pour lancer tout l'environnement (App + Postgres + Redis) en une commande.
  Rarement utilisé en Prod (on préfère Kubernetes ou ECS), sauf pour des petits serveurs simples.
  </details>

- **Q8 [REF-DATA-006] (Data)**: ACID vs BASE (NoSQL) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **ACID** (SQL) : Focus sur la Consistance et la Sécurité. Transactions rigides.
  - **BASE** (NoSQL) : Basically Available, Soft state, Eventual consistency. Focus sur la Disponibilité et la Performance. On accepte que les données soient temporairement incohérentes entre les noeuds.
  </details>

- **Q9 [REF-SEC-022] (Sec)**: OWASP Top 10 : Cite 3 failles majeures.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  1. **Broken Access Control** (Accès non autorisé).
  2. **Injection** (SQL, XSS est maintenant classé ailleurs mais reste clé).
  3. **Cryptographic Failures** (Données non chiffrées, clés exposées).
  (Aussi : Insecure Design, Security Misconfiguration).
  </details>

- **Q10 [REF-TEST-011] (Test)**: TDD : Est-ce réaliste en agence web ? Arguments techniques.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Sujet débat.
  En agence (délais courts, specs changeantes), le TDD pur est souvent jugé trop lent initialement.
  Cependant, il réduit le temps de debug et de maintenance.
  Compromis : Tester les règles métier complexes en TDD, et être pragmatique sur le reste (CRUD simple).
  </details>

- **Q11 [REF-OPS-008] (CI/CD)**: Différence entre Continuous Delivery et Continuous Deployment ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Delivery** : Le code est construit, testé et *prêt* à être déployé (bouton manuel ou approbation humaine).
  - **Deployment** : Automatisation totale. Si les tests passent, ça part en Prod sans intervention humaine.
  </details>

- **Q12 [REF-ARCH-016] (Arch)**: Monolithe Distribué : Pourquoi est-ce le pire des deux mondes ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est quand on a coupé un monolithe en microservices, mais qu'ils sont **trop couplés**.
  Si Service A ne peut pas marcher sans Service B, et qu'ils partagent la même DB...
  On a la complexité des microservices (Latence, Réseau, Devops) SANS les avantages (Déploiement indépendant, Résilience).
  </details>

## 3. Questions Avancées / Expert 🌶️
- **Q13 [REF-JS-055] (JS)**: WeakMap vs Map : Différence dans la gestion mémoire (Garbage Collection).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  `Map` retient ses clés fortement. Si vous utilisez un objet DOM comme clé, cet objet ne sera jamais supprimé de la mémoire tant qu'il est dans la Map.
  `WeakMap` retient ses clés (objets obligatoirement) faiblement. Si l'objet n'est plus utilisé ailleurs, le Garbage Collector le supprime aussi de la WeakMap.
  </details>

- **Q14 [REF-NODE-024] (Node)**: Comment Node.js, qui est single-thread, peut-il utiliser des threads via Libuv (Thread Pool) pour certaines tâches ? (FS, Crypto, DNS).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Le JS User-land est Single Thread (V8).
  Mais les bindings C++ de Node utilisent Libuv. Libuv maintient un pool de threads (4 par défaut).
  Quand on appelle `fs.readFile` ou `crypto.pbkdf2`, la tâche lourde est envoyée à un thread du pool. Pendant ce temps, le thread JS continue. Quand le thread pool a fini, il notifie l'Event Loop.
  </details>

- **Q15 [REF-ARCH-017] (Arch)**: Event Sourcing : C'est quoi le concept ? Rejouer les événements pour reconstruire l'état.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  (Voir Q17 Student 06 - redondance).
  On persiste la *séquence de changements* (Events) plutôt que l'état final.
  État Actuel = Somme(Events).
  Avantage : Audit parfait, Time Travel, Debug.
  </details>

- **Q16 [REF-DB-025] (DB)**: Index Composite : L'ordre des colonnes compte-t-il ? (Oui, Leftmost prefix rule).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  OUI. Un index sur `(A, B)` sert pour `WHERE A=1` et `WHERE A=1 AND B=2`.
  Il ne sert PAS pour `WHERE B=2`. (Comme un annuaire Nom/Prénom : on ne peut pas chercher par Prénom seul facilement).
  C'est la règle du "Leftmost Prefix".
  </details>

- **Q17 [REF-SEC-023] (Sec)**: JWT : Refresh Token Rotation pour sécuriser un token long ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  On a un Access Token (courte vie, 15min) et un Refresh Token (longue vie, 7j).
  La "Rotation" signifie qu'à chaque fois qu'on utilise le Refresh Token pour avoir un nouvel Access Token, on reçoit aussi un **nouveau** Refresh Token, et l'ancien est invalidé.
  Si un refresh token est volé, il ne servira qu'une fois, et on pourra détecter le vol (tentative de réutilisation d'un vieux token = alerte + déconnexion totale).
  </details>

- **Q18 [REF-ARCH-018] (Arch)**: Domain Driven Design (DDD) : C'est quoi un "Aggregate" et une "Bounded Context" ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Bounded Context** : Frontière linguistique et conceptuelle. "User" dans le contexte "Vente" n'est pas le même que "User" dans le contexte "Support".
  - **Aggregate** : Groupe d'objets traités comme une unité de transaction. (ex: Commande + LignesCommande). On charge/sauvegarde l'Aggregat entier. La "Racine" (Aggregate Root) est le seul point d'accès.
  </details>
