## afficher un message  lors d'une recherche dans un Input

* creer DIV  en html pour l input: 
```<section id="search">
			<div class="loupe">
				<input type="text" id="inputSearch" placeholder="Rechercher une recette" />
				<img src="" class="glass" alt="loupe" />
			</div>
		</section>
```
![wiki 1](https://user-images.githubusercontent.com/65178813/187643202-5d345e19-c6cc-4807-afc5-17a3ffd29d18.png)

* creer DIV en html pour le message d'alerte:

```<section id="resultSort" class="alertMessage">
		<div class="msg" id="sortMsg"></div>
		<i class="far fa-times-circle"></i>
	</section>
```

![wiki2](https://user-images.githubusercontent.com/65178813/187643743-de90eec3-c577-408a-9b7b-746f352a4239.png)

* faire le css pour les 2 ,  input et  message alert : exemple : 

```.glass {
  width: 31px;
  height: 31px;
  position: relative;
  top: 32%;
  z-index: 5;
  margin-right: 0.8rem;
  background-color: transparent;
}

#inputSearch {
  display: flex;
  width: 76.5rem;
  align-content: center;
  background-color: var(--downCard);
  border: none;
  padding-left: 0.4rem;
}

.loupe {
  background-color: var(--downCard);
  border: none;
  font-weight: 100;
}

```

* faire le javascript : exepmle 
```
class AlertMessage {
	refresh(searchResult) {
		const quantitySearch = searchResult.length;
		const alertMessage = document.getElementById('sortMsg');
		//console.log(quantitySearch);
		if (quantitySearch === 0) {
			alertMessage.innerHTML = 'Aucune recette! Merci de refaire une recherche';
		} else {
			alertMessage.innerHTML = ` il y a ${quantitySearch}  recette${
				quantitySearch > 1 ? 's' : ''
			} pour votre recherche.`;
		}
	}
}

export default AlertMessage;
```
* appeler la class : et faire apparaitre  les messages : 
```
addEventFilteredSearchList() {
		const searchInput = document.getElementById('inputSearch');
		const closePopup = document.querySelector('.fa-times-circle');
		closePopup.addEventListener('click', () => {
			document.getElementById('resultSort').classList.remove('showInput');
		});

		searchInput.oninput = () => {
			const input = searchInput.value;
			// Si plus grand  que 1 caractere
			if (input.length >= 1) {
				const resultat = recipes.filter((recipe) =>
					recipe.name.toLocaleLowerCase().includes(input.toLocaleLowerCase())
				);
				new CardRecipeBuilder().refreshCardSection(resultat);
				new AlertMessage().refresh(resultat);
				// alerte s 'affiche 
				document.getElementById('resultSort').classList.add('showInput');
			} else {
				// alerte se ferme 
				document.getElementById('resultSort').classList.remove('showInput');
			}
		};
```
* `NE PAS Oublier en CSS  de creer la class .shortInput  qui sert à afficher 👍🏼 
```
#resultSort {
  **display: none;**
  justify-content: space-between;
  align-items: center;
  border: none;
  background-color: var(--downCard);
  width: 47.5rem;
  margin: auto;
  padding: 1rem;
  border-radius: 0.25rem;
  overflow: hidden;
  font-size: 1.1rem;
  color: red

.showInput {
  display: flex ;
}

.fa-times-circle {
  cursor: pointer;
}
```
![wiki info arlert message](https://user-images.githubusercontent.com/65178813/187647153-916d6da9-e4bb-41f3-bf43-2ba750267780.png)
