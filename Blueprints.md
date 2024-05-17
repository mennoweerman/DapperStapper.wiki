# Widgets 📌
## WBP_GameIntro
Event Graph:
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/f618b48c-d3e4-4ef6-853a-5e4b175581e2)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/f4b56b92-71f8-4724-ba38-c780499b1ec9)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/eebd110f-2b97-4854-b969-6bee9d830c78)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/afb0d504-d51b-4c65-accd-cc4e92679c58)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/6960262e-bccc-4167-92bb-7cb3b6c664e1)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/734b20d9-0328-4ac1-b484-30b802574d9f)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/12333abb-0b60-4537-a239-0cc1eca30065)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/994b629d-a2f5-466b-9e6c-ea478e39558a)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/fda7cf32-08a4-469b-87f1-7c7f08c580a8)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/c9bd3ed8-2dae-477a-8fde-bcdf4b7b4d22)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/aa361eee-e2a1-45d2-821c-9ec1d8ce8785)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/22294f64-d00c-4f63-8ca8-b84696da4678)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/7ce8aa1c-2daa-4856-b963-c163c4341391)

Set Correct Next Text: 
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/e7940949-4f12-495f-8f9e-95afa6c8bf56)

Button Visibility:
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/d63b6aa7-677c-4a0b-b149-bdcc1a60a9a0)

## WBP_HintMenu
Event Graph: 
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/261631a1-22db-47f9-a365-e3f38b5fa785)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/086bc6af-2247-41b1-ac2f-3dc58467bfb9)

# Blueprints 📌
## BP_MapSpline
Event Graph:
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/57ea5abb-0988-4cc3-93f1-9e1006c6c7f3)

Give Hint To Player:
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/3649aac6-ba8e-4820-be1c-8da3bc826ea4)
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/a8e0d925-67b9-4c41-8d21-3ec6f6493dc9)

## BP_Inventory
Event Graph:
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


# Function Libraries 📌

# Enumerators 📌

# Structs 📌
S_PointHintInformation:
![image](https://github.com/mennoweerman/DapperStapper/assets/70953228/d09a0c65-f564-4a8b-93e8-ae966c44aacc)

# Save Files 📌











