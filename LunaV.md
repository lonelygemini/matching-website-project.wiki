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
Searchbar toegevoegd aan de code en alle filter opties laten werken en ook een price range proberen toe te voegen maar dat lukte niet en uitleggen waarom.


# Week 7
***
Responsive gemaakt en error pagina gemaakt. En in en uitklap menu er van gemaakt met 2 jobcards uitklap en 3 jobcards inklap.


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





