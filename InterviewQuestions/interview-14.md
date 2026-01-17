# 🎓 Entretien Blanc - Étudiant 14
**Profil**: Frontend Confirmé (Mid-Level)

## 1. Échauffement (Warm-Up)
- **Q1 [REF-CSS-008] (CSS)**: C'est quoi le Responsive Design ? (Media Queries).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Approche visant à créer des sites qui s'adaptent à toutes les tailles d'écran (Mobile, Tablette, Desktop).
  Utilise principalement les **Media Queries** CSS (`@media (max-width: 768px)`), les grilles fluides (%) et les images flexibles.
  </details>

- **Q2 [REF-JS-049] (JS)**: C'est quoi le `this` en JavaScript ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est le contexte d'exécution. Il fait référence à l'objet qui *appelle* la fonction courante. Sa valeur dépend de *comment* la fonction est appelée (Directement, Méthode, Constructeur, Call/Apply).
  </details>

- **Q3 [REF-WEB-016] (Web)**: SASS vs CSS natif ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  SASS est un préprocesseur qui ajoute des super-pouvoirs au CSS : Variables (avant qu'elles soient natives), Nesting (imbrication), Mixins (fonctions), Boucles.
  Il doit être compilé en CSS standard pour être lu par le navigateur.
  </details>

- **Q4 [REF-REACT-022] (React)**: JSX nécessite-t-il React importé (sur les nouvelles versions) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Avant React 17 : OUI, car JSX compilait en `React.createElement`.
  Depuis React 17+ (nouveau JSX transform) : NON, plus besoin d'importer React en haut du fichier (`import React from 'react'`) pour utiliser JSX. Le compilateur injecte automatiquement les fonctions `_jsx` du runtime.
  </details>

## 2. Cœur Technique (Core Technical)
- **Q5 [REF-REACT-023] (React)**: Custom Hooks : Pourquoi en créer ? Donne un exemple (`useWindowSize`, `useAuth`).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Pour partager de la **logique d'état** (Stateful logic) entre plusieurs composants (ce que ne font pas les fonctions utilitaires simples).
  Exemple `useAuth()` : Récupère le user actuel, expose `login/logout`.
  </details>

- **Q6 [REF-STA-002] (State)**: Redux Toolkit (RTK) vs Redux legacy : Qu'est-ce qui a changé ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  RTK simplifie massivement Redux.
  - Plus de switch/case géants (utilisent `createSlice`).
  - Immutabilité gérée sous le capot par Immer (on peut faire `state.value = 1`).
  - Configuration du store en 1 ligne.
  - Redux Thunk inclus par défaut.
  </details>

- **Q7 [REF-WEB-017] (Web)**: LocalStorage vs SessionStorage vs Cookies : Sécurité et persistance ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Cookies** : Stockage faible (4ko), envoyé au serveur. Risque CSRF. Sécurisable via HttpOnly.
  - **LocalStorage** : Stockage 5-10Mo. Persistant. Accessible JS. Risque XSS.
  - **SessionStorage** : Idem LocalStorage mais vidé à la fermeture onglet.
  </details>

- **Q8 [REF-PERF-005] (Perf)**: C'est quoi le "Code Splitting" ? (Dynamic import).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Découper le bundle JS final en plusieurs petits fichiers au lieu d'un seul gros.
  Le navigateur ne télécharge que le code nécessaire à la page actuelle.
  En React : `React.lazy(() => import('./Component'))`.
  </details>

- **Q9 [REF-CSS-009] (CSS)**: CSS-in-JS (Styled-Components) vs Utility classes (Tailwind) : Ton avis technique ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Styled-Components** : Encapsulation parfaite (Scope composant), props dynamiques JS. Meilleur pour Design Systems complexes. Poids JS au runtime.
  - **Tailwind** : Développement très rapide, pas de nommage de classes, fichier CSS final petit (Atomic). HTML verbeux.
  </details>

- **Q10 [REF-AY-001] (A11y)**: Citer 3 règles de base pour l'accessibilité web.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  1. **HTML Sémantique** (Boutons pour les actions, Liens pour la navigation).
  2. **Alt text** sur les images.
  3. **Contraste** suffisant des couleurs et navigation au **Clavier** possible (Focus visible).
  </details>

- **Q11 [REF-REACT-024] (React)**: `Context API` : Problème de performance si le provider change souvent ? (Re-render de tous les consommateurs).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Si la valeur du Provider change, **tous** les composants qui consomment ce contexte (`useContext`) se re-rendent, même si la partie qui les intéresse n'a pas changé.
  C'est pourquoi Context n'est pas idéal pour des états haute-fréquence (ex: Animations).
  </details>

- **Q12 [REF-JS-050] (JS)**: `Optional Chaining` (`?.`) et `Nullish Coalescing` (`??`).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `user?.address?.city` : Retourne `undefined` si user ou address est null, sans planter l'app.
  - `val ?? 'default'` : Retourne 'default' seulement si `val` est `null` ou `undefined` (différent de `||` qui réagit aussi à `0` ou `""`).
  </details>

## 3. Questions Avancées / Expert 🌶️
- **Q13 [REF-REACT-025] (React)**: Pourquoi `useLayoutEffect` diffère de `useEffect` et comment il bloque le rendu visuel ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  `useLayoutEffect` est synchrone. Il s'exécute après la mutation du DOM mais AVANT que le navigateur peigne l'écran (Paint).
  C'est l'endroit pour lire la géométrie du DOM et faire des ajustements visuels sans que l'utilisateur voit de clignotement. Mais ça retarde l'affichage.
  </details>

- **Q14 [REF-JS-051] (JS)**: Event Bubbling vs Capturing : Explique la propagation des événements.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Il y a 3 phases :
  1. **Capture** : Descente de la racine (`html`) vers la cible (`button`).
  2. **Target** : Sur la cible.
  3. **Bubbling** : Remontée de la cible vers la racine.
  Par défaut `addEventListener` écoute en **Bubbling**.
  </details>

- **Q15 [REF-JS-052] (JS)**: Function Generator (`function*`) : C'est quoi et as-tu déjà utilisé ? (Redux-Saga).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Une fonction qui peut être mise en pause (`yield`) et reprise plus tard. Elle retourne un Itérateur.
  Rarement utilisée directement en App, mais base de `async/await` et utilisée dans des libs comme **Redux-Saga** pour gérer des flux asynchrones complexes.
  </details>

- **Q16 [REF-REACT-026] (React)**: Fiber Architecture : De quoi s'agit-il (Time slicing, Priority) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Réécriture du coeur de React (v16). Permet de découper le travail de rendu en petits morceaux (units of work).
  React peut "mettre en pause" le rendu pour laisser la main au navigateur (répondre à un input user) puis reprendre. C'est la base de **Concurrent Mode**.
  </details>

- **Q17 [REF-JS-053] (JS)**: `Object.freeze()` vs `const` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `const` : Empêche la réassignation de la variable (`x = ...`). L'objet lui-même est mutable.
  - `Object.freeze(obj)` : Rend l'objet **Immuable** (impossible d'ajouter/modifier/supprimer des propriétés).
  Note : C'est "shallow" (les objets imbriqués ne sont pas gelés par défaut).
  </details>

- **Q18 [REF-WEB-018] (Web)**: Service Workers : À quoi ça sert ? (PWA, Cache offline).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Script qui tourne en arrière-plan du navigateur, séparé de la page web.
  Capacités : Intercepter les requêtes réseau (Proxy), mettre en Cache pour le mode Hors-ligne (PWA), Push Notifications, Background Sync.
  </details>
