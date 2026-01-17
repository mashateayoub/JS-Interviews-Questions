# 🎓 Entretien Blanc - Étudiant 10
**Profil**: Performance & Optimisation

## 1. Échauffement (Warm-Up)
- **Q1 [REF-WEB-006] (Web)**: C'est quoi le cache navigateur ? (304 Not Modified).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Le navigateur stocke des ressources (CSS, Images) localement.
  Lors de la requête suivante, il demande au serveur "Est-ce que ça a changé ?". Si non, serveur répond `304 Not Modified` (sans corps), et le navigateur utilise sa copie locale. Économise bande passante.
  </details>

- **Q2 [REF-JS-030] (JS)**: Explique `async` / `await` simplement.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est du sucre syntaxique autour des Promises.
  `async` transforme une fonction pour qu'elle retourne toujours une Promise.
  `await` "met en pause" l'exécution de la fonction jusqu'à ce que la Promise soit résolue.
  Rend le code asynchrone lisible comme du code synchrone.
  </details>

- **Q3 [REF-PERF-003] (Perf)**: C'est quoi la "Latence" ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Le temps de délai entre l'envoi d'une requête et le début de la réception de la réponse. (Ping).
  </details>

- **Q4 [REF-GEN-008] (General)**: Minification de code fichier : C'est quoi ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Supprimer tous les caractères inutiles (espaces, commentaires, sauts de ligne) et raccourcir les noms de variables pour réduire la taille du fichier à télécharger.
  </details>

## 2. Cœur Technique (Core Technical)
- **Q5 [REF-REACT-016] (React)**: C'est quoi `React.memo` et quand NE PAS l'utiliser ? (Coût de comparaison vs Rendu).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est un HOC qui mémorise le rendu d'un composant si ses props ne changent pas.
  **Ne pas l'utiliser** partout : La comparaison des props a un coût CPU. Si le composant se re-rend de toute façon souvent (props changent tout le temps) ou s'il est très léger, `memo` est une perte de performance nette.
  </details>

- **Q6 [REF-NODE-014] (Node)**: Comment debugger une fuite mémoire (Memory Leak) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Avec Chrome DevTools (`node --inspect`) et l'onglet Memory.
  On prend des **Allocation Timelines** ou des **Heap Snapshots**. On observe les objets qui ne sont jamais Garbage Collected (souvent des Listeners ou des caches globaux qui grossissent).
  </details>

- **Q7 [REF-DB-016] (DB)**: `SELECT *` est-il dangereux pour la performance ? Pourquoi ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Oui.
  1. Transfère plus de données réseau que nécessaire (Bande passante).
  2. Empêche souvent l'utilisation des "Covering Index" (où toutes les données nécessaires sont dans l'index, évitant de lire la table).
  3. Augmente la charge mémoire de l'application.
  </details>

- **Q8 [REF-WEB-007] (Web)**: Lazy Loading des images et des composants : Avantages ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Ne charger les ressources que lorsque l'utilisateur en a besoin (quand elles entrent dans le viewport).
  Réduit considérablement le temps de chargement initial (Time to Interactive) et la consommation de données.
  </details>

- **Q9 [REF-ALGO-001] (Algorithmique)**: Complexité O(n) vs O(1) : Exemple concret (Tableau vs Map).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **O(n)** : Le temps augmente linéairement avec données. `Array.find` (doit scanner le tableau).
  - **O(1)** : Temps constant instantané. `Map.get(key)` ou `Object[key]` (accès direct par hash).
  </details>

- **Q10 [REF-WEB-008] (Net)**: CDN (Content Delivery Network) : Pourquoi ça accélère le site ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Réseau de serveurs distribués géographiquement. L'utilisateur télécharge les fichiers statiques (images, JS) depuis le serveur le plus proche de chez lui physique (Edge), réduisant la latence.
  </details>

- **Q11 [REF-WEB-009] (Web)**: C'est quoi le "Throttle" et le "Debounce" ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Techniques pour limiter la fréquence d'exécution d'une fonction (ex: onScroll, onResize).
  - **Debounce**: "N'exécute que quand ça s'arrête de bouger" (ex: recherche auto).
  - **Throttle**: "N'exécute qu'une fois toutes les X ms max" (ex: scroll infini).
  </details>

- **Q12 [REF-DB-017] (DB)**: Index Scan vs Full Table Scan ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Full Table Scan** : La base lit TOUTES les lignes une par une. Lent.
  - **Index Scan** : La base utilise l'arbre d'index pour sauter directement aux bonnes lignes. Rapide.
  </details>

## 3. Questions Avancées / Expert 🌶️
- **Q13 [REF-WEB-010] (Web)**: Critical Rendering Path : Qu'est-ce qui bloque le rendu (Render Blocking) dans le `<head>` ? (CSS, JS synchrone).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Le navigateur ne peut pas afficher la page tant qu'il n'a pas construit le DOM et le CSSOM.
  - **CSS** est bloquant par défaut.
  - **JS** (`<script>`) est bloquant sauf si `defer` ou `async`.
  Il faut minimiser cela pour afficher le contenu vite.
  </details>

- **Q14 [REF-JS-031] (JS)**: Pourquoi `JSON.parse(grosseString)` est-il souvent plus rapide au chargement qu'un littéral objet géant dans le code JS ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Le parser JS est plus efficace pour scanner une simple chaîne de caractères (JSON) que pour parser (Tokenizer/AST) une structure complexe de code litéral Objet JS. C'est une optimisation connue de V8.
  </details>

- **Q15 [REF-REACT-017] (React)**: "Virtualisation" de liste (react-window) : Comment ça marche pour afficher 100 000 items ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Au lieu de créer 100 000 noeuds DOM (ce qui tue le navigateur), on ne rend que les 10 ou 20 éléments visibles à l'écran. Quand on scrolle, on remplace le contenu de ces mêmes noeuds avec les nouvelles données et on ajuste la position (transform). Le DOM reste petit.
  </details>

- **Q16 [REF-PERF-004] (Perf)**: Web Vitals : LCP (Largest Contentful Paint), FID, CLS. C'est quoi ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Métriques Google pour l'UX :
  - **LCP** : Vitesse chargement (quand le gros bloc principal s'affiche).
  - **FID** (ou INP) : Réactivité (délais au clic).
  - **CLS** : Stabilité visuelle (est-ce que ça bouge tout seul ?).
  </details>

- **Q17 [REF-NODE-015] (Node)**: Comment Profiler une application Node ? (Flamegraph).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Utiliser un profiler CPU (comme 0x ou nsolid ou --prof) pour générer un Flamegraph.
  C'est un graphique qui montre quelles fonctions consomment le plus de temps CPU (largeur des barres) et la pile d'appel (hauteur).
  </details>

- **Q18 [REF-JS-032] (JS)**: Hidden Classes (V8 engine) : Comment l'optimisation des objets fonctionne ? (Pourquoi ne pas ajouter des propriétés dynamiquement).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  V8 crée des classes cachées (Shapes) pour les objets. Si tous les objets ont les mêmes propriétés dans le même ordre, V8 utilise du code machine optimisé. Si on ajoute une propriété après coup (`obj.newProp = 1`), on casse la forme, V8 désoptimise et revient à un mode dictionnaire lent.
  </details>
