# Approximation linéaire & Fonction affine tangente

Présentation interactive autonome en **HTML / CSS / JavaScript** destinée aux élèves de **Première Spécialité Mathématiques** (Chapitre 3 : *Dérivation et applications*).

Elle permet de découvrir et d'illustrer en classe l'approximation linéaire locale :

$$f(a+h) \approx f(a) + f'(a)\,h \qquad \text{(pour } h \text{ proche de } 0\text{)}$$

---

## Contenu de la présentation (8 diapositives)

1. **Couverture** : Titre de la séance, formule centrale et fond géométrique animé (courbe et tangente glissante).
2. **L'intuition visuelle** : *« Localement, la Terre est plate »* avec un microscope géométrique interactif (zoom jusqu'à $\times 100$ sur un arc de cercle et sa tangente).
3. **Le défi mental** : Calcul de tête de $\sqrt{4{,}02}$ (calculatrice rangée) avec chronomètre intégré de 60 secondes et révélation progressive de l'erreur.
4. **Le truc géométrique (Méthode du cours en 3 étapes)** : Application guidée sur $\sqrt{4{,}02}$ synchronisée avec le schéma vectoriel SVG (courbe $\mathscr{C}_f$, tangente $\mathscr{T}$ et écart vertical).
5. **Laboratoire interactif : Zoom sur la tangente** : Exploration en direct sur 4 fonctions ($\sqrt{x}$ en $a=4$, $x^2-7$ en $a=2$, $x^2$ en $a=1$, $\frac{1}{x}$ en $a=1$) avec curseurs pour le pas $h$ et le zoom (jusqu'à $\times 50$), et affichage des erreurs absolue et relative.
6. **À vous de jouer & Approximations usuelles** : 3 défis mentaux interactifs ($\sqrt{3{,}96}$, $1{,}03^2$, $\sqrt{9{,}06}$) avec corrections en 3 étapes + bandeau récapitulatif des approximations usuelles en $a=1$.
7. **Quand le modèle décroche & Applications concrètes** : Contre-exemple en $x=100$ ($h=96$) avec graphique comparatif, suivi de 3 usages concrets (coût marginal en économie, méthode d'Euler en jeux vidéo/GPS, pendule simple en physique).
8. **Prolongement Python interactif** : Script comparatif exécutable directement dans la page, test de valeurs personnalisées de $h$, et défi `seuil_precision()` (boucle `while` pour une erreur $< 10^{-6}$).

---

## Fonctionnalités

- **Fichier unique autonome** (`index.html`) : aucune compilation ni dépendance serveur requise.
- **Rendu mathématique éditorial** via [KaTeX](https://katex.org/).
- **Adapté à la vidéoprojection** : mode **clair / sombre**, mode **plein écran** et typographie haute lisibilité.
- **Navigation fluide** : flèches du clavier (`←` / `→`), barre `Espace`, touches `Origine` / `Fin`, boutons de navigation ou balayage tactile (swipe).

---

## Déploiement sur GitHub Pages

1. Déposez le fichier `index.html` (et ce `README.md`) à la racine de votre dépôt GitHub.
2. Ouvrez l'onglet **Settings** (Paramètres) du dépôt, puis **Pages** dans le menu latéral.
3. Dans **Build and deployment** :
   - **Source** : `Deploy from a branch`
   - **Branch** : sélectionnez `main` et le dossier `/ (root)`, puis cliquez sur **Save**.
4. Après quelques instants, la présentation est accessible à l'adresse :
   `https://<votre-identifiant>.github.io/<nom-du-depot>/`

---

## Utilisation en local

Il suffit de télécharger ou cloner le dépôt, puis d'ouvrir directement le fichier `index.html` dans n'importe quel navigateur moderne (Firefox, Chrome, Edge, Safari).

*(Une connexion Internet est uniquement nécessaire pour charger les polices Google Fonts, Tailwind CSS et KaTeX via CDN.)*