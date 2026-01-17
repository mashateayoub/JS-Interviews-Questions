# 🎓 Entretien Blanc - Étudiant 02
**Profil**: Équilibré (Focus Backend)

## 1. Échauffement (Warm-Up)
- **Q1 [REF-NODE-001] (Node)**: C'est quoi `npm` et à quoi sert le fichier `package-lock.json` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  `npm` est le gestionnaire de paquets de Node.
  Le `package-lock.json` verrouille la version **exacte** de chaque dépendance (et sous-dépendance) installée.

  **Explication**:
  Il garantit que tous les développeurs de l'équipe ont exactement les mêmes versions de bibliothèques ("It works on my machine"), évitant les bugs liés aux mises à jour automatiques des `^versions` dans package.json.
  </details>

- **Q2 [REF-JS-007] (JS)**: Peux-tu m'expliquer les codes HTTP 200, 400, 401, 403, 404 et 500 ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - 200: OK (Succès).
  - 400: Bad Request (Erreur client, ex: données invalides).
  - 401: Unauthorized (Non connecté / pas de token).
  - 403: Forbidden (Connecté mais pas le droit d'accéder, ex: Admin only).
  - 404: Not Found (Ressource introuvable).
  - 500: Internal Server Error (Crash du serveur).
  </details>

- **Q3 [REF-JS-008] (JS)**: C'est quoi une "Callback" ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est une fonction passée en argument à une autre fonction, qui sera exécutée plus tard (souvent après une opération asynchrone comme une lecture de fichier ou une requête HTTP).
  </details>

- **Q4 [REF-GEN-001] (General)**: JSON : C'est quoi ? (JavaScript Object Notation).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est un format standard d'échange de données léger, basé sur la syntaxe objet de JavaScript. Il est lisible par l'humain et facile à parser par les machines.
  </details>

## 2. Cœur Technique (Core Technical)
- **Q5 [REF-NODE-002] (Node)**: Quelle est la différence fondamentale entre `require` (CommonJS) et `import` (ESM) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `require` est synchrone, dynamique (peut être appelé dans un `if`), et spécifique à Node (historiquement).
  - `import` est asynchrone/statique (analysé avant l'exécution), standard JS (ES6), et permet le Tree Shaking.
  </details>

- **Q6 [REF-API-001] (API)**: C'est quoi un Middleware dans Express/NestJS ? Donne un exemple concret (Logger, Auth).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est une fonction qui s'intercale entre la requête entrante et la réponse sortante. Elle a accès à `req`, `res` et `next`.
  Exemple : Vérifier si l'utilisateur a un token JWT valide avant de laisser passer la requête vers le controller.
  </details>

- **Q7 [REF-DB-001] (DB)**: Explique la différence conceptuelle entre SQL (Relationnel) et NoSQL (Document).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **SQL (Postgres/MySQL)** : Données structurées en tables avec colonnes fixes. Relations fortes (Jointures). Idéal pour données cohérentes et complexes.
  - **NoSQL (Mongo)** : Données flexibles (JSON). Pas de schéma fixe. Scalabilité horizontale plus facile. Idéal pour prototypage rapide ou données non structurées.
  </details>

- **Q8 [REF-OPS-001] (Docker)**: Pourquoi utiliser Docker plutôt que d'installer Node.js directement sur le serveur ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Docker garantit que l'environnement d'exécution (OS, version Node, librairies système) est **identique** en Dev et en Prod. Cela élimine les problèmes de compatibilité et facilite le déploiement.
  </details>

- **Q9 [REF-API-002] (API)**: C'est quoi une API REST ? Quelles sont les contraintes ? (Stateless, Cacheable...).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est un style d'architecture pour les systèmes distribués.
  Contraintes clés :
  1. **Stateless** : Le serveur ne garde pas de session entre les requêtes.
  2. **Cacheable** : Les réponses doivent indiquer si elles peuvent être mises en cache.
  3. **Interface Uniforme** : Utilisation des méthodes HTTP standard (GET, POST, PUT, DELETE) et URLs ressources.
  </details>

- **Q10 [REF-SEC-001] (Auth)**: Explique le flux d'une authentification JWT (Login -> Token -> Header Authorization).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  1. Client envoie `login/password` au serveur.
  2. Serveur vérifie, signe un `Token` (JWT) avec une clé secrète, et le renvoie.
  3. Client stocke le JWT.
  4. Pour les requêtes suivantes, Client envoie le JWT dans le header `Authorization: Bearer <token>`.
  5. Serveur vérifie la signature sans avoir besoin de consulter la BDD (stateless).
  </details>

- **Q11 [REF-NODE-003] (Node)**: À quoi sert le module `fs` (File System) ? Synchrone vs Asynchrone ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Il sert à lire/écrire des fichiers.
  - `fs.readFileSync` : Bloque tout le programme tant que le fichier n'est pas lu. À éviter en serveur.
  - `fs.readFile` (ou `fs.promises.readFile`) : Ne bloque pas, utilise une callback ou une Promise une fois fini.
  </details>

- **Q12 [REF-GEN-002] (General)**: Différence entre HTTPS et HTTP ? Le rôle du certificat SSL/TLS.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  HTTPS est du HTTP chiffré via TLS.
  Le certificat garantit que le serveur est bien qui il prétend être (identité) et permet de chiffrer les données échangées pour qu'un espion (WIFI public) ne puisse pas les lire.
  </details>

## 3. Questions Avancées / Expert 🌶️
- **Q13 [REF-NODE-004] (Node)**: C'est quoi la différence précise entre `setImmediate` et `setTimeout(fn, 0)` dans l'Event Loop ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `setTimeout` a un seuil minimum (souvent 1ms) et dépend de la phase *Timers*.
  - `setImmediate` est conçu pour s'exécuter dans la phase *Check* (juste après la phase I/O Poll).
  L'ordre d'exécution hors I/O est non-déterministe. MAIS, à l'intérieur d'une callback d'I/O (ex: `fs.readFile`), `setImmediate` est **toujours** exécuté avant `setTimeout`.

  **Explication**:
  C'est une question classique sur les phases de l'Event Loop (libuv). `setImmediate` sert à exécuter du code après l'I/O courant.
  </details>

- **Q14 [REF-DB-002] (DB)**: Le problème "N+1" avec les ORMs : C'est quoi et comment le résoudre ? (Exemple avec `User.posts`).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est quand on récupère N parents (ex: Users), puis que pour *chaque* parent, on fait une nouvelle requête pour ses enfants (Posts).
  Résultat : 1 requête Users + N requêtes Posts = N+1 requêtes. Performance désastreuse.
  **Solution** : Utiliser le "Eager Loading" (ex: `.find({ relations: ['posts'] })`) ou des Jointures.
  </details>

- **Q15 [REF-NODE-005] (Node)**: Node.js est "Single Threaded". Comment fait-il pour gérer 10 000 requêtes simultanées sans bloquer ? (Libuv, Non-blocking I/O).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Le thread principal JS est unique, mais il délègue toutes les opérations lourdes (I/O, Réseau, Disque) au système (noyau OS) ou au Thread Pool de **libuv** (écrit en C++).
  Quand l'opération est finie, libuv remet la callback dans l'Event Loop. Node ne fait que "lancer" les tâches et traiter les résultats rapidement.
  </details>

- **Q16 [REF-NODE-006] (Node)**: Explique le concept de "Stream" et de "Pipe". Pourquoi c'est meilleur que de charger tout en mémoire ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Un Stream permet de traiter les données morceau par morceau (chunk) au lieu de tout charger en RAM.
  `Pipe` connecte un stream de lecture à un stream d'écriture (ex: `readStream.pipe(res)`).
  C'est crucial pour gérer des fichiers géants (ex: uploader un film 4Go sur un serveur avec 1Go de RAM).
  </details>

- **Q17 [REF-ARCH-001] (Archi)**: ACID dans les bases de données SQL. Que signifie chaque lettre ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Atomicity** : Tout ou rien (Transaction).
  - **Consistency** : Données toujours valides.
  - **Isolation** : Les transactions n'interfèrent pas entre elles.
  - **Durability** : Données sauvegardées physiquement (Rien n'est perdu après le commit).
  </details>

- **Q18 [REF-SEC-002] (Sec)**: C'est quoi une "Timing Attack" et comment `crypto.timingSafeEqual` protège contre ça ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Une attaque où le pirate devine un secret (mot de passe, signature) en mesurant le *temps* de réponse.
  Une comparaison de chaînes classique (`a === b`) s'arrête dès le premier caractère différent -> C'est rapide si c'est faux dès le début.
  `timingSafeEqual` compare *toujours* tous les caractères, prenant un temps constant, empêchant l'attaquant de deviner combien de caractères sont bons.
  </details>
