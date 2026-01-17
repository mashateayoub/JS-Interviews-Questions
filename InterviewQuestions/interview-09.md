# 🎓 Entretien Blanc - Étudiant 09
**Profil**: Focus Sécurité

## 1. Échauffement (Warm-Up)
- **Q1 [REF-SEC-007] (Sec)**: Différence entre HTTP et HTTPS ? C'est quoi SSL/TLS ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  HTTPS = HTTP + TLS (Transport Layer Security).
  TLS chiffre la connexion, garantissant :
  1. **Confidentialité** (Espionnage impossible).
  2. **Intégrité** (Données non modifiées en route).
  3. **Authenticité** (Le serveur est bien qui il prétend être, via Certificat).
  </details>

- **Q2 [REF-JS-027] (JS)**: Que retourne `typeof null` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  `"object"`.
  C'est un bug historique de JavaScript qui ne sera jamais corrigé car cela casserait trop de code existant.
  </details>

- **Q3 [REF-SEC-008] (Sec)**: C'est quoi un "Mot de passe fort" ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Long (12+ caractères), complexe (Mix Maj/Min/Chiffres/Symboles), imprédictible (pas "Password123!") et Unique (jamais réutilisé).
  Mieux : Une passphrase longue ("ChevalBatterieAgrafeCorrect").
  </details>

- **Q4 [REF-GEN-007] (General)**: Authentification (Qui es-tu ?) vs Autorisation (Que peux-tu faire ?) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Authentification (AuthN)** : Vérifier l'identité (Login + Password). "Je suis Alice".
  - **Autorisation (AuthZ)** : Vérifier les permissions. "Alice a le droit d'effacer ce fichier".
  </details>

## 2. Cœur Technique (Core Technical)
- **Q5 [REF-SEC-009] (Sec)**: Explique la faille XSS (Cross-Site Scripting) et comment s'en protéger (Sanitization, CSP).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Injection de script JS malveillant dans une page web vue par d'autres utilisateurs.
  Protection :
  1. **Échapper** (Escape) toutes les données affichées (React le fait par défaut).
  2. **Content Security Policy (CSP)** : Header bloquant les scripts non autorisés.
  </details>

- **Q6 [REF-SEC-010] (Sec)**: Pourquoi ne doit-on jamais commiter le fichier `.env` ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Il contient les secrets de production (Clés API, Mots de passe BDD). S'il est sur Git, il est copié sur l'ordi de tous les devs et potentiellement public.
  Il faut l'ajouter au `.gitignore`.
  </details>

- **Q7 [REF-JS-028] (NestJS)**: C'est quoi un `Guard` et comment ça protège une route ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Une classe (`CanActivate`) qui détermine si une requête peut être traitée.
  Elle retourne `true` ou `false`. Si `false`, NestJS renvoie 403 Forbidden.
  Lieu idéal pour vérifier les rôles/permissions (AuthZ).
  </details>

- **Q8 [REF-SEC-011] (Sec)**: Injection SQL : Comment ça marche et comment l'éviter ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  L'attaquant entre `' OR 1=1 --` dans un champ input.
  Si la requête concatène les strings, cela modifie la logique SQL (`WHERE user = '' OR 1=1`) et renvoie toute la base.
  Éviter : Requêtes Paramétrées / ORM.
  </details>

- **Q9 [REF-SEC-012] (Sec)**: C'est quoi une attaque CSRF (Cross-Site Request Forgery) ? (Cookies SameSite, CSRF Token).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Forcer l'utilisateur à exécuter une action à son insu sur un site où il est connecté (ex: cliquer sur un lien piège qui fait un virement).
  Protection : Utiliser des Cookies avec `SameSite=Strict` ou des tokens anti-CSRF synchronisés.
  </details>

- **Q10 [REF-SEC-013] (Auth)**: Hachage de mot de passe : Pourquoi utiliser bcrypt/argon2 et pas MD5/SHA256 simple ? (Vitesse calcul, Sel/Salt).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  MD5/SHA sont trop rapides. Un pirate peut tester des milliards de combinaisons par seconde (Rainbow Tables).
  Bcrypt/Argon2 sont **lents** (Work factor) et utilisent un **Salt** aléatoire par défaut, rendant les attaques brute-force impraticables.
  </details>

- **Q11 [REF-SEC-014] (Sec)**: Man-in-the-Middle Attack (MITM) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Un attaquant s'intercepte entre le Client et le Serveur (ex: Faux WiFi public). Il peut lire ou modifier les messages.
  Protection : HTTPS (TLS).
  </details>

- **Q12 [REF-SEC-015] (Sec)**: C'est quoi le "Principle of Least Privilege" ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Donner à un utilisateur ou un processus uniquement les droits strictement nécessaires à sa tâche, et rien de plus.
  Minimise l'impact en cas de piratage.
  </details>

## 3. Questions Avancées / Expert 🌶️
- **Q13 [REF-SEC-016] (Sec)**: L'attaque "Timing Attack" sur les signatures crypto : Pourquoi `a === b` est dangereux pour vérifier une signature ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  `===` retourne `false` dès le premier caractère différent. Le temps de réponse dépend de la ressemblance.
  Un attaquant peut mesurer le temps pour deviner la signature caractère par caractère.
  Il faut utiliser une comparaison à temps constant (`crypto.timingSafeEqual`).
  </details>

- **Q14 [REF-JS-029] (JS)**: Pourquoi `eval()` est-il souvent appelé "evil" ? Quels sont les risques ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  `eval` exécute une chaîne de caractère comme du code JS avec les droits complets.
  Si la chaîne contient une entrée utilisateur, c'est une porte ouverte à l'exécution de code arbitraire (RCE).
  De plus, c'est lent (empêche les optimisations du moteur JS).
  </details>

- **Q15 [REF-SEC-017] (Sec)**: IDOR (Insecure Direct Object Reference). Comment empêcher un user d'accéder à `/users/123` s'il n'est pas le owner ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est un défaut de contrôle d'accès.
  Il faut vérifier côté serveur que `currentUser.id === resource.ownerId` avant de renvoyer la donnée. Ne pas se fier uniquement au fait que l'URL est "secrète".
  </details>

- **Q16 [REF-SEC-018] (Sec)**: JWT : Risque de l'algorithme "None" dans le header ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Certaines vieilles librairies JWT acceptaient `alg: none` dans le header, ce qui désactivait la vérification de signature. Un attaquant pouvait forger n'importe quel token valide.
  Toujours forcer l'algorithme attendu (HS256) lors de la vérification.
  </details>

- **Q17 [REF-SEC-019] (Sec)**: Supply Chain Attack : Comment détecter une dépendance NPM malveillante ? (Audit, Lockfile).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Utiliser `npm audit`.
  Vérifier les auteurs des paquets.
  Utiliser des outils comme Snyk ou Dependabot.
  Figer les versions avec `package-lock.json`.
  </details>

- **Q18 [REF-SEC-020] (Sec)**: Content Security Policy (CSP) : À quoi ça sert vraiment ? (Mitigation XSS).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  C'est un header HTTP (`Content-Security-Policy`) qui dit au navigateur quelles sources de contenu sont autorisées.
  "N'accepte le JS que venant de mon domaine et de Google Analytics".
  Bloque l'exécution des scripts inline injectés par XSS.
  </details>
