---
title: Gérer les autorisations utilisateur
description: Découvrez comment gérer l’accès et les fonctionnalités pour les utilisateurs et les groupes d’utilisateurs dans AEM Sites Optimizer.
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: baa8fd421a1e8c13fe6a3ee1f3c825cc330d8aae
workflow-type: tm+mt
source-wordcount: '1713'
ht-degree: 1%
---
# Gestion des autorisations utilisateur

Contrôlez qui peut accéder à un site dans Sites Optimizer et ce qu’il peut en faire. Access est construit à partir d&#39;un petit ensemble de *fonctionnalités* indépendantes — Afficher, Modifier, Déployer, Configurer et Gérer les utilisateurs — que vous accordez à des personnes individuelles ou à des groupes d&#39;utilisateurs.

L’accès est **additif** : les autorisations d’une personne représentent la somme de tout ce qui lui a été accordé. Il n&#39;y a pas de « refus », donc les subventions ne se contredisent jamais ou ne s&#39;annulent jamais. Pour accorder moins d’accès à quelqu’un, supprimez une autorisation plutôt que d’essayer de la remplacer.

Pour gérer l’accès, ouvrez l’onglet **Autorisations** (l’icône de cadenas dans le volet de navigation de gauche), puis sélectionnez le site à gérer.

![Page Autorisations dans Sites Optimizer](./assets/settings/permissions-page.png){align="center"}

## Accorder l’accès

Une personne peut y accéder de deux manières différentes, qui fonctionnent ensemble :

- **Accès à l’échelle de l’organisation** : attribué par l’administrateur de l’organisation Adobe dans le [Adobe Admin Console](https://adminconsole.adobe.com/). Elle s’applique à tous les sites de votre entreprise. Utilisez-le pour les personnes qui ont besoin du même accès partout.
- **Accès au niveau du site** — attribué dans Sites Optimizer, dans l’onglet **Autorisations**. Il s’applique à un seul site et peut être aussi large ou étroit que vous le souhaitez. Aucun accès Admin Console n’est requis.

>[!NOTE]
>
>Les deux calques s’additionnent. Une personne disposant d’un accès en affichage à l’échelle de l’organisation qui bénéficie également de la autorisation Modifier sur un site peut afficher chaque site et le modifier. Pour limiter une personne à un seul site, veillez à ce qu’elle ne détienne pas également un rôle à l’échelle de l’organisation.

### Rôles à l’échelle de l’organisation (Admin Console)

L’accès à l’échelle de l’organisation provient de l’un des deux **rôles de produit AEM Sites Optimizer**, affectés dans le [Adobe Admin Console](https://adminconsole.adobe.com/) :

- **ASO Manager** : accès complet à chaque site, y compris **Gérer les utilisateurs**. Un responsable peut ouvrir l’onglet **Autorisations** pour n’importe quel site et attribuer l’accès à d’autres.
- **Utilisateur ASO** — accès en lecture seule à chaque site. Aucune modification et aucune gestion des utilisateurs.

Pour attribuer un rôle, vous devez être **administrateur système** pour l’organisation ou **administrateur de produit** pour AEM Sites Optimizer.

1. Connectez-vous à [Adobe Admin Console](https://adminconsole.adobe.com/).
1. Accédez à **Produits** et sélectionnez **AEM Sites Optimizer**.
1. Ouvrez l’onglet **Utilisateurs** et ajoutez l’utilisateur par e-mail (ou sélectionnez un utilisateur existant).
1. Cliquez sur l’icône **+** (ajouter) pour ajouter un profil de produit, puis choisissez le profil de produit.

   ![Choix du profil de produit d&#39;un utilisateur dans le Adobe Admin Console](./assets/settings/permissions-admin-console-product-profile.png){align="center"}

1. Cliquez sur **Suivant**.
1. Choisissez le rôle : **Gestionnaire ASO** pour un accès complet ou **Utilisateur ASO** pour un accès en lecture seule, puis cliquez sur **Appliquer**.

   ![Sélection du rôle de responsable ASO dans le Adobe Admin Console](./assets/settings/permissions-admin-console-aso-manager-role.png){align="center"}

   ![Sélection du rôle Utilisateur ASO dans le Adobe Admin Console](./assets/settings/permissions-admin-console-aso-user-role.png){align="center"}

Pour plus d&#39;informations sur l&#39;ajout d&#39;utilisateurs, voir [Intégration d&#39;utilisateurs](setup/onboard-users.md).

>[!IMPORTANT]
>
>Seul un administrateur d’organisation peut accorder l’autorisation **Gérer les utilisateurs** à l’échelle de l’organisation. Un membre disposant de **Gérer les utilisateurs** sur un site peut attribuer l’accès à ce site, mais ne peut pas créer de **gestionnaire ASO** à l’échelle de l’organisation.

## Niveaux de fonctionnalité

Chaque fonctionnalité contrôle un type d’action. Ils sont indépendants ; par exemple, vous pouvez accorder Déployer sans modifier.

| Fonction | Description | Ce qu’il ne permet pas |
|---|---|---|
| Mode | Affichez les données du site (opportunités, suggestions, correctifs, rapports et configuration) sans rien modifier. | Toute modification. |
| Modifier | Créer et modifier des opportunités et des suggestions (ce qui doit changer). | Publier des modifications, modifier des paramètres ou gérer des utilisateurs. |
| Déployer | Publiez les correctifs en direct sur le site et annulez-les. | Gestion des utilisateurs. |
| Configurer | Modifiez les paramètres et les connexions du site, y compris ses [paramètres de contrôle en amont](./preflight/audit-settings.md). | Publication de correctifs ou gestion des utilisateurs. |
| Gérer les utilisateurs et les utilisatrices | Accorder ou révoquer l&#39;accès d&#39;autres membres au site. | Gestion d’un site auquel la personne n’a pas déjà accès |

>[!NOTE]
>
>**La vue est toujours incluse.** Chaque subvention inclut l&#39;option Afficher automatiquement — vous ne pouvez pas gérer, configurer, modifier ou déployer quelque chose que vous ne pouvez pas voir. Pour cette raison, la vue ne peut pas être supprimée seule. Pour supprimer complètement l&#39;accès d&#39;une personne, supprimez le membre (voir [Modifier ou supprimer un membre](#edit-or-remove-a-member) ci-dessous) au lieu de décocher toutes les fonctionnalités.

## Étendue de l’accès aux types d’opportunités

Sur un seul site, vous pouvez accorder l’affichage, la modification et le déploiement pour **des types d’opportunités spécifiques** (par exemple, Core Web Vitals ou liens internes rompus) plutôt que pour l’ensemble du site. Cela permet à une seule personne de modifier Core Web Vitals tout en ne visualisant que le reste.

- **Affichage**, **Modifier** et **Déployer** peuvent être limités à un ou plusieurs types d’opportunités, ou à **Tous** les types d’opportunités.
- **Configurer** et **Gérer les utilisateurs** s&#39;appliquent toujours à l&#39;ensemble du site ; ils ne peuvent pas être limités à un type d&#39;opportunité.

Chaque subvention étendue apparaît comme sa propre ligne pour le membre, avec une colonne **S’applique à** indiquant le type d’opportunité, **Tous** ou **À l’échelle du site**.

>[!CAUTION]
>
>La portée limite uniquement ce que *que* accorde — elle ne supprime jamais l&#39;accès qu&#39;une autre octroi fournit. Si une personne dispose également d’un accès à l’échelle de l’organisation ou d’une autorisation de type **Tous**, cet accès plus étendu s’applique toujours. Ainsi, pour vraiment limiter quelqu&#39;un à des types d&#39;opportunités spécifiques, assurez-vous qu&#39;il ne détient pas également un rôle plus large ou une subvention de type **Tous**.

## Octroi de l’accès aux groupes d’utilisateurs

Outre les personnes individuelles, vous pouvez accorder un accès au niveau du site à un **groupe d’utilisateurs** à partir du [Adobe Admin Console](https://adminconsole.adobe.com/) de votre entreprise. Tous les membres du groupe bénéficient des fonctionnalités que vous accordez au groupe sur ce site, ce qui vous permet de gérer l’accès de toute une équipe avec une seule subvention.

- Les groupes d’utilisateurs sont créés et conservés dans Admin Console, sous **Utilisateurs** > **Groupes d’utilisateurs**. Sites Optimizer répertorie les groupes qui existent déjà dans votre organisation. Vous ne pouvez pas créer de groupe à partir de l’onglet **Autorisations**.
- Lorsque des personnes rejoignent ou quittent le groupe dans Admin Console, leur accès au site change avec celui-ci. Vous n’avez pas besoin de mettre à jour quoi que ce soit dans Sites Optimizer.
- Un groupe se voit accorder des fonctionnalités et des types d’opportunité exactement comme une personne et apparaît dans le tableau **Membres** avec un libellé **Groupe**. Vous pouvez la modifier ou la supprimer de la même manière.
- L’accès de groupe s’ajoute à tout ce qu’une personne possède. Une personne qui appartient à un groupe et qui a également sa propre subvention obtient la combinaison des deux.

>[!NOTE]
>
>Si le nom d&#39;un groupe ne peut pas être chargé, sa ligne dans le tableau **Membres** affiche un ID de groupe raccourci à la place. Passez la souris sur l’ID ou concentrez-vous dessus pour l’afficher en entier. La subvention s&#39;applique toujours.

## Ajouter un membre

Un membre est une personne ou un groupe d’utilisateurs.

1. Ouvrez l’onglet **Autorisations** (l’icône de cadenas dans le volet de navigation de gauche) et sélectionnez le site.
1. Cliquez sur **Ajouter des membres**.
1. Dans **Personnes et groupes**, recherchez des personnes par nom ou adresse e-mail, ou des groupes d&#39;utilisateurs par nom. Select une ou plusieurs personnes ou groupes : les groupes sont marqués d&#39;un libellé **Groupe**.
1. Sélectionnez le ou les **types d’opportunité** auxquels l’accès s’applique (ou **tous**), puis sélectionnez les fonctionnalités à accorder.
1. Cliquez sur **Ajouter**.

## Modifier ou supprimer un membre

Dans le tableau **Membres** :

- Cliquez sur **Modifier les fonctionnalités** sur la ligne d&#39;un membre pour modifier ce qu&#39;il peut faire. Lorsque vous modifiez une subvention existante, son type d’opportunité reste fixe : vous modifiez uniquement les fonctionnalités et au moins une fonctionnalité doit rester sélectionnée.
- Cliquez sur **Supprimer** pour révoquer l&#39;accès de ce membre au site.

Une personne qui ne fait plus partie de votre organisation, par exemple une personne qui a quitté, apparaît dans le tableau **Membres** avec un libellé **Utilisateur inactif** et son identifiant à la place d’un nom. Vous ne pouvez pas modifier leur accès, mais vous pouvez supprimer le membre pour nettoyer l’entrée.

>[!NOTE]
>
>La modification des fonctionnalités et la suppression d’un membre sont des actions différentes. Pour supprimer tous les accès, utilisez **Supprimer** — vous ne pouvez pas le faire en décochant les fonctionnalités, car une subvention doit conserver au moins une fonctionnalité (et la vue reste toujours).

## Qui peut gérer les autorisations ?

L’onglet **Autorisations** d’un site est disponible pour :

- Membres disposant de la fonctionnalité **Gérer les utilisateurs** sur ce site, et
- Administrateurs de l’organisation (un responsable ASO).

Les membres sans **Gérer les utilisateurs** voient un message indiquant qu&#39;ils ne sont pas autorisés à gérer l&#39;accès à ce site.

## Activer la gestion des utilisateurs et des accès

La gestion des utilisateurs et des accès est contrôlée par un paramètre pour votre organisation. Vous pouvez attribuer un accès avant qu&#39;il ne soit activé, mais il n&#39;est appliqué qu&#39;une fois le paramètre activé **1.**

S’il n’est pas encore activé, l’onglet **Autorisations** affiche une bannière vous demandant de contacter votre équipe de compte. Contactez votre équipe de compte Sites Optimizer pour l’activer.

>[!NOTE]
>
>Tant que la gestion des utilisateurs et des accès n’est pas activée, les autorisations que vous attribuez sont enregistrées, mais pas appliquées.

## Configurer l’accès avant application

Il n’est pas nécessaire d’attendre que l’application commence à attribuer l’accès. Même lorsque la gestion des utilisateurs et des accès est toujours **désactivée**, les utilisateurs dotés du rôle **Gestionnaire ASO** peuvent ouvrir l’onglet **Autorisations** et attribuer des sites et des fonctionnalités à d’autres utilisateurs.

Vous pouvez ainsi préparer à l’avance le bon accès pour tous. Lorsque l’application est ultérieurement activée, vos utilisateurs disposent déjà de l’accès dont ils ont besoin, de sorte que personne ne soit verrouillé de manière inattendue.

>[!IMPORTANT]
>
>Lorsque l’application est désactivée, l’onglet **Autorisations** n’est disponible que pour les utilisateurs du **gestionnaire ASO**. Configurez d’abord l’accès pour tous vos utilisateurs, puis activez l’application.

## Questions fréquentes

**Les membres au niveau du site ont-ils besoin d&#39;un rôle Admin Console ?**

Non. L’accès au niveau du site est entièrement accordé dans Sites Optimizer, dans l’onglet **Autorisations**. Seuls les rôles à l’échelle de l’organisation sont affectés dans Admin Console.

**Que se passe-t-il si une personne dispose d&#39;un accès au niveau de l&#39;organisation et du site ?**

Les deux s’appliquent. Leur accès effectif est la combinaison des deux. Les autorisations n’entrent jamais en conflit, car aucune autorisation ne peut refuser l’accès.

**Pourquoi un membre ne peut-il pas créer un responsable à l&#39;échelle de l&#39;organisation avec la fonction Gérer les utilisateurs ?**

La création d’un rôle à l’échelle de l’organisation est une action Admin Console. Un membre disposant de **Gérer les utilisateurs** peut attribuer l’accès à son propre site, mais seul un administrateur d’organisation peut accorder des rôles à l’échelle de l’organisation.

**Comment puis-je révoquer l&#39;accès d&#39;une personne à un site ?**

Supprimez leur octroi dans l’onglet **Autorisations**. Cela diffère des fonctionnalités d’édition, qui doivent toujours conserver au moins une fonctionnalité.

**Puis-je accorder l&#39;accès à toute une équipe à la fois ?**

Oui. Ajoutez un groupe d’utilisateurs Admin Console en tant que membre sur l’onglet **Autorisations**. Toutes les personnes du groupe bénéficient des fonctionnalités du groupe sur ce site et l’accès suit l’appartenance du groupe à Admin Console. Voir [Accorder l’accès à des groupes d’utilisateurs](#grant-access-to-user-groups).

**Puis-je limiter une personne à des types d&#39;opportunités spécifiques ?**

Oui — accorder l’affichage, la modification ou le déploiement limité à des types d’opportunités spécifiques au lieu de **Tous**. Comme l&#39;accès est additif, il ne prend effet que si la personne ne dispose pas également d&#39;un accès à l&#39;échelle de l&#39;organisation ou d&#39;une autorisation de type **Tous**.
