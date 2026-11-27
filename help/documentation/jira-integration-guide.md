---
title: Intégration de Sites Optimizer à Jira
description: Découvrez comment préparer Jira Cloud, le connecter à AEM Sites Optimizer et créer des tickets Jira à partir de problèmes d’opportunité, avec et sans pièces jointes de correctif de code.
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 02af6a1c4620fb1db77dbbb233ec9f7a1c8d5d9d
workflow-type: tm+mt
source-wordcount: '2746'
ht-degree: 3%
---

# Intégration de Sites Optimizer à Jira

Transformez les problèmes d’opportunité en tickets Jira sans quitter AEM Sites Optimizer. Chaque ticket comporte les pages affectées, les détails du problème et la correction suggérée, afin que votre équipe puisse planifier et suivre le travail dans Jira. Lorsqu’un correctif de code est suggéré pour les problèmes sélectionnés, Sites Optimizer le joint au ticket.

<!-- VIDEO TODO: end-to-end overview (connect, configure, create). Upload through Experience League, then replace this comment with the video shortcode using the hosted video ID. -->

>[!NOTE]
>
>L’intégration fonctionne uniquement avec **Jira Cloud** sites. Le centre de données et le serveur Jira ne sont pas pris en charge.

<!-- CONFIRM: availability wording. Trial users get the integration by default. Confirm what to tell paid customers (enablement through the account team / CSE?). The Create Jira ticket dialog shows a Beta badge, so confirm whether to say Beta or Early Access. -->

>[!AVAILABILITY]
>
>Contactez votre équipe de compte ou l’ingénieur du succès client si vous ne voyez pas **Se connecter à Jira Cloud** dans **Paramètres** ou **Créer un ticket** sur les opportunités prises en charge.

## Fonctionnement {#how-it-works}

La configuration de l&#39;intégration se fait en trois étapes :

| Évaluation | Qui le fait ? | Où : |
|---|---|---|
| [Préparer vos comptes](#prerequisites) | Administrateur de site Jira et administrateur d’organisation Adobe | Administration Atlassian et Adobe Admin Console |
| [Connecter Jira et définir les valeurs par défaut](#configure-jira) | Utilisateur Sites Optimizer qui autorise la connexion | **Paramètres** dans Sites Optimizer |
| [Créer des tickets](#create-tickets) | Quiconque travaille sur des opportunités | Pages d’opportunité |

Vous effectuez les deux premières étapes une seule fois pour votre organisation. Ensuite, toute personne disposant d’un accès peut créer des tickets à partir des opportunités prises en charge.

## Préparation de vos comptes {#prerequisites}

Sites Optimizer crée des tickets Jira pour le compte qui autorise la connexion. Préparez ce compte dans Jira et Adobe avant de vous connecter. Ces étapes s’appliquent à chaque site Jira Cloud.

>[!TIP]
>
>Utilisez un compte de service dédié pour la connexion, par exemple `aso-jira@yourcompany.com`, au lieu d’un compte personnel. Un compte personnel fonctionne, mais il n’est pas recommandé : les tickets sont créés pour le compte de cette personne et la connexion dépend de son accès.

### Invitez le compte sur votre site Jira {#invite-to-jira}

1. Accédez à [admin.atlassian.com](https://admin.atlassian.com), sélectionnez votre organisation, puis **Inviter des utilisateurs**.

   ![Page d&#39;aperçu de l&#39;administration Atlassian avec l&#39;action rapide Inviter des utilisateurs](./assets/jira-integration/atlassian-invite-users.png){align="center"}

1. Saisissez l’adresse e-mail du compte.
1. Dans la liste **Applications**, recherchez **Jira** et définissez **Rôle** sur **Utilisateur**. N&#39;utilisez pas **Invité**, qui donne accès à un seul espace attribué.

   ![Boîte de dialogue Inviter des utilisateurs avec le rôle Jira défini sur Utilisateur](./assets/jira-integration/atlassian-invite-role-user.png){align="center"}

1. Définissez **Appartenance à un groupe** sur `jira-users-<site>`, le groupe Jira par défaut. Cela accorde l’accès au produit et le rôle de projet **Membre** intégré.

   ![Liste d’appartenance à un groupe avec le groupe jira-users par défaut mis en surbrillance](./assets/jira-integration/atlassian-invite-group-membership.png){align="center"}

1. Vérifiez que le rôle est **Utilisateur** et le groupe `jira-users-<site>`, puis sélectionnez **Envoyer une invitation**.

Le compte invité accepte l’invitation et se connecte avec un compte Atlassian ou en crée un.

>[!IMPORTANT]
>
>Le compte doit être autorisé à créer des problèmes dans chaque projet Jira dans lequel vous souhaitez que Sites Optimizer crée des tickets. Si vos projets utilisent des schémas d’autorisation personnalisés, demandez à votre administrateur Jira d’accorder au compte l’autorisation **Créer des problèmes**.

### Accorder l’accès au compte à Sites Optimizer {#grant-aso-access}

Le compte qui autorise la connexion Jira doit pouvoir se connecter à Sites Optimizer pour votre organisation. La manière dont vous accordez cet accès dépend de votre plan Sites Optimizer.

>[!BEGINTABS]

>[!TAB Clients payants]

Ajoutez le compte à un profil de produit AEM Sites Optimizer dans Adobe Admin Console :

1. Accédez à [adminconsole.adobe.com](https://adminconsole.adobe.com) et sélectionnez **Produits** > **Adobe Experience Manager Sites Optimizer**.
1. Sélectionnez le profil de produit dont le compte a besoin. L’intégration Jira est disponible dans tous les profils de produits Sites Optimizer.

   ![Adobe Admin Console présentant les profils de produit Sites Optimizer](./assets/jira-integration/admin-console-product-profiles.png){align="center"}

1. Sélectionnez l’onglet **Utilisateurs**, sélectionnez **Ajouter un utilisateur**, saisissez l’adresse électronique du compte, puis sélectionnez **Enregistrer**.

Pour en savoir plus sur les profils de produit et les rôles, consultez [Gestion des autorisations utilisateur](/help/documentation/manage-permissions.md).

>[!TAB Clients à l&#39;essai]

L’évaluation de Sites Optimizer n’inclut pas les profils de produit Sites Optimizer dans Admin Console. Au lieu de cela, le compte doit accéder à Adobe Experience Manager dans votre organisation Adobe :

1. Assurez-vous que le compte est un utilisateur de votre organisation Adobe.
1. Assurez-vous qu’un profil de produit est attribué au compte pour au moins l’un de ces produits :

   * **Adobe Experience Manager as a Cloud Service**
   * **Adobe Experience Manager Managed Services**
   * **Adobe Experience Manager Edge Delivery Services**

   Si le compte ne dispose pas de l’un de ces profils de produit, demandez à l’administrateur système de votre organisation Adobe d’en affecter un dans le [Adobe Admin Console](https://adminconsole.adobe.com).

1. Connectez-vous à Sites Optimizer avec le compte et sélectionnez votre organisation. Voir [Essai Sites Optimizer](/help/documentation/trial.md).

>[!ENDTABS]

>[!IMPORTANT]
>
>Ajoutez le compte à votre organisation Adobe **avant** qu’elle n’autorise la connexion Jira. Dans le cas contraire, la connexion échoue avec le message « Vous n’êtes pas membre de cette organisation ».

## Connecter Jira et définir les paramètres de ticket par défaut {#configure-jira}

<!-- VIDEO TODO: connect and configure Jira (about 60 seconds). -->

### Se connecter à Jira {#connect-to-jira}

<!-- CONFIRM: only an administrator can connect Jira and set ticket creation defaults? Carried over from PR #162; not confirmed. -->

1. Connectez-vous à Sites Optimizer à l’aide du compte que vous avez préparé.
1. Sélectionnez **Paramètres** et accédez à la section **Se connecter à Jira Cloud**. Une nouvelle connexion affiche le statut **Non connectée**.

   Page de paramètres ![affichant la section Connexion à Jira Cloud avec le statut Non connecté](./assets/jira-integration/settings-jira-not-connected.png){align="center"}

1. Sélectionnez **Se connecter à Jira Cloud**.
1. Sur la page Atlassian, autorisez la connexion et sélectionnez votre site Jira lorsque vous y êtes invité.

   <!-- SCREENSHOT TODO: ![Atlassian authorization page listing the Jira site to connect](./assets/jira-integration/atlassian-authorize-site.png){align="center"} -->

Lorsque vous revenez à Sites Optimizer, le statut passe à **Connecté** et la section affiche **Site connecté** avec l’URL de votre site Jira.

>[!NOTE]
>
>La connexion s’applique à l’ensemble de l’organisation. Elle est partagée par tous les sites et utilisateurs, et toute modification apportée aux **paramètres** s&#39;applique à tous. Vous pouvez connecter un site Jira à la fois. Pour utiliser un autre site Jira, déconnectez d’abord le site actuel.

### Définir les paramètres par défaut de création de ticket {#ticket-defaults}

Une fois la connexion établie, définissez les valeurs par défaut que Sites Optimizer applique à chaque ticket.

![Section Connexion à Jira Cloud présentant le statut Connecté, le site Jira connecté et le formulaire par défaut de création de tickets](./assets/jira-integration/settings-ticket-defaults.png){align="center"}

| Champ | Requis | Description |
|---|---|---|
| **Projet** | Oui | Le projet Jira où les tickets sont créés. |
| **Type d&#39;événement** | Oui | Type de problème Jira pour les nouveaux tickets, par exemple **Tâche**. Disponible après avoir sélectionné un projet. |
| **Étiquettes** | Non | Libellés ajoutés à chaque ticket, tels que `aso` ou `sites-optimizer`. |
| **Priorité** | Non | La priorité de ticket par défaut, telle que **Élevée**, **Medium** ou **Faible**. |
| **Problème parent (épique)** | Non | Clé d&#39;une épique à laquelle lier les tickets, par exemple `ASO-42`. |

Sélectionnez **Enregistrer les valeurs par défaut**. Un message « Valeurs par défaut du ticket enregistrées » confirme la modification.

>[!IMPORTANT]
>
>Impossible de créer des tickets tant que vous n&#39;avez pas défini les deux types de **Projet** et **Événement**. **Priorité** et **Problème parent (épique)** doivent correspondre exactement à vos valeurs Jira, majuscules comprises.

Les modifications apportées aux valeurs par défaut s&#39;appliquent uniquement aux nouveaux tickets. Les tickets que vous avez déjà créés ne sont pas modifiés. Lorsque vous créez un ticket, vous pouvez modifier l’une de ces valeurs pour ce ticket sans affecter les valeurs par défaut enregistrées.

### Vérifier la connexion {#verify-connection}

Vérifiez que la configuration fonctionne :

* La liste **Projet** dans **Paramètres par défaut de création de ticket** affiche votre projet Jira.
* La création d’un ticket à partir d’une opportunité renvoie une clé de ticket Jira et un lien.
* Si un correctif de code est suggéré pour les problèmes, le ticket l’inclut en tant que pièce jointe.

### Gérer la connexion {#manage-connection}

Utilisez les boutons de la section **Connexion à Jira Cloud** pour gérer la connexion :

* **Accéder à Jira** : ouvre votre site Jira connecté.
* **Reconnexion à Jira** : s’affiche lorsque le statut est **Nouvelle autorisation requise**. Sélectionnez-la et autorisez à nouveau la connexion avec le même site Jira.
* **Déconnecter** : supprime l’intégration après avoir confirmé **Déconnecter Jira?**. Vous ne pouvez plus créer de tickets à partir des opportunités tant que vous ne vous êtes pas reconnecté.
* **Effacer les valeurs par défaut** : supprime toutes les valeurs par défaut enregistrées. La création du ticket reste indisponible jusqu&#39;à ce que vous définissiez à nouveau **Projet** et **Type d&#39;événement**.

### Résolution des erreurs de connexion {#connection-errors}

| Message | Que faire |
|---|---|
| Vous n’êtes pas membre de cette organisation. Demandez à votre administrateur de vous ajouter avant de connecter Jira. | Ajoutez le compte à votre organisation Adobe et à votre profil de produit. Voir [Accorder l’accès au compte à Sites Optimizer](#grant-aso-access). |
| Vous avez sélectionné un autre site Jira. Déconnectez d’abord la connexion actuelle, puis connectez le nouveau site. | Sélectionnez **Déconnecter**, puis connectez le site Jira de votre choix. |
| Une connexion à ce site Jira existe déjà pour votre organisation. | Le site est déjà connecté. Ouvrez **Paramètres** pour vérifier la connexion. |
| L&#39;autorisation de Jira a été refusée. Veuillez réessayer et accorder l’accès lorsque vous y êtes invité. | Sélectionnez à nouveau **Se connecter à Jira Cloud** et autoriser l’accès sur la page Atlassian. |
| La session d’autorisation a expiré. Veuillez essayer de vous reconnecter. | Sélectionnez **Se connecter à nouveau à Jira Cloud** et terminez l’autorisation Atlassian dans les 10 minutes. |

## Créer des tickets Jira à partir d’opportunités {#create-tickets}

Vous pouvez créer des tickets à partir des sept opportunités suivantes :

* [Texte secondaire manquant](/help/documentation/opportunities/missing-alt-text.md)
* [Backlinks rompus](/help/documentation/opportunities/broken-backlinks.md)
* [Liens internes rompus](/help/documentation/opportunities/broken-internal-links.md)
* [Valeurs web principales](/help/documentation/opportunities/core-web-vitals.md)
* [Problèmes d’accessibilité](/help/documentation/opportunities/accessibility-issues.md) (correction des libellés ARIA)
* Contraste des couleurs
* [Problèmes d’accessibilité des formulaires](/help/documentation/opportunities/forms-accessibility-issues.md)

<!-- CONFIRM: the docs repo has no page for the Color contrast opportunity (accessibility-issues.md does not mention it). Link it once a page exists. -->

Les exemples de cet article utilisent du texte de remplacement manquant, des liens retour rompus et des éléments vitaux du Web principal. Les étapes sont les mêmes pour les autres opportunités.

<!-- VIDEO TODO: create a ticket from an opportunity (about 60-90 seconds). -->

### Créer un ticket {#create-a-ticket}

Les étapes sont les mêmes pour chaque opportunité prise en charge.

1. Ouvrez l’opportunité et sélectionnez un ou plusieurs événements.
1. Sélectionnez **Créer un ticket**.

   Si Jira n’est pas connecté, la page affiche **Configurer Jira** à la place. Sélectionnez-le pour ouvrir la section Jira dans **Paramètres**, puis terminez [Connecter Jira et définir les valeurs par défaut du ticket](#configure-jira).

1. Dans la boîte de dialogue **Créer un ticket Jira**, passez en revue les détails du ticket. La boîte de dialogue est préremplie à partir de vos valeurs par défaut et des problèmes sélectionnés.
1. Sélectionnez **Créer**.

La boîte de dialogue contient les champs suivants :

| Champ | Description |
|---|---|
| **Nom du ticket** | Résumé du ticket. Requis. |
| **Balises** | Libellés ajoutés au ticket Jira. |
| **Projet** | Le projet Jira. Requis. |
| **Priorité** | La priorité du ticket. |
| **Type d&#39;événement** | Type de problème Jira. Requis. Sélectionnez d’abord un projet. |
| **Épique (parent)** | Clé d’une épopée parente, telle que `ASO-42`. |
| **Nom de l&#39;événement** et **Description de l&#39;événement** | Une paire pour chaque événement sélectionné. Modifiez-les pour ajuster ce que le ticket dit sur chaque problème. |

Sites Optimizer crée le ticket et affiche « ticket Jira créé ». La clé Jira du ticket s’affiche sous la forme d’un lien dans la colonne **Lien du ticket** de la liste des problèmes. Sélectionnez le lien pour ouvrir le ticket dans Jira. Les événements sans ticket affichent un tiret (-).

![Liste des problèmes de texte de remplacement manquante avec la colonne Lien du ticket indiquant la clé du ticket Jira créé pour un problème](./assets/jira-integration/ticket-link-column.png){align="center"}

>[!NOTE]
>
>Lorsque vous sélectionnez plusieurs événements, Sites Optimizer crée **un ticket groupé** qui répertorie chaque événement sélectionné. Cela ne crée pas de ticket distinct pour chaque problème. Chaque événement ne peut appartenir qu&#39;à un seul ticket. **La création d’un ticket** est désactivée lorsqu’aucun problème n’est sélectionné ou lorsqu’un problème sélectionné comporte déjà un ticket. Effacez les problèmes qui affichent déjà un lien de ticket, puis sélectionnez **Créer un ticket**.

<!-- CONFIRM: the Accessibility dialog uses a single Title and Description editor (with Preview) instead of per-issue Issue Name/Issue Description cards. Decide whether to call this out. Also confirm the accessibility code-fix attachment wording: it is attached only when the code-patch auto-fix is enabled. -->

Dans les champs **Description de l&#39;événement** et **Description**, vous pouvez utiliser Markdown, par exemple `**bold**`, `*italic*`, `- bullets`, et les listes numérotées. Basculez vers **Aperçu** pour vérifier la mise en forme.

Les exemples suivants utilisent des opportunités que chaque client Sites Optimizer peut utiliser, de sorte que vous puissiez voir la même expérience sur n’importe quel plan. Le premier exemple crée un ticket pour un problème, le second pour plusieurs problèmes à la fois et le troisième montre un ticket avec une pièce jointe de correctif de code.

### Exemple : créer un ticket pour un événement {#example-single-issue}

Utilisez un ticket à émission unique lorsqu’un correctif a besoin de son propre propriétaire ou de sa propre date d’échéance. Cet exemple utilise le texte de remplacement **manquant**.

1. Ouvrez **Texte secondaire manquant** et sélectionnez une image.

   ![Opportunité de texte de remplacement manquante avec une image sélectionnée et l’action Créer un ticket disponible](./assets/jira-integration/alt-text-select-issue.png){align="center"}

1. Sélectionnez **Créer un ticket**.
1. Dans la boîte de dialogue **Créer un ticket Jira**, conservez le **nom du ticket** prérempli, tel que `[ASO] Missing alt text – found on https://www.adobe.com/fr/products/photoshop/generative-fill.html`, ou modifiez-le.
1. Vérifiez les sections **Nom de l&#39;événement** et **Description de l&#39;événement**. La description répertorie l’**URL de la page**, l’**URL de l’image** et le **texte de remplacement suggéré**.

   ![Boîte de dialogue Créer un ticket Jira pour le texte secondaire manquant indiquant le nom du ticket, le projet, le type de problème et un bloc de problème](./assets/jira-integration/alt-text-dialog.png){align="center"}

1. Sélectionnez **Créer**.

Le ticket Jira répertorie la page affectée, suivi du problème :

```markdown
**Affected pages:**
- https://www.adobe.com/fr/products/photoshop/generative-fill.html

---

**[ASO] Missing alt text – found on https://www.adobe.com/fr/products/photoshop/generative-fill.html**

**Page URL:** https://www.adobe.com/fr/products/photoshop/generative-fill.html

**Image URL:** https://www.adobe.com/fr/cc-shared/fragments/products/photoshop/generative-fill/personalization/media_1986ceaab1420f3df0c4ff92b962e01bd402c0d53.jpg?width=750&format=jpg&optimize=medium

**Suggested alt text:** Photoshop Generate Similar displays three variations of a red-and-green tomato on a plate.
```

![Ticket Jira créé à partir d’un problème de texte de remplacement manquant affichant la page affectée, l’URL de l’image et le texte de remplacement suggéré](./assets/jira-integration/alt-text-jira-ticket.png){align="center"}

### Exemple : créer un ticket pour plusieurs événements {#example-multiple-issues}

Utilisez un ticket groupé lorsqu&#39;une équipe corrige plusieurs problèmes ensemble. Cet exemple utilise **Backlinks rompus**.

1. Ouvrez **Liens retour rompus** et sélectionnez plusieurs liens retour.
1. Sélectionnez **Créer un ticket**.
1. Dans la boîte de dialogue **Créer un ticket Jira**, passez en revue le **Nom du ticket**. Lorsque plusieurs événements sont sélectionnés, le nombre de pages affectées, telles que `[ASO] Broken backlink found – 2 pages`, s’affiche. La boîte de dialogue affiche une paire **Nom de l’événement** et **Description de l’événement** pour chaque lien retour sélectionné.

   ![Boîte de dialogue Créer un ticket Jira pour les liens retour rompus affichant un nom de ticket et un bloc d’événement pour chaque lien retour sélectionné](./assets/jira-integration/broken-backlinks-dialog.png){align="center"}

1. Pour chaque lien retour, passez en revue l’**URL cible endommagée** et la **redirection suggérée**. Lorsqu’elle est disponible, la description inclut également la **justification de l’IA**. Si vous avez modifié la redirection suggérée dans l’opportunité, le ticket utilise votre URL modifiée.
1. Sélectionnez **Créer**.

Sites Optimizer crée un ticket. Il répertorie les pages de référence, suivies d’une section pour chaque lien retour. Des lignes horizontales séparent les sections :

```markdown
**Referring pages:**

- https://archive.nytimes.com/www.nytimes.com/library/cyber/qa/101797qa.html
- https://www.theguardian.com/education/gcses2003/0,13395,976930,00.html

---

**[ASO] Broken backlink found – https://www.adobe.com/support/flash/how/subjects/jpdemo/**

**Broken target URL:** https://www.adobe.com/support/flash/how/subjects/jpdemo/

**Suggested redirect:** https://www.adobe.com/fr/support/flash/

---

**[ASO] Broken backlink found – https://www.adobe.com/shockwave/download/download.cgi?P1_Prod_Version=ShockwaveFlash&P5_Language=English**

**Broken target URL:** https://www.adobe.com/shockwave/download/download.cgi?P1_Prod_Version=ShockwaveFlash&P5_Language=English

**Suggested redirect:** https://www.adobe.com/fr/shockwave/download/
```

![Ticket Jira créé à partir de deux liens retour rompus affichant les pages de référence et une section pour chaque lien retour](./assets/jira-integration/broken-backlinks-jira-ticket.png){align="center"}

Les deux backlinks affichent désormais la même clé Jira dans la colonne **Lien du ticket**, car ils appartiennent à un ticket groupé.

![Liste des problèmes de backlinks rompus avec la même clé de ticket Jira affichée dans la colonne Lien de ticket pour les deux backlinks du ticket](./assets/jira-integration/broken-backlinks-ticket-links.png){align="center"}

### Exemple : un ticket avec une pièce jointe de correctif de code {#example-core-web-vitals}

Lorsque Sites Optimizer suggère un correctif de code pour les problèmes sélectionnés, le correctif est joint au ticket Jira. Si plusieurs correctifs s’appliquent, ils sont combinés en un seul fichier afin que l’équipe de développement puisse réviser et appliquer les modifications. Les éléments vitaux du web principal en sont un exemple courant.

1. Ouvrez **Éléments essentiels du Web** et sélectionnez les pages à corriger.
1. Sélectionnez **Créer un ticket**.
1. Dans la boîte de dialogue, passez en revue le **Nom du ticket**, tel que `[ASO] Core Web Vitals issue – 2 affected pages`, ainsi que les détails de chaque page :

   * **Page**
   * **Problèmes de bureau** : mesures défaillantes sur le bureau, avec leurs valeurs.
   * **Problèmes mobiles** : mesures défaillantes sur mobile, avec leurs valeurs.
   * **Recommandations** : correctifs suggérés pour la page.

   ![Boîte de dialogue Créer un ticket Jira pour les éléments vitaux du web principal affichant les champs de ticket et, pour une page affectée, les problèmes de bureau, les problèmes mobiles et les recommandations](./assets/jira-integration/cwv-dialog.png){align="center"}

1. Sélectionnez **Créer**.

Si un correctif de code est suggéré pour les pages sélectionnées, il est joint au ticket en tant que fichier `.diff` unique. Un billet comporte au maximum une pièce jointe, jusqu&#39;à 3 Mo. Si aucun correctif n’est suggéré, Sites Optimizer crée toujours le ticket avec les détails et les recommandations, mais sans pièce jointe.

>[!NOTE]
>
>Si le correctif de code combiné pour votre sélection dépasse 3 Mo, le ticket ne peut pas être créé. Sélectionnez moins de pages et créez à nouveau le ticket.

![Ticket Jira créé à partir des principaux éléments vitaux du web avec le fichier de correctif de code combiné dans la section Pièces jointes](./assets/jira-integration/cwv-jira-ticket-attachment.png){align="center"}

Téléchargez le fichier `.diff` à partir du ticket Jira et appliquez-le à votre référentiel de code, par exemple avec `git apply`. Le fichier contient le correctif pour chaque page sélectionnée :

![Fichier de correctif de code combiné affichant une modification pour chacune des deux pages sélectionnées](./assets/jira-integration/cwv-diff-file.png){align="center"}

Passez en revue les modifications avant de les fusionner. Pour plus d’informations, voir [Préparation des correctifs de code](/help/documentation/opportunities/preparing-code-patches.md).

## Ce que contient chaque ticket {#ticket-contents}

| Opportunité | Détails du ticket |
|---|---|
| Texte secondaire manquant | Pages affectées et, pour chaque image, URL de la page, URL de l’image et texte de remplacement suggéré. |
| Backlinks rompus | Pages de référence et, pour chaque lien retour, URL cible rompue et redirection suggérée. Le cas échéant, justification de l’IA. |
| Liens internes rompus | Pages de référence et, pour chaque lien, l’URL cible rompue et la redirection suggérée. Le cas échéant, justification de l’IA. |
| Valeurs web principales | Pages affectées et, pour chaque page, problèmes liés au poste de travail, problèmes mobiles et recommandations. Un correctif de code suggéré est joint au ticket. |
| Problèmes d’accessibilité (correction des libellés ARIA), contraste des couleurs et problèmes d’accessibilité de Forms | URL concernées, descriptions des problèmes, emplacement de l’HTML défectueuse et correctifs suggérés. Lorsqu’un correctif de code est disponible, il est joint au ticket. |

## Résolution des problèmes de création de ticket {#ticket-errors}

Si Sites Optimizer indique « Échec de la création du ticket Jira », vérifiez les points suivants :

* **Type de projet et de problème** : le projet et le type de problème sélectionnés existent toujours dans Jira et le compte connecté peut créer des problèmes dans ce projet.
* **Champs obligatoires** : le projet Jira ne nécessite pas de champs supplémentaires que Sites Optimizer ne renseigne pas, tels qu’un champ obligatoire personnalisé. Choisissez un type de projet ou d’événement sans champs obligatoires supplémentaires, ou demandez à votre administrateur Jira de rendre ces champs facultatifs.
* **Priorité et parent** : **Priorité** et **Épique (parent)** correspondent exactement aux valeurs qui existent dans votre site Jira, y compris la casse.
* **Taille de la pièce jointe** : pour les tickets dotés d’un correctif de code, le correctif combiné est de 3 Mo ou moins. Sélectionnez moins d’événements et réessayez.
* **État de la connexion** : dans **Paramètres**, l’état **Se connecter à Jira Cloud** est **Connecté**. S’il indique **Nouvelle autorisation requise**, sélectionnez **Reconnecter à Jira**.

## Questions fréquentes {#faq}

+++Puis-je créer un ticket pour chaque événement au lieu d’un ticket groupé ?

Non. La sélection de plusieurs événements crée toujours un ticket groupé.

+++

+++Puis-je modifier le type de projet ou d’événement pour un ticket ?

Oui. Modifiez le **Projet** ou le **Type d’événement** dans la boîte de dialogue **Créer un ticket Jira**. La modification s’applique uniquement à ce ticket. Pour modifier les valeurs par défaut de tous les nouveaux tickets, mettez à jour les **valeurs par défaut de création de ticket** dans les **Paramètres**.

+++

+++Sites Optimizer affiche-t-il le statut d’un ticket Jira ?

Sites Optimizer affiche un lien vers le ticket Jira dans la colonne **Lien du ticket** de la liste des problèmes. Gérez le ticket lui-même, y compris son statut, la personne désignée et les commentaires, dans Jira.

+++

+++Puis-je utiliser Jira Data Center ou Jira Server ?

Non. L’intégration prend uniquement en charge Jira Cloud.

+++

## Voir aussi {#also-see}

* [Paramètres de Sites Optimizer](/help/documentation/settings.md)
* [Présentation des opportunités](/help/documentation/opportunities/overview.md)
* [Préparation des correctifs de code](/help/documentation/opportunities/preparing-code-patches.md)
