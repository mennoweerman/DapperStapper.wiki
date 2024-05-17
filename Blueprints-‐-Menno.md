# 📌 Point Information

**BP_PointOfInterest (Blueprint)**
![image](https://github.com/mennoweerman/OostQuest/assets/70953228/1b22f996-e56c-4c4d-b546-4c6b45200d07)

Hier zorg ik ervoor dat op de construct de mesh van het gebouw correct word laten zien.

![image](https://github.com/mennoweerman/OostQuest/assets/70953228/d34a74d2-f054-4378-9664-306f50ada283)

Hier zet ik een referentie naar de quiz manager van patricia.

![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/a2753db5-9805-4aa9-8b5f-47dd247f8759)

Hier zet ik een referentie naar de speler die wij gebruiken in het level.

![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/91a0d216-397e-49fa-a3d0-487d2c0c777d)

Als er op het gebouw klikt, dan zal een keer als de informatie gevonden word een referentie van het punt doorgegeven aan de quizmanager. En dan word de point information widget gemaakt en aan het scherm toegevoegd.

## E_LocationEnum (Enum)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/3408aa71-c67f-4402-ae80-1800fa2598e1)

Enum waarin alle locaties staan voor alle Points of Interest die wij hebben in de game.

## E_LocationSetting (Enum)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/e6747f90-b9af-494f-8c38-34ca44c7f214)

Enum waarin de mode van een Point of Interest staat. De instellingen geven aan of je alleen informatie krijgt. Of je na de informatie een quiz krijgt of een minigame kan spelen.

## S_Info (Struct)
![image](https://github.com/mennoweerman/OostQuest/assets/70953228/cfd91164-6a5d-4a33-99fd-a647752d4bae)

Struct met een mascot pose mesh en slide text voor alle info per slide

## S_LocationInfo (Struct)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/3e9d29c0-fc5d-4256-86fd-3f61031da094)

Struct met een building mesh van het gebouw, array aan slide informatie en een informatie mode enum

## WBP_PointInformation (Widget)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/c5979774-4d78-4dbd-95a3-298aaf515dc9)

Sets de quiz manager en character references, laad de info van de eerste slide en haal de "vorige" knop weg. 

![image](https://github.com/mennoweerman/OostQuest/assets/70953228/59a540fe-d1a9-4d44-80fa-0870e580e1f6)

Laad de information mesh en visibility en set de info text naar de volgende.

![image](https://github.com/mennoweerman/OostQuest/assets/70953228/791bb587-75de-4d35-885c-d0df3d90e58c)

Wanneer de volgende knop ingedrukt is, Laat de "vorige" knop zien. Wanneer de huidige index niet hetzelfde is als de laatste index, laad de info van de volgende slide en anders start de quiz event.

![image](https://github.com/mennoweerman/OostQuest/assets/70953228/5fc4771e-979f-4a6a-8723-3489977f9c16)

Als de terugknop is ingedrukt, haal 1 van de index af. Als de index minder dan 1 is dan haal je de terugknop weg en laad je de info van de eerste slide. Anders laad je de info van de bijbehorende slide.

![image](https://github.com/mennoweerman/OostQuest/assets/70953228/44e91a3a-83c9-4a28-844c-fd628ad844a0)

Als het event is gecalled, gebaseerd op de boolean zet de enabled boolean en de visibility boolean.

![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/2caf9fa4-2bc8-4082-af40-296a4291cf01)

Start een event wat de quiz begint bij de eerste vraag, zet de info mesh leeg en haal de widget weg.

![image](https://github.com/mennoweerman/OostQuest/assets/70953228/b306ce28-7b8a-4d21-9c04-f786ef66ee88)

Als de huidige index niet hetzelfde is als de laatste index zegt de text next, anders start quiz.

# 📌 Game Intro
## WBP_GameIntro (Widget)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/47280522-f92a-4daa-a026-974092f855aa)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/e739383b-364e-4375-b601-f282e6b973cb)

Dit zet de variabelen en zorgt ervoor dat de eerste slide van het intro wordt laten zien.

![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/c503aab9-1aee-4445-88b0-9aa713713064)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/251ebed5-6dc3-4358-9d37-60f745cfdd74)
Dit laadt de informatie in met de juiste pose van pieter paaltje, en zorgt ervoor dat de informatie tekst letter voor letter getypt wordt. 

![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/8f7f8f8f-08f5-447a-b8ba-bf1dd027fac5)

Sets boolean that handles the visibility and interaction of the previous button

![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/5d33d802-9944-467f-8c2c-cae12c37760a)

# 📌 Auto Save

# 📌 Main Menu

# 📌 New Game

# 📌 Minigame

# 📌 Gps
Documentatie van Bart voor de GPS is hier te vinden: https://github.com/mennoweerman/DapperStapper/wiki/Technisch-Ontwerp#gps 

![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/7e49150c-e969-440a-9913-d9499470dc9e)
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/50fa7f74-94a0-44d0-8194-2dd35c4cf384)  

Deze functie krijgt de latitude en longitude waardes binnen, en normaliseert de waardes met de minimale en maximale coordinaten van de Dapperbuurt. Daarmee krijg je dus een waarde van 0 tot 1. Als je die waarde vermenigvuldigt met de maximale Unreal coordinaten van het level in Unreal, krijg je dus de goede locatie waar de speler in de game naartoe gaat. Met de simple move to location node zorg ik ervoor dat de AI naar de goede plek in game beweegt. 