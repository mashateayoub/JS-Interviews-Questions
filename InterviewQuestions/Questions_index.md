# 📚 Index Centralisé des Questions d'Entretien

Ce fichier référence toutes les questions présentes dans les 25 entretiens blancs.

## ALGO
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-ALGO-001** | Complexité O(n) vs O(1) : Exemple concret (Tableau vs Map). | [interview-10.md](interview-10.md) |
| **REF-ALGO-002** | Complexité O(n) vs O(n^2) : Lequel est le meilleur ? | [interview-17.md](interview-17.md) |
| **REF-ALGO-003** | Recherche binaire (Dichotomie) : Condition préalable ? (Tableau trié). | [interview-17.md](interview-17.md) |
| **REF-ALGO-004** | Table de Hashage : Comment gérer les collisions ? (Chaining, Open Addressing). | [interview-17.md](interview-17.md) |
| **REF-ALGO-005** | Le Problème du "Voyageur de Commerce" : Pourquoi est-il célèbre ? (NP-Complet). | [interview-17.md](interview-17.md) |
| **REF-ALGO-006** | Algorithmes de tri : QuickSort vs MergeSort. Stabilité et complexité ? | [interview-17.md](interview-17.md) |
| **REF-ALGO-007** | Consistent Hashing : Pourquoi l'utiliser pour un Load Balancer ou du Sharding ? (Répartition stable lors d'ajout/retrait de noeud). | [interview-22.md](interview-22.md) |
| **REF-ALGO-008** | Complexité P vs NP ? (En une phrase). | [interview-25.md](interview-25.md) |
| **REF-ALGO-009** | C'est quoi une Table de Hashage ? | [interview-25.md](interview-25.md) |
| **REF-ALGO-010** | Arbres Rouges-Noirs (Red-Black Trees) : Pourquoi sont-ils utilisés dans les Maps de nombreux langages ? (Équilibrage). | [interview-25.md](interview-25.md) |

## API
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-API-001** | C'est quoi un Middleware dans Express/NestJS ? Donne un exemple concret (Logger, Auth). | [interview-02.md](interview-02.md) |
| **REF-API-002** | C'est quoi une API REST ? Quelles sont les contraintes ? (Stateless, Cacheable...). | [interview-02.md](interview-02.md) |
| **REF-API-003** | GraphQL vs REST : Avantages et inconvénients ? | [interview-08.md](interview-08.md) |
| **REF-API-004** | C'est quoi un endpoint ? | [interview-13.md](interview-13.md) |
| **REF-API-005** | Idempotence d'une requête HTTP (PUT vs POST). | [interview-13.md](interview-13.md) |
| **REF-API-006** | WebSockets vs REST pour une application de Chat temps réel ? AV/Inconvénients. | [interview-16.md](interview-16.md) |
| **REF-API-007** | C'est quoi un Endpoint ? | [interview-20.md](interview-20.md) |
| **REF-API-008** | gRPC vs REST vs GraphQL pour des microservices internes ? | [interview-22.md](interview-22.md) |

## ARCH
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-ARCH-001** | ACID dans les bases de données SQL. Que signifie chaque lettre ? | [interview-02.md](interview-02.md) |
| **REF-ARCH-002** | Dans une architecture Microservices, comment gérer la consistance des données entre deux services ? (Saga Pattern, 2PC, Eventual Consistency). | [interview-03.md](interview-03.md) |
| **REF-ARCH-003** | Quels sont les avantages et inconvénients des Microservices par rapport au Monolithe ? | [interview-05.md](interview-05.md) |
| **REF-ARCH-004** | Event Sourcing : Au lieu de stocker l'état actuel, on stocke les événements. Pourquoi ? | [interview-06.md](interview-06.md) |
| **REF-ARCH-005** | Dependency Inversion Principle (SOLID) : En quoi ça facilite les tests unitaires ? | [interview-07.md](interview-07.md) |
| **REF-ARCH-006** | Architecture Monolithe vs Microservices ? | [interview-08.md](interview-08.md) |
| **REF-ARCH-007** | C'est quoi un "Serveur" ? | [interview-08.md](interview-08.md) |
| **REF-ARCH-008** | C'est quoi une API Gateway ? (Routing, Rate Limiting, Auth). | [interview-08.md](interview-08.md) |
| **REF-ARCH-009** | Le pattern Saga pour les ventes distribuées (Comment gérer un rollback si le paiement passe mais pas le stock ?). | [interview-08.md](interview-08.md) |
| **REF-ARCH-010** | C'est quoi le "Circuit Breaker" pattern et pourquoi est-il vital en microservices ? | [interview-08.md](interview-08.md) |
| **REF-ARCH-011** | Event Driven Architecture : Idempotence des messages. Comment s'assurer qu'un message n'est pas traité deux fois ? | [interview-08.md](interview-08.md) |
| **REF-ARCH-012** | Le problème des "Two Generals" (Consensus impossible sur un canal non fiable). | [interview-08.md](interview-08.md) |
| **REF-ARCH-013** | C'est quoi la "Clean Architecture" ou l'architecture en couches ? | [interview-13.md](interview-13.md) |
| **REF-ARCH-014** | C'est quoi un "Reverse Proxy" (Nginx) et pourquoi en mettre un devant Node.js ? | [interview-13.md](interview-13.md) |
| **REF-ARCH-015** | Différence entre SSR (Server Side Rendering) et SSG (Static Site Generation) ? | [interview-15.md](interview-15.md) |
| **REF-ARCH-016** | Monolithe Distribué : Pourquoi est-ce le pire des deux mondes ? | [interview-15.md](interview-15.md) |
| **REF-ARCH-017** | Event Sourcing : C'est quoi le concept ? Rejouer les événements pour reconstruire l'état. | [interview-15.md](interview-15.md) |
| **REF-ARCH-018** | Domain Driven Design (DDD) : C'est quoi un "Aggregate" et une "Bounded Context" ? | [interview-15.md](interview-15.md) |
| **REF-ARCH-019** | Component Lifecycle (Vue `mounted` vs React `useEffect`). | [interview-21.md](interview-21.md) |
| **REF-ARCH-020** | Micro-frontends : Avantages et complexité ? (Isolation, Indépendance équipes vs Performance, Consistance). | [interview-21.md](interview-21.md) |
| **REF-ARCH-021** | Le théorème CAP ? (Consistency, Availability, Partition tolerance). | [interview-22.md](interview-22.md) |
| **REF-ARCH-022** | Load Balancer : À quoi ça sert ? | [interview-22.md](interview-22.md) |
| **REF-ARCH-023** | Event Sourcing : Le principe ? (Stocker les faits, pas l'état actuel). | [interview-22.md](interview-22.md) |
| **REF-ARCH-024** | Le problème de l'horloge système dans les systèmes distribués (NTP drift) : Peut-on s'y fier pour l'ordre des événements ? | [interview-22.md](interview-22.md) |
| **REF-ARCH-025** | "Split Brain" dans un cluster : C'est quoi et comment l'éviter ? (Quorum). | [interview-22.md](interview-22.md) |
| **REF-ARCH-026** | Idempotence dans un système distribué. Pourquoi c'est critique ? | [interview-22.md](interview-22.md) |
| **REF-ARCH-027** | Monolithe modulaire vs Microservices dès le jour 1 ? | [interview-23.md](interview-23.md) |
| **REF-ARCH-028** | Serverless Cold Starts : Est-ce un problème business réel ? | [interview-23.md](interview-23.md) |
| **REF-ARCH-029** | Multi-Tenant Database : Schema per tenant vs Column `tenant_id` ? Avantages/Inconvénients. | [interview-23.md](interview-23.md) |
| **REF-ARCH-030** | Pattern "Strangler Fig" pour remplacer un vieux système ? | [interview-24.md](interview-24.md) |
| **REF-ARCH-031** | Anti-patterns classiques : God Object, Spaghetti Code, Lava Flow. | [interview-24.md](interview-24.md) |
| **REF-ARCH-032** | Clean Architecture vs Onion Architecture ? | [interview-25.md](interview-25.md) |

## AY
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-AY-001** | Citer 3 règles de base pour l'accessibilité web. | [interview-14.md](interview-14.md) |

## CODE
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-CODE-001** | DRY (Don't Repeat Yourself) ? | [interview-24.md](interview-24.md) |
| **REF-CODE-002** | KISS (Keep It Simple Stupid) ? | [interview-24.md](interview-24.md) |
| **REF-CODE-003** | YAGNI (You Ain't Gonna Need It) ? | [interview-24.md](interview-24.md) |
| **REF-CODE-004** | SOLID (Juste les lettres) ? | [interview-24.md](interview-24.md) |
| **REF-CODE-005** | Composition vs Héritage ? | [interview-24.md](interview-24.md) |
| **REF-CODE-006** | Inversion de Contrôle (IoC) ? | [interview-24.md](interview-24.md) |

## COM
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-COM-001** | JIT (Just-In-Time) compilation dans V8 : Hot functions, Deoptimization. Comment ça marche ? | [interview-25.md](interview-25.md) |

## CSS
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-CSS-001** | À quoi sert `box-sizing: border-box` ? | [interview-01.md](interview-01.md) |
| **REF-CSS-002** | Flexbox vs Grid : Dans quel cas utiliser l'un plutôt que l'autre ? | [interview-01.md](interview-01.md) |
| **REF-CSS-003** | Explique le "Box Model" (Marge, Bordure, Padding, Contenu). | [interview-04.md](interview-04.md) |
| **REF-CSS-004** | Comment sélectionner tous les éléments directs enfants (`>`) ? | [interview-04.md](interview-04.md) |
| **REF-CSS-005** | `z-index` et Stacking Context : Pourquoi mon élément avec z-index 9999 est-il caché ? | [interview-04.md](interview-04.md) |
| **REF-CSS-006** | Comment centrer une div horizontalement et verticalement ? (Flexbox). | [interview-11.md](interview-11.md) |
| **REF-CSS-007** | `position: absolute` vs `relative` ? | [interview-12.md](interview-12.md) |
| **REF-CSS-008** | C'est quoi le Responsive Design ? (Media Queries). | [interview-14.md](interview-14.md) |
| **REF-CSS-009** | CSS-in-JS (Styled-Components) vs Utility classes (Tailwind) : Ton avis technique ? | [interview-14.md](interview-14.md) |
| **REF-CSS-010** | Différence entre `rem`, `em` et `px` ? Lequel utiliser pour l'accessibilité ? | [interview-19.md](interview-19.md) |
| **REF-CSS-011** | C'est quoi `z-index` ? | [interview-19.md](interview-19.md) |
| **REF-CSS-012** | Les variables CSS (Custom Properties) : `--main-color`. Avantage sur SASS variables ? (Runtime update). | [interview-19.md](interview-19.md) |
| **REF-CSS-013** | Flexbox : `justify-content` vs `align-items`. | [interview-19.md](interview-19.md) |
| **REF-CSS-014** | Le "Z-index wars" et le Stacking Context : Pourquoi mon z-index 9999 ne passe pas au dessus ? | [interview-19.md](interview-19.md) |
| **REF-CSS-015** | CSS Grid vs Flexbox : Différence fondamentale (2D vs 1D). | [interview-19.md](interview-19.md) |

## DATA
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-DATA-001** | C'est quoi le format JSON ? | [interview-06.md](interview-06.md) |
| **REF-DATA-002** | Normalisation vs Dénormalisation : Quand choisir quoi ? (Write-heavy vs Read-heavy). | [interview-06.md](interview-06.md) |
| **REF-DATA-003** | ETL (Extract Transform Load) : C'est quoi ? | [interview-06.md](interview-06.md) |
| **REF-DATA-004** | Columnar Database (ex: Cassandra/ClickHouse) vs Row-based Database (Postgres). Pour quel usage ? (Analytics vs Transactionnel). | [interview-06.md](interview-06.md) |
| **REF-DATA-005** | Database par Service ou Database partagée en microservices ? (Anti-pattern DB partagée). | [interview-08.md](interview-08.md) |
| **REF-DATA-006** | ACID vs BASE (NoSQL) ? | [interview-15.md](interview-15.md) |
| **REF-DATA-007** | Stack vs Queue (Pile vs File) ? | [interview-17.md](interview-17.md) |
| **REF-DATA-008** | Bloom Filter : C'est quoi ? (Probabiliste : Peut dire "Peut-être présent" ou "Sûrement absent"). | [interview-17.md](interview-17.md) |
| **REF-DATA-009** | Avantage de GraphQL sur REST pour le mobile ? (Bande passante). | [interview-20.md](interview-20.md) |

## DB
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-DB-001** | Explique la différence conceptuelle entre SQL (Relationnel) et NoSQL (Document). | [interview-02.md](interview-02.md) |
| **REF-DB-002** | Le problème "N+1" avec les ORMs : C'est quoi et comment le résoudre ? (Exemple avec `User.posts`). | [interview-02.md](interview-02.md) |
| **REF-DB-003** | Index DB : Comment ça marche (B-Tree) et pourquoi ça accélère la lecture ? | [interview-03.md](interview-03.md) |
| **REF-DB-004** | C'est quoi une Clé Primaire (PK) et une Clé Étrangère (FK) ? | [interview-05.md](interview-05.md) |
| **REF-DB-005** | C'est quoi une "Transaction" en base de données ? (ACID). | [interview-05.md](interview-05.md) |
| **REF-DB-006** | Indexation : B-Tree vs Hash Index. Quand utiliser l'un ou l'autre ? | [interview-05.md](interview-05.md) |
| **REF-DB-007** | C'est quoi une jointure (`JOIN`) ? Cite les types principaux (INNER, LEFT). | [interview-06.md](interview-06.md) |
| **REF-DB-008** | `GROUP BY` : À quoi ça sert ? | [interview-06.md](interview-06.md) |
| **REF-DB-009** | Indexation BDD : Pourquoi ne pas indexer *toutes* les colonnes pour que ça soit rapide ? (Compromis Lecture vs Écriture). | [interview-06.md](interview-06.md) |
| **REF-DB-010** | Comment éviter les injections SQL ? (Prepared Statements / Parametrized queries). | [interview-06.md](interview-06.md) |
| **REF-DB-011** | Soft Delete vs Hard Delete : Avantages et inconvénients ? | [interview-06.md](interview-06.md) |
| **REF-DB-012** | Explique le niveau d'isolation "Repeatable Read" et ce qu'est un "Phantom Read". | [interview-06.md](interview-06.md) |
| **REF-DB-013** | C'est quoi le théorème CAP (Consistency, Availability, Partition tolerance) ? | [interview-06.md](interview-06.md) |
| **REF-DB-014** | Optimistic Locking vs Pessimistic Locking : Comment gérer la concurrence ? | [interview-06.md](interview-06.md) |
| **REF-DB-015** | Sharding vs Partitioning vs Replication. | [interview-08.md](interview-08.md) |
| **REF-DB-016** | `SELECT *` est-il dangereux pour la performance ? Pourquoi ? | [interview-10.md](interview-10.md) |
| **REF-DB-017** | Index Scan vs Full Table Scan ? | [interview-10.md](interview-10.md) |
| **REF-DB-018** | C'est quoi une table en base de données ? | [interview-11.md](interview-11.md) |
| **REF-DB-019** | C'est quoi une relation One-to-Many ? (Un auteur a plusieurs livres). | [interview-12.md](interview-12.md) |
| **REF-DB-020** | C'est quoi une Primary Key ? | [interview-12.md](interview-12.md) |
| **REF-DB-021** | Que signifie l'acronyme ACID ? (Atomicity, Consistency, Isolation, Durability). | [interview-13.md](interview-13.md) |
| **REF-DB-022** | Index Unique vs Clé Primaire ? | [interview-13.md](interview-13.md) |
| **REF-DB-023** | Niveau d'isolation "Serializable" : Quel est l'impact sur la performance et pourquoi ? | [interview-13.md](interview-13.md) |
| **REF-DB-024** | Pessimistic Locking : Dans quel cas est-ce absolument nécessaire ? | [interview-13.md](interview-13.md) |
| **REF-DB-025** | Index Composite : L'ordre des colonnes compte-t-il ? (Oui, Leftmost prefix rule). | [interview-15.md](interview-15.md) |
| **REF-DB-026** | Index B-Tree : Comment ça marche conceptuellement ? (Arbre équilibré). | [interview-17.md](interview-17.md) |
| **REF-DB-027** | Sharding vs Partitioning vs Réplication ? | [interview-22.md](interview-22.md) |
| **REF-DB-028** | NoSQL : Key-Value vs Document vs Column vs Graph ? Exemples ? | [interview-22.md](interview-22.md) |
| **REF-DB-029** | "Write Skew" et anomalies de concurrence. Comment l'éviter ? | [interview-22.md](interview-22.md) |
| **REF-DB-030** | Bloom Filters pour réduire les accès disques. | [interview-22.md](interview-22.md) |

## DEP
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-DEP-001** | PaaS (Vercel/Heroku) vs IaaS (AWS EC2) pour démarrer ? | [interview-23.md](interview-23.md) |

## DEV
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-DEV-001** | MVP (Minimum Viable Product) ? Définition ? | [interview-23.md](interview-23.md) |
| **REF-DEV-002** | Agile / Scrum : Le but ? | [interview-23.md](interview-23.md) |

## ENV
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-ENV-001** | Pourquoi utilise-t-on des variables d'environnement (`.env`) ? | [interview-05.md](interview-05.md) |

## EXP
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-EXP-001** | Comment gérer les erreurs globalement dans Express ? (Le middleware magique à 4 arguments). | [interview-05.md](interview-05.md) |

## FEA
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-FEA-001** | Feature Flipping / Flags pour refactorer en prod ? | [interview-24.md](interview-24.md) |

## FOR
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-FOR-001** | Composants contrôlés vs non-contrôlés (`ref`) ? | [interview-04.md](interview-04.md) |

## FUL
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-FUL-001** | Décris EXACTEMENT ce qui se passe quand tu tapes `google.com` et appuies sur Entrée. (DNS UDP, ARP, TCP 3-way handshake, TLS Handshake, HTTP Request, Parsing HTML, DOM Tree, CSSOM, Render Tree, Layout, Paint, Composite). | [interview-25.md](interview-25.md) |

## GEN
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-GEN-001** | JSON : C'est quoi ? (JavaScript Object Notation). | [interview-02.md](interview-02.md) |
| **REF-GEN-002** | Différence entre HTTPS et HTTP ? Le rôle du certificat SSL/TLS. | [interview-02.md](interview-02.md) |
| **REF-GEN-003** | C'est quoi le "Fullstack" pour toi ? | [interview-03.md](interview-03.md) |
| **REF-GEN-004** | Quelle est la différence entre HTTP GET et POST ? | [interview-06.md](interview-06.md) |
| **REF-GEN-005** | C'est quoi un bug ? | [interview-07.md](interview-07.md) |
| **REF-GEN-006** | Latence vs Débit (Throughput) ? | [interview-08.md](interview-08.md) |
| **REF-GEN-007** | Authentification (Qui es-tu ?) vs Autorisation (Que peux-tu faire ?) ? | [interview-09.md](interview-09.md) |
| **REF-GEN-008** | Minification de code fichier : C'est quoi ? | [interview-10.md](interview-10.md) |
| **REF-GEN-009** | Qu'est-ce qu'un navigateur web ? | [interview-11.md](interview-11.md) |
| **REF-GEN-010** | Client vs Serveur ? | [interview-12.md](interview-12.md) |
| **REF-GEN-011** | C'est quoi le Cloud (AWS/Azure) pour toi ? | [interview-15.md](interview-15.md) |
| **REF-GEN-012** | IP v4 vs IP v6 ? | [interview-15.md](interview-15.md) |
| **REF-GEN-013** | Native vs Hybride (React Native/Flutter) ? | [interview-16.md](interview-16.md) |
| **REF-GEN-014** | ASCII vs Unicode ? | [interview-17.md](interview-17.md) |
| **REF-GEN-015** | RAM vs Disque Dur ? | [interview-18.md](interview-18.md) |
| **REF-GEN-016** | HTTP Status 200 vs 400 ? | [interview-20.md](interview-20.md) |
| **REF-GEN-017** | SPA (Single Page App) vs MPA (Multi Page App) ? | [interview-21.md](interview-21.md) |
| **REF-GEN-018** | RAG (Retrieval Augmented Generation) : Comment intégrer l'IA dans ton produit sans hallucination ? | [interview-23.md](interview-23.md) |

## GQL
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-GQL-001** | Différence Query vs Mutation ? | [interview-20.md](interview-20.md) |
| **REF-GQL-002** | C'est quoi une fonction "Resolver" ? | [interview-20.md](interview-20.md) |
| **REF-GQL-003** | Fragments : À quoi ça sert côté client ? | [interview-20.md](interview-20.md) |
| **REF-GQL-004** | Subscriptions (WebSockets) : Cas d'usage ? | [interview-20.md](interview-20.md) |
| **REF-GQL-005** | C'est quoi le "Schema" (SDL) ? | [interview-20.md](interview-20.md) |
| **REF-GQL-006** | Introspection : C'est quoi ? (Permet de découvrir le schéma). | [interview-20.md](interview-20.md) |
| **REF-GQL-007** | Over-fetching vs Under-fetching : Explique précisément. | [interview-20.md](interview-20.md) |
| **REF-GQL-008** | La gestion des erreurs en GraphQL (toujours 200 OK ?) : Comment gérer ? (Tableau `errors` dans la réponse). | [interview-20.md](interview-20.md) |
| **REF-GQL-009** | Directive `@defer` et `@stream` : A quoi ça sert ? (Incremental delivery). | [interview-20.md](interview-20.md) |
| **REF-GQL-010** | Federation (Apollo Federation) : C'est quoi ? (Microservices GraphQL). | [interview-20.md](interview-20.md) |

## GRA
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-GRA-001** | BFS (Largeur) vs DFS (Profondeur) pour parcourir un arbre ? | [interview-17.md](interview-17.md) |

## HOO
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-HOO-001** | Règles des Hooks : Pourquoi ne peut-on pas les conditionner ? | [interview-04.md](interview-04.md) |

## HTT
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-HTT-001** | C'est quoi un code 502 Bad Gateway ? | [interview-05.md](interview-05.md) |

## JS
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-JS-001** | Quelle est la différence précise entre `null` et `undefined` ? | [interview-01.md](interview-01.md) |
| **REF-JS-002** | Explique la différence entre `==` et `===`. Donnes un exemple où `==` est dangereux. | [interview-01.md](interview-01.md) |
| **REF-JS-003** | Explique `this` dans une fonction classique vs une fonction fléchée. | [interview-01.md](interview-01.md) |
| **REF-JS-004** | Que retourne `[] + {}` ? Et `{} + []` ? Pourquoi cette différence ? (Coercition). | [interview-01.md](interview-01.md) |
| **REF-JS-005** | Explique le concept de "Closure" (Fermeture) avec un exemple concret (ex: Factory function ou Private variable). | [interview-01.md](interview-01.md) |
| **REF-JS-006** | Comment fonctionne l'Event Loop ? (Stack, Web APIs, Task Queue, Microtask Queue). | [interview-01.md](interview-01.md) |
| **REF-JS-007** | Peux-tu m'expliquer les codes HTTP 200, 400, 401, 403, 404 et 500 ? | [interview-02.md](interview-02.md) |
| **REF-JS-008** | C'est quoi une "Callback" ? | [interview-02.md](interview-02.md) |
| **REF-JS-009** | À quoi servent les `Template Literals` (backticks) ? | [interview-03.md](interview-03.md) |
| **REF-JS-010** | `Array.map` vs `Array.filter` : Quand utiliser quoi ? | [interview-03.md](interview-03.md) |
| **REF-JS-011** | C'est quoi l'Injection de Dépendance (DI) et quel problème ça résout ? | [interview-03.md](interview-03.md) |
| **REF-JS-012** | Promises : Explique `Promise.all` vs `Promise.allSettled`. | [interview-03.md](interview-03.md) |
| **REF-JS-013** | Explique le problème de "Stale Closure" (Fermeture périmée) dans un `useEffect` avec un exemple. | [interview-03.md](interview-03.md) |
| **REF-JS-014** | Explique la chaîne de prototypes (`__proto__`) en JavaScript. Comment l'héritage fonctionne vraiment ? | [interview-03.md](interview-03.md) |
| **REF-JS-015** | Comment fonctionnent les Guards, Interceptors et Pipes ? Dans quel ordre s'exécutent-ils ? | [interview-03.md](interview-03.md) |
| **REF-JS-016** | `WeakMap` vs `Map` : Pourquoi utiliser `WeakMap` ? (Garbage Collection des clés). | [interview-03.md](interview-03.md) |
| **REF-JS-017** | Explique la différence entre SSR (Server-Side Rendering) et CSR (Client-Side Rendering). | [interview-04.md](interview-04.md) |
| **REF-JS-018** | Pourquoi `0.1 + 0.2 !== 0.3` en JavaScript ? (Flottants IEEE 754). | [interview-04.md](interview-04.md) |
| **REF-JS-019** | Explique le principe de "Hoisting" (Hissage) pour les variables (`var`, `let`) et les fonctions. | [interview-04.md](interview-04.md) |
| **REF-JS-020** | Map vs Object : Quelle est la meilleure structure pour des insertions/lectures fréquentes de 1 million d'items ? Pourquoi ? | [interview-06.md](interview-06.md) |
| **REF-JS-021** | `const` vs `let` ? | [interview-07.md](interview-07.md) |
| **REF-JS-022** | C'est quoi un DTO (Data Transfer Object) et à quoi ça sert pour la validation ? | [interview-07.md](interview-07.md) |
| **REF-JS-023** | TypeScript : `any` vs `unknown`. Lequel choisir et pourquoi ? | [interview-07.md](interview-07.md) |
| **REF-JS-024** | C'est quoi le "Temporal Dead Zone" (TDZ) ? | [interview-07.md](interview-07.md) |
| **REF-JS-025** | Modules dynamiques (`forRoot` vs `forFeature`) : Comment ça marche ? | [interview-08.md](interview-08.md) |
| **REF-JS-026** | L'architecture Hexagonale (Ports & Adapters) : Quel est le but ? (Isolation du domaine). | [interview-08.md](interview-08.md) |
| **REF-JS-027** | Que retourne `typeof null` ? | [interview-09.md](interview-09.md) |
| **REF-JS-028** | C'est quoi un `Guard` et comment ça protège une route ? | [interview-09.md](interview-09.md) |
| **REF-JS-029** | Pourquoi `eval()` est-il souvent appelé "evil" ? Quels sont les risques ? | [interview-09.md](interview-09.md) |
| **REF-JS-030** | Explique `async` / `await` simplement. | [interview-10.md](interview-10.md) |
| **REF-JS-031** | Pourquoi `JSON.parse(grosseString)` est-il souvent plus rapide au chargement qu'un littéral objet géant dans le code JS ? | [interview-10.md](interview-10.md) |
| **REF-JS-032** | Hidden Classes (V8 engine) : Comment l'optimisation des objets fonctionne ? (Pourquoi ne pas ajouter des propriétés dynamiquement). | [interview-10.md](interview-10.md) |
| **REF-JS-033** | Comment ajouter un élément à la fin d'un tableau ? (`push` vs spread `...`). | [interview-11.md](interview-11.md) |
| **REF-JS-034** | Explique la déstructuration d'objet `{ nom, age } = user`. | [interview-11.md](interview-11.md) |
| **REF-JS-035** | Différence entre `null` et `undefined` ? | [interview-11.md](interview-11.md) |
| **REF-JS-036** | La coercition : Pourquoi `[] == ![]` retourne `true` ? (C'est un piège classique). | [interview-11.md](interview-11.md) |
| **REF-JS-037** | `let a = 1; let b = a; b = 2;` -> Que vaut `a` ? Et si c'était des objets ? (Référence vs Valeur). | [interview-11.md](interview-11.md) |
| **REF-JS-038** | C'est quoi le "Scope" (Portée) d'une variable ? (Global, Function, Block). | [interview-11.md](interview-11.md) |
| **REF-JS-039** | Pourquoi utilise-t-on `try...catch` ? | [interview-11.md](interview-11.md) |
| **REF-JS-040** | C'est quoi une fonction fléchée (Arrow Function) ? Différence de syntaxe ? | [interview-12.md](interview-12.md) |
| **REF-JS-041** | Promesse : `then/catch` vs `async/await` ? | [interview-12.md](interview-12.md) |
| **REF-JS-042** | C'est quoi le "Callback Hell" ? | [interview-12.md](interview-12.md) |
| **REF-JS-043** | Le scope de `var` : Pourquoi ça peut poser problème dans une boucle `for` ? (Var est function-scoped). | [interview-12.md](interview-12.md) |
| **REF-JS-044** | `NaN === NaN` retourne quoi ? | [interview-12.md](interview-12.md) |
| **REF-JS-045** | Explique le mot-clé `this` dans le contexte global vs dans un objet. | [interview-12.md](interview-12.md) |
| **REF-JS-046** | `Array.map` vs `forEach` ? Lequel retourne quelque chose ? | [interview-13.md](interview-13.md) |
| **REF-JS-047** | Quelle est la différence entre un Interceptor et un Middleware ? | [interview-13.md](interview-13.md) |
| **REF-JS-048** | Comment fonctionne le mot-clé `this` dans une classe vs une fonction fléchée ? | [interview-13.md](interview-13.md) |
| **REF-JS-049** | C'est quoi le `this` en JavaScript ? | [interview-14.md](interview-14.md) |
| **REF-JS-050** | `Optional Chaining` (`?.`) et `Nullish Coalescing` (`??`). | [interview-14.md](interview-14.md) |
| **REF-JS-051** | Event Bubbling vs Capturing : Explique la propagation des événements. | [interview-14.md](interview-14.md) |
| **REF-JS-052** | Function Generator (`function*`) : C'est quoi et as-tu déjà utilisé ? (Redux-Saga). | [interview-14.md](interview-14.md) |
| **REF-JS-053** | `Object.freeze()` vs `const` ? | [interview-14.md](interview-14.md) |
| **REF-JS-054** | L'architecture Hexagonale ou Clean Architecture dans Nest : Comment organiser le code ? (Domain, Infrastructure, Application). | [interview-15.md](interview-15.md) |
| **REF-JS-055** | WeakMap vs Map : Différence dans la gestion mémoire (Garbage Collection). | [interview-15.md](interview-15.md) |
| **REF-JS-056** | C'est quoi une Promise en une phrase ? | [interview-16.md](interview-16.md) |
| **REF-JS-057** | Pourquoi `forEach` n'attend pas les `async/await` ? (Il lance les promesses mais ne les attend pas). | [interview-16.md](interview-16.md) |
| **REF-JS-058** | Memory Leak en React Native : Comment les détecter ? (Android Profiler, Instruments). | [interview-16.md](interview-16.md) |
| **REF-JS-059** | Comment trier un tableau de nombres ? Pourquoi `sort()` simple ne marche pas ? (`sort((a,b) => a-b)`). | [interview-17.md](interview-17.md) |
| **REF-JS-060** | `Set` vs `Array` pour vérifier l'unicité ou l'existence d'un item ? (O(1) vs O(n)). | [interview-17.md](interview-17.md) |
| **REF-JS-061** | Map vs Object : Clés possibles ? | [interview-17.md](interview-17.md) |
| **REF-JS-062** | `Array.prototype.reduce` : A quoi ça sert ? Exemple. | [interview-17.md](interview-17.md) |
| **REF-JS-063** | Récursion vs Boucle : Quel est le risque de la récursion en JS ? (Stack Overflow, pas de TCO par défaut). | [interview-17.md](interview-17.md) |
| **REF-JS-064** | Comment JavaScript gère-t-il les grands nombres ? (`BigInt` vs `Number`). | [interview-17.md](interview-17.md) |
| **REF-JS-065** | Implémentation interne des Arrays dans V8 : Sont-ils toujours contigus en mémoire ? (Non, Holey vs Packed). | [interview-17.md](interview-17.md) |
| **REF-JS-066** | Node.js est écrit en quoi ? (C++ / JS). | [interview-18.md](interview-18.md) |
| **REF-JS-067** | `TypedArrays` (`Uint8Array`) : Utilité ? (Manipulation binaire, WebGL, WebAssembly). | [interview-18.md](interview-18.md) |
| **REF-JS-068** | Structure JSON ? Types supportés ? | [interview-20.md](interview-20.md) |
| **REF-JS-069** | Code First vs Schema First en GraphQL : Différence ? | [interview-20.md](interview-20.md) |
| **REF-JS-070** | C'est quoi un `Proxy` en JS ? (Utilisé par Vue 3 pour la réactivité). | [interview-21.md](interview-21.md) |
| **REF-JS-071** | C'est quoi une "Closure" ? | [interview-21.md](interview-21.md) |
| **REF-JS-072** | `bind`, `call`, `apply` : Différences ? | [interview-21.md](interview-21.md) |
| **REF-JS-073** | Comment fonctionne le Garbage Collector (Mark and Sweep) ? | [interview-21.md](interview-21.md) |
| **REF-JS-074** | Object.defineProperty vs Proxy (Vue 2 vs Vue 3 reactivity). | [interview-21.md](interview-21.md) |
| **REF-JS-075** | Generator Functions & Iterators. Comment faire une boucle sur un objet custom ? (`Symbol.iterator`). | [interview-21.md](interview-21.md) |
| **REF-JS-076** | Migrer de `var` vers `let/const` : Quels sont les risques de régression ? (Hoisting). | [interview-24.md](interview-24.md) |
| **REF-JS-077** | Mode Strict `'use strict'` : Qu'est-ce que ça change ? | [interview-24.md](interview-24.md) |
| **REF-JS-078** | Comportement de `this` : Perte de contexte lors du passage d'une méthode de classe en callback ? `.bind(this)`. | [interview-24.md](interview-24.md) |
| **REF-JS-079** | Les dangers de `==` et de l'incertitude de type dans le vieux code. | [interview-24.md](interview-24.md) |
| **REF-JS-080** | Polyfills vs Transpilation (Babel) : Quelle différence ? | [interview-24.md](interview-24.md) |
| **REF-JS-081** | Event Loop : Microtasks (Promises) vs Macrotasks (setTimeout) : Ordre d'exécution précis ? | [interview-25.md](interview-25.md) |
| **REF-JS-082** | Garbage Collector V8 : Old Space, New Space, Scavenge ? | [interview-25.md](interview-25.md) |
| **REF-JS-083** | `WeakRef` et `FinalizationRegistry` : C'est quoi ? | [interview-25.md](interview-25.md) |
| **REF-JS-084** | Atomics et SharedArrayBuffer pour le multithreading en JS. | [interview-25.md](interview-25.md) |

## LIN
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-LIN-001** | Quelle commande utilises-tu pour lister les fichiers (`ls`) et chercher dans un fichier (`grep`) ? | [interview-05.md](interview-05.md) |
| **REF-LIN-002** | C'est quoi `ssh` ? | [interview-18.md](interview-18.md) |
| **REF-LIN-003** | Permissions fichiers `chmod 777` : Pourquoi c'est mal ? | [interview-18.md](interview-18.md) |

## MIS
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-MIS-001** | TTL (Time To Live) ? | [interview-22.md](interview-22.md) |

## MOBILE
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-MOBILE-001** | Quelles sont les grandes différences entre iOS et Android pour un développeur ? | [interview-16.md](interview-16.md) |
| **REF-MOBILE-002** | C'est quoi l'App Store et le Play Store ? | [interview-16.md](interview-16.md) |
| **REF-MOBILE-003** | Comment gérer la navigation en React Native ? (React Navigation : Stack, Tab, Drawer vs Navigation native). | [interview-16.md](interview-16.md) |
| **REF-MOBILE-004** | Permissions (Caméra, GPS) : Comment ça se gère techniquement ? | [interview-16.md](interview-16.md) |
| **REF-MOBILE-005** | "Hot Reloading" vs "Live Reloading" ? | [interview-16.md](interview-16.md) |
| **REF-MOBILE-006** | New Architecture (Fabric/TurboModules/JSI) : Qu'est-ce que ça change par rapport au Bridge ? (Appels synchrones C++). | [interview-16.md](interview-16.md) |
| **REF-MOBILE-007** | Hermes Engine : Pourquoi l'utiliser ? (Bytecode précompilé, Startup time). | [interview-16.md](interview-16.md) |
| **REF-MOBILE-008** | React Native vs Swift/Kotlin natif pour une startup ? | [interview-23.md](interview-23.md) |

## MSG
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-MSG-001** | Communication Synchrone (HTTP) vs Asynchrone (Message Queue / RabbitMQ) ? | [interview-08.md](interview-08.md) |
| **REF-MSG-002** | Kafka vs RabbitMQ : Différence fondamentale ? (Log stream vs Message Queue). | [interview-22.md](interview-22.md) |

## NODE
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-NODE-001** | C'est quoi `npm` et à quoi sert le fichier `package-lock.json` ? | [interview-02.md](interview-02.md) |
| **REF-NODE-002** | Quelle est la différence fondamentale entre `require` (CommonJS) et `import` (ESM) ? | [interview-02.md](interview-02.md) |
| **REF-NODE-003** | À quoi sert le module `fs` (File System) ? Synchrone vs Asynchrone ? | [interview-02.md](interview-02.md) |
| **REF-NODE-004** | C'est quoi la différence précise entre `setImmediate` et `setTimeout(fn, 0)` dans l'Event Loop ? | [interview-02.md](interview-02.md) |
| **REF-NODE-005** | Node.js est "Single Threaded". Comment fait-il pour gérer 10 000 requêtes simultanées sans bloquer ? (Libuv, Non-blocking I/O). | [interview-02.md](interview-02.md) |
| **REF-NODE-006** | Explique le concept de "Stream" et de "Pipe". Pourquoi c'est meilleur que de charger tout en mémoire ? | [interview-02.md](interview-02.md) |
| **REF-NODE-007** | À quoi sert le fichier `package.json` vs `package-lock.json` ? | [interview-05.md](interview-05.md) |
| **REF-NODE-008** | `process.nextTick()` vs `setImmediate()` : Quelle est la priorité ? | [interview-05.md](interview-05.md) |
| **REF-NODE-009** | Explique la "Backpressure" dans les Streams Node.js. Que se passe-t-il si on lit plus vite qu'on écrit ? | [interview-05.md](interview-05.md) |
| **REF-NODE-010** | Le module `cluster` vs `worker_threads` : Quand utiliser quoi ? (Scaling CPU vs Tâches CPU-intensive). | [interview-05.md](interview-05.md) |
| **REF-NODE-011** | Comment debugger une fuite mémoire (Memory Leak) en Node ? (Heap Snapshots, Chrome DevTools). | [interview-05.md](interview-05.md) |
| **REF-NODE-012** | Comment lire un fichier CSV de 10Go sans saturer la RAM du serveur ? (Streams `fs.createReadStream`). | [interview-06.md](interview-06.md) |
| **REF-NODE-013** | Différence entre le mode `cluster` de Node.js et les `worker_threads` ? | [interview-08.md](interview-08.md) |
| **REF-NODE-014** | Comment debugger une fuite mémoire (Memory Leak) ? | [interview-10.md](interview-10.md) |
| **REF-NODE-015** | Comment Profiler une application Node ? (Flamegraph). | [interview-10.md](interview-10.md) |
| **REF-NODE-016** | C'est quoi une API REST ? Comment on interagit avec ? (Verbes HTTP). | [interview-11.md](interview-11.md) |
| **REF-NODE-017** | C'est quoi `express` ? | [interview-12.md](interview-12.md) |
| **REF-NODE-018** | L'Event Loop est-elle multithreadée ou monothreadée ? | [interview-12.md](interview-12.md) |
| **REF-NODE-019** | Comment lire une variable d'environnement ? (`process.env`). | [interview-13.md](interview-13.md) |
| **REF-NODE-020** | Comment gérer l'upload de fichier (Multipart) ? | [interview-13.md](interview-13.md) |
| **REF-NODE-021** | `package.json` : `dependencies` vs `devDependencies` ? | [interview-13.md](interview-13.md) |
| **REF-NODE-022** | Différence subtile entre `exports` et `module.exports` ? | [interview-13.md](interview-13.md) |
| **REF-NODE-023** | Memory Leaks : Comment les `Global Variables` peuvent causer des fuites ? | [interview-13.md](interview-13.md) |
| **REF-NODE-024** | Comment Node.js, qui est single-thread, peut-il utiliser des threads via Libuv (Thread Pool) pour certaines tâches ? (FS, Crypto, DNS). | [interview-15.md](interview-15.md) |
| **REF-NODE-025** | Buffer et allocation mémoire : C'est quoi un Buffer ? | [interview-17.md](interview-17.md) |
| **REF-NODE-026** | `Child Process` vs `Worker Threads` : Différence ? (Processus isolé vs Thread partagé). | [interview-18.md](interview-18.md) |
| **REF-NODE-027** | `Stream` : Pipe vs `fs.readFile` pour un fichier de 10Go. | [interview-18.md](interview-18.md) |
| **REF-NODE-028** | Libuv thread pool size : Quelle influence sur les performances File System ? | [interview-18.md](interview-18.md) |
| **REF-NODE-029** | C'est quoi un "File Descriptor" ? (Entier représentant un fichier ouvert). | [interview-18.md](interview-18.md) |
| **REF-NODE-030** | Garbage Collection et `RSS` (Resident Set Size) vs `HeapUsed`. Différence ? | [interview-18.md](interview-18.md) |
| **REF-NODE-031** | Écrire un serveur HTTP sans framework (juste modules `net` ou `http`). | [interview-25.md](interview-25.md) |

## OPS
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-OPS-001** | Pourquoi utiliser Docker plutôt que d'installer Node.js directement sur le serveur ? | [interview-02.md](interview-02.md) |
| **REF-OPS-002** | C'est quoi la différence entre une Image et un Conteneur ? | [interview-05.md](interview-05.md) |
| **REF-OPS-003** | Explique le principe d'un Pipeline CI/CD. | [interview-05.md](interview-05.md) |
| **REF-OPS-004** | Blue-Green Deployment vs Canary Deployment ? | [interview-05.md](interview-05.md) |
| **REF-OPS-005** | À quoi sert l'Intégration Continue (CI) ? Que doit-on y mettre ? (Lint, Build, Test). | [interview-07.md](interview-07.md) |
| **REF-OPS-006** | Docker Compose : Utilité en dev ? | [interview-13.md](interview-13.md) |
| **REF-OPS-007** | C'est quoi Docker Compose et quand l'utiliser ? | [interview-15.md](interview-15.md) |
| **REF-OPS-008** | Différence entre Continuous Delivery et Continuous Deployment ? | [interview-15.md](interview-15.md) |
| **REF-OPS-009** | Volumes Docker (bind mount vs volume nommé) ? | [interview-18.md](interview-18.md) |
| **REF-OPS-010** | Scalabilité Verticale (Plus gros CPU) vs Horizontale (Plus de serveurs) ? | [interview-22.md](interview-22.md) |
| **REF-OPS-011** | Serverless (Lambda) : Avantages et inconvénients (Cold start) ? | [interview-22.md](interview-22.md) |
| **REF-OPS-012** | Time-to-market ? | [interview-23.md](interview-23.md) |
| **REF-OPS-013** | Monitoring vs Logging. Différence ? | [interview-23.md](interview-23.md) |
| **REF-OPS-014** | Le risque de "Vendor Lock-in" (AWS/Azure) : Réalité ou mythe ? | [interview-23.md](interview-23.md) |
| **REF-OPS-015** | Infrastructure as Code (Terraform) : Pourquoi ne pas cliquer dans la console AWS ? | [interview-23.md](interview-23.md) |

## ORM
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-ORM-001** | TypeORM vs Prisma : Ton avis / préférence (Active Record vs Data Mapper) ? | [interview-06.md](interview-06.md) |

## OUT
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-OUT-001** | C'est quoi Postman et à quoi ça te sert ? | [interview-11.md](interview-11.md) |
| **REF-OUT-002** | Apollo Client : Gestion du cache ? (Normalization). | [interview-20.md](interview-20.md) |

## PAT
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-PAT-001** | C'est quoi le Singleton pattern ? Donnes un exemple (Database Connection). | [interview-08.md](interview-08.md) |
| **REF-PAT-002** | Factory Pattern ? A quoi ça sert ? | [interview-08.md](interview-08.md) |
| **REF-PAT-003** | BFF (Backend For Frontend) : C'est quoi ? | [interview-22.md](interview-22.md) |
| **REF-PAT-004** | CQRS (Command Query Responsibility Segregation). | [interview-22.md](interview-22.md) |

## PERF
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-PERF-001** | Qu'est-ce que le "Repaint" et le "Reflow" dans un navigateur ? Lequel coûte le plus cher ? | [interview-01.md](interview-01.md) |
| **REF-PERF-002** | Tree Shaking : Comment ça fonctionne et quelles sont les conditions pour que ça marche ? (ES Modules static analysis). | [interview-04.md](interview-04.md) |
| **REF-PERF-003** | C'est quoi la "Latence" ? | [interview-10.md](interview-10.md) |
| **REF-PERF-004** | Web Vitals : LCP (Largest Contentful Paint), FID, CLS. C'est quoi ? | [interview-10.md](interview-10.md) |
| **REF-PERF-005** | C'est quoi le "Code Splitting" ? (Dynamic import). | [interview-14.md](interview-14.md) |
| **REF-PERF-006** | CLS (Cumulative Layout Shift) : Comment l'éviter lors du chargement des images ? (Ratio, width/height). | [interview-19.md](interview-19.md) |
| **REF-PERF-007** | Le problème N+1 dans GraphQL (DataLoader). Explique le mécanisme de Batching. | [interview-20.md](interview-20.md) |

## QUA
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-QUA-001** | C'est quoi le "Code Coverage" ? Est-ce qu'un coverage de 100% est l'objectif ? | [interview-07.md](interview-07.md) |

## REACT
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-REACT-001** | Explique le cycle de vie d'un composant fonctionnel (Mountage/Mise à jour/Démontage) en utilisant `useEffect`. | [interview-01.md](interview-01.md) |
| **REF-REACT-002** | Pourquoi l'immutabilité est-elle importante dans React ? (Pourquoi ne pas faire `state.value = 5` ?). | [interview-01.md](interview-01.md) |
| **REF-REACT-003** | À quoi sert la prop `key` dans une liste ? Pourquoi ne pas utiliser l'index du tableau ? | [interview-01.md](interview-01.md) |
| **REF-REACT-004** | C'est quoi un "Controlled Component" vs "Uncontrolled Component" ? | [interview-01.md](interview-01.md) |
| **REF-REACT-005** | Pourquoi ne peut-on pas appeler un Hook à l'intérieur d'une condition `if` ou d'une boucle ? (Fonctionnement interne des Hooks/Listes chaînées : ordre garanti nécessaire). | [interview-01.md](interview-01.md) |
| **REF-REACT-006** | Comment fonctionne l'algorithme de "Diffing" de React (Reconciliation) pour mettre à jour le DOM efficacement ? | [interview-01.md](interview-01.md) |
| **REF-REACT-007** | À quoi sert le Hook `useRef` ? (Accès DOM vs Persistance valeur sans re-render). | [interview-03.md](interview-03.md) |
| **REF-REACT-008** | Qu'est-ce que le "Prop Drilling" et comment l'éviter ? (Context, Redux, Composition). | [interview-03.md](interview-03.md) |
| **REF-REACT-009** | C'est quoi le JSX ? Est-ce du HTML ? | [interview-04.md](interview-04.md) |
| **REF-REACT-010** | Quelle est la différence entre `useMemo` et `useCallback` ? | [interview-04.md](interview-04.md) |
| **REF-REACT-011** | C'est quoi un "Portal" (`createPortal`) et cas d'usage (Modales) ? | [interview-04.md](interview-04.md) |
| **REF-REACT-012** | Comment gérer les erreurs dans une partie de l'interface sans faire planter toute l'app ? (Error Boundaries). | [interview-04.md](interview-04.md) |
| **REF-REACT-013** | Comment React détecte-t-il les changements ? (Réconciliation, Diffing algorithm, Virtual DOM). | [interview-04.md](interview-04.md) |
| **REF-REACT-014** | C'est quoi les "Synthetic Events" ? Pourquoi React ne pas utilise les événements natifs directement (historiquement) ? | [interview-04.md](interview-04.md) |
| **REF-REACT-015** | `useLayoutEffect` vs `useEffect` : Différence de timing d'exécution et impact visuel ? | [interview-04.md](interview-04.md) |
| **REF-REACT-016** | C'est quoi `React.memo` et quand NE PAS l'utiliser ? (Coût de comparaison vs Rendu). | [interview-10.md](interview-10.md) |
| **REF-REACT-017** | "Virtualisation" de liste (react-window) : Comment ça marche pour afficher 100 000 items ? | [interview-10.md](interview-10.md) |
| **REF-REACT-018** | Quelle est la différence entre les `Props` et le `State` ? | [interview-11.md](interview-11.md) |
| **REF-REACT-019** | Pourquoi il est obligatoire de mettre une `key` unique quand on affiche une liste avec `.map()` ? | [interview-11.md](interview-11.md) |
| **REF-REACT-020** | `useEffect` avec un tableau de dépendance vide `[]` vs sans tableau ? | [interview-12.md](interview-12.md) |
| **REF-REACT-021** | Pourquoi on ne modifie jamais le DOM directement (`document.getElementById`) en React ? | [interview-12.md](interview-12.md) |
| **REF-REACT-022** | JSX nécessite-t-il React importé (sur les nouvelles versions) ? | [interview-14.md](interview-14.md) |
| **REF-REACT-023** | Custom Hooks : Pourquoi en créer ? Donne un exemple (`useWindowSize`, `useAuth`). | [interview-14.md](interview-14.md) |
| **REF-REACT-024** | `Context API` : Problème de performance si le provider change souvent ? (Re-render de tous les consommateurs). | [interview-14.md](interview-14.md) |
| **REF-REACT-025** | Pourquoi `useLayoutEffect` diffère de `useEffect` et comment il bloque le rendu visuel ? | [interview-14.md](interview-14.md) |
| **REF-REACT-026** | Fiber Architecture : De quoi s'agit-il (Time slicing, Priority) ? | [interview-14.md](interview-14.md) |
| **REF-REACT-027** | React Server Components (RSC) : Quel est le changement de paradigme ? (Pas de JS client). | [interview-15.md](interview-15.md) |
| **REF-REACT-028** | React Native `View` vs HTML `div` : Quelles différences ? | [interview-16.md](interview-16.md) |
| **REF-REACT-029** | `FlatList` vs `ScrollView` : Performance et virtualisation ? | [interview-16.md](interview-16.md) |
| **REF-REACT-030** | Le "Bridge" dans React Native : C'est quoi le goulot d'étranglement historique ? (Communication JS <-> Native asynchrone JSON). | [interview-16.md](interview-16.md) |
| **REF-REACT-031** | Performance : Pourquoi utiliser `PureComponent` ou `React.memo` dans une FlatList ? | [interview-16.md](interview-16.md) |
| **REF-REACT-032** | Styled Components vs CSS Modules vs Tailwind : Ton avis technique ? | [interview-19.md](interview-19.md) |
| **REF-REACT-033** | Pattern "Compound Components" (ex: `<Select><Option/></Select>`) : Intérêt ? | [interview-19.md](interview-19.md) |
| **REF-REACT-034** | `useLayoutEffect` pour éviter le "FOUC" (Flash of Unstyled Content) ou le scintillement : Comment ça marche ? | [interview-19.md](interview-19.md) |
| **REF-REACT-035** | `v-if` (Vue) équivaut à quoi en React ? (Render conditionnel `&&` ou ternaire). | [interview-21.md](interview-21.md) |
| **REF-REACT-036** | Pourquoi React utilise le JSX et pas des templates HTML classiques (comme Vue/Angular) ? (JS first approach). | [interview-21.md](interview-21.md) |
| **REF-REACT-037** | Hooks : Pourquoi l'ordre des hooks est important ? | [interview-21.md](interview-21.md) |
| **REF-REACT-038** | Peut-on utiliser React sans JSX ? (`React.createElement`). À quoi ça ressemble ? | [interview-21.md](interview-21.md) |
| **REF-REACT-039** | Comment implémenter un `useState` toi-même en JS vanilla avec des Closures ? | [interview-25.md](interview-25.md) |

## RED
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-RED-001** | C'est quoi Redis ? Dans quel cas l'utiliser ? (Cache, Pub/Sub, Session Store). | [interview-06.md](interview-06.md) |

## REF
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-REF-001** | Comment casser sans risque une fonction de 500 lignes ? (Extract Method, Tests avant modif). | [interview-24.md](interview-24.md) |
| **REF-REF-002** | Comment détecter du "Dead Code" efficacement dans un projet dynamique comme JS ? | [interview-24.md](interview-24.md) |

## SEC
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-SEC-001** | Explique le flux d'une authentification JWT (Login -> Token -> Header Authorization). | [interview-02.md](interview-02.md) |
| **REF-SEC-002** | C'est quoi une "Timing Attack" et comment `crypto.timingSafeEqual` protège contre ça ? | [interview-02.md](interview-02.md) |
| **REF-SEC-003** | JWT vs Session Cookie : Avantages et inconvénients ? | [interview-03.md](interview-03.md) |
| **REF-SEC-004** | Pourquoi stocker un JWT dans le `localStorage` est-il considéré comme dangereux ? (Faille XSS). | [interview-03.md](interview-03.md) |
| **REF-SEC-005** | CORS : Est-ce une sécurité côté serveur ou navigateur ? | [interview-05.md](interview-05.md) |
| **REF-SEC-006** | Comment protéger une API contre les attaques Brute Force ? (Rate Limiting, Captcha, Account Lockout). | [interview-05.md](interview-05.md) |
| **REF-SEC-007** | Différence entre HTTP et HTTPS ? C'est quoi SSL/TLS ? | [interview-09.md](interview-09.md) |
| **REF-SEC-008** | C'est quoi un "Mot de passe fort" ? | [interview-09.md](interview-09.md) |
| **REF-SEC-009** | Explique la faille XSS (Cross-Site Scripting) et comment s'en protéger (Sanitization, CSP). | [interview-09.md](interview-09.md) |
| **REF-SEC-010** | Pourquoi ne doit-on jamais commiter le fichier `.env` ? | [interview-09.md](interview-09.md) |
| **REF-SEC-011** | Injection SQL : Comment ça marche et comment l'éviter ? | [interview-09.md](interview-09.md) |
| **REF-SEC-012** | C'est quoi une attaque CSRF (Cross-Site Request Forgery) ? (Cookies SameSite, CSRF Token). | [interview-09.md](interview-09.md) |
| **REF-SEC-013** | Hachage de mot de passe : Pourquoi utiliser bcrypt/argon2 et pas MD5/SHA256 simple ? (Vitesse calcul, Sel/Salt). | [interview-09.md](interview-09.md) |
| **REF-SEC-014** | Man-in-the-Middle Attack (MITM) ? | [interview-09.md](interview-09.md) |
| **REF-SEC-015** | C'est quoi le "Principle of Least Privilege" ? | [interview-09.md](interview-09.md) |
| **REF-SEC-016** | L'attaque "Timing Attack" sur les signatures crypto : Pourquoi `a === b` est dangereux pour vérifier une signature ? | [interview-09.md](interview-09.md) |
| **REF-SEC-017** | IDOR (Insecure Direct Object Reference). Comment empêcher un user d'accéder à `/users/123` s'il n'est pas le owner ? | [interview-09.md](interview-09.md) |
| **REF-SEC-018** | JWT : Risque de l'algorithme "None" dans le header ? | [interview-09.md](interview-09.md) |
| **REF-SEC-019** | Supply Chain Attack : Comment détecter une dépendance NPM malveillante ? (Audit, Lockfile). | [interview-09.md](interview-09.md) |
| **REF-SEC-020** | Content Security Policy (CSP) : À quoi ça sert vraiment ? (Mitigation XSS). | [interview-09.md](interview-09.md) |
| **REF-SEC-021** | OAuth2 (Google Connect) vs JWT simple : Quand choisir quoi ? | [interview-13.md](interview-13.md) |
| **REF-SEC-022** | OWASP Top 10 : Cite 3 failles majeures. | [interview-15.md](interview-15.md) |
| **REF-SEC-023** | JWT : Refresh Token Rotation pour sécuriser un token long ? | [interview-15.md](interview-15.md) |
| **REF-SEC-024** | Authentification par clé SSH (Publique/Privée) : Comment ça marche ? | [interview-18.md](interview-18.md) |
| **REF-SEC-025** | Comment empêcher une requête GraphQL infinie (bombe récursive : User -> Posts -> User -> Posts...) ? (Query Complexity Analysis, Depth Limit). | [interview-20.md](interview-20.md) |
| **REF-SEC-026** | Auth0/Firebase Auth (SaaS) vs Auth Maison (Passport/Lucia) ? (Buy vs Build). | [interview-23.md](interview-23.md) |
| **REF-SEC-027** | 2FA (Double Facteur) : Pourquoi c'est vital ? | [interview-23.md](interview-23.md) |
| **REF-SEC-028** | Supply Chain Attack (Dépendances NPM malveillantes) : Comment s'en prémunir ? | [interview-23.md](interview-23.md) |
| **REF-SEC-029** | Hashing vs Encryption vs Encoding. Différences ? | [interview-25.md](interview-25.md) |
| **REF-SEC-030** | Spectre & Meltdown (Attaques CPU side-channel) : Quel impact sur le JS navigateur ? (SharedArrayBuffer désactivé, COOP/COEP headers). | [interview-25.md](interview-25.md) |

## STA
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-STA-001** | Quand utiliser Context API vs une librairie comme Redux ou Zustand ? | [interview-04.md](interview-04.md) |
| **REF-STA-002** | Redux Toolkit (RTK) vs Redux legacy : Qu'est-ce qui a changé ? | [interview-14.md](interview-14.md) |
| **REF-STA-003** | MobX (Mutable/Observable) vs Redux (Immutable) : Philosophie ? | [interview-21.md](interview-21.md) |
| **REF-STA-004** | Pourquoi choisirais-tu Node.js + React pour une startup en 2026 ? Et pourquoi pas ? | [interview-23.md](interview-23.md) |

## STO
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-STO-001** | À quoi ça sert ? | [interview-19.md](interview-19.md) |

## STY
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-STY-001** | Flexbox en React Native : Différences avec le Web ? (Flex direction column par défaut). | [interview-16.md](interview-16.md) |

## SYS
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-SYS-001** | Différence entre TCP et UDP ? (Fiabilité vs Vitesse). | [interview-18.md](interview-18.md) |
| **REF-SYS-002** | C'est quoi un Load Balancer ? | [interview-18.md](interview-18.md) |
| **REF-SYS-003** | Daemon vs Processus normal ? | [interview-18.md](interview-18.md) |
| **REF-SYS-004** | Kernel User Space vs Kernel Space. | [interview-18.md](interview-18.md) |
| **REF-SYS-005** | C'est quoi l'encodage UTF-8 ? | [interview-25.md](interview-25.md) |
| **REF-SYS-006** | Big Endian vs Little Endian ? | [interview-25.md](interview-25.md) |
| **REF-SYS-007** | CAS (Compare-And-Swap) : Primitives de synchronisation sans lock. | [interview-25.md](interview-25.md) |

## TEC
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-TEC-001** | Dette technique : Est-ce toujours mauvais ? | [interview-23.md](interview-23.md) |

## TER
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-TER-001** | `cd`, `mkdir`, `touch` : À quoi ça sert ? | [interview-12.md](interview-12.md) |

## TEST
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-TEST-001** | C'est quoi un Test Unitaire ? | [interview-07.md](interview-07.md) |
| **REF-TEST-002** | TDD (Test Driven Development) : C'est quoi ? (Red, Green, Refactor). | [interview-07.md](interview-07.md) |
| **REF-TEST-003** | Jest vs Cypress : Différences d'usage ? (Unitaire/JsDom vs E2E/Real Browser). | [interview-07.md](interview-07.md) |
| **REF-TEST-004** | Qu'est-ce qu'un "Mock" et pourquoi mocker la base de données ? | [interview-07.md](interview-07.md) |
| **REF-TEST-005** | Test d'Intégration vs Test E2E (End-to-End) ? | [interview-07.md](interview-07.md) |
| **REF-TEST-006** | Snapshot Testing : Avantages et risques ? (Fragilité). | [interview-07.md](interview-07.md) |
| **REF-TEST-007** | Pourquoi 100% de code coverage ne garantit pas zéro bug ? (Parlons de Mutation Testing). | [interview-07.md](interview-07.md) |
| **REF-TEST-008** | Comment tester une fonction qui dépend de l'heure (`Date.now()`) ou d'un `setTimeout` ? (Fake Timers). | [interview-07.md](interview-07.md) |
| **REF-TEST-009** | Static Analysis (ESLint/SonarQube) vs Dynamic Analysis. Qu'est-ce qu'ils attrapent respectivement ? | [interview-07.md](interview-07.md) |
| **REF-TEST-010** | Property Based Testing (fast-check) : C'est quoi ? | [interview-07.md](interview-07.md) |
| **REF-TEST-011** | TDD : Est-ce réaliste en agence web ? Arguments techniques. | [interview-15.md](interview-15.md) |
| **REF-TEST-012** | Quels tests sont prioritaires quand on manque de temps ? (E2E critiques). | [interview-23.md](interview-23.md) |
| **REF-TEST-013** | "Golden Master" Testing (Snapshot) sur du legacy : Intérêt ? | [interview-24.md](interview-24.md) |

## TOOLS
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-TOOLS-001** | C'est quoi une Pull Request et à quoi ça sert dans une équipe ? | [interview-01.md](interview-01.md) |
| **REF-TOOLS-002** | Quelle est la différence entre `git merge` et `git rebase` ? | [interview-03.md](interview-03.md) |
| **REF-TOOLS-003** | C'est quoi une Pull Request (PR) ? | [interview-11.md](interview-11.md) |
| **REF-TOOLS-004** | Tu as fait une bêtise, comment annuler le dernier commit ? (`git reset`). | [interview-12.md](interview-12.md) |
| **REF-TOOLS-005** | Gitflow vs Trunk Based Development ? | [interview-15.md](interview-15.md) |

## TS
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-TS-001** | C'est quoi la différence entre une `interface` et un `type` en TypeScript ? | [interview-03.md](interview-03.md) |
| **REF-TS-002** | Comment typer un objet JSON dont on ne connaît pas la structure à l'avance ? (`unknown` vs `any`). | [interview-16.md](interview-16.md) |
| **REF-TS-003** | Migrer un projet JS en TS progressivement : `allowJs: true` et `any` temporaires. Stratégie ? | [interview-24.md](interview-24.md) |

## UI
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-UI-001** | Mobile First : C'est quoi cette philosophie ? | [interview-19.md](interview-19.md) |

## WEB
| ID | Question | Fichier |
|--- |--- |--- |
| **REF-WEB-001** | Qu'est-ce que le DOM (Document Object Model) exactement ? | [interview-01.md](interview-01.md) |
| **REF-WEB-002** | Quelle est la différence entre `localStorage`, `sessionStorage` et les `Cookies` ? | [interview-01.md](interview-01.md) |
| **REF-WEB-003** | C'est quoi CORS (Cross-Origin Resource Sharing) ? Pourquoi as-tu cette erreur ? | [interview-03.md](interview-03.md) |
| **REF-WEB-004** | C'est quoi le Balisage Sémantique et pourquoi l'utiliser (SEO, A11y) ? | [interview-04.md](interview-04.md) |
| **REF-WEB-005** | C'est quoi un Cookie et un Header HTTP ? | [interview-08.md](interview-08.md) |
| **REF-WEB-006** | C'est quoi le cache navigateur ? (304 Not Modified). | [interview-10.md](interview-10.md) |
| **REF-WEB-007** | Lazy Loading des images et des composants : Avantages ? | [interview-10.md](interview-10.md) |
| **REF-WEB-008** | CDN (Content Delivery Network) : Pourquoi ça accélère le site ? | [interview-10.md](interview-10.md) |
| **REF-WEB-009** | C'est quoi le "Throttle" et le "Debounce" ? | [interview-10.md](interview-10.md) |
| **REF-WEB-010** | Critical Rendering Path : Qu'est-ce qui bloque le rendu (Render Blocking) dans le `<head>` ? (CSS, JS synchrone). | [interview-10.md](interview-10.md) |
| **REF-WEB-011** | HTML vs CSS vs JS : Rôle de chacun ? | [interview-11.md](interview-11.md) |
| **REF-WEB-012** | Différence entre un site statique et un site dynamique ? | [interview-11.md](interview-11.md) |
| **REF-WEB-013** | C'est quoi le "Event Bubbling" ? (Propagation d'événement). | [interview-11.md](interview-11.md) |
| **REF-WEB-014** | Différence entre une erreur 404 et 500 ? | [interview-12.md](interview-12.md) |
| **REF-WEB-015** | Cookies HttpOnly : À quoi ça sert ? (Protection contre XSS). | [interview-12.md](interview-12.md) |
| **REF-WEB-016** | SASS vs CSS natif ? | [interview-14.md](interview-14.md) |
| **REF-WEB-017** | LocalStorage vs SessionStorage vs Cookies : Sécurité et persistance ? | [interview-14.md](interview-14.md) |
| **REF-WEB-018** | Service Workers : À quoi ça sert ? (PWA, Cache offline). | [interview-14.md](interview-14.md) |
| **REF-WEB-019** | DNS : Comment ton ordi trouve l'IP de google.com ? (Résolution récursive). | [interview-18.md](interview-18.md) |
| **REF-WEB-020** | TCP Handshake (SYN, SYN-ACK, ACK) : Explique. | [interview-18.md](interview-18.md) |
| **REF-WEB-021** | Accessibilité (a11y) : Pourquoi la balise `alt` sur les images est importante ? | [interview-19.md](interview-19.md) |
| **REF-WEB-022** | SVG vs PNG ? | [interview-19.md](interview-19.md) |
| **REF-WEB-023** | Semantic HTML (`<article>`, `<section>`, `<nav>`) vs `<div>`. | [interview-19.md](interview-19.md) |
| **REF-WEB-024** | Viewport Meta Tag : À quoi ça sert ? | [interview-19.md](interview-19.md) |
| **REF-WEB-025** | Shadow DOM : C'est quoi et quel rapport avec les Web Components ? | [interview-19.md](interview-19.md) |
| **REF-WEB-026** | WebGL / Canvas : Différence avec le DOM standard ? | [interview-19.md](interview-19.md) |
| **REF-WEB-027** | DOM vs Shadow DOM ? | [interview-21.md](interview-21.md) |
| **REF-WEB-028** | Virtual DOM (React/Vue) vs Svelte (Compiler, No Virtual DOM) ? | [interview-21.md](interview-21.md) |
| **REF-WEB-029** | Hydration : C'est quoi ? (Rendre interactif le HTML serveur). | [interview-21.md](interview-21.md) |
| **REF-WEB-030** | Web Components : Custom Elements, Shadow DOM, HTML Templates. Pourquoi ça ne remplace pas React ? | [interview-21.md](interview-21.md) |
| **REF-WEB-031** | HTTP/2 vs HTTP/3 (QUIC/UDP). | [interview-25.md](interview-25.md) |


