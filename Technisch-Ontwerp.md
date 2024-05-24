## Point information

 BP_PointOfInterest: 
Vanuit de map waarin alle informatie staat van een punt halen we de building mesh en die zetten wij als standaard mesh in de construction script.
![image](https://github.com/mennoweerman/OostQuest/assets/70953228/1b22f996-e56c-4c4d-b546-4c6b45200d07)

Als de point of interest aangeklikt word, zal deze een widget openen waarin de mascotte van de game je informatie gaat geven.
In deze widget krijg je informatie over het punt waar jij je bevind. Je kan instellen in een enum of je een Minigame, alleen informatie, een quiz of een collectable krijgt. Waarop hij zijn bijbehorende code uitvoert.
En als je alle collectables hebt, zal de game eindigen als je weer bij de beginlocatie bent.

## Quiz, Hints & Collectables door Patricia Kuipers

Er zijn veel blueprints die gerelateerd zijn aan de quiz, de hints en de collectables. Het systeem hiervoor zal ik hieronder uitleggen.

Eerst tikt de speler een punt aan en krijgt informatie. Nadat de informatie is doorgelezen, krijgt hij de volgende stap te zien. Dit kan een quiz zijn, een minigame, alleen een collectable, of alleen een hint. 

Er is altijd een specifieke volgorde van stappen, maar de enige stappen die je echt bij ieder punt krijgt zijn de informatie en de hints. De volgorde gaat zo:

1. Informatie
2. Quiz of Minigame (indien van toepassing)
3. Collectable (indien van toepassing)
4. Hint voor het volgende punt

Ik zal eerst de quiz behandelen.

Als de speler op een punt met quiz tikt en de informatie heeft doorgelezen, krijgt hij vervolgens de quiz voor zich. Als hij een antwoord kiest, wordt het groen of rood, aan de hand van of het correct was of niet. Als de speler het juiste antwoord geeft, gaat de quiz verder, en anders kan hij het nogmaals proberen. De speler heeft gewoon de mogelijkheid om door te blijven klikken tot hij het goed heeft, dit om te voorkomen dat het te lastig wordt en/of de speler maar één kans krijgt. 

De quiz is volledig instelbaar. Hij kan worden aangepast in de inspector.

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/7a343eb4-7637-4b0e-a6f9-c50aa5ffd6d9)

De code voor de quiz staat grotendeels op de onderdelen [BP_QuizManager](https://github.com/mennoweerman/DapperStapper/wiki/Blueprints#bp_quizmanager) en BP_AnswerButton.


Aan het einde van de quiz krijgt de speler een collectable, die wordt laten zien en draait rond, net zoals de hint. De speler kan er op tikken om verder te gaan. In de code wordt bijgehouden of de speler deze collectable al heeft, dat zie je ook aan het kopje tekst wat er onder de collectable verschijnt. 

Er staan vragen van de quiz in (punt 1). Ook staan alle antwoorden hierin (punt 2) en kun je instellen of een antwoord klopt of niet (punt 3). Hier kun je ook instellen welke animatie Pieter Paaltje in de quiz moet afspelen (punt 4), en ten slotte heb je alle instellingen voor de collectable die je krijgt bij de quiz. Deze zijn als volgt: het model van de collectable (punt 5), de schaal waarmee hij op het scherm moet staan (punt 6) en of je hem al hebt of niet (punt 7). 

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/c1d6a021-1596-4a74-917f-e149036c7e1e)

Bij een punt kun je instellen of je hierna een collectable, informatie of een minigame krijgt. Zie nummer 0.

De teksten voor de hints zijn instelbaar aan de hand van de LocationHintText waardes die je in de Map zet (punt 1). De modellen van de hints die je krijgt zijn in te stellen, je hebt zowel een optie voor een ongeanimeert als een wel geanimeert model (punt 2). Ten slotte kun je hier ook de schaal van het model invullen waarmee hij op het scherm moet komen te staan (punt 3).

## GPS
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

## Minigame

Als je bij de Point of Interest van het Dapperplein bent, krijg je na de informatie die standaard afspeelt een minigame op je scherm. Dit is een widget waarop een textbox staat met daarboven de vraag van hoeveel reigers jij daar ziet. In de textbox kan je zelf een getal typen van maximaal 2 cijfers. Dit word opgeslagen naar de save file en kan je terug zien op het einde van de game