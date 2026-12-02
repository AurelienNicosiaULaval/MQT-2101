# Questions courtes pour une deuxième tentative

Vous pouvez garder cette série facultative pour une autre journée. Comptez environ 30 minutes pour répondre sur papier, sans notes ni IA, puis 20 minutes pour vous corriger. Pour les « vrai ou faux », justifiez votre réponse en une ou deux phrases. Si l’énoncé est faux, corrigez-le.

## Vrai ou faux

1.  Si les relevés sont quotidiens, une prévision faite mardi soir pour vendredi a un horizon de trois jours.
2.  Si la case d’octobre est vide dans le registre des ventes, on peut inscrire zéro vente pour ce mois.
3.  Une série peut présenter chaque été un creux tout en augmentant d’une année à l’autre.
4.  Avec une série quotidienne et un cycle de sept jours, la méthode naïve saisonnière utilise la valeur du dimanche pour prévoir celle du lundi suivant.
5.  Dans le lissage exponentiel simple, donner un poids de 0,90 à la nouvelle observation revient à conserver 90 % du niveau précédent.
6.  Si toutes les erreurs valent −4 kg, la MAE et la RMSE valent toutes deux 4 kg.
7.  Dans le calcul de la RMSE, une erreur de 8 ajoute autant à la somme des carrés que deux erreurs de 4 réunies.
8.  Pour évaluer une règle de commande qui utilise la météo, on peut se servir du bulletin météo archivé au moment où il fallait commander.
9.  Un intervalle de prédiction à 90 % pour les entrées de samedi vise le nombre de personnes qui se présenteront ce samedi-là.
10. Si une barre dépasse les pointillés du graphique d’autocorrélation des résidus, on peut en conclure qu’une promotion explique ces écarts.
11. À scores inchangés, relever le seuil d’une règle « score ≥ seuil » peut laisser exactement les mêmes alertes.
12. Une précision de 80 % signifie que 80 % de tous les cas réellement positifs ont été détectés.

## Questions à choix multiples

Une seule réponse convient à chaque situation.

1.  Mardi soir, vous estimez combien de personnes viendront jeudi. Quelle est l’origine de la prévision?

    - A. Le jeudi
    - B. Le mardi soir
    - C. Le total des entrées

2.  Dans une décomposition additive en litres, que signifie une composante saisonnière de +12?

    - A. Un facteur de 12
    - B. Une hausse de 12 %
    - C. Un supplément de 12 litres par rapport à la tendance pour cette saison

3.  Les trois derniers relevés sont 9, 15 et 24. Que prévoit une moyenne mobile arrière de deux relevés?

    - A. 19,5
    - B. 16
    - C. 24

4.  Le niveau précédent est 40, l’observation vaut 60 et le nouveau niveau vaut 45. Quel poids a reçu l’observation?

    - A. 0,75
    - B. 0,50
    - C. 0,25

5.  Les trois erreurs, calculées en soustrayant la prévision de la valeur observée, valent −4, +2 et +2. Quel résultat obtenez-vous?

    - A. Le ME vaut 0 et la MAE vaut 8/3
    - B. Les deux mesures valent 0
    - C. Le ME et la MAE valent 8/3

6.  Une unité manquante coûte quatre fois plus cher qu’une unité en trop. Quel critère traduit le mieux ce coût?

    - A. La proportion d’erreurs positives seulement
    - B. Une perte qui pondère différemment le manque et le surplus
    - C. La RMSE dans tous les cas

7.  Vous avez utilisé les observations de mars pour choisir entre deux méthodes. Comment évalueriez-vous la méthode retenue?

    - A. Modifier la méthode en fonction des erreurs de mars, puis recalculer les erreurs pour ces mêmes dates.
    - B. Calculer son erreur sur les seules journées de mars où elle a battu la référence.
    - C. L’appliquer telle quelle à une nouvelle période et la comparer à la référence sur les mêmes dates.

8.  Pour une série mensuelle, une barre positive ressort au retard 12 dans l’ACF des résidus. Quelle comparaison permet d’examiner ce résultat?

    - A. Comparer les résidus de janvier et de décembre de la même année.
    - B. Comparer, pour chaque mois, son résidu à celui du même mois un an plus tôt.
    - C. Comparer les valeurs prévues aux valeurs observées pour un seul mois.

9.  Le centre culturel ignore encore si une activité aura lieu. Comment estimer la différence de fréquentation que le modèle associe à sa tenue?

    - A. Comparer un jour d’activité par beau temps à un jour sans activité sous la pluie.
    - B. Calculer une prévision avec l’activité et une autre sans elle, en gardant les autres conditions identiques.
    - C. Utiliser le nombre final d’entrées comme s’il était déjà connu.

10. Sur 18 demandes non urgentes, un service en signale 3. Quelle est la spécificité de la règle?

    - A. 3/18
    - B. 15/21
    - C. 15/18

11. Une équipe peut examiner 10 dossiers. Neuf scores dépassent 0,70 et deux autres valent exactement 0,70. Comment remplir les dix places en donnant priorité aux scores les plus élevés?

    - A. Retenir tous les scores supérieurs ou égaux à 0,70.
    - B. Retenir seulement les scores strictement supérieurs à 0,70.
    - C. Retenir les neuf premiers et départager les deux ex æquo selon un critère fixé à l’avance.

12. Dans les données passées, les incidents étaient plus fréquents parmi les dossiers signalés. Comment peut-on utiliser ce résultat?

    - A. Garantir qu’une intervention empêchera l’incident
    - B. Identifier un groupe à surveiller et évaluer séparément l’effet de l’intervention
    - C. Mesurer directement le nombre d’incidents évités

## Corriger sa tentative

> **TIP:**
>
> 1.  **Vrai.** À partir de mardi soir, on compte mercredi, jeudi, puis vendredi.
> 2.  **Faux.** Une case vide peut correspondre à un oubli de saisie. Avant d’inscrire zéro, il faut vérifier qu’il n’y a vraiment eu aucune vente.
> 3.  **Vrai.** La fréquentation peut baisser chaque année entre le printemps et l’été, alors que, d’un été à l’autre, elle augmente.
> 4.  **Faux.** Pour prévoir le lundi avec un cycle de sept jours, on reprend la valeur du lundi précédent, si elle est disponible.
> 5.  **Faux.** Le poids de la nouvelle observation vaut 0,90. Celui du niveau précédent vaut 0,10.
> 6.  **Vrai.** Prendre la moyenne des valeurs absolues donne 4. Prendre la racine de la moyenne des carrés donne aussi 4.

> **TIP:**
>
> 7.  **Faux.** Le carré de 8 vaut 64. Deux carrés de 4 totalisent 32.
> 8.  **Vrai.** Le bulletin archivé donne la météo qu’on prévoyait au moment de commander. Pour reproduire la décision, il faut aussi ajuster le modèle avec les seules données connues à cette date.
> 9.  **Vrai.** L’intervalle vise la fréquentation d’un samedi particulier. Même avec une procédure bien calibrée à 90 %, la valeur observée peut se trouver hors de l’intervalle.
> 10. **Faux.** Cette barre suggère un lien entre des résidus séparés par un certain nombre de périodes. Pour examiner le rôle d’une promotion, il faudrait notamment savoir à quelles dates elle a eu lieu.
> 11. **Vrai.** Par exemple, si aucun score ne se trouve entre 0,50 inclus et 0,55 exclu, passer du seuil de 0,50 à celui de 0,55 conserve les mêmes alertes.
> 12. **Faux.** La précision a pour dénominateur les cas signalés. La détection parmi tous les positifs correspond à la sensibilité.

> **TIP:**
>
> 1.  **B.** L’origine est le moment où la prévision est produite avec l’information disponible.
> 2.  **C.** Une composante additive est exprimée dans l’unité de la série.
> 3.  **A.** On calcule (15 + 24)/2. Le relevé de 9 est trop ancien pour entrer dans une moyenne calculée sur les deux derniers relevés.
> 4.  **C.** L’observation dépasse l’ancien niveau de 20. Le nouveau niveau n’a augmenté que de 5. Le lissage a donc retenu 5/20 de l’écart, soit 0,25.
> 5.  **A.** Les deux erreurs de +2 compensent celle de −4. Leur moyenne est nulle. En valeur absolue, on obtient (4 + 2 + 2)/3 = 8/3.
> 6.  **B.** Il faut tenir compte à la fois de la taille de l’écart et du tarif qui correspond à son sens.

> **TIP:**
>
> 7.  **C.** Les résultats de mars ont déjà influencé le choix. Une période ultérieure gardée en réserve permet de voir comment la méthode se comporte sur d’autres dates.
> 8.  **B.** Le retard 12 relie janvier à janvier, février à février, et ainsi de suite. De janvier à décembre d’une même année, il n’y a que onze mois d’écart.
> 9.  **B.** Si l’on change aussi la météo, l’écart entre les deux prévisions tient à la fois à l’activité et au temps qu’il fait. Pour isoler la différence que le modèle associe à l’activité, on garde la même météo.
> 10. **C.** Sur les 18 demandes non urgentes, 3 ont été signalées par erreur. Les 15 autres ont été correctement écartées, d’où une spécificité de 15/18.
> 11. **C.** Le seuil inclusif donne onze dossiers et le seuil strict en donne neuf. Il reste une place pour les deux dossiers à égalité. On peut, par exemple, retenir le plus ancien des deux si les dates de dépôt sont distinctes.
> 12. **B.** Les dossiers signalés constituent un groupe à surveiller. Pour savoir si intervenir prévient des incidents, il faut aussi étudier ce qui se serait passé sans intervention.

[Accueil du module](../../modules/preparation-examen-final/index.llms.md) · [Choisir deux points à reprendre](../../modules/preparation-examen-final/autoevaluation.llms.md)
