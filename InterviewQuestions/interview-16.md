# 🎓 Entretien Blanc - Étudiant 16
**Profil**: Focus Mobile / React Native

## 1. Échauffement (Warm-Up)
- **Q1 [REF-MOBILE-001] (Mobile)**: Quelles sont les grandes différences entre iOS et Android pour un développeur ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Langages natifs** : Swift/Obj-C (iOS) vs Kotlin/Java (Android).
  - **Design** : Human Interface Guidelines (Cupertino) vs Material Design.
  - **Validation** : App Store très strict (Review manuelle) vs Play Store plus lâche.
  - **Fragmentation** : iOS peu d'appareils vs Android milliers d'écrans/versions différents.
  </details>

- **Q2 [REF-JS-056] (JS)**: C'est quoi une Promise en une phrase ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Un objet représentant la réussite ou l'échec éventuel d'une opération asynchrone (et sa valeur résultante).
  </details>

- **Q3 [REF-MOBILE-002] (Mobile)**: C'est quoi l'App Store et le Play Store ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Ce sont les plateformes de distribution officielles d'applications pour iOS (Apple) et Android (Google). Elles gèrent l'hébergement, la sécurité (review), les paiements et les mises à jour.
  </details>

- **Q4 [REF-GEN-013] (General)**: Native vs Hybride (React Native/Flutter) ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Natif** : Performance maximale, accès direct API hardware. Mais 2 codes à maintenir (Swift + Kotlin) = Très cher.
  - **Hybride (RN/Flutter)** : 1 seul code (JS/Dart) pour 2 plateformes. Performance quasi-native (95%). Idéal pour 90% des apps (CRUD).
  </details>

## 2. Cœur Technique (Core Technical)
- **Q5 [REF-REACT-028] (React)**: React Native `View` vs HTML `div` : Quelles différences ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  `<View>` est un composant React Native qui se traduit par une vue native (`UIView` sur iOS, `android.view.View` sur Android).
  Contrairement à une `div` web qui est rendue par un moteur de navigateur, la `View` devient un vrai élément d'interface mobile natif.
  De plus, `<View>` utilise Flexbox par défaut avec `flexDirection: column` (inverse du Web).
  </details>

- **Q6 [REF-TS-002] (TS)**: Comment typer un objet JSON dont on ne connaît pas la structure à l'avance ? (`unknown` vs `any`).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Utiliser `unknown`.
  Cela force le développeur à vérifier le type (Narrowing, z.parse, typeof) avant de l'utiliser, ce qui évite les crashs runtime.
  `any` désactive la sécurité et propage les erreurs silencieusement.
  </details>

- **Q7 [REF-API-006] (API)**: WebSockets vs REST pour une application de Chat temps réel ? AV/Inconvénients.
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **WebSockets** : Connexion persistante bidirectionnelle. Le serveur peut *pousser* un message instantanément. Idéal pour Chat. Inconvénient : Plus complexe à scaler (Stateful) et gérer les reconnexions.
  - **REST** : Le client doit demander ("polling") : "Nouveaux messages ?". Lent, gourmand en batterie et données. Inadapté pour le temps réel fluide.
  </details>

- **Q8 [REF-MOBILE-003] (Mobile)**: Comment gérer la navigation en React Native ? (React Navigation : Stack, Tab, Drawer vs Navigation native).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  On utilise **React Navigation** (standard de facto) ou **React Native Navigation** (Wix, liens natifs).
  Concepts clés :
  - **Stack** : Empilement d'écrans (Push/Pop). Bouton retour.
  - **Tab** : Barre onglets bas/haut.
  - **Drawer** : Menu latéral.
  Contrairement au web (URL), on gère une "pile" d'historique en mémoire.
  </details>

- **Q9 [REF-STY-001] (Style)**: Flexbox en React Native : Différences avec le Web ? (Flex direction column par défaut).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Le moteur Yoga (layout de RN) implémente Flexbox mais :
  1. `flexDirection` est `column` par défaut (car mobile = vertical).
  2. Toutes les dimensions sont en points logiques (dp), pas de `px`, `em`, `rem`.
  3. Pas de CSS global, styles scopés par composant (StyleSheet.create).
  </details>

- **Q10 [REF-MOBILE-004] (Mobile)**: Permissions (Caméra, GPS) : Comment ça se gère techniquement ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  1. Déclarer la permission dans `Info.plist` (iOS) et `AndroidManifest.xml`.
  2. Demander la permission à l'utilisateur au Runtime (JS) avant d'utiliser la feature.
  3. Gérer les cas : "Accordé", "Refusé", "Jamais demander".
  </details>

- **Q11 [REF-MOBILE-005] (Mobile)**: "Hot Reloading" vs "Live Reloading" ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - **Live Reload** : Reccharge toute l'application quand le fichier change. On perd l'état (je reviens à l'écran login).
  - **Hot Reload** (Fast Refresh) : Injecte uniquement le nouveau code du composant modifié. On garde l'état (je reste sur mon formulaire rempli). Magique pour le DX.
  </details>

- **Q12 [REF-REACT-029] (React)**: `FlatList` vs `ScrollView` : Performance et virtualisation ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  - `ScrollView` rend **tous** ses enfants d'un coup. Si 1000 items, l'app rame ou crashe (RAM).
  - `FlatList` virtualise : Elle ne rend que les items visibles à l'écran (+ buffer). Elle recycle les vues lors du scroll. Obligatoire pour les longues listes.
  </details>

## 3. Questions Avancées / Expert 🌶️
- **Q13 [REF-REACT-030] (React)**: Le "Bridge" dans React Native : C'est quoi le goulot d'étranglement historique ? (Communication JS <-> Native asynchrone JSON).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Avant la New Architecture, JS et Native communiquaient en s'envoyant des messages JSON sérialisés via un "Bridge" asynchrone.
  Si trop de messages (ex: Animation 60fps, Scroll rapide), le bridge sature -> Embouteillage -> L'UI freeze ou laggue.
  </details>

- **Q14 [REF-JS-057] (JS)**: Pourquoi `forEach` n'attend pas les `async/await` ? (Il lance les promesses mais ne les attend pas).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  `forEach` prend une callback mais ignore ce qu'elle retourne (même si c'est une Promise).
  Il lance toutes les itérations synchronement d'un coup. Les promesses s'exécutent en parallèle "dans le vide".
  Pour attendre, utiliser `for...of` ou `Promise.all(map)`.
  </details>

- **Q15 [REF-MOBILE-006] (Mobile)**: New Architecture (Fabric/TurboModules/JSI) : Qu'est-ce que ça change par rapport au Bridge ? (Appels synchrones C++).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Remplace le Bridge par JSI (JavaScript Interface).
  Permet au JS d'avoir une référence directe aux objets C++ du Native.
  Communication instantanée et synchrone (pas de sérialisation JSON).
  Permet des animations fluides et un démarrage plus rapide.
  </details>

- **Q16 [REF-MOBILE-007] (Mobile)**: Hermes Engine : Pourquoi l'utiliser ? (Bytecode précompilé, Startup time).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Moteur JS optimisé pour React Native (créé par Facebook).
  Au lieu de parser le JS sur le téléphone, il compile le JS en Bytecode binaire au moment du Build sur l'ordi du dev.
  Résultat : L'app démarre 2x plus vite (TTI) et consomme moins de RAM.
  </details>

- **Q17 [REF-REACT-031] (React)**: Performance : Pourquoi utiliser `PureComponent` ou `React.memo` dans une FlatList ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  `FlatList` modifie souvent le rendu (fenêtrage). Si les items (`renderItem`) ne sont pas mémoïsés, ils se re-rendent inutilement à chaque scroll/pixel, tuant les FPS.
  `React.memo` empêche le re-render si les données de l'item n'ont pas changé.
  </details>

- **Q18 [REF-JS-058] (JS)**: Memory Leak en React Native : Comment les détecter ? (Android Profiler, Instruments).
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Outils natifs !
  - **Android Studio Profiler** : Voir le graphe mémoire Java/Kotlin.
  - **Xcode Instruments** : Voir les fuites Obj-C/Swift.
  - Côté JS : Flipper (déprécié) ou Chrome DevTools pour voir si des objets JS s'accumulent (Listeners non nettoyés).
  </details>
