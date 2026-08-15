# MongoDB
## Inleiding
MongoDB is een NoSQL (Not only SQL) documentdatabank met eventual consistency, dat wil zeggen in tegenstelling tot een relationele databank de data niet in kolommen wordt opgeslagen maar eerder in een schemaloze structuur van documenten. Dat zorgt ervoor dat de database erg schaalbaar is en makkelijk te navigeren. Meestal staan deze documenten opgelsagen in een JSON formaat en zijn ze enkel op te halen via MongoDB Query Language (MQL). Een nadeel van het opslagen van data zonder structuur is dat de kans op gedupliceerde data wel vergroot dat wil zeggen dat je te maken hebt met denormalisatie. Met eventual consistency is het opvragen van data wel niet altijd helemaal correct, de data zal uiteindelijk wel correct worden weergegeven maar en is dus kans op inconsistency. Voordelen hiervan zijn wel dat de database een hoge beschikbaarheid heeft met weinig vertraging bij het ophalen en schrijven van data. 
Praktische use-cases van MongoDB zijn: Single view data, serverless development, betalingen en IoT.



