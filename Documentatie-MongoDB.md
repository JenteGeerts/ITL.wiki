# MongoDB
## Inleiding
MongoDB is een NoSQL (Not only SQL) documentdatabank met eventual consistency, in tegenstelling tot een relationele databank zal de data niet in kolommen worden opgeslagen maar eerder in een schemaloze structuur van documenten. Dat zorgt ervoor dat de database erg schaalbaar is en makkelijk te navigeren. Meestal staan deze documenten opgeslagen in een JSON formaat en zijn ze enkel op te halen via MongoDB Query Language (MQL). Een nadeel van het opslagen van data zonder structuur is dat de kans op gedupliceerde data wel vergroot dat wil zeggen dat je te maken hebt met denormalisatie. Met eventual consistency is het opvragen van data wel niet altijd helemaal correct, de data zal uiteindelijk wel correct worden weergegeven maar er is dus een kans op inconsistentie. Voordelen hiervan zijn wel dat de database een hoge beschikbaarheid heeft met weinig vertraging bij het ophalen en schrijven van data. 
Praktische use-cases van MongoDB zijn: Single view data, serverless development, betalingen en IoT.

## Installatie MongoDB via Docker (met beheersoftware)
1. Open je terminal en voer volgende commando uit: `docker pull mongo`

<img width="1472" height="750" alt="image" src="https://github.com/user-attachments/assets/22554784-3e5e-4712-9678-2bfcc212ab61" />


2. Open Docker Desktop en kijk tussen je images, er moet normaal gezien nu een image genaamd "mongo" tussen staan. Klik op run en open optional settings.

<img width="1583" height="922" alt="image" src="https://github.com/user-attachments/assets/80081336-79d0-461c-9c66-7e0370290fbf" />



3. Vul de gegevens in zoals op volgende screenshot en klik run, alleen het host path mag je veranderen naar een folder naar keuze op je pc.

<img width="722" height="788" alt="image" src="https://github.com/user-attachments/assets/405e8010-cd16-4b2a-9ee6-7cc90644eb1e" />


4. Open nu Visual Studio Code en installeer de extensie "MongoDB for VS Code".

<img width="547" height="555" alt="image" src="https://github.com/user-attachments/assets/d19c2f33-17b7-4283-9820-9c7bbc51c8e8" />


5. Ga nu naar de mongodb extensie in de linker toolbar en klik op connect onder "connect with connection string".

<img width="1342" height="776" alt="image" src="https://github.com/user-attachments/assets/986e4475-542d-464a-a23c-0dc535523b2a" />


6. Vul het volgende adres in in de zoekbalk bovenaan: `mongodb://localhost:27017` er moet normaal een groen blaadje verschijnen tussen je connecties.

<img width="357" height="256" alt="image" src="https://github.com/user-attachments/assets/4517c911-b069-4170-998c-b0ae9dab88e7" />


7. Klik op de plus naast de connectie om een database toe te voegen.

8. Vul nu de naam van je database in samen met een collectie ervan.

<img width="1210" height="581" alt="image" src="https://github.com/user-attachments/assets/3be2695a-7ae2-4896-8ad9-2fb37c675860" />


9. Klik op run om je database toe te voegen.

<img width="1541" height="618" alt="image" src="https://github.com/user-attachments/assets/3caac267-a500-4f87-92e5-19e581954821" />


10. Rechterklik op de database connectie en druk op refresh, navigeer dan naar de collection die je net hebt toegevoegd.

<img width="285" height="316" alt="image" src="https://github.com/user-attachments/assets/c629fd28-54f8-487a-ae96-26c56d664128" />


11. Om een item toe te voegen aan je collection rechterklik je op je collection en kies je "insert document", daarna klik je weer rechtsboven op run.

<img width="1150" height="402" alt="image" src="https://github.com/user-attachments/assets/345cb8fc-67a1-40e5-a0ec-be6fd6bc0c1b" />


12. Refresh opnieuw je connectie om te zien als je item is toegevoegd aan de collectie.

<img width="1533" height="371" alt="image" src="https://github.com/user-attachments/assets/0c36a99e-0578-4fcd-8fa8-834dca9da774" />


13. Je kan nu de connectie verbreken en je container verwijderen zonder verlies van data, zolang je dezelfde folder selecteert als je host path.

