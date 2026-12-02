# Questionnaire formatif - Prévision et classification

## Avant de commencer

Répondez une première fois sans notes ni IA. Ouvrez ensuite les réponses et notez trois notions à reprendre. Ce questionnaire ne compte pas dans la note du cours.

## 1. Fréquence et horizon

À la fin d’avril, un magasin doit fixer la quantité à commander pour juillet. Les ventes sont relevées par mois. Quel horizon faut-il utiliser pour évaluer les prévisions qui guideront cette commande?

> **TIP:**
>
> Trois mois séparent la fin d’avril du mois de juillet. Il faut donc vérifier comment la méthode prévoit les ventes à trois mois d’horizon.

## 2. Tendance ou saisonnalité

Les ventes augmentent progressivement depuis quatre ans et culminent chaque décembre. Comment distingueriez-vous la tendance du mouvement saisonnier sur un graphique?

> **TIP:**
>
> Comparez d’abord les mois de décembre entre eux pour voir si les ventes progressent d’une année à l’autre. Puis comparez décembre aux autres mois de chaque année pour repérer le sommet saisonnier.

## 3. Fuite temporelle

Pour tester une méthode sur les ventes de juin, une analyste l’a ajustée sur des mois tirés au hasard, dont juillet et août de la même année. Pourrait-elle reproduire cette démarche à la fin de mai?

> **TIP:**
>
> Non. À la fin de mai, les ventes de juillet et d’août sont inconnues. Il faut refaire l’ajustement avec les données disponibles au plus tard à la fin de mai, puis comparer la prévision obtenue aux ventes de juin.

## 4. Moyenne mobile

On ajoute 12 commandes au relevé de la dernière semaine pour corriger un oubli. De combien la prévision augmente-t-elle si elle repose sur la moyenne des quatre dernières semaines? Et sur celle des douze dernières?

> **TIP:**
>
> La moyenne sur quatre semaines augmente de 3 commandes et celle sur douze semaines, d’une seule. La dernière semaine pèse trois fois plus dans la première moyenne.

## 5. MAE et RMSE

Les erreurs absolues sont de 0, 0, 0 et 20 unités pour A, et de 5 unités à chacune des quatre dates pour B. Calculez la MAE et la RMSE de chaque méthode. Quelle mesure distingue ici la grande erreur?

> **TIP:**
>
> Les deux méthodes s’écartent en moyenne de 5 unités en valeur absolue. Pour A, la RMSE vaut $`\sqrt{400/4}=10`$ unités. Pour B, elle vaut $`\sqrt{100/4}=5`$ unités. Les carrés donnent plus de poids à l’écart de 20 unités.

## 6. Biais

Chaque jour pendant un mois, un magasin a comparé le nombre de commandes reçues à sa prévision. L’erreur moyenne est de +4 commandes, avec la convention « observé moins prévu ». Cela veut-il dire que le magasin a sous-estimé la demande de quatre commandes chaque jour?

> **TIP:**
>
> On a prévu quatre commandes de moins que la demande réelle, en moyenne par jour. Certains jours, on a pu en prévoir trop. Le signe et la taille de chaque erreur restent inconnus.

## 7. Variable externe

À la fin de janvier, on veut prévoir les ventes de février. Une variable associée aux ventes de février ne sera publiée qu’à la fin de mars. Peut-on utiliser sa valeur de février comme prédicteur connu à la fin de janvier? Qu’en est-il d’une valeur plus ancienne déjà publiée?

> **TIP:**
>
> À la fin de janvier, la valeur de février reste inconnue. On peut faire une prévision conditionnelle en indiquant quelle valeur on suppose pour février. On peut aussi ajuster un modèle qui utilise la dernière valeur publiée, en respectant son délai de publication à chaque date de prévision.

## 8. Autocorrélation

L’ACF de résidus quotidiens montre une autocorrélation positive au retard 1, au-dessus de la bande indicative. Comment la liriez-vous? Que regarderiez-vous dans le registre avant de modifier le modèle?

> **TIP:**
>
> Un résidu supérieur à la moyenne tend à être suivi le lendemain d’un autre résidu supérieur à la moyenne. Examinez les dates des grands écarts et cherchez, par exemple, si plusieurs jours consécutifs correspondaient à une fermeture partielle. La barre seule ne permet pas d’en établir la cause.

## 9. Classe positive

Une entreprise cherche à repérer les clients qui vont la quitter. Quel événement doit-elle définir comme positif? À quoi correspond alors un faux négatif?

> **TIP:**
>
> Le départ est l’événement positif. Un faux négatif est un client qui quitte l’entreprise alors que la règle ne l’avait pas signalé.

## 10. Seuil

Une équipe signale les dossiers dont le score atteint le seuil. Elle abaisse ce seuil de 0,70 à 0,60 sur la même liste de dossiers. La sensibilité augmentera-t-elle nécessairement?

> **TIP:**
>
> Les dossiers déjà signalés le restent. Si la liste contient des cas positifs, la sensibilité augmente seulement si au moins l’un d’eux a un score compris entre 0,60 inclus et 0,70 exclu. Si les nouvelles alertes sont toutes fausses, l’équipe aura plus de travail pour la même sensibilité.

## 11. Exactitude trompeuse

Sur 100 dossiers, cinq présentent une anomalie. Une règle les classe tous comme normaux. Combien de dossiers classe-t-elle correctement? Quelle est sa sensibilité si l’anomalie est la classe positive?

> **TIP:**
>
> La règle classe correctement les 95 dossiers normaux. Son exactitude est donc de 95 %. Elle ne repère aucune des cinq anomalies, ce qui donne une sensibilité de 0/5, soit 0 %.

## 12. Décision finale

Un fournisseur annonce une réduction de 2 % de la MAE. Son logiciel coûte deux fois plus cher à entretenir et son essai utilise la météo observée après la date de prévision. Quelle vérification demanderiez-vous avant de signer?

> **TIP:**
>
> Demandez un essai sur les mêmes nouvelles dates pour les deux méthodes, avec les bulletins météo disponibles au moment de prévoir. Si l’avantage se maintient, chiffrez ce qu’il fait économiser avant de le comparer au surcoût d’entretien. Une baisse de 2 % de la MAE ne donne pas, à elle seule, l’économie en dollars.

> **NOTE:**
>
> Demandez au GPT du cours de générer une question analogue sur la notion la moins maîtrisée, sans solution visible. Résolvez-la, puis demandez seulement une critique de votre raisonnement.
