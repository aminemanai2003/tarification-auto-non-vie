# Tarification automobile non-vie en R

[![R](https://img.shields.io/badge/R-4.5-276DC3?logo=r&logoColor=white)](https://www.r-project.org/)
[![Actuariat](https://img.shields.io/badge/actuariat-non--vie-1F3864)](rapport/rapport.md)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-2ea44f.svg)](LICENSE)

Projet actuariel reproductible consacré à la tarification automobile. L’étude utilise les jeux de données publics `freMTPL2freq` et `freMTPL2sev` pour construire une approche fréquence–sévérité, analyser les sinistres graves et calculer des primes pures segmentées.

> **English summary:** Reproducible R project for French motor insurance pricing using `freMTPL2`.

## Périmètre et données

| Bloc | Données | Rôle dans le projet |
|---|---|---|
| Tarification | `freMTPL2freq` — 677 991 polices | Fréquence, segmentation et prime pure |
| Sévérité | `freMTPL2sev` — 26 444 sinistres | Coût moyen et valeurs extrêmes |

Les données sont distribuées par le package R [`CASdatasets`](https://cas.uqam.ca/) et ne sont pas incluses dans le dépôt.

## Méthodes

- **Fréquence :** Poisson, binomiale négative, surdispersion et test du Khi-deux.
- **Sévérité :** Gamma, lognormale, diagnostics d’adéquation et analyse de queue par Pareto/Hill.
- **Tarification :** GLM Poisson avec exposition, GLM Gamma et relativités tarifaires.

## Résultats reproduits

| Étape | Résultat |
|---|---|
| Fréquence | Surdispersion `V/E = 1,08`; la binomiale négative améliore l’AIC par rapport à Poisson |
| Queue de sévérité | Estimateur de Hill `α ≈ 1,17`, à interpréter comme un diagnostic sensible au seuil |
| Prime pure GLM | Écart agrégé inférieur à `0,2 %` par rapport au burning cost, sur les données d’ajustement |
| Scénario de prime commerciale | Ratio combiné illustratif d’environ `96 %` sous les hypothèses de chargement retenues |

Les résultats tarifaires sont calculés sur les données utilisées pour l’ajustement des modèles.

![Relativités de fréquence](output/figures/05_relativites_frequence.png)

![Décomposition de la prime commerciale](output/figures/06_decomposition_prime.png)

## Documentation

- [Rapport détaillé](rapport/rapport.md)
- [Pipeline complet](R/run_all.R)
- [Tables générées](output/tables)
- [Figures générées](output/figures)

## Reproduire l’analyse

Prérequis : R 4.5 ou version compatible.

```r
install.packages("renv")
renv::restore()
```

Puis, depuis la racine du dépôt :

```bash
Rscript R/run_all.R
Rscript R/render_report.R
```

Les figures et tables sont régénérées dans `output/`. Le fichier `renv.lock` fixe les versions R et des packages utilisées pour la vérification.

## Structure

```text
R/                  scripts numérotés et pipeline complet
rapport/            rapport source R Markdown et rendu Markdown
output/figures/     graphiques générés
output/tables/      résultats tabulaires générés
```

## Limites

- Les performances tarifaires ne sont pas évaluées sur un jeu de test temporel ou externe.
- Le seuil de sinistres graves et l’estimation de Hill demandent une analyse de sensibilité plus complète.
- Les chargements commerciaux sont des hypothèses pédagogiques, pas des paramètres observés chez un assureur.

## Auteur et licence

Projet réalisé par [Amine Manai](https://github.com/aminemanai2003), étudiant en M1 Actuariat à Le Mans Université et en double diplôme avec le cursus d’ingénierie Data Science d’ESPRIT.

Code distribué sous [licence MIT](LICENSE). Les jeux de données restent soumis aux conditions de leurs fournisseurs respectifs.
