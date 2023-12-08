### Bouwfase interactieve website

In de bouwfase van dit project maak ik kennis met de basisprincipes van JavaScript om vervolgens een interactieve functie aan mijn website toe te voegen. Een specifieke vaardigheid die ik ga ontwikkelen is het veranderen van een class op een HTML-element, wanneer een specifiek ander element, zoals een knop, wordt aangeklikt.

### Deze basisprincipes omvatten:
*   `QuerySelectors:`
Wat is het?:  Met deze methode kan je HTML-elementen selecteren op basis van hun ID, classes of andere attributen.
Hoe gebruik je het?: **document.querySelector('.classname')** selecteert het eerste element met de opgegeven class.

*  `Classlist:`
Wat us het? Het is een object waarmee je classes van een element gemakkelijk kunt beheren. Je kan hiermee; classes toevoegen, verwijderen of wijzigen.
Hoe gebruik je het?: **element.classList.add('newClass')** Dit voegt dus een class toe.

*  `AddEventListener:` 
Wat is het?: Het is een methode om een functie toe te voegen die wordt uitgevoerd wanneer een bepaalde gebeurtenis plaatsvindt. Zoals het klikken op een knop waarbij vervolgens functies worden uitgevoerd in reactie op die gebeurtenissen.
Hoe gebruik je het?: **element.addEventListener('click', function() { /* code */ })** Dit voegt een klikgebeurtenis toe.

### Toepassing in code
De code integreert de micro-interactie door een 'Maak Lijst Aan' knop toe te voegen. Wanneer gebruikers op de knop klikken, wordt het formulier met een invoerveld voor de lijstnaam getoond of verborgen (toggle) als het al zichtbaar is.

`Code snippet`

```HTML
 <!-- intro section -->
    <section class="intro">
        <div class="icon-container">
            <img id="lijsten-icon" src="assets/lijsten-icon.png" alt="lijsten-icon">
        </div>
        <h1>Mijn lijsten</h1>
        
        <button type="button" class="showFormButton"><h2>Maak lijst aan +</h2></button>
        <form class="listForm" id="listForm">
            <input type="text" id="listName">
        </form>
    </section>
   
    <script>
        const showFormButton = document.querySelector('.showFormButton');
        const listForm = document.querySelector('.listForm');

        showFormButton.addEventListener('click', function(){
            listForm.classList.toggle('hidden');
        });

    </script> 
```
`Uitwerking code`

**Stap 1** Ik gebruik de `document.querySelector` om de knop met de class _showFormButton_ en het formulier met de class _listForm_ te selecteren. Deze geselecteerde elementen worden dus toegewezen aan de variabelen `document.querySelector`  _showFormButton_.

**Stap 2** Ik voeg een `event listener` toe aan de knop (showFormButton) voor het 'click' evenement. Dit houdt in dat de functie die ik opgeef zal worden uitgevoerd zodra er op de knop wordt geklikt.

**Stap 3** De functie binnen de `event listener` schakelt de class _hidden_ van het formulier in en uit met behulp van de `classlist.toggle('hidden')`. Als het formulier de class _hidden_ heeft, wordt deze verwijderd. En als het formulier de class _hidden_ niet heeft, wordt deze toegevoegd. Hierdoor wordt het formulier dus zichtbaar of verborgen wanneer de knop wordt geklikt.

`Resultaat states`

`1.`

<img width="900" alt="Schermafbeelding 2023-12-08 om 02 30 20" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/29bd6474-769f-4fec-827d-14db11f49b57">

`2.`

<img width="900" alt="Schermafbeelding 2023-12-08 om 02 30 43" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/b37f3188-b9b7-4f19-bfbb-225a8e82c87c">

`3.`

<img width="900" alt="Schermafbeelding 2023-12-08 om 02 31 41" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/ee2b6ba7-a44f-4046-a2ca-44424f8e61fa">



