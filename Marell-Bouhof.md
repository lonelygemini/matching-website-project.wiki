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
Toen Luna de kaartjes zo goed als af had ben ik begonnen aan de detail pagina. 

