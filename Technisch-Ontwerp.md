## Technisch ontwerp, gebruik kopjes en ga er dieper op in met ook plaatjes en meer informatie (alle informatie van een feature). Als het meer tijd kost om het uit te leggen dan het te maken dan hoeft het niet in het technisch ontwerp.

## Point information

### BP_PointOfInterest: 
Vanuit de map waarin alle informatie staat van een punt halen we de building mesh en die zetten wij als standaard mesh in de construction script.
![image](https://github.com/mennoweerman/OostQuest/assets/70953228/1b22f996-e56c-4c4d-b546-4c6b45200d07)

## Quiz & Collectable

[Notulen voor het ontwerpen van de quiz feature.](https://mediacollegeamsterdam.sharepoint.com/:w:/r/teams/SDGAexamen20232024-Team09/Gedeelde%20documenten/Team%2009%20-%20Gemeente/Gemeente/Sprint%201/Notulen/Patricia/NotulenQuizFeature.docx?d=w70f5ad14e0d54899ad1c65be26a8ab7c&csf=1&web=1&e=pxAfXY) De quiz feature is een quiz waar je doorheen kan klikken en daarna een collectable kan krijgen. Ik heb deze notulen gemaakt om te plannen hoe ik het goed in elkaar kan zetten, aangezien het redelijk complex was. 

Uiteindelijk bestaat de quiz uit 3 verschillende Structs die in elkaar zitten en één Enumerator. De Enumerator heeft de verschillende locaties waar je in game langs kan komen. Deze wordt gebruikt in een Map variabele, samen met de Structs. Dit is waar alle instellingen van de quiz in gemanaged kunnen worden. 

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/8f09e650-a34a-484b-b8d6-366a1c152adf)

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/b5f77cc1-a651-41c1-a403-27393ce65a1e)

Als de developer andere vragen toevoegt in de inspector, dan worden die automatisch in de quiz gezet. 

Qua code zijn de grootste onderdelen hoe de quiz aanmaakt wordt en hoe je verder gaat naar de volgende vraag. 

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/be01d342-41e1-4faf-be63-bf8480cc93bb)

De quiz wordt in deze functie aangemaakt. Je ziet dat er twee dingen meegegeven worden aan de functie: de locatie waar je zit en de huidige quizvraag. Deze worden even opgeslagen zodat ze later makkelijk gebruikt kunnen worden. Onderaan zie je een Get node van Quiz Questions. Dit is de variabele voor alle instellingen van de quiz. Hier wordt gebruik van gemaakt om de quiz aan te maken, er wordt namelijk in die map gekeken welke vraag er bij de huidige quizvraag is, en dat wordt als tekst ingesteld op het quizmenu wanneer hij aangemaakt wordt. Nadat het quizmenu is aangemaakt en op het scherm gezet, gaat er een foreach loop door alle antwoorden die bij die vraag horen heen, en die worden ook op het scherm gezet. 

