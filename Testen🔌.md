## User tests
### Maak een lijst met taken die je wil testen
De gebruiker moet lijsten aan kunnen maken om bewaarde huizen in te categoriseren. 

### Verander de taken in scenarios

Je hebt een account bij Funda omdat jij opzoek bent naar een huis.  Je oma is ook opzoek maar die is niet zo technisch ingesteld. Je wil ook op jouw account huizen voor haar bewaren maar alsnog onderscheid kunnen maken van jullie selecties.

**Volgende scenario** _Je bent pas getrouwd. Jij en je partner zoeken samen naar een huis. Jullie zijn beide druk met werken en willen tijdens werk elkaars overzicht zien van de huizen die jullie bewaren._

### Proeftest de scenario's
`Resultaten`
* Tester 1: Nog niet heel duidelijk dat je huizen bewaarde huizen kan toevoegen in de lijsten. Je ziet niet gelijk dat een lijst word toegevoegd in de aside section je moet eerst scrollen -> fixen
* Tester 2: Mist het geheel dus het concept is niet heel duidelijk, huizen toevoegen en lijst naam.
- duidelijker maken dat een lijst is gecreeerd, scrol functie toevoegen zodat als je een lijst aanmaakt je scrolt naar het overzicht. Of een pop up met lijst aangemaakt, zie hier. verder is micro interactie wel duidelijk. In de form label met lijst naam voor duidelijkheid.
* Tester 3: Overzicht is goed, functionaliteit duidelijk voor wat ik nu heb.
* Tester 4: Interactie duidelijk, hetzelfde als de rest. verder gaan om het duidelijker te maken huizen ook erin zetten.

## Zero state
De zero state verwijst naar de initiële staat waarin de gebruiker zich bevindt bij het eerste bezoek of wanneer er nog geen acties zijn ondernomen. In het geval van het aanmaken van lijsten op de funda website zou de zero state zich voordoen wanneer de gebruiker nog geen lijsten heeft aangemaakt.

De zero state van mijn website kan visueel worden weergegeven als de startpagina van 'Mijn lijsten' waarin nog geen aangemaakte lijsten zichtbaar zijn. Er is een lege staat met een uitnodiging die de gebruiker aanmoedigt om hun eerste lijst aan te maken door op de daarvoor bestemde knop te klikken.

Dit aspect van de zero state is van belang omdat het de gebruiker een duidelijk startpunt biedt en hen aanmoedigt om de actie te ondernemen, in dit geval dus het aanmaken van hun eerste lijst. 

<img width="800" alt="Schermafbeelding 2023-12-21 om 22 59 59" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/68f61437-cab6-435d-b3c8-e5a39c5d3161">


### Zero state testen
In de testfase van mijn interactieve website heb ik een zero state test uitgevoerd met een medestudent die geen voorkennis had over mijn opdrachtgever of de specifieke kenmerken van mijn website. Het doel van deze test was om realistischere feedback te verzamelen, waarbij de gebruiker geen voorkennis had en de interface intuïtief moest begrijpen.

Tijdens de test heb ik haar gevraagd om de volgende vragen te beantwoorden:

_Wat is je eerste indruk van de homepage?_

Hiermee wilde ik de initiële reactie peilen en beoordelen of de zero state een duidelijk startpunt bood.

_Kun je raden wat de knop "Maak lijst aan +" doet?_

Deze vraag was gericht op het beoordelen van de duidelijkheid van de micro-interactie. Het doel was om te begrijpen of de functionaliteit intuïtief was voor een nieuwe gebruiker.

Ik heb de volgende feedback ontvangen.


<img width="933" alt="Schermafbeelding 2023-12-21 om 23 08 14" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/2016c6b5-e157-4255-8f94-345865bcf0ab">

### Navigeren en labels

Navigatie en labels zijn belangrijk tijdens het bouwen van je website. Ze zijn essentieel om gebruikers op een makkelijke manier door de website te leiden en hen te helpen begrijpen waar ze zich bevinden. Duidelijke navigatie en labels maken de website gebruiksvriendelijk. Gebruikers kunnen moeiteloos door de verschillende pagina's en functies navigeren, zonder te hoeven raden waar ze naartoe moeten.

* Een duidelijke en intuïtieve navigatie maakt het voor gebruikers gemakkelijk om te vinden wat ze zoeken, waardoor ze niet verdwalen.
* Labels fungeren als wegwijzers die gebruikers vertellen wat elk element betekent. Duidelijke labels maken de functionaliteiten begrijpelijk en toegankelijk. Ze verminderen de kans op verwarring.

In mijn interactieve website heb ik deze principes toegepast door te denken over de plaatsing van knoppen, het gebruik van duidelijke labels, waardoor gebruikers met gemak door de site kunnen navigeren. Hieronder beschrijf ik hoe ik deze elementen heb toegepast.


`Navigatiebalk:`

* In de navigatiebalk heb ik een duidelijke link toegevoegd met het label "Mijn Lijsten". Deze link fungeert als een directe route naar de specifieke pagina waar gebruikers hun lijsten kunnen aanmaken en beheren.
Zero State en Banner:

* In de zero state van de mijn lijsten pagina wordt de knop "Maak hier lijst aan +" weergegeven als een uitnodigende label. Wanneer gebruikers deze knop activeren, opent een invoerveld waar ze een lijstnaam kunnen invoeren, waardoor ze stap voor stap door het proces worden geleid.

<img width="800" alt="Schermafbeelding 2023-12-15 om 01 30 05" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/81e1e410-f68f-4cbd-9fa4-ace3a8ff00da">

<img width="800" alt="Schermafbeelding 2023-12-15 om 01 31 37" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/ec950585-faac-472a-bba2-41da129


* In de banner wordt de pagina waarop de gebruiker zich bevindt opvallend weergegeven. Grote iconen met duidelijke labels zoals "Mijn Lijsten" en "Bewaarde Huizen" dienen als visuele indicatoren van de huidige locatie.

<img width="800" alt="Schermafbeelding 2023-12-21 om 23 44 48" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/74d23635-2ee5-41bb-ba6e-701d13396907">

* De gebruiker kan via de algemene bewaarde huizen pagina ook navigeren naar de lijsten pagina door op deze knop te drukken, als ze dat sneller willen doen kan dat dus gewoon via de navigatiebalk.

<img width="800" alt="Schermafbeelding 2023-12-21 om 23 46 52" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/c93ea3fe-7a33-41ae-8bff-0ea7b38e35a9">


## Progressive disclosure
`Progressive disclosure` betekent stap voor stap informatie onthullen in plaats van alles in één keer te laten zien. Het idee is om gebruikers niet te overweldigen, maar in plaats daarvan alleen de nodige informatie te tonen op het moment dat het relevant is. Het maakt de gebruikerservaring vriendelijker door te voorkomen dat mensen te veel informatie tegelijk moeten verwerken.

<img width="748" alt="Schermafbeelding 2023-12-21 om 23 16 04" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/726ea970-a3e7-4f0c-9699-da0e2c89d1d0">

In mijn interactieve website voor het aanmaken van lijsten heb ik gebruikgemaakt van verschillende vormen van progressive disclosure om de gebruikerservaring te verbeteren:

**Stapsgewijze Onthulling van Functionaliteiten:**

De startpagina van _'Mijn lijsten'_ toont in eerste instantie slechts een minimale weergave met de knop _"Maak lijst aan +"_. Pas wanneer gebruikers hierop klikken, wordt de funcionaliteit onthult, waardoor ze een bewuste keuze maken om meer informatie te verkennen.

<img width="1440" alt="Schermafbeelding 2023-12-15 om 01 30 05" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/ab8b5e07-97f9-4741-9b8b-08136d489476">

Zero State naar Interactieve State:

De overgang van de zero state op de homepage naar de interactieve state, waarin gebruikers daadwerkelijk een lijst kunnen aanmaken, gebeurt geleidelijk en stapsgewijs. De zero state bevat beperkte informatie met de knop "Maak lijst aan +", en pas bij interactie wort de volledige functionaliteit zichtbaar.

<img width="1440" alt="Schermafbeelding 2023-12-15 om 01 31 37" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/db6c774a-e3f9-4353-bd8d-6833180fa08b">

### **Gebruikers in Controle Houden**

`Als je gebruikers in controle houdt, betekent dit dat je hen laat bepalen wat er gebeurt en hoe ze met de website omgaan. Dit heeft positieve gevolgen voor hun ervaring.`

Gebruikers voelen zich hierdoor zelfverzekerd en comfortabel tijdens hun interactie met de website. Ze hebben het gevoel dat ze de baas zijn en kunnen gemakkelijk bepalen waar ze naartoe willen. Zo ervaren ze minder verwarring en frustratie en begrijpen ze de website makkelijker zonder een overweldigend gevoel. Dit kan bereikt worden door gebruikers visuele aanwijzingen en duidelijke labels te geven. Zo weten ze precies waar ze zich bevinden en welke acties ze kunnen ondernemen.


**Toepassing in de Interactieve Website:**

1. **Duidelijke Navigatie:**
   * Ik heb gezorgd voor een eenvoudige navigatie met duidelijke labels, zoals "Mijn Lijsten" en "Bewaarde Huizen". Hierdoor kunnen gebruikers snel naar de gewenste pagina's gaan en behouden ze de controle.

2. **Grote Banner met Labels:**
   * In de banner gebruik ik grote iconen en duidelijke labels om aan te geven op welke pagina de gebruiker zich bevindt. Dit geeft hen het gevoel van controle en maakt de huidige locatie helder.

3. **Progressive Disclosure:**
   * Door stap voor stap informatie te onthullen, zoals de knop "Maak hier lijst aan +", geef ik gebruikers de controle over het proces. Ze beslissen wanneer ze verder willen gaan en nieuwe informatie willen zien.*

4. **Begrijpelijke Labels in Invoervelden:**
   * Ik wil duidelijke labels gebruiken zoals "Lijstnaam" in het invoerveld, waardoor gebruikers begrijpen wat er van hen wordt verwacht. Dit vergroot hun gevoel van controle over het maken van lijsten. (dit moet ik nog toepassen)

Op deze manier wordt de gebruiker niet alleen effectief geleid, maar behoudt ook de controle over hun interactie met de website, wat resulteert in een positieve en zelfverzekerde gebruikerservaring.


## Feedback en Feedforward

1. **Feedback:**
   * Feedback vertelt ons wat we goed doen en waar we kunnen groeien.*

2. **Feedforward:**
   * Feedforward zijn suggesties en ideeën over hoe we onze interactie kunnen verbeteren en leren.*

**Toepassing in de Interactieve Website:**

1. **Feedback:**
   - *Ik verzamelde feedback tijdens een user test en een zero-state test, waarbij medestudenten de website gebruikte. Deze feedback vertelde me wat duidelijk was en wat verbeterd kon worden.
_Resultaten:_
* Tester 1: Nog niet heel duidelijk dat je huizen bewaarde huizen kan toevoegen in de lijsten. Je ziet niet gelijk dat een lijst word toegevoegd in de aside section je moet eerst scrollen -> fixen
* Tester 2: Mist het geheel dus het concept is niet heel duidelijk, huizen toevoegen en lijst naam.
- duidelijker maken dat een lijst is gecreeerd, scrol functie toevoegen zodat als je een lijst aanmaakt je scrolt naar het overzicht. Of een pop up met lijst aangemaakt, zie hier. verder is micro interactie wel duidelijk. In de form label met lijst naam voor duidelijkheid.
* Tester 3: Overzicht is goed, functionaliteit duidelijk voor wat ik nu heb.
* Tester 4: Interactie duidelijk, hetzelfde als de rest. verder gaan om het duidelijker te maken huizen ook erin zetten.

<img width="933" alt="Schermafbeelding 2023-12-21 om 23 08 14" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/a4a3dc69-1d92-4af5-bf2b-5f18b188919a">



2. **Feedforward:**
   * Met deze feedback in gedachten wil ik aanpassingen maken, zoals het toevoegen van huizen aan de mockup en het verbeteren van de banner. Dit is mijn feedforward, het implementeren van verbeteringen gebaseerd op wat ik heb geleerd.

Op deze manier zorgen feedback en feedforward ervoor dat de interactieve website zich blijft ontwikkelen, waardoor het gebruiksvriendelijke wordt voor de bezoekers.

## Toegankelijkheid
<img width="1434" alt="Schermafbeelding 2023-12-08 om 10 32 02" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/57dae0c0-1eb5-4395-8898-82f22310c0d3">

<img width="1168" alt="Schermafbeelding 2023-12-07 om 19 10 01" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/9365d97b-b211-4684-a12a-1255c81efbac">
<img width="1173" alt="Schermafbeelding 2023-12-07 om 19 10 47" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/55af9278-f847-4c2d-bd4d-eb102bfc572b">
<img width="650" alt="Schermafbeelding 2023-12-07 om 19 07 51" src="https://github.com/Naddybs/fix-the-flow-interactive-website/assets/144009698/b508f499-c66f-4d0a-ab87-47ad76b15cf8">
