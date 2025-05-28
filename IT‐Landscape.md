# IT-Landscape

## 1. Docker

### 1.1 Wat is Docker?

Docker is een programma waarmee je je website of app in een container stopt, samen met alles wat nodig is om het te laten werken. Zo kun je het makkelijk overal draaien, bijvoorbeeld online of op een andere computer.

### 1.2 Hoe download je Docker?

Als je Docker Desktop wilt downloaden, moet je eerst surfen naar [https://www.docker.com/](https://www.docker.com/)  
Op deze pagina zie je een blauwe knop staan met 'Download Docker Desktop'.  
![Schermafbeelding 2025-05-20 193026](https://github.com/user-attachments/assets/413983da-1842-4130-afc4-b1da4dc77555)

Als je daarover je muis zet, kan je kiezen tussen de Mac- of Windows-versie.  
Nadat je erop hebt geklikt, zie je zo'n tabblad verschijnen.  
![Schermafbeelding 2025-05-20 193937](https://github.com/user-attachments/assets/d8b483b0-481a-4fb7-a658-8cf8c1309e63)

Nadat je het hebt gedownload, moet je op de knop 'Close' drukken.

Daarna open je Docker Desktop (of het opent automatisch). Dan krijg je een inlogpagina zoals op de screenshot hieronder en moet je met je werk- of schoolemail inloggen. Als je nieuw bent, zal je waarschijnlijk een nieuwe Docker-account moeten maken.  
![Schermafbeelding 2025-05-20 194330](https://github.com/user-attachments/assets/527f86fa-902b-417f-9eb5-96dead04c1a8)

Nadat je bent ingelogd, ga je je rol moeten opgeven (wie je bent of wat je doet). Dus als je een student bent, moet je voor 'Student kiezen'.  
![Schermafbeelding 2025-05-20 194535](https://github.com/user-attachments/assets/186026e2-cb97-4531-b4df-191b357c65c2)

Daarna moet je ook aangeven waarom je Docker wilt gebruiken. In ons geval is dat 'Learning or teaching'.  
![Schermafbeelding 2025-05-20 194844](https://github.com/user-attachments/assets/e6e65903-f011-47a2-bd4e-2042fb01ffc0)

### 1.3 Wat is een Dockerfile?

Een Dockerfile is eigenlijk nodig om een Docker-container aan te maken, maar je kan ook zeggen hoe je die container wilt bouwen. Dus je kan bijvoorbeeld kiezen welke bestanden de container kopieert, welke commando's je wilt uitvoeren, wat er moet gebeuren als de container start, enzovoort.

Hieronder op de screenshot zie je een voorbeeld van een Dockerfile en er staat ook wat elke lijn doet.  
![Schermafbeelding 2025-05-20 200321](https://github.com/user-attachments/assets/536b0ba6-667b-440f-a9b4-5e10bf44087a)

### 1.4 Wat is een Docker Compose?

Een Docker Compose is heel handig voor een project met meerdere onderdelen. Stel je voor dat je project een databank en/of webserver heeft, dan kan je ze allebei gemakkelijk samen opstarten met Docker Compose en hoef je ze niet handmatig op te starten.

## 2. CMS

### 2.1 Mijn CMS-keuze

Voor dit project heb ik gekozen voor Grav als CMS. Grav is een flat-file CMS dat eenvoudig te gebruiken is en zeer geschikt is voor kleinere projecten, zoals dit CV-project.

Een belangrijk voordeel van Grav is dat het geen databank nodig heeft, waardoor de installatie en het beheer een stuk eenvoudiger zijn dan bij traditionele CMS’en zoals WordPress.

Ik heb Grav gebruikt in combinatie met Visual Studio Code als editor. De bestandenstructuur is overzichtelijk en de content wordt geschreven in Markdown, wat het bewerken van pagina’s erg toegankelijk maakt.

### 2.2 Opstart-instructies

Nu ga ik jullie stapsgewijs uitleggen hoe je Grav moet opstarten in VSCode. Ten eerste maak je een nieuwe map aan voor je project en open je die map in VSCode. Daarnaast kan je ook Docker Desktop direct openen.

Dan maak je een Docker Compose-file aan in je map in VSCode. Onderaan in de screenshot kan je zien hoe je die file noemt en wat er in verband met de code moet staan.  
![Schermafbeelding 2025-05-24 231148](https://github.com/user-attachments/assets/8e2d6bba-4c7d-48a2-ab24-d52430f88134)

Daarna schrijf je deze lijn in Git Bash, namelijk `docker-compose up -d` (Je Docker Desktop moet openstaan).  
![Schermafbeelding 2025-05-24 222803](https://github.com/user-attachments/assets/a2d3738c-8b25-4703-9251-b1bc1a622c40)

Nadat je dit in de Bash hebt getypt en als het succesvol is geïnstalleerd, zie je een nieuwe map verschijnen naast je `docker-compose.yml`, genaamd "grav-data".  
![Schermafbeelding 2025-05-24 231641](https://github.com/user-attachments/assets/053f2bf7-50d7-43de-a2ad-cac9d3463892)

### 2.3 Mijn CV-pagina

In dit onderdeel leg ik uit hoe ik mijn CV-pagina heb aangemaakt in Grav.

1. Navigeer in je projectstructuur naar de map: **grav-data/www/user/pages**
2. Maak daar een nieuwe map aan, bijvoorbeeld **03.cv**
3. In deze map maak je een bestand aan met de naam **default.md**. Dit is het Markdown-bestand waarin je de inhoud van je cv schrijft.  
   ![Schermafbeelding 2025-05-24 223452](https://github.com/user-attachments/assets/1acc27dc-7926-4576-bf02-f0fe9591108c)

4. Voeg nu je cv-inhoud toe aan `default.md`  
   ![Schermafbeelding 2025-05-24 232704](https://github.com/user-attachments/assets/14ae6233-fa36-4874-8690-edf5d9877eb8)

5. Ga daarna terug naar Docker Desktop. Als alles goed is gegaan, is de container al gestart. Je kunt nu je website openen via de link in Docker Desktop (meestal op poort 8080).  
   ![Schermafbeelding 2025-05-24 232900](https://github.com/user-attachments/assets/0e48cbfe-b6ee-49ff-a412-af9dcc44165c)

Bij de eerste keer dat je de site bezoekt, kan het zijn dat je eerst een admin-account moet aanmaken. Dit gebeurt omdat er nog geen beheerdersprofiel bestaat.  
Na het aanmaken van je account zie je de startpagina verschijnen:  
![Schermafbeelding 2025-05-24 225022](https://github.com/user-attachments/assets/cb5e44f2-eae3-4aaa-955a-e4b9e99be2b1)

In het menu bovenaan zie je nu "Curriculum Vitae" staan. Als je daarop klikt, word je doorgestuurd naar je CV-pagina. Zo ziet mijn pagina eruit:  
![Schermafbeelding 2025-05-24 225119](https://github.com/user-attachments/assets/5789c224-e0a9-4203-8e1a-e5a15bc01456)

## 3. MongoDB

### 3.1 Inleiding

MongoDB is een NoSQL-database die de gegevens in document-georiënteerd formaat opslaat, namelijk BSON (vergelijkbaar met JSON). Deze database gebruikt, in plaats van rijen en tabellen zoals bij relationele databases (zoals MySQL), collections en documents om de gegevens op te slaan.

Het wordt ook gebruikt door bekende bedrijven. Hier zijn er enkele:

* **Adobe**: Men gebruikt het voor cloud-based dataopslag
* **eBay**: eBay gebruikt MongoDB om zoekgeschiedenis en productinformatie op te slaan

### 3.2 Installatie

Om een MongoDB-container te maken met Docker, gaan we opnieuw een nieuwe map aanmaken en die map openen in VSCode. Daarna ga je ook een nieuwe Docker Compose aanmaken in je map en je kan dezelfde code nemen zoals in de screenshot.  
![Schermafbeelding 2025-05-25 180038](https://github.com/user-attachments/assets/ee4326f3-c7d5-4211-9a40-8dc50236bf1e)

Daarna moet je een nieuwe terminal openen en deze lijn typen: `docker-compose up -d`  
Nadat het succesvol is voltooid, zie je ook MongoDB verschijnen bij de containers in Docker Desktop.

### 3.3 Beheer

Er zijn verschillende methodes om de database te beheren, maar ik ga het via de CLI doen in VSCode. Dus je typt in de terminal deze regel:  
`docker exec -it mongodb mongosh -u admin -p admin123`  
(Als je de gebruikersnaam en het wachtwoord hebt aangepast in Docker Compose, moet je dat hier ook aanpassen).  
![Schermafbeelding 2025-05-25 215626](https://github.com/user-attachments/assets/7a174d75-4456-44ff-a826-51c18f71ad91)

Als alles correct is gedaan, bevind je je nu in de MongoDB-omgeving. Hier zijn enkele basiscommando's voor het gebruiken van MongoDB:

* `use mijnDB`: Met dit commando ga je naar een databank en kan je in die omgeving nieuwe gegevens aanmaken of opvragen
* `db.mijnCollectie.insertOne({ naam: "Jon", taal: "Nederlands" })`: Dit voegt gegevens toe aan een collectie; in dit geval is dat *mijnCollectie*
* `db.mijnCollectie.find()`: Dit geeft je alle gegevens van *mijnCollectie*

Op de afbeelding kan je ook zien hoe ik het heb gedaan:  
![Schermafbeelding 2025-05-25 223001](https://github.com/user-attachments/assets/5c078d7b-9016-41c2-8675-d1654a8a0caa)

## 4. CI/CD

### 4.1 Inleiding

CI/CD staat voor:

* **CI**: Continuous Integration  
* **CD**: Continuous Deployment

Het is een proces waarbij je project automatisch getest, gebouwd en gedeployed wordt telkens wanneer je je code aanpast. CI test en bouwt je code in een Docker-image, terwijl CD die image vervolgens online plaatst (bijvoorbeeld op een server of in de cloud).

### 4.2 Opdracht

Om te starten had ik een app nodig. We kregen er eentje cadeau via deze site:  
[https://docs.docker.com/get-started/02_our_app/](https://docs.docker.com/get-started/02_our_app/)

Op deze website staat alle informatie om de app naar je werkomgeving te kopiëren.

Ik heb een nieuwe map aangemaakt en geopend in VSCode. Vervolgens heb ik de stappen gevolgd van de website om de code lokaal te zetten. Daarna heb ik een Dockerfile aangemaakt met dezelfde inhoud als in de onderstaande screenshot:

![Dockerfile aanmaken](https://github.com/user-attachments/assets/ce41df22-9bc0-4b32-b96d-458e0f387391)

Daarna open je een nieuwe terminal en typ je:

```
docker build -t getting-started .
```

![Image builden](https://github.com/user-attachments/assets/5c928a49-58eb-483f-871a-8521271dc8ec)

Met dit commando maak je een Docker-image. Vergeet niet Docker Desktop te openen, anders lukt het niet. Als alles goed is gegaan, zie je de nieuwe image staan met de naam `getting-started`.

![Image zichtbaar in Docker](https://github.com/user-attachments/assets/854d6bfe-c20a-4c67-b32d-262a6897dd9d)

Vervolgens moet je ook een container aanmaken. Ik heb dit via Docker Desktop gedaan:

![Container maken](https://github.com/user-attachments/assets/15331c73-bf18-4fe4-a2e1-d68568dafd63)

Zodra de container draait, kun je je site bekijken. In mijn geval was het een todo-lijst app:

![Todo-lijst app](https://github.com/user-attachments/assets/57e0e47e-f868-4e4b-bac9-e9fc5a615742)

Daarna heb ik mijn code gepusht naar mijn GitHub-repository van IT-Landscape. Dit was nodig om de CI/CD-pipeline op te zetten.

Ga naar het tabblad **Actions** in je repository en configureer de volgende twee workflows:

* **Docker Image**
* **Publish Docker Container**

![Actions instellen](https://github.com/user-attachments/assets/2f689dd9-fecf-4c6d-9cc5-ccd9d18bee10)

Start met **Docker Image**. Klik op **Configure**, dan zie je een YAML-bestand. Druk rechtsboven op **Commit changes**.

![Committen van de workflow](https://github.com/user-attachments/assets/487472c2-6182-4646-8ab9-f7359d48fa07)

Nu verschijnt het bestand `docker-image.yml` in `.github/workflows/`:

![docker-image.yml](https://github.com/user-attachments/assets/0a6ae265-3aed-4e69-a956-4f11819cf3ba)

Configureer daarna ook de tweede actie: **Publish Docker Container**. In het tabblad **Actions** zie je nu dat er workflows zijn uitgevoerd of toegevoegd:

![Workflow succesvol](https://github.com/user-attachments/assets/3040d052-82c1-472e-8e66-d5acc7f0e2f2)

Ga naar het tabblad **Code**, en rechts zie je **Packages** met de naam van je repository. Als je daarop klikt, zie je een pagina met informatie. In mijn geval duurde het laden van de pagina erg lang:

![Package informatie](https://github.com/user-attachments/assets/ce7dd38a-c364-4c40-857c-7dc3e1726cec)

---

## 5. Odoo

### 5.1 Mijn ervaring met Odoo

Samen met mijn klasgenoot hebben we op zijn computer een Odoo-account aangemaakt (er waren problemen met de server, dus we werkten samen). We begonnen met de **Planning**-app. We voegden een paar werknemers toe en gaven hen elk een taak voor een specifieke dag.

![Planning voor werknemers](https://github.com/user-attachments/assets/54e290b4-85af-4db4-a2b2-fd189222de12)

Daarna bekeken we de module **Wagenpark**. Hier voegden we drie auto's toe en registreerden we ze.

![Auto's beheren](https://github.com/user-attachments/assets/d934f97b-b7ce-4b0f-82ee-27024783a9da)

We testten ook de **Verlof**-module. Hiermee kun je verlof aanvragen en de reden aangeven. Wij vroegen één verlofdag aan met een reden erbij.

![Verlof aanvragen](https://github.com/user-attachments/assets/5998fd77-3a7f-406e-9fbd-7667993588fa)

In de **Medewerkers**-module voegden we vier nieuwe medewerkers toe:

![Nieuwe medewerkers](https://github.com/user-attachments/assets/e5110a7e-034e-4a01-8924-8fb083daa182)

Bij de **Aanwezigheid**-module kun je aanduiden wie er aanwezig was tijdens vergaderingen of afspraken.

![Aanwezigheden aanduiden](https://github.com/user-attachments/assets/e5fd432c-1b99-4362-8391-35372e8e02f1)

Als administrator kun je ook een **To-dolijst** maken in een wekelijkse kalender. Hier kun je taken toewijzen aan je medewerkers of aan jezelf.

![To-dolijst](https://github.com/user-attachments/assets/80678c94-9219-45a9-9335-2c70a49f6e1c)

### 5.2 Mening

Ik vind dat Odoo een echte must-have is voor elk bedrijf. Het bevat alle noodzakelijke apps om overzicht te houden, zowel voor medewerkers als voor de werkgever.
