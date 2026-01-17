# 🎓 Entretien Blanc - Étudiant 22
**Profil**: Architecte Senior

## 1. Échauffement (Warm-Up)
- **Q1 [REF-ARCH-021] (Arch)**: Le théorème CAP ? (Consistency, Availability, Partition tolerance).
- **Q2 [REF-OPS-010] (Cloud)**: Scalabilité Verticale (Plus gros CPU) vs Horizontale (Plus de serveurs) ?
- **Q3 [REF-ARCH-022] (Archi)**: Load Balancer : À quoi ça sert ?
- **Q4 [REF-MIS-001] (Mise en cache)**: TTL (Time To Live) ?

## 2. Cœur Technique (Core Technical)
- **Q5 [REF-DB-027] (DB)**: Sharding vs Partitioning vs Réplication ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Replication** : Copier les mêmes données sur plusieurs serveurs (Redondance, Lecture scalée).
  - **Partitioning** : Diviser une grosse table en morceaux sur le **même** serveur (ex: par date) pour la performance.
  - **Sharding** : Diviser les données horizontalement sur **plusieurs serveurs** différents (ex: Users A-M sur Serveur 1, N-Z sur Serveur 2). Permet de dépasser la limite de stockage d'une seule machine.

  </details>

- **Q6 [REF-API-008] (API)**: gRPC vs REST vs GraphQL pour des microservices internes ?
- **Q7 [REF-PAT-003] (Pattern)**: BFF (Backend For Frontend) : C'est quoi ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Créer un serveur API spécifique pour *chaque* interface client (un BFF Web, un BFF Mobile).
  Le BFF agrège les appels aux microservices et formate les données exactement comme l'UI le demande (pour éviter la logique de formatage dans le mobile).

  </details>

- **Q8 [REF-MSG-002] (Msg)**: Kafka vs RabbitMQ : Différence fondamentale ? (Log stream vs Message Queue).
- **Q9 [REF-ARCH-023] (Archi)**: Event Sourcing : Le principe ? (Stocker les faits, pas l'état actuel).
- **Q10 [REF-DB-028] (DB)**: NoSQL : Key-Value vs Document vs Column vs Graph ? Exemples ?
- **Q11 [REF-OPS-011] (Cloud)**: Serverless (Lambda) : Avantages et inconvénients (Cold start) ?
- **Q12 [REF-PAT-004] (Pattern)**: CQRS (Command Query Responsibility Segregation).

## 3. Questions Avancées / Expert 🌶️
- **Q13 [REF-ARCH-024] (Dist)**: Le problème de l'horloge système dans les systèmes distribués (NTP drift) : Peut-on s'y fier pour l'ordre des événements ?
- **Q14 [REF-DB-029] (DB)**: "Write Skew" et anomalies de concurrence. Comment l'éviter ?
- **Q15 [REF-ARCH-025] (Arch)**: "Split Brain" dans un cluster : C'est quoi et comment l'éviter ? (Quorum).
- **Q16 [REF-ARCH-026] (Dist)**: Idempotence dans un système distribué. Pourquoi c'est critique ?
- **Q17 [REF-DB-030] (DB)**: Bloom Filters pour réduire les accès disques.
- **Q18 [REF-ALGO-007] (Algo)**: Consistent Hashing : Pourquoi l'utiliser pour un Load Balancer ou du Sharding ? (Répartition stable lors d'ajout/retrait de noeud).
