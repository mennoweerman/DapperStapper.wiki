## ⚠️ Feedback: Zorg ervoor dat het gewoon duidelijk wordt, haal spellingsfouten weg, als jullie allemaal weten wat het betekent is het goed. Ik wil als beoordelaar kunnen controleren of jullie je eraan hebben gehouden. Dus link hier door naar de Blueprints pagina van de wiki!!! Deze tekst pas weghalen als alle punten hieruit zijn geimplementeerd a.u.b. ⚠️ 

Alle variabelen worden in PascalCase geschreven

functie: 10 nodes of herbruikbaar

Een functie wordt gebruikt om functionaliteit in een blueprint in kleinere onderdelen te verdelen. Hiermee behoud je de single responsibility van de functionaliteit.
Je maakt een functie wanneer je bijvoorbeeld een aantal nodes hebt die je meerdere keren gebruikt in één blueprint.
![image](https://github.com/mennoweerman/ExamenGoblinRun/assets/70643398/305daa7e-a97d-4087-883b-7bd547e6e868)

Een pure functie wordt gebruikt om values te returnen die meteen opgevraagd kunnen worden.
Een voorbeeld hiervan is een get-methode van een of meer variablen.
![image](https://github.com/mennoweerman/ExamenGoblinRun/assets/70643398/5269499c-8c68-4ec6-8702-49d8a4bd694d)

Een function library wordt gebruikt om functions op te slaan die je door je hele project wilt hergebruiken.
![image](https://github.com/mennoweerman/ExamenGoblinRun/assets/70643398/fa541e52-cedd-47b9-ac4c-8b4a72d897e6)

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