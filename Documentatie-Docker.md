# **Docker**
## Inleiding
We kunnen docker best uitleggen adhv een praktisch scenario: je wilt een app die je hebt ontwikkeld delen met een vriend vanop afstand. Hiervoor moet die vriend dan al het juiste operating systeem, softwareplatformen, libraries en versies nodig hebben om je app te runnen. Dit kan opgelost worden met Virtuele Machines maar het nadeel hiervan is dat ze erg zwaar zijn om maar een app te draaien en erg belastent zijn voor je systeem als je meerdere apps wilt draaien. De oplossing: containers! Een container kan je zien als een soort middenweg tussen een app op je native operating systeem te draaien en op een VM. Ze zijn licht en hebben hun eigen operating systeem samen met de juiste software en versies om je app te draaien. Docker is dus uiteindelijk de tool om containers op te starten, bewerken en te runnen.

## Installatie Docker Desktop (Windows 11)
1. Om docker te kunnen gebruiken moet je het eerst installeren via [deze link.](https://www.docker.com/products/docker-desktop/)

2. Vervolgens klik je op Download Docker Desktop en wacht je tot de download voltooid is om de installer te runnen.
<img width="885" height="611" alt="Screenshot_1" src="https://github.com/user-attachments/assets/67a5da8d-2fd1-41ce-aa13-cddc8a40b570" />

3. Druk hier op ok en wacht even, druk vervolgens op close en ga naar je bureaublad om Docker Desktop te openen.
<img width="1587" height="902" alt="image" src="https://github.com/user-attachments/assets/f1497c9e-346f-48d4-9411-3054c6e8bcb9" />
4. Vervolgens druk je op Sign Up en maak je een nieuw acount aan tenzij je er al eentje hebt, dan klik je op sign in.

<img width="1581" height="897" alt="image" src="https://github.com/user-attachments/assets/c81e2ae5-1328-40a0-8bfa-11bc7e617b78" />

5. Je kan na het aanmaken of inloggen kiezen wat je rol is en waarvoor je Docker wilt gebruiken of je kan op Skip klikken.

6. Je hebt nu Docker Desktop succesvol geïnstalleerd!

## Basiscommando's
### Docker build
Voor je een container kan laten opstarten moet je eerst de container image builden. Door dit commando gaat docker zoeken naar de Dockerfile in je project en gaat die opbouwen adhv de instructies die erin staan. Je geeft ook best een flag -t mee met de naam als parameter zodat de image iets meer leesbaar is. Als laatste geef je ook het pad mee naar de Dockerfile, als de file in je working directory zit typ je gewoon ".".

`docker build -t getting-started .`

### Docker run
Om een container te starten gebruik je het commando docker run. Je kan aan dit commando ook een paar flags en parameters meegeven. 
docker run -d zorgt er bijvoorbeeld voor dat je container in detached mode opstart wat betekend dat hij in de achtergrond draait. Dit zorgt ervoor dat je meerdere containers kan draaien teglijkertijd zonder dat het je terminal blokkeert. Je kan ook de flag -p meegeven waardoor je een parameter moet meegeven die de poort aageeft waarop de container zal draaien. Ten slotte geef je ook de naam van de container mee die je wilt draaien. Een voorbeeld van dit commando is:

`docker run -dp 3000:3000 getting-started`

### Docker ps
Eens je applicatie loopt kan je natuurlijk ook meerdere apps laten runnen in verschillende containers. Om te bekijken hoeveel containers je hebt lopen kan je gebruik maken van het volgende commando. Hierbij kan je ook de id's zien en de namen van de containers.

`docker ps`

### Docker stop & docker rm
Eens je app aan het lopen is kan je deze niet live updaten, je moet hiervoor je container even stoppen en heropstarten. Dit doe je door volgende commando's uit te voeren zodat je container stopt en je image verwijdert word. Je hebt hiervoor wel telkens de container id voor nodig, die kan je vind met behulp van het vorige commando.

`docker stop <container-id>`

`docker rm <container-id>`