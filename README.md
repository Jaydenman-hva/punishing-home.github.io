# Punishing Home
## Blog voor Punishing Home

Als project heb ik Punishing Home van Thinker gekregen. Punishing Home is een smart home dat gebaseerd op het gedrag van de bewoner reageert met sancties zoals het vergrendelen of sluiten van deuren of toegang blokkeren van apparaten. 

## Inhoudsopgave
1. [Oorspronkelijk Idee](#1-oorspronkelijk-idee "Oorspronkelijk Idee")
2. [Mijn rol](#2-mijn-rol "Mijn Rol")
3. [Experimenten en Prototyping](#3-experimenten-en-prototyping "Experimenten en Prototyping")
4. [Ontwerp- en Technische Keuzes](#4-ontwerp--en-technische-keuzes "Ontwerp- en Technische Keuzes")
5. [Problemen](#5-problemen "Problemen")
6. [Belangrijke Iteraties](#6-belangrijke-iteraties "Belangrijke Iteraties")
7. [Het Eindresultaat](#7-het-eindresultaat "Het Eindresultaat")
8. [Geleerd](#8-geleerd "Geleerd")
9. [Volgende Iteraties](#9-volgende-iteraties "Volgende Iteraties")

## 1. Oorspronkelijk Idee

### Sprint 1

<img src="./docs/sketch.png" alt="sketch" height="600"/>

Als eerst begonnen we allemaal met het maken van schetsen en ideeën op doen van wat we allemaal in het smart home wouden hebben en daarna konden discussiëren wat we wouden toevoegen aan ons Smart Home. 

### Sprint 2

Het idee voor sprint twee was om een LLM te gebruiekn om de AI te laten praten met de gebruiker. Uiteindelijk hebben we besloten om TTS te gebruiken om de AI te laten praten en het praten met de AI laten wachten. 

### Sprint 3

Idee voor sprint 3 was om feedback te verwerken van Society 5.0 en apparaten te laten samen werken met de AI. De lichten samen laten werken met het script. Waarbij dan de lichten langzaam rood worden naar mate de AI praat. Ook dat LED strip dan wit wordt bij de reboot. Daarnaast ook dat het grote licht langzaam flikkert.

### Sprint 4

In Sprint 4 lag de focus op het AI. Classifications toevoegen aan de ervaring, de LLM-keuze voor scriptgeneratie onderbouwen en de output van de camera laten doorwerken in het script. Daarnaast ontstond het idee om aan het einde van de ervaring een bon of sticker te genereren met een overzicht van de emoties die de gebruiker tijdens de sessie heeft getoond.

## 2. Mijn rol

Mijn rol binnen het project is de AI werkend krijgen en zorgen dat er AI plaatsvind binnen het project. Ideeën voor AI binnen Punishing Home is TTS, STT, Object recognition en een LLM. TTS en STT voor het praten met de AI en gesprekken kunnen voeren met het huis. Object recognition om te herkennen wanneer de bewoner thuis is en of alle klusjes gedaan zijn die gedaan moeten worden. Een LLM om antwoorden te geven op de antwoorden van de gebruiker. In sprint 3 kwam het idee naar boven om ook classification te gebruiken om te herkennen wat voor emotie de user toont. Met aan het einde de meest getoonde emotie op een bon te printen en die dan te laten zien aan de gebruiker. In sprint 4 heb ik een classification prototype gemaakt. Ook heb ik research gedaan naar welke LLM het beste is voor ons project en waarom. Uiteindelijk gekozen voor `gemma4:e2b`.

## 3. Experimenten en Prototyping

<img src="./docs/1sideRoom.png" alt="side room" width="200"/>
<img src="./docs/1topRoom.png" alt="top Room" width="200"/>
<img src="./docs/1topRoomTwo.png" alt="Top room" width="200"/>
<img src="./docs/2frontRoom.png" alt="Front room" width="200"/>
<img src="./docs/2topRoom.png" alt="Side room" width="200"/>
<img src="./docs/2tv.png" alt="tv" width="200"/>
<img src="./docs/2kitchen.png" alt="kitchen" width="200"/>
<img src="./docs/2wholeroom.png" alt="whole room" height="200"/>

Eerste prototypes die we nu hebben gemaakt zijn twee kartonnen huizen van hoe we willen dat het smart home eruit komt te zien. 

## 4. Ontwerp- en technische keuzes

### Sprint 1

Na het vergelijken van alle schetsen die we individueel hebben gemaakt samen met feedback van onze product owner, zijn we eruit gekomen om een 2 bij 1 kamer te maken met daarin een TV (die de AI manifesteert), speakers en een (interactieve) vaatwasmachine. Daarnaast ook diverse LED lichten, bank/stoel/zitplek, en wat andere apparatuur die we goedkoop kunnen verkrijgen.

### Sprint 2

Besloten om eerst alleen de een LLM het script te laten genereren en de STT later toe te voegen. De reden hiervoor is dat het script de basis is van het huis en dat we eerst een goed script moeten hebben voordat we de AI kunnen laten praten met de gebruiker. Ik heb ook gekozen voor een lichte versie van de LLM te gebruiken omdat deze sneller is en minder resources gebruikt, omdat we ook van plan zijn om de AI op een esp/pico te laten draaien. Kijken of het wel mogelijk is om zo een lichte AI te draaien.

### Sprint 3

In sprint 3 heb ik vooral gewerkt/gefinetuned, uit de feedback van society 5.0 bleek dat de AI te veel praatte en dat gebruikers zo afgeleid werden. Het was te eentonig. Daardoor werd dat mijn taak in sprint 3, meer testen wat mensen eng vinden/mensen aan het denken laat zetten. Zo hadden we dan meerdere mensen geinterviewed om te vragen welke volgorde van evenementen mensen het engste vinden. Daaruit bleek dat bijvoorbeeld het tonen van het camera beeld in het begin bleek dan het engst te zijn voor mensen waar je dan gelijk kan zien dat er iets mis is. 

### Sprint 4

Op basis van de eerdere LLM-vergelijking heb ik gekozen voor `gemma4:e2b` voor het genereren van scripts. Voor de classification heb ik gekozen voor EmotiEffLib (met het enet_b0_8_best_vgaf model) in combinatie met OpenCV voor de camera. 

De afweging was de balans tussen latency, memory usage en implementatie gemak in Python: een zwaarder model zou de feedbackloop tussen kijken en reageren vertragen, terwijl een ONNX-aanpak past bij een lichte lokale opzet.

## 5. Problemen

### Sprint 1

Ik kwam problemen tegen bij het brainstormen over wat er allemaal in het smart home kan en mogelijk is. Meeste van mijn ideeën waren te ambitieus en te moeilijk om binnen de hoeveelheid kennis en tijd voor elkaar te krijgen. Daarom ben ik voor wat simpelere ideeën gegaan. In het begin wou ik echt een interactieve wasmachine/wastafel waar de bewoner dan echt bezig was. Onze product owner wees erop dat het een ervaring moest zijn en niet een escape room. Daarom was dat idee geschapt.

### Sprint 2

Tijdens sprint 2 wist ik niet hoe ik als eerst de LLM samen kon laten werken met TTS. Ik heb toen besloten om eerst alleen de LLM te gebruiken om het script te genereren en daarna pas TTS toe te voegen. Voor het verbinden had ik de stof gebruikt uit een van de eerste lessen die we hebben gekregen. Waarbij ik ollama heb gebruikt om de LLM te laten draaien en de output van de LLM te gebruiken als input voor TTS. Uiteindelijk heb ik het werkend gekregen en kan ik nu een script genereren met de LLM en dit script laten uitspreken door TTS met piper-tts. In folder docs is er een m4a file te vinden van het script dat gegenereerd is door de LLM en uitgesproken door piper-tts. Elke keer dat de applicatie wordt opgestart en een script wordt gegenereerd, wordt er een nieuw script aangemaakt.

### Sprint 3

Problemen die ik ben tegen gekomen in sprint 3 waren lichten goed laten samenwerken met de rest en interviews regelen voor aanpassingen aan het script. Waarbij er al dus feedback uit Society 5.0 is gekomen, was meer gerichte feedback nodig om te kijken wat het beste in het script zou passen om dus te laten zien op FLOOR. Daarom heb ik meerdere mensen geinterviewed om te kijken wat het engste is en wat het beste in het script past. Door meerdere scenario's te laten zien en te vragen wat het engste is, konden we een beter beeld krijgen van wat het beste in het script past.

Ook moest ik kijken hoe ik de lichten goed kan laten samenwerken met de rest van het huis. Uiteindelijk heb ik ervoor gekozen om de lichten langzaam rood te laten worden naar mate de AI praat en dat het grote licht langzaam flikkert. Ook heb ik ervoor gekozen om de LED strip wit te laten worden bij de reboot van het huis. Ik wist niet hoe ik dit moest doen, dus ik had naar andere voorbeelden gekeken die ik op het internet zag. Bijvoorbeeld door naar stukjes code te kijken van andere mensen die dit al hadden gedaan door filmen te kijken van hoe ze dit hadden gedaan/stack overflow.

### Sprint 4

In Sprint 4 zat het grootste deel van de eerste lesvrije week met het seminar, waardoor ik minder tijd had voor de classifications. Toen ik eenmaal aan de slag ging met classifications, liep ik tegen problemen aan. De API aanroep van predict_emotions leverde een `TypeError` op door het verkeerd meegegeven van argumenten. Daarnaast geeft frame voor frame classificatie snel te veel onnodige lines in de terminal. Mijn oplossing was om de input te veranderen naar positionele argumenten, logits (dus de ongenormaliseerde scores) via softmax om te zetten naar genormaliseerde percentages (bijv. een top-verdeling die op 100% uitkomt), de output te bundelen in een variabele en het printen te beperken met een interval zodat de logging bruikbaar blijft. Dan de output op een bruikbaar formaat zetten voor de scriptlogica. Uiteindelijk heb ik een werkend prototype van de classificatie kunnen maken, maar het koppelen aan de script generatie is nog niet gedaan.

## 6. Belangrijke Iteraties

### Sprint 1

De belangrijkste iteraties zijn de schetsen en de kartonnen huizen. De huizen konden niet gemaakt worden zonder de schetsen/dan hadden we niet geweten wat in het huis kon/ging.

### Sprint 2

Belangrijkste iteraties zijn het script dat gegenereerd is door de LLM, door TTS laten uitspreken, en daarna het laten uitspreken samen met een persona wat dat mond beweegt wanneer de AI praat. Die wordt dat op de TV geprojecteerd. Die dan laten samen met een ventilator die aan gaat wanneer de AI praat en LEDs die roder worden naar mate de AI bozer wordt. In de docs folder staat er 1st version.mp4 wat een van de eerste versies laat zien van hoe het eruit ziet wanneer de AI praat. Na een guerilla test bleek dat een vrouwelijke stem geen goed idee omdat het bepaalde emoties opwekte binnen onze tester. Daarom hebben we gekozen om espeak te gebruiken, een andere tts engine. Daarna gebruik gemaakt van een AnalyserNode om de output van de TTS te analyseren en de mond van de persona te laten bewegen op basis van de output van de TTS.

### Sprint 3

Belangrijkste iteraties zijn het aanpassen van het script op basis van de feedback die we hebben gekregen van Society 5.0 en de interviews die we hebben gehouden. Scripts bevat nu dus meer variatie en is minder eentonigheid. Ook dat de lichten dus mee met de ervaring veranderen.

### Sprint 4

De belangrijkste iteratie in Sprint 4 was de stap van een losse script generator naar loop. Van camera-input via OpenCV -> gezichtsdetectie en crops -> EmotiEffLib-classificatie -> gestructureerde emotiepercentages in een variabele. Door de percentages niet alleen los te tonen maar ook als samenvatting (laatste meting en historie) bij te houden, ontstond een bruikbaar output om het script dynamischer te laten reageren op wat de gebruiker daadwerkelijk laat zien.

## 7. Het Eindresultaat

### Sprint 1

Eind van deze sprint zijn twee kartonnnen huizen gemaakt die we kunnen gebruiken voor de volgende sprint. 

### Sprint 2

Eind van deze sprint is een script dat gegenereerd is door de LLM en dit script wordt uitgesproken door TTS. Ook is er een persona die op de TV geprojecteerd wordt en die mond beweegt wanneer de AI praat. Het laat ook een het beeld zien van de kamer waar de gebruiker zich bevindt. Een ventilator die aan gaat wat laat zien dat de AI in controle van het huis is. LEDs die roder worden naar mate de AI bozer wordt.

### Sprint 3

Eind van deze sprint is een script dat aangepast is op basis van de feedback die we hebben gekregen van Society 5.0 en de interviews die we hebben gehouden. Scripts bevat nu dus meer variatie en is minder eentonig. Ook dat de lichten dus mee met de ervaring veranderen.

### Sprint 4

Aan het einde van Sprint 4 is er een werkend prototype voor classifications op de live camerafeed van de gebruiker, inclusief omzetting naar percentages en een samenvatting in Python. Hiermee vormt de classification een bruikbare basis om het script dynamisch aan te sturen en daarna een emotie-overzicht op een bon of sticker te printen.

## 8. Geleerd

### Sprint 1

In deze sprint heb ik geleerd dat het belangrijk is om goed te brainstormen en ideeën te bespreken met de product owner. Ook heb ik geleerd dat het belangrijk is om realistisch te zijn over wat er mogelijk is binnen de tijd en kennis die we hebben.

### Sprint 2

In deze sprint heb ik geleerd hoe ik een LLM kan gebruiken om een script te genereren en dit script kan laten uitspreken door TTS. Ook heb ik geleerd dat een lichte AI niet altijd de beste keuze is, omdat het minder resources gebruikt en sneller is, maar het kan ook minder goed presteren dan een zwaardere AI. Ook heb ik geleerd dat het belangrijk is om te testen en te experimenteren met verschillende AI's om te zien welke het beste werkt voor ons project. Met behulp van de feedback die we hebben gekregen op society 5.0 hebben we een richtlijn om op te werken.

### Sprint 3

In deze sprint heb ik geleerd dat het belangrijk is om feedback te krijgen van gebruikers en dit te verwerken in het script. Ook heb ik geleerd dat het belangrijk is om te testen en te experimenteren met verschillende scenario's om te zien wat het beste werkt voor ons project.

### Sprint 4

Ik heb geleerd hoe een simpele classification in de praktijk reageert op echte camera input en waar de moeilijkheden zit tussen model-API's, dependencies en leesbare output. Ik heb geleerd dat goede modellen (gemma4:e2b en EmotiEffLib) pas echt werken als de techniek eromheen klopt. Dingen als errorhandling, softmax afronding en rate-limiting zorgen ervoor dat de data ook echt bruikbaar is voor het huis.

## 9. Volgende Iteraties

### Sprint 1

In de volgende sprints gaan we de kartonnen huizen gebruiken als richtlijnen voor het maken van een echt smart home. We gaan kijken naar de mogelijkheden van de AI en hoe we deze kunnen implementeren in het huis. 

### Sprint 2

In de volgende sprints gaan we kijken naar de mogelijkheden van de AI en hoe we deze kunnen implementeren in het huis. We gaan ook kijken naar de mogelijkheden van STT en hoe we deze kunnen implementeren in het huis. Ook gaan we kijken naar de mogelijkheden van object recognition en hoe we deze kunnen implementeren in het huis. Meer apparaten aansluiten aan het smart home. 

### Sprint 3

Volgende iteraties zijn het maken van classifactions en dat dan laten werken op een camera die dan gericht is op de gebruiker. Gebruik maken van een camera om te kijken wat voor emotie de gebruiker toont en dat dan gebruiken om het script aan te passen. Aan het einde van de experience dan de gebruiker een bon/sticker geven waarop dan de emoties laat zien van de gebruiker tijdens de experience. Ook meer apparaten aansluiten aan het smart home. Blijven testen bij het maken van nieuwe functies en dan kijken of het goed werkt en of het goed samenwerkt met de rest van het huis. Ideeën zijn om een boor te gebruiken voor het geluid om zo dan bijvoorbeeld de gebruiker te laten schrikken.

### Sprint 4

De volgende stap is het daadwerkelijk koppelen van de opgeslagen emotion variables aan de script generation van `gemma4:e2b`, en dit uitgebreider testen onder wisselend licht, camerahoeken en gezichtsuitdrukkingen. Daarna wil ik de sticker maker aan het einde van de ervaring uitwerken, meer slimme apparaten (inclusief geluidseffecten zoals een boor) synchroniseren met de AI.