---
title: Comment optimiser un site web pour les agents d’IA personnels ?
description: Découvrez comment aider les agents d’IA personnels à accéder à votre site web, à le lire et à l’utiliser, et comment tester leur progression.
role: Developer, User
level: Beginner, Intermediate, Experienced
last-substantial-update: 2026-12-04
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '2331'
ht-degree: 1%
---
# Comment optimiser un site web pour les agents d’IA personnels ?

Par **Quentin Yacoub**, spécialiste SEO/GEO

Pour optimiser un site web pour les agents d’IA personnels, assurez-vous qu’ils peuvent accéder à vos pages, lire votre contenu essentiel même s’ils n’exécutent pas JavaScript et utiliser vos boutons et formulaires. La leçon de l&#39;ASO University appelle ce travail Personal Agent Optimization (PAO), un nouveau terme plutôt qu&#39;une norme du secteur. PAO s&#39;appuie sur l&#39;optimisation du moteur de recherche (SEO) et l&#39;optimisation du moteur génératif (GEO), car un agent doit toujours trouver votre site en premier. Ce qui change, c’est la manière dont vous mesurez le succès : en fonction de la tâche que l’agent effectue, telle qu’une réservation ou un achat, et non d’un clic ou d’une citation.

**Sur cette page**

* [Qu’est-ce que l’optimisation des agents personnels (PAO) ?](#what-is-pao)
* [En quoi PAO diffère-t-il du SEO et du GEO ?](#pao-vs-seo-geo)
* [Comment vous assurez-vous que les agents peuvent atteindre votre site ?](#access)
* [Comment vous assurez-vous que les agents peuvent lire votre contenu ?](#read)
* [Comment aidez-vous les agents à utiliser vos boutons et formulaires ?](#interact)
* [Par où commencer ?](#where-to-start)
* [Comment AEM Sites Optimizer peut-il vous aider ?](#how-sites-optimizer-helps)
* [Questions fréquentes](#faq)
* [Documentation connexe](#related-documentation)

## Principaux points à retenir

* Les agents personnels ne lisent pas seulement votre site. Il l’utilise pour terminer une tâche pour quelqu’un, de sorte que la réussite est la tâche terminée, comme une réservation ou un achat.
* La plupart des problèmes se répartissent en trois zones : l’agent ne peut pas accéder à la page, ne peut pas voir le contenu ou ne peut pas utiliser les boutons et les formulaires.
* Le travail sur l’accessibilité aide les agents et les personnes, mais un bon score d’accessibilité ne prouve pas que les agents réussissent. Testez vos parcours clés avec de vrais agents.

## Qu’est-ce que l’optimisation des agents personnels (PAO) ? {#what-is-pao}

L&#39;optimisation des agents personnels (PAO) est le travail de rendre votre site Web facile pour les agents personnels à trouver, accéder, lire et utiliser, afin qu&#39;ils puissent accomplir la tâche qu&#39;ils sont venus faire. Un agent personnel est un assistant d’IA qui prend un objectif à une personne, tel que la réservation d’une table ou l’achat d’un produit, et le termine sur le web pour elle. Le terme vient du présentateur de la leçon de l&#39;ASO University. C&#39;est nouveau et ce n&#39;est pas encore une norme de l&#39;industrie.

Le PAO est plus facile à suivre dans l&#39;ordre de fonctionnement d&#39;un agent :

1. **Rechercher.** L’agent trouve votre site lorsqu’il effectue une recherche sur le Web. C&#39;est le travail de SEO et de GEO.
1. **Accès.** L’agent accède à vos pages sans blocages, défis ou impasses.
1. **Lecture.** L’agent voit votre contenu, y compris les prix et les dates.
1. **Interagir.** Votre recherche, vos boutons et vos formulaires fonctionnent pour l’agent.
1. **Suivi.** Vous voyez quels agents visitent et où ils échouent.

L’accès, la lecture et l’interaction sont les éléments principaux. Ce qui compte, c&#39;est le résultat qu&#39;ils génèrent : une réservation, une inscription, une réponse ou un achat.

![Diagramme d&#39;optimisation de l&#39;agent personnel dans l&#39;ordre. Avant : Rechercher, où les agents trouvent votre site lorsqu’ils font des recherches sur le Web, ce qui est le travail de SEO et de GEO. Ensuite, le noyau, trois étapes : l&#39;accès, où les agents atteignent le site sans blocs, défis ou impasses ; la lecture, où les agents voient le contenu, les prix et les dates ; et l&#39;interaction, où la recherche, les boutons et les formulaires fonctionnent pour les agents. Le cœur se termine par une tâche terminée : une réservation, une inscription, une réponse ou un achat. Après : suivez, où vous voyez quels agents visitent et où ils échouent.](assets/how-to-optimize-websites-for-personal-ai-agents/fig-1-pao-in-order.png){width="66%" align="center"}

*La recherche de votre site vient en premier, mais les trois étapes principales déterminent si l&#39;agent doit terminer la tâche.*

## En quoi PAO diffère-t-il du SEO et du GEO ? {#pao-vs-seo-geo}

PAO ne remplace ni SEO ni GEO. Il s&#39;appuie sur eux, car un agent doit trouver votre site et le lire avant d&#39;agir. La différence réside dans l’utilisateur de votre site et dans ce qu’il obtient quand il fonctionne.

| | SEO | GÉO | PAO |
|---|---|---|---|
| Qui utilise votre site ? | Moteurs de recherche | Moteurs génératifs | Agents personnels |
| Ce qu&#39;ils font | Explorer, indexer et classer vos pages | Lire vos pages et les citer dans une réponse | Utiliser votre site pour terminer une tâche |
| Ce sur quoi elle repose | Pages pouvant être explorées et indexées | Contenu lisible, structuré et pouvant être cité | Accès, les agents d’interface peuvent fonctionner et les protocoles d’agent |
| Ce que vous gagnez | Un clic | Une citation | Une réservation, un achat ou une inscription |

Le travail de recherche et de contenu que vous effectuez déjà est reporté. Ce qui est nouveau, c&#39;est de laisser passer les agents et de leur donner une interface qu&#39;ils peuvent utiliser.

## Comment vous assurez-vous que les agents peuvent atteindre votre site ? {#access}

L’accès commence par une décision : quels agents souhaitez-vous accueillir ? Le blocage de certains agents est un choix valide, à condition que votre configuration applique réellement le choix que vous avez fait.

Selon l&#39;expérience du présentateur, le bloqueur le plus courant aujourd&#39;hui n&#39;est pas robots.txt. Il s’agit du réseau de diffusion de contenu (CDN) ou du pare-feu. Les propres conseils d’OpenAI indiquent également que les pare-feu peuvent [bloquer ou interrompre son navigateur cloud](https://developers.openai.com/commerce/agent-access). Trois situations à vérifier :

| Qu&#39;est-ce qui nous empêche de le faire? | Que faire |
|---|---|
| **Un défi de robots.** Un test CAPTCHA ou JavaScript arrête le navigateur de l’agent avant le chargement de la page. | Autorisez les agents que vous accueillez à parcourir votre réseau CDN et votre pare-feu. |
| **Une valeur par défaut que vous n&#39;avez pas choisie.** Depuis le 15 septembre 2026, [les nouveaux domaines Cloudflare bloquent les robots classés en tant qu’agent ou formation sur les pages qui affichent des annonces](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/), tandis que les robots de recherche restent autorisés. Les clients peuvent modifier le paramètre . | Vérifiez les paramètres des robots d’IA de votre réseau CDN. |
| **Règle pour un nom que personne n&#39;envoie.** Certains agents personnels naviguent avec un agent utilisateur Chrome ordinaire, de sorte que les règles robots.txt écrites pour le nom d&#39;un agent ne les respectent pas. | Ne vous fiez pas uniquement à robots.txt. |

### Vérification rapide : trouver des agents dans vos journaux

Voici une véritable requête de l’agent Dots d’OpenAI, extraite des journaux du site de test du présentateur en novembre 2026 :

```text
GET /barista-one -> 200
User-Agent: Mozilla/5.0 (X11; Linux x86_64) ... Chrome/156.0.0.0 Safari/537.36
Signature-Agent: "https://chatgpt.com"
```

L’agent utilisateur ressemble à un navigateur Chrome ordinaire sous Linux, de sorte qu’une règle qui recherche un nom de robot OpenAI ne lui correspond pas. L’en-tête `Signature-Agent` est ce qui le trahit : OpenAI [documents](https://developers.openai.com/commerce/agent-access) dont les requêtes provenant du navigateur cloud de ChatGPT peuvent comporter une signature avec cet en-tête. Vérifiez ensuite le code d’état renvoyé par votre site. Un 200 signifie que l&#39;agent est passé. Un 403 signifie qu&#39;il a été bloqué.

## Comment vous assurez-vous que les agents peuvent lire votre contenu ? {#read}

Une fois qu’un agent entre, il doit voir votre contenu. Certains agents lisent d’abord l’HTML brut, sans exécuter JavaScript. Si votre page charge du contenu essentiel, tel que le prix, avec JavaScript, HTML peut être une coque vide :

```html
<body>
  <div id="root"></div>
  <script src="/app.js"></script>
</body>
```

Pour un agent qui lit uniquement cette HTML, la page n’a pas de produit, pas de prix et pas de bouton. Dans le test du présentateur, Meta Muse a mis deux fois plus de temps à trouver un prix qui a été chargé par JavaScript.

Pour rendre votre contenu lisible :

* **Effectuez le rendu des pages importantes sur le serveur ou utilisez des pages statiques,** afin que le contenu soit présent dans HTML dès le départ.
* **Gardez le contenu clé visible sans connexion, sans mur de cookies ni interstitiel** devant.
* **Utilisez des en-têtes clairs et écrivez les prix et les dates sous forme de texte,** afin que les détails soient faciles à trouver.

## Comment aidez-vous les agents à utiliser vos boutons et formulaires ? {#interact}

Pour agir, les agents qui font fonctionner un navigateur lisent l’arborescence d’accessibilité de la page. Il s’agit de la structure que les lecteurs d’écran utilisent : le rôle de chaque élément, tel que le bouton ou la zone de texte, et son nom, tel que « Ajouter au panier ». Cela fait de l&#39;accessibilité le pari le plus sûr, et cela aide d&#39;abord les gens.

Les noms doivent correspondre à la fonction de chaque bouton. Lors du test du présentateur avec quatre agents personnels en novembre 2026, chaque agent a dû ajouter un produit au panier :

* **Noms permutés.** Lorsque le bouton Panier a été nommé « Ajouter à la liste de souhaits » et le bouton de liste de souhaits « Ajouter au panier », les agents ont cliqué sur la liste de souhaits en premier dans 5 des 10 exécutions. Les cinq ont toujours le produit dans le panier, mais sur un bouton Payer ou Supprimer, un mauvais clic ne peut pas être annulé.
* **Aucun nom.** Lorsque les boutons d’icône n’avaient aucun nom, les agents cliquaient d’abord sur la liste de souhaits dans 0 exécution sur 12.

C&#39;est un petit test, mais la leçon est claire : un mauvais nom peut être pire qu&#39;aucun nom. Mais un nom manquant n&#39;est pas la solution. Les agents peuvent deviner à partir d’une icône, mais les lecteurs d’écran ne le peuvent pas.

![Diagramme illustrant deux boutons d&#39;icône, un panier et un cœur, nommés de trois manières différentes dans la lecture des agents de code. Les noms ont changé : le bouton du panier est nommé Ajouter à la liste de souhaits et le bouton du cœur Ajouter au panier. Dans le test du présentateur, les agents ont cliqué sur la liste de souhaits en premier dans 5 exécutions sur 10. Aucun nom : aucun bouton n’a de nom et les agents ont cliqué sur la liste de souhaits en premier dans 0 sur 12 exécutions, mais les lecteurs d’écran ne peuvent pas deviner le nom d’un bouton à partir de son image. Noms qui correspondent : le bouton du panier est nommé Ajouter au panier et le bouton du cœur Ajouter à la liste de souhaits, qui fonctionne pour les agents et pour les lecteurs d’écran.](assets/how-to-optimize-websites-for-personal-ai-agents/fig-3-wrong-label.png){width="66%" align="center"}

*Un nom erroné peut induire un agent en erreur plus qu&#39;aucun nom, et seul un nom correspondant fonctionne également pour les lecteurs d&#39;écran.*

Trois autres obstacles peuvent se présenter :

* **Boutons réservés aux icônes.** Donnez à chaque bouton et à chaque lien un nom clair correspondant à sa fonction.
* **Pop-ups.** Dans la référence WebMCP du présentateur en octobre 2026, une bannière de cookie a bloqué Gemini. Éloignez les fenêtres contextuelles des boutons dont les agents ont besoin.
* **Forms sans libellés.** Les champs sans libellé visible laissent l’agent deviner ce qu’il doit saisir. Attribuez un libellé visible à chaque champ.

Gardez une limite en tête : les scores d’accessibilité vérifient les conditions préalables, et non les résultats. Un bon score indique que les bases sont en place, et non qu&#39;un agent peut terminer la tâche. Testez vos parcours clés avec de vrais agents.

## Par où commencer ? {#where-to-start}

1. **Vérifier l&#39;accès.** Assurez-vous que les agents peuvent accéder à votre site, sans blocs de réseau CDN, sans défis de robots ni contenu JavaScript uniquement.
1. **Tester les parcours clés.** Exécutez vos tâches les plus importantes avec de vrais agents et voyez où ils sont bloqués. Les correctifs d’accessibilité suppriment de nombreux bloqueurs.
1. **Expérimenter, puis mesurer.** Essayez ce qui n’est pas encore prouvé, comme les versions Markdown de vos pages, llms.txt ou WebMCP, et mesurez ce que chacune apporte.
1. **Suivre les agents.** Combinez les analyses, les fichiers agent uniquement et les journaux CDN. Aucun d&#39;eux ne voit tout seul.

Les agents changent rapidement, donc continuez à tester ce qui fonctionne sur votre site.

## Comment AEM Sites Optimizer peut-il vous aider ? {#how-sites-optimizer-helps}

AEM Sites Optimizer peut vous aider à effectuer plusieurs de ces étapes, depuis la résolution des problèmes d’accessibilité jusqu’au test de la préparation de votre site pour les agents personnels.

### Opportunité des problèmes d’accessibilité

L’opportunité [Problèmes d’accessibilité](https://experienceleague.adobe.com/en/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues) détecte des problèmes d’accessibilité sur votre site et les mappe tous aux directives d’accessibilité du contenu web (WCAG). Pour chaque problème, il affiche la directive, l’impact sur les utilisateurs, les éléments défaillants et leur emplacement sur la page, avec des suggestions générées par l’IA sous **Comment résoudre le problème**. Le déploiement automatique des correctifs nécessite Sites Optimizer Ultimate. Sinon, la **demande d’approbation** envoie à l’administrateur de votre site AEM un e-mail contenant les détails du correctif.

### Optimisation de l’agent personnel (version bêta)

L’optimisation de l’agent personnel est disponible en version bêta pour les clients de co-innovation. Il indique quels agents personnels visitent votre site et où ils échouent, note à quel point votre site est prêt en demandant à un véritable agent de tester vos tâches clés et suggère un correctif pour chaque problème détecté. L’onglet **Préparation** divise le score en plusieurs zones, comme celles couvertes par cet article : Accès, Lecture et Interaction, plus un score de **Test de l’agent**.

![Page d&#39;optimisation de l&#39;agent personnel dans AEM Sites Optimizer, sous l&#39;onglet Préparation, pour le site de démonstration frescopa.coffee, avec la mention Données d&#39;exemple. Un score de préparation de 51 sur 100 provient d&#39;un test réalisé par Muse avec 5 tâches le 12 novembre 2026. Le score est divisé en Accès 14,4 sur 25, Lecture 15,5 sur 25, Interaction 6,2 sur 25 et Test de l’agent 15 sur 25. Une note indique que Muse a terminé 2 des 5 tâches du dernier test, avec un lien vers 19 correctifs prioritaires.](assets/how-to-optimize-websites-for-personal-ai-agents/how-to-optimize-websites-for-personal-ai-agents-01-pao-readiness.png){align="center"}

*Onglet Préparation dans Optimisation de l&#39;agent personnel (version bêta). frescopa.coffee est le site de démonstration d’Adobe. les chiffres sont des exemples de données. [Afficher la capture d’écran en taille réelle](assets/how-to-optimize-websites-for-personal-ai-agents/how-to-optimize-websites-for-personal-ai-agents-01-pao-readiness.png).*

Pour savoir à quel point votre propre site est prêt pour les agents personnels, exécutez la vérification gratuite [sur sitesoptimizer.live](https://sitesoptimizer.live/). Entrez votre domaine ; aucune connexion n&#39;est nécessaire.

## Questions fréquentes {#faq}

### Pouvez-vous laisser entrer des agents personnels sans laisser entrer tous les robots ?

Oui, si votre réseau CDN ou votre pare-feu peut vérifier qui pose la question. Comme certains agents utilisent un agent utilisateur de navigateur ordinaire, une règle basée sur l’agent utilisateur seul ne peut pas les isoler. Certains agents signent leurs demandes avec l’authentification de robots web, une signature que votre réseau CDN peut vérifier. OpenAI, par exemple, [documents](https://developers.openai.com/commerce/agent-access) indiquant que les requêtes du navigateur cloud de ChatGPT peuvent être signées et qu&#39;Akamai, Cloudflare, HUMAN et Vercel vérifient automatiquement ces signatures. Cloudflare vous permet également de [gérer le trafic d’IA par catégorie](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/) : recherche, agent et formation.

### Avez-vous besoin de llms.txt ou de WebMCP ?

Pas nécessairement. Ces deux méthodes valent la peine d’être testées, mais aucune n’a encore fait leurs preuves. [llms.txt](https://llmstxt.org/) est une proposition de fichier Markdown qui aide les agents à utiliser un site web. Elle suggère également de proposer des versions Markdown de vos pages. [WebMCP](https://webmachinelearning.github.io/webmcp/) est un brouillon d&#39;API JavaScript issu d&#39;un groupe communautaire W3C qui permet à un site Web d&#39;offrir ses fonctionnalités aux agents sous la forme d&#39;outils qu&#39;ils peuvent appeler. Traitez les deux comme des expériences : ajoutez-en une, puis mesurez les modifications.

## Documentation connexe {#related-documentation}

* [Commencer avec AEM Sites Optimizer](https://experienceleague.adobe.com/en/docs/experience-manager-sites-optimizer/content/documentation/basics)
* [Opportunité des problèmes d’accessibilité](https://experienceleague.adobe.com/en/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)
* [Web Content Accessibility Guidelines (WCAG) 2.1](https://www.w3.org/TR/WCAG21/)
* [Documentation OpenAI destinée aux développeurs : accès aux agents](https://developers.openai.com/commerce/agent-access)
* [Journal des modifications de Cloudflare : nouvelles options de gestion du trafic IA](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/)
* [La proposition llms.txt](https://llmstxt.org/)
* [Spécification de brouillon WebMCP](https://webmachinelearning.github.io/webmcp/)

## À propos de l’auteur

**Quentin Yacoub**, spécialiste SEO/GEO

Quentin Yacoub est un spécialiste du SEO et de la géolocalisation qui travaille en tant qu’expert avec l’équipe d’ingénieurs d’AEM Sites Optimizer.
