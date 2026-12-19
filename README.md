# Analyse de survie bayésienne sur le cancer du poumon

Projet réalisé en groupe dans le cadre du master Statistique Appliquée aux Vivants (Chaire Internationale en Physique Mathématique et Applications, Université d'Abomey-Calavi). Il compare une approche fréquentiste et une approche bayésienne du modèle de Cox à effet aléatoire sur des données de survie censurées.

## Données

Le jeu de données `lung` du package R `survival` (North Central Cancer Treatment Group) décrit des patients atteints d'un cancer du poumon avancé. La variable d'intérêt est le temps de survie en jours, avec censure à droite. Les covariables sont l'âge, le sexe, le score de performance ECOG, la perte de poids et le centre de suivi.

Référence du jeu de données : Loprinzi et al. (1994), *Journal of Clinical Oncology*, 12(3), 601-607.

Le modèle est ajusté sur les observations complètes, soit 169 patients dont 122 décès.

## Démarche

1. Statistiques descriptives (densités selon le statut, effectifs, boxplots, matrice de corrélation).
2. Modèle de Cox à effet aléatoire sur le centre (`coxme`), avec vérification de l'hypothèse des risques proportionnels (résidus de Schoenfeld) et de la normalité des effets aléatoires.
3. Modèle bayésien de survie (`rstanarm`, `stan_surv`) avec un risque de base de Weibull, un effet aléatoire sur le centre et des priors faiblement informatifs.
4. Contrôle de la convergence des chaînes, vérification prédictive a posteriori et comparaison des deux approches.

## Résultats principaux

| | Cox à effet aléatoire | Modèle bayésien (Weibull) |
|---|---|---|
| Sexe (femme) | rapport de risques de 0,57 | rapport de risques de 0,58 |
| Score ECOG (par point) | rapport de risques de 1,77 | rapport de risques de 1,73 |
| Âge | non significatif | non significatif |

Dans les deux approches, le risque de décès est plus faible chez les femmes et augmente avec le score ECOG, à âge égal. Le test global des risques proportionnels n'est pas rejeté (p = 0,29). Le paramètre de forme de la loi de Weibull vaut environ 1,68, ce qui indique un risque qui croît avec le temps.

![Courbes de Kaplan-Meier selon le sexe](images/survie-km-sexe.png)

![Vérification prédictive a posteriori de la fonction de survie](images/survie-verification-posterior.png)

![Résidus de Schoenfeld](images/survie-schoenfeld.png)

## Contenu du dépôt

- `regression_survie.Rmd` : analyse complète et rapport.
- `images/` : figures utilisées dans ce README.

## Reproduire l'analyse

Les packages nécessaires sont `tidyverse`, `survival`, `survminer`, `coxme`, `rstanarm`, `gtsummary`, `knitr`, `kableExtra`, `skimr`, `gridExtra` et `corrplot`. Ouvrir le fichier `.Rmd` dans RStudio et le compiler avec `Knit`.
