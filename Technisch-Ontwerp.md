## Technisch ontwerp, gebruik kopjes en ga er dieper op in met ook plaatjes en meer informatie (alle informatie van een feature). Als het meer tijd kost om het uit te leggen dan het te maken dan hoeft het niet in het technisch ontwerp.

## Point information

 BP_PointOfInterest: 
Vanuit de map waarin alle informatie staat van een punt halen we de building mesh en die zetten wij als standaard mesh in de construction script.
![image](https://github.com/mennoweerman/OostQuest/assets/70953228/1b22f996-e56c-4c4d-b546-4c6b45200d07)

Als de point of interest aangeklikt word, zal deze een widget openen waarin de mascotte van de game je informatie gaat geven.
In deze widget krijg je informatie over het punt waar jij je bevind. Je kan instellen in een enum of je een Minigame, alleen informatie, een quiz of een collectable krijgt. Waarop hij zijn bijbehorende code uitvoert.
En als je alle collectables hebt, zal de game eindigen als je weer bij de beginlocatie bent.

## Hints

[Notulen voor het ontwerpen van de hint feature.](https://mediacollegeamsterdam.sharepoint.com/:w:/r/teams/SDGAexamen20232024-Team09/Gedeelde%20documenten/Team%2009%20-%20Gemeente/Gemeente/Sprint%202/Notulen/Patricia/HintFeaturePlannen.docx?d=wd4276ee1c4d6445dbcccb161d9ed6622&csf=1&web=1&e=FBtu8E) De hint feature is ervoor gemaakt dat de speler nadat hij een punt heeft bezocht hints kan krijgen om het volgende punt te vinden. Ook moest de speler zijn hint ergens terug kunnen vinden zonder terug naar die locatie te hoeven gaan. 

![Spline](https://github.com/mennoweerman/DapperStapper/assets/54790202/54d36b18-dff5-4b83-851d-00b206debc35)

De hint feature zit nu zo in elkaar dat er een spline op de map zit, deze is er voornamelijk om het vinden van de juiste locaties van punten waar hints op moeten komen gemakkelijk te maken. Ik kan namelijk gewoon een van de punten van de spline aanklikken en de locatie daarvan kopiëren en gebruiken.

![SplineInspector01](https://github.com/mennoweerman/DapperStapper/assets/54790202/be03f377-b3f8-442a-85e7-a3d7e37e58a9)

Deze locatie (1) wordt vervolgens gebruikt in een Map, samen met de tekst (2) die er als hint op het scherm moet worden gezet en de mesh (3) van het object wat erbij hoort. Dit staat allemaal op BP_MapSpline.

[Om nog meer informatie over de Blueprints achter de hints te zien, klik hier.](https://github.com/mennoweerman/DapperStapper/wiki/Blueprints#-hints)

## Quiz & Collectable

[Notulen voor het ontwerpen van de quiz feature.](https://mediacollegeamsterdam.sharepoint.com/:w:/r/teams/SDGAexamen20232024-Team09/Gedeelde%20documenten/Team%2009%20-%20Gemeente/Gemeente/Sprint%201/Notulen/Patricia/NotulenQuizFeature.docx?d=w70f5ad14e0d54899ad1c65be26a8ab7c&csf=1&web=1&e=pxAfXY) De quiz feature is een quiz waar je doorheen kan klikken en daarna een collectable kan krijgen. Ik heb deze notulen gemaakt om te plannen hoe ik het goed in elkaar kan zetten, aangezien het redelijk complex was. 

Uiteindelijk bestaat de quiz uit 3 verschillende Structs die in elkaar zitten en één Enumerator. De Enumerator heeft de verschillende locaties waar je in game langs kan komen. Deze wordt gebruikt in een Map variabele, samen met de Structs. Dit is waar alle instellingen van de quiz in gemanaged kunnen worden. 

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/8f09e650-a34a-484b-b8d6-366a1c152adf)

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/b5f77cc1-a651-41c1-a403-27393ce65a1e)

Als de developer andere vragen toevoegt in de inspector, dan worden die automatisch in de quiz gezet. 

Qua code zijn de grootste onderdelen hoe de quiz aanmaakt wordt en hoe je verder gaat naar de volgende vraag. 

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/be01d342-41e1-4faf-be63-bf8480cc93bb)

De quiz wordt in deze functie aangemaakt. Je ziet dat er twee dingen meegegeven worden aan de functie: de locatie waar je zit en de huidige quizvraag. Deze worden even opgeslagen zodat ze later makkelijk gebruikt kunnen worden. Onderaan zie je een Get node van Quiz Questions. Dit is de variabele voor alle instellingen van de quiz. Hier wordt gebruik van gemaakt om de quiz aan te maken, er wordt namelijk in die map gekeken welke vraag er bij de huidige quizvraag is, en dat wordt als tekst ingesteld op het quizmenu wanneer hij aangemaakt wordt. Nadat het quizmenu is aangemaakt en op het scherm gezet, gaat er een foreach loop door alle antwoorden die bij die vraag horen heen, en die worden ook op het scherm gezet. 

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/fab04bf6-a6b6-4e45-b4bd-daaa8057005f)
![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/0b73bbda-fcd7-4567-a5e1-9116c822b371)

Deze functie heet "Quiz answered correctly", en gebeurt pas wanneer de speler tijdens de quiz op het goede antwoord heeft getikt. Als aller eerste wordt er gekeken welke collectable bij de huidige quiz hoort. Deze wordt tijdelijk opgeslagen in een variabele. Vervolgens kijkt hij of als je één vraag verer gaat, dat nog steeds een geldige index is in de lijst van vragen bij deze quiz, oftewel kijken of er een volgende vraag is. Ook haalt hij hier het oude quizmenu alvast weg, omdat die niet meer nodig is op het scherm.

Als je vervolgens bij de tweede afbeelding kijkt, zie je een branch (true of false) die kijkt of er nog een volgende vraag is. Indien die er wel is, gaat hij een nieuw quizmenu op het scherm zetten via de Start Quiz functie die hierboven is uitgelegd. Zijn er geen vragen meer, dan weet je dat de quiz is afgerond. Er staat een object op de speler, op een kleine afstand voor de camera, waar de mesh van de collectable op wordt gezet. Dit wordt dus nu gedaan. Ook komt er een klein menu onder aan het scherm, hier staat op dat je de collectable hebt gekregen of al had. Hoe dit wordt bepaald, is bij het aanmaken van dat menu, geef ik mee welke tekst erop moet staan. Met behulp van een select node, met de boolean van of je hem wel of niet al hebt, bepaal ik welke tekst er moet komen te staan.

Aan het einde van deze functie roep ik het langzaam draaien van de collectable aan.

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