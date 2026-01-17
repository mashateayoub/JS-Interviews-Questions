# 🎓 Entretien Blanc - Étudiant 12
**Profil**: Junior Généraliste (Curieux)

## 1. Échauffement (Warm-Up)
- **Q1 [REF-JS-040] (JS)**: C'est quoi une fonction fléchée (Arrow Function) ? Différence de syntaxe ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Une syntaxe plus courte pour écrire des fonctions : `const add = (a, b) => a + b;`.
  Différence majeure : Elle ne possède pas son propre `this`, elle capture celui du parent (this lexical).
  </details>

- **Q2 [REF-WEB-014] (Web)**: Différence entre une erreur 404 et 500 ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **404 Not Found** : Le client demande une url qui n'existe pas. (Erreur Client).
  - **500 Internal Server Error** : Le serveur a planté ou rencontré un bug non géré. (Erreur Serveur).
  </details>

- **Q3 [REF-GEN-010] (General)**: Client vs Serveur ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Client** (Frontend) : L'ordinateur/navigateur de l'utilisateur. Il demande l'info.
  - **Serveur** (Backend) : L'ordinateur distant qui stocke les données et traite la logique. Il fournit l'info.
  </details>

- **Q4 [REF-TER-001] (Terminal)**: `cd`, `mkdir`, `touch` : À quoi ça sert ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `cd` (Change Directory) : Changer de dossier.
  - `mkdir` (Make Directory) : Créer un dossier.
  - `touch` : Créer un fichier vide (sur Mac/Linux) ou mettre à jour sa date.
  </details>

## 2. Cœur Technique (Core Technical)
- **Q5 [REF-REACT-020] (React)**: `useEffect` avec un tableau de dépendance vide `[]` vs sans tableau ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `useEffect(fn, [])` : S'exécute **une seule fois** au montage (Mount).
  - `useEffect(fn)` (sans tableau) : S'exécute **à chaque rendu** (Update). Très dangereux (risque de boucle infinie).
  </details>

- **Q6 [REF-DB-019] (DB)**: C'est quoi une relation One-to-Many ? (Un auteur a plusieurs livres).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Un enregistrement de la Table A est lié à plusieurs enregistrements de la Table B.
  En SQL, on met la Clé Étrangère (`author_id`) dans la table du "Many" (`books`).
  </details>

- **Q7 [REF-CSS-007] (CSS)**: `position: absolute` vs `relative` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Relative** : Décalé par rapport à sa position normale dans le flux. L'espace original est préservé.
  - **Absolute** : Retiré du flux normal. Positionné par rapport au premier parent non-static (souvent un parent en `position: relative`).
  </details>

- **Q8 [REF-NODE-017] (Node)**: C'est quoi `express` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Un framework web minimaliste pour Node.js. Il facilite la création de serveurs HTTP, la gestion des routes (URLs) et des Middlewares.
  </details>

- **Q9 [REF-TOOLS-004] (Git)**: Tu as fait une bêtise, comment annuler le dernier commit ? (`git reset`).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `git reset --soft HEAD~1` : Annule le commit mais garde les fichiers modifiés prêt à être re-commités.
  - `git reset --hard HEAD~1` : Annule tout et détruit les modifications (Attention !).
  </details>

- **Q10 [REF-JS-041] (JS)**: Promesse : `then/catch` vs `async/await` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Ce sont deux façons de faire la même chose.
  `async/await` (ES2017) est plus moderne et lisible, car il évite l'indentation en cascade ("Callback Hell" ou "Then Chain").
  `try/catch` remplace le `.catch()`.
  </details>

- **Q11 [REF-DB-020] (DB)**: C'est quoi une Primary Key ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Une colonne (souvent `id`) qui identifie de manière unique chaque ligne de la table. Elle est unique, non nulle et indexée.
  </details>

- **Q12 [REF-JS-042] (JS)**: C'est quoi le "Callback Hell" ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  L'imbrication excessive de fonctions de rappel (callbacks) :
  `fs.readFile(..., () => { db.query(..., () => { request(..., () => { ... }) }) })`
  Code illisible en forme de pyramide. Résolu par les Promises et async/await.
  </details>

## 3. Questions Avancées / Expert 🌶️
- **Q13 [REF-JS-043] (JS)**: Le scope de `var` : Pourquoi ça peut poser problème dans une boucle `for` ? (Var est function-scoped).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  `var` n'a pas de portée de bloc. La variable `i` est unique pour toute la fonction.
  Si on fait un `setTimeout` dans la boucle, à la fin, tous les timeouts afficheront la même valeur finale de `i`.
  `let` crée une nouvelle variable `i` pour chaque itération (Block scope).
  </details>

- **Q14 [REF-NODE-018] (Node)**: L'Event Loop est-elle multithreadée ou monothreadée ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  L'Event Loop elle-même est **Single Threaded** (un seul fil d'exécution JS).
  Cependant, Node.js délègue les tâches I/O (Fichier, Réseau, Crypto) au système ou à un Thread Pool (libuv), qui eux, sont multithreadés en arrière-plan.
  </details>

- **Q15 [REF-REACT-021] (React)**: Pourquoi on ne modifie jamais le DOM directement (`document.getElementById`) en React ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Parce que React maintient sa propre copie (Virtual DOM) synchronisée avec le vrai DOM. Si on touche au DOM manuellement, React ne le sait pas. Au prochain rendu, React risque d'écraser nos modifications ou de planter car la structure ne correspond plus à ce qu'il attend.
  </details>

- **Q16 [REF-JS-044] (JS)**: `NaN === NaN` retourne quoi ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  `false`.
  NaN (Not a Number) est la seule valeur en JS qui n'est pas égale à elle-même (standard IEEE 754).
  Il faut utiliser `Number.isNaN(x)` pour vérifier.
  </details>

- **Q17 [REF-JS-045] (JS)**: Explique le mot-clé `this` dans le contexte global vs dans un objet.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - Global : `this` = `window` (navigateur) ou `{}`/`global` (Node).
  - Objet (`obj.method()`) : `this` = l'objet qui appelle la méthode (`obj`).
  </details>

- **Q18 [REF-WEB-015] (Web)**: Cookies HttpOnly : À quoi ça sert ? (Protection contre XSS).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Un flag qui interdit au JavaScript client (`document.cookie`) de lire le cookie.
  Ainsi, même si une faille XSS est présente sur le site, l'attaquant ne peut pas voler le cookie de session de l'utilisateur.
  </details>
