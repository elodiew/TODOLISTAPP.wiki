Amélioration du code

Liste des différentes améliorations apportées au code de l'application :
	•	Correction des bugs
	◦	controller.js - addItem() - Faute de frappe
	◦	store.js - save() - Création des ID
	•	Simplification du code
	◦	Suppression code inutile
	▪	Une boucle inutile
	▪	controller.js - removeItem() #157
	▪	Des conditions améliorées
	▪	controller.js - addItem() #86
	▪	store.js - find() #36
	▪	view.js - _elementComplete() #60
	▪	view.js - _editItem() #80
	▪	view.js - _editItemDone() #101
	◦	Refactorisation de la méthode bind()
	▪	view.js - bind() #214
	•	Passage du projet sous Webpack 4
