# 🎓 Entretien Blanc - Étudiant 19
**Profil**: Design System & UI

## 1. Échauffement (Warm-Up)
- **Q1 [REF-CSS-010] (CSS)**: Différence entre `rem`, `em` et `px` ? Lequel utiliser pour l'accessibilité ?
- **Q2 [REF-WEB-021] (Web)**: Accessibilité (a11y) : Pourquoi la balise `alt` sur les images est importante ?
- **Q3 [REF-CSS-011] (CSS)**: C'est quoi `z-index` ?
- **Q4 [REF-WEB-022] (Web)**: SVG vs PNG ?

## 2. Cœur Technique (Core Technical)
- **Q5 [REF-REACT-032] (React)**: Styled Components vs CSS Modules vs Tailwind : Ton avis technique ?
- **Q6 [REF-REACT-033] (React)**: Pattern "Compound Components" (ex: `<Select><Option/></Select>`) : Intérêt ?
- **Q7 [REF-WEB-023] (Web)**: Semantic HTML (`<article>`, `<section>`, `<nav>`) vs `<div>`.
- **Q8 [REF-CSS-012] (CSS)**: Les variables CSS (Custom Properties) : `--main-color`. Avantage sur SASS variables ? (Runtime update).
- **Q9 [REF-UI-001] (UI)**: Mobile First : C'est quoi cette philosophie ?
- **Q10 [REF-STO-001] (Storybook)**: À quoi ça sert ?
  <details>
  <summary>Réponse & Explication</summary>

  **Réponse**:
  Permet de résoudre les **dépendances circulaires** entre deux modules ou services (A a besoin de B, B a besoin de A).
  `@Inject(forwardRef(() => ServiceB))` retarde la résolution de la dépendance.

  **Explication**:
  C'est souvent le signe d'une mauvaise architecture. Les deux services sont trop couplés. La solution propre est souvent d'extraire la logique commune dans un Service C tiers.

  </details>

- **Q11 [REF-CSS-013] (CSS)**: Flexbox : `justify-content` vs `align-items`.
- **Q12 [REF-WEB-024] (Web)**: Viewport Meta Tag : À quoi ça sert ?

## 3. Questions Avancées / Expert 🌶️
- **Q13 [REF-CSS-014] (CSS)**: Le "Z-index wars" et le Stacking Context : Pourquoi mon z-index 9999 ne passe pas au dessus ?
- **Q14 [REF-REACT-034] (React)**: `useLayoutEffect` pour éviter le "FOUC" (Flash of Unstyled Content) ou le scintillement : Comment ça marche ?
- **Q15 [REF-WEB-025] (Web)**: Shadow DOM : C'est quoi et quel rapport avec les Web Components ?
- **Q16 [REF-CSS-015] (CSS)**: CSS Grid vs Flexbox : Différence fondamentale (2D vs 1D).
- **Q17 [REF-PERF-006] (Perf)**: CLS (Cumulative Layout Shift) : Comment l'éviter lors du chargement des images ? (Ratio, width/height).
- **Q18 [REF-WEB-026] (Web)**: WebGL / Canvas : Différence avec le DOM standard ?
