---
title: Contrôle en amont de l’audit de recherche de termes
description: Découvrez comment l’audit de recherche de termes en contrôle en amont trouve des mots et des expressions configurés et recommande des remplacements avant publication.
badgePreflightSEO: label="Contrôle en amont - SEO" type="Caution" url="../seo.md" tooltip="Contrôle en amont - SEO"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: 4167e388698daeb09a6303b94f8fef3466c342c0
workflow-type: tm+mt
source-wordcount: '692'
ht-degree: 1%
---
# Contrôle en amont - Audit de recherche de termes

L’audit de la recherche à **terme** trouve les mots et expressions que votre organisation ou site a configurés pour révision avant publication. Par exemple, vous pouvez marquer le texte d’espace réservé comme `TBD`, un nom de produit obsolète ou une terminologie que votre entreprise souhaite que les auteurs remplacent. Chaque terme peut avoir un remplacement recommandé facultatif.

## Pourquoi est-ce important ?

Les noms obsolètes, les copies inachevées et la terminologie incohérente peuvent atteindre les lecteurs par d’autres moyens que la page visible. Ils peuvent également apparaître dans les résultats de recherche, les aperçus de partage sur les réseaux sociaux, les descriptions d’image et les libellés d’accessibilité. La recherche de termes vous permet de trouver ces occurrences pendant que vous modifiez encore la page.

## Avant de commencer

Gérez les termes de recherche et les remplacements facultatifs recommandés sur la page **Paramètres de contrôle en amont** dans AEM Sites Optimizer. Consultez [Paramètres de contrôle en amont](../../audit-settings.md#term-search-search-terms) pour obtenir des instructions de configuration, connaître les limites, les autorisations et savoir comment les termes du site et de l’organisation se combinent.

Il n’existe aucun terme de recherche intégré. Lorsque l’audit est activé mais que les termes de votre organisation ou de votre site ne sont pas configurés, le contrôle en amont indique qu’il a été transmis. Cela signifie qu’il n’y avait rien à rechercher et non que la page a été comparée à une liste par défaut.

## Ce que l’audit vérifie

L’audit recherche l’HTML de création de la page active. Il vérifie les éléments suivants :

* Texte de la page, notamment les en-têtes, les paragraphes, les liens, les listes et les cellules de tableau.
* Attributs de texte visibles par l’utilisateur, comme le texte secondaire de l’image, les libellés et descriptions d’accessibilité, les espaces réservés de champ de formulaire et les info-bulles.
* Le titre de la page ;
* Métadonnées de texte, telles que la méta-description et les titres de partage sur les réseaux sociaux, les descriptions et le texte secondaire de l’image.

Le contenu masqué ou marqué comme masqué pour les technologies d’assistance est toujours vérifié, car il peut être révélé ultérieurement, par exemple dans un menu ou une boîte de dialogue. Les scripts, les styles, le contenu du modèle et les champs d’entrée masqués ne sont pas cochés.

## Correspondance du texte

Le texte de recherche est traité comme du texte littéral et non comme une expression régulière ou un modèle de caractère générique.

* **Casse :** correspondance ignore les différences majuscules et minuscules. Par exemple, `TBD` correspond également à `tbd`.
* **Mots entiers :** pour les langues qui utilisent des espaces entre les mots, un terme ne correspond pas dans un mot plus long. Par exemple, `Ford` ne correspond pas à `Afford` ou `Stanford`.
* **Expressions :** mots d&#39;une expression configurée peuvent être séparés par des espaces, des sauts de ligne ou des éléments HTML, ou ne pas comporter d&#39;espace entre eux. Par exemple, `Old Product` correspond également à `OldProduct`.
* **Langues sans espaces :** termes dans des scripts tels que le chinois et le japonais peuvent correspondre dans du texte en cours d’exécution sans espaces autour du terme.

L’audit signale les emplacements correspondants, plutôt qu’un comptage de chaque répétition dans le même texte. Un terme peut avoir plusieurs instances sur la page et un élément peut contenir plusieurs termes configurés.

## Comment résoudre

1. [Exécutez le contrôle en amont](../../audits.md) sur la page que vous modifiez.
1. Développez **SEO** dans le tableau de bord des résultats, puis sélectionnez **Recherche de termes** lorsqu’elle signale des opportunités.
1. Utilisez **l’instance précédente** et **l’instance suivante** pour vérifier les emplacements correspondants.
1. Vérifiez **Détails** pour le terme configuré qui a été trouvé. **La recommandation** affiche le remplacement configuré ou vous demande de vérifier le texte lorsqu’aucun remplacement n’a été fourni. La section **Élément** affiche le texte ou le sélecteur concerné.
1. Select **Mettez en surbrillance la page** où disponible pour localiser l’élément affecté.
1. Modifiez le contenu dans votre environnement de création. Examinez la recommandation dans son contexte avant de remplacer ou de supprimer le texte, en particulier dans les descriptions d’image, les libellés d’accessibilité et les métadonnées.
1. Select **Réanalyser** pour vérifier la page mise à jour.

La recherche de termes fournit uniquement des recommandations. Il ne remplace pas automatiquement le texte et n’applique pas de réécriture générée par l’IA. Pour plus d&#39;informations sur la navigation dans les résultats, voir [Résultats d&#39;audit dans le contrôle en amont](../../audit-results.md).

## Limites connues

* **Termes configurés uniquement :** un résultat transmis n&#39;exclut pas un autre texte d&#39;espace réservé ou une terminologie inappropriée qui ne figure pas dans la liste configurée.
* **Mettre en surbrillance sur la page :** les titres de page, les métadonnées et le contenu masqué peuvent ne pas avoir d&#39;élément visible à mettre en surbrillance. Utilisez **Détails** et la section **Élément** pour localiser et modifier le contenu.
* **Jeux de résultats volumineux :** l’audit répertorie jusqu’à 10 000 emplacements correspondants pour tous les termes d’une page. Si les résultats sont limités, **Détails** indique le nombre de résultats répertoriés pour le terme concerné. Mettez à jour le contenu correspondant et réexécutez l’audit pour afficher les résultats restants.
