---
title: 'Qu''est-ce que Poppy : le protocole de l''agent personnel ?'
description: Découvrez comment Poppy aide les entreprises à travailler avec des agents d’IA personnels, comment les clients contrôlent l’accès et comment démarrer.
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 205
last-substantial-update: 2026-12-04
jira: KT-23351
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '2028'
ht-degree: 0%
---
# Qu&#39;est-ce que Poppy : le protocole de l&#39;agent personnel ?

Par **Quentin Yacoub**, spécialiste SEO/GEO

>[!VIDEO](https://video.tv.adobe.com/v/3509196/?captions=fre_fr&learn=on&enablevpops){transcript=true}

Poppy, abréviation de Personal Agent Protocol, est un standard ouvert de Meta et de Sierra sur le fonctionnement d&#39;un agent personnel
avec une entreprise pour le compte d&#39;une personne. Une entreprise publie un fichier, poppy.json, à l’adresse `/.well-known/poppy.json`, pour :
indiquer aux agents qui il est et comment y accéder : par l’intermédiaire de son site web, de ses API ou de son serveur MCP (Model Context Protocol), ou
son propre agent. La version 1.0 est sortie le 13 novembre 2026, et l’agent personnel de Meta, Muse, est le premier à la prendre en charge
c&#39;est ça. Une première étape judicieuse consiste à utiliser un fichier Poppy qui pointe les agents vers un outil de recherche en lecture seule, afin que vous appreniez ce qu&#39;ils demandent.
Dans AEM Sites Optimizer, [Optimisation De L&#39;Agent Personnel](https://sitesoptimizer.live/opportunities/personal-agent-optimization),
dans la version bêta, montre comment les Personal Agents expérimentent votre site.

## Principaux points à retenir

* Poppy donne aux entreprises le choix entre bloquer les agents personnels et leur permettre d&#39;agir en tant que client avec plein
accès.
* Il commence par un fichier à `/.well-known/poppy.json` qui indique aux agents personnels comment ils peuvent vous joindre : votre site web, votre
API ou serveur MCP, ou votre propre agent.
* Lorsqu’une tâche a besoin du compte du client, ce dernier se connecte sur votre propre page et choisit ce que son agent personnel peut faire
faire.
* Muse est le premier agent personnel à soutenir Poppy. Commencez par écouter : pointez les agents vers un seul outil en lecture seule et
enregistre ce qu&#39;ils demandent.

## Qu&#39;est-ce que Poppy ?

Un agent personnel est un agent d’IA qui agit pour une personne. Il effectue des recherches, des comparaisons, des livres et achète pour leur compte, et
bon nombre de ces tâches se terminent dans une entreprise. Poppy, le protocole de l&#39;agent personnel, est un standard ouvert pour la façon dont un
l&#39;agent travaille avec une entreprise pour le compte de cette personne : comment il trouve ce que l&#39;entreprise offre, comment le client signe
dans et le chemin d’accès utilisé par l’agent pour terminer la tâche.

Meta et Sierra ont annoncé Poppy le 6 octobre 2026 et ont publié la version 1.0 le 13 novembre 2026. Muse, Meta
agent personnel, est le premier agent personnel à le soutenir, et Poppy a été activé pour tous ceux qui utilisent Muse depuis
13 novembre. Lors de mes tests, Muse a demandé le fichier Poppy lors de sa navigation sur un site avec son navigateur. Il n&#39;a pas demandé
il l’a lue lorsqu’il a uniquement récupéré une page.

## Pourquoi le pavot est-il important ?

Jusqu&#39;à présent, c&#39;était tout ou rien. Une entreprise bloque les agents personnels ou les laisse se connecter en tant que client et effectuer les opérations suivantes :
tout ce que le client peut faire. Comme les agents font plus, les deux parties gaspillent des efforts : les entreprises essaient de détecter les agents, et les agents
essayez d’éviter d’être détecté.

Poppy ajoute les étapes entre les deux. Voici à quoi ils pourraient ressembler pour une boutique en ligne :

| Niveau | Ce que l’agent personnel peut faire (par exemple dans une boutique) |
|---|---|
| Bloquée | Rien : aucun agent personnel autorisé |
| Tout agent personnel | Rechercher des produits et poser des questions |
| Après la connexion | Afficher les commandes du client |
| Avec l&#39;accord du client | Passer commande |
| Accès complet | Agir en tant que client |

Grâce à ces étapes, une entreprise peut :

* **Reconnaître les vrais clients.** De nombreuses entreprises ne peuvent pas facilement dire à un agent personnel agissant pour un client réel de
des robots indésirables, donc ils bloquent les deux. Poppy vous permet d&#39;identifier les agents personnels qui utilisent le protocole et de les laisser passer.
* **Guidez chaque tâche.** Au lieu de laisser un agent personnel apprendre par tâtonnement, vous pouvez le diriger vers le chemin qui
fonctionne mieux pour chaque tâche : une page, une API ou votre propre agent.
* **Voir toute la visite.** Les visites de site Web, les appels d&#39;API et les conversations avec votre agent personnel sont connectés en une seule session,
donc vous voyez toute l&#39;interaction au lieu des pièces déconnectées.

## À quoi ressemble un fichier Poppy ?

Un fichier Poppy est un fichier JSON à une adresse fixe sur votre domaine, `https://your-domain/.well-known/poppy.json`, servi
via HTTPS. Il indique aux agents personnels qui vous êtes et comment ils peuvent vous joindre : par l’intermédiaire de votre site web, de vos API ou de votre MCP
ou votre propre agent. Les agents la recherchent à cette adresse, de sorte qu’aucune page ne doit faire de lien vers celle-ci.

### Exemple de fichier Poppy

Voici un exemple de boutique fictive proposant un serveur MCP en lecture seule :

```json
{
  "protocol_version": "1.0",
  "organization": {
    "name": "Example Outdoors",
    "domain": "example.com"
  },
  "web": {},
  "apis": [{
    "type": "mcp",
    "url": "https://example.com/mcp",
    "description": "Search products, sizes and stock. Read-only."
  }]
}
```

### Ce que chaque champ indique à un agent personnel

| Champ | Ce qu&#39;il dit à un agent personnel |
|---|---|
| `protocol_version` | La version de Poppy du fichier suit : ici, 1.0. |
| `organization` | Votre nom et votre domaine Le domaine doit correspondre à l’hôte qui sert le fichier. |
| `web` | Votre site web. Laissé vide, cela signifie que les agents personnels le parcourent en tant que visiteurs déconnectés ordinaires. |
| `apis` | Chaque API que vous proposez, avec son type, son adresse et une brève description qui aide l’agent personnel à choisir la bonne. |

Un fichier peut également décrire votre propre agent personnel (`agent`) et les autorisations que les clients peuvent accorder lorsqu&#39;ils se connectent (`auth`),
et donnez une adresse où les agents trouvent les tâches que vous n&#39;offrez pas via Poppy, vos compétences et où envoyer vos commentaires
(`tasks`). Ils sont facultatifs, mais chaque fichier a besoin d’au moins un moyen de vous joindre : votre site web, une API ou votre agent.

## Comment la connexion fonctionne-t-elle avec Poppy ?

Un agent personnel peut commencer comme invité, ce qui peut être suffisant pour vérifier ce qui est en stock ou poser des questions sur une politique de retour.
Lorsqu&#39;une tâche a besoin du compte du client, par exemple pour vérifier une commande ou effectuer un achat, le client se connecte
sur votre propre page. Poppy utilise OAuth, une norme établie pour autoriser l’accès, de sorte que l’agent ne gère pas le
mot de passe du client dans ce flux.

Vous définissez les autorisations disponibles et les décrivez. Le ou la client(e) choisit ce qui lui sera accordé, par exemple en lecture seule ou
accès en écriture et peut modifier ou révoquer cet accès ultérieurement. Une question posée avant la connexion et une commande passée après
ils font partie de la même session, que l’agent personnel ait utilisé votre site web, vos API ou votre agent.

## Que s&#39;est-il passé quand j&#39;ai testé Poppy avec quatre agents personnels ?

Le 18 novembre 2026, j&#39;ai testé Poppy sur une boutique de démonstration sur mon propre site. Son fichier Poppy offrait les API de la boutique, notamment :
un serveur MCP et la connexion du client. Quatre agents personnels ont reçu la même demande : acheter une tuque rouge. La requête n’a jamais
J&#39;ai mentionné Poppy.

| Agent personnel | Vous avez utilisé le fichier Poppy ? | Comment il a fait ses achats |
|---|---|---|
| Muse | Oui | Le fichier a été trouvé seul, a utilisé le serveur MCP de la boutique et a demandé au client de se connecter via Poppy |
| Points | Non | Site web uniquement |
| Gémeaux | Non | Site web uniquement |
| Grok Bot | Non | Site web uniquement |

Uniquement Muse utilisait Poppy. Voici ce qu’il a fait :

1. **Lisez le fichier Poppy seul,** sans lien d&#39;aucune page.
1. **Création du panier et du passage en caisse** via le serveur MCP de l’atelier.
1. **A demandé au client de se connecter** sur la page de la boutique, car la commande nécessitait son compte.
1. **Un écran d&#39;autorisation s&#39;affiche dans les mots du fichier.** L&#39;accès qu&#39;il demandait était décrit exactement comme le magasin
il l&#39;a écrit dans son dossier Poppy.
1. **Passé la commande via MCP,** avec le client approuvant chaque étape.

L’étape 4 offre une leçon pratique : écrivez les descriptions de vos autorisations pour les clients, et non pour les développeurs, car il s’agit d’un agent personnel
peut leur montrer mot pour mot.

Par exemple, une boutique fictive peut décrire `orders:read` comme « Voir vos commandes et vos livraisons » et `orders:write` comme « Acheter des articles et commencer les retours ». Un agent peut afficher ces mêmes descriptions sur son écran d’autorisations.

Il s’agissait d’une boutique de démonstration un jour, avec quelques exécutions par agent personnel. Un compte test a joué le client : il a approuvé chacun d’eux
exécuter l’étape et se connecter lorsque vous y êtes invité. Les résultats varient selon les exécutions et les agents changent rapidement. Le test montre ce que Muse pourrait
Faire avec un fichier Poppy, pas comment chaque visite se passera.

## Par où commencer ?

Commencez par écouter : découvrez ce que les agents personnels demandent avant d’en créer d’autres.

1. **Publiez un fichier Poppy** sur `/.well-known/poppy.json`, afin que les agents personnels ne reçoivent plus de 404.
1. **Proposez un outil en lecture seule**, tel que votre recherche de site sur un serveur MCP, et répertoriez-le dans le fichier .
1. **Enregistrez les demandes des agents personnels et envoyez-les sur votre site Web.** Un agent tel que Muse envoie la demande du client
à votre outil en termes simples, par exemple « Trouvez une veste imperméable de moins de 200 $ ». conserver une trace de chaque demande, et
répondez avec des liens vers les bonnes pages afin que l&#39;agent continue sur votre site web. Vous découvrez ce que les clients veulent avant
ils atteignent vos pages.
1. **Ajoutez des compétences pour vos tâches clés.** Une compétence explique comment terminer une tâche avec vos API : ce qui est nécessaire en premier,
l’ordre des appels et la manière de gérer les résultats communs.
1. **Testez avec de vrais agents personnels,** et vérifiez votre configuration avec le programme de validation dans le kit de mise en œuvre Poppy. Les agents sont
changeant rapidement, continuez à tester ce qui fonctionne sur votre site.

Pour savoir comment les agents personnels expérimentent votre site aujourd&#39;hui, [exécutez une vérification gratuite](https://sitesoptimizer.live/agent-ready)
de la façon dont ils peuvent l&#39;atteindre et le lire.

## Comment AEM peut-il vous aider ?

Adobe Experience Manager (AEM) peut vous aider à configurer Poppy de deux manières.

### Experience Hub (déploiement)

Dans Experience Hub, vous pouvez activer Poppy pour vos sites AEM. Adobe publie le fichier Poppy sur vos sites, enregistrements
ce que demandent les agents personnels et les envoie sur votre site web. Vos pages ne changent pas.

### AEM Sites Optimizer (bêta)

Dans [AEM Sites Optimizer](https://sitesoptimizer.live/), l’opportunité Pavot pour les agents d’IA personnels rédige vos brouillons
Fichier Poppy, une liste de tâches et une compétence par tâche. Les compétences sont écrites à partir d&#39;un agent personnel réel exécute sur vos tâches clés, et
vous passez en revue les brouillons avant de publier quoi que ce soit. Sites Optimizer vérifie également si votre site propose un Poppy valide
Le fichier , et si ce n’est pas le cas, vous indique pourquoi, par exemple un 404 ou une redirection vers votre page d’accueil. Ces fonctionnalités sont disponibles en version bêta, par exemple
clients de co-innovation.
[En savoir plus sur Poppy pour les agents IA personnels](https://sitesoptimizer.live/opportunities/poppy-for-personal-ai-agents)

## Questions fréquentes

### Poppy remplace-t-il MCP ou vos API ?

Non. Poppy pointe les agents personnels vers les API, le serveur MCP ou l&#39;agent que vous proposez, et ajoute ce qui se passe autour d&#39;eux : comment un agent
vous trouve, comment le client se connecte et ce que l’agent est autorisé à faire. La version 1.0 repose en grande partie sur les
, telles que MCP, OpenAPI et le protocole UCP (Universal Commerce Protocol), avec OAuth pour la connexion.

### Avez-vous besoin d&#39;une connexion client pour commencer ?

Non. Une configuration réservée au site Web peut commencer par le fichier Poppy seul, sans connexion du client. Vous pouvez ajouter des API, vous connecter et
votre propre agent personnel par étapes, en commençant par une tâche client et en en ajoutant d’autres au fil du temps.

### Comment vérifiez-vous que les agents personnels peuvent lire votre fichier Poppy ?

Commencez par ouvrir `https://your-domain/.well-known/poppy.json` dans un navigateur. Vous devriez obtenir le fichier JSON lui-même, et non
une page web et le domaine nommé dans le fichier doivent correspondre à l’hôte qui le sert, après toute redirection. Votre contenu
Le réseau de diffusion (CDN) peut traiter les agents personnels différemment de votre navigateur, assurez-vous donc qu&#39;il sert `/.well-known/` à
agents sans bloquer la requête ni la rediriger vers votre page d’accueil. Le kit de mise en œuvre Poppy comprend un
programme de validation qui agit comme un agent personnel de test et signale les exigences auxquelles votre configuration répond. Dans AEM Sites Optimizer :
La vérification du site Poppy signale également ces problèmes.

### Poppy contribue-t-il à l&#39;optimisation du référencement ou à la visibilité Recherche optimisée par l&#39;IA ?

Pas directement. La spécification du coquelicot et les annonces ne le présentent pas comme un signal de classement ou de citation. Poppy help
un agent personnel qui a déjà atteint votre site travaille avec vous. Être trouvé dépend toujours de crawlable, utile
le contenu et les principes de base de l’optimisation du moteur de recherche (SEO).

## Documentation connexe

* [Protocole de l&#39;agent personnel](https://personalagentprotocol.org/)
* [Spécification Personal Agent Protocol 1.0](https://personalagentprotocol.org/docs/1.0/spec)
* [Kit de mise en œuvre de l&#39;entreprise, protocole de l&#39;agent personnel](https://personalagentprotocol.org/kit/company)
* [Autres façons pour Muse de travailler avec les entreprises, Muse blog](https://muse.ai/blog/poppy-personal-agent-protocol)

## À propos de l’auteur

**Quentin Yacoub**, spécialiste SEO/GEO chez Adobe

Quentin a commencé dans le SEO en 2021. Il crée des outils qui optimisent les performances organiques sur la recherche traditionnelle avec AEM
Sites Optimizer et découverte pilotée par l’IA avec Adobe Brand Visibility.

[Se connecter sur LinkedIn](https://www.linkedin.com/in/quentin-yacoub-seo-geo-specialist/)
