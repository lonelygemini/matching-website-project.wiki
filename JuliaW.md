Dit is mijn persoonlijke wikipagina. Hier vertel ik over wat ik heb gedaan in dit project en het proces hiervan.

# GitHub

Als eerst had ik deze GitHub gemaakt, genaamd matching-website-project. Meteen ging ik dan Julia Poort, Marèll Bouhof en Luna Verduijn uitnodigen zodat we kunnen samenwerken in GitHub. Omdat ik de admin van de repository ben en alleen admin rechten kan geven als ik een organisation binnen de Github maakt, moet ik op letten als er iets nodig is met de settings.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d48d5e67-c42c-490e-b0c6-42e72231dbe7" width="700" alt="GitHub repository">
</p>

Er was overleg of we een organisation maken, maar uiteindelijk vonden we dat het niet nodig was. We hebben alvast aparte branches gemaakt voor ons 4 en een ruleset bij 'Require a pull request before merging'.

# API Careerjet

Voor JobConnect hebben we data nodig voor vacatures nodig om in de database te zetten in MongoDB. In https://www.careerjet.com/partners/api/ geeft het aan hoe de API in de project moet.

## API Key

Om eerst de API binnen onze code te krijgen, moeten we via CareerJet een Publisher Acount aanmaken en een link van de website sturen om de API-key te krijgen.

https://lonelygemini.github.io/matching-website-project/ werkt niet, en is niet een legaal website ervoor. Dus heb ik naar Render.com gegaan en daar de github website ge-upload naar jobconnect-5cvv.onrender.com, ik kreeg daarna de API-key.

## Overzicht

De lege cluster was gemaakt door Marell en zij heeft de .env gestuurd met de database inloggegevens zodat de groep binnen de database kan komen. In de .env file voeg ik de API-key toe zodat ik binnen CareerJet te komen. Daarna ga we naar de server.js en doen we de MongoDB setup met deze code.

Eerst had ik de import route gemaakt zodat we de data voor de jobs krijgen in onze database. Ik kreeg daarna wel veel errors, niet van fouten, maar omdat ik toegang moest vragen om de user-agent toe te voegen en de user-ip om te weten of de gebruiker geen scammer is.

<p align="center">
  <img src="https://github.com/user-attachments/assets/3cc4df92-3864-44cf-8409-efff1791d9f9" width="520" alt="CareerJet error">
</p>

Je import opties kan worden customized worden door de parameter values in te vullen in const url=

<p align="center">
  <img src="https://github.com/user-attachments/assets/29b615f1-0200-4f48-a798-c743a84047dd" width="360" alt="Import opties">
</p>

Daarna heb ik een aparte pagina gemaakt waar je wanneer je erop komt dat het automatisch random data op pakt van CareerJet.

<p align="center">
  <img src="https://github.com/user-attachments/assets/1016509c-d34f-4502-8890-8e03d45bdd7c" width="620" alt="CareerJet pagina">
</p>

# Van Design naar Code

We hebben eerst de stylesheet gemaakt, een simpel, minimalistische website met een proffesionele sfeer. Met dit huisstijl hebben we de kleuren in var() gezet zodat we dezelfde kleuren gebruiken en het gemakkelijker maakt om het later in dark mode te zetten.

## Logo

Het logo is ontwikkeld op basis van de huisstijl. Deze is later bepaald, omdat we in het begin nog geen duidelijke naam voor onze brand hadden.

Het logo bestaat uit een simpel tekstlogo gecombineerd met een icoon van twee schuddende handen. Dit symbool staat voor het kennismaken tijdens een sollicitatiegesprek en benadrukt het doel van het platform: het vinden van een vacature en het leggen van nieuwe connecties.

<p align="center">
  <img src="https://github.com/user-attachments/assets/a8556890-92c9-4337-8bd7-0754634ee7c5" width="700" alt="Default logo">
</p>

Daarnaast zijn er twee variaties van het logo gemaakt: één met alleen het icoon en één met alleen de tekst. Deze varianten kunnen flexibel worden ingezet, afhankelijk van de context.

<p align="center">
  <img src="https://github.com/user-attachments/assets/de4a8a89-9339-476a-83c2-523ebd3d8634" width="280" alt="Icon only logo">
  <img src="https://github.com/user-attachments/assets/67b919d4-157d-47ce-9fa7-a48d8065f083" width="520" alt="Text only logo">
</p>

## Favorieten Pagina: Het eerste stap

Mijn taken is om aan de pagina te maken voor de favorieten en dat all het informatie in de database wordt opgeslagen. Via de wireframes en stylesheet, heb ik de pagina gemaakt.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d3fe480f-c3f4-4a21-a477-f7283a0c32f6" width="430" alt="Wireframe 1">
  <img src="https://github.com/user-attachments/assets/322f2547-44b1-4fb1-baa3-79ee54307d4f" width="430" alt="Wireframe 2">
</p>

Eerst heb ik een nieuw .ejs file gemaakt voor de favorieten pagina. Daar heb ik de basis code geschreven wat er in de code moet. Voor de styles.css heb ik het in verschillende divs en/of classes gezet zodat het ook op de wireframe eruit ziet. De data is nog niet geplaatst in de pagina, want ik wachtte eerst op de template van de job card op de overzichtspagina.

<p align="center">
  <img src="https://github.com/user-attachments/assets/70c4ff78-096b-4c49-960d-3068ecdd48eb" width="520" alt="Favorieten basis code">
</p>

Later heb ik een if en else state gemaakt waarneer er jobs opgeslagen word dat het tevoorschijn komt en wanneer het niet komt dat de tekst, 'Ben je nog op zoek naar een baan?' komt.

<p align="center">
  <img src="https://github.com/user-attachments/assets/992882f5-68c0-4e66-9dee-f4c59ed9d419" width="360" alt="If else state">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/2724ea43-e47e-45cb-bd28-3a13b4fed096" width="700" alt="Lege favorietenpagina">
</p>

Het zijn ook verschillende soorten namen bij elk pagina, omdat elk pagina ook anders uit ziet. Zo is het fijner voor elk teamlid om verder te werken met hun eigen taak.

### Styles.css en de template

In de styles.css heb ik de classes en divs van de favorites.ejs uitgewerkt en gestyled. Sommige elementen heb ik gegroepeerd in divs zodat ze netjes naast elkaar in de grid komen te staan en de sidebar er visueel duidelijk en overzichtelijk uitziet.

Naast de algemene layout heb ik ook een aparte partial gemaakt, namelijk bookmark-card.ejs. Deze partial zorgt ervoor dat elke opgeslagen vacature op dezelfde manier wordt weergegeven binnen de favorietenpagina. Hierdoor blijft de code overzichtelijk en kan ik dezelfde structuur makkelijk hergebruiken.

<p align="center">
  <img src="https://github.com/user-attachments/assets/f1e581b1-1cad-4de4-b03c-d25d0b0aec77" width="520" alt="Styles.css">
  <img src="https://github.com/user-attachments/assets/6578477e-e94a-4458-9e69-38b2400b206f" width="300" alt="bookmark-card.ejs">
</p>

Omdat we de data van jobs al in de database hadden, moest ik ervoor zorgen dat de opgeslagen jobs alleen in de favorietenpagina verschijnen wanneer ze daadwerkelijk opgeslagen zijn via de zoekpagina.

Om de bookmark-card.ejs goed te kunnen testen en zien hoe het eruit ziet, heb ik tijdelijk data meegegeven via de server.js. Zo kon ik controleren of de template en styling correct werken voordat ik het koppel aan echte opgeslagen data.

<p align="center">
  <img src="https://github.com/user-attachments/assets/161a1161-7e47-4ef2-ad0e-d1aa95a7d294" width="650" alt="Test data server.js">
</p>

## Interacties in de server.js

Na het maken van de layout en templates ben ik verder gegaan met de interacties in de server.js. Hiervoor heb ik express-session geïnstalleerd met npm install express-session, zodat ik gebruikersinformatie tijdelijk kon opslaan in een sessie.

Met deze sessie kan de website onthouden welke gebruiker is ingelogd. Dat is belangrijk voor de favorietenfunctie, omdat opgeslagen vacatures gekoppeld moeten worden aan de juiste gebruiker.

Eerst heb ik de session middleware ingesteld in de server. Hierin geef ik onder andere een secret mee en zorg ik ervoor dat de sessie niet steeds opnieuw wordt opgeslagen als er niets verandert.

Daarna heb ik de loginfunctie verder uitgewerkt. In de verwerkForm functie worden de ingevulde gegevens uit het formulier opgehaald, zoals het e-mailadres en wachtwoord. Vervolgens controleert de server in de database of deze gebruiker bestaat. Als de gegevens niet kloppen, krijgt de gebruiker een foutmelding te zien op de inlogpagina. Als de login wel klopt, wordt de gebruiker opgeslagen in de sessie en doorgestuurd naar de overzichtspagina.

Op dezelfde manier heb ik ook de registratie verwerkt. Wanneer een nieuwe gebruiker zich registreert, worden de ingevulde gegevens opgeslagen in de database. Daarbij krijgt elke gebruiker ook direct een lege favorites array mee. Deze array gebruik ik later om de opgeslagen vacatures in bij te houden.

Dit werd al eerst gedaan door een ander klasgenoot, maar de code was nog niet in de main en was nog niet compleet. Ik had het nodig om verder te gaan met mijn deel van mijn taak in de website, zo ik had het uiteindelijk overgenomen omdat mijn code werkte.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e56da384-b103-4e91-9a7e-2137108b5cd6" width="520" alt="Session code">
</p>

Daarna heb ik de routes gemaakt voor het toevoegen en verwijderen van favorieten.

Met de route POST /favorites/add/:jobID kan een vacature worden toegevoegd aan de favorieten van de ingelogde gebruiker. Eerst controleer ik of er wel een gebruiker is ingelogd. Als dat niet zo is, wordt de gebruiker teruggestuurd naar de inlogpagina.

Als de gebruiker wel is ingelogd, haal ik het user-id uit de sessie en het job-id uit de URL. Vervolgens gebruik ik updateOne() met $addToSet om de vacature toe te voegen aan de favorites array van die gebruiker. Ik heb hier bewust $addToSet gebruikt, zodat dezelfde vacature niet meerdere keren opgeslagen kan worden.

Voor het verwijderen van een opgeslagen vacature heb ik de route POST /favorites/remove/:jobID gemaakt. Deze werkt bijna hetzelfde als het toevoegen, alleen gebruik ik hier $pull. Daarmee wordt het juiste job-id weer uit de favorites array gehaald.

Tot slot heb ik een GET /favourites route gemaakt voor de favorietenpagina zelf. Ook hier controleer ik eerst of de gebruiker is ingelogd. Daarna haal ik de gegevens van die gebruiker op uit de gebruikersdatabase.

In de favorites array van de gebruiker staan de id’s van opgeslagen vacatures. Deze zet ik om naar ObjectId, zodat ik ze kan gebruiken om de juiste vacatures op te zoeken in de vacaturedatabase. Met een query op _id: { $in: favoriteIds } haal ik vervolgens alle opgeslagen vacatures op.

Deze vacatures stuur ik daarna door naar pages/favorites, zodat ze op de pagina getoond kunnen worden.

<p align="center">
  <img src="https://github.com/user-attachments/assets/5676a4c2-f881-4ee1-b36c-0198b2b4a42a" width="520" alt="Routes favorieten">
</p>

Door dit onderdeel werkt de favorietenpagina niet meer alleen als design, maar ook echt als een interactieve functie waarbij gebruikers vacatures kunnen opslaan, terugzien en weer verwijderen. De data kun je terugzien in de mongodatabase bij elk account ook.

<p align="center">
  <img src="https://github.com/user-attachments/assets/0c6e75c9-ffd1-4cba-9856-8744af77049c" width="600" alt="MongoDB favorites data">
</p>

## Toggle functie voor de favorieten knop in de script.js

Voor de favorieten knop heb ik een toggle functie gemaakt in de script.js. Deze zorgt ervoor dat een gebruiker een vacature kan toevoegen én verwijderen uit de favorieten, zonder dat de pagina opnieuw geladen hoeft te worden.

Met DOMContentLoaded event, zorgt het dat de JavaScript pas wordt uitgevoerd wanneer de pagina volledig geladen is. Daarna selecteer ik alle knoppen met de class .favorite-btn en voeg ik daar een click event aan toe. Vervolgens stuur ik een POST request naar de server met fetch. De server verwerkt dit en stuurt een response terug.

<p align="center">
  <img src="https://github.com/user-attachments/assets/cc37f633-0f14-4ee1-b348-7ff5159f348a" width="500" alt="Toggle functie script.js">
</p>

Als de actie succesvol is (data.success), dan wordt het getoggled en wordt de tekst ook verandert.

Hierdoor krijgt de gebruiker direct visuele feedback zonder dat de pagina opnieuw geladen hoeft te worden.

## Errors in het process.

Tijdens het maken van de favorietenfunctie ging niet alles in één keer goed. Vooral bij het koppelen van de frontend, backend en database liep ik tegen meerdere fouten aan. Juist daardoor heb ik wel beter geleerd hoe de code met elkaar samenwerkt.

Eén van de eerste dingen waar ik tegenaan liep, was het werken met sessies. Voor de favorietenfunctie moest de website weten welke gebruiker is ingelogd, zodat opgeslagen vacatures ook echt aan de juiste persoon gekoppeld werden. In de uiteindelijke code wordt de gebruiker in de sessie opgeslagen met req.session.user, en die sessie wordt daarna op meerdere routes gebruikt, zoals bij inloggen, favorieten toevoegen, verwijderen en ophalen.

Een fout die ik hierbij had, was dat de favorietenfunctie eerst niet goed werkte wanneer iemand niet was ingelogd. Dan moest de gebruiker eigenlijk doorgestuurd worden naar de inlogpagina, maar dat werkte niet altijd goed in combinatie met de knop en JavaScript. Uiteindelijk bleek dat de route voor het toevoegen van favorieten geen gewone redirect moest teruggeven, maar een JSON response, zodat de fetch() in de JavaScript dit goed kon verwerken. In de uiteindelijke code geeft /favorites/add/:jobID daarom res.status(401).json({ success: false }) terug als iemand niet is ingelogd, en bij succes res.json({ success: true, action: 'added' }).

Ook het togglen van de knop gaf problemen. De knop moest van status veranderen wanneer een vacature werd opgeslagen of verwijderd. In de JavaScript wordt daarom eerst gekeken of de knop al de class active heeft. Daarna wordt via fetch de juiste route aangeroepen en pas als de response succesvol is, wordt de class aangepast en verandert ook de tekst van de knop. Dat werkte in het begin niet goed, maar in de uiteindelijke versie is dit opgelost.

Daarnaast had ik stylingproblemen door het samenwerken in hetzelfde project. Omdat meerdere pagina’s dezelfde stylesheet gebruiken, konden classes of algemene stijlen ook per ongeluk invloed hebben op andere onderdelen van de website. In de uiteindelijke CSS is te zien dat er daarom aparte classes zijn gemaakt voor de favorietenpagina, zoals .favorites-page, .favorite-job-card, .favorite-job-card__actions en .favorite-btn.active, zodat de styling duidelijker gescheiden blijft van de rest.

Ik liep ook tegen fouten aan bij het hergebruiken van templates. Voor de favorietenpagina heb ik gewerkt met een aparte bookmark-card.ejs partial, zodat elke opgeslagen vacature op dezelfde manier wordt weergegeven. Die partial laat onder andere de titel, datum, beschrijving, locatie, salaris en knoppen zien. In favorites.ejs wordt die partial daarna met een loop ingeladen voor alle opgeslagen jobs. Dat was eerst nog zoeken, maar uiteindelijk werkte deze opbouw juist overzichtelijker.

Een ander leerpunt was dat de knop op de gewone vacaturekaart anders moest werken dan op de favorietenpagina. In kaartje.ejs wordt eerst gecontroleerd of er een gebruiker is ingelogd. Als dat niet zo is, ziet de gebruiker geen favorietenknop maar een link naar de inlogpagina. Daardoor wordt al eerder in de interface duidelijk wat wel en niet kan.

Ook bij de detailpagina moest ik opletten dat de favorietenknop goed aansloot op de rest van het systeem. Daar staat ook een knop met favorite-btn en een data-id, zodat dezelfde JavaScript gebruikt kan worden om vacatures toe te voegen aan favorieten.

Wat ik vooral uit deze fouten heb geleerd, is dat een functie pas echt goed werkt als de routes, sessies, templates en JavaScript allemaal goed op elkaar aansluiten. Vooral het verschil tussen een res.redirect() en een res.json() was voor mij een belangrijk inzicht, omdat dat direct invloed had op of de knop wel of niet goed werkte. Ook heb ik geleerd dat duidelijke classnamen en losse partials veel helpen om overzicht te houden wanneer je in een team aan dezelfde website werkt.

## Reflectie

Kortom, ging de samenwerking goed met iedereen, en werd er meteen gezegd wanneer er problemen zijn en wat we afspreken. De enige probleem komt alleen door github zelf bij de merging en wanneer de files goed laadt. De files verdwenen ineens en/of komt pas later na de pull request, en dat moet je bijvoorbeeld de volgende dag wachten.

Toch ben ik trots op wat we gemaakt hebben terwijl deze problemen.