---
title: Contrôle en amont des tables de données
description: Découvrez l’audit des tables de données dans la section Contrôle en amont pour AEM Sites Optimizer.
badgePreflightAccessibility: label="Contrôle en amont - Accessibilité" type="Caution" url="../accessibility.md" tooltip="Contrôle en amont - Accessibilité"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '602'
ht-degree: 0%
---
# Contrôle en amont - Audit des tableaux de données

L’audit **Tableaux de données** vérifie que les cellules du tableau qui nomment leurs en-têtes avec l’attribut `headers` pointent vers les cellules d’en-tête du même tableau.

## Pourquoi est-ce important ?

Lorsqu’un utilisateur ou une utilisatrice de lecteur d’écran se déplace dans un tableau de données, le lecteur d’écran annonce les en-têtes de chaque cellule afin que l’utilisateur ou l’utilisatrice sache ce que chaque valeur signifie. Lorsque les en-têtes et les cellules ne sont pas correctement associés, ces annonces sont incorrectes ou manquantes, et les données du tableau deviennent difficiles à comprendre.

## Ce que l’audit vérifie

L&#39;audit signale une opportunité pour le problème suivant :

* **En-têtes qui font référence à des cellules incorrectes :** cellules dont l&#39;attribut `headers` fait référence à des identifiants qui ne sont pas des cellules d&#39;en-tête (`<th>`) dans le même tableau.

L’audit couvre les critères de réussite WCAG suivants : 1.3.1 Informations et relations.

## Comment la page est vérifiée

* L’audit vérifie la page telle qu’elle est rendue sans l’éditeur, dans une fenêtre de navigateur de taille bureau (1 920 × 1 080 pixels).
* La page entière est cochée, y compris le contenu du modèle de page, tel que l’en-tête, la navigation et le pied de page, ainsi que le contenu que les scripts ajoutent à la page, tel qu’une bannière de cookie.
* Le contenu dans les cadres (`<iframe>`), tel que les vidéos, formulaires et mappages incorporés, n&#39;est pas vérifié.

## Suggestions

Chaque opportunité comprend une **Description** du problème, la **règle WCAG** associée, qui renvoie à l’explication du critère de succès W3C, et son **niveau WCAG**. En dessous, une liste telle que **Corriger l&#39;un des éléments suivants** explique ce qu&#39;il faut modifier. L’audit des tableaux de données ne génère pas de suggestions d’IA.

## Limites connues

* **Vérifications automatisées uniquement :** l&#39;audit détecte des problèmes qui peuvent être détectés automatiquement. Une page sans opportunités n’est pas nécessairement entièrement accessible. Testez donc également la page manuellement, par exemple à l’aide d’un clavier et d’un lecteur d’écran.
* **Cellules d’en-tête sans cellules de données :** les cellules d’en-tête qui ne décrivent aucune cellule de données ne peuvent être confirmées que par une personne, et le contrôle en amont ne les signale actuellement pas.
* **Tableaux sans en-têtes :** tableaux de données qui n’ont aucune cellule d’en-tête et aucune légende écrite en tant que cellule de tableau ne sont pas vérifiés.
* **Tableaux de disposition :** le fait qu&#39;un tableau soit utilisé pour la disposition ou pour les données n&#39;est pas vérifié.
* **Images : le contenu** des images (`<iframe>`) n&#39;est pas vérifié.
* **Mise en surbrillance de l&#39;éditeur universel : la mise en surbrillance** n&#39;est pas encore prise en charge pour cet audit. Utilisez le sélecteur de texte ou CSS de l’élément pour le localiser.

## Comment résoudre

1. Dans le tableau de bord des résultats, développez **Accessibilité** et sélectionnez **Tableaux de données** pour passer en revue ses opportunités.
1. Consultez la description, la règle WCAG et la liste des éléments à corriger. Utilisez le navigateur d’instances pour parcourir chaque élément affecté.
1. Recherchez l’élément avec **Mise en surbrillance sur la page** ou avec le texte ou le sélecteur CSS affiché dans la section **Élément**.
1. Mettez à jour le contenu, le composant ou le modèle de la page responsable du problème :
   * **Les en-têtes qui font référence aux cellules incorrectes :** faites en sorte que chaque attribut `headers` fasse référence aux identifiants des cellules d’en-tête dans le même tableau, ou utilisez `scope` sur les cellules d’en-tête à la place.
1. Exécutez **Réanalyser** pour vérifier à nouveau la page après avoir apporté des modifications.

Le fonctionnement de la mise en surbrillance **sur la page** dépend de l’emplacement d’exécution du contrôle en amont :

* **Edge Delivery Services :** lorsque le contrôle en amont peut trouver l’élément sur la page, il fait défiler la page jusqu’à l’élément et le met en surbrillance.
* **AEM Sites Page Editor et Adobe Managed Services (AMS) :** lorsque le contrôle en amont peut trouver l’élément sur la page, il défile jusqu’à l’élément et le met en surbrillance. La mise en surbrillance nécessite **le mode d&#39;édition**.
* **Éditeur universel :** la mise en surbrillance n&#39;est pas encore prise en charge pour cet audit. Utilisez le sélecteur de texte ou CSS dans la section **Élément** pour trouver l’élément.

Pour plus d&#39;informations, voir [Mettre en surbrillance sur la page](../../audit-results.md#highlight-on-page).

Pour savoir comment examiner et résoudre les opportunités, consultez [Résultats d’audit dans le contrôle en amont](../../audit-results.md).
