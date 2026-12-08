---
title: Contrôle de l’accès au clavier
description: Découvrez l’audit de l’accès au clavier dans la section Contrôle en amont pour AEM Sites Optimizer.
badgePreflightAccessibility: label="Contrôle en amont - Accessibilité" type="Caution" url="../accessibility.md" tooltip="Contrôle en amont - Accessibilité"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '622'
ht-degree: 0%
---
# Contrôle en amont : contrôle d’accès au clavier

L&#39;audit **Accès au clavier** identifie les zones défilables que les personnes qui utilisent un clavier ne peuvent pas atteindre ou faire défiler.

## Pourquoi est-ce important ?

De nombreuses personnes naviguent sur le web à l’aide du clavier plutôt que de la souris, notamment les personnes ayant une déficience motrice, celles qui utilisent des lecteurs d’écran et celles qui utilisent des appareils avec commutation. Ils se déplacent sur une page à l’aide de la touche de tabulation et des touches fléchées, de sorte que le contenu qui ne peut pas recevoir le focus au clavier est un contenu qu’ils ne peuvent pas utiliser.

## Ce que l’audit vérifie

L&#39;audit signale une opportunité pour le problème suivant :

* **Zones défilables sans accès au clavier :** une zone avec sa propre barre de défilement qui ne peut pas recevoir le focus et ne contient rien de pouvant recevoir le focus, de sorte que les utilisateurs du clavier ne peuvent pas la faire défiler.

L’audit couvre les critères de réussite WCAG suivants : clavier 2.1.1.

## Comment la page est vérifiée

* L’audit vérifie la page telle qu’elle est rendue sans l’éditeur, dans une fenêtre de navigateur de taille bureau (1 920 × 1 080 pixels).
* La page entière est cochée, y compris le contenu du modèle de page, tel que l’en-tête, la navigation et le pied de page, ainsi que le contenu que les scripts ajoutent à la page, tel qu’une bannière de cookie.
* Le contenu dans les cadres (`<iframe>`), tel que les vidéos, formulaires et mappages incorporés, n&#39;est pas vérifié.

## Suggestions

Chaque opportunité comprend une **Description** du problème, la **règle WCAG** associée, qui renvoie à l’explication du critère de succès W3C, et son **niveau WCAG**. En dessous, une liste telle que **Corriger l&#39;un des éléments suivants** explique ce qu&#39;il faut modifier. L’audit de l’accès au clavier ne génère pas de suggestions d’IA.

## Limites connues

* **Vérifications automatisées uniquement :** l&#39;audit détecte des problèmes qui peuvent être détectés automatiquement. Une page sans opportunités n’est pas nécessairement entièrement accessible. Testez donc également la page manuellement, par exemple à l’aide d’un clavier et d’un lecteur d’écran.
* **Vérifications à vérifier :** certains problèmes ne peuvent être confirmés que par une personne, et le contrôle en amont ne les signale actuellement pas : si la page propose un lien de saut, des repères ou des en-têtes pour contourner les blocs répétés, et les images qui utilisent une zone cliquable côté serveur (l’attribut `ismap`), dont les liens fonctionnent uniquement avec une souris.
* **Ordre de focus, focus visible et pièges de clavier :**. Ils ne sont pas vérifiés automatiquement. Testez-les en vous déplaçant sur la page à l’aide de la touche de tabulation.
* **Images : le contenu** à l&#39;intérieur des cadres (`<iframe>`) n&#39;est pas vérifié, de sorte qu&#39;un cadre avec `tabindex="-1"` qui garde son contenu focalisable en dehors de l&#39;ordre de tabulation n&#39;est pas signalé.
* **Mise en surbrillance de l&#39;éditeur universel : la mise en surbrillance** n&#39;est pas encore prise en charge pour cet audit. Utilisez le sélecteur de texte ou CSS de l’élément pour le localiser.

## Comment résoudre

1. Dans le tableau de bord des résultats, développez **Accessibilité** et sélectionnez **Accès au clavier** pour passer en revue ses opportunités.
1. Consultez la description, la règle WCAG et la liste des éléments à corriger. Utilisez le navigateur d’instances pour parcourir chaque élément affecté.
1. Recherchez l’élément avec **Mise en surbrillance sur la page** ou avec le texte ou le sélecteur CSS affiché dans la section **Élément**.
1. Mettez à jour le contenu, le composant ou le modèle de la page responsable du problème :
   * **Zone défilable :** activez le focus de la zone, par exemple avec `tabindex="0"` et un nom accessible, ou assurez-vous qu’elle contient du contenu pouvant recevoir le focus.
1. Exécutez **Réanalyser** pour vérifier à nouveau la page après avoir apporté des modifications.

Le fonctionnement de la mise en surbrillance **sur la page** dépend de l’emplacement d’exécution du contrôle en amont :

* **Edge Delivery Services :** lorsque le contrôle en amont peut trouver l’élément sur la page, il fait défiler la page jusqu’à l’élément et le met en surbrillance.
* **AEM Sites Page Editor et Adobe Managed Services (AMS) :** lorsque le contrôle en amont peut trouver l’élément sur la page, il défile jusqu’à l’élément et le met en surbrillance. La mise en surbrillance nécessite **le mode d&#39;édition**.
* **Éditeur universel :** la mise en surbrillance n&#39;est pas encore prise en charge pour cet audit. Utilisez le sélecteur de texte ou CSS dans la section **Élément** pour trouver l’élément.

Pour plus d&#39;informations, voir [Mettre en surbrillance sur la page](../../audit-results.md#highlight-on-page).

Pour savoir comment examiner et résoudre les opportunités, consultez [Résultats d’audit dans le contrôle en amont](../../audit-results.md).
