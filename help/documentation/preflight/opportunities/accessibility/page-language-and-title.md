---
title: Contrôle en amont de l’audit de la langue et du titre de la page
description: Découvrez l’audit de la langue et du titre de la page dans Contrôle en amont pour AEM Sites Optimizer.
badgePreflightAccessibility: label="Contrôle en amont - Accessibilité" type="Caution" url="../accessibility.md" tooltip="Contrôle en amont - Accessibilité"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '747'
ht-degree: 0%
---
# Contrôle en amont : audit de la langue et du titre de la page

L’audit **Langue de la page et titre** vérifie que la page possède un titre et que la langue de la page et de toutes les parties dans une autre langue est correctement identifiée.

## Pourquoi est-ce important ?

Les lecteurs d’écran utilisent la langue d’une page pour choisir comment prononcer son texte. Une langue manquante ou incorrecte peut rendre la lecture du contenu avec un accent incorrect ou devenir impossible à comprendre. Le titre de la page est la première chose qu’un lecteur d’écran annonce. Il identifie la page dans les onglets du navigateur, les signets et les résultats de recherche.

## Ce que l’audit vérifie

L&#39;audit signale une opportunité pour chacun des problèmes suivants :

* **Titre de page manquant :** la page ne comporte aucun élément `<title>` ou est vide.
* **Langue de page manquante :** l&#39;élément `<html>` n&#39;a pas d&#39;attribut `lang`.
* **Langue non valide :** un attribut `lang` sur l&#39;élément `<html>` ou sur un autre élément n&#39;est pas un code de langue valide, par exemple `lang="english"` au lieu de `lang="en"`.
* **Langues en conflit :** les attributs `lang` et `xml:lang` sur l’élément `<html>` nomment différentes langues.

L’audit couvre les critères de réussite WCAG suivants : 2.4.2 Titre de page, 3.1.1 Langue de page et 3.1.2 Langue d’un passage.

## Comment la page est vérifiée

* L’audit vérifie la page telle qu’elle est rendue sans l’éditeur, dans une fenêtre de navigateur de taille bureau (1 920 × 1 080 pixels).
* La page entière est cochée, y compris le contenu du modèle de page, tel que l’en-tête, la navigation et le pied de page, ainsi que le contenu que les scripts ajoutent à la page, tel qu’une bannière de cookie.
* Le contenu dans les cadres (`<iframe>`), tel que les vidéos, formulaires et mappages incorporés, n&#39;est pas vérifié.

## Suggestions

Chaque opportunité comprend une **Description** du problème, la **règle WCAG** associée, qui renvoie à l’explication du critère de succès W3C, et son **niveau WCAG**. En dessous, une liste telle que **Corriger l&#39;un des éléments suivants** explique ce qu&#39;il faut modifier. L’audit de la langue et du titre de la page ne génère pas de suggestions d’IA.

## Si une valeur avec indicateur vous semble correcte

Le titre de la page et l’élément `<html>` proviennent de vos propriétés ou métadonnées de page et du modèle de page de votre site, et non du contenu de la page. Si la valeur semble correcte dans les propriétés de page, vérifiez comment le modèle l’écrit dans la page.

## Limites connues

* **Vérifications automatisées uniquement :** l&#39;audit détecte des problèmes qui peuvent être détectés automatiquement. Une page sans opportunités n’est pas nécessairement entièrement accessible. Testez donc également la page manuellement, par exemple à l’aide d’un clavier et d’un lecteur d’écran.
* **Qualité du titre :** l’audit vérifie que la page a un titre, et non qu’elle est descriptive ou unique. L’audit [Metatags](../seo/metatags.md) examine la longueur du titre.
* **Précision de la langue :** un code de langue valide qui ne correspond pas au contenu, par exemple `lang="en"` sur une page écrite en français, n&#39;est pas détecté.
* **Parties dans une autre langue :** seuls les attributs `lang` présents sont vérifiés. Le texte dans une autre langue qui n&#39;a pas d&#39;attribut `lang` n&#39;est pas détecté.
* **Mise en surbrillance de l&#39;éditeur universel : la mise en surbrillance** n&#39;est pas encore prise en charge pour cet audit. Utilisez le sélecteur de texte ou CSS de l’élément pour le localiser.

## Comment résoudre

1. Dans le tableau de bord des résultats, développez **Accessibilité** et sélectionnez **Langue de la page et titre** pour passer en revue ses opportunités.
1. Consultez la description, la règle WCAG et la liste des éléments à corriger. Utilisez le navigateur d’instances pour parcourir chaque élément affecté.
1. Recherchez l’élément avec **Mise en surbrillance sur la page** ou avec le texte ou le sélecteur CSS affiché dans la section **Élément**.
1. Mettez à jour le contenu, le composant ou le modèle de la page responsable du problème :
   * **Titre de la page :** donnez à la page un titre qui décrit son contenu dans les propriétés de la page.
   * **Langue de la page :** définissez la langue de la page afin que l’élément `<html>` ait un attribut `lang` valide, tel que `en` ou `fr-CA`.
   * **Parties dans une autre langue :** utilisez un code de langue valide dans l&#39;attribut `lang` de l&#39;élément qui les contient.
   * **Langues en conflit :** uniformisez les noms des attributs `lang` et `xml:lang` ou supprimez `xml:lang`.
1. Exécutez **Réanalyser** pour vérifier à nouveau la page après avoir apporté des modifications.

Le fonctionnement de la mise en surbrillance **sur la page** dépend de l’emplacement d’exécution du contrôle en amont :

* **Edge Delivery Services :** lorsque le contrôle en amont peut trouver l’élément sur la page, il fait défiler la page jusqu’à l’élément et le met en surbrillance.
* **AEM Sites Page Editor et Adobe Managed Services (AMS) :** lorsque le contrôle en amont peut trouver l’élément sur la page, il défile jusqu’à l’élément et le met en surbrillance. La mise en surbrillance nécessite **le mode d&#39;édition**.
* **Éditeur universel :** la mise en surbrillance n&#39;est pas encore prise en charge pour cet audit. Utilisez le sélecteur de texte ou CSS dans la section **Élément** pour trouver l’élément.

Pour plus d&#39;informations, voir [Mettre en surbrillance sur la page](../../audit-results.md#highlight-on-page).

Pour savoir comment examiner et résoudre les opportunités, consultez [Résultats d’audit dans le contrôle en amont](../../audit-results.md).
