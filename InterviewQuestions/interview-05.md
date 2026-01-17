# 🎓 Entretien Blanc - Étudiant 05
**Profil**: Backend & Ops Node.js

## 1. Échauffement (Warm-Up)
- **Q1 [REF-LIN-001] (Linux)**: Quelle commande utilises-tu pour lister les fichiers (`ls`) et chercher dans un fichier (`grep`) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `ls -la` : Lister tous les fichiers (avec détails et fichiers cachés).
  - `grep "text" file` : Chercher une chaine. `grep -r "text" .` pour chercher récursivement dans le dossier.
  </details>

- **Q2 [REF-NODE-007] (Node)**: À quoi sert le fichier `package.json` vs `package-lock.json` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `package.json` : Manifeste du projet (scripts, métadonnées) et liste des dépendances désirées (ex: `^1.0.0` => version compatible 1.0.0).
  - `package-lock.json` : Arbre exact des versions installées (ex: `1.0.4`). Garantit la reproductibilité.
  </details>

- **Q3 [REF-ENV-001] (Env)**: Pourquoi utilise-t-on des variables d'environnement (`.env`) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Pour sortir la configuration du code source.
  1. **Sécurité** : Ne pas commiter les secrets (API Keys, DB password) sur Git.
  2. **Flexibilité** : Changer de config entre Dev, Staging et Prod sans changer le code.
  </details>

- **Q4 [REF-HTT-001] (HTTP)**: C'est quoi un code 502 Bad Gateway ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Cela signifie que le serveur agit comme une passerelle (ex: Nginx, Load Balancer) et a reçu une réponse invalide du serveur en amont (ex: ton application Node.js a crashé ou ne répond pas).
  </details>

## 2. Cœur Technique (Core Technical)
- **Q5 [REF-EXP-001] (Express)**: Comment gérer les erreurs globalement dans Express ? (Le middleware magique à 4 arguments).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  En définissant un middleware spécial avec **4 arguments** : `(err, req, res, next)`.
  Express reconnaît la signature à 4 arguments comme un Error Handler. Il doit être défini en tout dernier, après toutes les routes.

  **Explication**:
  Si on appelle `next(erreur)` n'importe où, Express saute tous les middlewares standards et va directement au premier Error Handler.
  </details>

- **Q6 [REF-OPS-002] (Docker)**: C'est quoi la différence entre une Image et un Conteneur ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Image** : Le plan de construction (le moule), inerte, lecture seule. (ex: la classe).
  - **Conteneur** : Une instance en cours d'exécution de l'image. (ex: l'objet).
  </details>

- **Q7 [REF-DB-004] (DB)**: C'est quoi une Clé Primaire (PK) et une Clé Étrangère (FK) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **PK** : Identifiant unique d'une ligne dans une table (ex: ID).
  - **FK** : Une référence vers la PK d'une autre table, créant une relation.
  </details>

- **Q8 [REF-OPS-003] (DevOps)**: Explique le principe d'un Pipeline CI/CD.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **CI (Continuous Integration)** : À chaque push, on lance automatiquement Build + Tests.
  - **CD (Continuous Deployment)** : Si la CI passe, on déploie automatiquement le code en production (ou staging).
  But : Automatiser, détecter les bugs tôt, livrer vite.
  </details>

- **Q9 [REF-ARCH-003] (Arch)**: Quels sont les avantages et inconvénients des Microservices par rapport au Monolithe ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Avantages** : Scalabilité indépendante, liberté technologique par service, découplage des équipes.
  - **Inconvénients** : Complexité opérationnelle énorme (réseau, déploiement), latence réseau, consistance des données difficile (pas de transaction globale).
  </details>

- **Q10 [REF-DB-005] (DB)**: C'est quoi une "Transaction" en base de données ? (ACID).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Un groupe d'opérations qui doivent s'exécuter comme une seule unité atomique. Soit tout réussit (Commit), soit tout échoue (Rollback).
  </details>

- **Q11 [REF-NODE-008] (Node)**: `process.nextTick()` vs `setImmediate()` : Quelle est la priorité ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `process.nextTick()` est **prioritaire**. Il s'exécute immédiatement après l'opération courante, *avant* de repasser à l'Event Loop.
  - `setImmediate()` s'exécute au tour suivant de la boucle (phase Check).
  (Note: les noms sont trompeurs, nextTick est plus immédiat que setImmediate).
  </details>

- **Q12 [REF-SEC-005] (Security)**: CORS : Est-ce une sécurité côté serveur ou navigateur ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est une sécurité **Navigateur**.
  Le serveur peut interdire l'accès, mais c'est le navigateur qui respecte cet interdit en bloquant la réponse JS si les headers ne sont pas bons. L'appel réseau, lui, a souvent lieu (en tout cas la requête OPTIONS).
  </details>

## 3. Questions Avancées / Expert 🌶️
- **Q13 [REF-NODE-009] (Node)**: Explique la "Backpressure" dans les Streams Node.js. Que se passe-t-il si on lit plus vite qu'on écrit ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Si le Readable Stream fournit des données plus vite que le Writable Stream ne peut les consommer, la mémoire tampon (buffer) se remplit.
  La Backpressure est le mécanisme qui dit au Readable Stream de "faire pause" le temps que le Writable se vide, pour éviter de crasher la mémoire RAM (OOM).
  </details>

- **Q14 [REF-SEC-006] (Sec)**: Comment protéger une API contre les attaques Brute Force ? (Rate Limiting, Captcha, Account Lockout).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  1. **Rate Limiting** : Limiter le nombre de requêtes par IP (ex: 10 req/min). (e.g., `express-rate-limit`).
  2. **Account Lockout** : Bloquer le compte après 5 échecs.
  3. **Captcha** : Vérifier l'humain.
  </details>

- **Q15 [REF-NODE-010] (Node)**: Le module `cluster` vs `worker_threads` : Quand utiliser quoi ? (Scaling CPU vs Tâches CPU-intensive).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Cluster** : Clone l'instance Node complète (Process). Utile pour utiliser tous les coeurs CPU pour servir des requêtes HTTP (Scaling horizontal sur une machine).
  - **Worker Threads** : Threads légers partageant la mémoire. Utile pour déporter une tâche lourde (calcul crypto, compression) sans bloquer le thread principal.
  </details>

- **Q16 [REF-DB-006] (DB)**: Indexation : B-Tree vs Hash Index. Quand utiliser l'un ou l'autre ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **B-Tree** (Défaut) : Bon pour égalité (`=`) ET plages (`>`, `<`). Données triées.
  - **Hash** : Excellent pour égalité stricte (`=`), très rapide O(1). Inutile pour les plages (`>`), car le hash détruit l'ordre.
  </details>

- **Q17 [REF-OPS-004] (Ops)**: Blue-Green Deployment vs Canary Deployment ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Blue-Green** : On a 2 environnements complets (Bleu=Prod, Vert=Nouveau). On déploie sur Vert. On teste. On bascule le routeur de Bleu vers Vert instantanément. (Rollback facile, mais coûte cher en infra).
  - **Canary** : On envoie progressivement une petite partie du trafic (5%, 10%...) vers la nouvelle version. Si pas d'erreurs, on augmente. (Moins de risques, complexe à mettre en place).
  </details>

- **Q18 [REF-NODE-011] (Node)**: Comment debugger une fuite mémoire (Memory Leak) en Node ? (Heap Snapshots, Chrome DevTools).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  On lance Node avec le flag `--inspect`. On se connecte avec Chrome DevTools.
  On prend un "Heap Snapshot" (photo mémoire) au début, puis un autre après avoir stressé l'application. On compare les deux pour voir quels objets s'accumulent et ne sont pas nettoyés par le GC.
  </details>
