# 🎓 Entretien Blanc - Étudiant 13
**Profil**: Backend Confirmé (Mid-Level)

## 1. Échauffement (Warm-Up)
- **Q1 [REF-DB-021] (DB)**: Que signifie l'acronyme ACID ? (Atomicity, Consistency, Isolation, Durability).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Propriétés des transactions fiables :
  - **Atomicity** : Tout ou rien.
  - **Consistency** : Transition valide.
  - **Isolation** : Indépendance des transactions.
  - **Durability** : Persistance après commit.
  </details>

- **Q2 [REF-JS-046] (JS)**: `Array.map` vs `forEach` ? Lequel retourne quelque chose ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `map` : Retourne un **nouveau tableau** modifié.
  - `forEach` : Ne retourne rien (`undefined`). Sert aux effets de bord.
  </details>

- **Q3 [REF-NODE-019] (Node)**: Comment lire une variable d'environnement ? (`process.env`).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Via l'objet `process.env`.
  Ex: `const port = process.env.PORT || 3000;`.
  (Nécessite souvent `dotenv` pour charger depuis le fichier `.env` en local).
  </details>

- **Q4 [REF-API-004] (API)**: C'est quoi un endpoint ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Une URL spécifique d'une API où on peut accéder à une ressource particulière.
  Ex: `GET /api/users` est un endpoint pour avoir les users.
  </details>

## 2. Cœur Technique (Core Technical)
- **Q5 [REF-JS-047] (NestJS)**: Quelle est la différence entre un Interceptor et un Middleware ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Middleware** (Express/Node) : S'exécute tôt dans la chaîne, a accès à Req/Res brute. Ne connait pas le handler final. (Ex: Logger, Parser).
  - **Interceptor** (NestJS concept) : Enveloppe l'exécution du handler. Peut modifier la requête AVANT et la réponse APRÈS (grace aux Observables RxJS). (Ex: Transformer la réponse, mesurer le temps d'exécution).
  </details>

- **Q6 [REF-SEC-021] (Auth)**: OAuth2 (Google Connect) vs JWT simple : Quand choisir quoi ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **JWT simple** : Quand tu gères tes propres utilisateurs/mots de passe.
  - **OAuth2** : Quand tu veux déléguer l'authentification à un tiers (Google, Facebook) pour ne pas gérer de mots de passe ou accéder aux données de l'utilisateur sur ce tiers.
  </details>

- **Q7 [REF-NODE-020] (Node)**: Comment gérer l'upload de fichier (Multipart) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Le body standard JSON ne supporte pas les fichiers. Il faut utiliser `Content-Type: multipart/form-data`.
  En Node/Express, on utilise un middleware comme **Multer** pour traiter ce flux et stocker le fichier (disque ou S3).
  </details>

- **Q8 [REF-DB-022] (DB)**: Index Unique vs Clé Primaire ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **PK** : Identifiant principal. Un seul par table. Non null.
  - **Unique Index** : Contrainte d'unicité sur une autre colonne (ex: `email`). On peut en avoir plusieurs par table. Peut accepter NULL (selon SGBD).
  </details>

- **Q9 [REF-ARCH-013] (Archi)**: C'est quoi la "Clean Architecture" ou l'architecture en couches ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Séparer le code en couches concentriques pour rendre le cœur métier indépendant de l'infrastructure.
  1. Entités (Domaine).
  2. Use Cases (Application).
  3. Contrôleurs/Gateways (Interface).
  4. DB/Web (Infrastructure).
  La dépendance va toujours de l'extérieur vers l'intérieur.
  </details>

- **Q10 [REF-OPS-006] (Docker)**: Docker Compose : Utilité en dev ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Lancer toute la stack (API + DB + Redis + Frontend) avec une seule commande : `docker-compose up`.
  Configuration déclarative dans un fichier YAML. Indispensable pour l'expérience développeur.
  </details>

- **Q11 [REF-API-005] (API)**: Idempotence d'une requête HTTP (PUT vs POST).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **PUT** est Idempotent : Si je l'envoie 10 fois, l'état du serveur est le même qu'après 1 fois (Mise à jour qui écrase).
  - **POST** n'est PAS Idempotent : Si je l'envoie 10 fois, je crée 10 ressources (Création).
  </details>

- **Q12 [REF-NODE-021] (Node)**: `package.json` : `dependencies` vs `devDependencies` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **dependencies** : Code nécessaire en Production (ex: `express`, `react`, `lodash`).
  - **devDependencies** : Outils nécessaires uniquement pour le dév/build/test (ex: `jest`, `eslint`, `webpack`). Ils ne sont pas installés sur le serveur de prod (via `npm install --omit=dev`).
  </details>

## 3. Questions Avancées / Expert 🌶️
- **Q13 [REF-NODE-022] (Node)**: Différence subtile entre `exports` et `module.exports` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  `exports` est juste une référence (alias) vers `module.exports`.
  Ça marche : `exports.foo = 'bar'`.
  Ça casse le lien : `exports = { foo: 'bar' }` (réassigner `exports` ne modifie pas `module.exports`, donc le module retournera un objet vide). Toujours utiliser `module.exports` pour assigner un objet complet.
  </details>

- **Q14 [REF-DB-023] (DB)**: Niveau d'isolation "Serializable" : Quel est l'impact sur la performance et pourquoi ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est le niveau le plus strict. Il exécute les transactions comme si elles étaient séquentielles (l'une après l'autre).
  Impact perf : **Désastreux** en cas de forte concurrence, car il utilise beaucoup de verrous (Locks) et échoue souvent (Serialization Failure) obligeant à recommencer la transaction.
  </details>

- **Q15 [REF-JS-048] (JS)**: Comment fonctionne le mot-clé `this` dans une classe vs une fonction fléchée ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  (Similaire Q12/17 Student précédent).
  Dans une classe, `this` fait référence à l'instance. MAIS attention si une méthode est passée en callback, elle perd son `this` (devient undefined) sauf si fléchée ou `.bind()`.
  </details>

- **Q16 [REF-ARCH-014] (Arch)**: C'est quoi un "Reverse Proxy" (Nginx) et pourquoi en mettre un devant Node.js ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Un serveur intermédiaire qui reçoit les requêtes clients et les transmet au serveur Node.
  Utilité :
  1. SSL termination (gérer le HTTPS).
  2. Load Balancing (répartir sur plusieurs Node).
  3. Compression en cache statique.
  4. Sécurité (cacher l'IP du backend).
  </details>

- **Q17 [REF-NODE-023] (Node)**: Memory Leaks : Comment les `Global Variables` peuvent causer des fuites ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Les variables globales (ou attachées à `global` ou modules statiques) vivent tant que l'application tourne.
  Si on pousse des données dans un tableau global (`cache.push(data)`) sans jamais le nettoyer, il grandit indéfiniment jusqu'au crash OOM.
  </details>

- **Q18 [REF-DB-024] (DB)**: Pessimistic Locking : Dans quel cas est-ce absolument nécessaire ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Quand le coût d'un conflit est trop élevé ou impossible à résoudre par retry (Optimistic).
  Exemple : Réservation de place de concert ou de siège avion. Il ne faut absolument pas vendre le même siège à deux personnes (Double spending) et on ne veut pas annuler la transaction à la dernière seconde. On verrouille le siège dès la sélection.
  </details>
