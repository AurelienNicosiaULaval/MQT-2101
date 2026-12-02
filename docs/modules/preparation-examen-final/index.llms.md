# Préparation à l’examen final

MQT-2101 \| Modules 06 à 10

[Télécharger le carnet de révision (PDF, 8 pages)](media/Carnet_revision.pdf)

Le carnet est facultatif. Si vous préférez travailler sur papier, il reprend le cas du centre culturel et les mini-cas A à F. Vous pouvez aussi faire toute la révision directement dans le module.

Séance de révision

## Combien de spectateurs viendront dimanche?

Le samedi soir, la billetterie d’un centre culturel prépare la représentation du lendemain. Vous l’aiderez à prévoir la fréquentation et à repérer les spectacles qui risquent d’afficher complet.

À la maison

4 h 30 sur plusieurs séances

Au laboratoire

9 décembre, de 8 h 30 à 11 h 20

## Avant de commencer

Prenez vos notes des modules 06 à 10, une calculatrice et du papier. R vous servira pour les démonstrations. Gardez les dix questions individuelles pour la fin du parcours et faites-les sans consulter les solutions.

## Votre parcours à la maison

| Étape | Durée suggérée | Travail à faire |
|:---|:--:|:---|
| 1\. [Répondre aux questions de départ](#diagnostic) | 15 min | Répondez sans notes. Quelles questions vous ont fait hésiter? |
| 2\. [Revoir la synthèse](../../modules/preparation-examen-final/synthese.llms.md) | 40 min | Refaites les prévisions du centre culturel et interprétez les deux graphiques. |
| 3\. [Vérifier avec R](../../modules/preparation-examen-final/demonstrations.llms.md) | 45 min | Essayez de prévoir le résultat avant d’exécuter le code. |
| 4\. [Résoudre huit mini-cas](../../modules/preparation-examen-final/exercices.llms.md) | 80 min | Résolvez chaque cas avant d’ouvrir son corrigé. Vous pouvez consulter vos notes. |
| 5\. [Faire les dix questions individuelles](../../modules/preparation-examen-final/pratique.llms.md) | 60 min | Travaillez sur papier avec votre calculatrice, sans consulter vos notes ni le corrigé. |
| 6\. [Corriger et préparer sa feuille](../../modules/preparation-examen-final/autoevaluation.llms.md) | 30 min | Reprenez deux réponses et ajoutez à votre feuille ce qui vous aidera à les refaire. |

Si vous voulez vous exercer davantage, gardez les [24 questions courtes](../../modules/preparation-examen-final/questions-courtes.llms.md) pour une autre journée. Cette série facultative comprend 12 énoncés « vrai ou faux » et 12 questions à choix multiples. Comptez 30 minutes pour y répondre et 20 minutes pour vous corriger, ce qui porte la révision à 5 h 20 en tout.

## Quatre questions pour commencer

1.  Dimanche soir, la billetterie prévoit l’affluence du mardi. Quelle est la cible? Quelles sont l’origine et l’horizon de cette prévision?
2.  Avec la convention « observé moins prévu », deux erreurs valent +6 et −6 places. Que valent l’erreur moyenne et l’erreur absolue moyenne?
3.  Pour prévoir l’affluence de demain, pouvez-vous utiliser le nombre de billets déjà vendus ce soir? Et le total des ventes de demain?
4.  Sur 20 spectacles signalés parce qu’ils risquaient d’afficher complet, 8 ont effectivement affiché complet. Quelle est la précision de la règle? Que faudrait-il savoir de plus pour calculer sa sensibilité?

> **TIP:**
>
> 1.  L’origine est le dimanche soir. La cible est le nombre d’entrées du mardi et l’horizon est de deux jours.
> 2.  L’erreur moyenne vaut zéro. L’erreur absolue moyenne vaut six places. Les écarts de sens opposés se compensent dans la première moyenne.
> 3.  Vous pouvez utiliser le relevé des ventes disponible ce soir. Le total des ventes de demain sera connu trop tard.
> 4.  La précision est de 8/20, soit 40 %. Il manque le nombre total de spectacles complets, y compris ceux que la règle a laissés passer.

## Revoir une compétence

1Définir la prévisionQue sait-on au moment de prévoir?Ouvrir le repèreRéduire

Indiquez sur une ligne du temps quand vous faites la prévision et quelle date elle vise. Précisez ensuite ce que vous cherchez à prévoir.

[Revoir dans la synthèse](synthese.llms.md#prevoir) · [Mini-cas A](exercices.llms.md#a)

2Mettre à jour une prévisionQue change la dernière observation?Ouvrir le repèreRéduire

Comparez le poids du dernier jour dans une moyenne mobile et dans un lissage exponentiel.

[Revoir dans la synthèse](synthese.llms.md#prevoir) · [Mini-cas B](exercices.llms.md#b)

3Comparer des erreursQuel écart coûte le plus cher?Ouvrir le repèreRéduire

Combien coûte une place en trop? Et une place manquante? Vérifiez le sens de vos erreurs avant de calculer le coût.

[Revoir dans la synthèse](synthese.llms.md#evaluer) · [Mini-cas C](exercices.llms.md#c)

4Vérifier une méthode sur de nouvelles datesQuelles dates garder pour tester la méthode choisie?Ouvrir le repèreRéduire

Repérez les dates qui ont déjà servi à ajuster le modèle ou à choisir la méthode.

[Revoir dans la synthèse](synthese.llms.md#evaluer) · [Mini-cas F](exercices.llms.md#f)

5Interpréter les résidusQue suggère un motif qui revient dans les résidus?Ouvrir le repèreRéduire

Traduisez le retard en jours ou en semaines. Regardez ensuite à quelles dates les écarts se répètent.

[Revoir dans la synthèse](synthese.llms.md#graphiques) · [Mini-cas D](exercices.llms.md#d)

6Choisir les dossiers à traiterPeut-on traiter toutes les alertes?Ouvrir le repèreRéduire

Combien de dossiers faudra-t-il examiner? Parmi les dossiers signalés, combien nécessitaient vraiment une intervention?

[Revoir dans la synthèse](synthese.llms.md#classer) · [Mini-cas E](exercices.llms.md#e)

Si vous avez fait les mini-cas A à F dans le carnet, poursuivez avec les [cas G et H](../../modules/preparation-examen-final/exercices.llms.md#g), puis les [dix questions individuelles](../../modules/preparation-examen-final/pratique.llms.md). Les [lectures ciblées](../../modules/preparation-examen-final/lectures.llms.md) vous indiquent où retrouver chaque notion.

## Au dernier laboratoire

Le mercredi 9 décembre 2026, vous aurez tout le laboratoire, **de 8 h 30 à 11 h 20 (2 h 50)**, pour faire l’examen de pratique. Vous pouvez travailler individuellement ou en équipe. Le cahier vous sera remis sur papier, uniquement sur place, au pavillon Palasis-Prince, local 3213.

Apportez votre calculatrice non connectée, votre feuille de référence manuscrite et de quoi écrire. [Consulter la page du laboratoire](../../modules/atelier-04-recapitulation/index.llms.md).

L’[examen final](../../evaluations/examen-final.llms.md) aura lieu le lundi 14 décembre de 18 h 30 à 21 h 20. Consultez sa page pour le matériel permis. Pendant la révision, la [politique du cours sur l’IA](../../ressources/ia.llms.md) s’applique.

## Comment savoir si je suis prêt?

Choisissez une de vos réponses et expliquez-la comme si un collègue vous demandait conseil. Que représente le nombre obtenu? Est-ce un nombre de personnes, un coût par jour, une proportion d’alertes justifiées? Si une étape reste difficile à expliquer, vous pouvez m’écrire en joignant votre calcul.
