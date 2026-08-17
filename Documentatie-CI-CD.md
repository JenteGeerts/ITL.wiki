# CI/CD
## Inleiding
Continuous Integration/Continuous Delivery is een manier van werken waarbij er bij de kleinste verandering van je app of programma een update gepaard gaat die automatisch gebouwd en getest wordt. Ook worden er automatisch releases voorbereid door het maken van packages en docker images. Deze techniek zorgt ervoor dat in een team samenwerken veel soepeler gaat en bugs of fouten meteen worden gespot en opgelost. Er wordt dan ook betrouwbaardere code geschreven en het testen ervan is veel minder resource-intensief voornamelijk op lange termijn.

## Opzetten van een CI/CD Pipeline
1. Eerst moet je een GitHub Personal Access Token aanmaken, hiervoor ga je naar GitHub en klik je op je avatar in de rechterbovenhoek en ga je naar settings. 

<img width="328" height="792" alt="image" src="https://github.com/user-attachments/assets/76835d05-6dbd-4f44-a4a7-112c73f9c378" />

2. Scroll naar beneden tot je developer settings vindt, ga dan naar Personal Access Tokens > Tokens (classic) en klik op generate new token (classic).

<img width="367" height="220" alt="image" src="https://github.com/user-attachments/assets/d8b78768-d355-4e95-838a-d6ab118dac61" />


3. Stel als note in "ghcr login", kies een vervaltermijn en zorg dat je de opties write en delete packages aanvinkt.

<img width="958" height="842" alt="image" src="https://github.com/user-attachments/assets/32862e5b-9483-4a8a-9990-3628177c8fd9" />

4. Scroll naar onder en klik op generate token, sla dan de code op die je hebt gekregen want deze heb je later nodig.

5. Open een terminal en voer volgende commando's uit:

`docker login --username <jouwgithubusername> --password <jouwgithubpersonalaccesstoken> ghcr.io`

`docker build . -t ghcr.io/<jouwgithubusername>/<naamvanjouwimage>`

`docker push ghcr.io/<jouwgithubusername>/<naamvanjouwimage>`

6. Ga nu naar je GitHub repository waar je je GitHub actions automatisch wilt triggeren en open de settings.

7. Scroll naar onder tot Secrets and variables en open actions.

8. Voeg een repository secret toe met naam "GH_PAT" en onder secret plak je je Personal Access Token die je hebt opgeslagen.

<img width="1221" height="547" alt="image" src="https://github.com/user-attachments/assets/0bb09be7-e050-4600-8967-1285d70d2b00" />

9. Ga nu naar je IDE en maak de volgende mappenstructuur aan `.github/workflows`

10. In deze map maak je een nieuwe file aan genaamd publish-ghcr.yaml en kopieer je de code van deze GitHub repository.

<img width="1282" height="461" alt="image" src="https://github.com/user-attachments/assets/5dbb4162-da75-4c39-8d4d-f46f5f261ba2" />


11. Push nu je nieuwe code naar je GitHub repo met volgende commando's

`git add .`

`git commit -m "new workflow"`

`git push`

12. Je kunt nu je getriggerde Action bekijken in GitHub onder de Actions tab van je GitHub repository.

<img width="1877" height="622" alt="image" src="https://github.com/user-attachments/assets/e81776e9-8bcc-4b4b-add0-5e77ecd4e9d6" />


