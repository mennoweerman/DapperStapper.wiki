# Point information 📌

 BP_PointOfInterest: 
Vanuit de map waarin alle informatie staat van een punt halen we de building mesh en die zetten wij als standaard mesh in de construction script.
![image](https://github.com/mennoweerman/OostQuest/assets/70953228/1b22f996-e56c-4c4d-b546-4c6b45200d07)

Als de point of interest aangeklikt word, zal deze een widget openen waarin de mascotte van de game je informatie gaat geven.
In deze widget krijg je informatie over het punt waar jij je bevind. Je kan instellen in een enum of je een Minigame, alleen informatie, een quiz of een collectable krijgt. Waarop hij zijn bijbehorende code uitvoert.
En als je alle collectables hebt, zal de game eindigen als je weer bij de beginlocatie bent.

# Quiz, Hints & Collectables 📌

Er zijn veel blueprints die gerelateerd zijn aan de quiz, de hints en de collectables. Het systeem hiervoor zal ik hieronder uitleggen.

Eerst tikt de speler een punt aan en krijgt informatie. Nadat de informatie is doorgelezen, krijgt hij de volgende stap te zien. Dit kan een quiz zijn, een minigame, alleen een collectable, of alleen een hint. 

Er is altijd een specifieke volgorde van stappen, maar de enige stappen die je echt bij ieder punt krijgt zijn de informatie en de hints. De volgorde gaat zo:

1. Informatie
2. Quiz of Minigame (indien van toepassing)
3. Collectable (indien van toepassing)
4. Hint voor het volgende punt

Ik zal eerst de quiz behandelen.

[Plan voor de quiz voordat ik ging beginnen...](https://mediacollegeamsterdam.sharepoint.com/:w:/r/teams/SDGAexamen20232024-Team09/Gedeelde%20documenten/Team%2009%20-%20Gemeente/Gemeente/Sprint%201/Notulen/Patricia/NotulenQuizFeature.docx?d=w70f5ad14e0d54899ad1c65be26a8ab7c&csf=1&web=1&e=Xedgqf)

De code voor de quiz staat grotendeels op de onderdelen [BP_QuizManager](https://github.com/mennoweerman/DapperStapper/wiki/Blueprints#bp_quizmanager) en [BP_AnswerButton](https://github.com/mennoweerman/DapperStapper/wiki/Blueprints#wbp_answerbutton).

De quiz is volledig instelbaar. Hij kan worden aangepast in de inspector.

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/7a343eb4-7637-4b0e-a6f9-c50aa5ffd6d9)

Er staan vragen van de quiz in (punt 1). Ook staan alle antwoorden hierin (punt 2) en kun je instellen of een antwoord klopt of niet (punt 3). Hier kun je ook instellen welke animatie Pieter Paaltje in de quiz moet afspelen (punt 4), en ten slotte heb je alle instellingen voor de collectable die je krijgt bij de quiz. Deze zijn als volgt: het model van de collectable (punt 5), de schaal waarmee hij op het scherm moet staan (punt 6) en of je hem al hebt of niet (punt 7). 

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/c1d6a021-1596-4a74-917f-e149036c7e1e)

Bij een punt kun je instellen of je hierna een collectable, informatie of een minigame krijgt. Zie nummer 0. De teksten voor de hints zijn instelbaar aan de hand van de LocationHintText waardes die je in de Map zet (punt 1). De modellen van de hints die je krijgt zijn in te stellen, je hebt zowel een optie voor een ongeanimeert als een wel geanimeert model (punt 2). Ten slotte kun je hier ook de schaal van het model invullen waarmee hij op het scherm moet komen te staan (punt 3).

### QuizManager

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/dcb7c067-633b-4428-b7ce-34cf76a463af)

In de BeginPlay voert hij de functie Start Rotating Collectable uit. Dit is zodat de collectable, die op de speler staat, altijd draait en het maar één keer aangeroepen hoeft te worden (deze code is een simpele timer met rotatie op het object dat de collectable mesh laat zien). Verder set hij een referentie naar de speler.

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/a100cb37-0bb8-47c3-bcad-56411a8de1dc)

Hier set ik nog een aantal referenties voor later gebruik.

### Start Quiz

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/11ad2ca4-bd57-41d9-9523-8e6fb6525b0d)

Dit is de Start Quiz functie waar de meest belangrijke delen van het opzetten van de Quiz gebeuren. Current Quiz en Current Question worden opgeslagen zodat je weet bij welke quiz(vraag) je bent. Vervolgens wordt de QuizMenu widget aangemaakt op het scherm. De array van Quiz Questions wordt gepakt en daarin wordt gekeken welke quiz er bij de locatie hoort waar je staat, en met behulp van de Integer Current Question wordt er bepaald welke vraag er gegeven moet worden.

Aangezien Pieter Paaltje ook op het scherm staat, worden zijn animaties hier aangeroepen. Meer hieronder...

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/2d07ec41-d7aa-4e8f-8359-9f40179e95e4)

Er wordt gekeken of zijn animatie moet loopen, aan de hand van kijken of het wel of niet de "entry" of "exit" animatie is, dat zijn namelijk de enige die niet moeten loopen. Ook wordt Pieter zijn mesh zichtbaar gemaakt.

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/e8fe75fa-65d0-486b-9583-0be5b7694066)

Uiteindelijk worden de antwoorden in de map gebruikt in een loop om aan de widget toe te voegen.

### Question Answered Correctly

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/5db5e998-e157-4f4e-97ff-2c1ed2591e8f)

Als je de vraag goed beantwoord, wordt er gekeken of er nog meer vragen zijn of dat dat de laatste was. Ook wordt het quizmenu weggehaald, meer hieronder...

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/5fd0a4e2-7fe2-4e96-9c5a-9b86f994cd8d)

Als er nog meer vragen zijn, wordt het quizmenu opnieuw ingespawnt. Dit omdat het veel makkelijker is om het opnieuw aan te maken met de juiste knopjes en tekst dan de bestaande knopjes en tekst weghalen en anders in te spawnen.

### Put Collectable On Screen

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/07af3d54-e4b1-4165-9684-057210f33cc3)

Dit is wat je ziet wanneer je een collectable ontvangt. De code die hiervoor gebruikt wordt leg ik hieronder uit.

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/0b30387f-129b-47d1-ab57-9000062a1286)

Hierin wordt de "main" widget van het scherm af gehaald zodat er geen widgets over elkaar komen, en de collectable acquired widget aangemaakt. 

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/1379127e-8a09-4710-ad4b-4b8e30576b48)

Vervolgens wordt de mesh die vlak voor de camera staat op de speler geset naar het object wat je verzameld hebt en hij wordt naar de juiste scale gezet. Ten slotte wordt er een tekstje op het scherm gezet die verschilt met of je de collectable wel of niet al set. 

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/7091b628-c375-4e4c-bde4-fc4a0b2299e7)

Hier wordt de widget met de juiste tekst aangemaakt.

### Shrink Collectable Function

In de Shrink Collectable Function wordt de collectable bij het afsluiten kleiner gemaakt als een soort animatie, waarna hij volledig weggaat en de game opgeslagen wordt.

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/d147afa3-c708-4b22-b8c4-0435ff58d51a)

Dit wordt aangeroepen door middel van een timer, daarom wordt er gekeken of de mesh zijn scale groter is dan 0, 0, 0. Zie hieronder voor het vervolg...

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/492bde97-e742-4c50-a2d5-a027ce7a0b75)

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/16f29cd3-58a3-4b2f-ad01-a80b666cabc4)

Als hij dat wel is, wordt hij kleiner gescaled. Is hij het wel al, dan is de collectable dus niet meer zichtbaar en de "animatie" af. Hij wordt aan de map toegevoegd als verzameld, de mesh van de collectable wordt weer geleegd en op 1, 1, 1 scale gezet om hem klaar te maken voor de volgende keer dat er iets op wordt laten zien, en de boolean "collectable on screen" wordt weer naar false geset. De timer wordt gestopt.

### Give Hint To Player

[Plan voor de hint feature voordat ik begon...](https://mediacollegeamsterdam.sharepoint.com/:w:/r/teams/SDGAexamen20232024-Team09/Gedeelde%20documenten/Team%2009%20-%20Gemeente/Gemeente/Sprint%202/Notulen/Patricia/HintFeaturePlannen.docx?d=wd4276ee1c4d6445dbcccb161d9ed6622&csf=1&web=1&e=qnECzH)

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/9809b924-0e87-45ce-9765-9cb266757706)

Dit verwijdert de "standaard" UI van het scherm en opent de hint widget (als er een hint tekst is ingevoerd).

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/1965dfd5-a30c-4510-9b97-ff800b3e8eb1)

Vervolgens worden de static mesh en de skeletal mesh geset met de waardes die mee worden gegeven. Er is zowel een static- als skeletal mesh omdat er zo ingesteld kan worden dat er een geanimeert model als hint wordt gebruikt. Aan het einde speel ik één specifieke animatie af, maar dat komt omdat er voor nu maar één geanimeerd model is en er geen plannen in zicht zijn om dat aan te passen.

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/269b654d-8234-4ff1-9abf-86dcd6e2f254)

Aan het einde wordt de game opgeslagen en de input naar UI only gezet zodat je niet op de achtergrond dingen aan kan tikken.

# GPS 📌
(Bart)

Het originele plan was om de GPS te gebruiken om de positie van de speler te bepalen in Amsterdam. Helaas werkt deze feature compleet niet in Unreal 5.  

![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/c8c12284-639d-4e3e-9825-e94f3a810011)  
  
In principe zijn deze nodes nodig om de GPS werkend te krijgen in Unreal. En dit werkt ook, alleen maar voor 1 frame in plaats van dat die blijft updaten aan de hand van de init location services node. Na een paar weken stoeien met verschillende settings in Unreal en packages in Android Studio, heb ik besloten om Unreal 4 te compilen (Epic heeft geen Linux builds voor Unreal 4 die je kant en klaar kan downloaden, https://docs.unrealengine.com/4.27/en-US/SharingAndReleasing/Linux/BeginnerLinuxDeveloper/SettingUpAnUnrealWorkflow/).  

![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/68cb5dd1-e365-4381-a281-a1b2691548f9)  
Android versies  
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/0b936ace-2f81-4a2c-97a3-d2d028104234)  
Android SDK versies  
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/79eeebb4-5bbe-4c27-9444-5e0050a3ad1a)  
NDK versies  

De instructies op de webpagina waren makkelijk genoeg te volgen om te compilen, maar ik kwam bij een probleem toen ik de make command wou draaien, want die package stond niet op mijn apparaat. Zou in principe makkelijk genoeg te installeren zijn met pacman, de package manager, maar dat ging niet soepel.  
Eerst kreeg ik een error dat de database read only was. Dat was simpel genoeg op te lossen met de command `sudo steamos-readonly disable`.  
  
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/4ebc10e7-7fa0-4ebf-a2ca-0543475cb9a5)  
Het probleem wat ik daarna kreeg is dat de package manager zei dat de packages corrupt waren. Hier kon ik eerst niet een concreet antwoord op vinden waarom dat was. Wat uiteindelijk bleek is dat ik de keyring moest vullen. De keyring is iets wat pacman gebruikt om te zien of de packages betrouwbaar zijn. Door de command sudo `pacman-key --populate archlinux holo` te draaien kon ik make installeren en de engine compilen.  
  
Nadat de engine compiled was teste ik dezelfde reeks aan nodes die ik in Unreal 5 heb gebruikt en kreeg ik het de 1ste keer werkend. Fijn, dacht ik, op dat punt. Helaas kreeg ik het daarna niet meer werkend. Nadat ik een week heb besteed om het project te compilen voor meerdere versies van Android, andere Android settings heb geprobeerd en de engine opnieuw heb gecompiled, heb ik besloten om de GPS feature te droppen omdat het voor te veel problemen en hoofdpijn zorgde.
  
Menno heeft deze feature later opgepakt samen met mij en we hebben de GPS werkend gekregen. De reden waarom de GPS nu wel werkt weten wij niet, maar het werkt nu wel zoals die hoort.

## Inventaris

![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/e75fc890-d5cc-4987-8079-b3c223bc75c7)
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/c813878f-d560-4cc3-bc4a-be2d8cdc8ce7)

Om de collectables zichtbaar te maken, kijkt de inventaris in de Collection map in de savegame. De colletion map bestaat uit de location enum, die alle locaties met een collectable erin heeft staan en een boolean die aangeeft of de collectable voor die locatie in bezit is.

![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/ec30084b-ffff-4661-8897-754296dd8898)

Op de speler staan alle collectables als static meshes standaard op hidden in game (behalve noch einmal, dat is een skeletal mesh).

![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/74abbc05-d37f-4dc4-8385-8cfa64196cfc)  
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/8b2c4474-02f6-4af4-a7c7-a11e073552e6)

Als de naam in de savegame en de naam onder de collectable holder die is meegegeven overeenkomen, wordt er gekeken of de boolean in de savegame op true staat. Als dat zo is, wordt de collectable op visible gezet.

# Minigame 📌

Als je bij de Point of Interest van het Dapperplein bent, krijg je na de informatie die standaard afspeelt een minigame op je scherm. Dit is een widget waarop een textbox staat met daarboven de vraag van hoeveel reigers jij daar ziet. In de textbox kan je zelf een getal typen van maximaal 2 cijfers. Dit word opgeslagen naar de save file en kan je terug zien op het einde van de game