---
title: Contrôle en amont de l’audit des libellés ARIA
description: Découvrez l’audit des libellés ARIA dans Contrôle en amont pour AEM Sites Optimizer.
badgePreflightAccessibility: label="Contrôle en amont - Accessibilité" type="Caution" url="../accessibility.md" tooltip="Contrôle en amont - Accessibilité"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '999'
ht-degree: 0%
---
# Contrôle en amont : audit des libellés ARIA

L’audit des **libellés ARIA** identifie les éléments que les technologies d’assistance ne peuvent pas identifier ou annoncer correctement : contrôles et liens sans nom accessible, champs de formulaire sans libellé, balises ARIA non valides et listes qui ne sont pas structurées correctement.

## Pourquoi est-ce important ?

Les lecteurs d’écran et d’autres technologies d’assistance annoncent chaque élément par son nom, son rôle et son état. Un bouton qui affiche uniquement une icône, un lien sans texte ou un champ de formulaire sans libellé est simplement annoncé comme un « bouton », un « lien » ou un « texte de modification », de sorte que les gens ne peuvent pas dire ce qu’il fait. Une balise ARIA non valide peut être pire que rien : elle peut annoncer le mauvais rôle ou masquer complètement le contenu des technologies d’assistance. Les noms et la structure corrects permettent à tous de comprendre et d’utiliser la page.

## Ce que l’audit vérifie

L&#39;audit signale une opportunité pour chacun des types de problèmes suivants :

* **Noms accessibles manquants :** boutons, liens, boutons d’image, listes de sélection, `<summary>` éléments, cadres, `<object>` éléments, zones cliquables et widgets ARIA tels que des onglets, infobulles, bascules, compteurs et barres de progression qui n’ont pas de nom que les technologies d’assistance peuvent annoncer.
* **Champs de formulaire :** champs sans libellé et `autocomplete` valeurs non valides.
* **Balisage ARIA non valide :** rôles qui n’existent pas ou sont obsolètes ; attributs mal orthographiés, dont les valeurs ne sont pas valides, qui ne sont pas autorisés pour l’élément ou son rôle, ou qui sont manquants lorsque le rôle les exige ; et rôles utilisés sans les rôles parent ou enfant dont ils ont besoin.
* **Contenu masqué des technologies d’assistance :** `aria-hidden="true"` dans le corps de la page et éléments masqués qui peuvent toujours recevoir le focus au clavier.
* **Liste et structure de contrôle :** listes (`<ul>`, `<ol>` et `<dl>`) contenant des éléments auxquels elles ne devraient pas être associées, éléments de liste en dehors d&#39;une liste et contrôles interactifs imbriqués dans d&#39;autres contrôles interactifs.

L’audit couvre les critères de réussite WCAG suivants : 1.1.1 Contenu non textuel ; 1.3.1 Informations et relations ; 1.3.5 Identification de l’objectif de saisie ; 2.4.4 Objectif du lien (selon le contexte) ; 4.1.2 Nom, rôle, valeur.

## Comment la page est vérifiée

* L’audit vérifie la page telle qu’elle est rendue sans l’éditeur, dans une fenêtre de navigateur de taille bureau (1 920 × 1 080 pixels).
* La page entière est cochée, y compris le contenu du modèle de page, tel que l’en-tête, la navigation et le pied de page, ainsi que le contenu que les scripts ajoutent à la page, tel qu’une bannière de cookie.
* Le contenu dans les cadres (`<iframe>`), tel que les vidéos, formulaires et mappages incorporés, n&#39;est pas vérifié.

## Suggestions

Chaque opportunité comprend une **Description** du problème, la **règle WCAG** associée, qui renvoie à l’explication du critère de succès W3C, et son **niveau WCAG**. En dessous, une liste telle que **Corriger l&#39;un des éléments suivants** explique ce qu&#39;il faut modifier. L’audit des libellés ARIA ne génère pas de suggestions d’IA.

## Si un élément marqué vous semble correct

Si une opportunité ne correspond pas à vos attentes, l’un des éléments suivants en est généralement la raison :

* **L’élément fait partie de votre modèle de page ou d’un composant partagé.** Les éléments de l’en-tête, de la navigation et du pied de page sont vérifiés avec votre contenu. La correction du modèle ou du composant résout le problème sur chaque page qui l’utilise.
* **L&#39;élément provient d&#39;un script tiers.** Les bannières de cookies et tout autre contenu que les scripts ajoutent à la page sont également vérifiés, à moins qu’ils ne se trouvent dans un cadre. Corrigez-les dans la configuration de l’outil ou contactez son fournisseur.
* **Le nom s’affiche visuellement, mais n’est pas disponible pour les technologies d’assistance.** Une icône, une police d’icône ou du texte dans une image d’arrière-plan CSS ne donne pas de nom à un élément. Ajoutez un texte que les technologies d’assistance peuvent lire, tel qu’une étiquette d’accessibilité.

## Limites connues

* **Vérifications automatisées uniquement :** l&#39;audit détecte des problèmes qui peuvent être détectés automatiquement. Une page sans opportunités n’est pas nécessairement entièrement accessible. Testez donc également la page manuellement, par exemple à l’aide d’un clavier et d’un lecteur d’écran.
* **Qualité du nom :** l’audit vérifie qu’un élément porte un nom et non que le nom a un sens. Aucun bouton nommé « Cliquez ici » n’est signalé. Vérifier les noms manuellement.
* **Vérifications à réviser :** certains problèmes ne peuvent être confirmés que par une personne, et le contrôle en amont ne les signale actuellement pas : champs de formulaire avec plusieurs libellés, identifiants utilisés par des attributs ARIA et des libellés qui ne sont pas uniques, cadres avec le même titre, et `aria-braille` attributs sans équivalent en braille.
* **Images : le contenu** des images (`<iframe>`) n&#39;est pas vérifié.
* **Mise en surbrillance de l&#39;éditeur universel : la mise en surbrillance** n&#39;est pas encore prise en charge pour cet audit. Utilisez le sélecteur de texte ou CSS de l’élément pour le localiser.

## Comment résoudre

1. Dans le tableau de bord des résultats, développez **Accessibilité** et sélectionnez **Libellés ARIA** pour passer en revue ses opportunités.
1. Consultez la description, la règle WCAG et la liste des éléments à corriger. Utilisez le navigateur d’instances pour parcourir chaque élément affecté.
1. Recherchez l’élément avec **Mise en surbrillance sur la page** ou avec le texte ou le sélecteur CSS affiché dans la section **Élément**.
1. Mettez à jour le contenu, le composant ou le modèle de la page responsable du problème :
   * **Nom accessible manquant :** ajoutez du texte visible ou un nom accessible tel que le libellé d’accessibilité du composant, `aria-label` ou `aria-labelledby`. Le nom doit décrire la fonction du contrôle ou l&#39;emplacement du lien.
   * **Champ de formulaire :** associez le champ à un `<label>` visible et utilisez une valeur `autocomplete` valide.
   * **ARIA non valide :** corrigez ou supprimez le rôle ou l&#39;attribut. Les éléments HTML natifs, tels que `<button>` et `<nav>`, n’ont souvent pas besoin du tout d’ARIA.
   * **Contenu pouvant être focalisé masqué :** supprimez `aria-hidden="true"` ou rendez les éléments masqués infocalisables.
   * **Structure :** conservez uniquement les éléments de liste directement dans les listes, placez les éléments de liste dans une liste et n&#39;imbriquez pas les contrôles interactifs.
1. Exécutez **Réanalyser** pour vérifier à nouveau la page après avoir apporté des modifications.

Le fonctionnement de la mise en surbrillance **sur la page** dépend de l’emplacement d’exécution du contrôle en amont :

* **Edge Delivery Services :** lorsque le contrôle en amont peut trouver l’élément sur la page, il fait défiler la page jusqu’à l’élément et le met en surbrillance.
* **AEM Sites Page Editor et Adobe Managed Services (AMS) :** lorsque le contrôle en amont peut trouver l’élément sur la page, il défile jusqu’à l’élément et le met en surbrillance. La mise en surbrillance nécessite **le mode d&#39;édition**.
* **Éditeur universel :** la mise en surbrillance n&#39;est pas encore prise en charge pour cet audit. Utilisez le sélecteur de texte ou CSS dans la section **Élément** pour trouver l’élément.

Pour plus d&#39;informations, voir [Mettre en surbrillance sur la page](../../audit-results.md#highlight-on-page).

Pour savoir comment examiner et résoudre les opportunités, consultez [Résultats d’audit dans le contrôle en amont](../../audit-results.md).
