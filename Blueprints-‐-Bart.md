# 📌 Inventaris
## WBP_GameUI

Dit is de code in de widget. Zoekt voor een reference naar BP_Inventory en roept functies daaruit aan als je op de knop rechtsboven drukt.
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/ec7f3fa8-5192-47fe-9939-172b94d0c35a)
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/1cb98452-7a90-4eec-8cf9-1510cff408e4)  
  
## TopDownCharacter

Dit stukje code voegt de widget toe aan de viewport zodat het zichtbaar is voor de speler.
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/3bf4448b-a15b-41ec-852d-fae751b23e6f)
  
## BP_Inventory

Eerst haal ik references op naar de save manager en de speler.
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/f7c0c01f-8686-48bf-8c4b-24f458c3ae76)
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/e7831dc9-7a8b-437b-8372-62ce8dc64b21)
  
Daarna maak ik een event aan die ervoor gaat zorgen dat de collectables op scherm groter of kleiner worden aan de hand van een boolean.
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/0bdfb3c9-3a7e-47e8-9e24-4578e85a94c9)
  
De timeline zorgt ervoor dat de collectables over de tijdspan van 1 seconde groter of kleiner worden. Die collectables staan op de speler onder de collectable holder, dus die vraag ik op met een for each loop. Wanneer de timeline klaar is wordt de plane op invisible gezet als de collectables weggaan. De plane is de achtergrond van de inventaris. Timelines kunnen niet in een functie dus daarom staat dit los in de blueprint.
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/acc5177a-1afc-4ee1-83d7-5b3af38bc72f)
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/997c1560-e742-45b8-8649-7bb5d5f941c2)
  
In de spawn inventory functie kijk ik in de save file welke collectables al zijn gevonden. Eerst vraag ik de collectable holder weer op.
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/3fe9659b-1afb-489d-9f21-94e82f6d37f1)
  
In de collection map staan alle collectables die je kan vinden. Die vraag ik op en ik vergelijk de naam van elke enum entry met de namen van de collectables op de speler. Als ze overeenkomen zet ik de visibility van de collectable aan wanneer de save zegt dat de boolean voor die enum entry true is.
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/d53a4e76-18f3-4320-84a8-a385bb2b621c)
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/32715c19-f09a-476b-b691-86faf7775ba4)  
  


# 📌 GPS
Documentatie voor de GPS is hier te vinden: https://github.com/mennoweerman/DapperStapper/wiki/Technisch-Ontwerp#gps 
  
  
16/5/2024 - GPS zit nu werkend in het project. Voor de nieuwe GPS feature heb ik de berekening gemaakt van GPS coordinaten naar Unreal coordinaten. 
 
## TopDownCharacter
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/7e49150c-e969-440a-9913-d9499470dc9e)
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/50fa7f74-94a0-44d0-8194-2dd35c4cf384)  
Deze functie krijgt de latitude en longitude waardes binnen, en normaliseert de waardes met de minimale en maximale coordinaten van de Dapperbuurt. Daarmee krijg je dus een waarde van 0 tot 1. Als je die waarde vermenigvuldigt met de maximale Unreal coordinaten van het level in Unreal, krijg je dus de goede locatie waar de speler in de game naartoe gaat. Met de simple move to location node zorg ik ervoor dat de AI naar de goede plek in game beweegt.  
  
# 📌 Inventaris update
Er zijn redelijk wat wijzigingen geweest voor de inventaris, daarom schrijf ik dit als een apart kopje.  
  
## TopDownCharacter  

![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/dae81a52-ae0d-42e3-8937-94470962940e)
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/1d45a2bf-b3bc-4e6e-9278-934d00cf3eee)  
De inventaris heeft nu twee pagina's. Daarom zitten er op de speler nu twee holders met de collectable static meshes.  
  
## BP_Inventory  
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/f15cd779-79ac-4e37-9ef9-a6b9c84a157d)
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/bc42088e-f2f6-423a-ba5c-6f8fb41f9352)
De spawn inventory functie is voor het grote deel hetzelfde gebleven. Ik vraag nu alleen om een collectable holder reference van de functie. Ook roept de functie geen scaling functies meer aan want die zijn uit de code gehaald.  
  
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/7f7f4cfd-6a35-4ec7-b117-8acbfdfde080)
De hide inventory functie zorgt ervoor dat alle collectables van de holder die je meegeeft van het scherm worden gehaald. Ook heb je de optie om de zwarte plane die als achtergrond gebruikt aan of uit te zetten.  
  
## WBP_GameUI  
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/0360cef3-53d4-4ee3-bf07-9b8ee4b45a80)  
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/6aa6a7c5-79f1-4965-b572-dedbd054d0ac)  
In de widget zie je dat de functies voor het openen en sluiten van de inventaris worden aangeroepen, samen met een functie die ervoor zorgt dat een knop zichtbaar/onzichtbaar wordt.
![image](https://github.com/mennoweerman/DapperStapper/assets/70643398/cd911659-cde0-41b6-98ac-ec646d22f280)  
Als je op de second button drukt, wordt de tweede pagina zichtbaar. Als je op de first button drukt, de eerste pagina.