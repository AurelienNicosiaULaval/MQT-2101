# Huit mini-cas à résoudre

Comptez environ 80 minutes pour les huit cas. Vous pouvez consulter vos notes et faire vos calculs sur papier. Lorsqu’on vous demande un conseil, citez le résultat sur lequel vous vous appuyez. Les corrigés se trouvent après le dernier cas. Toutes les situations sont fictives.

### A. Une saison creuse à la piscine

À la fin d’août, une piscine veut prévoir sa fréquentation d’octobre. Elle a enregistré 1 200 entrées en août et 810 en octobre dernier. Dans une décomposition additive, la composante saisonnière d’octobre vaut $`-140`$ entrées. Quel est l’horizon de la prévision? Que donnent la méthode naïve et la méthode naïve saisonnière? Expliquez ce que représente le nombre $`-140`$.

### B. Une brusque hausse des commandes

Au cours des quatre derniers jours, les clients d’un entrepôt ont commandé 18, 20, 22 et 36 caisses. Avant le dernier relevé, le niveau lissé était de 21 caisses. Pour demain, calculez la moyenne mobile sur trois jours, puis la prévision par lissage exponentiel simple avec $`\alpha=0{,}20`$. Si les commandes se maintiennent à 36 caisses par jour, comment le niveau lissé évoluera-t-il? Le dernier relevé suffit-il à conclure que la hausse durera?

### C. Choisir une règle de préparation

Une cuisine compare deux règles pour préparer ses plateaux. Sur trois services, les erreurs (demande moins prévision) sont $`(0,0,6)`$ avec P et $`(3,-3,3)`$ avec Q. Le chef choisirait Q pour éviter de manquer six plateaux lors d’un même service. La comptable préfère P pour son coût. Un plateau manquant coûte 5 dollars et un plateau en trop, 1 dollar. Vérifiez leurs arguments à l’aide du ME, de la MAE, de la RMSE et du coût moyen. Si le prix d’un plateau manquant doublait, la comptable devrait-elle changer d’avis? Expliquez sans reprendre tous les calculs.

### D. Un modèle qui connaît déjà la météo de demain

Chaque soir, un aréna prévoit sa consommation d’électricité du lendemain. En reprenant les données de l’hiver dernier, un analyste obtient une MAE inférieure de 12 kWh à celle de la méthode de référence. Il a toutefois utilisé la température mesurée le jour même de la consommation. Comment referiez-vous la comparaison avec les renseignements dont l’aréna disposait réellement? Sur les jours ayant servi à ajuster le modèle, l’ACF des résidus vaut $`-0{,}38`$ au retard 1, sous la bande indicative de $`-0{,}20`$. Comment interprétez-vous ce résultat pour deux jours consécutifs?

### E. Un service de dépannage

Sur 60 demandes de dépannage, 15 nécessitaient une visite urgente. Le service en a signalé 18, dont 12 étaient urgentes. Reconstituez les quatre cases de la matrice de confusion (VP, FP, VN et FN). Calculez la sensibilité, la spécificité et la précision. L’équipe peut faire 16 visites. Si elle retire deux des 18 demandes signalées, combien d’urgences verra-t-elle dans le meilleur cas? Et dans le pire?

### F. Que dire au responsable des stocks?

Un entrepôt reçoit des livraisons ordinaires et des livraisons urgentes. Avant chacune, il annonce un intervalle de prédiction à 90 % pour la quantité à recevoir. La quantité reçue est tombée dans l’intervalle pour 17 des 20 livraisons. Pour les 12 livraisons ordinaires, la quantité reçue était toujours dans l’intervalle annoncé. « On est près de 90 %, on peut garder les mêmes intervalles pour les urgences », conclut le responsable. Que lui répondriez-vous? Appuyez votre avis sur les deux types de livraison. S’il décide d’élargir les intervalles pour les urgences, expliquez comment il pourrait évaluer ce changement.

### G. Une journée manquante au comptoir

Un comptoir a reçu 32 commandes lundi, 35 mardi, 39 jeudi et 42 vendredi. Mercredi, le comptoir était ouvert, mais le relevé a été perdu. Mercredi soir, le comptoir veut prévoir les commandes de jeudi à partir de la moyenne des deux derniers jours civils. Peut-il faire ce calcul? Une collègue propose de remplacer mercredi par la moyenne de mardi et jeudi. Expliquez pourquoi cette solution pose problème et proposez une règle que le comptoir aurait pu appliquer mercredi soir.

### H. Prévoir l’achalandage de la patinoire

Pendant 30 jours, une patinoire a prévu sa fréquentation avec deux méthodes. Chaque jour, avant l’ouverture, chacune donnait un intervalle de prédiction à 90 %. La méthode A a couvert la fréquentation observée 27 jours sur 30, avec une largeur moyenne de 80 entrées. Pour B, les chiffres sont de 28 jours et de 210 entrées. Le responsable préfère B parce qu’elle a couvert une journée de plus. Comparez les deux méthodes en tenant compte du nombre de jours couverts et de la largeur des intervalles. Que voudriez-vous vérifier avant de lui recommander une méthode?

## Solutions commentées

> **TIP:**
>
> À la fin d’août, l’horizon est de deux mois pour prévoir octobre. La méthode naïve reprend les 1 200 entrées d’août. La méthode naïve saisonnière reprend les 810 entrées d’octobre dernier. La composante de $`-140`$ indique qu’en octobre, la saisonnalité abaisse de 140 entrées le niveau attendu par rapport à la tendance. Pour en tirer une prévision, il faudrait aussi connaître la tendance prévue pour octobre.

> **TIP:**
>
> La moyenne mobile donne $`(20+22+36)/3=26`$ caisses. Le lissage donne $`0{,}20(36)+0{,}80(21)=24`$ caisses. Il n’a comblé que le cinquième de l’écart entre 21 et 36. Si les commandes restent à 36, le niveau lissé s’en rapprochera peu à peu. Pour l’instant, une seule journée de forte demande figure au registre.

> **TIP:**
>
> Pour P, le ME et la MAE valent 2 plateaux et la RMSE vaut $`\sqrt{12}\approx3{,}46`$ plateaux. Pour Q, le ME vaut 1 plateau, la MAE et la RMSE valent 3 plateaux. La MAE favorise P. La RMSE favorise Q, dont la plus grosse erreur est de 3 plateaux au lieu de 6. Chaque règle laisse six plateaux manquants sur les trois services. Q laisse aussi trois plateaux en trop. P coûte donc 10 dollars par service, contre 11 pour Q. Doubler le prix du manque augmente les deux factures du même montant.

> **TIP:**
>
> Utilisez les bulletins météo émis la veille ou un modèle sans température. Comparez les méthodes sur les mêmes jours, avec les données connues la veille de chacun. Le gain de 12 kWh reste à confirmer. Au retard 1, le signe négatif suggère qu’un résidu élevé tend à être suivi d’un résidu plus faible, et inversement. Examinez les dates où ces écarts se produisent.

> **TIP:**
>
> Sur 15 urgences, 12 ont été signalées (VP) et 3 ont été manquées (FN). Les autres demandes se répartissent entre 6 fausses alertes (FP) et 39 vrais négatifs (VN). La sensibilité vaut $`12/15=80\,\%`$, la spécificité $`39/45\approx86{,}7\,\%`$ et la précision $`12/18\approx66{,}7\,\%`$. Retirer deux fausses alertes laisse 12 urgences sur la liste. Retirer deux urgences n’en laisse que 10.

> **TIP:**
>
> L’intervalle couvre 17 livraisons sur 20 (85 %), dont les 12 ordinaires. Pour les urgences, il n’en couvre donc que 5 sur 8 (62,5 %). Huit urgences, c’est peu pour juger la méthode. Avant de changer, comparez les deux intervalles sur les mêmes livraisons urgentes à venir. Vérifiez la couverture et la largeur moyenne de chacun.

> **TIP:**
>
> Il faudrait les commandes de mardi et de mercredi. Mercredi soir, la seconde valeur manque. Utiliser les 39 commandes du jeudi pour la reconstituer reviendrait à se servir du résultat qu’on cherche à prévoir. Une solution de repli serait de reprendre le dernier total connu, soit 35 commandes mardi. Gardez une mention du relevé manquant et vérifiez comment cette règle se comporte les autres fois où un relevé manque.

> **TIP:**
>
> A couvre 90 % des journées et B environ 93,3 %. B couvre une journée de plus, mais ses intervalles sont en moyenne plus larges de 130 entrées. Une telle fourchette aide-t-elle encore à prévoir le personnel nécessaire? Regardez aussi quels jours échappent à chaque méthode. Si l’on écarte A, il faut savoir ce que coûte une journée mal couverte et si un intervalle de 210 entrées permet encore de planifier les quarts de travail. Vérifiez ensuite la méthode retenue sur de nouvelles journées.

[Accueil du module](../../modules/preparation-examen-final/index.llms.md) · [Passer à la pratique individuelle](../../modules/preparation-examen-final/pratique.llms.md)
