# Week 4
***

In week 4 zijn we begonnen met het maken van onze website. Eerst hebben we een ontwerp gemaakt in Figma. Zo kregen we een goed idee van hoe de website eruit moet zien. Julia W heeft een Github aangemaakt en Marell heeft alle mappen en bestanden aangemaakt in Studio Visual Code. Daarna hebben we de taken verdeeld.

Mijn taak was het maken van de filterpagina. Ik begon met het maken van de jobcards. Dit vond ik eerst lastig, omdat ik niet wist waar ik moest beginnen. Je hebt natuurlijk opdrachten gemaakt om te kunnen oefenen, maar om het dan ineens zelf te gaan toepassen binnen je idee maakte mij in het begin best zenuwachtig. Na wat zoeken kwam ik erachter dat ik een "forEach" moest gebruiken om de jobcards te maken.

Daarna moest ik data ophalen uit MongoDB. Dit was ook best moeilijk en het duurde even voordat het werkte. Ik moest namelijk werken met dit element "<%=" om data op te halen uit Mongo. Ik vind het nog best verwarrend om java script en andere elementen te kunnen toepassen binnen je ejs template. Uiteindelijk is het wel gelukt. Toen kon ik de jobcards goed laten zien.

<img width="561" height="521" alt="Scherm­afbeelding 2026-03-17 om 12 28 00" src="https://github.com/user-attachments/assets/35905c22-7dd6-4ab3-872c-a28bf3355774" />

Het stijlen van de jobcards ging gelukkig een stuk makkelijk. Dat ging snel en zonder problemen.

<img width="515" height="424" alt="Scherm­afbeelding 2026-03-17 om 12 25 05" src="https://github.com/user-attachments/assets/437c238b-025a-46da-8a84-f3d5837540d9" />


We hadden ook behoorlijk wat problemen met GitHub. De main branch hebben we op een gegeven moment op slot gezet, omdat daar per ongeluk in werd gewerkt. Ook het sturen van pull requests verliep bij mij in het begin niet soepel; ik had eigenlijk geen idee wat ik aan het doen was. Inmiddels heb ik zo vaak een pull request gedaan dat ik het nu wel begrijp.

Vervolgens had Marell mijn template van de job cards nodig om verder te kunnen werken, maar het fetchen van de main branch werkte niet. Uiteindelijk heeft Ivo geholpen om dit op te lossen. Hij heeft ook uitgelegd hoe je via GitHub veel makkelijker een pull request kunt sturen in plaats van alleen via Visual Studio Code, waardoor het nu een stuk soepeler gaat.

Toen dacht ik dat de problemen met GitHub voorbij waren, maar ineens lukte het niet meer om een pull request te doen. Blijkbaar moet je eerst alle conflicten oplossen voordat je kunt pullen. Ook moet je een pull request van de main branch naar je eigen branch doen, in plaats van andersom. 

# Week 5
***

In week 5 ben ik begonnen het met maken van de footer, even een pauze van de back-end. Dat ging goed aangezien ik niet lang geleden voor het vak FrontEnd Development ook een footer moest maken.

<img width="683" height="508" alt="Scherm­afbeelding 2026-03-19 om 00 41 21" src="https://github.com/user-attachments/assets/0b595d01-a6a9-4bde-afa9-51a72b0a70e7" />

<img width="1479" height="505" alt="Scherm­afbeelding 2026-03-19 om 00 42 09" src="https://github.com/user-attachments/assets/563d59ac-22c3-446b-b7b1-6691ef4fcb49" />

Wat ik wel heel vervelend vind, is dat wanneer ik mijn code naar de main stuur en daarna een nieuwe branch aanmaak, de styling ineens niet meer klopt. Denk aan andere buttonkleuren of kleinere letters. Hier erger ik mij best aan. Voor nu laat ik het even voor wat het is, omdat ik eerst wil zorgen dat mijn pagina’s zo goed als af zijn.

Op dit moment ben ik bezig met het maken van de filterpagina, en dat is voor mij het grootste obstakel. Ik heb veel moeite gehad met het filteren richting de database. Het internet, de slides van Teams en Marell hebben mij hierbij geholpen. Ik moest opnieuw het “forEach”-element gebruiken, omdat het per jobcard gaat.

Ook moest ik deze regel gebruiken: "<% if (jobs && jobs.length > 0) { %>". Dit betekent eigenlijk: “Als er data is, laat het zien.”

<img width="704" height="237" alt="Scherm­afbeelding 2026-03-19 om 00 46 56" src="https://github.com/user-attachments/assets/c352f196-9618-4743-a1f4-c074d85ef4ed" />

Om het volledig te laten werken moest ik ook code schrijven in mijn server.js. Deze code heb ik gevonden op het internet en aangepast in mijn eigen code. Eerst werkte het niet maar dat kwam omdat ik dit stukje miste in mijn code: "const db = client.db(process.env.DB_NAME);
const collection = db.collection(process.env.DB_COLLECTION);". Ik moest de code nog verbinden met de database om het te laten werken.

<img width="542" height="555" alt="Scherm­afbeelding 2026-03-19 om 00 52 11" src="https://github.com/user-attachments/assets/5df636f2-c710-4410-8774-ef1389c9cb3c" />

Nu de HTML en de verbinding met de database af zijn, ben ik verder gegaan met de styling. Ik dacht dat het vanaf hier soepeler zou verlopen, maar dat valt tegen. Ik krijg mijn filterbalk niet goed gepositioneerd en voor de jobcards wil ik grid gebruiken, maar de kaarten worden nu drie keer verdubbeld.

<img width="1468" height="807" alt="Scherm­afbeelding 2026-03-19 om 00 56 47" src="https://github.com/user-attachments/assets/38afa875-5e4e-4439-8f32-25a9445256b1" />

# Week 6
***

Aan het begin van de week zijn we opnieuw gestart met het samenvoegen van onze code. Zoals wel vaker bracht dit de nodige problemen met zich mee. Zo werkten onder andere de verwijderknop en de functie om iets aan favorieten toe te voegen ineens niet meer. Dit kwam door req.session.user. Doordat deze niet overal op dezelfde manier werd gebruikt, ontstonden er fouten. Dit is uiteindelijk opgelost door Julia P.

In week 6 heb ik de opmaak van de filterpagina afgerond. Daarnaast heb ik ervoor gezorgd dat de filterfunctionaliteit werkte in mijn server.js. In het begin was dit best een uitdaging, maar uiteindelijk is het gelukt. 

<img width="602" height="297" alt="Scherm­afbeelding 2026-04-07 om 11 37 25" src="https://github.com/user-attachments/assets/d5157265-75b2-4ab6-b5a0-76a2dd1bf69d" />

Ik heb gebruik gemaakt van array, if/else, query.

Ik maak een query object waarmee ik dynamisch filters toevoeg op basis van de input van de gebruiker. Voor de zoekfunctie gebruik ik een $or met regex zodat er gezocht wordt in meerdere velden zoals titel, locatie en bedrijf. Daarna gebruik ik een aggregation pipeline, waarin $match de filtering doet en $addFields een datum omzet zodat ik kan sorteren. Afhankelijk van de gekozen sorteeroptie voeg ik een $sort stap toe. Uiteindelijk haal ik de data op met aggregate() en zet ik het resultaat om naar een array met .toArray().


Ik wilde ook een price range toevoegen aan de filterbalk, maar dat werkte helaas niet. Ik begreep eerst niet waar het probleem zat, dus heb ik mijn database laten nakijken. Daar bleek de oorzaak te liggen: de prijzen en de minimum- en maximumwaarden werden als strings opgeslagen in plaats van als numbers. Hierdoor reageerde mijn code in server.js niet zoals verwacht.

Om dit op te lossen, had ik alle prijswaarden in de database moeten aanpassen van bijvoorbeeld “€700” naar “700”, zodat ze als numerieke waarden worden herkend. Omdat dit mogelijk fouten zou kunnen veroorzaken in de code van mijn teamgenoten, en omdat ik nog andere taken had, heb ik besloten dit probleem voorlopig te laten liggen.

<img width="923" height="297" alt="Scherm­afbeelding 2026-04-07 om 11 32 13" src="https://github.com/user-attachments/assets/63bf1403-8df5-44d8-8557-6f81b2b16852" />

Daarna moest ik nog de searchbar van Marell haar overzichtspagina toevoegen aan mijn filterpagina. Dit verliep niet zonder problemen. Toen ik de code overnam, kreeg ik direct een error en werkte de hele filterpagina niet meer.

Dit probleem bleek opnieuw in de server.js te zitten, waarschijnlijk doordat er dubbele code in stond. Samen met Marell heb ik dit opgelost door beide pagina’s in één app.get te verwerken. Vervolgens heb ik mijn bestaande server.js-code van de filterpagina samengevoegd met de code van de searchbar.

Na deze aanpassingen werkte alles gelukkig weer.

<img width="602" height="27" alt="Scherm­afbeelding 2026-04-07 om 11 41 36" src="https://github.com/user-attachments/assets/93765529-8111-4b3e-8e9e-38c4e333e411" />

<img width="670" height="381" alt="Scherm­afbeelding 2026-04-07 om 11 45 32" src="https://github.com/user-attachments/assets/3605fd42-99ea-420f-bf56-ebea3edff942" />


# Week 7
***

In week 7 heb ik de filterbalk omgebouwd tot een in- en uitklapbaar menu. Wanneer het menu is ingeklapt, worden er drie jobcards weergegeven. Als het menu wordt uitgeklapt, worden er twee jobcards getoond, zodat de beschikbare ruimte visueel beter eruit ziet.

Met behulp van een onclick-event heb ik deze functionaliteit gekoppeld aan JavaScript. Hiervoor heb ik de volgende functie gebruikt, die een class op de layout aanpast zodat het menu kan in- en uitklappen: 

function toggleSidebar() {
  const layout = document.getElementById('mainLayout')
  layout.classList.toggle('sidebar-collapsed')
}

<img width="798" height="78" alt="Scherm­afbeelding 2026-04-07 om 11 48 24" src="https://github.com/user-attachments/assets/9e2440be-42c7-491c-8173-f1cd69d4a830" />

<img width="413" height="488" alt="Scherm­afbeelding 2026-04-07 om 11 52 17" src="https://github.com/user-attachments/assets/e50317e2-ebde-4863-a887-bec853a2805f" />

Met "sidebar collapsed" heb ik de pagina gestijld als het menu ingeklapt is.

Daarna heb ik de pagina responsive gemaakt, dit was niet heel moeilijk aangezien ik met het vak Frontend Development ook heel veel bezig ben geweest met het responsive maken van schermen.

<img width="413" height="766" alt="Scherm­afbeelding 2026-04-07 om 12 02 30" src="https://github.com/user-attachments/assets/79e72a4b-4d83-4e0a-a27a-11dbd327ad39" />


Aan het einde van de week klopte er weer helemaal niks op de filterpagina na het mergen, dus toen heb ik alles weer opnieuw moeten stijlen.

Ik heb vrijwel elke week mijn filterpagina weer moet aanpassen/opnieuw stijlen, elke x als er aan het eind van de week gemerged werd was mijn pagina weer helemaal veranderd.


# Week 8
***

We dachten dat alles goed was samengevoegd, maar er ging toch weer iets mis met de filterpagina. In de main-branch was het stukje JavaScript eindelijk goed opgehaald, maar het probleem zat in de server.js. Daardoor kon ik niet meer op meerdere dingen tegelijk filteren.
Met hulp van ChatGPT heb ik gevonden waar de fout zat.

<img width="681" height="152" alt="Scherm­afbeelding 2026-04-06 om 16 48 28" src="https://github.com/user-attachments/assets/485ae2b9-8e51-481b-85e3-a4b08064128d" />

Er was iets mis gegaan bij het renderen, Bij het stukje search moest ik een **|| ""** toevoegen.


<img width="681" height="152" alt="Scherm­afbeelding 2026-04-06 om 16 43 19" src="https://github.com/user-attachments/assets/851b21bd-6240-4bd3-b5d7-6e172e2fa201" />


Alleen lukte het ons niet om de laatste code te committen. Daarna hebben we advies gevraagd aan Ivo. Hij gaf aan dat we de laatste fout beter niet konden oplossen, omdat de kans bestond dat het probleem erger zou worden.

De code op GitHub is daarom helaas nog niet helemaal zoals ik het zou willen.

Update: Hij doet het ineens weer. Bij ons heeft github veel moeite met het inladen van nieuwe code in de main en dan kan het het heel lang duren voordat een bepaalde functie weer werkt.

Aan het einde heb ik met lighthouse mijn pagina gecontroleerd en daar kwam gelukkig een hoge score uit.

<img width="600" height="801" alt="Scherm­afbeelding 2026-04-07 om 11 09 55" src="https://github.com/user-attachments/assets/b5f2cb72-e2a0-413f-8ca3-064c857e2e9a" />

**Competentie**

<img width="465" height="636" alt="Scherm­afbeelding 2026-04-09 om 13 47 15" src="https://github.com/user-attachments/assets/37209413-dc3d-4808-beda-09fa1a551ad7" />

<img width="465" height="306" alt="Scherm­afbeelding 2026-04-09 om 13 47 33" src="https://github.com/user-attachments/assets/b59370b8-8ad2-4032-924b-0a978d4574d0" />


# Zelfreflectie

Over het algemeen ben ik tevreden met het eindresultaat. Het ziet er goed uit en de belangrijkste dingen werken. Wel vind ik het jammer dat sommige functies niet helemaal goed werken. Tijdens het mergen kwamen we namelijk veel problemen tegen, en dat heeft invloed gehad op wat we uiteindelijk konden afmaken.

Als ik terugkijk, had ik een paar dingen anders kunnen doen. Zo had ik mijn wiki beter moeten bijhouden. Dat vergat ik vaak omdat ik druk bezig was met de code en daardoor zag ik de persoonlijke wiki een beetje over het hoofd. Ook had ik Marell in het begin meer kunnen helpen met de basisopmaak van de website. Daarnaast heb ik geleerd dat ik minder snel in paniek moet raken als iets niet werkt. Het is beter om rustig stap voor stap door de code te gaan, want uiteindelijk komt het meestal wel goed.

De samenwerking ging gelukkig heel goed. We konden makkelijk overleggen en elkaar helpen, en dat maakte het werken een stuk fijner.




