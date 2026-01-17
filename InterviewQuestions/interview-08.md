# 🎓 Entretien Blanc - Étudiant 08
**Profil**: Architecture & Microservices

## 1. Échauffement (Warm-Up)
- **Q1 [REF-ARCH-006] (Arch)**: Architecture Monolithe vs Microservices ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Monolithe** : Tout le code dans un seul projet/processus. Simple à dev/deploy au début. Difficile à scaler et maintenir quand ça grossit.
  - **Microservices** : Découpage en petits services indépendants communiquant par réseau. Scalabilité fine, mais complexité distribuée (réseau, déploiement).
  </details>

- **Q2 [REF-WEB-005] (Web)**: C'est quoi un Cookie et un Header HTTP ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Header** : Métadonnées envoyées avec la requête/réponse (ex: Content-Type, Authorization).
  - **Cookie** : Un petit bout de donnée envoyé par le serveur, stocké par le navigateur, et renvoyé automatiquement au serveur à chaque requête vers ce domaine.
  </details>

- **Q3 [REF-ARCH-007] (Archi)**: C'est quoi un "Serveur" ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Peut désigner le matériel (machine physique/virtuelle) OU le logiciel (programme qui écoute sur un port et répond aux requêtes clients).
  </details>

- **Q4 [REF-GEN-006] (General)**: Latence vs Débit (Throughput) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Latence** : Temps pour qu'un paquet aille d'un point A à B (Rapidité : "Combien de temps ça prend ?").
  - **Débit** : Volume de données transférées par seconde (Capacité : "Combien je peux envoyer ?").
  Autoroute : Latence = limitation vitesse / Débit = nombre de voies.
  </details>

## 2. Cœur Technique (Core Technical)
- **Q5 [REF-JS-025] (NestJS)**: Modules dynamiques (`forRoot` vs `forFeature`) : Comment ça marche ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Un module dynamique est un module configuré au runtime.
  - `forRoot` : Configure le module globalement une fois (ex: Connexion DB à la racine).
  - `forFeature` : Configure des éléments spécifiques pour un module importateur (ex: Injecter Repository User dans Module User).
  </details>

- **Q6 [REF-PAT-001] (Pattern)**: C'est quoi le Singleton pattern ? Donnes un exemple (Database Connection).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Garantit qu'une classe n'a qu'une **seule** instance et fournit un point d'accès global.
  Exemple : La connexion Database. On ne veut pas ouvrir 1000 connexions, on en veut une (ou un Pool) partagée par tout le monde.
  </details>

- **Q7 [REF-API-003] (API)**: GraphQL vs REST : Avantages et inconvénients ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **REST** : Standard, mise en cache facile (HTTP), multiples endpoints. Pb : Over-fetching/Under-fetching.
  - **GraphQL** : 1 endpoint. Client demande exactement ce qu'il veut (flexible). Pb : Complexité cache, N+1 problem, sécurité (quêtes complexes).
  </details>

- **Q8 [REF-MSG-001] (Msg)**: Communication Synchrone (HTTP) vs Asynchrone (Message Queue / RabbitMQ) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Synchrone (HTTP)** : J'attends la réponse. Couplage temporel fort. Si service B est down, A plante.
  - **Asynchrone (Queue)** : Je dépose un message et je continue. Service B le traitera quand il pourra. Découplage fort, résilience. Mais complexité (on ne sait pas quand c'est fini).
  </details>

- **Q9 [REF-JS-026] (NestJS)**: L'architecture Hexagonale (Ports & Adapters) : Quel est le but ? (Isolation du domaine).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Le but est de protéger la **Logique Métier (Domaine)** des détails techniques (BDD, Framework Web, API externes).
  Le Domaine ne dépend de rien. L'extérieur dépend du Domaine via des Ports (Interfaces) et Adapters. On peut changer de BDD sans toucher au code métier.
  </details>

- **Q10 [REF-DATA-005] (Data)**: Database par Service ou Database partagée en microservices ? (Anti-pattern DB partagée).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Règle d'or : **Database par Service**.
  Partager la DB crée un couplage fort (si je change le schéma d'une table, je casse 3 services).
  Chaque microservice doit être souverain sur ses données.
  </details>

- **Q11 [REF-PAT-002] (Pattern)**: Factory Pattern ? A quoi ça sert ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Pattern de création. Une méthode qui fabrique des objets sans qu'on ait besoin de spécifier la classe exacte ou la logique complexe de création.
  Ex: `UserFactory.create('admin')` retourne un user avec les bons droits.
  </details>

- **Q12 [REF-ARCH-008] (Arch)**: C'est quoi une API Gateway ? (Routing, Rate Limiting, Auth).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est le point d'entrée unique pour un client vers un système de microservices.
  Rôles : Routage vers le bon service, Authentification centralisée, Rate Limiting, Aggregation de réponse, Transformation de protocole.
  </details>

## 3. Questions Avancées / Expert 🌶️
- **Q13 [REF-ARCH-009] (Arch)**: Le pattern Saga pour les ventes distribuées (Comment gérer un rollback si le paiement passe mais pas le stock ?).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Comme on n'a pas de transaction ACID globale, on utilise Saga.
  Série d'étapes :
  1. Paiement Service : Débiter (OK).
  2. Stock Service : Réserver (Erreur! Plus de stock).
  3. Saga déclenche compensation : Paiement Service -> Rembourser.
  </details>

- **Q14 [REF-NODE-013] (Node)**: Différence entre le mode `cluster` de Node.js et les `worker_threads` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Cluster** : Multi-Process. Mémoire isolée. Communication via IPC. Scaling HTTP.
  - **Workers** : Multi-Thread. Mémoire partagée (SharedArrayBuffer). Calcul lourd CPU.
  </details>

- **Q15 [REF-ARCH-010] (Arch)**: C'est quoi le "Circuit Breaker" pattern et pourquoi est-il vital en microservices ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est un fusible logiciel. Si le Service B échoue trop souvent (timeout), le Circuit Breaker "s'ouvre" et rejette immédiatement les appels vers B sans essayer (Fail fast).
  Cela évite d'écrouler le Service A (qui attendrait des timeouts) et laisse le temps au Service B de récupérer.
  </details>

- **Q16 [REF-DB-015] (DB)**: Sharding vs Partitioning vs Replication.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Replication** : Copier les mêmes données sur plusieurs serveurs (Redondance, Lecture scalée).
  - **Partitioning** : Diviser une grosse table en morceaux sur le **même** serveur (ex: par date) pour la performance.
  - **Sharding** : Diviser les données horizontalement sur **plusieurs serveurs** différents (ex: Users A-M sur Serveur 1, N-Z sur Serveur 2). Permet de dépasser la limite de stockage d'une seule machine.
  </details>

- **Q17 [REF-ARCH-011] (Arch)**: Event Driven Architecture : Idempotence des messages. Comment s'assurer qu'un message n'est pas traité deux fois ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Les réseaux ne garantissent pas "Exactly Once", souvent "At Least Once".
  Le consommateur doit gérer les doublons.
  Solution : Stocker les IDs des messages déjà traités. Si un message arrive avec un ID connu, on l'ignore.
  </details>

- **Q18 [REF-ARCH-012] (Dist)**: Le problème des "Two Generals" (Consensus impossible sur un canal non fiable).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Expérience de pensée démontrant qu'il est **impossible** de garantir à 100% que deux parties sont d'accord sur une action via un canal non fiable (message peut se perdre).
  Implication : Les systèmes distribués parfaits n'existent pas, il faut gérer l'échec.
  </details>
