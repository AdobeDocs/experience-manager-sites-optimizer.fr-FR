---
title: Contrôle en amont de l’audit du texte de remplacement
description: Découvrez l’audit du texte de remplacement dans Contrôle en amont pour AEM Sites Optimizer.
badgePreflightAccessibility: label="Contrôle en amont - Accessibilité" type="Caution" url="../accessibility.md" tooltip="Contrôle en amont - Accessibilité"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: a5675957ff4ff7d7097d4c301c991a529fb43010
workflow-type: tm+mt
source-wordcount: '1423'
ht-degree: 0%
---
# Contrôle en amont - Audit du texte de remplacement

L’audit **Texte secondaire** identifie les images de votre page dont le texte secondaire est manquant ou requiert votre attention, afin que vous puissiez les traiter avant de les publier.

## Pourquoi est-ce important ?

Le texte secondaire fournit un équivalent textuel du contenu et de l’objectif d’une image, ce qui permet aux personnes qui dépendent des lecteurs d’écran de comprendre le contenu visuel et de naviguer efficacement sur votre page. Sans cela, les images informatives peuvent créer d’importants obstacles à l’accessibilité. Le texte secondaire aide également les moteurs de recherche à comprendre et à indexer les images, ce qui améliore la visibilité du contenu et les performances de recherche.

## Ce que l’audit vérifie

L’audit examine les images dont l’attribut `alt` est manquant ou vide. Il évalue le rôle et la pertinence de chaque image dans la page afin de déterminer si elle nécessite un texte de remplacement descriptif ou si elle doit être marquée comme décorative, conformément aux [Directives d’accessibilité du contenu web (WCAG)](https://www.w3.org/TR/WCAG21/).

* **Images informatives :** les images qui véhiculent des informations ont besoin d’un texte secondaire qui décrit leur contenu et leur objectif en contexte. Une image informative avec un attribut `alt` manquant ou vide est signalée.
* **Les images décoratives :** les images qui ne véhiculent pas d’informations doivent avoir un attribut `alt` vide (`alt=""`), les lecteurs d’écran les ignorent donc. Aucune image décorative comportant déjà `alt=""` ou masquée pour les lecteurs d’écran n’est signalée. Une image décorative sans attribut `alt` est signalée avec la suggestion `alt=""`, car les lecteurs d’écran peuvent autrement annoncer son nom de fichier. Certaines images décoratives sans attribut `alt` ne sont pas signalées ; voir [Limites connues](#known-limitations).
* **Images qui sont le seul contenu d&#39;un lien :** le texte secondaire de l&#39;image donne au lien son nom, ainsi Preflight ne suggère jamais `alt=""` pour lui. Lorsqu&#39;une telle image n&#39;a pas d&#39;attribut `alt` et apparaît comme décorative, le contrôle en amont la signale sans suggestion et vous demande de décrire l&#39;emplacement du lien, par exemple « Accueil ».

Chaque opportunité affiche une **Description** du problème, la **règle WCAG** associée, le [1.1.1 Contenu non textuel](https://www.w3.org/WAI/WCAG22/Understanding/non-text-content.html) et son **niveau WCAG**, A. Une miniature de l’image affectée s’affiche dans la section **Élément : Image**. Utilisez le navigateur d’instances pour passer en revue les images qui nécessitent une attention particulière.

## Comment les images sont vérifiées

L’audit lit la page que vous modifiez et vérifie chaque élément `<img>`. Un texte de remplacement **manquant** est présent dans une image lorsqu’elle ne comporte pas d’attribut `alt` et un texte de remplacement **vide** est présent lorsque son attribut `alt` ne comporte aucune valeur (`alt=""`).

Un attribut `alt` vide seul ne marque pas une image comme décorative. Pour déterminer si une image est décorative, l’audit prend en compte les signaux suivants :

* **Balisage d’accessibilité :** `aria-hidden="true"`, `role="presentation"` ou `role="none"` sur l’image ou sur un élément qui la contient.
* **Images de disposition et de suivi :** pixels et balises de suivi, mosaïques de carte et petites icônes dans la navigation.
* **Redondance avec le texte à proximité :** un titre, une légende, un libellé ou un texte de lien qui véhicule déjà la signification de l’image. Par exemple, une petite icône dans un lien dont le texte nomme déjà la destination n’ajoute rien pour les utilisateurs d’un lecteur d’écran.
* Fonction **Image :** indique si l’image est nécessaire pour comprendre ou utiliser la page, par exemple comme seul contenu d’un lien.
* **Contenu visuel et contexte de la page :** lorsqu’elle est disponible, l’analyse visuelle par l’IA examine l’image et son contenu environnant afin de déterminer si elle véhicule des informations ou si elle ne fournit qu’un style visuel, tel qu’un espacement ou un motif d’arrière-plan.

## Suggestions

Pour chaque problème identifié, le contrôle en amont peut suggérer un texte de remplacement descriptif pour l’image. Il utilise des modèles de vision basés sur l’IA pour analyser l’image et générer une description qui reflète son contenu et son rôle dans la page, ou réutilise la description existante de la ressource d’AEM Assets lorsqu’elle est disponible. Lorsqu&#39;elle est disponible, la section **Suggestion** présente ce texte secondaire suggéré et comprend une justification expliquant la recommandation.

Pour une image décorative sans attribut `alt`, la suggestion est `alt=""`, avec une brève explication.

Les recommandations sont concises, pertinentes et conformes aux bonnes pratiques en matière d’accessibilité. Passez en revue chaque suggestion et modifiez le texte selon vos besoins avant de l’appliquer à votre environnement de création. Assurez-vous que le texte décrit avec précision l’objectif de l’image dans son contexte de page. N’incluez les mots-clés pertinents que lorsqu’ils s’intègrent naturellement et évitez le bourrage de mots-clés.

### Progression des suggestions

L’audit **Texte de remplacement** apparaît dans le tableau de bord des résultats dès que le contrôle en amont trouve les images, tandis que les suggestions sont toujours en cours de génération. Jusqu&#39;à ce qu&#39;ils soient prêts, l&#39;audit affiche **Vérification...** ; ouvrez-le pour suivre la progression. Chaque opportunité affiche **Génération de la suggestion...** jusqu&#39;à ce que sa suggestion soit prête.

Le contrôle en amont génère des suggestions dans un délai donné pour la page. Lorsqu’une suggestion n’est pas disponible, la section **Suggestion** en explique la raison, par exemple :

* La suggestion n’a pas pu être générée à temps.
* Impossible de télécharger ou d’accéder à l’image.
* L’image est trop grande ou son format n’est pas pris en charge.
* Aucune suggestion appropriée n’a été trouvée, par exemple parce que le texte généré ne répondait pas aux contrôles qualité.
* Impossible de générer des suggestions pour une image de la page.

Si l’analyse juge qu’une image est décorative lorsque vous la visualisez, son opportunité est mise à jour. Une image avec un texte secondaire vide n&#39;est plus une opportunité, car `alt=""` est déjà correct. Une image sans attribut `alt` affiche la suggestion d’ajout de `alt=""`.

## Limites connues

* **Éléments d’image :** seuls `<img>` éléments sont vérifiés. Les images d’arrière-plan CSS, les éléments `<svg>` intégrés et les éléments non-`<img>` avec `role="img"` ne sont pas cochés.
* **Les formats et emplacements d&#39;image :** seuls les fichiers JPEG, PNG, GIF, WebP, BMP, TIFF et SVG, ainsi que les URL d&#39;image sans extension de fichier, sont vérifiés. Les images dans d’autres formats, tels que AVIF, les images incorporées en tant qu’URI de données et les images diffusées à partir des bibliothèques clientes AEM (`/etc.clientlibs/` ou `/etc/designs/`) ne sont pas cochées.
* **Fichiers SVG :** Les fichiers image SVG référencés par `<img>` éléments sont analysés comme les autres images. Une référence de sprite SVG pointant vers un symbole dans un fichier plus volumineux, tel que `icons.svg#cart`, est signalée sans suggestion.
* **Images masquées :** images masquées par des styles CSS intégrés reconnus ou des classes de masquage prises en charge, sur l’image ou sur un élément qui la contient, sont ignorées. Les images masquées d&#39;une autre manière, par exemple par une règle de feuille de style ou l&#39;attribut `hidden`, peuvent toujours être signalées.
* **Les images décoratives sans texte de remplacement :** les petites icônes dans la navigation, ainsi que certaines images d’icône, de logo et de miniature reconnues par leur nom de fichier, sont traitées comme décoratives et ne sont pas signalées, même si elles ne possèdent pas d’attribut `alt`, sauf si l’image est le seul contenu d’un lien. Vérifiez que ces images ont `alt=""`.
* **Liens dont la seule image comporte un texte secondaire vide :** lorsqu’une image qui est le seul contenu d’un lien comporte `alt=""` et est jugée comme décorative, elle n’est pas signalée, même si le lien n’a alors aucun nom pour les utilisateurs d’un lecteur d’écran. Vérifiez que ces liens comportent un texte secondaire qui décrit leur destination.
* **Images répétées :** la même URL d’image est signalée au plus une fois par page, même si elle apparaît à plusieurs endroits. Examinez le texte secondaire à chaque occurrence pour vous assurer qu’il correspond à ce contexte.
* **Texte secondaire existant :** la qualité ou la précision des images qui contiennent déjà un texte secondaire non vide n’est pas vérifiée. Le texte secondaire contenant uniquement des espaces n’est pas non plus signalé. Passez en revue ce texte manuellement pour vous assurer qu’il véhicule le contenu et l’objectif de l’image.
* **GIFs : l&#39;analyse d&#39;animation** n&#39;est actuellement pas prise en charge. Tant qu&#39;il n&#39;est pas pris en charge, l&#39;audit traite les images avec une extension de fichier .gif comme décoratives et les exclut des résultats, quel que soit leur contenu, sauf si le GIF ne comporte aucun attribut `alt` et est le seul contenu d&#39;un lien. WCAG 1.1.1 s’applique à tout contenu non textuel, animé ou non. Examinez manuellement les GIF et fournissez un texte de remplacement descriptif pour ceux qui véhiculent des informations. Utiliser `alt=""` uniquement pour les GIF purement décoratifs.

## Comment résoudre

1. Dans le tableau de bord des résultats, développez **Accessibilité** et sélectionnez **Texte de remplacement** pour passer en revue ses opportunités.
1. Examinez le problème et tout texte de remplacement suggéré. Utilisez **Mettre en surbrillance sur la page** pour localiser l’image affectée. Si la mise en surbrillance n’est pas disponible, utilisez la miniature de la section **Élément : Image** pour l’identifier.
1. Mettez à jour le texte secondaire de l’image dans votre environnement de création :
   * Pour une image informative, ajoutez une description concise qui véhicule le contenu et l’objectif de l’image dans le contexte de la page.
   * Pour une image décorative, ajoutez un attribut `alt` vide (`alt=""`).
   * Dans le cas d’une image qui est le seul contenu d’un lien, décrivez l’emplacement du lien.
1. Exécutez **Réanalyser** pour vérifier à nouveau la page après avoir apporté des modifications.

Dans l’éditeur de page d’AEM Sites et Adobe Managed Services, la mise en surbrillance nécessite **le mode d’édition**. Dans l’éditeur universel, l’image doit faire partie du contenu modifiable. Si l’image elle-même n’est pas directement modifiable, le contrôle en amont met en surbrillance le bloc modifiable le plus proche. Pour plus d&#39;informations, voir [Mettre en surbrillance sur la page](../../audit-results.md#highlight-on-page).

Pour savoir comment examiner et résoudre les opportunités, consultez [Résultats d’audit dans le contrôle en amont](../../audit-results.md). Pour l’opportunité à l’échelle du site web dans Sites Optimizer et son workflow d’optimisation, voir [Opportunité de texte de remplacement manquante](/help/documentation/opportunities/missing-alt-text.md).
