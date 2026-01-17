# 🎓 Entretien Blanc - Étudiant 03
**Profil**: Fullstack JS

## 1. Échauffement (Warm-Up)
- **Q1 [REF-JS-009] (JS)**: À quoi servent les `Template Literals` (backticks) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Ils permettent l'interpolation de variables (`Hello ${name}`) et les chaînes multilignes sans concaténation `+`.
  </details>

- **Q2 [REF-TOOLS-002] (Git)**: Quelle est la différence entre `git merge` et `git rebase` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Merge** : Crée un commit de fusion, préserve l'historique exact (et bordélique) des branches. Non destructif.
  - **Rebase** : "Rejoue" les commits sur la pointe de la branche cible. Historique linéaire et propre, mais réécrit l'historique (Attention aux conflits et branches partagées).
  </details>

- **Q3 [REF-JS-010] (JS)**: `Array.map` vs `Array.filter` : Quand utiliser quoi ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `map` : Transformer chaque élément (taille du tableau de sortie = taille entrée).
  - `filter` : Sélectionner un sous-ensemble d'éléments (taille sortie <= taille entrée).
  </details>

- **Q4 [REF-GEN-003] (General)**: C'est quoi le "Fullstack" pour toi ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  (Réponse subjective) C'est la capacité à comprendre et intervenir sur toute la chaîne de valeur technique d'une fonctionnalité : de la base de données à l'interface utilisateur, en passant par l'API et le déploiement. Ce n'est pas tout maîtriser à 100%, mais savoir naviguer partout.
  </details>

## 2. Cœur Technique (Core Technical)
- **Q5 [REF-TS-001] (TS)**: C'est quoi la différence entre une `interface` et un `type` en TypeScript ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Interface** : Extensible (par fusion de déclaration), orientée Objet/Classe.
  - **Type** : Plus flexible, permet les Unions (`A | B`), les tuples, mais n'est pas "ouvert" à l'extension automatique.
  En pratique moderne, on utilise souvent `type` pour les Props React et `interface` pour les services/classe.
  </details>

- **Q6 [REF-REACT-007] (React)**: À quoi sert le Hook `useRef` ? (Accès DOM vs Persistance valeur sans re-render).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  `useRef` a deux usages :
  1. Accéder directement à un élément DOM (comme `document.getElementById`).
  2. Stocker une valeur mutable qui persiste entre les rendus MAIS dont le changement ne **déclenche pas** de nouveau rendu (contrairement à `useState`).
  </details>

- **Q7 [REF-JS-011] (NestJS)**: C'est quoi l'Injection de Dépendance (DI) et quel problème ça résout ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est un Design Pattern où les dépendances d'une classe (ex: un Service) lui sont fournies de l'extérieur (par le Framework) plutôt que créées par la classe elle-même (`new Service()`).
  Cela permet le découplage, facilite les tests (on peut injecter des Mocks) et la gestion de singleton.
  </details>

- **Q8 [REF-SEC-003] (Sec)**: JWT vs Session Cookie : Avantages et inconvénients ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **JWT** : Stateless (pas de stockage serveur), Scalable, Cross-domain. Inconvénient : Difficile à invalider (révoquer) avant expiration.
  - **Session (Cookie)** : Stateful (stocké sur serveur/Redis), facile à révoquer. Inconvénient : Charge sur le serveur, plus complexe à scaler horizontalement (Sticky sessions ou Store partagé requis).
  </details>

- **Q9 [REF-WEB-003] (Web)**: C'est quoi CORS (Cross-Origin Resource Sharing) ? Pourquoi as-tu cette erreur ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est une sécurité du **Navigateur**. Il bloque les requêtes AJAX vers un domaine différent de celui du site, sauf si le serveur distant l'autorise explicitement via des headers (`Access-Control-Allow-Origin`).
  </details>

- **Q10 [REF-REACT-008] (React)**: Qu'est-ce que le "Prop Drilling" et comment l'éviter ? (Context, Redux, Composition).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est passer une prop de parent en enfant sur de nombreux niveaux juste pour l'amener à un composant profond.
  Solutions :
  1. **Composition** (passer le composant enfant en prop `children`).
  2. **Context API** (State global).
  3. Gestionnaire d'état (Redux/Zustand).
  </details>

- **Q11 [REF-DB-003] (DB)**: Index DB : Comment ça marche (B-Tree) et pourquoi ça accélère la lecture ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Un index fonctionne comme l'index d'un livre ou un annuaire. Au lieu de scanner chaque page (Full Table Scan O(n)), la base traverse un arbre équilibré (B-Tree) pour trouver la donnée en quelques sauts (O(log n)).
  </details>

- **Q12 [REF-JS-012] (JS)**: Promises : Explique `Promise.all` vs `Promise.allSettled`.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `Promise.all` : Attend que **toutes** les promesses réussissent. Si une seule échoue, tout échoue immédiatement (Fail-fast).
  - `Promise.allSettled` : Attend que toutes les promesses soient finies (réussies OU échouées). On récupère un tableau de résultats avec le statut de chacune.
  </details>

## 3. Questions Avancées / Expert 🌶️
- **Q13 [REF-JS-013] (React/JS)**: Explique le problème de "Stale Closure" (Fermeture périmée) dans un `useEffect` avec un exemple.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Cela arrive quand un `useEffect` (ou useCallback) capture une variable d'état lors de sa création, mais ne met pas à jour sa closure car le tableau de dépendance est vide `[]` ou incomplet.
  La fonction continue d'utiliser la vieille valeur de la variable ("stale"), même si l'état global a changé.
  </details>

- **Q14 [REF-SEC-004] (Sec)**: Pourquoi stocker un JWT dans le `localStorage` est-il considéré comme dangereux ? (Faille XSS).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Le `localStorage` est accessible par n'importe quel script JS tournant sur la page.
  Si une faille XSS (injection de script malveillant) existe, l'attaquant peut lire le token et voler la session.
  Solution recommandée : Cookie `HttpOnly` (inaccessible au JS).
  </details>

- **Q15 [REF-JS-014] (JS)**: Explique la chaîne de prototypes (`__proto__`) en JavaScript. Comment l'héritage fonctionne vraiment ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  JS n'a pas de "classes" au sens classique. Chaque objet a un lien interne (`__proto__`) vers un autre objet (son prototype).
  Quand on cherche une propriété, JS regarde dans l'objet, puis dans son prototype, puis dans le prototype du prototype... jusqu'à `null`. C'est la chaîne de prototypes. `class` est juste du sucre syntaxique.
  </details>

- **Q16 [REF-JS-015] (NestJS)**: Comment fonctionnent les Guards, Interceptors et Pipes ? Dans quel ordre s'exécutent-ils ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Ordre d'exécution typique :
  1. **Middlewares** (Express).
  2. **Guards** (Autorisation/Auth).
  3. **Interceptors** (Avant la requête).
  4. **Pipes** (Validation/Transformation des données).
  5. **Controller** (Logique).
  6. **Interceptors** (Après la réponse).
  7. **Filters** (Gestion d'erreur).
  </details>

- **Q17 [REF-ARCH-002] (Arch)**: Dans une architecture Microservices, comment gérer la consistance des données entre deux services ? (Saga Pattern, 2PC, Eventual Consistency).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  On ne peut pas faire de JOIN ou de Transaction ACID distribuée facilement.
  On utilise **l'Eventual Consistency** (Cohérence à terme).
  Pattern **Saga** : Une série de transactions locales. Si une échoue, on exécute des "transactions de compensation" pour annuler les précédentes.
  </details>

- **Q18 [REF-JS-016] (JS)**: `WeakMap` vs `Map` : Pourquoi utiliser `WeakMap` ? (Garbage Collection des clés).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Dans une `Map`, les clés sont maintenues en mémoire indéfiniment.
  Dans une `WeakMap`, les clés (qui doivent être des objets) sont "faibles". Si plus aucune autre référence à l'objet clé n'existe, le Garbage Collector supprime l'entrée de la WeakMap.
  Idéal pour stocker des métadonnées associées à des objets DOM sans causer de fuite mémoire.
  </details>
