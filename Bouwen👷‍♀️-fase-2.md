## Meer basisprincipes van JavaScript

`1. getElementById`
* Dit gebruikt de document-objectmethode `getElementById` om een HTML-element op te halen op basis van de ID die aan dat element is toegewezen. Het geselecteerde element wordt vervolgens opgeslagen in de variabele element.
`2. value`
* Het is een eigenschap van HTML inputvelden in JavaScript.
 Het haalt de ingevoerde waarde van een inputveld op. Dit is handig als je de ingevoerde tekst in een formulier wilt gebruiken. Het wordt gebruikt om de ingevoerde gegevens van gebruikers in formulieren te verkrijgen.


`3. trim`
* Het is een methode die werkt op JavaScript strings. De trim-methode wordt gebruikt om eventuele extra spaties aan het begin en einde van een string te verwijderen.
Het is handig om onbedoelde spaties rondom teksten van gebruikersinvoer te verwijderen.

`4. createElement`
* Het is een methode om nieuwe HTML elementen te maken, deze worden vervolgens opgeslagen in de aangegeven variabele. Het wordt gebruikt om nieuwe elementen te maken die later aan de pagina kunnen worden toegevoegd.


`5. appendChild`
* Het is een methode om een child element toe te voegen aan een parent element. Het voegt een nieuw element toe aan een bestaand element in de DOM. Het wordt gebruikt om elementen aan de pagina toe te voegen.

`6. textContent`
* Het is een eigenschap van een HTML-element in JavaScript. Met textContent kun je de tekstinhoud van een element instellen. 


## Stap 2: Het aanmaken van lijsten via de form-button?

### Scherm states resultaten

**Druk op de 'Maak lijst aan' knop**
<img width="800" alt="Schermafbeelding 2023-12-15 om 01 30 05" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/860c8b08-d4c1-48e2-822f-cf9f27b705e4">

**Formulier veschijnt met knop, voer lijstnaam in**

<img width="800" alt="Schermafbeelding 2023-12-15 om 01 31 37" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/4e91f424-4b10-47f8-94b6-d53098c83d7d">

**Submit tekst invoer door op de knop te drukken**

<img width="800" alt="Schermafbeelding 2023-12-15 om 01 32 45" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/ae20a9a6-b6a4-4c0d-9087-63e30c782ce6">\

**Lijst wordt aangemaakt in aside section**

<img width="800" alt="Schermafbeelding 2023-12-15 om 01 33 16" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/fea5a504-841e-4fe9-a735-8f0e0cd474f3">

## Code uitwerking fase 2 JavaScript

`Volledige code`

```JavaScript
 <script>
       // Stap 1: Selecteer de knop en het formulier met behulp van QuerySelectors

        const showFormButton = document.querySelector('.showFormButton');
        const listForm = document.querySelector('.listForm');
        const listButton = document.querySelector('.list-button');
        const listContainer = document.getElementById('listContainer');

        // Stap 2: Voeg een event listener toe aan de knop voor het 'click'-event

        showFormButton.addEventListener('click', function(){

        // Stap 3: Voer de functie uit wanneer de knop wordt geklikt
        // Deze functie schakelt de class 'hidden' van het formulier in en uit

            listForm.classList.toggle('hidden');
        });

       // Stap 4: Voeg een event listener toe aan de list-button voor het 'click'-event

    listButton.addEventListener('click', function () {

        // Stap 5: Voer de functie uit wanneer de list-button wordt geklikt
        // Haal de waarde op die in het inputveld is ingevoerd

        const listName = document.getElementById('listName').value.trim();

        // Controleer of de waarde niet leeg is voordat je een nieuwe lijst maakt

        if (listName) {

            // Maak een nieuw lijstitem aan

            const listItem = document.createElement('li');
            listItem.textContent = listName;

            // Voeg het nieuwe lijstitem toe aan de lijstcontainer

            listContainer.appendChild(listItem);

            // Wis het inputveld

            document.getElementById('listName').value = '';

            // Verberg het formulier weer door de class hidden toe te voegen

            listForm.classList.add('hidden');
        }
    });
</script> 

```
`Stapsgewijze uitwerking code`

### Stap 1: Selecteer HTML-elementen
```JavaScript
const showFormButton = document.querySelector('.showFormButton');
const listForm = document.querySelector('.listForm');
const listButton = document.querySelector('.list-button');
const listContainer = document.getElementById('listContainer');
```
*  **De `document.querySelector`** wordt gebruikt om HTML elementen te selecteren op basis van CSS selectors. In mijn code worden dus elementen geselecteerd met de .classes 'showFormButton', 'listForm', 'list-button', en het element met het #id 'listContainer'.

### Stap 2: Voeg een eventListener toe aan de 'listButton'

```JavaScript
listButton.addEventListener('click', function () {
```
*  *** listButton:** Het HTML element dat wordt geselecteerd met `document.querySelector`('.list-button').
*  **addEventListener('click', function(){: **Een` eventListener` wordt toegevoegd voor het` 'click'-event` op de listButton. Wanneer de knop dus wordt geklikt, wordt de functie uitgevoerd. 

### Stap 3: 
```JavaScript
 const listName = document.getElementById('listName').value.trim();

```

* **document.getElementById('listName'): ** Met de `getElementById` kun je HTML elementen selecteren aan de hand van hun ID. In dit geval wordt dus het inputveld geselecteerd met het id 'listName'.

*  ***const listName: ** Hier wordt de waarde opgehaald die de gebruiker heeft ingevoerd in het inputveld (.value) met het id 'listName'. 
*  **Het .trim()-gedeelte** zorgt ervoor dat eventuele extra spaties worden verwijderd, wat handig is als de gebruiker per ongeluk spaties heeft toegevoegd. 
* Dit wordt opgeslagen in de variabele listName.

### Stap 4: Nieuwe list item aanmaken
```JavaScript
            // Maak een nieuw lijstitem aan
            const listItem = document.createElement('li');
            listItem.textContent = listName;
```


*  **const listItem:**  We declareren een constante genaamd listItem om het nieuwe lijstitem op te slaan.
*  **document.createElement('li'): ** Er wordt een nieuw HTML-element aangemaakt voor de lijstitems met document.createElement('li'). Hier maken we een nieuw lijstitem _<li> _aan. 

*  **listItem.textContent = listName;:**  De ingevoerde waarde (listName) wordt toegevoegd aan het tekstinhoud van het nieuw aangemaakte lijstitem. Dit zorgt ervoor dat de tekst die de gebruiker heeft ingevoerd, wordt weergegeven in het lijstitem.

Dit nieuwe lijstitem wordt later toegevoegd aan de list-container die in de aside section zit om het visueel weer te geven.

### Stap 5: De nieuwe list item toevoegen aan de list-container
```JavaScript
 listContainer.appendChild(listItem);
 document.getElementById('listName').value = '';
```

*  **listContainer: ** Dit is het HTML-element _<ul>_ waarin de lijstitems worden weergegeven. Het wordt geselecteerd met document.getElementById('listContainer').

*  **appendChild(listItem):** Hiermee kun je een nieuw gemaakte html element, (listItem) aan het einde van de lijst met children van een ander element (listContainer) toevoegen.
*  **listItem:**  Dit is de nieuwe list item dat eerder is gemaakt met document.createElement('li').

Het voegt dus de nieuw gecreëerde list item toe aan de list container, wat betekent dat het item nu wordt weergegeven als een nieuw element in de lijst op de site. 
*  **document.getElementById('listName').value = '';:**  Maakt het inputveld weer leeg.

### Stap 6: Verander class van het formulier
```JavaScript
listForm.classList.add('hidden');
```

*  **listForm:** Dit is het HTML-formulier-element dat wordt geselecteerd door document.querySelector('.listForm').
*  **classList:** Een eigenschap van een element waarmee je toegang hebt tot de lijst met classes die aan het element zijn toegewezen.
*  **add('hidden'): ** Een methode van classList waarmee je een class aan het element kunt toevoegen. Hier wordt dus de class 'hidden' toegevoegd aan het formulier. Het formulier is dan dus niet meer zichtbaar als het niet actief is, door de hidden class kan je elementen verbergen.





