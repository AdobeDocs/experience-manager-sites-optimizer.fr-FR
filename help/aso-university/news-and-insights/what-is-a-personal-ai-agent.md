---
title: Qu’est-ce qu’un agent d’IA personnel ?
description: Découvrez comment les agents d’IA personnels recherchent, lisent et agissent sur les pages web, et comment y préparer votre site web.
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 383
last-substantial-update: 2026-12-04
jira: KT-23353
hide: true
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '1833'
ht-degree: 2%
---
# Qu’est-ce qu’un agent d’IA personnel ? {#personal-ai-agent-overview}

Par **Quentin Yacoub**, spécialiste SEO/GEO

>[!VIDEO](https://video.tv.adobe.com/v/3509215/?captions=fre_fr&learn=on&enablevpops)

Un agent d’IA personnel est un assistant d’IA qui prend un objectif à une personne et l’effectue pour elle sur le web. Il utilise son propre navigateur pour rechercher, cliquer et remplir des formulaires, et il continue à fonctionner une fois que la personne a fermé l’application. Contrairement à un chatbot, qui lit vos pages pour répondre à une question, un agent exploite votre site, il a donc besoin d’une interface qu’il peut utiliser. Rendre vos pages accessibles est la façon la plus pratique de préparer, et les mêmes correctifs aident les gens aussi.

**Sur cette page**

* [Qu’est-ce qu’un agent d’IA personnel ?](#what-is-a-personal-ai-agent)
* [À quelle vitesse les gens adoptent-ils des agents personnels?](#adoption)
* [En quoi un agent personnel diffère-t-il d’un chatbot IA ?](#agent-vs-chatbot)
* [Comment un agent personnel utilise-t-il votre site Web ?](#how-agents-use-your-site)
* [Pourquoi l’accessibilité est-elle importante pour les agents d’IA ?](#why-accessibility-matters)
* [Comment pouvez-vous savoir quand des agents visitent votre site ?](#detecting-agents)
* [Comment AEM Sites Optimizer peut-il vous aider ?](#how-sites-optimizer-helps)
* [Questions fréquentes](#faq)
* [Documentation connexe](#related-documentation)

## Principaux points à retenir

* Les agents personnels agissent au nom d&#39;une personne. Ils ne se contentent pas de répondre aux questions ; ils font des recherches, cliquent et remplissent des formulaires sur votre site.
* Les agents qui font fonctionner un navigateur reposent sur la structure de la page, la même arborescence d’accessibilité que celle utilisée par les lecteurs d’écran. Des noms clairs, des formulaires libellés et une disposition stable facilitent les tâches des agents et des personnes.
* Aucun signal unique n’affiche chaque visite de l’agent. La combinaison des journaux CDN, des requêtes signées, des agents utilisateur, des balises de page et des fichiers réservés aux agents donne une meilleure estimation.

## Qu’est-ce qu’un agent d’IA personnel ? {#what-is-a-personal-ai-agent}

Un agent d’IA personnel est un assistant qui agit pour une personne. Vous lui donnez un objectif, tel que « trouver une machine à expresso de moins de 300 $ avec de superbes critiques et l&#39;acheter », et il passe par les étapes sur le web jusqu&#39;à ce que le travail soit terminé.

Quatre caractéristiques distinguent un agent personnel des autres outils d’IA :

* **Il faut un objectif, pas seulement une question.** La personne décrit un résultat, pas une recherche.
* **Il utilise un navigateur réel.** L’agent s’exécute sur son propre ordinateur dans le cloud, où il recherche, clique et remplit des formulaires.
* **Il est toujours activé.** Il continue à fonctionner une fois que la personne a fermé l’application et qu’elle peut exécuter des tâches selon un planning.
* **Il demande avant d&#39;agir.** Les réservations, les paiements et les messages attendent l&#39;approbation de la personne.

Les exemples les plus connus incluent Meta Muse, OpenAI&#39;s Dots et Grok Bot.

## À quelle vitesse les gens adoptent-ils des agents personnels? {#adoption}

Jusqu&#39;à récemment, les agents comme ceux-ci étaient principalement des outils pour les utilisateurs techniques. À l’automne 2026, les versions grand public ont rapidement atteint de vastes audiences :

* **Muse :** Plus de 10 millions de personnes aux États-Unis et au Canada ont mis en place Muse après sa mise en service le 8 septembre 2026, a déclaré le PDG de Meta, Mark Zuckerberg, lors de l&#39;appel de résultats du [21 octobre](https://finance.yahoo.com/technology/ai/articles/mark-zuckerberg-says-over-10-183219964.html). Cela fait environ six semaines.
* **Points :** OpenAI [a introduit les points](https://openai.com/index/introducing-dots/) le 29 septembre 2026. Le 11 octobre, Thibault Sottiaux d&#39;OpenAI a posté qu&#39;un million de points étaient en cours d&#39;exécution pour leurs utilisateurs. Ce chiffre tient compte des agents, pas des personnes uniques.
* **Grok Bot :** Grok Bot a rejoint 800 000 utilisateurs hebdomadaires payants en octobre, soit plus du double en un mois, selon Gwynne Shotwell lors de l&#39;appel sur les bénéfices de SpaceX pour le troisième trimestre 2026, le 20 octobre.

## En quoi un agent personnel diffère-t-il d’un chatbot IA ? {#agent-vs-chatbot}

Un chatbot répond aux questions pendant que vous lui parlez. Un agent personnel effectue des tâches en arrière-plan. Cette différence change ce dont chacun a besoin de votre site web.

| | Chatbot IA | Agent personnel |
|---|---|---|
| Ce que vous lui donnez | Une question | Un objectif ou un emploi permanent |
| Lorsque cela fonctionne | Pendant que vous discutez avec lui | En arrière-plan, même si l’application est fermée |
| Qu’est-ce que cela fait avec votre site ? | Lit des pages et les cite dans une réponse | Recherches, clics et remplissages de formulaires |
| Ce dont votre site a besoin | Contenu qu’il peut lire | Une interface qu’elle peut utiliser |

Certains chatbots peuvent déjà naviguer sur le web, par exemple le mode agent ChatGPT ou Perplexity Comet. Ce qui est nouveau, c&#39;est que les agents personnels agissent seuls, en arrière-plan, sans que la personne ne regarde chaque pas.

## Comment un agent personnel utilise-t-il votre site Web ? {#how-agents-use-your-site}

Une visite typique d&#39;un agent comporte quatre étapes, chacune pouvant être interrompue.

1. **Rechercher.** L’agent trouve votre site, souvent par le biais d’un moteur Recherche optimisée par l&#39;IA, avant qu’il n’atteigne vos pages.
1. **Lecture.** Il charge généralement la page dans son navigateur, comme le ferait une personne. Certains agents peuvent également récupérer uniquement l’HTML brute.
1. **Actif.** Elle utilise la structure de la page pour trouver le bouton ou le champ approprié, puis clique et saisit.
1. **Confirmer.** Pour tout ce qui est sensible, comme un paiement, il redonne le contrôle à la personne.

Points d’échec courants :

* **Accès bloqué.** Un pare-feu ou un test de robots peut arrêter l’agent avant le chargement de la page.
* **Contenu masqué.** Le contenu qui s’affiche uniquement après l’exécution de JavaScript est invisible pour un agent qui a récupéré uniquement l’HTML brute.
* **Structure non claire.** Un bouton d’icône sans nom accessible, tel qu’un attribut `aria-label` manquant, ne permet pas à l’agent de savoir ce que fait le bouton. Il se peut qu’il clique sur le mauvais.

![Diagramme de la visite d&#39;un agent personnel en quatre étapes. Rechercher : il trouve votre site, souvent via un moteur Recherche optimisée par l&#39;IA. En lecture : il charge la page dans son navigateur ou récupère l’HTML brute. Act : il utilise la structure de la page pour trouver le bouton ou le champ approprié. Confirmer : renvoie les étapes sensibles, telles que le paiement, à la personne. L’étape Lecture peut échouer lorsqu’un pare-feu ou un test de robots bloque l’agent, ou lorsque le contenu s’affiche uniquement après l’exécution de JavaScript. L&#39;étape Act peut échouer lorsqu&#39;un bouton d&#39;icône n&#39;a pas de nom accessible.](assets/what-is-a-personal-ai-agent/fig-1-agent-visit.png){width="66%" align="center"}

*Une visite d&#39;agent comporte quatre étapes. La plupart des échecs se produisent lorsqu&#39;il lit la page ou tente d&#39;agir dessus.*

[Afficher le diagramme en taille réelle](assets/what-is-a-personal-ai-agent/fig-1-agent-visit.png)

## Pourquoi l’accessibilité est-elle importante pour les agents d’IA ? {#why-accessibility-matters}

Lorsqu’une personne voit une page, un agent qui utilise un navigateur lit l’arborescence d’accessibilité. Il s’agit de la version structurée de la page que les lecteurs d’écran utilisent : le rôle de chaque élément, tel que l’en-tête, la zone de texte ou le bouton, et son nom, tel que « E-mail » ou « Réserver un appel ». Si ces noms sont manquants ou vagues, l&#39;agent doit deviner.

![Diagramme illustratif d&#39;un formulaire affiché de deux façons. Ce qu’une personne voit : un formulaire avec l’en-tête Réserver une démonstration, un champ E-mail et un bouton rouge Réserver un appel . Ce que lit l&#39;agent : l&#39;arborescence d&#39;accessibilité pour le même formulaire, répertoriant une région principale, un en-tête nommé Réserver une démonstration, une zone de texte nommée E-mail et un bouton nommé Réserver un appel.](assets/what-is-a-personal-ai-agent/fig-3-accessibility-tree.png){align="center"}

*Le même formulaire qu&#39;une personne le voit et qu&#39;un agent le lit.*

[Afficher le diagramme en taille réelle](assets/what-is-a-personal-ai-agent/fig-3-accessibility-tree.png)

Quatre domaines sont les plus importants :

| Priorité | Ce que cela signifie |
|---|---|
| Effacer les noms | Utilisez des liens et des boutons réels, libellés en fonction de leur fonction réelle. |
| Rien sur le chemin | Évitez les fenêtres contextuelles et les murs de cookies qui masquent le contenu. |
| Une disposition stable | Un contenu qui change au moment de son chargement peut faire cliquer un agent sur une mauvaise chose. |
| Formulaires libellés | Attribuez un libellé visible à chaque champ afin que l’agent sache quoi saisir. |

Ce travail ne concerne pas seulement les agents. Les mêmes correctifs rendent votre site plus facile à utiliser pour les personnes, y compris celles qui utilisent des lecteurs d’écran et d’autres technologies d’assistance.

## Comment pouvez-vous savoir quand des agents visitent votre site ? {#detecting-agents}

Détecter des agents personnels est plus difficile qu&#39;il n&#39;y paraît. La plupart ne s’identifient pas, ils naviguent sur des ordinateurs cloud qui ressemblent à des visiteurs réguliers, et les balises d’analyse les manquent ou les comptabilisent comme des personnes.

Aucun signal ne voit chaque agent, donc combinez plusieurs :

| Signal | Ce que cela peut montrer |
|---|---|
| Journaux CDN | Chaque demande, y compris les robots d&#39;exploration d’IA qui n’exécutent jamais JavaScript |
| Demandes signées | Agents qui signent leurs demandes avec l’authentification de robots web. OpenAI [documents](https://developers.openai.com/commerce/agent-access) ceci pour certaines requêtes du navigateur cloud de ChatGPT. |
| Agents utilisateurs | Agents qui se nomment eux-mêmes dans la chaîne user-agent |
| Balises de page | Agents qui chargent la page dans un navigateur et exécutent des balises, comme Adobe Analytics. |
| Fichiers réservés à l&#39;agent | Demandes de fichiers effectuées pour les agents, tels que les versions `llms.txt` ou Markdown des pages. Les gens en font rarement la demande, et c&#39;est donc un signal fort. |

Chaque signal a des angles morts. Ensemble, ils vous donnent une estimation de l’activité de chaque agent.

![Diagramme regroupant cinq méthodes de détection des visites d&#39;agent en fonction de l&#39;endroit où chacune d&#39;elles observe la visite. Dans la requête elle-même : la chaîne user-agent, lorsqu’un agent se nomme lui-même, et une signature d’authentification de robot web, que certains agents ajoutent. Sur vos serveurs et votre réseau CDN : les journaux CDN, qui enregistrent chaque demande, y compris les robots d&#39;exploration d’IA qui n’exécutent jamais JavaScript et les demandes de fichiers réservés aux agents, tels que llms.txt ou les versions Markdown des pages. Dans le navigateur : balises de page, telles qu’Adobe Analytics, qui voient uniquement les visiteurs qui chargent la page et exécutent ses balises. Une note indique que chaque signal comporte des angles morts et qu&#39;ensemble, ils estiment les visites pour chaque agent.](assets/what-is-a-personal-ai-agent/fig-2-detection-signals.png){width="66%" align="center"}

*Chaque signal voit les visites de l&#39;agent d&#39;un endroit différent. Aucun d&#39;eux ne voit tous les agents.*

[Afficher le diagramme en taille réelle](assets/what-is-a-personal-ai-agent/fig-2-detection-signals.png)

## Comment AEM Sites Optimizer peut-il vous aider ? {#how-sites-optimizer-helps}

AEM Sites Optimizer peut détecter les problèmes d’accessibilité sur votre site et suggérer des correctifs en fonction des directives d’accessibilité du contenu web (WCAG). La leçon de l&#39;ASO University note également que Sites Optimizer propose un tableau de bord qui suit les agents personnels qui visitent votre site et les tâches qu&#39;ils viennent faire.

### Opportunité des problèmes d’accessibilité

L’opportunité [Problèmes d’accessibilité](https://experienceleague.adobe.com/fr/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues) répertorie chaque problème avec ses directives WCAG, son impact sur les utilisateurs, les éléments défaillants et leur emplacement sur la page. Les suggestions générées par l’IA apparaissent sous **Comment résoudre le problème**. Le déploiement automatique des correctifs nécessite Sites Optimizer Ultimate ; dans le cas contraire, **Demander l’approbation** en informe l’administrateur de votre site AEM. Consultez la documentation actuelle pour connaître les exigences de votre site avant d’appliquer des modifications.

## Questions fréquentes {#faq}

### Devriez-vous bloquer les agents personnels ?

C&#39;est une décision d&#39;affaires, mais révisez-la délibérément. Un pare-feu ou un test de robots configuré pour les robots indésirables peut également empêcher un agent d’effectuer une tâche pour un client réel avant le chargement de la page.

### Un site accessible garantit-il que les agents effectuent leurs tâches ?

Non. L’accessibilité supprime les obstacles courants, tels que les boutons sans nom et les champs sans libellé, mais un agent peut toujours être bloqué au niveau du réseau ou ignorer du contenu qui se charge uniquement avec JavaScript. Les agents remettent également les étapes sensibles, comme le paiement, à la personne.

## Documentation connexe {#related-documentation}

* [Commencer avec AEM Sites Optimizer](https://experienceleague.adobe.com/fr/docs/experience-manager-sites-optimizer/content/documentation/basics)
* [Opportunité des problèmes d’accessibilité](https://experienceleague.adobe.com/fr/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)
* [Web Content Accessibility Guidelines (WCAG) 2.1](https://www.w3.org/TR/WCAG21/)
* [Documentation OpenAI destinée aux développeurs : accès aux agents](https://developers.openai.com/commerce/agent-access)
* [Qu&#39;est-ce que Poppy : le protocole de l&#39;agent personnel ?](what-is-poppy-the-personal-agent-protocol.md)
* [Qu’est-ce que le WebMCP ?](what-is-webmcp.md)

## À propos de l’auteur

**Quentin Yacoub**, spécialiste SEO/GEO

Quentin Yacoub est un spécialiste du SEO et de la géolocalisation qui travaille en tant qu’expert avec l’équipe d’ingénieurs d’AEM Sites Optimizer.
