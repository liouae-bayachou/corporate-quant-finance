# Application de la Value-at-Risk (VaR) au Marché Financier Marocain

Ce projet a pour objectif d'appliquer de manière simple, claire et rigoureuse une notion fondamentale de gestion des risques financiers — la **Value-at-Risk (VaR)** — à un cas d'étude concret : la **Bourse de Casablanca** (indice **MASI** et un portefeuille de 5 grandes valeurs marocaines).

---

## 1. Qu'est-ce que la Value-at-Risk (VaR) ?

### Définition
La **Value-at-Risk (VaR)** mesure la **perte maximale potentielle** qu'un actif ou un portefeuille peut subir sur un **horizon temporel donné**, pour un **niveau de confiance fixé**, dans des conditions normales de marché.

Formellement, pour un rendement $R$ sur un horizon $\Delta t$ et un risque $\alpha$ (avec un niveau de confiance $1 - \alpha$, généralement **95 %** ou **99 %**), la VaR est le seuil tel que :

$$P(R \le -\text{VaR}_{1-\alpha}) = \alpha$$

> **Exemple concret :** Dire qu'un portefeuille de **100 000 MAD** a une **VaR journalière à 95 % de 1 500 MAD** (soit **1,5 %**) signifie qu'il y a **95 % de chances** que la perte sur une journée ne dépasse pas 1 500 MAD — et donc **5 % de chances** (environ 1 jour de bourse sur 20) de perdre davantage.

### Les 3 paramètres indispensables d'une VaR
Une VaR n'a de sens que si l'on précise toujours :
1. **Le niveau de confiance ($1 - \alpha$)** : le plus souvent **95 %** ($\alpha = 5\%$) ou **99 %** ($\alpha = 1\%$, norme réglementaire bancaire de Bâle).
2. **L'horizon temporel ($\Delta t$)** : **1 jour** (trading / suivi quotidien), 10 jours (norme bancaire), ou 1 mois.
3. **L'unité de mesure** : en pourcentage de perte (**%**) ou en devise (**MAD** pour un capital investi donné).

*(Référence historique : la VaR a été popularisée dans les années 1990 par J.P. Morgan / Reuters avec la méthodologie **RiskMetrics™**, 1996.)*

---

## 2. Les trois méthodes classiques de calcul

1. **VaR Historique (non paramétrique)** :
   On observe directement les rendements passés sans faire d'hypothèse sur leur distribution. La VaR à 95 % (resp. 99 %) correspond simplement au quantile empirique à 5 % (resp. 1 %) des rendements historiques.
   - *Avantage :* simple et capture naturellement les événements extrêmes passés (queues épaisses).
   - *Limite :* suppose que le futur ressemblera au passé récent.

2. **VaR Paramétrique (ou Variance-Covariance)** :
   On suppose que les rendements suivent une **loi Normale** de moyenne $\mu$ et d'écart-type (volatilité) $\sigma$ :
   $$\text{VaR}_{1-\alpha} = -(\mu + z_\alpha \cdot \sigma)$$
   avec $z_{5\%} \approx -1{,}645$ (pour 95 %) et $z_{1\%} \approx -2{,}326$ (pour 99 %).
   - *Avantage :* calcul immédiat et analytique.
   - *Limite :* sous-estime souvent les pertes extrêmes lorsque le marché présente des **queues épaisses** (*fat tails*) ou des chocs soudains.

3. **VaR par Simulation de Monte Carlo** :
   On génère un grand nombre de scénarios aléatoires de rendements futurs (par exemple 10 000 tirages suivant un mouvement brownien géométrique basé sur $\mu$ et $\sigma$), puis on prend le quantile à 5 % ou 1 % des pertes simulées.
   - *Avantage :* approche très flexible, généralisable à des produits complexes.
   - *Limite :* dépend des hypothèses choisies pour le modèle de simulation.

### Limites importantes à garder en tête
- La VaR indique un **seuil de perte**, mais ne dit **pas combien on perd en moyenne lorsque ce seuil est dépassé** (ce rôle revient à l'*Expected Shortfall* / CVaR).
- Les modèles doivent toujours être **vérifiés a posteriori (Backtesting)** : on compare les pertes réellement observées à la VaR prédite pour vérifier, à l'aide du **test statistique de Kupiec (POF)**, si la fréquence des dépassements (*exceptions*) est compatible avec le taux théorique ($\alpha = 5\%$ ou $1\%$).

---

## 3. Cas d'étude : le marché financier marocain

Nous appliquons ces trois méthodes sur **3 années de données quotidiennes** de la **Bourse de Casablanca** (du `06/12/2023` au `04/12/2026`, soit **736 séances**) présentes dans le dossier `data/` :

- **Indice de marché :** `MASI` (Moroccan All Shares Index)
- **Portefeuille équipondéré (20 % par titre) composé de 5 grandes capitalisations :**
  - `ATW` — Attijariwafa Bank (Banque)
  - `BCP` — Banque Centrale Populaire (Banque)
  - `IAM` — Itissalat Al-Maghrib / Maroc Telecom (Télécoms)
  - `MNG` — Managem (Mines)
  - `MSA` — Marsa Maroc (Portuaire / Logistique)

> **Note méthodologique sur les données :** Le cours brut de `MNG` contient une division du nominal par 10 (*stock split* 10:1) le `27/07/2026` ainsi qu'une séance sans cotation (`-`) le `02/11/2026`. Après correction de ces deux points, un contrôle systématique des 39 variations extrêmes ($|r| > 7\%$) face aux capitalisations boursières (`écart = 0,00 %`) confirme qu'il n'y a **aucune opération sur titre non ajustée** : les bornes observées à $\pm 9{,}99\%$ / $+10{,}00\%$ correspondent au couloir réglementaire de variation journalière ($\pm 10\%$) de la Bourse de Casablanca.

### Principaux résultats (synthèse du notebook)
- **VaR journalière sur le `MASI` (pour 100 000 MAD investis) :** entre **1 346 et 1 518 MAD à 95 %** (`1,35 %` à `1,52 %`), et entre **2 142 et 2 688 MAD à 99 %** (`2,14 %` à `2,69 %`) selon la méthode.
- **Diversification :** le portefeuille équipondéré de 5 titres (`16,91 %` de volatilité annuelle) est moins risqué que chacun des 5 titres pris isolément (volatilité moyenne de `25,84 %`), mais reste plus risqué que l'indice global `MASI` (`15,12 %`).
- **Backtesting à 99 % sur le `MASI` (`485` séances, `4,9` exceptions attendues) :**
  - **Historique :** `7` exceptions (`1,44 %`, Kupiec $p = 0{,}3575$) → **non rejeté** au seuil de 5 %.
  - **Paramétrique :** `12` exceptions (`2,47 %`, Kupiec $p = 0{,}0060$) → **rejeté**.
  - **Monte Carlo :** `13` exceptions (`2,68 %`, Kupiec $p = 0{,}0021$) → **rejeté**.
- **Limites :** le backtesting porte **uniquement sur le `MASI`** et au seul seuil de **99 %** ; de plus, statistiquement, **« non rejeté » ne veut pas dire « validé »** (le test de Kupiec ne contrôle que la fréquence des exceptions et non leur indépendance dans le temps).

---

## 4. Structure du projet et lancement

```text
moroccan-market-var/
├── data/                         # Données brutes de la Bourse de Casablanca (CSV)
├── VaR_Marche_Marocain.ipynb     # Notebook Jupyter complet (simple et commenté)
├── requirements.txt              # Bibliothèques Python nécessaires
└── README.md                     # Présentation théorique et cas d'étude
```

### Exécuter le notebook
```bash
# Installer les dépendances (si ce n'est pas déjà fait)
pip install -r requirements.txt

# Lancer Jupyter Notebook
jupyter notebook VaR_Marche_Marocain.ipynb
```
