# Démonstrations avec R

Prévoyez 45 minutes. Les trois exemples utilisent des données fictives et fonctionnent séparément avec R de base. Avant d’exécuter chaque bloc, essayez de répondre à la question sur papier.

## Et si le décompte du samedi était incomplet?

Samedi soir, la billetterie a compté 94 entrées. La moyenne mobile et le lissage exponentiel prévoient tous deux 80 entrées pour dimanche. On s’aperçoit que 10 entrées du samedi ont été oubliées. Les deux méthodes donneront-elles encore la même prévision?

``` r
jours <- c(jeudi = 66, vendredi = 80, samedi = 94)
niveau_vendredi <- 74
alpha <- 0.30
prevoir <- function(entrees) {
  c(moyenne_mobile = mean(entrees),
    lissage = alpha * unname(tail(entrees, 1)) + (1 - alpha) * niveau_vendredi)
}
corrige <- jours
corrige["samedi"] <- corrige["samedi"] + 10
rbind(registre = prevoir(jours), apres_correction = prevoir(corrige))
```

                     moyenne_mobile lissage
    registre               80.00000      80
    apres_correction       83.33333      83

Dans la moyenne mobile, le samedi compte pour un tiers. Les 10 entrées oubliées relèvent donc la prévision de 10/3 entrées. Avec le lissage, le samedi compte pour 30 % et la prévision augmente de 3 entrées. Dans le code, remplacez `alpha <- 0.30` par `alpha <- 0.70`. De combien la correction du registre devrait-elle alors faire monter la prévision lissée? Relancez le bloc pour vérifier.

## Quelle erreur coûte le plus cher à la billetterie?

Pendant quatre soirs, la billetterie a comparé deux façons de prévoir les entrées. Les prévisions ont été faites à la même heure pour les mêmes spectacles. Une place manquante coûte 4 dollars et une place en trop, 1 dollar. Avant de lancer le code, regardez les écarts des méthodes A et B. Laquelle donne les prévisions les plus proches des entrées réelles? Laquelle coûte le moins cher?

``` r
observe <- c(40, 52, 48, 60)
previsions <- list(A = c(37, 49, 45, 57), B = c(44, 56, 52, 64))
mesurer <- function(prevu) {
  erreur <- observe - prevu
  c(ME = mean(erreur), MAE = mean(abs(erreur)),
    RMSE = sqrt(mean(erreur^2)),
    cout_moyen = mean(4 * pmax(erreur, 0) + pmax(-erreur, 0)))
}
t(vapply(previsions, mesurer, numeric(4)))
```

      ME MAE RMSE cout_moyen
    A  3   3    3         12
    B -4   4    4          4

Avec A, il manque trois places chaque soir. Avec B, il en reste quatre. La MAE favorise A (3 places contre 4), alors que B coûte moins cher (4 dollars par soir contre 12). Dans le calcul de `cout_moyen`, remplacez 4 par 1 pour ramener le coût d’une place manquante à 1 dollar. Quelle méthode choisiriez-vous à ce tarif? Comment le vérifieriez-vous sur les prochains spectacles?

## Combien de spectacles peut-on suivre?

Pour huit spectacles passés, vous connaissez le score calculé la veille et vous savez si la salle a affiché complet. La billetterie pouvait suivre quatre spectacles au maximum. Combien en aurait-elle suivi au seuil de 0,60? Faites le compte avant de lancer le code.

``` r
score <- c(0.86, 0.77, 0.62, 0.58, 0.55, 0.43, 0.32, 0.16)
complet <- c(TRUE, FALSE, TRUE, TRUE, FALSE, TRUE, FALSE, FALSE)
evaluer <- function(seuil) {
  signale <- score >= seuil
  vp <- sum(signale & complet)
  c(alertes = sum(signale), vraies_alertes = vp,
    sensibilite = vp / sum(complet),
    precision = if (any(signale)) vp / sum(signale) else NA_real_)
}
resultats <- rbind(evaluer(0.60), evaluer(0.55), evaluer(0.58))
rownames(resultats) <- c("0,60", "0,55", "0,58")
round(resultats, 2)
```

         alertes vraies_alertes sensibilite precision
    0,60       3              2        0.50      0.67
    0,55       5              3        0.75      0.60
    0,58       4              3        0.75      0.75

Au seuil de 0,60, deux des trois spectacles signalés ont affiché complet. À 0,55, il aurait fallu en suivre cinq. À 0,58, la billetterie aurait pu suivre les quatre spectacles signalés et en aurait repéré trois sur les quatre qui ont affiché complet. Ces huit spectacles ont servi à comparer les seuils. Pour tester le seuil de 0,58, gardez-le pour les prochains spectacles. Notez combien il faudra en suivre, puis vérifiez lesquels ont affiché complet, y compris parmi ceux qui n’avaient pas été signalés.

## À refaire sur papier

Recopiez les huit scores. Donnez un seuil qui ne déclenche aucune alerte. Sur ces huit spectacles, pourquoi la précision serait-elle alors indéfinie et la sensibilité égale à zéro?

[Accueil du module](../../modules/preparation-examen-final/index.llms.md) · [Résoudre les huit mini-cas](../../modules/preparation-examen-final/exercices.llms.md)
