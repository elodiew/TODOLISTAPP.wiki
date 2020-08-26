Amélioration du code

Liste des différentes améliorations apportées au code de l'application :
- [Correction des bugs](#)


## Correction des bugs
## controller.js - addItem() - Faute de frappe.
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