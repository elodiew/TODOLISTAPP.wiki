Amélioration du code

Liste des différentes améliorations apportées au code de l'application :

1 [Correction des bugs](#correction-bug)
> [controller.js - addItem() - Faute de frappe](#controller-js)

## [Correction des bugs](#correction-bug)
## controller.js - addItem() - Faute de frappe.- 
[controller.js - addItem() - Faute de frappe](#controller-js)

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