---
title: Qu’est-ce que le WebMCP ?
description: Découvrez comment WebMCP permet aux agents d’IA personnels d’utiliser directement les outils du site Web, en quoi il diffère de MCP et comment se préparer aux interactions pilotées par les agents.
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 418
last-substantial-update: 2026-12-04
jira: KT-23352
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '2141'
ht-degree: 0%
---
# Qu’est-ce que le WebMCP ?

Par **Quentin Yacoub**, spécialiste SEO/GEO

>[!VIDEO](https://video.tv.adobe.com/v/3509206/?captions=fre_fr&learn=on&enablevpops)

WebMCP est une norme web proposée qui permet à une page web de publier des outils que les agents personnels peuvent appeler directement, au lieu de
cliquer sur la page comme le ferait une personne. Il est en cours d&#39;incubation dans la communauté de machine learning Web du W3C
Le groupe et est toujours expérimental. Aujourd’hui, il fonctionne dans les navigateurs Chromium via des tests d’origine et dans le ChatGPT
Navigateur intégré de l’appli de bureau. Pour la plupart des sites, le meilleur endroit pour commencer est un site accessible et un outil en lecture seule
sur la recherche ou le filtre le plus utile. Dans AEM Sites Optimizer, le
L’opportunité [Intégration WebMCP](https://sitesoptimizer.live/opportunities/webmcp-integration), en version bêta, recommande
Les outils WebMCP pour les pages sur lesquelles les agents personnels sont les plus susceptibles d’arriver.

## Principaux points à retenir

* WebMCP permet à une page d’indiquer aux agents personnels les actions qu’elle propose, de sorte qu’un agent puisse appeler un outil au lieu de deviner son chemin
par le biais de l’interface .
* WebMCP s’exécute dans le navigateur du visiteur et complète MCP, qui connecte les plateformes d’IA à vos serveurs.
* Les outils en lecture seule constituent le point de départ le plus sûr. Tout outil qui modifie quelque chose doit demander à la personne de confirmer.
* WebMCP est expérimental et le support est Chromium en premier, donc un site accessible est encore plus important.

## Pourquoi les agents personnels ont-ils des difficultés avec les sites web aujourd&#39;hui ?

Les agents personnels ne se contentent plus de répondre aux questions. Ils recherchent, comparent les produits et réservent des choses pour les personnes qui les utilisent,
sur des sites web conçus pour les yeux humains. Pour utiliser une page, un agent consulte généralement des captures d’écran et lit la page
Le code ou lit l’arborescence d’accessibilité, la version structurée de la page que les lecteurs d’écran utilisent. Cela fonctionne ensuite
Le contrôle à utiliser clique, fait défiler, vérifie à nouveau la page et se répète.

Chacune de ces étapes prend du temps et coûte de l&#39;argent, et chacune est une chance de se tromper. Une erreur de lecture
un filtre ou un menu masqué peut suffire à faire échouer l&#39;ensemble de la tâche.

## Qu’est-ce que le WebMCP ?

WebMCP permet à une page web de publier des outils que les agents personnels peuvent appeler directement. Un outil est une fonction que le site connaît déjà
comment exécuter, telle qu’une recherche de produit, décrite d’une manière qu’un modèle d’IA peut comprendre.

WebMCP est une norme proposée et non une norme terminée. Le groupe de la communauté de machine learning du W3C l’incube en tant que
un standard web ouvert. En pratique, il permet à votre interface de fonctionner comme une API pour les agents personnels sans que vous ayez à créer et
conservez-en un distinct.

## Qu’est-ce qui change lorsqu’une page propose un outil ?

Prenons l&#39;exemple d&#39;un agent personnel qui achète des chaussures de course de taille 42 et de moins de 120 $.

| Sans WebMCP | Avec WebMCP |
|---|---|
| L’agent personnel charge la page, trouve les filtres, clique sur une taille, puis sur un prix, fait défiler les résultats et vérifie à nouveau la page. | La page indique à l&#39;agent qu&#39;elle dispose d&#39;un outil appelé `search_products`. L&#39;agent l&#39;appelle une fois avec une requête, une taille et un prix maximum. |
| Chaque étape dépend de l’agent personnel qui interprète une interface créée pour les personnes. | L&#39;agent récupère des résultats structurés : noms de produits, prix et stock. |

La tâche est la même. La différence est que l&#39;agent personnel demande au site exactement ce dont il a besoin au lieu de travailler
dans la page, un clic à la fois.

## Que dit un outil WebMCP à un agent personnel ?

Un outil WebMCP fournit à l’agent personnel trois types d’informations :

* **Un nom et une description.** La description est écrite pour un modèle, et non pour une personne. Ça marche comme un méta
Description pour l’IA : l’agent personnel la lit pour décider si l’outil correspond à la tâche.
* **Paramètres.** Une définition structurée de ce que l’agent personnel peut demander, telle qu’une requête de recherche, une taille ou un maximum
prix.
* **Conseils de sécurité.** Un outil peut déclarer qu’il lit uniquement les données, de sorte que les agents personnels peuvent l’appeler sans demander à la personne
d&#39;abord. Un outil qui livre, achète ou envoie quelque chose doit être marqué comme consécutif et demander à la personne de confirmer.
Les agents traitent ces indications comme des allégations faites par le site, et non comme des preuves, et ils appliquent toujours leur propre confirmation
règles.

Les développeurs déclarent des outils dans JavaScript. Chrome prend également en charge une option déclarative qui transforme un formulaire HTML existant
dans un outil ; l’explicateur du W3C décrit toujours cette approche basée sur les formulaires comme étant en cours d’exploration.

## En quoi WebMCP est-il différent de MCP ?

MCP, le protocole de contexte de modèle, connecte une plateforme d’IA au serveur principal d’un service. WebMCP intègre des outils à la page web
elle-même.

| | MCP | WebMCP |
|---|---|---|
| Emplacement où il s’exécute | Sur vos serveurs, connectés à une plateforme d’IA | Dans votre page web, dans le navigateur du visiteur |
| Ce qu’il réutilise | Une intégration distincte que vous créez et gérez | Le code que votre site exécute déjà |
| Connexion et état utilisateur | Géré par l’intégration elle-même | La session dans laquelle le visiteur est déjà connecté |
| Ce que la personne voit | Une conversation avec l’application IA | Page mise à jour pendant le fonctionnement de l’agent personnel |

Les deux ne sont pas rivaux. WebMCP est conçu pour compléter MCP, et non pour le remplacer. En outre, un site peut prendre en charge les deux.

## Dans quel cas peut-on utiliser WebMCP ?

Il est utile de penser dans deux directions : de la lecture des données à l&#39;action, et de simple à complexe.

| Niveau | Exemples | Exemple d’outil | Ce qu’il faut |
|---|---|---|---|
| Commencer ici : recherche de contenu | Blog, site d’actualités, documents d’aide | `search_news(query)` | Lecture seule. Un index statique de votre contenu peut suffire. |
| Actions légères | Formulaire de lead ou de contact, demande de devis | `request_quote(name, email, need)` | Envoie des informations mais pas d’achat ni de réservation. |
| Données actives | Recherche de produits avec filtres, niveaux de stock, dates d’ouverture | `search_products(query, size, maxPrice)` | En lecture seule, mais a besoin de vos API actives. |
| Flux à enjeux élevés | Panier, réservation, actions de compte, passage en caisse | `checkout(cartId)` | Une session de connexion et une confirmation explicite. Le paiement est souvent rendu à la personne ou à un protocole commercial dédié. |

Plus vous passez aux actions, aux utilisateurs connectés et au paiement, plus un outil a besoin d’attention.

## Dans quelle mesure WebMCP aide-t-il les agents personnels ?

L’équipe de Adobe Experience Manager (AEM) Forms a effectué un test comparatif en octobre 2026 sur un échantillon d’avantages
application. Par rapport aux clics et à la saisie à l’aide d’un script, la saisie du formulaire via les outils WebMCP prend :

* **85 % de temps d’exécution en moins :** une médiane de 4,25 secondes au lieu de 28,09 secondes.
* **71 % d&#39;étapes en moins :** 5 interactions au lieu de 17.

Le test a couvert 6 scénarios avec 3 exécutions chacun, a utilisé des données synthétiques et a exclu le temps passé par un modèle à réfléchir. It
est un exemple de formulaire dans un test contrôlé, et non une mesure de résultats sur un site actif. Il indique la direction : a
un outil structuré est plus facile à utiliser pour un agent personnel qu’une page créée pour les yeux humains.

## Où en est WebMCP aujourd’hui ?

WebMCP est passé d’une proposition à une utilisation réelle en environ un an :

* **Août 2025 :** ingénieurs de Microsoft et Google publient le premier explicateur WebMCP.
* **Septembre 2025:** le groupe de la communauté de machine learning web W3C ajoute WebMCP à sa charte, afin qu’il puisse développer en tant que
norme web ouverte.
* **25 août 2026:** OpenAI annonce la prise en charge de WebMCP dans l’application de bureau ChatGPT.

Assistance depuis novembre 2026 :

| Navigateur ou agent personnel | Statut |
|---|---|
| Google Chrome | Essai d&#39;origine de Chrome 149. Les développeurs et développeuses peuvent également activer WebMCP localement avec un indicateur Chrome. |
| Microsoft Edge | Essai d’origine à partir d’Edge 150. |
| Application de bureau ChatGPT | Dans le navigateur intégré de l’application, ChatGPT Work et Codex peuvent découvrir et utiliser les outils WebMCP d’une page, qu’OpenAI appelle des outils de site. |
| Firefox | La [position](https://github.com/mozilla/standards-positions/issues/1412) de Mozilla est neutre. |
| Safari | WebKit [s&#39;oppose](https://github.com/WebKit/standards-positions/issues/670) à la proposition. |

## À quoi devez-vous penser avant d’adopter WebMCP ?

* **WebMCP est expérimental.** Le brouillon de spécification est toujours en cours de révision et l’API peut de nouveau être modifiée.
* **La prise en charge est limitée.** Aujourd&#39;hui, il fonctionne principalement dans les navigateurs Chromium et dans l&#39;application de bureau ChatGPT intégrée
navigateur.
* **Il s&#39;agit d&#39;un protocole parmi plusieurs.** Les agents personnels utilisent également MCP, le protocole de Commerce universel (UCP) et l&#39;agent
Protocole de Commerce (ACP), et on ne sait pas encore sur quels agents se fonderont le plus.
* **Les actions nécessitent des soins.** Les outils qui touchent les paniers, les réservations ou les comptes ont besoin de sessions de connexion, d’étapes de confirmation et de
un examen approprié de la sécurité.
* **Les appels d&#39;outils ne s&#39;affichent pas comme tels dans les journaux de votre serveur.** Un outil s’exécute dans le navigateur du visiteur. Votre serveur peut voir
les requêtes qu’un outil effectue à vos API, mais rien ne les marque comme un appel d’outil d’agent personnel. Pour mesurer l’utilisation, enregistrez chaque élément
appeler en tant qu’événement analytics.
* **L&#39;accessibilité vient en premier.** La plupart des agents personnels parcourent toujours les pages de la même manière que les gens. WebMCP est un bonus en plus d&#39;un
un site solide et accessible, qui ne remplace pas un autre site.

## Par où commencer ?

1. **Rendez votre site facile à lire pour les agents personnels.** Des pages propres et accessibles sont la base sur laquelle repose chaque agent.
avec ou sans WebMCP. [Exécutez une vérification gratuite](https://sitesoptimizer.live/agent-ready) de la capacité des agents à atteindre
et lisez votre site.
1. **Pilotez un outil en lecture seule** sur votre recherche ou filtre le plus utile. Le risque est faible et vous apprendrez rapidement
si des agents personnels l’utilisent.
1. **Mesurez l&#39;activité de l&#39;agent personnel,** y compris les appels d&#39;outils, afin que vous puissiez voir ce qui fonctionne.

## Comment AEM Sites Optimizer peut-il vous aider ?

[AEM Sites Optimizer](https://sitesoptimizer.live/) offre deux possibilités de version bêta pour les deux manières dont les Personal Agents utilisent vos pages :
appel des outils et lecture de l’arborescence d’accessibilité. Les pages qui offrent les deux sont les seules que chaque agent peut utiliser de manière fiable.
Sites Optimizer les traite donc comme une seule tâche.

### Intégration de WebMCP (version bêta)

L’opportunité d’intégration WebMCP recommande des outils WebMCP pour les pages sur lesquelles les agents personnels sont les plus susceptibles d’atterrir, les groupes
les envoient dans des flux et indiquent les pages qui les enregistrent déjà. Vous pouvez prévisualiser les outils recommandés sur votre propre site
avant de les déployer. Les outils sont hébergés pour vous : pour les publier, vous ajoutez une balise de script à chaque page, en général
une fois dans votre modèle de tête partagé. [En savoir plus sur l&#39;intégration WebMCP](https://sitesoptimizer.live/opportunities/webmcp-integration)

### Accessibilité orientée agent (version bêta)

De nombreux agents personnels s’appuient sur l’arborescence d’accessibilité pour comprendre une page. Vérifications d’opportunité d’accessibilité centrées sur l’agent
indique si cette arborescence est lisible sur vos pages, de sorte qu’un agent puisse nommer, rechercher et agir sur vos éléments. Y remédier est utile
chaque agent, y compris ceux qui ne peuvent pas appeler les outils WebMCP.
[En savoir plus sur l’accessibilité centrée sur l’agent](https://sitesoptimizer.live/opportunities/agent-centric-accessibility)

Sites Optimizer dispose également d’un nouvel onglet, en version bêta pour les clients de co-innovation, qui affiche le trafic d’agent personnel vers votre
, afin que vous puissiez mesurer le résultat.

## Questions fréquentes

### WebMCP aide-t-il à l’optimisation du moteur de recherche ou à la visibilité Recherche optimisée par l&#39;IA ?

Pas directement. Ni l’explicateur du W3C ni la documentation de Chrome ne présentent le WebMCP comme un signal de classement ou de citation.
WebMCP aide un agent personnel à effectuer une tâche sur une page qu’il a déjà atteinte. Être trouvé dépend toujours de crawlable,
du contenu accessible et les principes de base de l’optimisation du moteur de recherche (SEO).

### Pouvez-vous tester WebMCP sans affecter les visiteurs ?

Oui. Dans Chrome, l’indicateur `chrome://flags/#enable-webmcp-testing` active uniquement WebMCP dans votre propre navigateur. Vous pouvez ainsi :
essayez d’abord un outil localement. L’équipe Chrome propose également des extensions de test, telles que Model Context Tool Inspector,
qui vous permet d’essayer les outils d’une page avec un agent personnel à l’aide d’invites en langage clair. Les visiteurs Chrome obtiennent uniquement le WebMCP.
après avoir enregistré votre site pour l’essai d’origine et ajouté son jeton à vos pages.

### Un outil WebMCP change-t-il quelque chose pour les visiteurs humains ?

Non. L’enregistrement d’un outil ne modifie pas la page que les personnes voient. Dans les navigateurs ne prenant pas en charge WebMCP, un script d’enregistrement
qui vérifie l’API ne fait tout simplement rien. L’interface humaine reste la principale manière d’utiliser le site et les outils
travaillez avec lui pour les agents personnels.

### Un site de contenu a-t-il besoin de WebMCP ?

Pas nécessairement. La recherche de contenu est le point de départ le plus facile et un index statique de vos articles peut suffire.
Les gains les plus importants concernent les sites à forte intensité d’action, tels que le commerce électronique, la réservation de voyages, les tableaux de bord logiciels et les sites complexes
les formulaires, où un outil permet à un agent personnel d’économiser de nombreuses étapes et d’éviter des erreurs coûteuses. Pour tout site, l’accessibilité vient en premier.

## Documentation connexe

* [Explorateur WebMCP, W3C Web Machine Learning Community Group](https://github.com/webmachinelearning/webmcp)
* [WebMCP, Chrome pour les développeurs](https://developer.chrome.com/docs/ai/webmcp)
* [Outils de site, ChatGPT Apprendre](https://learn.chatgpt.com/docs/webmcp)
* [Opportunité relative aux problèmes d’accessibilité, AEM Sites Optimizer](https://experienceleague.adobe.com/fr/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)

## À propos de l’auteur

**Quentin Yacoub**, spécialiste SEO/GEO chez Adobe

Quentin a commencé dans le SEO en 2021. Il crée des outils qui optimisent les performances organiques sur la recherche traditionnelle avec AEM
Sites Optimizer et découverte pilotée par l’IA avec Adobe Brand Visibility.

[Se connecter sur LinkedIn](https://www.linkedin.com/in/quentin-yacoub-seo-geo-specialist/)
