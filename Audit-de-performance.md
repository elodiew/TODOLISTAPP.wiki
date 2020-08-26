# Audit de performance todolistme.net vs. todolistapp

Nous allons présenter dans cette partie un comparatif de performance entre l'application **todolistme.net** et notre application, **todolistapp.**

Pour plus de fidélité au niveau des tests de performance, nous avons hébergé notre application sur un serveur en ligne (hébergeur 1&1 Ionos).

### Explication du test de performance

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

![TODOLISTME AVEC PUB](https://avisrestaurant.elodie-devgirl.com/img/audit_img/todolistme.net-AVEC-PUB.png)


***

### todolistme.net

**Sans la publicité**

![TODOLISTME SANS PUB](https://avisrestaurant.elodie-devgirl.com/img/audit_img/todolistme.net-SANS-PUB.png)


***
### TODOLIST

**Notre application**

Par défaut, notre application ne charge pas de publicité.


![TODOLIST](https://avisrestaurant.elodie-devgirl.com/img/audit_img/TODOLIST.png)

***

## Relevés de performance avec l'outil "Audit" de Chrome Dev Tools

Pour visualiser les résultats des tests de performance réalisés par Google, vous pouvez suivre les liens suivants :

[todolistme.net (avec pub)](https://avisrestaurant.elodie-devgirl.com/audit/todolistme.net-AVEC-PUB)

[todolistme.net (sans pub)](https://avisrestaurant.elodie-devgirl.com/audit/todolistme.net-SANS-PUB)

[TODOLIST APP](https://avisrestaurant.elodie-devgirl.com/audit/Todolist.html)