# 🎓 Entretien Blanc - Étudiant 04
**Profil**: Spécialiste React

## 1. Échauffement (Warm-Up)
- **Q1 [REF-CSS-003] (CSS)**: Explique le "Box Model" (Marge, Bordure, Padding, Contenu).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Chaque élément HTML est une boîte rectangulaire composée, de l'intérieur vers l'extérieur, de :
  1. **Content** (Le texte/image).
  2. **Padding** (Espace interne).
  3. **Border** (Bordure).
  4. **Margin** (Espace externe séparant les voisins).
  </details>

- **Q2 [REF-REACT-009] (React)**: C'est quoi le JSX ? Est-ce du HTML ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  JSX (JavaScript XML) est une extension de syntaxe pour JS qui permet d'écrire du code ressemblant à du HTML à l'intérieur de JavaScript.
  Il est transpilé (par Babel/SWC) en appels de fonction `React.createElement(...)`.

  **Explication**:
  Ce n'est pas du HTML valide. On utilise `className` au lieu de `class`, `htmlFor` au lieu de `for`.
  </details>

- **Q3 [REF-CSS-004] (CSS)**: Comment sélectionner tous les éléments directs enfants (`>`) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Selecteur : `Parent > Enfant`.
  Exemple : `div > p` sélectionne uniquement les paragraphes qui sont *directement* dans la div, pas les petits-enfants.
  </details>

- **Q4 [REF-WEB-004] (Web)**: C'est quoi le Balisage Sémantique et pourquoi l'utiliser (SEO, A11y) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est utiliser les balises HTML qui ont du sens (`<header>`, `<nav>`, `<article>`, `<button>`) plutôt que des `<div>` génériques.
  Avantages :
  1. **SEO** : Google comprend mieux la structure.
  2. **Accessibilité** (A11y) : Les lecteurs d'écran peuvent naviguer correctement.
  </details>

## 2. Cœur Technique (Core Technical)
- **Q5 [REF-REACT-010] (React)**: Quelle est la différence entre `useMemo` et `useCallback` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `useMemo(() => value, [deps])` : Mémorise le **résultat** d'une fonction (une valeur calculée). Ne recalcule que si `deps` changent.
  - `useCallback(fn, [deps])` : Mémorise la **fonction elle-même** (sa référence).

  **Explication**:
  `useCallback(fn, deps)` est équivalent à `useMemo(() => fn, deps)`. Utile pour éviter de casser le `React.memo` des composants enfants à cause d'une nouvelle référence de fonction à chaque render.
  </details>

- **Q6 [REF-STA-001] (State)**: Quand utiliser Context API vs une librairie comme Redux ou Zustand ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Context** : Pour des états globaux qui changent *rarement* (Thème, Langue, User Auth). Problème de re-render excessif si utilisé pour des données frénétiques.
  - **Redux/Zustand** : Pour des états complexes, fréquents, ou partagés massivement. Ils offrent de meilleures performances (sélecteurs) et des outils de dev.
  </details>

- **Q7 [REF-JS-017] (Next.js)**: Explique la différence entre SSR (Server-Side Rendering) et CSR (Client-Side Rendering).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **CSR** (Standard React) : Le navigateur télécharge un HTML vide + un gros JS. Le JS s'exécute et contruit l'UI. Lent au démarrage, mauvais SEO.
  - **SSR** (Next.js) : Le serveur génère le HTML final pour chaque requête et l'envoie au navigateur. L'utilisateur voit le contenu immédiatement. Le JS "hydrate" la page ensuite pour la rendre interactive. Meilleur SEO.

  **Explication**:
  Next.js gère cela via `getServerSideProps` ou les Server Components.
  </details>

- **Q8 [REF-REACT-011] (React)**: C'est quoi un "Portal" (`createPortal`) et cas d'usage (Modales) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Les Portals permettent de rendre un enfant dans un noeud DOM différent de son parent dans l'arbre React.
  Usage : **Modales, Tooltips, Toasts**.
  Pourquoi ? Pour sortir du contexte CSS du parent (ex: éviter les problèmes de `z-index` ou `overflow: hidden` du conteneur parent).
  </details>

- **Q9 [REF-REACT-012] (React)**: Comment gérer les erreurs dans une partie de l'interface sans faire planter toute l'app ? (Error Boundaries).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  En utilisant un composant de classe qui implémente `componentDidCatch` (Error Boundary).
  Il capture les erreurs JS de tous ses composants enfants et affiche une UI de repli (Fallback) au lieu de l'écran blanc de la mort (White Screen of Death).
  </details>

- **Q10 [REF-FOR-001] (Form)**: Composants contrôlés vs non-contrôlés (`ref`) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Contrôlé** : State React = Source de vérité (`value={state}`). Meilleur contrôle, validation temps réel.
  - **Non-contrôlé** : DOM = Source de vérité. On utilise `useRef` pour lire la valeur au submit. Plus performant (moins de renders), code plus proche du HTML natif.
  </details>

- **Q11 [REF-HOO-001] (Hooks)**: Règles des Hooks : Pourquoi ne peut-on pas les conditionner ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Les Hooks ne doivent pas être appelés dans des boucles, conditions ou fonctions imbriquées.
  Car React associe les états à l'ordre d'appel. Si l'ordre change entre deux rendus, React perd le fil et mélange les états.
  </details>

- **Q12 [REF-CSS-005] (CSS)**: `z-index` et Stacking Context : Pourquoi mon élément avec z-index 9999 est-il caché ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  `z-index` ne fonctionne que sur les éléments positionnés (non static).
  De plus, si un parent a un `z-index` ou certaines propriétés CSS (transform, opacity, filter), il crée un nouveau **Stacking Context**. L'enfant 9999 est alors 9999 *à l'intérieur* de ce contexte parent. Si le parent est sous un autre élément, l'enfant le sera aussi, peu importe son z-index.
  </details>

## 3. Questions Avancées / Expert 🌶️
- **Q13 [REF-REACT-013] (React)**: Comment React détecte-t-il les changements ? (Réconciliation, Diffing algorithm, Virtual DOM).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  React maintient une copie virtuelle du DOM (VDOM).
  À chaque mise à jour d'état, il crée un nouvel arbre VDOM, le compare à l'ancien (Diffing), calcule le minimum de changements nécessaires, et applique ces changements au vrai DOM en lot (Batching).
  </details>

- **Q14 [REF-JS-018] (JS)**: Pourquoi `0.1 + 0.2 !== 0.3` en JavaScript ? (Flottants IEEE 754).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Comme la plupart des langages, JS utilise le standard binaire IEEE 754 pour les nombres flottants.
  Certains nombres décimaux (comme 0.1 et 0.2) ont des représentations binaires infinis (périodiques), ce qui cause des erreurs d'arrondi infimes.
  `0.1 + 0.2` donne `0.30000000000000004`.
  Solution: Travailler avec des entiers (centimes) ou des librairies comme `decimal.js`.
  </details>

- **Q15 [REF-REACT-014] (React)**: C'est quoi les "Synthetic Events" ? Pourquoi React ne pas utilise les événements natifs directement (historiquement) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Synthetic Event est un wrapper cross-browser autour de l'événement natif du navigateur.
  Historiquement, cela permettait d'unifier les comportements entre IE, Chrome, Firefox.
  De plus, React utilise la "Délégation d'événement" : il n'attache qu'un seul écouteur à la racine (`root`) au lieu d'en mettre sur chaque bouton, ce qui améliore la performance mémoire.
  </details>

- **Q16 [REF-REACT-015] (React)**: `useLayoutEffect` vs `useEffect` : Différence de timing d'exécution et impact visuel ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `useEffect` : Asynchrone. S'exécute **après** que le navigateur a dessiné l'écran (Paint). Ne bloque pas l'affichage.
  - `useLayoutEffect` : Synchrone. S'exécute **après** le calcul du DOM mais **avant** que le navigateur n'affiche les pixels.
  Usage : `useLayoutEffect` pour mesurer des éléments DOM ou modifier le layout sans "scintillement" visuel.
  </details>

- **Q17 [REF-JS-019] (JS)**: Explique le principe de "Hoisting" (Hissage) pour les variables (`var`, `let`) et les fonctions.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `function` : Entièrement hissée. Utilisable avant déclaration.
  - `var` : Déclaration hissée, mais initialisée à `undefined`.
  - `let/const` : Déclaration hissée mais placée en "Zone Morte Temporelle" (TDZ). Accès avant déclaration = Erreur ReferenceError.
  </details>

- **Q18 [REF-PERF-002] (Perf)**: Tree Shaking : Comment ça fonctionne et quelles sont les conditions pour que ça marche ? (ES Modules static analysis).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est l'élimination du code mort lors du build (Webpack/Vite).
  Condition : Le code doit utiliser **ES Modules** (`import`/`export`) statiques. L'analyseur peut déterminer statiquement quelles fonctions sont importées et utilisées, et supprimer celles qui ne le sont pas.
  Cela ne marche pas bien avec `require()` (dynamique).
  </details>
