# Synthèse guidée \| Le centre culturel

Prévoyez environ 40 minutes. Commencez par calculer sur papier combien de spectateurs vous attendriez dimanche. Vous pourrez ensuite comparer votre prévision aux quatre méthodes de la billetterie.

## Prévoir la fréquentation du dimanche

### Quelles données a-t-on le samedi soir?

Le centre culturel présente un spectacle par soir. Ce samedi, à la fermeture de la billetterie, la responsable consulte le registre des entrées. Elle connaît déjà le résultat de ce samedi et celui du dimanche précédent. Que donnerait chacune de ces deux valeurs comme prévision pour demain? Les données sont fictives.

| Semaine    | Jeudi | Vendredi | Samedi |  Dimanche |
|:-----------|------:|---------:|-------:|----------:|
| Précédente |    62 |       75 |     90 |        68 |
| Courante   |    66 |       80 |     94 | À prévoir |

Ici, une observation correspond à une représentation. La cible est le nombre d’entrées de dimanche. La responsable fait sa prévision samedi soir (l’origine), un jour avant le spectacle (l’horizon). Si une case du registre était vide, il faudrait vérifier si la salle était fermée ou si le décompte manquait. Le tableau permet d’essayer plusieurs méthodes. Il faudrait toutefois observer plusieurs fins de semaine pour savoir si le samedi attire habituellement plus de monde que le dimanche.

| Méthode | Calcul à la fermeture du samedi | Prévision du dimanche |
|:---|:---|---:|
| Méthode naïve | Reprendre le nombre d’entrées du samedi. | 94 entrées |
| Méthode naïve saisonnière | Pour un cycle de sept jours, reprendre le nombre d’entrées du dimanche précédent. | 68 entrées |
| Moyenne mobile arrière de trois jours | Faire la moyenne des entrées de jeudi, vendredi et samedi. | $`(66+80+94)/3=80`$ entrées |
| Lissage exponentiel simple (SES) | Combiner le niveau lissé de vendredi (74 entrées) et les entrées de samedi, avec un poids $`\alpha=0{,}30`$. | $`0{,}30(94)+0{,}70(74)=80`$ entrées |

Les deux méthodes donnent 80 entrées, mais elles réagissent différemment à une correction du registre. Une entrée ajoutée au total de samedi relève la moyenne mobile d’un tiers d’entrée et la prévision par lissage de 0,30 entrée. Aucune des deux méthodes ne distingue ici un samedi d’un dimanche.

### Lire un effet de calendrier

Supposons que le centre utilise le modèle $`\widehat y_t=50+0{,}4t+12I_{\mathrm{samedi}}`$, où $`t`$ compte les jours et l’indicateur vaut 1 le samedi, 0 les autres jours. Le vendredi d’indice 19, la prévision est de $`57{,}6`$ entrées. Le lendemain, elle passe à 70. D’où viennent les $`12{,}4`$ entrées de plus? La tendance ajoute $`0{,}4`$ entrée en un jour et l’indicateur du samedi en ajoute 12.

Dans une décomposition additive, une composante saisonnière de $`-8`$ entrées signifie que la fréquentation attendue ce jour-là se situe huit entrées sous la tendance. Le nombre réel d’entrées peut être plus élevé ou plus faible.

## Évaluer une prévision et ses limites

### Combien coûte une erreur de prévision?

Avant chacun de trois spectacles, la billetterie a prévu le nombre d’entrées pour le lendemain. Ses prévisions étaient de 66, 83 et 77 entrées. Les trois soirs, on en a compté 70, 80 et 78. Le premier soir, combien de personnes de plus ou de moins que prévu se sont présentées?

Le premier soir, 70 personnes sont venues alors que la billetterie en attendait 66. Avec la convention $`e_t=y_t-\widehat y_t`$, l’erreur vaut donc $`+4`$ entrées. Les deux soirs suivants, elle vaut $`-3`$, puis $`+1`$.

| Mesure | Calcul sur les trois soirs | Lecture |
|:---|:---|:---|
| ME, erreur moyenne | $`(4-3+1)/3\approx0{,}67`$ | En moyenne, le centre a prévu 0,67 entrée de moins que la fréquentation réelle. |
| MAE, erreur absolue moyenne | $`(4+3+1)/3\approx2{,}67`$ | Sans tenir compte du sens de l’erreur, la prévision s’écarte en moyenne de 2,67 entrées de la valeur observée. |
| RMSE, racine de l’erreur quadratique moyenne | $`\sqrt{(16+9+1)/3}\approx2{,}94`$ | La mise au carré donne davantage de poids à l’écart de quatre entrées du premier soir. |

S’il manque une place, le centre perd 4 dollars. Une place prévue en trop lui coûte 1 dollar. Les erreurs des trois soirs lui ont donc coûté 16, 3 et 4 dollars, soit $`(16+3+4)/3\approx7{,}67`$ dollars par soir. Pour choisir entre deux méthodes, calculez ce même coût pour l’autre méthode sur les mêmes spectacles.

### Comment vérifier si une méthode fait mieux?

1.  Replacez-vous à la veille de chaque spectacle. Ajustez le modèle avec les données connues ce soir-là. Calculez aussi la prévision de référence pour le même spectacle, au même horizon.
2.  Comparez les erreurs des deux méthodes sur les mêmes dates. Si vous utilisez ces résultats pour choisir une méthode ou régler un paramètre, notez quelles dates ont servi à ce choix.
3.  Gardez la méthode choisie et mesurez ses erreurs sur des spectacles ultérieurs. Si vous annoncez un intervalle de prédiction à 90 %, relevez aussi la proportion de spectacles dont la fréquentation tombe dans l’intervalle annoncé la veille. C’est cette proportion qui devrait approcher 90 % sur un grand nombre de spectacles comparables si les intervalles sont bien calibrés.

### Utiliser ce qu’on sait la veille

Le centre prévoit 72 spectateurs si un groupe scolaire ne vient pas et 92 s’il vient. Sa venue a une chance sur quatre de se confirmer. La moyenne des deux scénarios, pondérée par leurs probabilités, est donc de 77 spectateurs. La veille, le groupe n’a pas confirmé sa venue. Pour tester ces prévisions sur des spectacles passés, il faut reprendre les renseignements dont on disposait avant chacun.

La billetterie a déjà prévu 80 places. Pour cet exercice, supposez que chaque scénario se réalise exactement comme prévu. Ouvrir une rangée de 12 places coûte 10 dollars. Sinon, chaque place manquante coûte 4 dollars. Faut-il ouvrir la rangée? Sans elle, il ne manque des places que si le groupe vient. Le coût moyen est alors de $`0{,}25 \times 12 \times 4 = 12`$ dollars. Il vaut donc la peine d’ouvrir la rangée, même si la demande moyenne reste sous 80 places.

## Quels spectacles risquent d’afficher complet?

La billetterie veut savoir quels spectacles afficheront complet. Dans cette analyse, un spectacle qui affiche complet appartient à la classe positive. Pour chaque spectacle, le modèle estime la probabilité que toutes les places soient vendues. Avec un score de 0,65, cette probabilité est estimée à 65 %. Si la billetterie fixe le seuil à 0,60, elle signale ce spectacle.

Dans le tableau, VP et VN désignent les vrais positifs et les vrais négatifs. FP désigne les fausses alertes (faux positifs) et FN les spectacles complets qui ont échappé à la règle (faux négatifs).

| Sur 50 représentations passées | Complète | Places restantes | Total |
|:-------------------------------|---------:|-----------------:|------:|
| Signalée                       |  12 (VP) |           4 (FP) |    16 |
| Non signalée                   |   8 (FN) |          26 (VN) |    34 |
| Total                          |       20 |               30 |    50 |

| Question à se poser | Calcul | Interprétation |
|:---|:---|:---|
| Parmi les 20 spectacles qui ont affiché complet, combien avait-on repérés? | Sensibilité $`=12/20`$ | 60 % des spectacles complets ont été signalés. |
| Parmi les 30 spectacles où il restait des places, combien n’ont pas été signalés? | Spécificité $`=26/30`$ | Environ 87 % n’ont pas déclenché de fausse alerte. |
| Parmi les 16 spectacles signalés, combien ont affiché complet? | Précision $`=12/16`$ | 75 % des alertes étaient justifiées. |

### Et si la billetterie ne peut suivre que 15 spectacles?

Avec 16 alertes pour 15 places de suivi, le score du dernier spectacle retenu devient important. Si le spectacle écarté a affiché complet, on garde 11 alertes justifiées sur 15. Sinon, on en garde 12. Le tableau seul ne permet pas de trancher. Pour reproduire le choix, il faut conserver les scores et prévoir comment départager les ex æquo.

Pour une même liste de scores, relever le seuil peut réduire le nombre d’alertes. On risque aussi de laisser passer des spectacles qui afficheront complet. Et si les scores changent la semaine prochaine, le même seuil pourrait de nouveau donner plus de 15 alertes.

### Que dire à la responsable de la billetterie?

Que recommanderiez-vous à la responsable, sachant que son équipe peut suivre 15 spectacles?

> « Avec un seuil de 0,60, on aurait repéré 12 des 20 spectacles qui ont affiché complet. Il aurait toutefois fallu en suivre 16, soit un de trop pour votre équipe. Pour les prochaines représentations, je vous propose de suivre les 15 spectacles les mieux classés. On pourra ensuite compter combien ont affiché complet parmi ceux qu’on a écartés. »

Si la billetterie ajoute une représentation pour les spectacles signalés, comment saura-t-elle si cette décision a changé les ventes? Pour estimer cet effet, il faudrait pouvoir comparer les ventes avec et sans représentation supplémentaire dans des situations comparables.

## Lire deux graphiques

### Les étés du centre culturel

Chaque point indique le nombre moyen d’entrées par spectacle au cours d’un trimestre. Entre quels trimestres la fréquentation baisse-t-elle chaque année? Si vous comparez les étés entre eux, voyez-vous la même baisse?

![Entrées moyennes du T1 au T4, en 2023 : 66, 79, 53 et 71. En 2024 : 70, 85, 59 et 77. En 2025 : 77, 91, 64 et 81.](media/entrees.png)

> **TIP:**
>
> Du deuxième au troisième trimestre de 2025, la fréquentation passe de 91 à 64 entrées par spectacle. On retrouve un creux au troisième trimestre les deux années précédentes. Pourtant, d’un été à l’autre, la moyenne monte de 53 à 59, puis à 64 entrées. Pour prévoir les étés à venir, on pourrait comparer un modèle avec tendance et effet du trimestre à la méthode naïve saisonnière.

### Les résidus sont-ils liés d’une semaine à l’autre?

La fonction d’autocorrélation (ACF) mesure le lien entre les résidus à différents retards. Ici, le modèle prévoit les entrées par jour. Les lignes pointillées sont à $`\pm0{,}20`$. À quel retard une barre dépasse-t-elle les pointillés? À combien de jours correspond ce retard, et que chercheriez-vous dans le registre des entrées?

![Aux retards 1 à 9 jours, l’ACF vaut 0,06, −0,08, 0,03, −0,11, 0,08, 0,02, 0,41, −0,07 et 0,05. Les repères sont à plus et moins 0,20.](media/acf.png)

> **TIP:**
>
> Au retard 7, l’autocorrélation est d’environ $`+0{,}41`$. Un résidu supérieur à la moyenne tend donc à être suivi, sept jours plus tard, d’un autre résidu supérieur à la moyenne. Le même raisonnement vaut pour deux résidus inférieurs à la moyenne. Regardez d’abord si les écarts reviennent les mêmes jours de la semaine. Essayez ensuite un effet du jour et comparez les deux modèles sur des dates ultérieures.

[Accueil du module](../../modules/preparation-examen-final/index.llms.md) · [Passer aux démonstrations avec R](../../modules/preparation-examen-final/demonstrations.llms.md)
