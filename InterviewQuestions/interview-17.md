# 🎓 Entretien Blanc - Étudiant 17
**Profil**: Algo & Logique (CS Focus)

## 1. Échauffement (Warm-Up)
- **Q1 [REF-ALGO-002] (Algo)**: Complexité O(n) vs O(n^2) : Lequel est le meilleur ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  O(n) (Linéaire) est bien meilleur que O(n^2) (Quadratique).
  Pour n=1000 :
  O(n) = 1.000 opérations.
  O(n^2) = 1.000.000 opérations.
  </details>

- **Q2 [REF-JS-059] (JS)**: Comment trier un tableau de nombres ? Pourquoi `sort()` simple ne marche pas ? (`sort((a,b) => a-b)`).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  `[10, 2, 5].sort()` donne `[10, 2, 5]` (Tri alphabétique/ASCII par défaut : "1" arrive avant "2").
  Il faut fournir une fonction de comparaison : `arr.sort((a, b) => a - b)`.
  </details>

- **Q3 [REF-DATA-007] (Data)**: Stack vs Queue (Pile vs File) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Stack** (LIFO : Last In First Out) : Pile d'assiettes. `push`/`pop`. Utilisé pour la Call Stack, Undo/Redo.
  - **Queue** (FIFO : First In First Out) : File d'attente. `enqueue`/`dequeue`. Utilisé pour la Task Queue de l'Event Loop, Buffer printer.
  </details>

- **Q4 [REF-GEN-014] (General)**: ASCII vs Unicode ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **ASCII** : 7 bits, 128 caractères. Uniquement anglais basique.
  - **Unicode** : Standard universel couvrant tous les caractères et emojis de la planète. (UTF-8 est l'encodage le plus courant, utilisant 1 à 4 octets par caractère).
  </details>

## 2. Cœur Technique (Core Technical)
- **Q5 [REF-DB-026] (DB)**: Index B-Tree : Comment ça marche conceptuellement ? (Arbre équilibré).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est un arbre de recherche équilibré et trié.
  La racine pointe vers des noeuds intermédiaires, qui pointent vers des feuilles.
  Pour trouver "42", on compare : "42 est plus grand que 20? Droite. Plus petit que 50? Gauche."
  Permet de trouver n'importe quelle donnée en un nombre d'étapes logarithmique (hauteur de l'arbre très faible).
  </details>

- **Q6 [REF-NODE-025] (Node)**: Buffer et allocation mémoire : C'est quoi un Buffer ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  En JS, les Strings sont immutables.
  Un **Buffer** est une zone de mémoire brute (binaire) de taille fixe allouée hors du tas V8 (C++).
  Il permet de manipuler directement des flux de données (Streams) comme des fichiers ou des paquets réseaux sans surcoût de conversion en String UTF-8.
  </details>

- **Q7 [REF-JS-060] (JS)**: `Set` vs `Array` pour vérifier l'unicité ou l'existence d'un item ? (O(1) vs O(n)).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Set.has(item)** : O(1). Instantané (Hash lookup).
  - **Array.includes(item)** : O(n). Doit parcourir tout le tableau.
  Pour des gros volumes (>1000), toujours utiliser `Set` pour la recherche.
  </details>

- **Q8 [REF-ALGO-003] (Algo)**: Recherche binaire (Dichotomie) : Condition préalable ? (Tableau trié).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Le tableau DOIT être **trié**.
  Sinon, on ne peut pas savoir si l'élément cherché est "avant" ou "après" le pivot.
  Complexité O(log n).
  </details>

- **Q9 [REF-JS-061] (JS)**: Map vs Object : Clés possibles ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Object** : Les clés sont forcément des Strings ou Symbols. L'ordre n'était historiquement pas garanti (maintenant insertion order sauf nombres).
  - **Map** : Les clés peuvent être de **n'importe quel type** (Object, Function, Number).
  </details>

- **Q10 [REF-GRA-001] (Graph)**: BFS (Largeur) vs DFS (Profondeur) pour parcourir un arbre ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **BFS (Breadth-First)** : Visite niveau par niveau (les voisins, puis les voisins des voisins). Utilise une **Queue**. Idéal pour le chemin le plus court (GPS).
  - **DFS (Depth-First)** : Visite une branche jusqu'au fond avant de remonter. Utilise une **Stack** (ou Récursion). Idéal pour solving de maze, topologie.
  </details>

- **Q11 [REF-ALGO-004] (Algo)**: Table de Hashage : Comment gérer les collisions ? (Chaining, Open Addressing).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Quand 2 clés ont le même Hash :
  1. **Chaining (Chaînage)** : Chaque case du tableau contient une Liste Chaînée. On ajoute l'élément à la suite.
  2. **Open Addressing** : On cherche la prochaine case vide dans le tableau.
  </details>

- **Q12 [REF-JS-062] (JS)**: `Array.prototype.reduce` : A quoi ça sert ? Exemple.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Sert à réduire une liste à une seule valeur (somme, objet, moyenne).
  Ex: `arr.reduce((acc, val) => acc + val, 0)` calcule la somme.
  C'est le couteau suisse des tableaux mais souvent moins lisible qu'une boucle `for`.
  </details>

## 3. Questions Avancées / Expert 🌶️
- **Q13 [REF-JS-063] (JS)**: Récursion vs Boucle : Quel est le risque de la récursion en JS ? (Stack Overflow, pas de TCO par défaut).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Chaque appel récursif ajoute une frame dans la Call Stack.
  Comme JS (V8) n'implémente pas l'optimisation TCO (Tail Call Optimization) standard, trop de récursions (>10 000) font exploser la pile : **Maximum call stack size exceeded**.
  </details>

- **Q14 [REF-ALGO-005] (Algo)**: Le Problème du "Voyageur de Commerce" : Pourquoi est-il célèbre ? (NP-Complet).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est un problème d'optimisation (visiter N villes par le chemin le plus court).
  Il est **NP-Hard**. Le temps de calcul explose factoriellement avec N. Aucun algorithme ne peut le résoudre parfaitement en temps raisonnable pour N grand. On doit utiliser des heuristiques (approximations).
  </details>

- **Q15 [REF-JS-064] (JS)**: Comment JavaScript gère-t-il les grands nombres ? (`BigInt` vs `Number`).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  `Number` utilise des flottants 64 bits (limite de précision sûre `2^53 - 1`).
  Pour dépasser cette limite, il faut utiliser le type primitif `BigInt` (suffixe `n`, ex: `1234567890123456789n`).
  Attention: On ne peut pas mixer BigInt et Number (erreur Type).
  </details>

- **Q16 [REF-DATA-008] (Data)**: Bloom Filter : C'est quoi ? (Probabiliste : Peut dire "Peut-être présent" ou "Sûrement absent").
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Structure de donnée ultra-compacte en mémoire pour tester l'appartenance à un ensemble.
  Si Bloom dit "Non", l'élément n'est **sûrement pas** là.
  Si Bloom dit "Oui", l'élément est **peut-être** là (Faux Positif possible).
  Usage : Vérifier si une URL est malveillante avant de faire une requête DB coûteuse.
  </details>

- **Q17 [REF-JS-065] (JS)**: Implémentation interne des Arrays dans V8 : Sont-ils toujours contigus en mémoire ? (Non, Holey vs Packed).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Non.
  Un **Packed Array** `[1,2,3]` est contigu (rapide, comme en C).
  Un **Holey Array** `[1, , 3]` (avec trous) est stocké comme un dictionnaire (Hash Map), beaucoup plus lent à l'accès.
  Il faut éviter de créer des trous (`new Array(3)`) pour la perf.
  </details>

- **Q18 [REF-ALGO-006] (Algo)**: Algorithmes de tri : QuickSort vs MergeSort. Stabilité et complexité ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Les deux sont O(n log n).
  - **QuickSort** : Souvent plus rapide en moyenne (cache CPU), mais O(n^2) pire cas. Non stable (l'ordre des égaux n'est pas garanti).
  - **MergeSort** : O(n log n) garanti. Stable. Mais utilise O(n) mémoire supplémentaire. (Array.sort de V8 utilise Timsort, un hybride Merge/Insertion).
  </details>
