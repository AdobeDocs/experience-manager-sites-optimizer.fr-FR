---
title: Vérification de l'espacement de contrôle en amont et de la taille cible
description: Découvrez l’audit de l’espacement et de la taille de la cible dans Contrôle en amont pour AEM Sites Optimizer.
badgePreflightAccessibility: label="Contrôle en amont - Accessibilité" type="Caution" url="../accessibility.md" tooltip="Contrôle en amont - Accessibilité"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '750'
ht-degree: 0%
---
# Contrôle en amont - Vérification de l’espacement et de la taille de la cible

L’audit **Espacement et taille de la cible** vérifie que les utilisateurs peuvent ajuster l’espacement du texte et zoomer sur la page et que les cibles tactiles sont suffisamment grandes ou disposent d’un espace suffisant autour d’elles.

## Pourquoi est-ce important ?

Les personnes malvoyantes font un zoom avant ou un agrandissement du texte, et les personnes dyslexiques augmentent souvent l’espacement des lettres, des mots ou des lignes pour lire plus facilement. Les personnes ayant une déficience motrice, et toute personne utilisant un écran tactile, ont besoin de commandes suffisamment grandes pour s’activer sans toucher par erreur un contrôle voisin.

## Ce que l’audit vérifie

L&#39;audit signale une opportunité pour chacun des problèmes suivants :

* **L’espacement du texte verrouillé par les styles intégrés :** `letter-spacing`, `word-spacing` ou `line-height` défini avec `!important` dans l’attribut `style` d’un élément à un espacement inférieur à celui que le WCAG indique que les personnes doivent pouvoir appliquer (espacement des lettres 0,12 fois la taille de la police, espacement des mots 0,16 fois et hauteur de ligne 1,5 fois), ce qui empêche les personnes de l’augmenter avec leur propre feuille de style. La hauteur de ligne n’est cochée que sur le texte qui s’ajuste sur plusieurs lignes.
* **Zoom désactivé :** un élément de fenêtre d’affichage `<meta>` avec `user-scalable=no` ou un `maximum-scale` en dessous de 2, qui empêche le zoom.
* **Petites cibles tactiles :** boutons, liens et autres commandes de moins de 24 x 24 pixels CSS qui n’ont pas suffisamment d’espace autour d’eux. Les exceptions WCAG, telles que les liens dans une phrase, s’appliquent.

L’audit couvre les critères de réussite WCAG suivants : 1.4.4 Redimensionner le texte ; 1.4.12 Espacement du texte ; 2.5.8 Taille cible (minimum).

## Comment la page est vérifiée

* L’audit vérifie la page telle qu’elle est rendue sans l’éditeur, dans une fenêtre de navigateur de taille bureau (1 920 × 1 080 pixels).
* La page entière est cochée, y compris le contenu du modèle de page, tel que l’en-tête, la navigation et le pied de page, ainsi que le contenu que les scripts ajoutent à la page, tel qu’une bannière de cookie.
* Le contenu dans les cadres (`<iframe>`), tel que les vidéos, formulaires et mappages incorporés, n&#39;est pas vérifié.
* Les tailles cibles sont mesurées à la taille de fenêtre du bureau de 1 920 × 1 080 pixels.

## Suggestions

Chaque opportunité comprend une **Description** du problème, la **règle WCAG** associée, qui renvoie à l’explication du critère de succès W3C, et son **niveau WCAG**. En dessous, une liste telle que **Corriger l&#39;un des éléments suivants** explique ce qu&#39;il faut modifier. L’audit de l’espacement et de la taille de la cible ne génère pas de suggestions d’IA.

## Limites connues

* **Vérifications automatisées uniquement :** l&#39;audit détecte des problèmes qui peuvent être détectés automatiquement. Une page sans opportunités n’est pas nécessairement entièrement accessible. Testez donc également la page manuellement, par exemple à l’aide d’un clavier et d’un lecteur d’écran.
* **Taille du bureau uniquement :** la disposition des appareils mobiles et des tablettes n&#39;est pas cochée, de sorte que les contrôles plus petits sur les petits écrans ne sont pas signalés.
* **L’espacement dans les feuilles de style :** l’espacement verrouillé avec `!important` dans une feuille de style, plutôt que dans un attribut `style` intégré, n’est pas signalé.
* **Redistribution et redimensionnement du texte :** la redistribution de la page à des niveaux de zoom élevés ou avec du texte agrandi n’est pas cochée.
* **Images : le contenu** des images (`<iframe>`) n&#39;est pas vérifié.
* **Mise en surbrillance de l&#39;éditeur universel : la mise en surbrillance** n&#39;est pas encore prise en charge pour cet audit. Utilisez le sélecteur de texte ou CSS de l’élément pour le localiser.

## Comment résoudre

1. Dans le tableau de bord des résultats, développez **Accessibilité** et sélectionnez **Espacement et taille de la cible** pour passer en revue ses opportunités.
1. Consultez la description, la règle WCAG et la liste des éléments à corriger. Utilisez le navigateur d’instances pour parcourir chaque élément affecté.
1. Recherchez l’élément avec **Mise en surbrillance sur la page** ou avec le texte ou le sélecteur CSS affiché dans la section **Élément**.
1. Mettez à jour le contenu, le composant ou le modèle de la page responsable du problème :
   * **Espacement du texte :** supprimez `!important` des styles `letter-spacing`, `word-spacing` et `line-height` intégrés ou définissez-les sur au moins les valeurs WCAG.
   * **Zoom :** supprimez `user-scalable=no` et tout `maximum-scale` sous 2 de l’élément de fenêtre d’affichage `<meta>`.
   * **Cibles petites touches :** faites en sorte que la commande fasse au moins 24 x 24 pixels CSS ou ajoutez de l’espace autour de celle-ci afin que sa cible ne chevauche pas une cible voisine.
1. Exécutez **Réanalyser** pour vérifier à nouveau la page après avoir apporté des modifications.

Le fonctionnement de la mise en surbrillance **sur la page** dépend de l’emplacement d’exécution du contrôle en amont :

* **Edge Delivery Services :** lorsque le contrôle en amont peut trouver l’élément sur la page, il fait défiler la page jusqu’à l’élément et le met en surbrillance.
* **AEM Sites Page Editor et Adobe Managed Services (AMS) :** lorsque le contrôle en amont peut trouver l’élément sur la page, il défile jusqu’à l’élément et le met en surbrillance. La mise en surbrillance nécessite **le mode d&#39;édition**.
* **Éditeur universel :** la mise en surbrillance n&#39;est pas encore prise en charge pour cet audit. Utilisez le sélecteur de texte ou CSS dans la section **Élément** pour trouver l’élément.

Pour plus d&#39;informations, voir [Mettre en surbrillance sur la page](../../audit-results.md#highlight-on-page).

Pour savoir comment examiner et résoudre les opportunités, consultez [Résultats d’audit dans le contrôle en amont](../../audit-results.md).
