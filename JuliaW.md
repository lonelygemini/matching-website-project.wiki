Dit is mijn persoonlijke wikipagina. Hier vertel ik over wat ik heb gedaan in dit project en de proces hiervan.

# GitHub
Als eerst had ik deze GitHub gemaakt, genaamd matching-website-project. Meteen ging ik dan Julia Poort, Marèll Bouhof en Luna Verduijn uitnodigen zodat we kunnen samenwerken in GitHub. Omdat ik de admin van de repository ben en alleen admin rechten kan geven als ik een organisation binnen de Github maakt, moet ik op letten als er iets nodig is met de settings.

<img width="1739" height="500" alt="image" src="https://github.com/user-attachments/assets/d48d5e67-c42c-490e-b0c6-42e72231dbe7" />

Er was overleg of we een organisation maken, maar uiteindelijk vonden we dat het niet nodig was. We hebben alvast aparte branches gemaakt voor ons 4 en een ruleset bij 'Require a pull request before merging'

# API Careerjet
Voor JobConnect hebben we data nodig voor vacatures nodig om in de database te zetten in MongoDB. In https://www.careerjet.com/partners/api/ geeft het aan hoe de API in de project moet.

## API Key
Om eerst de API binnen onze code te krijgen, moeten we via CareerJet een Publisher Acount aanmaken en een link van de website sturen om de API-key te krijgen.

https://lonelygemini.github.io/matching-website-project/ werkt niet, en is niet een legaal website ervoor. Dus heb ik naar Render.com gegaan en daar de github website ge-upload naar jobconnect-5cvv.onrender.com, ik kreeg daarna de API-key.

## Overzicht
De lege cluster was gemaakt door Marell en zij heeft de .env gestuurd met de database inloggegevens zodat de groep binnen de database kan komen. In de .env file voeg ik de API-key toe zodat ik binnen CareerJet te komen. Daarna ga we naar de server.js en doen we de MongoDB setup met deze code.

Eerst had ik de import route gemaakt zodat we de data voor de jobs krijgen in onze database. Ik kreeg daarna wel veel errors, niet van fouten, maar omdat ik toegang moest vragen om de user-agent toe te voegen en de user-ip om te weten of de gebruiker geen scammer is.

<img width="873" height="296" alt="image" src="https://github.com/user-attachments/assets/3cc4df92-3864-44cf-8409-efff1791d9f9" />


Je import opties kan worden customized worden door de parameter values in te vullen in const url=
<img width="526" height="526" alt="image" src="https://github.com/user-attachments/assets/29b615f1-0200-4f48-a798-c743a84047dd" />

Daarna heb ik een aparte pagina gemaakt waar je wanneer je erop komt dat het automatisch random data op pakt van CareerJet.
<img width="999" height="692" alt="image" src="https://github.com/user-attachments/assets/1016509c-d34f-4502-8890-8e03d45bdd7c" />

# Van Design naar Code
We hebben eerst de stylesheet gemaakt, een simpel, minimalistische website met een proffesionele sfeer. Met dit huisstijl hebben we de kleuren in var() gezet zodat we dezelfde kleuren gebruiken en het gemakkelijker maakt om het later in dark mode te zetten.

## Logo
Het logo is ontwikkeld op basis van de huisstijl. Deze is later bepaald, omdat we in het begin nog geen duidelijke naam voor onze brand hadden.

Het logo bestaat uit een simpel tekstlogo gecombineerd met een icoon van twee schuddende handen. Dit symbool staat voor het kennismaken tijdens een sollicitatiegesprek en benadrukt het doel van het platform: het vinden van een vacature en het leggen van nieuwe connecties.
<img width="3750" height="200" alt="default-logo" src="https://github.com/user-attachments/assets/a8556890-92c9-4337-8bd7-0754634ee7c5" />

Daarnaast zijn er twee variaties van het logo gemaakt: één met alleen het icoon en één met alleen de tekst. Deze varianten kunnen flexibel worden ingezet, afhankelijk van de context.
<img width="1017" height="800" alt="icon-only-logo" src="https://github.com/user-attachments/assets/de4a8a89-9339-476a-83c2-523ebd3d8634" />
<img width="2725" height="300" alt="text-only-logo" src="https://github.com/user-attachments/assets/67b919d4-157d-47ce-9fa7-a48d8065f083" />

## Favorieten Pagina: Het eerste stap
Mijn taken is om aan de pagina te maken voor de favorieten en dat all het informatie in de database wordt opgeslagen. Via de wireframes en stylesheet, heb ik de pagina gemaakt.
<img width="1280" height="700" alt="image" src="https://github.com/user-attachments/assets/d3fe480f-c3f4-4a21-a477-f7283a0c32f6" />
<img width="1280" height="700" alt="image" src="https://github.com/user-attachments/assets/322f2547-44b1-4fb1-baa3-79ee54307d4f" />

Eerst heb ik een nieuw .ejs file gemaakt voor de favorieten pagina. Daar heb ik de basis code geschreven wat er in de code moet. Voor de styles.css heb ik het in verschillende divs en/of classes gezet zodat het ook op de wireframe eruit ziet. De data is nog niet geplaatst in de pagina, want ik wachtte eerst op de template van de job card op de overzichtspagina.
<img width="967" height="790" alt="image" src="https://github.com/user-attachments/assets/70c4ff78-096b-4c49-960d-3068ecdd48eb" />

Later heb ik een if en else state gemaakt waarneer er jobs opgeslagen word dat het tevoorschijn komt en wanneer het niet komt dat de tekst, 'Ben je nog op zoek naar een baan?' komt.
<img width="820" height="277" alt="image" src="https://github.com/user-attachments/assets/992882f5-68c0-4e66-9dee-f4c59ed9d419" />
<img width="1882" height="577" alt="image" src="https://github.com/user-attachments/assets/2724ea43-e47e-45cb-bd28-3a13b4fed096" />


Het zijn ook verschillende soorten namen bij elk pagina, omdat elk pagina ook anders uit ziet. Zo is het fijner voor elk teamlid om verder te werken met hun eigen taak.

### Styles.css en de template
In de styles.css heb ik de classes en divs van de favorites.ejs uitgewerkt en gestyled. Sommige elementen heb ik gegroepeerd in divs zodat ze netjes naast elkaar in de grid komen te staan en de sidebar er visueel duidelijk en overzichtelijk uitziet.

Naast de algemene layout heb ik ook een aparte partial gemaakt, namelijk bookmark-card.ejs. Deze partial zorgt ervoor dat elke opgeslagen vacature op dezelfde manier wordt weergegeven binnen de favorietenpagina. Hierdoor blijft de code overzichtelijk en kan ik dezelfde structuur makkelijk hergebruiken.

<img width="1879" height="961" alt="image" src="https://github.com/user-attachments/assets/f1e581b1-1cad-4de4-b03c-d25d0b0aec77" /> <img width="911" height="896" alt="image" src="https://github.com/user-attachments/assets/6578477e-e94a-4458-9e69-38b2400b206f" />

Omdat we de data van jobs al in de database hadden, moest ik ervoor zorgen dat de opgeslagen jobs alleen in de favorietenpagina verschijnen wanneer ze daadwerkelijk opgeslagen zijn via de zoekpagina.

Om de bookmark-card.ejs goed te kunnen testen en zien hoe het eruit ziet, heb ik tijdelijk data meegegeven via de server.js. Zo kon ik controleren of de template en styling correct werken voordat ik het koppel aan echte opgeslagen data.

<img width="1856" height="902" alt="image" src="https://github.com/user-attachments/assets/161a1161-7e47-4ef2-ad0e-d1aa95a7d294" />