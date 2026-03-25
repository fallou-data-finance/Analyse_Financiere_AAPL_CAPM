# 📊 Analyse Financière de l'action Apple (AAPL)

## 🎯 Objectif du projet
Ce projet a pour objectif d’analyser le comportement financier de l’action Apple (AAPL) à travers :
- l’étude statistique de ses rendements,
- l’analyse du risque (volatilité, VaR, ES),
- l’analyse bivariée Apple–S&P500,
- et l’estimation du modèle **CAPM** (alpha, bêta, R²).

Le notebook fournit une vue d’ensemble complète du risque et de la performance d’Apple à court et moyen terme.

---

## 📁 Contenu du projet

### ✅ 1. **Importation & préparation des données**
- Téléchargement des prix via `yfinance`
- Nettoyage & construction des rendements journaliers
- Vérification de la qualité des données

### ✅ 2. **Analyse univariée**
- Histogramme des rendements
- Boxplot et outliers
- Skewness & Kurtosis
- Rolling mean (20 jours)
- Rolling volatility (20 jours)

### ✅ 3. **Analyse du risque**
- **VaR 95% / 99%**
- **Expected Shortfall (ES) 95% / 99%**
- Interprétation des queues épaisses (kurtosis)

### ✅ 4. **Analyse bivariée (Apple vs S&P500)**
- Corrélation (~0,75)
- Scatterplot
- Interprétation : co-mouvance, volatilité relative

### ✅ 5. **Modèle CAPM**
- Régression OLS : estimation de **α** et **β**
- Droite de régression
- Interprétation du bêta (>1 = titre agressif)
- R² (~56%) : part de variance expliquée
- Erreurs robustes HAC (Newey–West)

---

## 📌 Résultats principaux

| Indicateur | Valeur | Interprétation |
|-----------|--------|----------------|
| **Bêta (β)** | ~1.21 | Apple amplifie les variations du marché |
| **Alpha (annualisé)** | ~12.6 % | Non significatif → pas de surperformance ajustée du risque |
| **R²** | ~0.563 | 56% des variations expliquées par le marché |
| **VaR 95%** | -2.77% | Perte maximale en conditions normales (95%) |
| **ES 95%** | -4.17% | Perte moyenne dans les pires 5% des cas |
| **Kurtosis** | ~6.88 | Présence de queues épaisses (extrêmes fréquents) |

---

## 🛠️ Technologies utilisées
- **Python**
- pandas
- numpy
- matplotlib / seaborn
- statsmodels
- yfinance

---

## 📈 Fichier principal
➡️ `Analyse_Financiere_AAPL_CAPM.ipynb`  
Contient tout le code, les graphiques et les interprétations.

---

## ✅ Conclusion générale
Apple présente un comportement cohérent avec une grande valeur technologique :  
- rendements centrés autour de zéro,  
- volatilité stable mais avec des pics extrêmes,  
- corrélation forte avec le S&P500,  
- bêta > 1 → titre agressif,  
- alpha non significatif → pas de surperformance ajustée du risque.

Le CAPM montre qu’une large part du risque d’Apple provient du marché, mais qu’une portion significative demeure spécifique à l’entreprise et à son secteur.

---

## 👤 Auteur
**Fallou Gueye** — M1 BIG DATA & Data Science en Finance  
ESG Finance — Paris
