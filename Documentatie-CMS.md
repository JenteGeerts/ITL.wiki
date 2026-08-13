# Wordpress
## Inleiding
In deze wikipagina beschrijf word beschreven hoe je je eigen CMS webpagina host met behulp van docker containers. We maken gebruik van de Wordpress image die je kan vinden op dockerhub. Ik heb deze CMS gekozen omdat ze wereldwijd het meeste gebruikt word dus in het geval dat ik ooit nog eens in contact kom met een CMS dan is de kans groot dat het Wordpress is omdat ongeveer 40% van alle webpaginas gehost worden door Wordpress. Nog een pluspunt hiervan is dat het een relatief simpel CMS is waarvan er ook veel documentatie en ook veel plug-in support bestaat. Achterliggend is Wordpress geschreven in de taal PHP en gebruiken onder andere het witte huis, the new york times en Microsoft News het om hun websites te bouwen. 

## Opzetten van CMS
1. Maak een file aan genaamd docker-compose.yaml
2. Kopieer volgende code in de file en slaag de file op.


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

7. Druk op install wordpress en log in met de gegevens die je net hebt gekozen.

8. Voor extra uitleg of als je vast zit kan je best kijken naar [deze bron](https://www.youtube.com/watch?v=pYhLEV-sRpY).
