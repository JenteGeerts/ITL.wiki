# **Docker**
## Inleiding
We kunnen docker best uitleggen adhv een praktisch scenario: je wilt een app die je hebt ontwikkeld delen met een vriend vanop afstand. Hiervoor moet die vriend dan al het juiste operating systeem, softwareplatformen, libraries en versies nodig hebben om je app te runnen. Dit kan opgelost worden met Virtuele Machines maar het nadeel hiervan is dat ze erg zwaar zijn om maar een app te draaien en erg belastend zijn voor je systeem als je meerdere apps wilt draaien. De oplossing: containers! Een container kan je zien als een soort middenweg tussen een app op je native operating systeem te draaien en op een VM. Ze zijn licht en hebben hun eigen operating systeem samen met de juiste software en versies om je app te draaien. Docker is dus uiteindelijk de tool om containers op te starten, bewerken en te runnen.

## Installatie Docker Desktop (Windows 11)
1. Om docker te kunnen gebruiken moet je het eerst installeren via [deze link.](https://www.docker.com/products/docker-desktop/)

2. Vervolgens klik je op Download Docker Desktop en wacht je tot de download voltooid is om de installer te runnen.
<img width="885" height="611" alt="Screenshot_1" src="https://github.com/user-attachments/assets/67a5da8d-2fd1-41ce-aa13-cddc8a40b570" />

3. Druk hier op ok en wacht even, druk vervolgens op close en ga naar je bureaublad om Docker Desktop te openen.
<img width="1587" height="902" alt="image" src="https://github.com/user-attachments/assets/f1497c9e-346f-48d4-9411-3054c6e8bcb9" />
4. Vervolgens druk je op Sign Up en maak je een nieuw account aan tenzij je er al eentje hebt, dan klik je op sign in.

<img width="1581" height="897" alt="image" src="https://github.com/user-attachments/assets/c81e2ae5-1328-40a0-8bfa-11bc7e617b78" />

5. Je kan na het aanmaken of inloggen kiezen wat je rol is en waarvoor je Docker wilt gebruiken of je kan op Skip klikken.

6. Je hebt nu Docker Desktop succesvol geïnstalleerd!

## Basiscommando's
### Docker build
Voor je een container kan laten opstarten moet je eerst de container image builden. Door dit commando gaat docker zoeken naar de Dockerfile in je project en gaat die opbouwen adhv de instructies die erin staan. Je geeft ook best een flag -t mee met de naam als parameter zodat de image iets meer leesbaar is. Als laatste geef je ook het pad mee naar de Dockerfile, als de file in je working directory zit typ je gewoon ".".

`docker build -t getting-started .`

### Docker run
Om een container te starten gebruik je het commando docker run. Je kan aan dit commando ook een paar flags en parameters meegeven. 
docker run -d zorgt er bijvoorbeeld voor dat je container in detached mode opstart wat betekent dat hij in de achtergrond draait. Dit zorgt ervoor dat je meerdere containers kan draaien tegelijkertijd zonder dat het je terminal blokkeert. Je kan ook de flag -p meegeven waardoor je een parameter moet meegeven die de poort aangeeft waarop de container zal draaien. Ten slotte geef je ook de naam van de container mee die je wilt draaien. Een voorbeeld van dit commando is:

`docker run -dp 3000:3000 getting-started`

### Docker ps
Eens je applicatie loopt kan je natuurlijk ook meerdere apps laten runnen in verschillende containers. Om te bekijken hoeveel containers je hebt lopen kan je gebruik maken van het volgende commando. Hierbij kan je ook de id's zien en de namen van de containers.

`docker ps`

### Docker stop & docker rm
Eens je app aan het lopen is kan je deze niet live updaten, je moet hiervoor je container even stoppen en heropstarten. Dit doe je door volgende commando's uit te voeren zodat je container stopt en je image verwijderd wordt. Je hebt hiervoor wel telkens de container id voor nodig, die kan je vindt met behulp van het vorige commando.

`docker stop <container-id>`

`docker rm <container-id>`

## Dockerfile
Een dockerfile is de basis bij het gebruiken van images en containers. In de dockerfile staat namelijk een lijst van instructies hoe een bepaalde image moet opgebouwd zijn, het is dus het soort van DNA. In deze file staan commando's regel per regel uitgetypt zodat docker ze ook een voor een uitvoert. Deze instructies kunnen bestaan uit welke environment, dependencies, files te gebruiken maar ook welke poort ze moeten gebruiken of welke commando's ze moeten uitvoeren. Hieronder staat een dockerfile lijn per lijn beschreven.

`FROM python:3.13` --- Selecteert de juiste versie van Python

`WORKDIR /usr/local/app` --- Stelt de working directory in

`COPY requirements.txt ./` --- Kopieert de requirements file

`RUN pip install --no-cache-dir -r requirements.txt` --- Installeert de dependencies voor de app

`COPY src ./src` --- Kopieert de code

`EXPOSE 8080` --- Stelt poort 8080 in als uitzendpoort

`RUN useradd app` --- Runt het commando om een gebruiker toe te voegen aan de app

`USER app` --- Stelt de gebruiker in

`CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080"]` --- Voert de gespecificeerde commando's uit

## Docker compose (up/down)
Docker compose is een tool om verschillende docker containers tegelijkertijd te runnen. Dit is bijvoorbeeld handig wanneer je een web applicatie maakt die zijn data in een database stopt. Een container zal dan de web app hosten en de andere zal dan de database runnen. Je kan deze services beheren in de docker-compose.yml file (hieronder een voorbeeld). Het grote voordeel is dus dat je niet elke container apart moet builden, opstarten, stoppen en verwijderen wanneer je een aanpassing wilt doen. Een ander pluspunt is dat in het geval dat je een complexere servicestructuur hebt dat je door docker compose die structuur veel makkelijker kan schalen en andere services aan kan toevoegen. Het commando om de docker-compose file uit te voeren en stop te zetten zijn dus respectievelijk:

`docker compose up` en `docker compose down`

Een voorbeeld van een docker-compose.yml file die een node app linkt met een sql database waarbij de gegevens opgeslagen blijven in een volume.

`services:` --- Geeft aan dat elke regel onder deze een container aanmaakt

`   web:` --- Definieert de web container

`      build: .` --- Zoekt achter een dockerfile in de huidige directory om een image te bouwen 

`      ports:`

`       - "8080:8080"` --- Geeft aan op welke poort de container moet draaien

`   db:` --- Definieert de database container

`      image: "mysql"` --- Zoekt op docker hub naar een mysql imag

`      environment:` --- Definieert de environment variabelen die worden doorgegeven aan de container

`         MYSQL_ROOT_PASSWORD: password` --- Stelt het root paswoord in 

`      volumes:`

`       - db-data:/foo` --- Verbindt een docker volume met de foo directory in de mysql container


`volumes:`

`   db-data:` --- Definieert een docker volume dat docker compose kan beheren 
