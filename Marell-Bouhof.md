# Wiki - Marèll Bouhof

# Week 4
In week 4 zijn we begonnen aan ons gezamelijke project. Ik heb de taak op mij genomen om de algemene code te schrijven waarmee wij allemaal aan de slag kunnen op onze eigen branch. Gezamelijk hebben we afspraken gemaakt voor GitHub en de code, dit hebben we tot nu toe samengesteld uit onze eigen ervaring en het advies uit het lesmateriaal. Ik denk dat wanneer we bezig zijn met de code er meer regels gaan vormen. 

## Algemene code & css
Julia W heeft de GitHub aangemaakt en ik heb een file gemaakt die geconnect is aan de main voor de code. De express setup & MongoDB setup heb ik gekopieerd van de lesopdrachten die werkte. Wanneer dit werkte heb ik de algemene css toegevoegd en het pull request aangevraagd voor de main. Dit ging goed.

Omdat ik nog niet zo goed gecommuniceerd had over de branches heeft Julia W wat code toegevoegd in de main, terwijl ik daarin aan het werken was voor de algemene code. Hierdoor kregen we een conflict, ik heb hier 20 minuten met Sonja aangezeten en uiteindelijk ook 10 minuten met Ivo. 

Gelukkig begrijp ik nu waar de fout lag, we hebben alle aanpassingen verwijderd en de main op slot gezet. Vervolgens heeft iedereen een nieuwe file gemaakt met hun eigen branch en de main opgehaald. Ik kreeg error dat ik niet met GitHub kon connecten, Sonja zei dat ik de data met een zip moest downloaden terwijl Ivo zei dat ik beter alles kon verwijderen en even helemaal opnieuw moest starten. 

Het tweede werkte het beste. Hierdoor heeft mijn team wel geleerd dat we echt alleen in onze eigen branches moeten werken. Ik ben blij dat dit aan het begin van het project gebeurden en niet wanneer we al alle code hadden. 

<img width="881" height="732" alt="Scherm­afbeelding 2026-03-08 om 14 20 06" src="https://github.com/user-attachments/assets/210e2c03-60bd-4393-a994-d17b99ed7f7f" />
<img width="500" height="697" alt="Scherm­afbeelding 2026-03-08 om 14 20 56" src="https://github.com/user-attachments/assets/ab315bde-a519-42f8-b5ce-5c807525b570" />
<img width="672" height="700" alt="Scherm­afbeelding 2026-03-08 om 14 20 25" src="https://github.com/user-attachments/assets/c72599a0-121d-443e-b3f0-ab8cad09f41e" />
<img width="458" height="614" alt="Scherm­afbeelding 2026-03-08 om 14 20 41" src="https://github.com/user-attachments/assets/12ea9921-781e-43e3-aae9-a03afb2a377f" />


### Meer classes gebruiken
Uit de feedback van week 4 kwam naar voren dat beter meer classes kunnen gebruiken van nth-of-type. Dit komt voornamelijk omdat we dynamische pagina's maken en de volgorde dus kan veranderen, dan gaat de css op de verkeerde section of element zitten. 

## Database gekoppelt aan VSC
Door het conflict met de branches was ik mijn code naar de database verloren. Ik kreeg steeds een foutmelding dat hij niet kon connecten, uiteindelijk bleek het een klein typfoutje in de .env te zijn. Ik heb hier wel goed van geleerd hoe je kan zien waar de fout lag. Door de data uit Mongo naast de data in .env te zetten kon ik duidelijk zien waar de typfout lag. 

## Gewerkt aan de schermen & stijlblad opgemaakt
Samen hebben we bedacht wat voor schermen er nodig zijn. Ik heb deze samen met Julia P ontworpen en ik heb een stijlblad in overleg gemaakt. Dit ging heel voorspoedig en we waren het gelijk met elkaar eens. We wouden hier allemaal niet te veel in blijven hangen, omdat we de code en het maken belangrijker vinden. 

## Sitemap gemaakt
Uit de feedback van week 3 gaf Ivo aan dat heb misschien handig is om een sitemap te maken. Dit hebben we ook gemaakt, vooral omdat dit handig  is om te begrijpen hoe de routes gaan werken in de code. Dit maakt het visueel overzichtelijk voor ons allemaal. 


# Week 5

## Overzicht pagina
Maandag ben ik begonnen met het overzicht pagina. Ik heb besloten eerst de de database op te halen in de juiste esj en dan pas de styling te doen. Ik begon aan de zoekbalk. Ik wist alleen niet hoe je een uitklapmenu werkte, uiteindelijk op aanraden van ChatGPT heb ik een if search gemaakt in plaats van alleen search. Hierdoor komt alleen de resultaten te zien wanneer je gezocht hebt. Dit heb ik in css opgemaakt als een uitklapmenu. 


## Github & foutcode

Vervolgens had ik code van Luna nodig om verder te werken. Echter begon hier de drama. De main fetchen werkte niet, waardoor Ivo moest uitleggen hoe dit op een logische manier moet. Maandag heb ik ervoor kunnen zorgen dat ik een pull request heb gestuurd die geaccepteerd is. De volgende dag wou ik samen met Julia onze code delen. Zij had een merge conflict, maar had haar eigen code doorgevoerd. 

Zo kwamen er achter dat we 2 losse database hebben en ze dus niet kunnen aanroepen in de client.connect, maar in elke route waar we de database in nodig hebben. Vervolgens is het ook belangrijk dat we bij elke ejs een eigen class gebruiken voor de css. Julia had haar form geen class gegeven waardoor mijn form er helemaal anders uitzag.  

Hierna wouden we allemaal los een pull request maken en dit mergen aan de main. Hier kwamen nog veel meer problemen. Zo veel dat ik het eigelijk niet meer weet, dit is het een beetje op een rij:
* pull request van main naar branch ipv andersom
* merge conflict niet goed oplossen
* Geen pull request via github doen
* etc


## Detail
Toen Luna de kaartjes zo goed als af had ben ik begonnen aan de detail pagina. Dit heb ik gedaan door de data op te halen en in de template de titel en overige informatie op te halen. Dit heb ik opgemaakt door Grid in css. Ik was weer een beetje vergeten hoe css werkte dus ik heb gekeken naar mijn code van front end begin dit jaar. Door MDN heb ik de algemene kennis weer een beetje opgekrikt. Soms is de uitstraling niet helemaal hoe ik wil, maar ik ga eerst focussen op dat alles goed werkt dan lang aan de css zitten. 

Ik ben er wel bewust van geworden dat ik classes nou eenmaal nodig heb voor de styling en het nth-of-type een beetje los moet maken. Ik probeer wel te focussen op responsive coderen al. 

Tijdens dat ik de partial van kaartjes in het overzicht & detail wou doen kwam ik erachter dat we de partials niet moeten indelen als html, maar gewoon als section, maar het is wel belangrijk dat de link naar css erin blijft. Hier liep ik wat langer of vast. 

**Detail pagina**

<img width="1350" height="708" alt="Scherm­afbeelding 2026-03-12 om 13 32 35" src="https://github.com/user-attachments/assets/48c7a0b5-e796-462c-959e-ce50b3dc62b0" />

**Code van detail**

<img width="730" height="655" alt="Scherm­afbeelding 2026-03-12 om 13 30 02" src="https://github.com/user-attachments/assets/8158758d-2e74-4755-b202-9ac88e039299" />
<img width="499" height="417" alt="Scherm­afbeelding 2026-03-12 om 13 29 40" src="https://github.com/user-attachments/assets/ac0f5c3f-a8f1-4ea0-86c7-9c0e732fb8c8" />
<img width="482" height="642" alt="Scherm­afbeelding 2026-03-12 om 14 00 56" src="https://github.com/user-attachments/assets/8b288735-68a1-4170-8f06-6b879ebecaa0" />


**Overzicht pagina tot nu toe**

<img width="1299" height="573" alt="Scherm­afbeelding 2026-03-12 om 14 05 55" src="https://github.com/user-attachments/assets/d1aa4c5b-933c-4008-939a-9f6d9440f4c7" />
<img width="1387" height="682" alt="Scherm­afbeelding 2026-03-12 om 14 31 56" src="https://github.com/user-attachments/assets/95a5aa64-9584-4e1d-96bf-b051ab9537b0" />



**Code van overzicht**

<img width="636" height="656" alt="" src="https://github.com/user-attachments/assets/f3236d38-b802-490c-940d-432656301732" />
<img width="730" height="655" alt="" src="https://github.com/user-attachments/assets/be1cd6db-7803-4947-b245-e83f1c2ef6e4" />
<img width="486" height="508" alt="" src="https://github.com/user-attachments/assets/4bd0fbbe-fc56-4f85-8eba-e9eb7c5c69cb" />
<img width="456" height="671" alt="" src="https://github.com/user-attachments/assets/42f9a2d8-17c5-4d63-983b-bbe71864b826" />
<img width="429" height="515" alt="" src="https://github.com/user-attachments/assets/d5c253ce-72ef-4430-87eb-b3bf9c2061cb" />



# Week 6

## License, Readme & ESlint

Uit de feedback van Ivo in week 5 kwam naar voren dat we nog geen license hebben toegevoegd en de Readme nog moeten aanvullen. Dit heb ik maandag allemaal toegevoegd. Ik heb onderzoek gedaan naar andere Readme's wat er meestal in staat. Hieruit heb ik een lijstje gemaakt wat ik ga schrijven. De demo en to-do lijst kan pas aan het einde van het project toegevoegd worden. Ik heb alles zo veel goed mogelijk uitgelegd voor andere developers. In de 2de les van de dag heeft Ivo nog uitgelegd wat in de Readme moest komen, hierdoor heb ik nog een aantal dingen toegevoegd zoals Contributing, Code of Conduct en license.

Bron voor readme: https://www.freecodecamp.org/news/how-to-write-a-good-readme-file/
De license heb ik toegevoegd door eentje te zoeken bij https://choosealicense.com/

Wij hebben besloten voor de MIT license te gaan, aangezien onze Github open is en iedereen pull request zou kunnen doen. In de contributing heb ik wel uitgelegd dat alleen een teamlid van Team 4 een pull request kan goedkeuren. Ik heb nog nooit een Readme geschreven, dus ik vond het erg leerzaam om dit te doen. 

Vervolgens heb ik in ons project een ESlint toegevoegd aan de javascript. Ik heb nog geen rules toegevoegd, dit wil ik later toevoegen nadat we hebben besproken waar wij de meeste fouten maken. We hebben nu alleen 3 fouten op onze server staan, omdat we een paar const hebben aangeroepen maar nooit gebruiken. Later kunnen wij kijken of we deze kunnen weghalen. 

<img width="520" height="91" alt="" src="https://github.com/user-attachments/assets/618e5bac-eced-44bc-b4ca-01e6018c4ef2" />

## Styling overzichtpagina & populair searches
Deze week heb ik ook het overzichtpagina kunnen afronden. Ik heb de populair searches buttons laten werken. Wanneer je nu op een knop klikt, ga je naar het filterpagina waar de filter al toegepast is. Ik wist niet echt hoe is dit voor elkaar zou moeten krijgen, ik heb aan ChatGPT gevraagd wat voor manier dit het makkelijkste is om te doen. Hij gaf aan dat elke knop eigelijk gewoon een linkje naar is naar de filterpagina waar het filter toegepast is. Dit linkje heb ik in de href gezet, maar hij linkte alleen naar de filterpagina en niet dat de filteroptie actief is. Ik miste in de EJS van de filterpagina een if statement als de condition waar is dan checked hij de knop aan. Toen ik dit had toegevoegd deed hij het. Eigelijk is heb best simpel. 

EJS overzicht: <a href="/filter?company=BOLD Company">BOLD company</a>
EJS filterpagina: <%= filters.company === "BOLD Company" ? "checked" : "" %>>>

Toen alles werkte ben ik begonnen aan de opmaak. Ik wou de h1 tekst en eerst p in het midden en andere kleur. Toen ik deed deed gingen ook de h1 van kaartjes mee in de styling. Ik wil niet nog steeds zo min mogelijk classes gebruiken dus ik probeerde het met nth-of-type, maar dit werkte niet. Ik wist zeker dat er een andere oplossing zou zijn dan alleen een nieuwe class aanmaken. Ik ging terug naar mijn css van front end development (ik neem deze code vaak als voorbeeld, omdat ik hier veel met css heb gewerkt zonder classes). Toen ontdekte ik weer > en +, ik was dit helemaal vergeten. > in voor de eerste volgende child element in dit specifieke parent. + is een combinatie van dezelfde child in 1 parent. Omdat de h1 van kaartje niet in een section staat kon ik gewoon .overzicht section h1 + p doen. Ik wil aan het einde van het project door mijn css code ga om te kijken of ik niet onnodig classes gebruik. 

Daarnaast heb ik een achtergrond afbeelding (gemaakt op Canva) toegevoegd voor een mooiere styling. Ik heb de background op fixed gezet, anders ging hij veranderen als je de zoekbalk ging gebruiken. 

<img width="312" height="332" alt="Scherm­afbeelding 2026-03-20 om 12 43 56" src="https://github.com/user-attachments/assets/06fac6d6-6e46-4ee1-adcf-8a81f6bcb7ee" />

<img width="1412" height="694" alt="" src="https://github.com/user-attachments/assets/c8d21d19-fce7-4137-ac3c-cc6aa3a941fc" />


Voor extra styling heb ik op de index een video toegevoegd als achtergrond, deze video is een copyright vrije video van het internet. Ik had voor mijn front end website ook een video achtergrond dus ik heb deze code als voorbeeld kunnen nemen. 


## Toegankelijkheid

Ik wil de toegankelijkheid verbeteren door de website responsive te maken. Mijn overzicht pagina is al responsive. Nu wil heb ik de header en footer ook responsive gemaakt. Voor de header had ik hier een hamburger menu voor nodig. Deze code heb ik ook van mijn Front end website. 

<img width="456" height="439" alt="Scherm­afbeelding 2026-03-20 om 12 47 13" src="https://github.com/user-attachments/assets/692871af-7e67-46f2-93a9-2221833edb12" />
<img width="363" height="678" alt="Scherm­afbeelding 2026-03-20 om 12 47 51" src="https://github.com/user-attachments/assets/3e0cecb6-f30f-416d-bff3-c04ee13410ee" />
<img width="428" height="611" alt="Scherm­afbeelding 2026-03-24 om 16 26 04" src="https://github.com/user-attachments/assets/35f73332-aa0e-4d76-916a-3576274ff162" />


## Merge conflict css
We hadden elkaar code nodig voor de verdere uitwerking. Tijdens het mergen kwamen we er achter dat de stijlen van onze pagina's waren veranderd door de code van Julia W. We hebben samen met de 4e alles besproken en gekeken waar de foute lagen. Julia W had een form action nodig voor haar code van favorieten in de kaartjes. Hierdoor zagen al onze kaartjes er heel anders uit. We moesten dus allemaal los bij onze pagina deze code weer verbeteren. We hadden ook wat conflicten door algemene stijlingen. 

Het is echt belangrijk dat wanneer we elkaars code aanpassen wij dit goed communiceren en kijken of dit geen negatief effect heeft om de code van iemand anders. Gelukkig hebben we dit goed kunnen beschrijven.


# Week 7 
## Responsive maken
Voor de toegankelijkheid van de website heb ik alle pagina's responsive gemaakt. Zo is hij op telefoon ook te gebruiken. Ik heb dit gedaan door @media(max-width: 800px). Omdat ons ontwerp niet heel moeilijk is heb ik vooral de grid en flexbox weggehaald zodat alles onder elkaar komt. Bij de inlog en registratie formulier moest ik de maten wat aanpassen. 

<img width="465" height="567" alt="Scherm­afbeelding 2026-03-24 om 16 25 01" src="https://github.com/user-attachments/assets/44c04954-30ce-40a8-bbbd-f73f1b67c10c" />
<img width="441" height="646" alt="Scherm­afbeelding 2026-03-24 om 16 25 25" src="https://github.com/user-attachments/assets/ab870ec3-d2b0-42d1-9a3f-dcbc6264e2e3" />


## Dark light mode
Ik heb een een dark light mode toegevoegd aan de website. Dit was wat moeilijker dan verwacht. Gelukkig hebben we alle kleuren in de root staan, ik heb aan chatGPT gevraagd om alle kleurcodes het tegenovergestelde te geven. Deze heb ik op de body.dark-mode gezet. Ik heb al eerder een switch gemaakt, maar ik wou nu ook dat de afbeeldingen mee gingen veranderen. Uiteindelijk was dit heel makkelijk te doen door een body.dark-mode class op de pagina of section die anders moet zijn. Ik heb een eventlistener in javascript gezet dat wanneer de darkmode is ingeschakeld hij de foto's van de header aanpast. Dit is een makkelijke manier wat dingen aanpassen die ik zeker vaker wilt gebruiken.

<img width="1436" height="698" alt="Scherm­afbeelding 2026-03-24 om 16 28 13" src="https://github.com/user-attachments/assets/5dc8c1e3-221e-459d-877c-b95375e23df7" />
<img width="339" height="679" alt="Scherm­afbeelding 2026-03-24 om 16 31 58" src="https://github.com/user-attachments/assets/598aa351-6729-42ce-9ef6-fe85d908099c" />
<img width="412" height="80" alt="Scherm­afbeelding 2026-03-24 om 16 32 41" src="https://github.com/user-attachments/assets/c57a35f4-c010-484f-938f-fa82b3d95ae4" />
<img width="473" height="372" alt="Scherm­afbeelding 2026-03-24 om 16 33 28" src="https://github.com/user-attachments/assets/e7ffa37f-619f-4d26-9604-ea58d831218d" />

Ik heb ook de video toegevoegd aan de index pagina voor een professionelere uitstraling. Ik heb al eerder een video toegevoegd als achtergond, dus ik heb deze code herbruikt. Hierdoor was het makkelijk. Daarnaast heb ik een javascript code toegevoegd om een animatie op alle p en h1 te krijgen, zodat het mooi inlaad. 

## Github error
Wanneer ik mij code wou mergen heb ik per ongeluk de main naar mijn branche gedaan in plaats van andersom. Ik was hierdoor al mijn code kwijt geraakt. Door onderzoek op het internet ben ik erachter gekomen dan je via de TimeLine in VSC kan zien wat je allemaal aangepast hebt, zo heb ik al mijn code weten terug te zetten. Gelukkig. 

Toen ik dit gemerged had in de main was de styling van de andere pagina's helemaal verkeerd. Door te inspecteren in de browser kwam dit door wat classes die ook op andere pagina's gingen werken. Toen ik dit had weggehaald heb ik met Julia P en Julia W allemaal een pull request gedaan om elkaars code goed te hebben. Toen we dit gedaan hadden was al onze code weer verkeerd gestyled......... Font was weg, padding was anders, streep onder alle tekst, link naar profiel weg. Helemaal klaar mee.

Uiteindelijk heb ik weer allemaal opnieuw gestyled, door inspecteren te gebruiken. Dit ging gelukkig sneller dan verwacht. Wanneer ik alles in de main ging zetten was de styling weer anders wanneer je inlogt. Na even wachten ging dit weg. Ik had samen met Julia P de code in verkeerd was aangepast en nu klopt het weer. 


# Week 8
## Eslint uitbereiden
Ik had Eslint al eerder toegevoegd, maar nog geen regels aangemaakt. Ik heb eerst opgezocht welke regels ik nodig had voor de JS. Dit heb ik gedaan via deze bron: https://eslint.org/docs/latest/rules/. De structuur van de config was voor mij nog onbekend dus ik heb veel online gekeken hoe andere het deden. Voordat ik de rules aanmaakte kreeg ik alleen error bij de server dan een aantal woorden undefined waren, voor de rest niks ergs. Toen ik de rules ging toevoegen kreeg ik geen problems meer te zien. Dit kwam omdat ik niet de file van js had aangeroepen in deze regel; files: ['**/*.ejs', '**/*.html', '**/*.js']. Toen ik de eslint ging runnen in de terminal kreeg ik veel errors te zien, maar deze waren niet in het vak van problems te zien. Heel onoverzichtelijk voor mij. Uitendelijk had ik er met Ivo naar gekeken en die wist ook niet wat het probleem was, omdat alles wat ik deed goed leek. Na VSC helemaal te sluiten en opnieuw op te starten deed hij het wel opeens weer. 

<img width="485" height="529" alt="Scherm­afbeelding 2026-03-30 om 12 39 18" src="https://github.com/user-attachments/assets/fc0602b3-15c3-4afe-936a-9cc6a1280edb" />
<img width="485" height="258" alt="Scherm­afbeelding 2026-03-31 om 14 59 36" src="https://github.com/user-attachments/assets/463ddcdb-06ae-48ca-b557-2f820f163d0a" />

Toen ik deze problems te zien kreeg heb ik ook een rule aangemaakt an undefinied niet uitmaakt, anders moesten we veel code veranderen. Hier kunnen we in de toekomst wel wat aan doen. De overige problems heb ik handmatig allemaal opgelost. Het was veel ; "" ipv '' en inspringen verkeerd. Nu hebben we geen problems meer. 

Ik heb ook rules aangemaakt voor html en ik wou deze problems bekijken, maar omdat het bestand ejs niet als html ziet zie je deze problemen niet. Ik had hier Ivo weer om hulp gevraagd, maar die wist zelf hier ook geen raad mee. Danny had het wel eens gedaan, maar die gaf aan dat dat ingewikkeld is. Uit aanbeveling van Ivo heb ik dit laten liggen vanwege de tijdsdruk. In de toekomst zou ik zeker willen weten hoe dit op html of css werkt. 


## Responsive opnieuw
Tijdens het mergen op maandag hebben we weer gehad dat de styling aangepast werd. Dit was bij het overzicht pagina en mijn responsive code was helemaal weg. Ik heb in mijn vorige branches gekeken of ik de code terug kon vinden via de timeline, maar nergens was deze te zien. Ik denk dat hij verloren is gegaan tijdens de merge conflict op te lossen. We hebben dus afgsproken wanneer we een merge conflict hebben die gezamenlijk op te lossen. Dit deden we al, maar toch niet goed genoeg dus. 

Ik heb de profiel pagina, favorieten, inlog & registratie opnieuw responsive gemaakt. 


## overzicht pagina
Het overzichtpagina was ook veranderd door het mergen. Ik heb dit samen met Luna opgelost. Het was ingewikkeld om de search bar van het overzicht te kopiëren naar, we waren vergeten de action veranderen naar de juiste ejs hierdoor ging de knop van filter naar overzicht. 
Ook hebben ze een aparte styling gekregen omdat hij rechts gecentreerd moet in de filterpagina ipv overzicht. Wij kregen ook de ul niet rechts uitgelijnd, door Sonja hebben we margin-left: auto; gebruikt wat de oplossing was. Door position: absolute; z-index: 9999; kwam de ul boven de  jobcards. Door w3schools hebben we dit gevonden. 


<img width="1413" height="616" alt="Scherm­afbeelding 2026-04-01 om 12 33 06" src="https://github.com/user-attachments/assets/4b416d7f-80d2-4fec-9bb8-eab583741
<img width="450" height="285" alt="Scherm­afbeelding 2026-04-01 om 12 40 18" src="https://github.com/user-attachments/assets/0561bde7-919e-488f-8978-00413fc864cc" />
f95" />

wanneer de filter dicht ging moet de kaartjes 3 naast elkaar hebben en als hij open is 2 kaartjes. Uiteindelijk kwam dit door de aantal fr. Bij beide stonden er 3 in plaats van 2. Ik heb dit wel lang moeten uitzoeken. Uiteindelijk heb ik in chatGPT moeten zetten om te begrijpen waar de fout zat. De overige styling problemen heeft Luna zelf opgelost. 

## Light house

Voor de toegankelijkheid hebben we onze eigen pagina's gecheckt in Lighthouse. De beoordeling was al hoog, maar ik heb een aantal dingen aangepast om het nog hoger te krijgen, zo heb ik bij de missende images een alt toegevoegd en bij de toggle van dark light mode en label tekst toegevoegd voor de Accessibility. Ik wist niet dat Light house bestond, ik vind het erg handig en ga dit zeker vaker gebruiken. 

<img width="596" height="416" alt="Scherm­afbeelding 2026-03-26 om 14 07 21" src="https://github.com/user-attachments/assets/8004cc50-81b1-4a52-ab6b-8726c5da5cbd" />
<img width="704" height="479" alt="Scherm­afbeelding 2026-03-31 om 13 38 24" src="https://github.com/user-attachments/assets/48913327-bdd0-4fa1-b477-e67376bcead9" />
<img width="715" height="430" alt="Scherm­afbeelding 2026-03-31 om 13 25 46" src="https://github.com/user-attachments/assets/d0a914af-bd00-461a-96ad-0bebe5f46030" />
<img width="436" height="115" alt="Scherm­afbeelding 2026-03-31 om 13 29 52" src="https://github.com/user-attachments/assets/f3198137-a914-4ad5-8359-e9c044c733be" />



## Favorieten functie
Bij de laatste merging in de functie van de favorieten pagina niet meer goed gaan werken. De code wat nu niet werkt is als je niet bent ingelogd dat je naar de inlog pagina word gestuurd wanneer je op 'toevoegen aan favorieten drukt' en wanneer je bent ingelogd de knop van 'toegevoegd aan favorieten' niet meer kunt uitschakelen.  

Wij kwamen er zelf niet uit dus we hebben hier samen met Ivo naar gekeken. Hij had met tekeningen uitgelegd hoe onze server werkt en waarom een knop laten werken met alleen inloggen moeilijker is dan een hele pagina. Hierdoor leer ik veel, ook hoe ik kan zien waar de fout ligt. Door de console keken we of de users en data juist gevonden werd, dit was zo. Uiteindelijk bleek het niet kunnen uitzetten van de knop aan de res.redirect te liggen in plaats van een res.json. Het checken dat iemand ingelogd is moet via het kaartje.ejs gebeuren en niet de favorites pagina. Dit heb ik toegevoegd. 

Julia W heeft ervoor gezorgd dat de remove knop weer werkte.


<img width="477" height="145" alt="Scherm­afbeelding 2026-04-01 om 13 14 33" src="https://github.com/user-attachments/assets/cb8a9f47-217d-4ff5-bf10-ad507682f5a3" />

<img width="668" height="329" alt="Scherm­afbeelding 2026-04-01 om 13 14 01" src="https://github.com/user-attachments/assets/920d1cfa-e6db-4d17-a2c1-a169a5b1ca96" />


