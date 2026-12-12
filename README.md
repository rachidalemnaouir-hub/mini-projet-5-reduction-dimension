# Mini-projet 5 — Réduction de dimension et visualisation des données
Machine Learning approfondi — Bachelor IAScid — EST, Université Moulay Ismail — 2026-2027
**Groupe 7 :** Rachida Lemnaouir, Salma Aktatach, Fatima Kerbila

Comparaison de **PCA, t-SNE et UMAP**, puis **K-Means** pour mesurer la qualité des groupes.
**Jeu de données :** Dry Bean Dataset (UCI, id 602) — 16 variables numériques, ~13 600 observations, 7 classes.

## Structure du dépôt
```
notebooks/
  Partie_A_Donnees_PCA.ipynb        # Données + prétraitement + PCA
  Partie_B_tSNE_UMAP.ipynb          # (à ajouter)
  Partie_C_KMeans_Comparaison.ipynb # (à ajouter)
data/raw/          # données brutes (copie UCI, non modifiée)
data/processed/    # données propres -> utilisées par les parties B et C
results/           # tableaux de résultats (variance, scores, etc.)
reports/figures/   # graphiques pour le rapport
reports/           # sections du rapport
```

## Utiliser les données propres (parties B et C)
```python
import pandas as pd
URL = "https://raw.githubusercontent.com/VOTRE_USER/VOTRE_REPO/main/data/processed/dry_bean_clean_scaled.csv"
df = pd.read_csv(URL)
FEATURES = [c for c in df.columns if c not in ("Class", "Class_id")]
X, y = df[FEATURES].values, df["Class_id"].values
```
Les données sont déjà **dédupliquées, écrêtées (1 %-99 %) et standardisées**. `Class_id` = classe encodée (voir `data/processed/metadata.json`).

## Règles de collaboration
- Un seul jeu de données, mêmes noms de variables dans les 3 parties.
- `random_state = 42` partout.
- Chaque graphique : titre, axes nommés, légende ; sauvegardé dans `reports/figures/`.
- Une branche par personne (`partie-A`, `partie-B`, `partie-C`), puis Pull Request vers `main`.

## Avancement
- [x] Partie A — Données et PCA
- [ ] Partie B — t-SNE et UMAP
- [ ] Partie C — K-Means, comparaison, conclusion
- [ ] Assemblage du notebook final, rapport (8-12 pages), présentation
