# 🎓 Entretien Blanc - Étudiant 07
**Profil**: Focus Testing & Qualité (QA)

## 1. Échauffement (Warm-Up)
- **Q1 [REF-TEST-001] (Test)**: C'est quoi un Test Unitaire ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est un test automatisé qui vérifie le bon fonctionnement d'une très petite partie du code (unité), généralement une fonction ou une méthode de classe, de manière isolée des dépendances externes (BDD, API).
  </details>

- **Q2 [REF-JS-021] (JS)**: `const` vs `let` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `const` : Identificateur qui ne peut pas être réaffecté. (Attention, si c'est un objet, on peut modifier ses propriétés, c'est l'assignation qui est constante).
  - `let` : Variable réassignable, portée de bloc.
  </details>

- **Q3 [REF-TEST-002] (Test)**: TDD (Test Driven Development) : C'est quoi ? (Red, Green, Refactor).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Méthode de développement où l'on écrit le test **avant** le code.
  Cycle :
  1. **Red** : Écrire un test qui échoue.
  2. **Green** : Écrire le code minimum pour le faire passer.
  3. **Refactor** : Améliorer le code sans casser le test.
  </details>

- **Q4 [REF-GEN-005] (General)**: C'est quoi un bug ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Un défaut ou une "feature non intentionnelle" dans un logiciel, qui produit un résultat inattendu ou incorrect, ou provoque un plantage. Il résulte souvent d'une erreur de logique, d'une syntaxe incorrecte ou d'un cas limite non géré.
  </details>

## 2. Cœur Technique (Core Technical)
- **Q5 [REF-TEST-003] (Test)**: Jest vs Cypress : Différences d'usage ? (Unitaire/JsDom vs E2E/Real Browser).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Jest** : Test Runner JS. Utilise JSDOM (faux DOM en mémoire). Très rapide. Idéal pour Unitaire et Intégration.
  - **Cypress** : Test Runner E2E. Pilote un vrai navigateur (Chrome). Plus lent mais teste l'application réelle telle vue par l'utilisateur.
  </details>

- **Q6 [REF-OPS-005] (CI)**: À quoi sert l'Intégration Continue (CI) ? Que doit-on y mettre ? (Lint, Build, Test).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  La CI permet de vérifier automatiquement à chaque modification (push) que le code ne casse rien.
  Étapes standards :
  1. **Lint** (Qualité code).
  2. **Build** (Vérif compilation).
  3. **Test** (Unitaires/Integration).
  </details>

- **Q7 [REF-JS-022] (NestJS)**: C'est quoi un DTO (Data Transfer Object) et à quoi ça sert pour la validation ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Un DTO est un objet qui définit la structure des données envoyées sur le réseau.
  En NestJS, combiné avec `class-validator`, il permet de valider automatiquement les entrées API (ex: `@IsEmail`, `@MinLength`) avant même d'arriver au contrôleur.
  </details>

- **Q8 [REF-TEST-004] (Test)**: Qu'est-ce qu'un "Mock" et pourquoi mocker la base de données ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Un Mock est une imitation d'un objet réel qui simule son comportement.
  On mocke la BDD dans les tests unitaires pour :
  1. **Vitesse** (pas d'I/O disque/réseau).
  2. **Déterminisme** (réponse toujours identique, pas dépendante des données présentes en base).
  3. **Isolation** (tester la logique métier, pas la BDD).
  </details>

- **Q9 [REF-QUA-001] (Qualité)**: C'est quoi le "Code Coverage" ? Est-ce qu'un coverage de 100% est l'objectif ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est le pourcentage de lignes de code exécutées par les tests.
  100% n'est pas forcément l'objectif (Rendements décroissants, maintenance lourde). L'objectif est de couvrir les chemins critiques (Business Logic) et les cas d'erreur.
  </details>

- **Q10 [REF-TEST-005] (Test)**: Test d'Intégration vs Test E2E (End-to-End) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Intégration** : Teste l'interaction entre plusieurs modules (ex: Service + Database réelle). Généralement Backend only.
  - **E2E** : Teste tout le système de bout en bout (Frontend + API + DB). Parcours utilisateur complet.
  </details>

- **Q11 [REF-TEST-006] (Test)**: Snapshot Testing : Avantages et risques ? (Fragilité).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Prend une photo (texte) du rendu d'un composant et compare aux runs suivants.
  - **Avantage** : Détecte tout changement UI inattendu.
  - **Risque** : Très fragile. Le moindre changement de CSS/HTML casse le test. Les devs ont tendance à faire "Update Snapshot" sans regarder, rendant le test inutile.
  </details>

- **Q12 [REF-JS-023] (JS)**: TypeScript : `any` vs `unknown`. Lequel choisir et pourquoi ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `any` désactive TypeScript. Permet tout faire. C'est mal.
  - `unknown` est une version sécurisée de `any`. On ne peut rien faire avec une variable `unknown` tant qu'on n'a pas vérifié son type (Narrowing).
  Toujours choisir `unknown`.
  </details>

## 3. Questions Avancées / Expert 🌶️
- **Q13 [REF-TEST-007] (Test)**: Pourquoi 100% de code coverage ne garantit pas zéro bug ? (Parlons de Mutation Testing).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Le coverage dit "Cette ligne a été exécutée". Il ne dit pas "Cette ligne a été vérifiée correctement".
  Je peux avoir 100% de coverage avec des tests sans `expect()`.
  Le **Mutation Testing** modifie le code source (ajoute des bugs artificiels) et vérifie si les tests échouent. C'est la seule vraie métrique de qualité de test.
  </details>

- **Q14 [REF-JS-024] (JS)**: C'est quoi le "Temporal Dead Zone" (TDZ) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est la période entre le début du scope et la ligne où la variable est déclarée (avec `let`/`const`).
  Accéder à la variable dans la TDZ lance une `ReferenceError`, contrairement à `var` (qui renvoie `undefined` grâce au hoisting).
  </details>

- **Q15 [REF-TEST-008] (Test)**: Comment tester une fonction qui dépend de l'heure (`Date.now()`) ou d'un `setTimeout` ? (Fake Timers).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  On ne peut pas attendre 1 heure dans un test unitaire.
  On utilise des **Fake Timers** (Jest). On "fige" le temps, ou on l'avance manuellement (`jest.advanceTimersByTime(3600)`). De même pour `Date.now()`, on mocke l'objet Date pour qu'il retourne une valeur fixe.
  </details>

- **Q16 [REF-TEST-009] (QA)**: Static Analysis (ESLint/SonarQube) vs Dynamic Analysis. Qu'est-ce qu'ils attrapent respectivement ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Static** : Analyse le code sans l'exécuter. Attrape : Syntaxe, style, code mort, bugs potentiels évidents, complexité cyclomatique.
  - **Dynamic** : Analyse le code pendant l'exécution (Tests). Attrape : Erreurs de logique métier, problèmes de performance, bugs de concurrence.
  </details>

- **Q17 [REF-TEST-010] (Test)**: Property Based Testing (fast-check) : C'est quoi ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Au lieu d'écrire des cas de test (`1+1=2`), on définit des propriétés universelles (`addition est commutative`).
  Le framework génère ensuite des milliers d'inputs aléatoires (fuszing) pour essayer de casser la propriété. Excellent pour trouver les Edge Cases.
  </details>

- **Q18 [REF-ARCH-005] (Arch)**: Dependency Inversion Principle (SOLID) : En quoi ça facilite les tests unitaires ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Au lieu que `ServiceA` importe directement `ServiceB` (Dépence forte), il dépend d'une interface `IServiceB`.
  Dans les tests, on peut facilement remplacer la vraie implémentation par un Mock respectant `IServiceB`. Sans DIP, le mocking est douloureux ou impossible.
  </details>
