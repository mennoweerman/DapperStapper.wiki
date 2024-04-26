Hier zijn alle blueprints en gerelateerde onderdelen in terug te vinden. **Als een plaatje lastig te lezen is, graag openen in een nieuw tabblad!**

# 📌 Hints

![Spline](https://github.com/mennoweerman/DapperStapper/assets/54790202/a100d1d1-b850-4bf6-ac1f-788ef33e1614)

Dit is de Spline die ik op de map heb gezet (het witte lijntje met kleine puntjes die langs de hele route loopt). Deze spline wordt voornamelijk gebruikt omdat je heel makkelijk nieuwe punten op de route kan toevoegen en zo de juiste coordinaten af kan lezen.

![SplineEnInspector](https://github.com/mennoweerman/DapperStapper/assets/54790202/5b4cce16-815a-4159-b6a0-4a6a812d8070)

Dit is een punt van de spline bij het gemeentegebouw, en hoe dat eruit ziet in de inspector. Bij "1" zie je de coordinaten van het geselecteerde punt. Dit wordt gebruikt om te kijken welke hint de speler moet krijgen, dat zie je later terug.

![SplineInspector01](https://github.com/mennoweerman/DapperStapper/assets/54790202/4862ed93-4984-48c4-873a-9f87ca5a9b58)

Hier zie je de Map variabele "Spline Point Positions" in de inspector. Bij "1" zie je de coordinaten waar een hint hoort, dit wordt ingevuld door middel van de punten op de spline. Bij "2" zie je de tekst van de hint. Bij "3" zie je welke mesh er gebruikt moet worden als aanwijzing van de hint.

Op deze manier kunnen alle hints makkelijk bijgehouden en aangemaakt worden. Het is makkelijk te hergebruiken.

**WBP_CloseButton**
![CloseButton](https://github.com/mennoweerman/DapperStapper/assets/54790202/091c7c31-ae7e-47b2-a0af-a94cd3eb5e7d)
Dit is hoe de widget is opgezet.

![CloseFunction01](https://github.com/mennoweerman/DapperStapper/assets/54790202/d613895d-80ce-4a4f-81e5-b38695807b4e)
Deel 1 van de functie voor het sluiten van een widget. Eerst worden alle points of interest gepakt en weer klikbaar gemaakt, aangezien je de menu's die eroverheen staan sluit, dus je wilt weer punten kunnen aanklikken. Pieter Paaltje wordt van het scherm gehaald bij de Set Visibility functie, en zijn Static Mesh wordt leeggemaakt. Vervolgens zie je dat er van Self (CloseButton) de Parent wordt gepakt en daarvan 2x de outer object.

![CloseFunction02](https://github.com/mennoweerman/DapperStapper/assets/54790202/eae24992-dac0-4b21-8a29-a128919a0fdc)

Deel 2 van de sluitfunctie, nadat je 2x de outer object hebt gepakt wordt hij naar een widget gecast. Samen met de sluitknop wordt hier een array van gemaakt, zodat ze vervolgens allebij van het scherm verwijderd kunnen worden met de Remove widgets functie. Als laatst wordt er een referentie naar de Map Spline leeg gemaakt in het Hintmenu en de widget die altijd op het scherm moet staan tijdens gewone gameplay weer zichtbaar gemaakt.

**WBP_GameUI**

![image](https://github.com/mennoweerman/DapperStapper/assets/54790202/567d531c-5d01-49f0-b4eb-372ca7d95328)

Dit is hoe de GameUI eruit ziet in de editor.

![EventGraph](https://github.com/mennoweerman/DapperStapper/assets/54790202/2e388ebf-0ded-486b-bd6c-c3d566117305)

Als je op de knop linksboven op de GameUI klikt, zie je de meest recent verkregen hint opnieuw. Dit gebeurd ook alleen als de speler al een hint heeft gehad.

**WBP_HintMenu**

![HintMenu](https://github.com/mennoweerman/DapperStapper/assets/54790202/fcc3a7c9-9c21-4ae6-b694-fbf27383165e)

Dit is hoe het HintMenu is opgezet in de inspector.

![EventGraph](https://github.com/mennoweerman/DapperStapper/assets/54790202/bd93be56-6563-444e-8005-bc1b19cbc528)

Eerst wordt er in de Event Graph een referentie naar de speler geset, daarna wordt op elke Point Of Interest aangegeven dat er niet op geklikt kan worden, aangezien het hintmenu dan open staat.

**Location Enum**

![LocationEnum](https://github.com/mennoweerman/DapperStapper/assets/54790202/88b5349d-519f-4120-a190-c0de361daa49)

Alle locaties staan in deze Enumerator zodat ze gebruikt kunnen worden in verschillende functionaliteiten.

**S_PointHintInformation**

![PointHintInformation](https://github.com/mennoweerman/DapperStapper/assets/54790202/285e5d9e-6865-41ff-8a40-c7838984f2f7)

Dit is de Struct PointHintInformation. Hij bevat een Text en een Static Mesh. Hij wordt gebruikt in de MapSpline bij het geven van Hints.

**BP_MapSpline**

![EventGraph](https://github.com/mennoweerman/DapperStapper/assets/54790202/9f9ccc2a-43b4-4b30-96ad-839b691a0062)

In de Event Graph van de Map Spline set ik een referentie naar de speler.

![CheckPlayerCloseToHint](https://github.com/mennoweerman/DapperStapper/assets/54790202/9b6a2961-a36f-4f7e-86e7-bf1c91117567)

Deze functie, CheckPlayerCloseToHint, kijkt bij welk punt de speler het dichtst bij staat en geeft een hint op basis daarvan. SplinePointPositions wordt gebruikt om de mogelijke locaties te vergelijken met de positie van de speler. Daar loop je doorheen, vervolgens kijk je of de afstand van de speler tot het punt onder de waarde van MaxDistanceThreshold is om te kijken of de speler in de buurt van dat punt zit.

Dit wordt geset als boolean en vervolgens gebruikt bij completed. De waarde van het punt waar de speler het dichtst bij staat wordt opgevraagd, dit staat in de vorm van de struct PointHintInformation hierboven. De Return geeft deze Struct terug.

![GiveHintToPlayer](https://github.com/mennoweerman/DapperStapper/assets/54790202/42b2e806-de3d-4ea3-84b8-f159cdb632ec)

GiveHintToPlayer deel 1 haalt eerst de widget van de inventaris van het scherm af en doet de CheckPlayerCloseToHint functie om te kijken wat voor hint er gegeven moet worden. Vervolgens worden de twee waardes tijdelijk opgeslagen voor later gebruik binnen deze blueprint. Er wordt ook gekeken of de Text waarde leeg is. Zie deel 2 hieronder.

![GiveHintToPlayer2](https://github.com/mennoweerman/DapperStapper/assets/54790202/c95b849d-5066-4865-a8b2-574f213c5dd5)

Als hij niet leeg is, wordt het hintmenu aangemaakt met de juiste tekst en static mesh op het scherm.

**WBP_PointInformation**

![EventGraph](https://github.com/mennoweerman/DapperStapper/assets/54790202/83b2091e-32d3-4efb-8a0d-cd3abb28d410)

In de Event Graph waar gekeken wordt of er een quiz is of niet, krijg je nu een hint als er geen quiz aanwezig is. Anders krijg je de hint pas na de quiz.

**BP_PointOfInterest**

![EventGraph](https://github.com/mennoweerman/DapperStapper/assets/54790202/2e91b64e-bddf-4e2f-9c5c-6aa4b9647794)

Als de informatie over een punt opgevraagd wordt, kun je niet meer op punten klikken omdat het menu open staat.

**BP_QuizManager**

![Questions](https://github.com/mennoweerman/DapperStapper/assets/54790202/9d954797-21ee-4833-8b20-a22cf218bb17)

Alle locaties die een quiz krijgen zijn nu ingevuld. Dit staat in de Inspector en als default value van de Quiz Questions map.

![EventGraph](https://github.com/mennoweerman/DapperStapper/assets/54790202/1d3d3964-a0fc-44d3-847f-7575d11cd1e2)

In de Event Graph, bij Begin Play roep ik nu standaard het draaien aan van de collectable. Dit doe ik omdat het eigenlijk gewoon eindeloos door mag draaien en ik het zo niet apart aan hoef te roepen als je een hint op het scherm krijgt. Het Hintobject gebruikt namelijk het zelfde object op de speler om weergegeven te worden als de collectables wanneer je ze ontvangt.

![EventGraph2](https://github.com/mennoweerman/DapperStapper/assets/54790202/5343cfd5-7d0b-4998-889b-14a080f9ccf7)

Ook set ik verschillende referenties in de Event Graph.

![ShrinkCollectableFunction](https://github.com/mennoweerman/DapperStapper/assets/54790202/956dfa21-197c-4ef8-aab9-076c24a08d78)

Aan het einde van de krimpfunctie wanneer je een collectable hebt aangetikt, geef ik de speler de volgende hint.

**TopDownCharacter**

![EventGraph](https://github.com/mennoweerman/DapperStapper/assets/54790202/4675d7a3-a9ee-43b0-a794-5d6f15f7155a)

Hier set ik een paar referenties in de Begin Play.

![RepeatHint](https://github.com/mennoweerman/DapperStapper/assets/54790202/3e931ac0-b59f-4d81-92e8-9b19ce9df9b0)

Deel 1 van de functie om een hint opnieuw op het scherm te zetten. Hier wordt gebruik gemaakt van de opgeslagen meest recente hint tekst en mesh. Als die niet leeg zijn, ...

![RepeatHint2](https://github.com/mennoweerman/DapperStapper/assets/54790202/2923fa3f-a2e3-4cf2-ae57-bbaddb8fbebc)

... wordt de widget die standaard op het scherm staat weggehaald en de hint menu widget op het scherm gezet.

# 📌 Point Information
![CloseFunction02](https://github.com/mennoweerman/DapperStapper/assets/54790202/eae24992-dac0-4b21-8a29-a128919a0fdc)

**BP_PointOfInterest (Blueprint)**
![image](https://github.com/mennoweerman/OostQuest/assets/70953228/1b22f996-e56c-4c4d-b546-4c6b45200d07)

Hier zorg ik ervoor dat op de construct de mesh van het gebouw correct word laten zien.

![image](https://github.com/mennoweerman/OostQuest/assets/70953228/d34a74d2-f054-4378-9664-306f50ada283)

Hier zet ik een referentie naar de quiz manager van patricia

![image](https://github.com/mennoweerman/OostQuest/assets/70953228/fb67bdb1-4c4d-4e30-8e60-e3c3848a56d1)

Als er op het gebouw klikt, dan zal een keer als de informatie gevonden word een referentie van het punt doorgegeven aan de quizmanager. En dan word de point information widget gemaakt en aan het scherm toegevoegd.

## E_LocationEnum (Enum)
![image](https://github.com/mennoweerman/OostQuest/assets/70953228/22c158a8-30a8-485f-af70-485205d96776)

Enum waarin alle locaties staan voor alle Points of Interest 

## S_Info (Struct)
![image](https://github.com/mennoweerman/OostQuest/assets/70953228/cfd91164-6a5d-4a33-99fd-a647752d4bae)

Struct met een mascot pose mesh en slide text voor alle info per slide

## S_LocationInfo (Struct)
![image](https://github.com/mennoweerman/OostQuest/assets/70953228/2dab1b9e-8c2c-40d3-aea2-9112b7e3eeeb)

Struct met een building mesh van het gebouw en een array aan slide informatie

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

# 📌 Quiz
## Structures
### S_QuizAnswer
![image](https://github.com/mennoweerman/OostQuest/assets/54790202/b6497458-2e73-449a-8eb8-b9cd6c9540a4)

Dit is een structure die bestaat uit een Text en een Boolean. De Text is voor het antwoord op een vraag, en de Boolean is om aan te geven of het een correct antwoord is of niet.

### S_QuizQuestion
![image](https://github.com/mennoweerman/OostQuest/assets/54790202/dae73ce3-a413-4a32-b504-6009d4503046)

Dit is een structure die bestaat uit een Text en een lijst van S_QuizAnswer structures. Hij is ervoor om als Text de quizvraag in te kunnen voeren en daarna een lijst van mogelijke antwoorden in te kunnen stellen.

### S_QuizQuestionSet
![image](https://github.com/mennoweerman/OostQuest/assets/54790202/865bcf95-b480-483f-b3ab-418bcf635c04)

Dit is een structure die bestaat uit een lijst van S_QuizQuestion structures, een mesh voor de collectable en een boolean of de speler wel of niet al de collectable heeft gekregen. Dit zijn de waardes die nodig zijn om de quiz goed in te kunnen stellen.

## Function Libraries
### FL_WidgetFunctions
Dit is een Function Library voor functies die met widgets te maken hebben.

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/064268e4-80a1-4bd9-beb3-c2bfd3705589)

Dit is een functie die gebruikt wordt om meerdere widgets vanuit een lijst van het scherm te verwijderen. Dit gebruik ik omdat ik meerdere widgets wou weghalen, maar ze refereerden naar elkaar, dus moest ik het van buitenaf doen omdat ze anders elkaar moesten gaan verwijderen en dat moet niet hun verantwoordelijkheid worden. De reden dat het in een functie library zit is omdat het een hele generieke functie is die niet per sé op één specifieke plek hoeft. Nu kan het makkelijk vanuit overal aangeroepen worden.

## Blueprints
### BP_QuizManager

De QuizManager is een object wat altijd in de wereld staat en de functionaliteiten van de quiz aanroept. Ook slaat het de data van de quiz op en is het het object waarop de developer alles van de quiz (zoals de vragen en collectables) in kan stellen.

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/f7bea3fc-bb24-41f7-a802-3452ef961fa0)

De instellingen van de quiz in de inspector. Hier zie je de locaties (Dappermarkt, Brandweer) en daaronder de quizvragen ("Hoe veel dagen in de week is de Dappermarkt open?", "Kun je op de Dappermarkt ook vis kopen?") en weer eronder de antwoorden ("Ja", "Nee") en of het het goede antwoord is of niet. Daarna zie je een variabele genaamd "Collectable", dit is een mesh variabele waar je de collectable in kan zetten die de speler krijgt na het goed beantwoorden van de bijbehorende quiz. Ook zie je hier een boolean onder waar bijgehouden wordt of de speler deze collectable al heeft.

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/7772eaa8-cb2e-4b34-8432-e17bb9c8c6df)

De verschillende variabelen in de BP_QuizManager.

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/9a4f2f9f-5514-4baa-b4b0-cf88761b2bbf)

Het zetten van een referentie naar de speler.

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/35226183-5fee-45a1-af5a-0391769f68a6)

Aan de linker kant zie je de Start Rotating Collectable functie waardoor de collectable gaat draaien op het scherm. Hij start een timer die gebruik maakt van een variabele genaamd Rotation Interval, dat is hoe lang de timer duurt. Hij staat op looping, dat betekend dat hij elke keer opnieuw afspeelt. Vervolgens voegt hij een rotatie toe aan de Z as van de collectable, dit met behulp van een variabele genaamd Rotation Speed. 

Rechts zie je de StartShrinkingCollectable functie voor het laten krimpen van de collectable wanneer de speler hem aantikt. Dit lijkt heel erg op de functie van het draaien. Het voegt langzaam een rotatie toe, maar hierover zie je meer in een latere screenshot.

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/618737f7-d66d-46ea-ac28-9d893af0c96c)

De Start Quiz functie is de functie die de quiz goed opzet. Hij bekijkt eerst welke vraag er aan de beurt is, en maakt een widget hiervoor aan. Vervolgens loopt hij door alle antwoorden heen die daar bij horen, en voegt ze als knoppen toe aan het menu.

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/133fef6e-5528-4e14-b938-6ef93820e31b)

De functie Question Answered Correctly is wat er uitgevoerd word om naar de volgende vraag of het einde van de quiz te gaan. Eerst wordt er gekeken welke collectable er bij de huidige quiz hoort, vervolgens word er gekeken of er nog een vraag is en het oude quizmenu wordt verwijdert. Voor de volgende stappen, zie de afbeelding hier onder a.u.b.

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/0b267453-2d8e-441f-b480-f1856eaf7ec9)

Als er een volgende vraag is, gaat hij de "Start Quiz" functie opnieuw aanroepen. Zo niet, gaat hij de collectable op het scherm zetten met een widget erbij die zegt "Gefeliciteerd, je hebt <collectable naam> gevonden!" of "Je hebt <collectable naam> al in je verzameling.", afhankelijk van of de speler het al een keer heeft afgerond of niet. Ook begint hij met het draaien van de collectable.

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/a738d193-ddac-4d35-ab86-9e8820966a50)

De functie Shrink Collectable Function (hij heet ...Function omdat er al een event is genaamd Shrink Collectable) zorgt ervoor dat de collectable langzaam krimpt. Hij haalt eerst de tekst weg die onder de collectable staat. Vervolgens kijkt hij of de schaal van de collectable nog groter is dan 0. Zo ja, dan krimpt hij hem verder, door de waarde van de variabele "Shrink Speed" van de schaal af te trekken. Voor de volgende stap, zie de afbeelding hieronder a.u.b.

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/b01e2314-670a-49bd-b71a-fb99ee021f6c)

Zo nee, haalt hij de collectable weer van het scherm af en zet de schaal terug naar 1 voor de volgende keer dat een collectable wordt laten zien. 

## Widgets

### WBP_AnswerButton

De AnswerButton is een knop voor het antwoord van een quiz. Meerdere van deze worden aangemaakt op het quizmenu zodat de gebruiker er een aan kan klikken.

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/ee5cf8c0-9027-49d5-8753-67579463495a)

De variabelen in deze widget. Pressed Color Correct & Pressed Color Incorrect zijn de kleuren die de knop heeft nadat je erop heb geklikt. Time Between Questions is de wachttijd die de speler krijgt als hij een vraag goed beantwoord heeft tot dat de volgende vraag komt.

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/f76af983-db1d-43de-84d3-6b719533a858)

Dit zijn de standaard waardes van de kleurvariabelen.

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/a1b4556d-0671-445f-bc10-7e69099759cd)

Dit is hoe de widget is opgezet in de designer.

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/9e9d836c-baa6-4cdb-8850-e4b7a5712f59)

Hier wordt er in de construct (wanneer deze knop wordt aangemaakt) eerst een referentie gemaakt naar BP_QuizManager en daarna wordt er ingesteld welke kleur deze knop heeft als je erop drukt. Dit telt alleen voor de tijd dat je hem ingedrukt houdt. Er wordt met behulp van een Select node gekeken of het het goede antwoord is en hij dus rood of groen moet hebben.

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/23125c41-798e-489d-90fa-92ac859b0563)

Het On Clicked event verandert de kleur van de knop daadwerkelijk nadat er op geklikt wordt. Dit past de tint van de knop aan zodat hij groen of rood blijft nadat je erop hebt geklikt, niet alleen terwijl je erop klikt. Ook past het de kleur aan van wanneer je er overheen zweeft met de muis, anders zag je hem dan weer terug gaan naar zijn standaard kleur.

### WBP_CloseButton

Dit is de sluitknop. Hiermee kun je een menu ten allen tijde sluiten.

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/ccf7fcff-251e-4f4d-b964-04ba5bb6748e)

Dit is hoe de widget is opgezet in de designer.

![EventGraph](https://github.com/mennoweerman/DapperStapper/assets/54790202/fdc71b18-f275-49c4-a339-64419a1802ce)

Op de construct (wanneer deze widget wordt aangemaakt) maakt hij eerst een referentie aan naar de QuizManager, de speler en de Map Spline. 

Bij de On Clicked reset hij of je op een Point Of Interest kan klikken, verwijdert hij de mesh van het informatie object (meer hierover in de feature Info Points van Menno) van het scherm, en verwijdert hij de widget waar hij in staat en zichzelf met behulp van de Remove widgets functie. 

### WBP_CollectableAcquired

De CollectableAcquired widget is een menu wat tevoorschijn komt wanneer je een collectable hebt ontvangen door de quiz af te ronden. Als je hem nog niet had, staat er een felicitatie. Als je hem wel al had, staat dat er bij. 

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/e5e441e3-0e9b-4e39-8193-d4e0bebb261c)

Dit is hoe de widget is opgezet in de designer.

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/e1e077a9-b93a-4383-bcca-2fff01b4dca2)

De variabelen, de Tekst is waar de melding in staat die je ziet wanneer je een collectable krijgt.

### WBP_QuizMenu

Het quizmenu is het menu waar de quizvraag en de antwoorden die daarbij horen op staan.

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/d649b132-f922-4a43-95e4-53ce03f4ed81)

Dit is hoe de widget is opgezet in de designer.

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/a2ce3304-c7b4-408c-9a75-fa57041a4a07)

De variabelen, de Text is waar de quizvraag in staat.

![image](https://github.com/mennoweerman/OostQuest/assets/54790202/87d3fecc-d76e-4c63-ae11-84be23df08ef)

De Add Button functie is een functie om de antwoorden van de quiz als knoppen toe te voegen op de quiz wanneer hij op het scherm aangemaakt wordt.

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
