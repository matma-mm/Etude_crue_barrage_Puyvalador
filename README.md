# Etude_crue_barrage_Puyvalador

Ce notebook réalise une étude hydraulique complète du barrage de Puyvalador lors d'une crue. Il modélise le comportement hydrodynamique du système de retenue face à un hydrogramme de crue donné et calcule les hauteurs d'eau résultantes, notamment pour déterminer la **côte des plus hautes eaux en amont de la retenue**.

---

## Structure et étapes principales

### 1. **Hydrogramme de crue** (Débit d'entrée)
- Définition des paramètres de la crue :
  - Débit de pointe : **188 m³/s**
  - Durée totale : **7 heures**
  - Débit de base : **12.7 m³/s**
- Création d'un hydrogramme triangulaire avec montée linéaire et descente linéaire
- Visualisation graphique du débit entrant en fonction du temps

### 2. **Courbe de capacité** V(h)
- Ajustement d'une fonction puissance pour modéliser la relation volume-hauteur : **V = a × (h - h₀)^b**
- Points de calibrage :
  - (h=1399.40 m, V=260 000 m³)
  - (h=1421.20 m, V=9 890 000 m³)
- Paramètres optimisés : **a ≈ 612.02** et **b ≈ 2.84**

### 3. **Équation différentielle sur h(t)**
- Résolution numérique de l'équation de variation de hauteur :
  
  **dh/dt = (Qₑ(t) - Qₛ(t)) / (a·b·h^(b-1))**
  
  où :
  - **Qₑ(t)** = débit entrant (hydrogramme)
  - **Qₛ(t)** = débit sortant (loi de vidange)
  
- Utilisation de la méthode **RK45** (Runge-Kutta)
- Résultats clés :
  - **Hauteur maximale** : ~0.726 m
  - **Cote des plus hautes eaux** : ~1421.37 m NGF
  - **Condition de sécurité vérifiée** : dépassement < 80 cm ✓

### 4. **Hauteur critique et hauteur normale**
- Calcul de **hc** (hauteur critique) : condition d'écoulement critique
- Calcul de **hn** (hauteur normale) : condition d'écoulement uniforme
- Résolution des équations non-linéaires pour chaque instant t avec **fsolve**
- Détermination du régime d'écoulement (fluvial vs torrentiel)

### 5. **Courbe de remous (surface libre)**
- Résolution de l'équation de la courbe de remous dans le canal aval :
  
  **dx/dh = (1 - F²) / (i - J)**
  
  où F est le nombre de Froude et J la pente de friction
  
- Intégration numériques successive pour différents instants
- Visualisation de l'enveloppe des courbes de remous sur toute la durée de la crue

### 6. **Enveloppe des courbes de remous**
- Calcul du profil de surface libre maximale en chaque point du canal
- Détermination de la zone inondée maximale
- Graphiques superposés montrant l'évolution temporelle du profil

---

## Données de base

| Paramètre | Valeur | Unité |
|-----------|--------|-------|
| Débit de pointe (Qp) | 188 | m³/s |
| Débit de base (Q₀) | 12.7 | m³/s |
| Durée de crue (Tc) | 7 | h |
| Cote initiale retenue | 1421.20 | m NGF |
| Largeur canal (B) | 111 | m |
| Pente (i) | 0.5 | % |
| Coefficient Manning (Ks) | 30 | - |

---

## Dépendances Python

- `numpy` : calculs numériques
- `matplotlib` : visualisations
- `scipy.optimize` : minimisation et résolution d'équations (`curve_fit`, `fsolve`)
- `scipy.integrate` : résolution d'EDO (`solve_ivp`)
