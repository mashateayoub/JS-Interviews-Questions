# 🎓 Entretien Blanc - Étudiant 18
**Profil**: Systèmes & Bas Niveau

## 1. Échauffement (Warm-Up)
- **Q1 [REF-SYS-001] (Sys)**: Différence entre TCP et UDP ? (Fiabilité vs Vitesse).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **TCP (Transmission Control Protocol)** : Orienté connexion. Garantit l'ordre et l'arrivée des paquets (accusés de réception). Fiable mais plus lent (Overhead). (Web, Mail, SSH).
  - **UDP (User Datagram Protocol)** : Envoie et oublie (Fire and Forget). Pas de garantie. Rapide. (Streaming vidéo, Jeux FPS, DNS).
  </details>

- **Q2 [REF-JS-066] (JS)**: Node.js est écrit en quoi ? (C++ / JS).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Principalement en C++ (V8 Engine, Libuv pour l'Event Loop).
  Une partie de la librairie standard (lib) est écrite en JavaScript qui appelle les bindings C++.
  </details>

- **Q3 [REF-LIN-002] (Linux)**: C'est quoi `ssh` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Secure Shell. Protocole crypté pour administrer une machine à distance en ligne de commande.
  </details>

- **Q4 [REF-GEN-015] (General)**: RAM vs Disque Dur ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **RAM** (Mémoire vive) : Ultra rapide, volatile (s'efface quand on éteint), chère, petite capacité. Espace de travail du CPU.
  - **Disque (HDD/SSD)** : Lent, persistant, pas cher, grande capacité. Stockage long terme.
  </details>

## 2. Cœur Technique (Core Technical)
- **Q5 [REF-NODE-026] (Node)**: `Child Process` vs `Worker Threads` : Différence ? (Processus isolé vs Thread partagé).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Child Process** (`fork`) : Lance une nouvelle instance de V8 (nouvel OS process). Mémoire séparée. Communication lente (Serialization). Robuste (si un crash, l'autre survit).
  - **Worker Threads** : Threads dans le même process. Partage mémoire possible (`SharedArrayBuffer`). Plus léger, communication rapide. Si un crash, tout peut crasher.
  </details>

- **Q6 [REF-OPS-009] (Docker)**: Volumes Docker (bind mount vs volume nommé) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Bind Mount** : Relie un dossier précis de l'Hôte (`./src`) au conteneur. Idéal en Dev pour voir les change en direct.
  - **Volume Nommé** : Géré par Docker (`/var/lib/docker...`). Isolé, performant, facile à backuper. Idéal en Prod (Databases).
  </details>

- **Q7 [REF-SEC-024] (Sec)**: Authentification par clé SSH (Publique/Privée) : Comment ça marche ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  On met la Clé Publique sur le serveur (`authorized_keys`). On garde la Privée sur soi.
  Le serveur envoie un challenge (message chiffré avec la Publique). Seule ma clé Privée peut le déchiffrer. Je renvoie la réponse. Preuve d'identité sans jamais envoyer la clé sur le réseau.
  </details>

- **Q8 [REF-SYS-002] (Sys)**: C'est quoi un Load Balancer ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Un appareil/logiciel qui distribue le trafic entrant sur plusieurs serveurs backend pour améliorer la capacité et la disponibilité. (Ex: Nginx, AWS ALB).
  </details>

- **Q9 [REF-LIN-003] (Linux)**: Permissions fichiers `chmod 777` : Pourquoi c'est mal ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  777 = Read/Write/Execute pour Tout le monde (Owner, Group, Others).
  N'importe quel utilisateur ou script malveillant sur le système peut effacer ou modifier tes fichiers critiques ou exécuter un virus.
  </details>

- **Q10 [REF-WEB-019] (Net)**: DNS : Comment ton ordi trouve l'IP de google.com ? (Résolution récursive).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  1. Cache local / Box.
  2. Demande serveur Racine (.) -> "Va voir .com".
  3. Demande serveur TLD (.com) -> "Va voir google.com".
  4. Demande serveur Autoritaire de Google -> "Voici l'adresse 142.250...".
  </details>

- **Q11 [REF-SYS-003] (Sys)**: Daemon vs Processus normal ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Un Daemon est un processus qui tourne en arrière-plan, détaché du terminal, souvent lancé au démarrage (boot). Il attend des requêtes (ex: `sshd`, `httpd`).
  </details>

- **Q12 [REF-NODE-027] (Node)**: `Stream` : Pipe vs `fs.readFile` pour un fichier de 10Go.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  `readFile` essaie de charger 10Go en RAM -> Crash (Heap Limit).
  `Stream` (+ pipe) lit par petits morceaux (64kb), envoie au réseau, libère la RAM, et recommence. Consommation RAM constante infime.
  </details>

## 3. Questions Avancées / Expert 🌶️
- **Q13 [REF-NODE-028] (Node)**: Libuv thread pool size : Quelle influence sur les performances File System ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Par défaut, pool size = 4.
  Si on fait 100 lectures de fichiers simultanées, seules 4 démarrent, les 96 autres attendent.
  Augmenter `UV_THREADPOOL_SIZE` peut améliorer la perf I/O massive, mais attention au Context Switching CPU.
  </details>

- **Q14 [REF-JS-067] (JS)**: `TypedArrays` (`Uint8Array`) : Utilité ? (Manipulation binaire, WebGL, WebAssembly).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Tableaux typés optimisés pour manipuler des données binaires brutes (images, audio, crypto, websockets).
  JS stocke ça de manière compacte comme en C, contrairement aux Arrays JS classiques (objets dynamiques).
  </details>

- **Q15 [REF-NODE-029] (Node)**: C'est quoi un "File Descriptor" ? (Entier représentant un fichier ouvert).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Au niveau OS (Unix), tout fichier/socket ouvert est représenté par un simple entier (Index dans la table des fichiers ouverts du kernel).
  `0`=Stdin, `1`=Stdout, `2`=Stderr.
  Il y a une limite max par process (ulimit). Oublier de fermer des fichiers peut faire crasher le serveur (EMFILE).
  </details>

- **Q16 [REF-WEB-020] (Net)**: TCP Handshake (SYN, SYN-ACK, ACK) : Explique.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Avant d'envoyer des données, TCP établit la connexion (3-way handshake) :
  1. Client -> **SYN** (Je veux parler).
  2. Serveur -> **SYN-ACK** (OK, je t'entends, voilà ma séquence).
  3. Client -> **ACK** (OK, c'est parti).
  Ça ajoute de la latence initiale.
  </details>

- **Q17 [REF-SYS-004] (Sys)**: Kernel User Space vs Kernel Space.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Isolation mémoire pour la stabilité.
  - **Kernel Space** : Code du noyau, accès total Hardware. Si ça crashe, l'ordi plante (Blue Screen).
  - **User Space** : Tes applications (Node, Browser). Accès limité. Si ça crashe, seul le programme ferme.
  Passer de l'un à l'autre (System Call) coûte cher.
  </details>

- **Q18 [REF-NODE-030] (Node)**: Garbage Collection et `RSS` (Resident Set Size) vs `HeapUsed`. Différence ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **HeapUsed** : Mémoire réellement occupée par tes objets JS vivants.
  - **RSS** : Mémoire physique totale allouée au processus Node par l'OS (Code V8 + Heap + Stack + C++ bindings).
  Si RSS grandit mais Heap reste stable, la fuite est hors JS (C++, Buffers).
  </details>
