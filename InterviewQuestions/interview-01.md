# 🎓 Entretien Blanc - Étudiant 01
**Profil**: Équilibré (Focus Frontend)

## 1. Échauffement (Warm-Up)
- **Q1 [REF-JS-001] (JS)**: Quelle est la différence précise entre `null` et `undefined` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `undefined` signifie qu'une variable a été déclarée mais n'a pas encore de valeur, ou qu'une propriété d'objet n'existe pas. C'est l'absence de valeur *par défaut*.
  - `null` est une assignation intentionnelle pour dire "cette variable ne contient rien". C'est un objet (bug historique de `typeof`).

  **Explication**:
  Utilisez `null` pour remettre à zéro une variable. Laissez `undefined` au système.
  </details>

- **Q2 [REF-WEB-001] (Web)**: Qu'est-ce que le DOM (Document Object Model) exactement ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est une représentation en arbre (Tree) de la structure HTML de la page. Chaque balise devient un objet (Node) manipulable par JavaScript.

  **Explication**:
  C'est l'interface qui permet à JS de modifier le HTML et le CSS dynamiquement (`document.querySelector`...).
  </details>

- **Q3 [REF-JS-002] (JS)**: Explique la différence entre `==` et `===`. Donnes un exemple où `==` est dangereux.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `==` (Loose equality) fait une conversion de type (coercition) avant de comparer.
  - `===` (Strict equality) compare le type ET la valeur.
  Exemple dangereux : `0 == ""` est `true`, `false == 0` est `true`.

  **Explication**:
  Toujours utiliser `===` pour éviter des bugs subtils.
  </details>

- **Q4 [REF-CSS-001] (CSS)**: À quoi sert `box-sizing: border-box` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Cela change le mode de calcul de la taille d'un élément. Avec `border-box`, le `padding` et la `border` sont inclus dans la `width` et la `height`.

  **Explication**:
  Sans ça (mode `content-box` par défaut), si on met `width: 100%` et `padding: 20px`, l'élément déborde de l'écran. C'est la première ligne de CSS à mettre dans tout projet (`* { box-sizing: border-box; }`).
  </details>

## 2. Cœur Technique (Core Technical)
- **Q5 [REF-REACT-001] (React)**: Explique le cycle de vie d'un composant fonctionnel (Mountage/Mise à jour/Démontage) en utilisant `useEffect`.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Mount (Montage)** : `useEffect(() => {}, [])` (Tableau vide).
  - **Update (Mise à jour)** : `useEffect(() => {}, [prop])` (Tableau avec dépendance).
  - **Unmount (Démontage)** : La fonction retournée dans le `useEffect` (`return () => cleanup()`).

  **Explication**:
  C'est l'équivalent moderne de `componentDidMount`, `componentDidUpdate` et `componentWillUnmount`.
  </details>

- **Q6 [REF-REACT-002] (React)**: Pourquoi l'immutabilité est-elle importante dans React ? (Pourquoi ne pas faire `state.value = 5` ?).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  React compare les références des objets (Shallow Compare) pour savoir s'il doit re-rendre ("re-render") le composant. Si on modifie l'objet directement (`state.value = 5`), la référence mémoire de l'objet ne change pas, donc React ne voit pas le changement et ne met pas à jour l'interface.

  **Explication**:
  Il faut toujours créer un nouvel objet/tableau (via `useState`, Spread operator `...`) pour déclencher le rendu.
  </details>

- **Q7 [REF-CSS-002] (CSS)**: Flexbox vs Grid : Dans quel cas utiliser l'un plutôt que l'autre ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Flexbox** est unidimensionnel (soit une ligne, soit une colonne). Idéal pour aligner des items (menus, toolbars).
  - **Grid** est bidimensionnel (lignes ET colonnes en même temps). Idéal pour la mise en page globale (Layout) de la page.

  </details>

- **Q8 [REF-REACT-003] (React)**: À quoi sert la prop `key` dans une liste ? Pourquoi ne pas utiliser l'index du tableau ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  La `key` permet à React d'identifier de façon unique chaque élément d'une liste lors du Diffing.
  Utiliser l'index est dangereux si la liste change (tri, filtre, ajout au début), car les index changent mais pas les composants, ce qui peut causer des bugs d'affichage ou d'état.

  **Explication**:
  Toujours utiliser un ID unique (`item.id`) provenant de la BDD.
  </details>

- **Q9 [REF-WEB-002] (Web)**: Quelle est la différence entre `localStorage`, `sessionStorage` et les `Cookies` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **localStorage** : Persiste indéfiniment (jusqu'à suppression explicite).
  - **sessionStorage** : Persiste uniquement tant que l'onglet est ouvert.
  - **Cookies** : Peut avoir une date d'expiration, et surtout, est envoyé automatiquement au serveur à chaque requête HTTP (contrairement aux Storage).

  </details>

- **Q10 [REF-TOOLS-001] (Git)**: C'est quoi une Pull Request et à quoi ça sert dans une équipe ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est une demande pour fusionner une branche de fonctionnalité (feature branch) vers la branche principale (main/dev).
  Elle sert de point de contrôle pour la **Code Review** : l'équipe relit le code, discute des changements et lance les tests CI avant d'intégrer le code.

  </details>

- **Q11 [REF-REACT-004] (React)**: C'est quoi un "Controlled Component" vs "Uncontrolled Component" ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Controlled** : La valeur de l'input est contrôlée par le State React (`value={state}`). React est la source de vérité.
  - **Uncontrolled** : La valeur est gérée par le DOM (`ref`). On lit la valeur à la demande.

  </details>

- **Q12 [REF-JS-003] (JS)**: Explique `this` dans une fonction classique vs une fonction fléchée.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - Fonction classique (`function`) : `this` dépend de *comment* la fonction est appelée (son contexte d'appel).
  - Fonction fléchée (`=>`) : `this` est lexical. Il capture la valeur de `this` du contexte parent au moment de la création. Il ne change jamais.

  **Explication**:
  C'est pourquoi on utilise les arrow functions dans les callbacks (ex: `onClick`) pour ne pas perdre le `this` du composant/classe.
  </details>

## 3. Questions Avancées / Expert 🌶️
- **Q13 [REF-JS-004] (JS)**: Que retourne `[] + {}` ? Et `{} + []` ? Pourquoi cette différence ? (Coercition).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `[] + {}` -> `"[object Object]"` (Car `[]` devient chaine vide, et `{}` devient `"[object Object]"`).
  - `{} + []` -> `0` (Dans certains terminaux, `{}` est vu comme un bloc vide, donc il reste `+[]` qui vaut 0).

  </details>

- **Q14 [REF-REACT-005] (React)**: Pourquoi ne peut-on pas appeler un Hook à l'intérieur d'une condition `if` ou d'une boucle ? (Fonctionnement interne des Hooks/Listes chaînées : ordre garanti nécessaire).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  React stocke les hooks dans une liste chaînée (Linked List) associée au composant. Il s'appuie sur l'ordre **exact** des appels pour savoir quel état correspond à quel `useState`. Si l'ordre change à cause d'un `if`, tout se décale et l'état se corrompt.

  </details>

- **Q15 [REF-JS-005] (JS)**: Explique le concept de "Closure" (Fermeture) avec un exemple concret (ex: Factory function ou Private variable).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Une closure est une fonction qui "se souvient" de son environnement lexical (scope parent), même lorsque cette fonction est exécutée en dehors de ce scope.

  **Explication**:
  C'est ce qui permet aux fonctions de maintenir un état privé (data hiding) ou de créer des fabriques de fonctions (currying). Chaque fois qu'une fonction est créée, une closure est créée.
  </details>

- **Q16 [REF-REACT-006] (React)**: Comment fonctionne l'algorithme de "Diffing" de React (Reconciliation) pour mettre à jour le DOM efficacement ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  React compare l'ancien Virtual DOM avec le nouveau.
  1. Si le type de l'élément change (`<div>` -> `<span>`), il détruit tout l'arbre et le recrée.
  2. Si les attributs changent, il met à jour seulement les attributs.
  3. Pour les listes, il utilise les `keys` pour détecter les déplacements au lieu de tout recréer.

  </details>

- **Q17 [REF-PERF-001] (Perf)**: Qu'est-ce que le "Repaint" et le "Reflow" dans un navigateur ? Lequel coûte le plus cher ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Reflow** (Layout) : Le navigateur recalcule la position et la taille des éléments. Très coûteux (et bloque le thread).
  - **Repaint** : Le navigateur redessine les pixels (couleur, ombre) sans changer la géométrie. Moins coûteux.

  **Explication**:
  Changer `width` provoque un Reflow. Changer `color` provoque un Repaint.
  </details>

- **Q18 [REF-JS-006] (JS)**: Comment fonctionne l'Event Loop ? (Stack, Web APIs, Task Queue, Microtask Queue).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  1. JS exécute la **Call Stack** (synchrone).
  2. Quand la Stack est vide, il regarde la **Microtask Queue** (Promises) et la vide entièrement.
  3. Ensuite, il prend *une* tâche de la **Macrotask Queue** (setTimeout, Events) et l'exécute.
  4. Répétition.

  </details>
