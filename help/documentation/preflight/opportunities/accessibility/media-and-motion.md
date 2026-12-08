---
title: Vérification des médias et du mouvement en amont
description: Découvrez l’audit de média et de mouvement dans la section Contrôle en amont pour AEM Sites Optimizer.
badgePreflightAccessibility: label="Contrôle en amont - Accessibilité" type="Caution" url="../accessibility.md" tooltip="Contrôle en amont - Accessibilité"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '635'
ht-degree: 0%
---
# Contrôle en amont - Contrôle des médias et du mouvement

L’audit **Média et mouvement** identifie le contenu qui bouge, clignote ou s’actualise seul.

## Pourquoi est-ce important ?

Le fait de bouger et de cligner des yeux distrait les personnes souffrant de troubles de l’attention et de handicaps cognitifs et peut être difficile à lire. Une page qui s’actualise ou se redirige sur un minuteur peut éloigner les personnes avant qu’elles n’aient fini de lire et faire perdre leur place aux utilisateurs de lecteurs d’écran.

## Ce que l’audit vérifie

L&#39;audit signale une opportunité pour chacun des problèmes suivants :

* **Texte clignotant et défilant :** `<blink>` et `<marquee>` éléments.
* **Actualisation programmée :** un élément `<meta http-equiv="refresh">` qui recharge la page ou la redirige vers une autre page après un délai.

L’audit couvre les critères de réussite WCAG suivants : 2.2.1 Réglage du minutage ; 2.2.2 Mise en pause, arrêt, masquage.

## Comment la page est vérifiée

* L’audit vérifie la page telle qu’elle est rendue sans l’éditeur, dans une fenêtre de navigateur de taille bureau (1 920 × 1 080 pixels).
* La page entière est cochée, y compris le contenu du modèle de page, tel que l’en-tête, la navigation et le pied de page, ainsi que le contenu que les scripts ajoutent à la page, tel qu’une bannière de cookie.
* Le contenu dans les cadres (`<iframe>`), tel que les vidéos, formulaires et mappages incorporés, n&#39;est pas vérifié.

## Suggestions

Chaque opportunité comprend une **Description** du problème, la **règle WCAG** associée, qui renvoie à l’explication du critère de succès W3C, et son **niveau WCAG**. En dessous, une liste telle que **Corriger l&#39;un des éléments suivants** explique ce qu&#39;il faut modifier. L’audit Media and motion ne génère pas de suggestions d’IA.

## Limites connues

* **Vérifications automatisées uniquement :** l&#39;audit détecte des problèmes qui peuvent être détectés automatiquement. Une page sans opportunités n’est pas nécessairement entièrement accessible. Testez donc également la page manuellement, par exemple à l’aide d’un clavier et d’un lecteur d’écran.
* **Sous-titres :** pour savoir si les vidéos comportent des sous-titres, une personne doit les examiner et le contrôle en amont ne les signale actuellement pas. Les descriptions audio et les transcriptions ne sont pas vérifiées.
* **La lecture automatique de l&#39;audio :** `<video>` et `<audio>` les éléments qui lisent automatiquement le son ne peuvent être confirmés que par une personne, et le contrôle en amont ne les signale actuellement pas. Assurez-vous que les utilisateurs peuvent arrêter ou couper le son qui est lu pendant plus de 3 secondes.
* **Animations et carrousels :** les animations CSS, les images animées, les carrousels de progression automatique et tout autre contenu mobile ne sont pas cochés. Assurez-vous que les personnes peuvent les suspendre, les arrêter ou les masquer.
* **Images :** les lecteurs multimédias incorporés dans des images (`<iframe>`), telles que les vidéos incorporées, ne sont pas vérifiés.
* **Mise en surbrillance de l&#39;éditeur universel : la mise en surbrillance** n&#39;est pas encore prise en charge pour cet audit. Utilisez le sélecteur de texte ou CSS de l’élément pour le localiser.

## Comment résoudre

1. Dans le tableau de bord des résultats, développez **Accessibilité** et sélectionnez **Média et mouvement** pour passer en revue ses opportunités.
1. Consultez la description, la règle WCAG et la liste des éléments à corriger. Utilisez le navigateur d’instances pour parcourir chaque élément affecté.
1. Recherchez l’élément avec **Mise en surbrillance sur la page** ou avec le texte ou le sélecteur CSS affiché dans la section **Élément**.
1. Mettez à jour le contenu, le composant ou le modèle de la page responsable du problème :
   * **Texte clignotant et défilant :** remplacez `<blink>` et `<marquee>` par du contenu statique ou par un mouvement que les personnes peuvent suspendre.
   * **Actualisation programmée :** supprimez l&#39;actualisation différée. Rediriger sur le serveur à la place, ou laisser les personnes choisir quand continuer.
1. Exécutez **Réanalyser** pour vérifier à nouveau la page après avoir apporté des modifications.

Le fonctionnement de la mise en surbrillance **sur la page** dépend de l’emplacement d’exécution du contrôle en amont :

* **Edge Delivery Services :** lorsque le contrôle en amont peut trouver l’élément sur la page, il fait défiler la page jusqu’à l’élément et le met en surbrillance.
* **AEM Sites Page Editor et Adobe Managed Services (AMS) :** lorsque le contrôle en amont peut trouver l’élément sur la page, il défile jusqu’à l’élément et le met en surbrillance. La mise en surbrillance nécessite **le mode d&#39;édition**.
* **Éditeur universel :** la mise en surbrillance n&#39;est pas encore prise en charge pour cet audit. Utilisez le sélecteur de texte ou CSS dans la section **Élément** pour trouver l’élément.

Pour plus d&#39;informations, voir [Mettre en surbrillance sur la page](../../audit-results.md#highlight-on-page).

Pour savoir comment examiner et résoudre les opportunités, consultez [Résultats d’audit dans le contrôle en amont](../../audit-results.md).
