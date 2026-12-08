---
title: Contrôle en amont du contrôle en amont du contraste des couleurs
description: Découvrez l’audit du contraste des couleurs dans Contrôle en amont pour AEM Sites Optimizer.
badgePreflightAccessibility: label="Contrôle en amont - Accessibilité" type="Caution" url="../accessibility.md" tooltip="Contrôle en amont - Accessibilité"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '856'
ht-degree: 0%
---
# Contrôle en amont : audit du contraste des couleurs

L’audit **Contraste des couleurs** identifie le texte qui n’a pas un contraste suffisant par rapport à son arrière-plan, ainsi que les liens dans le texte que seule une couleur similaire distingue du texte environnant.

## Pourquoi est-ce important ?

Le texte à faible contraste est difficile à lire pour les personnes malvoyantes ou daltoniennes, pour les personnes âgées et pour toute personne lisant sous une lumière vive ou sur un écran de mauvaise qualité. Les liens qui diffèrent du texte environnant uniquement par la couleur ne peuvent pas être trouvés par les personnes qui ne peuvent pas distinguer les couleurs. Un contraste suffisant et un indice visuel au-delà de la couleur rendent le contenu lisible par tous.

## Ce que l’audit vérifie

L&#39;audit signale une opportunité pour chacun des problèmes suivants :

* **Contraste de texte insuffisant :** texte dont le rapport de contraste sur son arrière-plan est inférieur à 4,5:1, ou inférieur à 3:1 pour le texte volumineux (au moins 24 pixels, ou au moins environ 18,7 pixels en gras). La liste des éléments à corriger affiche le rapport de contraste mesuré, les couleurs de premier plan et d’arrière-plan, la taille et l’épaisseur de la police, ainsi que le rapport attendu.
* **Liens distingués uniquement par la couleur :** liens à l&#39;intérieur d&#39;un paragraphe ou d&#39;un autre bloc de texte qui n&#39;ont pas de soulignement ni d&#39;autre indice visuel et dont la couleur présente un rapport de contraste inférieur à 3:1 par rapport au texte environnant.

L’audit couvre les critères de réussite WCAG suivants : 1.4.1 Utilisation de la couleur ; 1.4.3 Contraste (minimum).

## Comment la page est vérifiée

* L’audit vérifie la page telle qu’elle est rendue sans l’éditeur, dans une fenêtre de navigateur de taille bureau (1 920 × 1 080 pixels).
* La page entière est cochée, y compris le contenu du modèle de page, tel que l’en-tête, la navigation et le pied de page, ainsi que le contenu que les scripts ajoutent à la page, tel qu’une bannière de cookie.
* Le contenu dans les cadres (`<iframe>`), tel que les vidéos, formulaires et mappages incorporés, n&#39;est pas vérifié.
* Le contraste est mesuré à partir des couleurs avec lesquelles la page est rendue, des feuilles de style comme des styles intégrés.

## Suggestions

Chaque opportunité comprend une **Description** du problème, la **règle WCAG** associée, qui renvoie à l’explication du critère de succès W3C, et son **niveau WCAG**. En dessous, une liste telle que **Corriger l&#39;un des éléments suivants** explique ce qu&#39;il faut modifier. L’audit du contraste des couleurs ne génère pas de suggestions d’IA.

## Si un élément marqué vous semble correct

Si une opportunité ne correspond pas à vos attentes, l’un des éléments suivants en est généralement la raison :

* **La couleur provient de votre thème ou d’un composant partagé.** Les couleurs du texte et des liens étant souvent définies dans les feuilles de style du site, le même problème apparaît sur chaque page qui les utilise. La correction du style résout le problème partout.
* **Le texte fait partie d&#39;un logo ou est purement décoratif.** Le WCAG ne nécessite pas de contraste pour les logos et le texte décoratif, mais l’audit ne peut pas les distinguer des autres textes. Si le texte est un logo ou un élément décoratif, vous pouvez le laisser tel quel.

## Limites connues

* **Vérifications automatisées uniquement :** l&#39;audit détecte des problèmes qui peuvent être détectés automatiquement. Une page sans opportunités n’est pas nécessairement entièrement accessible. Testez donc également la page manuellement, par exemple à l’aide d’un clavier et d’un lecteur d’écran.
* **Texte sur des images, des dégradés ou des éléments qui se chevauchent :** lorsque la couleur d’arrière-plan ne peut pas être déterminée automatiquement, le résultat doit être examiné et le contrôle en amont ne le signale pas. Vérifiez manuellement le contraste de ce texte.
* **Texte dans les images :** le texte faisant partie d’une image n’est pas coché.
* **Autres états :** seule l&#39;apparence de la page lors de son chargement est cochée. Les couleurs sur le survol, sur la mise au point et dans d’autres états ne le sont pas.
* **Images : le contenu** des images (`<iframe>`) n&#39;est pas vérifié.
* **Mise en surbrillance de l&#39;éditeur universel : la mise en surbrillance** n&#39;est pas encore prise en charge pour cet audit. Utilisez le sélecteur de texte ou CSS de l’élément pour le localiser.

## Comment résoudre

1. Dans le tableau de bord des résultats, développez **Accessibilité** et sélectionnez **Contraste des couleurs** pour passer en revue ses opportunités.
1. Consultez la description, la règle WCAG et la liste des éléments à corriger. Utilisez le navigateur d’instances pour parcourir chaque élément affecté.
1. Recherchez l’élément avec **Mise en surbrillance sur la page** ou avec le texte ou le sélecteur CSS affiché dans la section **Élément**.
1. Mettez à jour le contenu, le composant ou le modèle de la page responsable du problème :
   * **Contraste de texte insuffisant :** assombrir le texte ou éclaircir son arrière-plan, ou l&#39;inverse, jusqu&#39;à ce que le rapport de contraste atteigne le rapport attendu. Lorsque la couleur provient de votre thème, modifiez-la.
   * **Liens distingués uniquement par la couleur :** soulignez les liens dans le texte ou ajoutez un autre indice visuel qui ne dépend pas de la couleur.
1. Exécutez **Réanalyser** pour vérifier à nouveau la page après avoir apporté des modifications.

Le fonctionnement de la mise en surbrillance **sur la page** dépend de l’emplacement d’exécution du contrôle en amont :

* **Edge Delivery Services :** lorsque le contrôle en amont peut trouver l’élément sur la page, il fait défiler la page jusqu’à l’élément et le met en surbrillance.
* **AEM Sites Page Editor et Adobe Managed Services (AMS) :** lorsque le contrôle en amont peut trouver l’élément sur la page, il défile jusqu’à l’élément et le met en surbrillance. La mise en surbrillance nécessite **le mode d&#39;édition**.
* **Éditeur universel :** la mise en surbrillance n&#39;est pas encore prise en charge pour cet audit. Utilisez le sélecteur de texte ou CSS dans la section **Élément** pour trouver l’élément.

Pour plus d&#39;informations, voir [Mettre en surbrillance sur la page](../../audit-results.md#highlight-on-page).

Pour savoir comment examiner et résoudre les opportunités, consultez [Résultats d’audit dans le contrôle en amont](../../audit-results.md).
