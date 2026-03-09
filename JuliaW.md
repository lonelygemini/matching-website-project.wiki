Dit is mijn persoonlijke wikipagina. Hier vertel ik over wat ik heb gedaan in dit project en de proces hiervan.

# API Careerjet
Voor JobConnect hebben we data nodig voor vacatures nodig om in de database te zetten in MongoDB. In https://www.careerjet.com/partners/api/ geeft het aan hoe de API in de project moet.

## API Key
Om eerst de API binnen onze code te krijgen, moeten we via CareerJet een Publisher Acount aanmaken en een link van de website sturen om de API-key te krijgen.

https://lonelygemini.github.io/matching-website-project/ werkt niet, en is niet een legaal website ervoor. Dus heb ik naar Render.com gegaan en daar de github website ge-upload naar jobconnect-5cvv.onrender.com, ik kreeg daarna de API-key.

## Overzicht
De lege cluster was gemaakt door Marell en zij heeft de .env gestuurd met de database inloggegevens zodat de groep binnen de database kan komen. In de .env file voeg ik de API-key toe zodat ik binnen CareerJet te komen. Daarna ga we naar de server.js en doen we de MongoDB setup met deze code:

Eerst had ik de import route gemaakt zodat we de data voor de jobs krijgen in onze database. Ik kreeg daarna wel veel errors, niet van fouten, maar omdat ik toegang moest vragen om de user-agent toe te voegen en de user-ip om te weten of de gebruiker geen scammer is.

Je import opties kan worden customized worden door de parameter values in te vullen in const url=
<img width="526" height="526" alt="image" src="https://github.com/user-attachments/assets/29b615f1-0200-4f48-a798-c743a84047dd" />


