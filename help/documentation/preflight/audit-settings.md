---
title: Paramètres de contrôle en amont
description: Découvrez comment configurer les audits de contrôle en amont pour un site ou pour l’ensemble de votre organisation dans AEM Sites Optimizer.
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: 4167e388698daeb09a6303b94f8fef3466c342c0
workflow-type: tm+mt
source-wordcount: '2412'
ht-degree: 1%
---
# Paramètres de contrôle en amont

![La page Paramètres de contrôle en amont avec l&#39;audit des liens internes développé, affichant les URL à ignorer pour le site et pour l&#39;organisation](./assets/audit-settings/hero.png){align="center"}

Certains audits de contrôle en amont comportent des paramètres qui modifient ce qu’ils vérifient, par exemple les liens à ignorer. Vous gérez ces paramètres dans AEM Sites Optimizer, sur la page **Paramètres de contrôle en amont**. Vous pouvez définir chacun d’eux pour un seul site ou pour l’ensemble de l’organisation si vous y êtes autorisé. Voir [Qui peut modifier les paramètres](#who-can-change-the-settings).

Les audits suivants comportent des paramètres :

| Audit | Configuration | Effets |
|---|---|---|
| [Liens Externes](./opportunities/seo/external-links.md) | **Domaines à ignorer** | Les liens vers ces domaines et leurs sous-domaines ne sont pas vérifiés ni signalés. |
| [Liens Internes](./opportunities/seo/internal-links.md) | **URL à ignorer** | Les liens qui correspondent à ces entrées ne sont ni vérifiés, ni comptabilisés, ni signalés. |
| [Recherche de terme](./opportunities/seo/term-search.md) | **Termes de recherche** | Recherche les mots et expressions configurés, avec les remplacements recommandés facultatifs. |

## Ouvrir les paramètres de contrôle en amont

1. Accédez à [AEM Sites Optimizer](https://experience.adobe.com/sites-optimizer/home).
1. Select **Paramètres** (icône d’engrenage) dans le volet de navigation de gauche.
1. Sur la carte **Paramètres de contrôle en amont**, sélectionnez **Gérer les paramètres**.

La page **Paramètres de contrôle en amont** s’ouvre pour le site sélectionné dans Sites Optimizer. Le texte sous le titre de la page inclut le domaine du site afin que vous puissiez voir quel site vous modifiez.

La page répertorie chaque audit qui comporte des paramètres et s’exécute pour ce site. Si un audit n’est pas exécuté pour le site, ses paramètres ne s’affichent pas. Développez un audit pour afficher et modifier ses paramètres.

Si aucun audit avec paramètres ne s&#39;exécute pour le site, la page affiche **Aucun paramètre de contrôle en amont pour ce site**. Pour activer un audit, contactez le service clientèle d’Adobe.

### Ouvrez les paramètres à partir du contrôle en amont

* **Tous les audits :** sélectionnez **Paramètres** (icône d’engrenage) dans l’en-tête de contrôle en amont ou dans **Autres actions** (**...**).
* **Un audit :** sur la page de détails **Liens internes** ou **Liens externes**, sélectionnez **Paramètres des liens internes** ou **Paramètres des liens externes** (icône d’engrenage) à la fin du titre de l’audit. La page s’ouvre avec cet audit développé.

La page s’ouvre dans un nouvel onglet du navigateur, correspondant au site de la page que vous modifiez. Si vous appartenez à plusieurs organisations, elle s’ouvre dans l’organisation que vous avez utilisée pour la dernière fois dans Experience Cloud. Si le site se trouve dans une autre organisation, basculez vers cette organisation et ouvrez à nouveau les paramètres.

### Lien vers les paramètres de contrôle en amont

Pour créer un lien direct vers la page **Paramètres de contrôle en amont** d’un site, utilisez l’URL suivante. Remplacez `<org>` par votre organisation et `<site id>` par l’ID du site :

```
https://experience.adobe.com/#/@<org>/sites-optimizer/sites/<site id>/settings/preflight
```

Pour ouvrir la page avec un audit déjà développé, ajoutez le paramètre `audit` avec le nom de l’audit dans le tableau ci-dessous. Par exemple :

```
https://experience.adobe.com/#/@<org>/sites-optimizer/sites/<site id>/settings/preflight?audit=internal-links-preflight
```

| Audit | Valeur de `audit` |
|---|---|
| Liens externes | `external-links-preflight` |
| Liens internes | `internal-links-preflight` |
| **Recherche de terme** | `term-search` |

Sans le paramètre `audit`, la page s’ouvre avec tous les audits réduits. Cela se produit également lorsque la valeur ne figure pas dans le tableau ou lorsque l’audit ne s’exécute pas pour le site. Dans ce cas, la page supprime également le paramètre de l’URL.

## Qui peut modifier les paramètres ?

Toute personne pouvant consulter un site peut ouvrir sa page **Paramètres de contrôle en amont**. Pour modifier les paramètres, vous avez besoin de l’accès suivant. Pour plus d&#39;informations, voir [Gérer les autorisations utilisateur](../manage-permissions.md).

* **Ce site :** la fonctionnalité **Configurer** pour le site. Sans cela, la page affiche **Vous pouvez afficher ces paramètres, mais vous n&#39;êtes pas autorisé à les modifier.** Si la gestion des utilisateurs [et des accès](../manage-permissions.md#turn-on-user-and-access-management) n’est pas activée pour votre organisation, toute personne pouvant ouvrir la page peut modifier les paramètres de ce site.
* **Organisation :** la fonctionnalité **Configurer** pour le site et l’accès à l’échelle de l’organisation qui inclut **Configurer**. Voir [Rôles à l’échelle de l’organisation](../manage-permissions.md#organization-wide-roles-admin-console).

Lorsque vous pouvez modifier les paramètres de ce site, mais pas ceux de l&#39;organisation, vous pouvez voir les entrées de l&#39;organisation, mais vous ne pouvez pas les modifier. La page affiche l’une des notes suivantes pour expliquer pourquoi :

| Remarque | Que faire |
|---|---|
| **Vous pouvez modifier les paramètres de ce site, mais pas ceux de l&#39;organisation. Pour obtenir l&#39;accès, demandez à un administrateur de votre organisation.** | Demandez à un administrateur ou une administratrice de votre organisation un accès à l’échelle de l’organisation. |
| **Vous pouvez modifier les paramètres de ce site, mais pas ceux de l&#39;organisation. Pour modifier les paramètres de l’organisation, contactez le service clientèle d’Adobe.** | La gestion des utilisateurs et des accès n’est pas activée pour votre organisation, de sorte que seul Adobe peut modifier les paramètres de l’organisation. Contactez le service clientèle d’Adobe. Voir [Activer la gestion des utilisateurs et des accès](../manage-permissions.md#turn-on-user-and-access-management). |
| **Nous n&#39;avons pas pu vérifier si vous pouvez modifier les paramètres de l&#39;organisation. Réessayez plus tard.** | Sites Optimizer n’a pas pu vérifier votre accès. Rechargez la page ultérieurement. |

## Paramètres du site et de l’organisation

Chaque paramètre comporte deux listes d’entrées :

* **Ce site :** entrées qui s&#39;appliquent uniquement au site que vous modifiez.
* **Organisation :** entrées qui s’appliquent à chaque site de votre organisation.

L’audit utilise les deux listes ensemble. Par exemple, si la liste d’organisation ignore `example.com` et que la liste de ce site ignore `example.org`, l’audit Liens externes de ce site ignore les deux domaines.

La page affiche les entrées des deux listes dans un seul tableau. La colonne **Étendue** affiche la liste dans laquelle se trouve chaque entrée :

| Portée | L’entrée se trouve dans | Elle s’applique à | **S’applique à** dans la boîte de dialogue |
|---|---|---|---|
| **Site** | Liste pour ce site | Uniquement ce site | **Ce site** |
| **Org** | La liste des organisations | Chaque site de votre organisation | **Organisation** |
| **Org** et **Site** | Les deux listes | Chaque site de votre organisation | **Organisation** |

La colonne suivante, nommée en fonction du paramètre, telle que **URL à ignorer**, affiche l&#39;entrée. Si vous pouvez modifier l’entrée, sa ligne contient également les boutons Modifier et Supprimer.

Pour les **domaines à ignorer** et les **URL à ignorer**, les règles suivantes s&#39;appliquent :

* Une entrée pour ce site ne peut pas répéter une entrée d&#39;organisation, car l&#39;entrée d&#39;organisation s&#39;applique déjà à ce site. La page affiche **Cette entrée s&#39;applique déjà à l&#39;organisation.**
* Lorsque vous ajoutez une entrée d’organisation que la liste de ce site contient déjà, la page supprime l’entrée de la liste de ce site et vous le dit. Les listes des autres sites ne changent pas.
* Une entrée peut se trouver dans les deux listes si elle a été enregistrée dans les deux listes auparavant. Lorsque vous pouvez modifier les paramètres de l’organisation et que vous modifiez cette entrée, la boîte de dialogue commence à **Organisation** et votre modification remplace les deux copies.

**Les termes de recherche** utilisent des colonnes distinctes pour **le texte de recherche** et **le remplacement recommandé**. Une entrée de site peut répéter un terme de recherche d’organisation afin de fournir un remplacement différent pour ce site. Voir [Recherche de termes : Termes de recherche](#term-search-search-terms).

## Ajouter, modifier et supprimer des entrées

Pour ajouter une entrée :

1. Développez l’audit.
1. Sélectionnez **Ajouter**. Une boîte de dialogue s’ouvre.
1. Saisissez l’entrée.
1. Si vous pouvez modifier les paramètres de l’organisation, choisissez **S’applique à** : **Ce site** (valeur par défaut) ou **L’organisation**. Dans le cas contraire, l’entrée s’applique à ce site.
1. Sélectionnez **Ajouter**. Si l’entrée n’est pas valide, la boîte de dialogue vous indique pourquoi, et rien n’est ajouté.

Une nouvelle entrée affiche **Nouveau** en haut du tableau jusqu&#39;à ce que vous enregistriez.

Pour modifier une entrée existante, utilisez les boutons de sa ligne :

* Pour modifier l’entrée, sélectionnez le bouton Modifier (l’icône représentant un crayon). Modifiez l’entrée, puis sélectionnez **Appliquer**. Si vous pouvez modifier les paramètres d&#39;organisation, vous pouvez également modifier **S&#39;applique à** pour déplacer l&#39;entrée vers l&#39;autre liste.
* Pour supprimer l’entrée, sélectionnez le bouton Supprimer (l’icône de la corbeille).

Vous ne pouvez modifier et supprimer des entrées d&#39;organisation que si vous pouvez modifier les paramètres de l&#39;organisation.

Vos modifications ne sont pas enregistrées tant que vous n&#39;avez pas sélectionné **Enregistrer**. D&#39;ici là, le titre de l&#39;audit affiche **Modifications non enregistrées**. Pour annuler toutes les modifications non enregistrées pour l’audit, sélectionnez **Ignorer les modifications**.

## Enregistrer les paramètres

Select **Enregistrer** pour enregistrer les modifications pour un audit. Chaque audit possède son propre bouton **Enregistrer**.

Si vos modifications incluent des entrées d&#39;organisation, le champ **Enregistrer les modifications pour l&#39;organisation ?** La boîte de dialogue vous demande de confirmer, car les modifications s’appliquent à chaque site de votre organisation. Select **Enregistrer** pour continuer.

Une fois l’enregistrement terminé, la page affiche **Paramètres de contrôle en amont enregistrés.**

Si un autre utilisateur ou une autre utilisatrice a modifié les paramètres d’organisation pendant que vous étiez en train de les modifier, l’enregistrement s’arrête et la page recharge les paramètres. Effectuez à nouveau vos modifications, puis enregistrez-les.

Les paramètres s’appliquent à l’exécution de contrôle en amont suivante. Ils ne modifient pas les résultats déjà affichés par le contrôle en amont. Pour appliquer les nouveaux paramètres à une page, sélectionnez **Réanalyser** en contrôle en amont. Voir [Résultats de l&#39;audit en contrôle en amont](./audit-results.md#toolbar).

## Liens externes : domaines à ignorer

Les liens vers un domaine dans **Domaines à ignorer** et vers ses sous-domaines ne sont pas vérifiés et ne sont pas signalés. Par exemple, `example.com` ignore également `www.example.com` et `blog.example.com`. Cependant, `www.example.com` n’ignore pas `example.com`.

Saisissez un nom de domaine uniquement :

* N’incluez pas `https://`, de chemin d’accès, de port, d’espaces ni de caractères génériques tels que `*`.
* Inclure au moins un point, par exemple `example.com`.
* Utilisez uniquement des lettres, des chiffres, des tirets et des points. Un trait d’union ne peut pas être le premier ou le dernier entre deux points.
* Saisissez un nom de domaine internationalisé sous sa forme `xn--` (punycode). Par exemple, saisissez `bücher.example` comme `xn--bcher-kva.example`.

Les lettres majuscules deviennent minuscules et un point à la fin est supprimé. Chaque liste peut comporter jusqu’à 200 domaines.

Pour plus d&#39;informations sur l&#39;audit, voir [Audit des liens externes](./opportunities/seo/external-links.md).

## Liens internes : URL à ignorer

L&#39;audit des liens internes ne vérifie, ne compte pas et ne signale pas un lien qui correspond à une entrée dans **URL à ignorer**.

### Saisir une entrée

Saisissez le chemin d’accès auquel la page renvoie :

* Sur un site AEM, saisissez le chemin d’accès au contenu, par exemple `/content/site/en/page.html`.
* Sur un site qui utilise l’éditeur universel avec Edge Delivery Services, saisissez le chemin du site, par exemple `/en/page`.

Les espaces avant et après une entrée sont supprimés. Chaque liste peut comporter jusqu’à 200 entrées. Chaque entrée peut contenir jusqu&#39;à 2 048 caractères, en comptant le chemin d&#39;accès, le `#` et le fragment.

### Correspondance des liens

* **Exact et sensible à la casse :** une entrée correspond uniquement au même chemin d’accès. Les caractères génériques ne sont pas pris en charge.
* **Chaîne de requête et barre oblique de fin :** sont toutes deux ignorées. `/a` et `/a/` sont la même entrée, mais `/a.html` est une entrée différente.
* **Page d&#39;accueil :** `/` ignore uniquement les liens vers la page d&#39;accueil, et non le site entier.
* **Fragments :** une entrée sans fragment ignore chaque lien vers cette page. Une entrée avec un fragment, telle que `/page#pricing`, ignore uniquement les liens avec exactement ce fragment.
Ajoutez le fragment lorsque JavaScript le gère, par exemple un itinéraire tel que `/app#/settings` ou un onglet créé lors du chargement de la page. Le contrôle **Fragment manquant** ne signale alors pas un lien qui fonctionne.
* **Caractères codés :** un caractère codé et le caractère brut sont identiques. Par exemple, `/fr/%C3%A9t%C3%A9.html` et `/fr/été.html` correspondent. Un `%`, `/`, `?`, `#` ou un espace codé, tel que `%20`, reste codé. Un `%` qui ne commence pas un caractère codé est enregistré en tant que `%25`.
* **Les segments point :** `.` et `..` segments sont résolus. Par exemple, `/a/../b` est enregistré sous `/b`.
* **Hôte :** une entrée avec un hôte, tel que `https://www.example.com/a`, correspond uniquement aux liens vers cet hôte et ce port. `http` et `https` sont identiques.
L’audit des liens internes vérifie uniquement les liens vers l’hôte de la page que vous modifiez. Ainsi, une entrée avec un autre hôte n&#39;a généralement aucun effet. Pour ignorer les liens vers un autre site, ajoutez son domaine à [Domaines à ignorer](#external-links-domains-to-ignore) à la place.

### Entrées non valides

La page n’ajoute pas d’entrée et Sites Optimizer ne l’enregistre pas lorsque l’entrée :

* ne comporte aucun hôte et ne commence pas par `/`. Par exemple, `page.html`, `../page.html`, `?x` et `..` ne sont pas valides. Ils ne sont pas enregistrés comme page d’accueil.
* commence par `//`.
* contient un espace ou un caractère de contrôle dans l’hôte, le chemin d’accès ou le fragment. Un espace dans la chaîne de requête est autorisé, car la chaîne de requête est ignorée.
* contient un onglet ou un saut de ligne.
* contient `*`, également lorsqu’il est codé en `%2A`.
* contient un nom d&#39;utilisateur ou un mot de passe, tel que `user:password@`.
* utilise un schéma autre que `http` ou `https`.
* dispose d’une adresse IPv6 entre crochets en tant qu’hôte.
* dispose d’un hôte internationalisé qui n’est pas en punycode.

### Remarques lorsque vous ajoutez une entrée

Après avoir ajouté une entrée, la page peut afficher un avis dans sa ligne. Un avis vous indique quand :

* la page a remplacé l’entrée par le formulaire qu’elle enregistre, par exemple sans chaîne de requête ni barre oblique.
* l’entrée possède un hôte ; elle ne fait donc correspondre que les liens vers cet hôte. Voir **Hôte** dans [Comment les liens sont-ils associés](#how-links-are-matched).
* l’entrée couvre également les entrées qui se trouvent déjà dans la liste. Par exemple, vous avez ajouté `/my/page` alors que `/my/page#hello` est dans la liste. La page conserve `/my/page#hello`, mais elle n’a plus d’effet. Supprimez-le si vous n’en avez plus besoin.

La page n’ajoute pas d’entrée déjà couverte par une entrée plus large. Par exemple, `/a` ignore déjà `/a#top` et `https://www.example.com/a`, vous ne pouvez donc pas les ajouter. Pour ignorer uniquement les liens plus étroits, supprimez d’abord l’entrée plus large.

Pour plus d&#39;informations sur l&#39;audit, voir [Audit des liens internes](./opportunities/seo/internal-links.md).

## Recherche de termes : termes de recherche

L’audit de recherche de termes recherche les mots et expressions dans **Termes de recherche** et recommande le remplacement configuré pour chacun d’eux. Les paramètres **Recherche à terme** s’affichent uniquement lorsque l’audit est activé pour le site.

### Ajouter un terme de recherche

1. [Ouvrez les paramètres de contrôle en amont](#open-the-preflight-settings) et développez **Recherche de termes**.
1. Dans **Termes de recherche**, sélectionnez **Ajouter**.
1. Entrez **Texte de recherche**, jusqu&#39;à 200 caractères. Ce champ est obligatoire. Les espaces de début et de fin sont supprimés et les espaces consécutifs deviennent un espace unique.
1. Éventuellement, saisissez un **remplacement recommandé**, jusqu&#39;à 500 caractères. Laissez ce champ vide pour demander aux auteurs de réviser le texte correspondant sans recommander de libellé spécifique.
1. Si vous pouvez modifier les paramètres de l’organisation, choisissez **S’applique à** : **Ce site** ou **L’organisation**.
1. Select **Ajouter**, puis **Enregistrer** pour l’audit. Confirmez toute modification à l’échelle de l’organisation lorsque vous y êtes invité.

Chaque liste prend en charge jusqu’à 100 termes. Ainsi, un site peut utiliser jusqu’à 200 termes dans ses listes de sites et d’organisations. Un remplacement recommandé identique au texte de recherche après la normalisation des espaces est rejeté. Un remplacement qui modifie uniquement les majuscules, tel que `tbd` en `TBD`, est autorisé.

### Combinaison des termes de site et d’organisation

L’audit vérifie les termes des deux listes. Le texte de recherche est comparé sans tenir compte de la casse lors de la combinaison d’entrées :

* Un terme de site qui ne figure pas dans la liste d’organisations ajoute un autre terme à vérifier.
* Une entrée de site avec le même texte de recherche remplace le remplacement recommandé par l&#39;organisation lorsque le site fournit un remplacement.
* Un remplacement de site vierge conserve le remplacement de l’organisation. Le tableau identifie le remplacement comme hérité.
* La suppression d’une entrée de site restaure l’entrée d’organisation si elle existe. Cela n&#39;empêche pas la vérification de vérifier la durée de l&#39;organisation.

Utilisez les boutons Modifier et Supprimer pour modifier des entrées existantes, puis sélectionnez **Enregistrer**. Les paramètres s’appliquent à l’exécution de contrôle en amont suivante. Select **Réanalyser** pour vérifier une page avec les termes enregistrés.

Il n&#39;y a pas de conditions intégrées. Si les deux listes sont vides, un audit de recherche de termes activé s’affiche comme réussi car il n’y a rien à rechercher.

Pour obtenir des règles de correspondance et des conseils sur la résolution des résultats, consultez [Audit de recherche à terme](./opportunities/seo/term-search.md).
