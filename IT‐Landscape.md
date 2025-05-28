# IT-Landscape
## 1.Docker
### 1.1 Wat is docker?
Docker is een programma waarmee je je website of app in een container stopt, samen met alles wat nodig is om het te laten werken. Zo kun je het makkelijk overal draaien, bijvoorbeeld online of op een andere computer.
### 1.2 Hoe download je docker?
Als je docker desktop wilt downloaden, moet je eerst surfen naar https://www.docker.com/
Op dit pagina zie je een blauwe knop staan met 'Download Docker Desktop'. 
![Schermafbeelding 2025-05-20 193026](https://github.com/user-attachments/assets/413983da-1842-4130-afc4-b1da4dc77555)
Als je daarover je muis zet, kan je kiezen op tussen Mac of Windows versie.
Nadat je het hebt gedrukt, zie je zo een tabblad voorkomen.
![Schermafbeelding 2025-05-20 193937](https://github.com/user-attachments/assets/d8b483b0-481a-4fb7-a658-8cf8c1309e63)
Nadat je het hebt gedownload moet je op die knop 'Close' drukken. 

Achteraf open je Docker Desktop (Of gaat het automatisch open gezet). Dan krijg zo inlogpagina zoals op de screenshot onderaan en moet je met je werk- of schoolemail inloggen. Als je nieuw bent zal je waarschijnlijk een nieuwe Docker account moeten maken. 
![Schermafbeelding 2025-05-20 194330](https://github.com/user-attachments/assets/527f86fa-902b-417f-9eb5-96dead04c1a8)

Nadat je hebt ingelogd ga je je rol moeten zeggen (wie je bent of wat je doet). Dus als je een student bent moet je voor 'Student kiezen' kiezen.
![Schermafbeelding 2025-05-20 194535](https://github.com/user-attachments/assets/186026e2-cb97-4531-b4df-191b357c65c2)
Daarna moet je ook zeggen waarom je Docker wilt gebruiken. In ons geval is het 'Learning or teaching'.
![Schermafbeelding 2025-05-20 194844](https://github.com/user-attachments/assets/e6e65903-f011-47a2-bd4e-2042fb01ffc0)

### 1.3 Wat is een Dockerfile?
Dockerfile is eigenlijk nodig om een Docker-container aan te maken maar je kan ook zeggen hoe je die container wilt gebouwd worden. Dus je kan bijvoorbeeld kiezen welke bestanden dat de container kopieert naar de container, welke commando's dat je wilt uitvoeren, wat er nog moet gebeuren als de container start enzovoort. 
Hieronder, op de screenshot, zie je een voorbeeld van een Dockerfile en er staat ook wat elke lijn doet.
![Schermafbeelding 2025-05-20 200321](https://github.com/user-attachments/assets/536b0ba6-667b-440f-a9b4-5e10bf44087a)

### 1.4 Wat is een Dockercompose?
Een dockercompose is heel handig voor een project met meerdere onderdelen. Laat ons zeggen je project heeft een databank en/of webserver, dan kan je ze allebij gemakkelijk samen opstarten met dockercompose en moet je ze niet handmatig opstarten. 

## 2.CMS
### 2.1 Mijn CMS keuze
Voor dit project heb ik gekozen voor Grav als CMS. Grav is een flat-file CMS dat eenvoudig te gebruiken is en zeer geschikt is voor kleinere projecten, zoals dit CV-project.

Een belangrijk voordeel van Grav is dat het geen databank nodig heeft, waardoor de installatie en het beheer een stuk eenvoudiger zijn dan bij traditionele CMS’en zoals WordPress.

Ik heb Grav gebruikt in combinatie met Visual Studio Code als editor. De bestandenstructuur is overzichtelijk en de content wordt geschreven in Markdown, wat het bewerken van pagina’s erg toegankelijk maakt.

### 2.2 Opstart-instructies
Nu ga ik jullie stapsgewijs uitleggen hoe je Grav moet opstarten in VSCode. Ten eerste maak je een nieuwe map aan voor je project en open je je map in de VSCode. Daarnaast kan je ook Docker Desktop direct openen. 

Dan maak je Docker Compose file aan in je map in de VSCode. Onderaan in de screenshot kan je zien hoe je die file noemt en wat er in verband met de code moet staan.
![Schermafbeelding 2025-05-24 231148](https://github.com/user-attachments/assets/8e2d6bba-4c7d-48a2-ab24-d52430f88134)

Daarna schrijf je dit lijn in de Git Bash namelijk 'docker-compose up -d' (Je Docker Desktop moet open staan). 
![Schermafbeelding 2025-05-24 222803](https://github.com/user-attachments/assets/a2d3738c-8b25-4703-9251-b1bc1a622c40)

Nadat je het in de bash hebt getypt en als het succesvol is geïnstalleerd, zie je een nieuwe map verschijnen naast je docker-compose genaamd "grav-data".
![Schermafbeelding 2025-05-24 231641](https://github.com/user-attachments/assets/053f2bf7-50d7-43de-a2ad-cac9d3463892)


### 2.3 Mijn cv pagina
In dit onderdeel leg ik uit hoe ik mijn cv-pagina heb aangemaakt in Grav.

1. Navigeer in je projectstructuur naar de map: **grav-data/www/user/pages**
2. Maak daar een nieuwe map aan, bijvoorbeeld **03.cv**

3. In deze map maak je een bestand aan met de naam **default.md**. Dit is het Markdown-bestand waarin je de inhoud van je cv schrijft.

![Schermafbeelding 2025-05-24 223452](https://github.com/user-attachments/assets/1acc27dc-7926-4576-bf02-f0fe9591108c)

4. Voeg nu je cv-inhoud toe aan default.md
![Schermafbeelding 2025-05-24 232704](https://github.com/user-attachments/assets/14ae6233-fa36-4874-8690-edf5d9877eb8)

5. Ga daarna terug naar Docker Desktop. Als alles goed is gegaan, is de container al gestart. Je kunt nu je website openen via de link in Docker Desktop (meestal op poort 8080).
![Schermafbeelding 2025-05-24 232900](https://github.com/user-attachments/assets/0e48cbfe-b6ee-49ff-a412-af9dcc44165c)

Bij de eerste keer dat je de site bezoekt, kan het zijn dat je eerst een admin-account moet aanmaken. Dit gebeurt omdat er nog geen beheerdersprofiel bestaat.
Na het aanmaken van je account zie je de startpagina verschijnen:
![Schermafbeelding 2025-05-24 225022](https://github.com/user-attachments/assets/cb5e44f2-eae3-4aaa-955a-e4b9e99be2b1)
In het menu bovenaan zie je nu "Curriculum Vitae" staan. Als je daarop klikt, wordt je doorgestuurd naar je cv-pagina. Zo ziet mijn pagina eruit:
![Schermafbeelding 2025-05-24 225119](https://github.com/user-attachments/assets/5789c224-e0a9-4203-8e1a-e5a15bc01456)

## 3. MongoDB
### 3.1 Inleiding 
MongoDB is een NoSQL-database die de gegevens in document-georiënteerd formaat opslaat, namelijk BSON (vergelijkbaar met JSON). Dit database gaat in plaats van rijen en tabellen zoals bij relationele database (zoals MySQL), gebruikt MongoDB collections en documents om de gegevens op te slaan.
Het wordt ook door beroemde bedrijven, hier zijn er enkele van:
* Adobe: Men gebruikt het voor cloud-base dataopslag
* Ebay: Ebay gebruikt MongoDB om zoekgeschiedenis en productinformatie op te slaan

### 3.2 Installatie 
Om een MongoDB container te maken met docker gaan we terug een nieuwe map aanmaken en die map openen in VSCode. Daarna ga je ook nieuwe Docker compose aanmaken in je map en kan je dezelfde code nemen zoals bij de screenshot.
![Schermafbeelding 2025-05-25 180038](https://github.com/user-attachments/assets/ee4326f3-c7d5-4211-9a40-8dc50236bf1e)

Daarna moet je een nieuwe terminal aanmaken en schrijf je dit lijn: docker-compose up -d
Nadat het succesvol is voltooid, kan je ook mongodb zien voorkomen bij de containers van Docker Desktop. 

### 3.3 Beheer
Er zijn verschillende methodes om de database te beheren maar ik ga het langs de CLI doen van de VSCode. Dus je gaat in de terminal dit regel typen: docker exec -it mongodb mongosh -u admin -p admin123 (Als je de username en password hebt verandert op docker compose, ga je hier dan ook moeten veranderen).
![Schermafbeelding 2025-05-25 215626](https://github.com/user-attachments/assets/7a174d75-4456-44ff-a826-51c18f71ad91)

Als alles correct is gedaan, zal je je nu in de MongoDB omgeving bevinden. Hier zijn enkele basis commando's voor het gebruiken van MongoDB:
* **use mijnDB**: Met dit code ga je naar een databank en kan je in die omgeving nieuwe gegevens aanmaken of te wel aanvragen
* **db.mijnCollectie.insertOne({ naam: "Jon", taal: "Nederlands" })**: Dit gaat gegevens toevoegen aan een collectie in dit geval is het _mijnCollectie_.
* **db.mijnCollectie.find()**: Dit gaat je alle gegevens van _mijnCollectie_ terug geven. 

Op de afbeelding kan je ook zien hoe ik het gedaan
![Schermafbeelding 2025-05-25 223001](https://github.com/user-attachments/assets/5c078d7b-9016-41c2-8675-d1654a8a0caa)

## 4. CI/CD
### 4.1 Inleiding
CI/CD staat voor:
* CI: Continious Integration
* CD: Continious Deployment

Dit is een soort van proces die je project gaat testen, builden en deployen elke keer wanneer je je code verandert. CI gaat je code testen en gebuild in een Docker-image. Terwijl CD je code online gaat deployen (bv: naar een server, cloud,...)

### Opdracht
Nu om te starten, moest ik een app hebben en we hadden het eentje als cadeau gekregen, je kan het ook nemen uit dit website: **https://docs.docker.com/get-started/02_our_app/**
In dit website vind je al de informatie over hoe je die app in je VSCode moet zetten.

Dus ik had een nieuwe map aangemaakt en die geopend op VSCode, nadien moet je de stappenplan volgen van de website om de code naar je werkomgeving te kopiëren . Dan moet je een dockerfile aanmaken met dezelfde code zoals op de screenshot.
![Schermafbeelding 2025-05-27 140547](https://github.com/user-attachments/assets/ce41df22-9bc0-4b32-b96d-458e0f387391)

Je moet dan een nieuwe terminal openen en dit lijn typen: **docker build -t getting-started .**
![Schermafbeelding 2025-05-27 140805](https://github.com/user-attachments/assets/5c928a49-58eb-483f-871a-8521271dc8ec)

Met dit lijn maak je een image aan in je Docker Desktop dus vergeet niet de Docker programma te openen anders gaat het niet lukken.
Nadat het succesvol aangemaakt is, kun je nieuwe image zien staan met naam **getting-started**
![Schermafbeelding 2025-05-27 140908](https://github.com/user-attachments/assets/854d6bfe-c20a-4c67-b32d-262a6897dd9d)


Daarna moet je ook een container maken ervoor, ik persoonlijk heb het langs de Docker Desktop gemaakt (zie screenshot)
![Schermafbeelding 2025-05-27 143248](https://github.com/user-attachments/assets/15331c73-bf18-4fe4-a2e1-d68568dafd63)


Nadat je het hebt aangemaakt, heb je ook een container en kan je je site bekijken. Ik heb een Todo-list app.
![Schermafbeelding 2025-05-27 141057](https://github.com/user-attachments/assets/57e0e47e-f868-4e4b-bac9-e9fc5a615742)


Nadien heb ik mijn code ook naar mijn repository van IT-Landscape gepusht. Ik heb het gedaan zodat ik de CI/CD pipe kan aanmaken.
Ten eerste gaan we naar de **Actions ** deel bij je repository en gaan we die 2 actions (zie screenshot) moeten configureren namelijk: **Docker Image** en **Publish Docker Container **
![Schermafbeelding 2025-05-27 145510](https://github.com/user-attachments/assets/2f689dd9-fecf-4c6d-9cc5-ccd9d18bee10)


Ik ga eerst beginnen met **Docker Image** Dus als je op de **Configure** knopje drukt, word er nieuwe file getoond en moet je rechts bovenaan op de knop **Commit Changes** drukken en wordt deze file naar je repo gecommit. 
![Schermafbeelding 2025-05-27 145534](https://github.com/user-attachments/assets/487472c2-6182-4646-8ab9-f7359d48fa07)


Dan zie je in het map <je-map>/.github/workflow nieuwe bestand komen staan namelijk docker-image.yml
![Schermafbeelding 2025-05-27 145611](https://github.com/user-attachments/assets/0a6ae265-3aed-4e69-a956-4f11819cf3ba)

Nadat je dezelfde doet voor de andere action **Publish Docker Container**, kan je bij **Actions **zien dat er iets gemaakt of aangepast is. 
![Schermafbeelding 2025-05-27 162602](https://github.com/user-attachments/assets/3040d052-82c1-472e-8e66-d5acc7f0e2f2)

Als je nu naar de **Code **sectie gaat, zie je aan de rechterkant **Packages** staan met de naam van je repository. Als je op die package drukt, wordt er nieuwe pagina geopend en staat er alle soort informatie op die pagina. Voor mij zegt men dat het te lang neemt waardoor de pagina niet laadt. 
![Schermafbeelding 2025-05-27 163502](https://github.com/user-attachments/assets/ce7dd38a-c364-4c40-857c-7dc3e1726cec)

## 5. Odoo
### 5.1 Mijn ervaring met odoo
Ik en mijn klasgenoot hadden samen op zijn computer een nieuwe account gemaakt en enkele (waren enkele problemen met odoo server dus moest ik met het samenwerken). 
Ten eerste gingen wij naar de planning app. We hadden hierin enkele mensen toegevoegd en elk een taak meegegeven voor een dag.
![3 planning voor werknemers](https://github.com/user-attachments/assets/54e290b4-85af-4db4-a2b2-fd189222de12).

Nadien gingen we zien wat je bij **Wagenpark **kan doen. We hadden dan 3 nieuwe auto's aangemaakt en we hadden ze dan ook geregistreerd.
![3 auto's](https://github.com/user-attachments/assets/d934f97b-b7ce-4b0f-82ee-27024783a9da)

Daarna hadden we ook gekeken wat **Verlof **app doet. Hierin kan je aan je bedrijf melden dat je een verlofdag wilt nemen en kan je ook de oorzaak van je verlof meedelen. Wij hadden dan één verlofdag aangevraagd en ook de reden ervoor toegevoegd.
![3 verlof](https://github.com/user-attachments/assets/5998fd77-3a7f-406e-9fbd-7667993588fa)

Bij de **Medewerkers** afdeling kan je eender welke medewerk toevoegen of de informatie over een medewerker te weten komen. Ik en mijn klasgenoot hadden er in totaal 4 nieuwe medewerkers toegevoegd (zie screenshot).
![3 werknemers](https://github.com/user-attachments/assets/e5110a7e-034e-4a01-8924-8fb083daa182)

Dan gingen we ook kijken wat we bij **Aanwezigheid** afdeling kunnen doen. Daar zie je alle medewerkers staan en kan je dan zeggen of de medewerkers voor een afspraak/meeting aanwezig waren. 
![Aanwezigheid](https://github.com/user-attachments/assets/e5fd432c-1b99-4362-8391-35372e8e02f1)

Als administrator kan je dan ook een **To-dolijst** aanmaken. Je ziet een wekelijkse kalender staan en kan je taken uitdelen voor je medewerkers of voor jezelf. Je kan op screenshot zien hoe wij het hadden gedaan.
![Todo Lijst](https://github.com/user-attachments/assets/80678c94-9219-45a9-9335-2c70a49f6e1c)

### 5.2 Mening
Ik denk dat odoo en must is voor elke bedrijf omdat het alle benodigde apps heeft om alles in de ogen te houden zo wel voor de medewerkers als voor de baas.











