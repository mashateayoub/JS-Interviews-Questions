# 🎓 Entretien Blanc - Étudiant 11
**Profil**: Junior Généraliste (Potentiel)

## 1. Échauffement (Warm-Up)
- **Q1 [REF-OUT-001] (Outil)**: C'est quoi Postman et à quoi ça te sert ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est un outil (client HTTP) pour tester des APIs. Il permet d'envoyer des requêtes (GET, POST...) vers le backend sans avoir besoin de développer un frontend.
  </details>

- **Q2 [REF-JS-033] (JS)**: Comment ajouter un élément à la fin d'un tableau ? (`push` vs spread `...`).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `arr.push(item)` : Modifie le tableau original (Mutable). Retourne la nouvelle longueur.
  - `[...arr, item]` : Crée un nouveau tableau avec l'élément ajouté (Immutable). Préféré en React/Redux.
  </details>

- **Q3 [REF-WEB-011] (Web)**: HTML vs CSS vs JS : Rôle de chacun ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **HTML** : Structure et contenu (Squelette).
  - **CSS** : Style, mise en page, apparence (Peau/Vêtements).
  - **JS** : Logique, interactivité, comportement (Muscles/Cerveau).
  </details>

- **Q4 [REF-GEN-009] (General)**: Qu'est-ce qu'un navigateur web ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Un logiciel (Chrome, Firefox) capable de recevoir du code (HTML/CSS/JS) depuis un serveur et de l'interpréter (Rendu) pour afficher une interface graphique utilisable par l'humain.
  </details>

## 2. Cœur Technique (Core Technical)
- **Q5 [REF-REACT-018] (React)**: Quelle est la différence entre les `Props` et le `State` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Props** (Propriétés) : Données passées du parent vers l'enfant. Elles sont en lecture seule (Immutable) pour l'enfant.
  - **State** (État) : Données internes gérées par le composant lui-même. Elles peuvent changer au cours du temps (`useState`) et déclenchent un re-render.
  </details>

- **Q6 [REF-NODE-016] (Node)**: C'est quoi une API REST ? Comment on interagit avec ? (Verbes HTTP).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  API respectant l'architecture REST (Representational State Transfer).
  Interaction via Verbes HTTP :
  - **GET** : Lire.
  - **POST** : Créer.
  - **PUT/PATCH** : Modifier.
  - **DELETE** : Supprimer.
  </details>

- **Q7 [REF-TOOLS-003] (Git)**: C'est quoi une Pull Request (PR) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Une demande pour fusionner du code d'une branche vers une autre (souvent `main`). Elle sert d'espace de discussion pour la Revue de Code avant intégration.
  </details>

- **Q8 [REF-JS-034] (JS)**: Explique la déstructuration d'objet `{ nom, age } = user`.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est une syntaxe ES6 pour extraire des propriétés d'un objet et les assigner directement à des variables du même nom.
  Équivaut à : `const nom = user.nom; const age = user.age;`.
  </details>

- **Q9 [REF-CSS-006] (CSS)**: Comment centrer une div horizontalement et verticalement ? (Flexbox).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Sur le parent :
  ```css
  display: flex;
  justify-content: center; /* Axe principal (Horiz) */
  align-items: center;    /* Axe secondaire (Vert) */
  ```
  </details>

- **Q10 [REF-DB-018] (DB)**: C'est quoi une table en base de données ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Une collection de données structurées en Lignes (enregistrements) et Colonnes (champs), comme un onglet Excel.
  </details>

- **Q11 [REF-JS-035] (JS)**: Différence entre `null` et `undefined` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `undefined` : Valeur par défaut d'une variable non initialisée. "Je ne sais pas ce que c'est".
  - `null` : Valeur explicite d'absence. "Je sais qu'il n'y a rien".
  </details>

- **Q12 [REF-WEB-012] (Web)**: Différence entre un site statique et un site dynamique ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Statique** : Le contenu est fixe (fichiers HTML durs). Le même pour tout le monde. (Portfolio simple).
  - **Dynamique** : Le contenu est généré par un serveur/BDD en fonction de l'utilisateur (Facebook, E-commerce).
  </details>

## 3. Questions Avancées / Expert 🌶️
- **Q13 [REF-JS-036] (JS)**: La coercition : Pourquoi `[] == ![]` retourne `true` ? (C'est un piège classique).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  1. `![]` devient `false` (car Array est truthy).
  2. On compare `[] == false`.
  3. JS convertit `[]` en primitive -> `""` (chaine vide).
  4. JS convertit `false` en nombre -> `0`.
  5. JS convertit `""` en nombre -> `0`.
  6. `0 == 0` -> `true`. (L'horreur de JS).
  </details>

- **Q14 [REF-REACT-019] (React)**: Pourquoi il est obligatoire de mettre une `key` unique quand on affiche une liste avec `.map()` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Pour aider React à identifier quels éléments ont changé, été ajoutés ou supprimés. Sans key stable, React peut recréer tout le DOM de la liste inutilement ou introduire des bugs d'état dans les inputs.
  </details>

- **Q15 [REF-JS-037] (JS)**: `let a = 1; let b = a; b = 2;` -> Que vaut `a` ? Et si c'était des objets ? (Référence vs Valeur).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - Cas Primitif : `a` reste `1`. (Passage par valeur, copie indépendante).
  - Cas Objet : Si `a = {val: 1}`, alors `b` pointe vers le **même** objet en mémoire. Modifier `b.val` modifie aussi `a.val`. (Passage par référence).
  </details>

- **Q16 [REF-JS-038] (JS)**: C'est quoi le "Scope" (Portée) d'une variable ? (Global, Function, Block).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  La zone du code où la variable est visible/accessible.
  - **Global** : Partout.
  - **Fonction** (`var`) : Uniquement dans la fonction.
  - **Bloc** (`let`, `const`) : Uniquement dans le bloc `{ ... }` (if, for).
  </details>

- **Q17 [REF-JS-039] (JS)**: Pourquoi utilise-t-on `try...catch` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Pour gérer les erreurs d'exécution (Exceptions) sans faire planter tout le script.
  Si une erreur survient dans le `try`, le code saute immédiatement au `catch`.
  </details>

- **Q18 [REF-WEB-013] (Web)**: C'est quoi le "Event Bubbling" ? (Propagation d'événement).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Quand un événement (click) arrive sur un élément (bouton), il remonte ("bulles") vers tous ses parents (div, body, html) successivement. On peut l'arrêter avec `e.stopPropagation()`.
  </details>
