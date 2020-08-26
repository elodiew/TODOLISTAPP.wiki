Amélioration du code

Liste des différentes améliorations apportées au code de l'application :

1 [Correction des bugs](#Correction-des-bugs)
*  [controller.js - addItem() - Faute de frappe](#controller-js)
*  [store.js - save() - Création des ID](#store-js)

2 [Simplification du code](#simplification-code)
* [Suppression code inutile](#supp-code-inutile)
* [Boucle inutile](#boucle-inutile)
* * [controller.js - removeItem() #158](#remove-item)
* [Des conditions améliorées](#conditions-ameliorer)
* * [controller.js - addItem() #97](#add-item)
* * [store.js - find() #36](#find)


***

### Correction-des-bugs

### controller-js 
controller.js - addItem() - Faute de frappe.

Le premier bug corrigé correspondait à une faute de frappe sur le nom de la méthode addItem() (adddItem()). 

Ce bug empêchait tout simplement la création de nouvelles tâches.

    `Controller.prototype.adddItem = function (title) {
		var self = this;

		if (title.trim() === '') {
			return;
		}

		self.model.create(title, function () {
			self.view.render('clearNewTodo');
			self._filter(true);
		});
	};`

***

### store-js
store.js - save() - Création des ID

La création des ID n'est pas un bug mais pourrait le devenir car la façon de créer l'identifiant ne le rend pas unique. Et si deux identifiants étaient amenés à être identique, il y aurait un bug.

Pour corriger celà, il est possible d'utiliser une méthode basée sur la génération de date. On utilisera ici la méthode **Date.now()** qui renvoie le nombre de millisecondes écoulées depuis le 1er Janvier 1970. Cet identifiant est donc unique !

**Voici la méthode save, améliorée :**

    `save(updateData, callback, id) {
         var data = JSON.parse(localStorage[this._dbName]);
         var todos = data.todos;
         callback = callback || function() {};

    // Si un ID a été renseigné, trouver l'item et mettre à jour chaque propriété
    if (id) {
        for (var i = 0; i < todos.length; i++) {
            if (todos[i].id === id) {
                for (var key in updateData) {
                    todos[i][key] = updateData[key];
                }
                break;
            }
        }
        localStorage[this._dbName] = JSON.stringify(data);
        callback.call(this, todos);
    } else {
        // Assigner un ID
        updateData.id = Date.now();
        todos.push(updateData);
        localStorage[this._dbName] = JSON.stringify(data);
        callback.call(this, [updateData]);
    }
}`


*** 
### simplification-code

### supp-code-inutile
Suppression code inutile

Nous avons ici fait des améliorations au niveau de la synthaxe du code. Dans tous les cas, le projet fonctionne mais nos changements améliorent la qualité du code.

## Une boucle inutile
### boucle-inutile
L'amélioration ici a été de supprimer la boucle forEach qui servait simplement à afficher un console.log de l'élément supprimé.

Au lieu de ça, nous avons ajouté ce console.log directement dans la méthode remove du modèle. Grâce à cette amélioration, nous économisons une boucle et un traitement inutile.


***

### remove-item
controller.js - removeItem() #158

**Code initial :**


    `Controller.prototype.removeItem = function (id) {
        var self = this;
        var items;
        self.model.read(function(data) {
            items = data;
    });

    items.forEach(function(item) {
        if (item.id === id) {
            console.log("Element with ID: " + id + " has been removed.");
        }
    });

    self.model.remove(id, function () {
        self.view.render('removeItem', id);
    });

    self._filter();
};
`

**Code amélioré:**

    `removeItem(id) {
        var self = this;
        var items;
        self.model.read(function(data) {
          items = data;
    });

    self.model.remove(id, function() {
        self.view.render('removeItem', id);
        console.log('Element with ID: ' + id + ' has been removed.');
    });
    self._filter();
}`


***

## Conditions amélioré
### conditions-ameliorer

Les 5 cas suivant présentent une amélioration de la syntaxe du code. Au lieu d'utiliser une condition pour effectuer un simple return, nous allons utiliser une condition dans tous le code. C'est une manière plus logique de faire.

***

### add-item
controller.js - addItem() #97

**Code initial :**


    `Controller.prototype.adddItem = function (title) {
        var self = this;

    if (title.trim() === '') {
        return;
    }

     self.model.create(title, function () {
        self.view.render('clearNewTodo');
        self._filter(true);
    });
};`

**Code amélioré :**

    `addItem(title) {
        var self = this;

     if (title.trim() !== '') {
        self.model.create(title, function() {
            self.view.render('clearNewTodo');
            self._filter(true);
        });
    }
}`

***

### find
store.js - find() #36

**Code initial :**

    `Store.prototype.find = function (query, callback) {
        if (!callback) {
           return;
    }

     var todos = JSON.parse(localStorage[this._dbName]).todos;

     callback.call(this, todos.filter(function (todo) {
         for (var q in query) {
            if (query[q] !== todo[q]) {
                return false;
            }
        }
        return true;
    }));
};`

**Code amélioré :**

    `find(query, callback) {
        if (callback) {
            var todos = JSON.parse(localStorage[this._dbName]).todos;
            callback.call(
            this,
            todos.filter(function(todo) {
                for (var q in query) {
                    if (query[q] !== todo[q]) {
                        return false;
                    }
                }
                return true;
            })
        );
    }
}`
