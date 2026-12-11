---
title: Notes de mise à jour
description: Découvrez les dernières fonctionnalités, améliorations et correctifs de bugs dans Adobe Experience Manager Sites Optimizer.
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 82dab18ce2ef5c3886ef134ad93f639a9c99c9ae
workflow-type: tm+mt
source-wordcount: '6715'
ht-degree: 1%
---

# Notes de mise à jour

Cette page présente les dernières mises à jour, les nouvelles fonctionnalités et les améliorations de Adobe Experience Manager Sites Optimizer.

Les fonctionnalités marquées **(Accès anticipé)** sont disponibles sur demande. Contactez votre équipe de compte ou l’ingénieur du succès client pour les activer pour votre organisation.

## 7-9 Décembre 2026 {#december-7-9-2026}

### Améliorations

- **Classification des problèmes d&#39;accessibilité** — Identifiez les bonnes pratiques et les problèmes nécessitant une révision manuelle lorsque ces résultats sont disponibles, avec des libellés cohérents dans les détails des problèmes, les rapports et les exportations.
- **Détails de validation des libellés ARIA** — Avant le déploiement, vérifiez quand les libellés proposés ont été vérifiés sur votre site sans le modifier, plutôt que sur une copie.
- **Couverture du trafic de l&#39;agent personnel (accès anticipé)** — Vérifiez le trafic de l&#39;agent Claude lorsqu&#39;il est disponible et vérifiez quand le comptage a commencé, sans considérer les jours non mesurés précédents comme du trafic nul.
- **Comptabilisation du trafic du protocole de l&#39;agent personnel (accès anticipé)** — Les totaux de trafic, les taux de succès et les détails du graphique incluent désormais les vérifications de fichier de protocole des agents lorsque ces demandes sont comptabilisées, avec des explications lorsque seuls certains contrôles d&#39;agents contribuent.

### Correctifs

- Actions de **vue** restaurées pour la politique de sécurité du contenu, les autorisations de site web, les vulnérabilités de site web et les problèmes de script entre sites.
- Les résultats des autorisations dans le rapport d’informations présentent désormais les utilisateurs affectés, les chemins d’accès et les autorisations recommandées, tandis que les résultats de la politique de sécurité du contenu et de Core Web Vitals présentent des recommandations plus claires.
- Les projets contenant uniquement des sites auxquels vous ne pouvez plus accéder sont maintenant masqués avant l’ouverture du sélecteur de projets ou la sélection d’une valeur par défaut.
- Une erreur temporaire de connexion ou de serveur ne supprime plus un élément de navigation Optimisation de l’agent personnel disponible pour le reste de la session.
- La préparation de l’agent personnel conserve les vérifications lorsqu’un site ne peut pas être atteint et distingue les problèmes de connexion ou de certificat des dépassements de délai et des requêtes bloquées.
- La préparation de l’agent personnel n’affiche plus de dates de prochain test non confirmées ou promet un planning de test hebdomadaire.
- Personal Agent Optimization garde le trafic masqué lorsqu’aucune activité prise en charge n’est disponible et affiche ses onglets sans modifier la sélection après le chargement. Les vues de tâches, les filtres et les détails de déploiement n’entraînent plus de sauts de page ou d’espaces vides importants.
- Les en-têtes des vérifications du site de l’agent personnel et le nombre de vérifications bloquées restent désormais lisibles à faible largeur.
- Le trafic des agents personnels conserve désormais toute la période de journal disponible lorsqu’une source échantillonnée n’ajoute aucun agent mesuré, au lieu de raccourcir inutilement la fenêtre de création de rapports.

## 30 Novembre Au 6 Décembre 2026 {#november-30-december-6-2026}

### Nouvelles fonctionnalités

- **Aperçu du rapport Sites Optimizer Insights (accès anticipé)** — Les utilisateurs peuvent ouvrir un rapport depuis l’Accueil pour examiner d’autres opportunités d’optimisation, classées par valeur annuelle prévue, avec des indicateurs de priorité clairs et des résumés de valeurs compacts.
- **Actualisation du contenu** — Comparez le contenu d’origine avec les mises à jour suggérées, modifiez le texte de remplacement et déployez les mises à jour éligibles après une vérification de l’accès en modification. Passez en revue les suggestions ignorées et les mises à jour déployées dans les onglets dédiés.
- **Suivi de la progression des problèmes (accès anticipé)** — Effectuez le suivi des problèmes restants et résolus avec la progression globale et les répartitions par catégorie. Les totaux restent stables lorsque vous changez de type d’opportunité.
- **Visite guidée du déploiement Backlinks rompus (accès anticipé)** — Suivez une présentation interactive de la sélection des correctifs, de la révision des emplacements où le déploiement écrit des modifications et de la recherche de correctifs déployés.

### Améliorations

- **Accès au profil de site** — Le profil de site et son architecture, le rendu côté client, l&#39;insertion de contenu et les vues de résolution d&#39;image sont désormais disponibles pour les sites AEM as a Cloud Service et Edge Delivery Services, sous réserve des autorisations d&#39;accès.
- **Révision du déploiement du texte de remplacement** — Examinez les modifications de contenu spécifiques prévues pour chaque correctif de texte de remplacement sélectionné avant le déploiement, y compris les modifications des champs, des ressources et de l’héritage concernés, le cas échéant.
- **Organisation de correctifs d’étiquettes ARIA (accès anticipé)** — Concentrez-vous sur les étiquettes prêtes à être corrigées, distinguez les problèmes nécessitant un développeur et développez des lignes compactes pour passer en revue les correctifs de code déjà confirmés en direct.
- **Déploiement de Call-to-action dans AEM Multi-Site Manager (accès anticipé)** — Lors du déploiement d’un correctif pour un call to action manquant en amont, choisissez la page source ou la copie locale et passez en revue les conséquences d’héritage et les autorisations de la cible.
- **Disponibilité des paramètres de contrôle en amont** — Les paramètres affichent désormais uniquement les audits de contrôle en amont activés pour le site sélectionné, ce qui vous permet de vous concentrer sur les vérifications qui s’exécuteront.
- **Demandes d&#39;accès complet à l&#39;agent personnel** — Les utilisateurs d&#39;essai peuvent demander un accès complet à l&#39;optimisation de l&#39;agent personnel même après avoir contacté le service commercial au sujet d&#39;une autre fonctionnalité, et voir qui a demandé l&#39;accès et quand.
- **Révision des correctifs d&#39;agent personnel (accès anticipé)** — Ouvrez l&#39;opportunité pertinente à partir d&#39;un résultat de préparation et vérifiez si des suggestions s&#39;appliquent à ses pages, à d&#39;autres pages ou à des correctifs en attente d&#39;un nouveau test.
- **Conseils de correction des agents personnels (accès anticipé)** — Obtenez des conseils spécifiques sur les obstacles au consentement des cookies et le contenu que les agents ne peuvent pas lire sans JavaScript.
- **Diagnostics du protocole de l&#39;agent personnel (accès anticipé)** — Identifiez l&#39;adresse du fichier de protocole qui a échoué et l&#39;endroit où une redirection a envoyé la demande.
- **Contrôles de préparation bloqués (accès anticipé)** — Distinguer les contrôles refusés par votre site des contrôles qui n’ont pas été exécutés, avec des détails pour aider à résoudre le problème d’accès.

### Correctifs

- Le trafic de l’agent personnel conserve désormais les mesures des jours complets du journal lorsque d’autres jours sont incomplets, identifie les jours exclus et rend les avertissements de données accessibles en cliquant, appuyant ou à l’aide du clavier.
- Le trafic des agents personnels ne signale plus de tendance à la hausse ou à la baisse liée à une seule journée exceptionnellement chargée et explique quand il y a trop peu de visites disponibles pour montrer le chemin d&#39;une tâche.
- Les correctifs de lien retour rompu éligibles ne sont plus incorrectement bloqués du déploiement vers Dispatcher.
- Les pages des sites d’un projet ne disparaissent plus derrière un écran de chargement lorsque la liste des projets est actualisée.
- Les modifications d’actualisation du contenu s’ouvrent maintenant à nouveau avec le texte enregistré actuel, évitent les faux avertissements de conflit et restaurent correctement la réécriture de l’IA lorsque vous annulez une modification.
- Les liens vers la documentation du Centre d’aide et les notes de mise à jour s’ouvrent désormais dans la langue sélectionnée lorsqu’Experience League le prend en charge.
- Les libellés de statut de la portée d’audit ne sont plus tronqués.

## 23-29 Novembre 2026 {#november-23-29-2026}

### Nouvelles fonctionnalités

- **Vérification gratuite de l&#39;agent personnel** — Les utilisateurs de la version d&#39;essai peuvent consulter les vérifications de site sélectionnées et le résultat de la tâche d&#39;un agent personnel, avec des indicateurs clairs de ce que l&#39;accès complet déverrouille. La progression et les résultats sont automatiquement mis à jour pendant l’exécution de la vérification.

### Améliorations

- **Exploration des rapports d’accessibilité (accès anticipé)** — Explorez toutes les pages auditées, examinez les résultats au niveau de l’élément, exportez les détails des problèmes et examinez les explications des modifications apportées aux rapports d’accessibilité mis à jour. Les conseils des graphiques de tendances distinguent les modifications des pages auditées des modifications des problèmes des pages comparables.
- **Modification de tâches de l&#39;agent personnel (accès anticipé)** — Les conseils sur la durée de la tâche et les notifications sur les modifications en conflit vous aident à enregistrer les tâches que le prochain test de préparation peut utiliser.
- **Détails de recherche de l’agent personnel (accès anticipé)** — Les détails de l’exécution de la préparation répertorient désormais les recherches effectuées sur votre site avec les recherches web, le cas échéant.
- **Conseils sur les correctifs de code Core Web Vitals** — Les correctifs de code portent désormais un libellé **Beta** avec des conseils pour les examiner avec vos développeurs et développeuses et les tester en dehors de la production avant le déploiement.
- **Zones d’opportunités sans nouveaux problèmes** — Les clients payants peuvent consulter les zones d’opportunités sans nouvelles optimisations au lieu de voir ces zones disparaître de la liste.
- **Conseils sur la taille des billets Jira** — Avant de créer un ticket, vérifiez si sa description dépasse la limite Jira et s’il faut raccourcir les descriptions ou sélectionner moins d’événements.
- **Vérification de la portée des paramètres de contrôle en amont** — Vérifiez les paramètres spécifiques au site ainsi que les paramètres d’organisation hérités, modifiez les portées autorisées dans les boîtes de dialogue de modification et identifiez les ajouts non enregistrés.

### Correctifs

- **Marquer comme déployé** met maintenant à jour les suggestions éligibles qui étaient auparavant inchangées après l’action, et les correctifs manuellement terminés sont correctement identifiés dans les vues déployées et les exportations.
- La couverture d’audit dans les paramètres se charge désormais lorsque les résultats d’audit incluent uniquement une date de dernière exécution et ne répertorie plus les vérifications d’en-têtes obsolètes.
- Les descriptions de la couverture d’audit indiquent désormais clairement que les audits s’exécutent automatiquement selon un planning récurrent et dépendent de sources de données connectées.
- Personal Agent Optimization ne vous demande plus de connecter les journaux déjà connectés.
- Personal Agent Traffic ne compte plus les redirections comme des requêtes de page réussies, identifie les pages d’erreur 404 détectées et clarifie quels contrôles de protocole sont exclus des totaux des pages.
- Personal Agent Traffic explique désormais que les demandes d’agent non signées peuvent entraîner un sous-comptage plutôt que de suggérer que toutes les visites sont manquantes.
- Le trafic des agents personnels conserve les dernières mesures de journal complet disponibles lorsque les journaux plus récents n&#39;ont pas été lus, avec des dates qui indiquent clairement leur âge.
- Les rapports sur l’accessibilité utilisent désormais la portée réelle de la page contrôlée et évitent d’afficher un pourcentage de modification lorsque les périodes de création de rapports ne sont pas comparables.
- Les liens des rapports d’accessibilité identifient clairement les correctifs de texte de remplacement et de contraste des couleurs, et les annotations des graphiques de tendances ne sont plus coupées sur les bords du graphique.
- Les opportunités d’accessibilité indiquent désormais correctement si leurs problèmes contribuent au rapport sur l’accessibilité.
- Les avertissements de déploiement Texte de remplacement ne chevauchent plus leurs en-têtes ou ne répètent plus les conseils d’autorisation.
- Les listes d’opportunités d’évaluation ne font plus de publicité pour les contrôles de taux de clic publicitaire obsolètes en tant que fonctionnalités verrouillées.

## 16-22 Novembre 2026 {#november-16-22-2026}

### Nouvelles fonctionnalités

- **Préparation des agents personnels (accès anticipé)** — Examinez le score de préparation de votre site, les résultats des tâches testées et les améliorations prioritaires pour les agents d’IA personnels lorsque les résultats sont disponibles.

### Améliorations

- **Exportation des correctifs déployés** — Exportez les correctifs de l’onglet **Déployé** au format CSV avec des dates de déploiement, y compris les noms de fichiers image et les URL pour les correctifs de texte de remplacement.
- **Taux de conversion du trafic payant (accès anticipé)** — Consultez les taux de conversion Adobe Analytics par page dans le rapport Trafic payant et son exportation au format CSV lorsque les données de conversion sont disponibles pour la période sélectionnée.
- **Informations d’évaluation** — Les cartes de mesures d’évaluation s’adaptent désormais aux écrans plus petits et expliquent que la mise à niveau débloque des informations supplémentaires sur l’accessibilité et l’intégrité du site.
- **Connexion à Jira Cloud** — Les paramètres identifient désormais explicitement Jira Cloud dans la carte de connexion et l’action, clarifiant quel service Jira vous pouvez connecter.
- **Déploiement des libellés ARIA** — Déployez les correctifs de libellés ARIA éligibles et vérifiés sur l’auteur AEM à partir de l’opportunité d’accessibilité au lieu d’appliquer chaque libellé manuellement.
- **Détails de la tâche de trafic d’agent personnel (accès anticipé)** — Examinez les tâches dans une seule liste avec les pages visitées par les agents et les erreurs qu’ils ont rencontrées, ainsi que des chemins de page plus clairs et des données de page supérieure provenant des journaux de trafic complets, le cas échéant.

### Correctifs

- Le Moniteur d’intégrité du site conserve désormais les résultats existants lorsqu’un audit est désactivé et utilise l’éligibilité d’audit cohérente pour les onglets scores et événements.
- Les scores des catégories du Moniteur d’intégrité du site restent alignés sur les lignes de page, y compris lorsque certains scores sont manquants ou que les libellés sont renvoyés dans d’autres langues.
- Les suggestions canoniques ne recommandent plus de modifier un mappage qui semble intentionnel sans expliquer le choix de la révision. Les conseils recommandent désormais les URL absolues plutôt que de les exiger.
- Les correctifs de code d’accessibilité confirmés en direct affichent désormais **En direct** au lieu de **Prêt pour le correctif** et ne vous demandent plus de confirmer à nouveau le déploiement.
- Le texte de remplacement **Détails** n’affiche plus les contrôles de sélection ou d’action en masse lorsque ni les correctifs automatiques ni la création de ticket Jira ne sont disponibles.
- Le nombre de mosaïques de profils de site n’inclut plus le mot anglais « of » lorsqu’une autre langue est sélectionnée.
- Les dates **Dernière explorée** s’affichent désormais correctement dans toutes les langues dans Core Web Vitals, le rapport d’accessibilité pour bureau et l’analyse du trafic payant.
- Les libellés de problème de métadonnées dans la révision du déploiement de Multi-Site Manager AEM utilisent désormais la langue sélectionnée et encapsulent sans chevaucher les informations adjacentes.
- Le déploiement des liens retour rompus explique désormais systématiquement les exigences de mise à niveau ou bloque le déploiement lorsque la configuration du site est incomplète.
- Les boutons **Déployer** désactivés dans les tableaux d’opportunités d’évaluation expliquent désormais pourquoi le déploiement n’est pas disponible.
- Les filtres de texte de remplacement distinguent désormais le texte de remplacement manquant du texte de remplacement vide. De plus, les messages à état vide décrivent correctement l’onglet sélectionné.

## 9-15 Novembre 2026 {#november-9-15-2026}

### Nouvelles fonctionnalités

- **Autres opportunités d’accessibilité (accès anticipé)** — Recherchez les problèmes d’accès au clavier, de langue et de titre de la page, de tableau de données, de média et de mouvement, d’espacement et de taille de la cible comme des opportunités d’accessibilité distinctes, chacune ayant sa propre page de détails.
- **Trafic des agents personnels (accès anticipé)** — Vérifiez le trafic estimé des agents personnels d’IA, y compris l’activité quotidienne et les pages qu’ils demandent le plus, lorsque des mesures de trafic sont disponibles pour votre site.

### Améliorations

- **Panneau d’élément de contrôle en amont** — La section **Élément** affiche désormais une miniature d’image ou un texte lisible au lieu d’un sélecteur CSS lorsqu’il le peut, et vous permet de copier le texte ou le sélecteur CSS de l’élément.
- **Vérification HTTPS canonique de contrôle en amont** — L’audit canonique marque désormais une URL canonique qui utilise `http://` au lieu de `https://`, au lieu de marquer une URL canonique dont le protocole diffère de celui de la page.
- **Hiérarchisation des correctifs Core Web Vitals** — L’onglet **Actuel** répertorie désormais les problèmes Core Web Vitals avec les correctifs de code les plus soigneusement testés en premier, afin que vous puissiez commencer par les correctifs les plus fiables.
- **Conseils sur Core Web Vitals** — Les suggestions basées uniquement sur des conseils identifient désormais la mesure et le type de correctif affectés, ce qui facilite la compréhension des modifications recommandées lorsqu’aucun correctif de code n’est disponible.
- **Liens internes rompus dans AEM Multi-Site Manager (accès anticipé)** — Lors du déploiement d’un correctif pour un lien interne rompu hérité vers l’auteur AEM, choisissez de corriger la page source ou la copie locale.
- **Actions d’optimisation de l’agent personnel (accès anticipé)** — Les opportunités liées distinguent désormais les correctifs prêts à être déployés des correctifs de code qui doivent être examinés, et indiquent le nombre de correctifs prêts et déployés, le cas échéant.
- **Exclusions des rapports d’accessibilité** — Les rapports identifient désormais le nombre de problèmes ignorés qu’ils excluent lorsque ces informations sont disponibles. Les messages Ignorer et Rétablir expliquent que les modifications s’appliquent au prochain rapport sur l’accessibilité.
- **Rapports de trafic payant Adobe Analytics (accès anticipé)** — Basculez entre la surveillance réelle des utilisateurs et Adobe Analytics dans le rapport de trafic payant lorsque les données de trafic payant Adobe Analytics sont disponibles pour la période sélectionnée.

### Correctifs

- Correction d’un problème qui pouvait masquer une opportunité des onglets **Actuel** et **Déployé**.
- Le lien Instructions d’utilisation de l’IA dans la divulgation de l’IA s’ouvre désormais dans la langue sélectionnée.
- Les annonces Nouveautés s’affichent désormais en chinois simplifié et traditionnel au lieu de l’anglais.
- Correction d’un problème qui empêchait les utilisateurs dotés du rôle Suggestion automatique de modifier les suggestions de lien rompu, de texte secondaire et de métadonnées.
- Core Web Vitals désactive désormais **Tout sélectionner** lorsqu’aucune suggestion ne peut être sélectionnée et explique pourquoi, y compris lorsque des correctifs sont disponibles uniquement pour téléchargement.
- Les boîtes de dialogue de déploiement restent ouvertes pendant le traitement d’une demande de déploiement, au lieu d’être fermées immédiatement.
- Le déploiement du texte de remplacement explique désormais lorsque la page d’origine ne peut pas être déterminée et que la cible **Source** n’est pas disponible.
- La couverture d’audit dans les paramètres répertorie désormais les vérifications de chaîne de redirection activées au lieu des vérifications de page d’erreur 404 et décrit la section comme une vue en lecture seule des audits disponibles.

## 2-8 Novembre 2026 {#november-2-8-2026}

### Nouvelles fonctionnalités

- **Correctifs du code d’étiquette ARIA (accès anticipé)** — Consultez et téléchargez les correctifs de code au niveau des composants pour les problèmes d’étiquette ARIA pris en charge, vérifiez d’abord quels libellés nécessitent un changement de code et identifiez les problèmes nécessitant un développeur.
- **Opportunités d’agent (accès anticipé)** — Découvrez comment votre site sert les agents d’IA qui naviguent pour le compte des visiteurs, avec des opportunités pour les outils d’agent, l’accessibilité lisible par l’agent, ainsi que la stabilité et la découvrabilité du site.

### Améliorations

- **Couverture de la valeur estimée (accès anticipé)** — La valeur estimée est désormais disponible pour les liens rétroactifs rompus, les liens internes rompus, les données canoniques et structurées, les balises Meta, le consentement des cookies et les opportunités de conversion de formulaire lorsque des données de support sont disponibles. Les opportunités de Hreflang peuvent également montrer des économies de main-d&#39;œuvre ponctuelles estimées.
- **Détails de la valeur estimée (accès anticipé)** — Les cartes d’opportunité et les pages de détails affichent désormais une seule estimation de titre, avec des plages et des explications plus claires dans la répartition. Les économies de main-d’œuvre Core Web Vitals sont identifiées comme des économies ponctuelles plutôt que des économies mensuelles.
- **Tickets Jira pour Core Web Vitals (accès anticipé)** — Créez des tickets Jira pour des pages sélectionnées avec des problèmes de bureau et de mobile, des recommandations et des correctifs de code disponibles, même si une page ne comporte aucun correctif déployable.
- **Tickets Jira pour les utilisateurs en version d&#39;évaluation** — Les utilisateurs en version d&#39;évaluation peuvent connecter Jira et créer des tickets pour les problèmes de texte de remplacement, de liens retour rompus, de liens internes rompus, de Core Web Vitals, d&#39;accessibilité, de contraste des couleurs et d&#39;accessibilité des formulaires.
- **Révision du texte de remplacement Image-First** — L’onglet Texte de remplacement **Actuel** répertorie désormais les suggestions par image, affiche chaque page affectée et ajoute un panneau de détails pour la modification et le déploiement. Pour les sites AEM Multi-Site Manager, choisissez d’appliquer un correctif à la source ou localement dans le même flux de déploiement.
- **Confirmation du déploiement du correctif de code (accès anticipé)** — Confirmez à partir d&#39;une carte de correctif de code de libellé ARIA si votre modification déployée est active.
- **États de l’opportunité d’évaluation** — Le texte de remplacement, les liens retour rompus et les cartes Core Web Vitals restent disponibles lorsqu’aucun problème actuel n’est détecté et leurs pages de détails distinguent une liste de problèmes vide d’un quota d’optimisation mensuel terminé.
- **Suggestions d’accessibilité** — Les suggestions avec des correctifs de code téléchargeables apparaissent en premier, ce qui facilite la recherche des correctifs prêts à l’emploi.
- **Conseils de déploiement de formulaires tiers** — Les possibilités de visites de formulaires élevées et de conversions faibles expliquent désormais qu’un formulaire n’est pas créé dans AEM et ne peut pas être déployé automatiquement, et désactivent le déploiement de ces formulaires.
- **Recommandations de formulaire ciblées** — Les opportunités de formulaire n’affichent plus de recommandations incomplètes, telles que celles sans variation utilisable ou correctif déployable, ou leurs variations de test liées.

### Correctifs

- Les rapports sur l’accessibilité mobile utilisent désormais les résultats de l’analyse mobile plutôt que les correctifs de bureau dans les détails des problèmes et les exportations au format CSV. Les rapports unifiés ne sont plus non plus liés à un rapport détaillé remplacé.
- Correction d’un problème qui masquait les recommandations Core Web Vitals pour les pages à trafic payant.
- Les cartes Vitesse du site et Temps de chargement moyen sur l’écran d’accueil et le Moniteur d’intégrité du site affichent désormais l’unité de secondes dans la langue sélectionnée.
- Les erreurs génériques lors de l’ajout de membres dans Autorisations s’affichent désormais dans la langue sélectionnée.
- Les cartes d’opportunité Hreflang n’affichent plus de libellé de sous-type redondant.
- L’intégration à titre d’essai explique désormais pourquoi un domaine ne peut pas être ajouté au lieu d’afficher une erreur générique.
- Les opportunités du Texte de remplacement ne répertorient plus les images identifiées comme décoratives.
- L’espace réservé « NA » sur la page d’accueil s’affiche désormais dans la langue sélectionnée.

## 26 Octobre Au 1Er Novembre 2026 {#october-26-november-1-2026}

### Nouvelles fonctionnalités

- **Couverture d’audit dans les paramètres** — Les paramètres comprennent désormais une section **Couverture d’audit** qui répertorie les audits exécutés pour votre site, regroupés par catégorie, telle que l’optimisation pour les moteurs de recherche, l’accessibilité, la sécurité et la conversion et l’engagement, y compris les contrôles activés pour les pages d’erreur 404, le cross-site scripting et le consentement des cookies.
- **Valeur estimée (accès anticipé)** — Core Web Vitals, Texte de remplacement, accessibilité, Contraste des couleurs, Accessibilité du formulaire et opportunités de sécurité affichent désormais une valeur estimée, telle que la main-d’œuvre économisée ou le risque évité, pour vous aider à hiérarchiser les correctifs. La main-d’œuvre économisée en termes d’accessibilité et de correctifs de sécurité s’affiche sous la forme d’une valeur ponctuelle. Les opportunités du plan du site et de Hreflang indiquent le nombre de problèmes signalés.

### Améliorations

- **Tickets Jira pour le texte de remplacement (accès anticipé)** — Créez des tickets Jira pour un ou plusieurs problèmes de texte de remplacement, avec l’URL de la page, l’URL de l’image et le texte de remplacement suggéré inclus dans chaque ticket.
- **Détails du correctif du contraste des couleurs** — Sur les sites pris en charge, passez en revue une ligne distincte pour chaque page et cause première, avec un correctif partagé pour les éléments affectés et une explication de l’impact de chaque élément sur l’utilisateur.
- **Contexte de déploiement de Cloud Manager** — La chronologie des alertes de site identifie désormais **Déploiements de Cloud Manager** et explique quels déploiements de production apparaissent.
- **Déploiement de balises Meta** — Lorsque les informations de relation de la page sont disponibles, la boîte de dialogue de déploiement s’ouvre sans connexion supplémentaire à l’auteur AEM, ce qui rend plus fiable le choix de corriger la page source ou une copie locale dans AEM Multi-Site Manager.
- **Audits de contrôle en amont n&#39;ayant pas pu être effectués** — Un audit qui n&#39;a pas pu être effectué indique maintenant sa raison au lieu d&#39;apparaître comme réussi. Il est comptabilisé comme non transmis dans le chiffre **% transmis**, et les exportations CSV et PDF le répertorient toujours.
- **Progression du texte de remplacement du contrôle en amont** — Pendant que la vérification IA d’une image est toujours en cours, son opportunité de texte de remplacement s’affiche avec un indicateur **Génération de suggestion**. La vue des détails de l’opportunité reste également sur l’opportunité que vous visualisez lorsque les résultats changent.
- **Contrôle en amont des raisons des liens externes** — L&#39;audit des liens externes explique désormais d&#39;autres types d&#39;échecs, notamment les erreurs de serveur, les boucles de redirection, les liens qui nécessitent une connexion et les liens indisponibles pour des raisons juridiques. Les liens qui expirent ou bloquent les contrôles automatisés vous demandent désormais de les confirmer manuellement.
- **Détails du contrôle en amont de Lorem Ipsum** — Les résultats de Lorem Ipsum identifient désormais où apparaît le texte d’espace réservé, expliquent comment le corriger et affichent le texte dans sa balise HTML.
- **Capture de page de contrôle en amont** — Le contrôle en amont attend désormais jusqu’à 30 secondes pour qu’une page lente se charge avant d’analyser la page, en dehors de l’éditeur universel.

### Correctifs

- L’historique des événements Alertes du site affiche désormais la mesure et la valeur Core Web Vitals correctes pour chaque incident, les baisses de performances sont étiquetées **Dégradation** de manière cohérente dans les alertes du site et les liens de suggestions ouvrent une suggestion disponible au lieu d’une suggestion obsolète.
- Correction d’un problème qui empêchait de restaurer les correctifs d’opportunités déployés.

## 19-25 Octobre 2026 {#october-19-25-2026}

### Nouvelles fonctionnalités

- **Rapport d’accessibilité unifié (accès anticipé)** — Le rapport d’accessibilité rassemble désormais tous les résultats dans un seul rapport, avec une vue d’ensemble des problèmes et une analyse par type de problème, groupe de pages et page. Ouvrez un panneau latéral pour obtenir des conseils sur les correctifs au niveau des éléments, puis exportez le rapport au format CSV.
- **Paramètre Contrôle en amont des liens de navigation du site** — Choisissez si l&#39;audit des liens internes vérifie les liens à l&#39;intérieur des menus de navigation du site. Le paramètre est désactivé par défaut, de sorte que les audits se terminent plus rapidement, et **Réanalyser** s&#39;affiche lorsqu&#39;un paramètre modifié n&#39;a pas encore été appliqué.
- **Filtres d’instance de contrôle en amont** — Sur les pages de détails Liens internes et Liens externes, filtrez les instances par **Interrompu** ou **Vérification nécessaire**.

### Améliorations

- **Redirections Dispatcher de liens rétroactifs rompus (accès anticipé)** — Sur les sites AEM as a Cloud Service où Sites Optimizer déploie les redirections via Dispatcher, les correctifs de liens rétroactifs rompus sont désormais étiquetés comme déployés vers Dispatcher au lieu d’AEM Author, et vous pouvez restaurer une redirection déployée.
- **Statut de l’audit du moniteur d’intégrité du site** — Les scores d’intégrité reflètent désormais les audits activés pour votre site. Les audits désactivés sont masqués, les audits qui doivent être configurés s’affichent avec une explication et aucun des deux n’est comptabilisé dans les scores de catégorie.
- **Pas de CTA au-dessus des propositions de pli** — Les suggestions Pas de CTA au-dessus du pli affichent désormais une proposition call-to-action structurée avec des captures d’écran de **contrôle** et de **proposition** côte à côte, et les opportunités n’apparaissent que lorsque les deux captures d’écran sont disponibles.
- **Autorisations de groupe (accès anticipé)** — Accordez l’accès au site à des groupes d’utilisateurs de votre organisation, et pas seulement à des personnes individuelles, et affichez un badge **Utilisateur inactif** pour les membres qui ne figurent plus dans l’annuaire de votre organisation.
- **Ignorer les données structurées restaurables** — Les problèmes de données structurées ignorées apparaissent désormais dans un onglet **Ignorées** où vous pouvez les restaurer.
- **Questions fréquentes - Suggestions de données structurées** — Les suggestions de questions fréquentes indiquent désormais exactement les paires question-réponse qui seront déployées. Les paires individuelles ne peuvent plus être supprimées de la table.
- **Progression de l’audit de contrôle en amont** — L’indicateur de préparation indique désormais le pourcentage d’audits réussis, et chaque catégorie indique le moment où ses audits sont toujours en cours, avec un décompte « réussi jusqu’à présent » jusqu’à ce que ses résultats soient définitifs.
- **Couverture des liens internes de contrôle en amont** — L’audit des liens internes vérifie désormais chaque lien de même hôte éligible de la page, y compris les liens dans les composants répétés tels que les listes de cartes. Les liens de navigation de site sont inclus uniquement lorsque **Afficher les liens de navigation de site** est sélectionné. Les liens en dehors de la navigation sur le site sont répertoriés en premier et le contrôle en amont signale clairement lorsqu’une page comporte trop de liens pour être archivée à temps.
- **Les actions de l’en-tête de contrôle en amont** — **Réanalyser** et **Fermer** restent toujours visibles dans l’en-tête de contrôle en amont, et **Exporter** et **Paramètres** se déplacent dans le menu **Autres actions** lorsque l’espace est limité.
- **Tentatives de contrôle en amont des liens internes** — L&#39;audit des liens internes tente désormais de contrôler à nouveau les liens qui échouent temporairement, de sorte qu&#39;une courte panne est moins susceptible d&#39;être signalée comme un lien rompu.
- **Indicateurs de progression du contrôle en amont** — Les indicateurs de traitement s’affichent désormais uniquement sur les audits toujours en cours, et non sur leurs catégories.
- **Détails de l’opportunité de contrôle en amont** — Les opportunités n’affichent plus les badges de gravité et les exportations CSV et PDF n’incluent plus la gravité.

### Correctifs

- La recherche d’opportunités renvoie désormais des résultats cohérents, indépendamment de la casse des lettres, des accents, des tirets ou des espaces supplémentaires, y compris lorsque vous collez un nom d’opportunité.
- Le Moniteur d’intégrité du site ne répertorie plus les documents PDF en tant que pages.
- **En savoir plus** les liens de la boîte de dialogue Connexion à AEM Sites, les libellés de gravité composés et les cartes de mesure d’évaluation de l’accueil s’affichent désormais correctement dans toutes les langues prises en charge.
- Les URL longues dans les détails des opportunités de contrôle en amont s’encapsulent désormais au lieu d’élargir la carte.

## 12-18 Octobre 2026 {#october-12-18-2026}

### Améliorations

- **Tickets Jira en bloc pour l’accessibilité (accès anticipé)** — Sélectionnez plusieurs problèmes d’accessibilité, de contraste des couleurs et d’accessibilité des formulaires et créez un ticket Jira avec un titre groupé et une seule pièce jointe de correctif de code combiné.
- **Mesures du Moniteur d&#39;intégrité du site** — Le Moniteur d&#39;intégrité du site n&#39;utilise plus la mesure de taux de clic publicitaire (CTR) retirée dans sa logique d&#39;intégrité ou son tableau de bord.
- **Correspondance de sites de contrôle en amont** — Lorsqu’une page correspond à plusieurs sites intégrés, le contrôle en amont explique le problème et vous permet de continuer avec l’un des sites correspondants.
- **Suggestions de texte de remplacement pour le contrôle en amont** — Les opportunités de texte de remplacement affichent le texte de remplacement suggéré sous la forme d’une suggestion prête à l’emploi, suivie de la raison de la suggestion lorsqu’elle est disponible.
- **Détails Ipsum de Lorem de contrôle en amont** — Lorsque du texte d’espace réservé est trouvé dans un attribut, tel que le texte de remplacement d’une image, l’opportunité affiche l’attribut correspondant.

### Correctifs

- Les opportunités dont les suggestions sont obsolètes affichent désormais un statut cohérent sur les pages de liste d’opportunités et de détails.

## 5-11 Octobre 2026 {#october-5-11-2026}

### Nouvelles fonctionnalités

- **Vue déployée de données structurées de FAQ (accès anticipé)** — Une vue **déployée** répertorie les correctifs de données structurées de FAQ déployés, affichant la page où chaque correctif a été appliqué avec un lien pour l’ouvrir dans AEM.

### Améliorations

- **Alertes de site et Core Web Vitals (accès anticipé)** — Passez des alertes de site aux suggestions de Core Web Vitals en un seul clic. Les incidents d’alerte renvoient vers les correctifs disponibles et les lignes de Core Web Vitals affichent un badge **Alerte** lorsque la page comporte une alerte de site.
- **Contrôle en amont dans l’éditeur universel** — Les audits dans l’éditeur universel utilisent désormais le contenu rendu de la page, ce qui les rend plus rapides et plus fiables.
- **Détails du lien de contrôle en amont** — Les liens rompus marqués par le vérificateur de lien d’AEM affichent désormais le texte visible du lien au lieu d’un sélecteur CSS.

### Correctifs

- La connexion d’un compte Google Ads à partir d’Experience Cloud s’effectue désormais de manière fiable, le sélecteur de compte ne se rouvre plus après l’enregistrement de votre sélection et la carte de connexion est mise à jour après votre déconnexion.
- **Déployer** sur une ligne de données structurées de FAQ individuelle ouvre désormais la boîte de dialogue Multi-Site Manager afin que vous puissiez choisir de mettre à jour la page source ou uniquement la page locale.

## 28 Septembre Au 4 Octobre 2026 {#september-28-october-4-2026}

### Nouvelles fonctionnalités

- **Opportunités des agents d’IA personnels (accès anticipé)** — Filtrez les opportunités qui aident les agents d’IA personnels à lire et à interagir avec votre site, à l’aide de badges et de conseils expliquant les avantages.

### Améliorations

- **Déploiement du lien interne rompu (accès anticipé)** — Fournissez une URL de remplacement pour un lien qui ne peut pas être corrigé automatiquement et déployez la mise à jour validée.
- **Statut de publication du texte de remplacement** — Vérifiez quand une modification du texte de remplacement est confirmée en direct sur la page publiée tout en conservant les statuts d’échec et de nouvelle détection.
- **Correctifs de code Core Web Vitals** — Examinez les correctifs fichier par fichier avec les numéros de ligne et les ajouts et suppressions en surbrillance.
- **Déploiement du code Core Web Vitals (accès anticipé)** — Envoyez les correctifs de code éligibles en tant que demande d’extraction dans votre référentiel de code configuré.

### Correctifs

- Les opportunités d’accessibilité Forms prennent désormais en charge la création de problèmes Jira.
- Les liens de suivi du déploiement ouvrent désormais le référentiel de code configuré.
- Les rapports d’accessibilité détaillés s’ouvrent et affichent désormais leur contenu au lieu d’être redirigés vers la page d’accueil ou d’apparaître vides.
- Le nombre de textes de remplacement déployés et les groupes de dates correspondent désormais aux correctifs affichés, sans groupes de déploiement en échec vides.
- La restauration des suggestions de plan de site et de Core Web Vitals ignorées met désormais à jour leur statut de manière fiable.

## 21-27 Septembre 2026

### Améliorations

- **FAQ Déploiement des données structurées (accès anticipé)** — Pour les pages gérées avec AEM Multi-Site Manager, choisissez d’appliquer des mises à jour de données structurées à la page source ou uniquement à la page locale.
- **Déploiement du formulaire** — Déployez de manière fiable le correctif associé à la variation de formulaire sélectionnée.
- **Expériences localisées** — Les libellés d’autorisation et le contenu du tableau tronqué sont plus clairs dans les langues prises en charge.

### Correctifs

- Les téléchargements de correctifs Core Web Vitals sont disponibles chaque fois qu’un correctif existe.
- Les exportations CSV conservent désormais les caractères localisés dans Excel.
- Les mesures de performances ne restent plus bloquées lors du chargement lorsque les données sources sont incomplètes.

## 14-20 Septembre 2026

### Améliorations

- **Autorisations granulaires** — Les administrateurs peuvent accorder aux membres l’accès aux types d’opportunités sélectionnés tout en gérant séparément les autorisations à l’échelle du site.

### Correctifs

- Le déploiement des métadonnées restaure désormais l’avertissement affiché lors de la correction de l’héritage des sauts de page locaux.

## 7-13 Septembre 2026

### Nouvelles fonctionnalités

- **Exclusions d’emplacement Google Ads** — Examinez les risques d’emplacement pour les comptes Google Ads connectés et téléchargez des listes d’exclusion spécifiques au site pour les campagnes automatisées et Performances Max.

### Améliorations

- **Conseils en cas d’échec de déploiement** — Les messages d’échec expliquent désormais si une mise à jour de contenu nécessite un accès à la connexion, une nouvelle analyse ou une prise en charge.

### Correctifs

- Les valeurs et les dispositions des rapports d’accessibilité s’affichent désormais plus clairement dans les langues prises en charge.
- Les totaux des canaux de trafic payant et des plateformes incluent désormais le trafic précédemment non classé.
- Le nombre de liens descendants déployés rompus correspond désormais aux lignes affichées, y compris les états de déploiement restaurés et renvoyés.
- Les sites Edge Delivery Services éligibles ne sont plus incorrectement bloqués à partir du déploiement avec lien rompu.

## Du 31 Août Au 6 Septembre 2026

### Améliorations

- **Connexions à du contenu AEM** — Les paramètres reconnaissent désormais les configurations Edge Delivery Services créées par AEM, conservent leurs détails sources et bloquent les URL sources non prises en charge avant d’enregistrer.
- **Intégration d’évaluation** — L’entrée de domaine explique désormais les exigences prises en charge pour le site de production avant l’ajout d’un site d’évaluation.

### Correctifs

- Les libellés et sélecteurs de mois de trafic payant s’affichent désormais correctement dans les langues prises en charge.
- Les exportations CSV utilisent désormais l’URL de page correcte de chaque problème d’accessibilité.
- Les sites Edge Delivery Services éligibles ne sont plus bloqués de manière incorrecte du déploiement Texte de remplacement.

## 20-27 Août 2026

### Nouvelles fonctionnalités

- **Vue Alertes** — Examinez une chronologie de 90 jours des incidents d&#39;intégrité du site détectés automatiquement, corrélez les modifications avec les déploiements et les mises à jour de contenu, et examinez les pages affectées et les mesures de performances au même endroit.
- **Rapports et succès** — Utilisez la section Rapports pour consulter l&#39;historique d&#39;optimisation, les tendances de performances et les succès avant et après qui vous aident à communiquer l&#39;impact de votre travail d&#39;optimisation.
- **Nouveautés et Centre d&#39;aide** — Découvrez les fonctionnalités récemment publiées, ouvrez la documentation du produit et accédez aux notes de mise à jour directement depuis le Centre d&#39;aide in-app.
- **Connexion Google Ads (accès anticipé)** — Connectez un compte Google Ads pour importer des données de performances de trafic payant dans les opportunités et recommandations Sites Optimizer.

### Améliorations

- **Contrôles de liste d’opportunités** — Filtrez et triez les opportunités par URL, statut marqué, priorité ou récence, enregistrez les vues dans l’URL pour le partage et exportez les données de suggestion au format CSV.
- **Contrôles de workflow de suggestions** — Modifiez les suggestions générées par l’IA avant le déploiement, ignorez les suggestions individuelles, ignorez les opportunités terminées et restaurez les opportunités ignorées lorsqu’elles redeviennent pertinentes.
- **Historique de déploiement** — Examinez l&#39;historique de déploiement par date, distinguez les déploiements automatiques des modifications marquées comme déployées manuellement et suivez les liens de demande d&#39;extraction pour les correctifs basés sur du code.
- **Intégrations de marque et Slack** — Select une marque Adobe GenStudio pour la génération de contenu sur la marque et le partage de mises à jour d’optimisation pertinentes avec un canal Slack configuré.

## 6-19 Août 2026

### Nouvelles fonctionnalités

- **Contrôle en amont dans l’éditeur de page d’AEM Sites** — Si votre environnement de création exécute AEM version 2026.7.0 ou ultérieure, vous pouvez ouvrir le contrôle en amont directement à partir de la barre d’outils de l’éditeur de page pour analyser la page active sans quitter votre workflow de création.
- **Options d&#39;exportation du contrôle en amont** — Exportez les résultats du contrôle en amont au format CSV ou PDF, avec des options permettant d&#39;inclure les métadonnées d&#39;exécution et les audits réussis, ce qui facilite le partage des résultats et le suivi de la préparation.

### Améliorations

- **Détails de la session de contrôle en amont** — Lorsque vous poursuivez une session d’audit précédente, le contrôle en amont indique le moment où l’exécution a été effectuée et rend les éléments concernés plus faciles à identifier en affichant du texte lisible ou un sélecteur CSS.

## Du 1Er Au 19 Juillet 2026

### Nouvelles fonctionnalités

- **Gestion des autorisations (accès anticipé)** — Les utilisateurs dotés de la fonctionnalité Gérer les utilisateurs peuvent désormais contrôler l&#39;accès au site à partir d&#39;un nouvel onglet Autorisations — Rechercher des personnes par nom ou adresse e-mail et accorder ou révoquer des fonctionnalités spécifiques. Les actions qu’un utilisateur n’est pas autorisé à effectuer apparaissent désactivées avec une info-bulle expliquant comment demander l’accès.
- **Badges d’état de déploiement** — Les correctifs marqués comme déployés manuellement affichent désormais un badge « Marqués comme déployés » distinct dans la vue Déployé, ce qui facilite la distinction entre les mises à jour manuelles et les déploiements automatiques.

### Améliorations

- **Correctif automatique pour GitHub (Cloud Manager)** — Le correctif automatique de correctif de code pour des opportunités telles que Core Web Vitals, la sécurité et l’accessibilité des formulaires peut désormais générer des demandes d’extraction sur Cloud Manager. Apportez vos propres référentiels Git hébergés sur GitHub, ce qui correspond à la prise en charge existante de GitLab, Bitbucket et Azure DevOps. Le nouveau bouton (bascule) Paramètres permet de contrôler la confirmation de configuration unique de votre site.
- **Correction automatique par branche (Cloud Manager Standard)** — La correction automatique par branche est désormais disponible pour les référentiels Cloud Manager standard lorsqu’elle est activée pour votre site.
- **Vue déployée : effectuée par** — La vue déployée indique désormais qui a marqué chaque correctif comme déployé et quand son statut a été mis à jour pour la dernière fois, via les nouvelles colonnes « Effectué par » et « Dernière mise à jour du statut ».
- **Commentaires sur la déconnexion de Google Ads** — La déconnexion d’un compte Google Ads dans les paramètres affiche désormais l’état « Déconnexion... », avec un message d’erreur Annuler en cas d’échec de la déconnexion afin que vous puissiez réessayer.

### Correctifs

- L’opportunité Corriger les libellés ARIA affiche désormais l’URL de page correcte dans la boîte de dialogue Détails lorsqu’un correctif s’étend sur plusieurs pages.
- Le message d’information de la boîte de dialogue Ignorer s’affiche désormais correctement, avec le texte correctement aligné, en coréen, en chinois simplifié et en chinois traditionnel.
- Les boîtes de dialogue des pages associées pour Texte de remplacement et Métadonnées non valides ou manquantes se chargent désormais de manière fiable. La vue déployée Métadonnées non valide ou manquante et les correctifs de balises de métadonnées fonctionnent désormais correctement avec le dernier format de suggestion.

## 11-22 Mai 2026

### Nouvelles fonctionnalités

- **Rapport sur les alertes sur le site (accès anticipé)** — Un nouveau rapport sur les alertes sur le site de 90 jours fournit une vue trimestrielle de l&#39;état de votre site, en utilisant des blocs quotidiens codés par couleur pour mettre en évidence les périodes d&#39;alertes élevées afin que vous puissiez rapidement identifier et étudier les tendances au fil du temps.
- **Intégration de la télémétrie opérationnelle** — Les sites qui n’ont pas encore connecté les données de télémétrie opérationnelle reçoivent désormais une bannière persistante sur la page d’accueil et une boîte de dialogue d’intégration guidée pour terminer la configuration, ce qui vous permet d’obtenir une visibilité complète sur les performances en temps réel de l’utilisateur.
- **Texte de remplacement : sensibilisation à Multi-Site Manager** — Lors de la génération de correctifs de texte de remplacement pour les sites qui utilisent AEM Multi-Site Manager ou la copie de langue, Sites Optimizer vérifie désormais si les correctifs peuvent être appliqués en toute sécurité à chaque variante de langue avant de les suggérer.

### Améliorations

- **Exactitude du texte de remplacement** — Les suggestions de texte de remplacement s’appuient désormais sur le signal d’audit le plus récent et les problèmes détectés à nouveau sont affichés dans les onglets Problèmes actuels et Déployés pour obtenir une vue d’ensemble.

### Correctifs

- L’état du bouton Déployer indique désormais correctement si un correctif peut être déployé.
- Le thème sombre est désormais correctement appliqué lors de l’actualisation de la page.
- Les rapports affichent les dates dans les paramètres régionaux de l’utilisateur.
- Les préférences régionales pour la langue et le format de nombre/date peuvent désormais être configurées indépendamment.
- Le texte secondaire de l’image endommagée est désormais accessible aux lecteurs d’écran.

## Du 21 Avril Au 10 Mai 2026

### Nouvelles fonctionnalités

- **Aucun état d’intégration de site** — Les clients qui n’ont pas encore ajouté de site reçoivent désormais une invite claire et exploitable sur la page d’accueil pour commencer rapidement.
- **Documentation dans le centre d’aide** — La documentation d’AEM Sites Optimizer sur Experience League est désormais accessible directement depuis le centre d’aide in-app, sans quitter le produit.

### Correctifs

- Les sites sans suggestions actives affichent désormais correctement une boîte de dialogue Action requise.
- Les suggestions ignorées s’affichent désormais correctement dans l’onglet Ignorés .
- Les listes déroulantes du sélecteur de trafic payant ne tronquent plus le texte traduit.
- Le sélecteur de page du plan de site est désormais correctement dimensionné.

## Du 13 Mars Au 20 Avril 2026

### Nouvelles fonctionnalités

- **Intégration d’essais** — Les nouveaux utilisateurs d’essais font maintenant l’expérience d’un flux de configuration guidé : saisissez votre domaine, attendez l’analyse, puis explorez vos premières opportunités — aucune configuration requise pour commencer.
- **Page des opportunités d’évaluation** — Les utilisateurs de la version d’évaluation peuvent rechercher, trier et filtrer les opportunités. Trois suggestions sont déverrouillées et les suggestions restantes s’affichent dans un aperçu verrouillé avec une invite de mise à niveau.
- **Progression mensuelle de l’optimisation** — Une barre de progression sur la page d’accueil permet de suivre le nombre d’actions d’optimisation effectuées ce mois-ci, ce qui vous permet de respecter les objectifs d’intégrité de votre site.
- **URL de la cible d’audit (accès anticipé)** — Sous Paramètres, vous pouvez désormais spécifier jusqu’à 100 URL personnalisées pour vous assurer que ces pages sont toujours incluses dans les audits.
- **Configuration du type de diffusion** — Les paramètres vous permettent désormais de spécifier le type de diffusion de votre site (Edge Delivery Services, AEM Cloud Service ou AEM Managed Services) et de connecter votre fournisseur de contenu.
- **Reconception de Core Web Vitals** — L’opportunité Core Web Vitals a été repensée avec la liaison Jira, le téléchargement CSV et la prise en charge multi-sélection des actions par lots.
- **Tableau unifié des liens retour rompus** — Les liens retour rompus provenant de toutes les sources sont désormais affichés dans un seul tableau unifié, avec la possibilité d’exporter directement des règles de redirection CDN.
- **Pas de CTA au-dessus du pli : déployer sur l’auteur** — Les correctifs pour l’opportunité Pas de CTA au-dessus du pli peuvent désormais être déployés directement sur l’auteur AEM.
- **Déploiement d’un correctif automatique Forms** — Les correctifs d’opportunités Forms peuvent désormais être déployés directement sur l’instance de création AEM.
- **Prise en charge d’AEM Multi-Site Manager** — Les opportunités qui affectent plusieurs copies de langue d’un site indiquent désormais à quel site racine le correctif a été appliqué, à l’aide d’une colonne « Fixe à ».
- **Ignorer les correctifs ayant échoué** — Vous pouvez désormais ignorer les correctifs individuels dont le déploiement a échoué, et ainsi votre workflow ne sera plus bloqué.
- **Ouvrir dans l’éditeur AEM** — Les suggestions d’opportunités incluent désormais un lien direct pour ouvrir la page concernée dans l’éditeur visuel AEM afin d’effectuer des modifications rapides sur la ligne.

## Du 28 Février Au 13 Mars 2026

### Nouvelles fonctionnalités

- **Opportunité de non-correspondance de l’intention d’annonce publicitaire** — Un nouveau type d’opportunité identifie les pages de destination de trafic payant qui ne sont pas converties, le taux de rebond de l’affichage, le coût par clic et les mesures de trafic afin de vous aider à hiérarchiser les améliorations des pages de destination.
- **Pas de CTA au-dessus du pli** — Cette opportunité est désormais un type de première classe dédié avec sa propre page de détails et son propre filtrage, ce qui facilite le suivi et la hiérarchisation des améliorations de la conversion.
- **Suggestions d’URL de plan de site** — L’opportunité de plan de site suggère désormais des URL de remplacement pour les pages renvoyant des erreurs 404, ce qui facilite la correction des entrées de plan de site endommagées.
- **Refonte des liens retour rompus** — La page de détails Liens retour rompus a été repensée pour plus de clarté et de convivialité.

### Améliorations

- **Pages de recherche organiques les plus consultées V2** — Les données de trafic organiques proviennent désormais d’un jeu de données Ahrefs de 30 jours, ce qui fournit des informations plus complètes et exploitables sur les performances de recherche.
- **Vulnérabilités de sécurité : arborescence des dépendances** — Les détails des vulnérabilités de sécurité incluent désormais une visualisation d’arborescence des dépendances afin que vous puissiez comprendre l’impact complet d’une vulnérabilité dans l’ensemble de votre projet.

## Du 14 Au 27 Février 2026

### Nouvelles fonctionnalités

- **Pages de recherche organiques les plus consultées** — Site Health Monitor comprend désormais un onglet dédié affichant les pages de trafic organique les plus consultées sur votre site, ce qui vous donne une visibilité sur le contenu qui génère le plus de trafic de recherche.
- **Correctif automatique de texte de remplacement V2** — Avant de déployer un correctif de texte de remplacement, vous pouvez exécuter une évaluation « Vérifier la fixabilité » avant le vol pour vérifier que le correctif peut être appliqué avec succès à votre contenu.
- **Affichage déployé pour le texte de remplacement** — Les correctifs du texte de remplacement apparaissent désormais dans un onglet Déployé, vous donnant ainsi un historique complet des améliorations de l’accessibilité, ainsi que des problèmes en suspens actuels.
- **Porte de déploiement d&#39;organisation externe** — Lors du déploiement de correctifs sur un site géré en externe, une étape de confirmation explicite est désormais nécessaire pour éviter les modifications accidentelles.

### Améliorations

- **Exemptions d’URL des balises Meta** — Des URL spécifiques peuvent désormais être exclues de la validation des balises Meta via la configuration, ce qui réduit les faux positifs pour les titres intentionnellement courts ou non standard.
- **Filtrage d’URL avancé** — Les listes d’opportunités prennent désormais en charge la correspondance des préfixes de sous-itinéraire lors du filtrage par URL, ce qui facilite la mise en évidence de sections spécifiques de votre site.
- **Graphiques de tendances améliorés** — Les graphiques de tendances du trafic gèrent désormais correctement les données d&#39;une année sur l&#39;autre, supprimant les creux trompeurs aux limites de l&#39;année.

## 6-13 Février 2026

### Nouvelles fonctionnalités

- **Mode de maintenance** — Sites Optimizer gère désormais les fenêtres de maintenance planifiée avec élégance, affichant un message d’état clair au lieu de données incomplètes ou trompeuses pendant les temps d’arrêt.
- **Vue déployée pour les liens retour rompus** — Les liens retour fixes sont désormais suivis dans un onglet Déployé, regroupés par date, afin que vous puissiez voir votre historique de correction en un coup d’œil.
- **Pas de CTA au-dessus du pli de l’opportunité** — Un nouveau type d’opportunité survole les pages où aucun call-to-action clair n’est visible au-dessus du pli, ce qui vous permet d’identifier et d’améliorer les pages à faible potentiel de conversion.
- **Intégration Jira pour l’accessibilité et le contraste des couleurs (accès anticipé)** — Les opportunités d’accessibilité Forms et Contraste des couleurs peuvent désormais être liées directement aux tickets Jira pour un suivi des problèmes rationalisé dans votre workflow existant.

### Améliorations

- **Vues déployées pour Meta Tags &amp; Security** — Les balises Meta et les opportunités de sécurité incluent désormais des onglets Déployés groupés par dates, cohérents avec les autres types d&#39;opportunités.
- **Suivi du déploiement de texte de remplacement** — « Marquer comme déployé » est désormais disponible pour les correctifs de texte de remplacement et le texte de remplacement modifié manuellement est conservé pendant les exécutions de nouvelle analyse.

## Du 26 Janvier Au 6 Février 2026

### Nouvelles fonctionnalités

- **Vue déployée pour Canonical et Hreflang** — Les modifications apportées aux opportunités Canoniques et Hreflang sont désormais regroupées par date de déploiement dans un onglet Déployé, vous donnant un historique clair de ce qui a été corrigé et quand.
- **Exportation CSV** — Vous pouvez désormais exporter les données d’opportunité pour les opportunités High Organic Low CTR et Forms au format CSV pour une analyse et un compte rendu des performances hors ligne.
- **Opportunités mises en favoris** — Démarrez toute opportunité à partir de son en-tête pour l’ajouter à vos favoris, ce qui accélère la navigation vers les opportunités sur lesquelles vous travaillez activement.
- **Vue déployée pour les chaînes de redirection** — Les correctifs de chaînes de redirection peuvent désormais être marqués comme Déployés directement à partir de la page de détails.

### Améliorations

- **Amélioration des estimations de coût de la bannière de cookie** — Les calculs de coût pour l’opportunité de bannière de cookie ont été affinés pour une plus grande précision.

## 16-23 Janvier 2026

### Nouvelles fonctionnalités

- **Moniteur d&#39;intégrité du site (disponibilité générale)** — Le Moniteur d&#39;intégrité du site est désormais disponible pour tous les clients, ce qui permet d&#39;avoir une vue continue de l&#39;intégrité des performances de votre site. Les nouveaux sites sont configurés automatiquement lors de l’intégration.
- **Prise en charge des sous-chemins d’accès sur le site** — Les sites étendus à des sous-chemins d’accès d’URL spécifiques sont désormais entièrement pris en charge dans Site Health Monitor.

### Améliorations

- **Avis de suffisance des données exploitables** — Les opportunités de trafic payant avec moins de 1 000 pages vues affichent désormais un avis de suffisance des données, ce qui vous permet de concentrer les efforts d’optimisation lorsque les données de trafic sont statistiquement significatives.
- **Validation flexible des titres Meta** — Le nombre minimum de caractères requis pour les méta-titres a été réduit, ce qui vous donne plus de flexibilité dans la conception de titres de page concis.
- **Boîte de dialogue Nouveautés localisée** — La boîte de dialogue Annonces des fonctionnalités in-app s’affiche désormais dans la langue de votre choix.
- **Badge publié** — Les variations de l’opportunité High Organic Low CTR qui ont été déployées affichent désormais un badge « Publié », ce qui facilite la distinction entre les modifications actives et en attente.
- **Liens de demande d’extraction dans l’accessibilité** — L’onglet Déployé de l’opportunité d’accessibilité affiche désormais l’URL de demande d’extraction associée à chaque correctif, ce qui facilite le suivi des modifications vers votre historique de contrôle de code source.
