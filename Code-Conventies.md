## ⚠️ Feedback: Zorg ervoor dat het gewoon duidelijk wordt, haal spellingsfouten weg, als jullie allemaal weten wat het betekent is het goed. Ik wil als beoordelaar kunnen controleren of jullie je eraan hebben gehouden. Dus link hier door naar de Blueprints pagina van de wiki!!! Deze tekst pas weghalen als alle punten hieruit zijn geimplementeerd a.u.b. ⚠️ 

### Dit zijn onze Code Conventies. Wil je onze code inzien, dan kun je ![hier]{https://github.com/mennoweerman/OostQuest/wiki/Blueprints} terecht.

Alle variabelen worden in PascalCase geschreven

Een functie wordt gebruikt wanneer je 10 of meer nodes hebt of als je de code wilt hergebruiken.
Bijvoorbeeld: Movement snelheid meegeven aan een ingespawnde vijand.
![afbeelding](https://github.com/mennoweerman/OostQuest/assets/70643398/4100b2c6-209c-46fa-97d8-766f56f7d3f3)
![afbeelding](https://github.com/mennoweerman/OostQuest/assets/70643398/50d70421-8d6a-4a87-ad19-7b2539b9c335)

Wanneer je een error message schrijft, gebruik je de format 'ERROR: (error message) in (blueprintnaam)'. De lengte van de print moet op minimaal 10 seconden worden neergezet en de tekstkleur moet rood.
![image](https://github.com/mennoweerman/OostQuest/assets/70643398/c98cf03b-ee75-4280-b5c3-eee4f333b8c7)  
Voor warnings gebruik je dezelfde format, maar dan met 'WARNING: (message)' en met een gele tekstkleur.

Macro’s worden gebruikt bij functionaliteit waar de blueprint een bepaalde executieorde moet volgen. 
![image](https://github.com/mennoweerman/ExamenGoblinRun/assets/70643398/519b6c38-7f49-495f-a188-c132267eaa09)

Een macro library wordt gebruikt om macro’s op te slaan die je door je hele project wilt hergebruiken.
![image](https://github.com/mennoweerman/ExamenGoblinRun/assets/70643398/3897636e-5226-4e58-86f5-9fb3afbb5411)

Je schrijft een categorie altijd in het Engels en met PascalCasing.
![image](https://github.com/mennoweerman/ExamenGoblinRun/assets/70643398/981102ce-4e12-4214-b6ae-70d354c02c53)

Comments worden altijd geschreven in het Engels.
Normale comments zijn wit
Comments die nog niet door de andere developers zijn gecheckt zijn blauw
Sub comments zijn zwart
Comments die om code heen staan die uiteindelijk verwijderd wordt moeten rood zijn
Comments om code dat nog verbeterd/aangepast moet worden zijn geel.