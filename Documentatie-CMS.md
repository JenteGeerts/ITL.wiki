# WordPress
## Inleiding
In deze wikipagina word beschreven hoe je je eigen CMS webpagina host met behulp van docker containers. We maken gebruik van de WordPress image die je kan vinden op dockerhub. Ik heb dit CMS gekozen omdat ze wereldwijd het meeste gebruikt word dus in het geval dat ik ooit nog eens in contact kom met een CMS dan is de kans groot dat het WordPress is omdat ongeveer 40% van alle webpagina's WorPpress gebruiken. Nog een pluspunt hiervan is dat het een relatief simpel CMS is waarvan er ook veel documentatie en ook veel plug-in support bestaat. Achterliggend is WordPress geschreven in de taal PHP en gebruiken onder andere het Witte Huis, The New York Times en Microsoft News het om hun websites te bouwen. 

## Opzetten van CMS
1. Maak een file aan genaamd docker-compose.yaml
2. Kopieer volgende code in de file en sla de file op.


```
version: "3"

services:
  # Database
  db:
    image: mysql:5.7
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
    networks:
      - wpsite
  # phpmyadmin
  phpmyadmin:
    depends_on:
      - db
    image: phpmyadmin/phpmyadmin
    restart: always
    ports:
      - "8080:80"
    environment:
      PMA_HOST: db
      MYSQL_ROOT_PASSWORD: password
    networks:
      - wpsite
  # Wordpress
  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    ports:
      - "8000:80"
    restart: always
    volumes: ["./:/var/www/html"]
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
    networks:
      - wpsite
networks:
  wpsite:
volumes:
  db_data:

```

3. Open een terminal en voer het commando `docker-compose up -d` uit.
4. Open je browser en surf naar `http://localhost:8000/`
5. Kies je taal en klik op continue.
<img width="472" height="841" alt="image" src="https://github.com/user-attachments/assets/e7de3d3a-1d68-4193-aa06-10956d77dec8" />

6. Kies je titel van de website, je username en wachtwoord en vul je email in.
<img width="832" height="865" alt="image" src="https://github.com/user-attachments/assets/bfc5e13a-e937-4fc8-ac1a-5f25133773a3" />

7. Druk op install wordPress en log in met de gegevens die je net hebt gekozen.

8. Voor extra uitleg of als je vast zit kan je best kijken naar [deze bron](https://www.youtube.com/watch?v=pYhLEV-sRpY).


## Maken van een cv pagina
### Instucties

1. Maak eerst een pagina aan door te klikken op add page onder de pages tab in de linkertoolbar.

<img width="672" height="571" alt="image" src="https://github.com/user-attachments/assets/e83f8f49-42b8-4159-b390-8f09810dad4d" />


2. Begin met het invullen van je naam als titel van de pagina

<img width="1913" height="861" alt="image" src="https://github.com/user-attachments/assets/41ae9e60-9204-4e09-9b5f-9ae4545cff08" />

3. In het textvenster onder de titel kan je een "/" typen om een image toe te voegen, je kan deze image kleiner of groter maken door aan de zijkanten te slepen.

<img width="1577" height="832" alt="image" src="https://github.com/user-attachments/assets/8cb80cc4-2fb9-483c-8eba-61f90eec6ed4" />

4. Klik linksboven op de blauwe plus knop om elementen toe te voegen zoals paragrafen, afbeeldingen, opsommingen,...

<img width="268" height="75" alt="image" src="https://github.com/user-attachments/assets/d1beddf3-8ac5-4406-a61b-93b47bded653" />

5. Vervoledig je pagina tot het er uit ziet als een professionele cv pagina

### Reslutaat
<img width="467" height="631" alt="image" src="https://github.com/user-attachments/assets/8c92c34b-84e7-4c85-9c3e-808efa6be278" />


