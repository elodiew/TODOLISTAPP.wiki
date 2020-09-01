# Audit de performance todolistme.net vs. todolistapp

Nous allons présenter dans cette partie un comparatif de performance entre l'application **todolistme.net** et notre application, **todolistapp.**

Pour plus de fidélité au niveau des tests de performance, nous avons hébergé notre application sur un serveur en ligne (hébergeur 1&1 Ionos).

A l'adresse suivante: [TODOLISTAPP](https://todolistapp.elodie-devgirl.com/)

### Explication du test de performance
**1 [Explication du test de performance](#explication-du-test-de-performance)**


Nous faisons 5 tests de performance identiques par site. Sur chaque donnée récoltée, nous ferons ensuite la moyenne des 5 tests afin d'avoir des résultats fiables sur lesquels nous appuyer.

Après chaque test de performance, chaque application est rechargée entièrement, y compris le cache de l'application.

Concernant l'application todolistme.net, nous avons aussi réalisé des tests avec et sans bloqueur de publicité. En effet, nous nous sommes rendu compte que les ressources transférées sur le site pour charger la publicité étaient assez important (chargement infini), ce qui impacte tous les facteurs de performances du site.

**Bonus :** relevés de performance avec l'outil "**Lighthouse**" de Google Dev Tools

Pour compléter nos données, nous avons aussi effectué un test sur chaque application (+ un avec bloqueur de pub pour todolistme.net) avec l'outil d'Audits de Chrome dev tools.

Grâce à ces données, nous allons pouvoir allez plus loin dans notre audit afin d'optimiser notre application.

Cet outil nous permet de réaliser un test encore plus fiable sur chaque application car il simule la même connexion entre les tests.

**Paramètres de l'audit google :**

- Throttling : Connexion 4G optimale

- Sur Desktop

- Performance / Best practices


***
## Résultats des relevés de performance

### todolistme.net

**Avec la publicité**

![TODOLISTME AVEC PUB](https://todolistapp.elodie-devgirl.com/img/audit_img/todolistme.net-AVEC-PUB.png)


***

### todolistme.net

**Sans la publicité**

![TODOLISTME SANS PUB](https://todolistapp.elodie-devgirl.com/img/audit_img/todolistme.net-SANS-PUB.png)


***
### TODOLIST

**Notre application**

Par défaut, notre application ne charge pas de publicité.


![TODOLIST](https://todolistapp.elodie-devgirl.com/img/audit_img/TODOLIST.png)

***

## Relevés de performance avec l'outil "Lighthouse" de Chrome Dev Tools

Pour visualiser les résultats des tests de performance réalisés par Google, vous pouvez suivre les liens suivants :

[todolistme.net (avec pub)](https://todolistapp.elodie-devgirl.com/audit/todolistme.net-AVEC-PUB)

[todolistme.net (sans pub)](https://todolistapp.elodie-devgirl.com/audit/todolistme.net-SANS-PUB)

[TODOLIST APP](https://todolistapp.elodie-devgirl.com/audit/Todolist.html)

[TODOLIST APP ( avec Webpack )](https://todolistapp.elodie-devgirl.com/audit/todolist-webpack)


***

### Conclusions

Nos résultats ainsi que les comptes rendu de l'outil "**Lighthouse**" de Google nous permettent de montrer que le site **todolistme.net** est beaucoup moins performant que notre application. Néanmoins, tous les résultats présentés ici sont à nuancer car la pub présente sur le site **todolistme.net** joue un rôle important sur la performance du site. Pour cela, nous avons réaliser deux tests sur le site **todolistme.net** : avec et sans pub (à l'aide d'un bloqueur de publicité).

**todolistme.net : pub vs sans pub**

Les résultats sont ici logiques : le chargement de la page est beaucoup plus rapide sur le site quand les pubs ne sont pas chargées.

Au niveau de nos résultats, nous avons observé que le chargement total des ressources étaient "infini" quand le site chargeait les pubs. Cela est du au fait que la publicité n'est pas bien optimisée.

Dans le cas d'une application légère comme la todolist, cela n'impacte pas forcément le chargement du DOM et de l'application. Néanmoins, sur une application complexe, cela peut s'avérer contraignant pour exécuter des requêtes en fonction du comportement des utilisateurs.

**todolistme.net (sans pub) vs. todolistapp**

Au vu de nos résultats, il était plus logique de comparer nos deux applications en bloquant la publicité sur **todolistme.net**, afin de se rapprocher au maximum du comportement actuel de notre application.

**Format des images:**

Le format des images n'est pas bon sur le site todolistme.net. Il faut faire attention à utiliser les bons formats d'image tel que PNG ou JPEG afin de bénéficier d'une meilleur compression des images, et donc d'optimiser le poids des ressources chargées.

**Traitements des sources js et css:**

D'une application à l'autre, les sources js et css pourraient être optimisées. Pour commencer, le javascript et le css ne sont pas minifiés. Lors du passage en production d'une application, il est essentiel de minifier les fichiers javascript et css afin d'optimiser, une nouvelle fois, le poids des ressources chargées.

Concrètement la minification d'un fichier permet de supprimer les espaces et les sauts de ligne entre les lignes de code et réduire la longueur des variables. Le code devient incompréhensible, c'est pour cela qu'il faut seulement le faire lorsqu'une application est entièrement fonctionnelle.

**HTTPS:**

Un point faible de l’application todolistme.net et qu’elle ne se charge pas dans un canal sécurisé comme le HTTPS. Il n’est pas forcément nécessaire de passer toutes les applications et sites en https, mais dans le cas ou on traite et enregistre des todos qui peuvent comporter des données sensibles (mot de passe, email etc…), il est nécessaires de charger les ressources sur un canal sécurisé.
Nous avons donc pour notre application effectuer un passage en HTTPS.
Mais également aussi pour être mieux référencé et positionné par l’algorithme de Google.
Cela évite aussi  d’avoir un label « non sécuriser » à l’affichage de notre site web.

**jQuery:**

La nouvelle version de jQuery, est actuellement la version 3.5.1
Sur l'application todolistme.net, la version de jQuery utilisé est obsolète et contient des failles de sécurité. C'est encore une fois contraignant par rapport à la gestion des données sensibles des utilisateurs.

Cela nous permet d'introduire dans cet audit le concept de gestion des paquets utilisé dans une application. Une fois en production, une application doit toujours être surveillée pour maintenir à jour les versions des librairies js ou css utilisées. C'est déjà le cas sur notre application, qui est construite avec la gestion des dépendances de NodeJS.

**Webpack, une amélioration ?**

Une amélioration possible de notre application serait d'utilisé Webpack, le gestionnaire de module qui nous permettrait de rectifier plusieurs choses sur l'application :

* Minifier le JS et le CSS
* Diminuer le nombre de requête dans le fichier index.html
* Pouvoir utiliser le lazyLoading qui permet de charger seulement le code quand on en a besoin (augmentation des performances)
* Avoir un système de cache plus efficace
* Lors du développement : avoir une gestion des erreurs plus efficaces (couplé à nos tests unitaires)
* Le code de l'application serait plus maintenable

Vous pouvez observer une version de l'application en Webpack [ICI](https://todolistapp.elodie-devgirl.com/) ainsi que le code optimisé
