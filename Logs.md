### 27 dec 2027
- savegame mogelijk niet correct : als de game al een keer gespeeld is, dan kan de speler niet meer het level eindigen, zelfs niet als die een nieuwe game begint
- speler kan door de vloer als de pooldoor getriggered is zelfs als die geblokkeerd wordt
- knop blijft groen zelfs als de speler een nieuwe game start
	- lijkt er op dat de savegame niet goed werkt ---> check new game
- savegame gereset bij het starten van een nieuwe game
- triggers verkeerd gebruikt: remnants van oude triggers in de game die niet meer gebruikt worden. niet er uit gehaald nog. gebruik nu een blueprint. Let op, dez eblueprint zit in meerdere levels, had per ongeluk een build gemaakt waarbij alles naar het laatste level ging
### 25 dec 2026
- microsoft autologon aangezet op de skikk GUEST. pw ingesteld, linker heup kijken voor tip. shell:startup om in de startup map te komen
- auto start game
- gamebar er uit gesloopt
- ook login naam veranderd zodat overal nu guest staat
### 21 dec 2026
wukashian playthrough:
- had ook de ui overlay die steeds verdween. Ben er denk ik achter waarom: had een button gemapt voor sluiten [b, wat ook crouch is]. deze button echter was verkeerd gebruikt en moet helemaal niet gemapt worden. sluiten van de menus wordt via de UI zelf beheerd. er uit gehaald #fixed
- animation sequences in actors weggehaald. Na langer spelen liepen ze vaak vast. in plaats daarvan een timeline systeem met lerp gemaakt.
- cookie toegevoegd als de speler meer dan 15 rondjes maakt in de hallway levels. 2 verschilende outcomes. 
- WTF: build heeft geen werkende mouse look #fixed. build had de mouse multiplier op 0 gezet. nu in savegame standaard waarden gezet zodat dat niet weer vastloopt.
	- miss even checken dat het ook direct in de savegame wordt opgeslagen bij het opslaan in het menu!
	
### 20 dec 2026
- hotel gevonden waar ik de foto van heb: https://commons.wikimedia.org/wiki/File:Long_Royal_York_Hallway.jpg - Fairmont Royal York hotel
### 18 dec 2026
- spa level teleportation gefikst: moest exact, heb het nagerekend door de 2 blueprints afstanden van elkaar af te trekken. ook wat aanpassingen gedaan en een extra offset aan het einde toegevoegd. Die ziet er een beetje wonky uit en stuurt de speler vliegend naar beneden maar dat is OK voor de playthrough en demo.
- geluiden toegevoeged voor immersie: glijbaan, bouncy balls, rollen.
- rondje hotel level gespeeld. volgende bugs gevonden:
	- na de glijbaan blijft de half height van de crouch hangen?
	- de crouch implement om niet te glichten werkt niet goed. nu uitgehaald, nakijken.
	- HUD check in menu stoppen dat als hij verdwijnt dat hij iig terugkomt. nog niet achter waarom hij soms verdwijnt. verdwijnt ook zonder widget implement
	- texture streaming nakijken: mipmaps mogelijk niet goed ingesteld
	- wallpaper normal texture is scheef geplaatst
	- trappenhuis collider van de trap is te laag bij beide trappenhuizen
	- mannequins toevoegen.
	- de tweede lift vervangen voor een fake - binden aan 2 trappenhuizen met neplift.
- jana playthrough: was erg enthousiast, heeft een paar bugs gevonden OA ui overlay. zie ander bugs in Footlocker teamweek boekje.
### 17 dec 2026
- level handling gebeurt in elevator blueprint - dus ook demo level handling
- glijbaan glijen toegevoegd
- springplank aangepast
- trap logica angepast - maar is nu glitchy
- demo versie aangezet, bijna klaar voor shipping
### 16 dec 2026
- taken voor vandaag:
-  [ ] demo versie maken
-  [ ]  hotel nakijken op laatste fouten, playtest exporteren
-  [ ] screenshots maken hotel en posten
-  [x] I am stuck button reintroduceren voor zowel playtest als demo
-  versie nr in gameinstancemanager geintroduceerd via versionTxt. verschijnt in MENU
### 15 dec 2026
- vrijstaande badkuip blokkeerde de lichtbuild. er uit gehaald.
- level nagelopen op evt fouten of blokkade, zaten een paar doorgangen scheef door laatste toevoegingen.
### 11-12-2026
- poolroom bijna af - textures toegevoegd en meshes gefinetuned.
- moet poolroom texture nog seamless maken
- moet niagara checken
- poolroom mosaiek nog mken / instellen
- poolroom lichtjes nog toevoegen
### 08 dec 2026
- veel toegevoegd aan hotel level. moet nog rose petals decal in rose hal met bad toevoegen.
- moet nog veel collisions checken nieuwe meshes. rondjes lopen. collision zichtbaar maken. 
- veel lichten nog te fel. 
- lichtbakken lukt niet door crash: uitzoeken wat het veroorzaakt. 
- sommige tegels zijn nog niet roze in hotel level.
- paths zijn nog niet afgebakend, speler kan nog overal uitlopen. fiksen.
### 07 dec 2026
- VEEL meshes toegevoegd --> collisions nog niet aangepast.
	- poolroom
	- hall L en R enkelvoud
	- hall corner
	- hall trappenhuis 2x
- besloten om niet autogenerate te gaan gebruiken. Level moest gisteren klaar zijn. toewerken naar eindproduct. 
- julia, jana en aleksandar gevraagd als playtesters. 3 meer kiezen. volgende week opsturen. hoe dan ook.
- sfeer veranderd. moet tegels nog roze maken of meer shiny. meer naar dreamcore aesthetics.
- moet vrijdag de planning aanpassen voor aankomende weken. CCC is al over 3 weken, dan MOET er een werkbare copy op steam staan. uiterlijk einde volgende week dus een playtest uploaden op steam!
### 04 dec 2026
- moest wat tweaken in hotelblockmanagement omdat ik parents gebruik nu: de parents hebben zelf een positie waardoor het spawnen nu met specifieke offsets moet gebeuren. Het is wel handiger als objecten in een parent zitten om makkelijk te kunnen ordenen en verwijderen.
- omdat for each loop niet / slecht werkt in editor, edit ik met spawnen in editor en ctrl+z. zo hoef ik niet elke keer alles handmatig te verwijderen. het kan ook anders, maar is bewerkelijker.
### 2 dec 2026
- menuingame aangepast, opletten of HUD nog ssteeds verdwijnt on close
- zie ook nu geen issues meer in savegame: init toegevoegd zodat de savegame ofwel bij het opslaan van progress, of wel bij het opslaaan van level data gebeurt [maar is in principe altijd progress].
- hotel level check in de lift verloopt niet goed:  hij gaat naar het hotel ook als het hotel op false staat [kan dat zien].
- nieuw idee gekregen: delen van de oude levels terug laten komen in het hotel level: de pool, labyrinth, playground en hallway, maar dan alleen details, en maak het vreemd / liminal
- ik heb een aantal actors nu allemaal onder de parents gezet maar nu zijn veel orientaties en posities niet meer goed. daar moet ik even naar kijken. denk ff aanpassen miss world vs local position.
- 2 nieuwe hallways gemaakt met maar 1 kant een deur. nog te implementeren.

### 1 dec 2026
- ok de menu knoppen werken nu voor zowel muis als controller. er is alleen 1 probleem als het menu een paar keer aan is geweest, dan verliest hij de HUD. 
- ook wordt de savegame niet herkend / als er 1 level is gespeeld, dan komt er geen continue in het hoofdmenu.
	- het lijkt er op dat level progress niet goed wordt opgeslagen in de game instance manager. want er is wel een savegame aanwezig.
	- ok weird: stage 2 added, maar stage2 print gewoon false. dus daar gaat iets niet helemaal goed. ook is er een denkfout met de levels: als het level eindigt moet hij opslaan welke afgemaakt is, niet als hij begint, want dan zou je alle levels kunnen skippen en zo naar het eindlevel gaan - oh wacht, vgm had ik dat gedaan door previous level te fetchen. maar ook dit is cheatgevoelig. beter an het eind van elke game een triggerbox gebruiken zodat ik vanuit daar de 'updategameprogress' in gameinstancemanager kan aanroepen. #fixed - ik heb ook de gameinstance manager opnieuw moeten aanroepen in het menu, die verloor hem ergens in het proces [ waarom, no idea]. 
	- continue wordt nu gezien als ik 1 game speel. moet nog uitzoeken of dit werkt in build.
		- continue wordt niet gezien als ik in dezelfde game laad, dan terug ga naar main menu, en dan weer wil laden - hij laat geen continue zien en ook geen level progress [in print]. savegame logic goed nakijken.
- ook moet k het timer event nog uit menu halen --> hij roept het nog aan in de message log kun je het zien.
- button 4 gaat naar de spa - dat klopt niet
- als ik 1 level behaal, dan gaan alle andere stages ook op true --> zoek uit waarom.
- de triggerbox voor level progress is nog niet  toegevoegd in de speeltuin en in het labyrinth.
### 30 nov
- ui gefikst met een master settingsmenu die de widgets switched vanuit daar. moest nog wat fiksen maar nu werkt alles goed. moet nog wel alle blueprints opschonen.
### 29nov
- notitie over de savegame: er is inderdaad een savegame altijd, want de usersettings worden ook opgeslagen daarin. misschien is dit niet handig.
	- aparte savegame gemaakt voor settings - voorzie problemen anders met new games
	- functie heet: load game settings data	
- aantal verbeteringen ein simplificaties in de bools toegevoegd: blijft finicky en de muis cursor wil maar niet verdwijnen. niet getest in build.
- bijna alle bugs eruit gehaald. alleen set focus werkt niet altijd als de speler B drukt --> hij verloor de memory van de menuingame variable, heb hem handmatig alle widget laten verwijderen en opnieuw alles gespawned.
	- focus doet het nu alleen niet meer bij terugkomen in menu --> deed het vgm eerst wel, maar heb iet saan gepast. morgen verder naar kijken
	- 
### 28 nov
- er zitten nog veel bugs in de menu interactie. wel alle controller logica nu er in gezet en een muis herkenning er in gezet [dus hij switcht tussen muis en controller]. Echter zitten er nog wel wat kinderziektes in. zo zijn bvb nu de shoulder acties in de settings menu's niet meer werkend. IPV de menu interactie doet deze nu de spelerinteractie > nakijken.
### 25 nov
- paar bugs gehaald uit menu interactie
- menus gaan ofwel terug naar main ofwel naar in game, afhankelijk van vanuit waar het wordt aangeroepen
- controls menu bij de rest gevoegd van de settings: moet nog iets voor keyboard controls misschien.
- savegame nakijken: werkt het nu echt? het lijkt er op dat er altijd een savegame aanwezig is, zelfs als er een nieuwe game wordt gestart en de savegame dan verwijderd zou moeten zijn.
- menu grotendeels gefikst maar er zitten nog bugs in. bij meerdere keren verschillene knoppen indrukken verliest hij focus op meerdere paginas, bvb bij de settings, en dan komt hij niet meer terug bij de originele focus.
### 24 nov
- demo nog niet gepost - geert geholpen met zijn pc, die start niet meer op.
- demo heeft minimaal nodig:
	- controller controls werkend
	- 2 [?] werkende levels
	- geen rare bugs of glitches
### 18 november
- trailer gepland en gepost.
- gifs exporteren met de converter 'adapter' met deze command in cmd: 
- cd /d "C:\Users\gebruiker\DaVinci Resolve Media\IHBH_trailer_nov2026_2\Renders"
- palettegen filter installeren: winget install -e --id Gyan.FFmpeg
daarna:
for %F in (*.mov) do ffmpeg -y -i "%F" -filter_complex "[0:v]fps=15,crop=iw/1.06:ih/1.06,scale=640:-1:flags=lanczos,split[a][b];[a]palettegen=reserve_transparent=0[p];[b][p]paletteuse=dither=sierra2_4a" -an -loop 0 "%~nF_gif.gif"
### 16 november
- in graphics settings wordt alles gereset als de gameplay settings worden opgeslagen [bvb fov wordt aangepast naar 0]
	- het lijkt er op dat deze settings ook niet in de savegame zitten - naar kijken
### 12 november
- tunnel checkup aangepast naar throughroom [zodat er altijd minimaal 1 is]. echter krijg ik nu bij enkele respawns in editor een complete freeze. dus er gaat iets nog niet helemaal goed.
- post procesing aangepast: lichtje in speler iets helderder gezet en de andere lichten meer gedimd voor een dramatischer en meer retro foto effect.
- de tweede rij in hotel level spawned altijd deuren en altijd op dezelfde plek. dat klopt niet. dan spawned hij vaak ook alleen nog maar deuren tot ik opnieuw laad. --> refresh nodes verhelpt het probleem > mogelijk is de blueprint fucked.
- had een math probleempje met het spawnen van de 2e rij. is nu opgelost. volgorde klopte niet en er moest een fix bij voor de startindex [die is namelijk -1 + 3 dus 2, die moest er af]

### 11 november
- macro gemaakt voor static mesh component vergelijking: compare static mesh comp. Maakt het iets compacter.
- Alarm_Lfit tag nu ook compared toegevoegd in de ElevatorLogic function in de PlayerPawn blueprint. deze miste nog waardoor de knop niet werkte. #fixed
- planning gemaakt [[Planning]]
- laatste level heeft soms geen deuren : cleanup gebeurt niet goed. Dit is alleen een probleem als er al objecten staan in het level --> in principe geen probleem
- het spawnsysteem is bijna goed, maar er is iets geks met de deuren spawnen in de tweede rij. dacht eerst dat het alleen een offset nodig had maar ik zie nu dat als ik een offset zet het ook niet overeen komt.
- hij zegt dat er door blocks zijn zelfs als die er niet gespawned zijn. soms spawned er alleen de tunnel en niets anders... heel raar.
### 09 november
- probleem opgelost met spawning : hotelblockmanagement spawnde geen nieuwe special blocks maar ik had special block index te vroeg + random gedaan. dat moet pas aan het einde anders matcht er nooit iets. 
- soms wordt de gang niet gegenereerd met deuren, uitzoeken waarom #problem - wel een extra mechanisem in gezet zodat het opnieuw gaat. weet niet of het goed werkt
- level moet geoptimaliseerd worden en later gebakken. 
- begonnen met second row - werkt nog niet.
- allerlei kamers toegevoegd en bij sommige kamers extra randomness laten genereren. weet niet of dat goed werkt. lijkt allemaal zelfde random te zijn. 
### 08 november
- lift in spa even uit de maisondelllis blueprint gehaald en zelf in de wereld gezet voor het geval dat dit de reden is dat de lift daar niet open wil na het spelen van andere levels [kwam weer uit speeltuin]
- speler moet eigenlijk altijd terugkomen in die lift - speler terug laten komen in level1 - extra #fixed
- lampje toegevoegd aan speler zodat ze iets zien als het heel donker is
- speler kan bij de speeltuin uit de rechte ronde tunnel glitchen - later oplossen
- de progress weerspiegelt niet in het extra level 1 level : alles is meteen te zien
- bedacht om toch even te kijken of ik het hotel level kan maken: ik denk dat als ik het simpel hou en het niet geheel generatief maak [wat eigenlijk misschien iet heoft] dat het dan prima is. als ik 200 blokken op de Y as spawn dan is de tunnel lang zat. prop er een 'kapotte' lift aan op het einde of simpelweg een doodlopende gang [miss met een bordje of een lift 'out of order], en de eerste 'slurf' is klaar. daarna moet ik alleen de kamers automatiseren en zorgen dat de deuren niet naast elkaar kunnen spawnen. zo heeft de speler elk level toch iets nieuws, misschien.
	- leuk om hier ook een achievement van te maken, bvb als de speler alle gangen uitloopt >> later #achievementidee
### 07 november
- savegame notify logic aangescherpt. game moet niet saven in 1e level alleen - nog niet aangepast zodat ik kan testen #fixed
- overlay spawn nu in elk level blueprint zodat de timer kan lopen voor de begin message
- elevator buttons werkten niet omdat ik ook een tag systeem gebruik naast de item identifiers > Elevator Logic functie. Geen idee waarom ik dit zo heb gedaan. Lijkt me redundant. Maar misschien voor een reden? --> nog niet gefikst, de G en alarmbutton werken nog niet.
	- huh - zit een elevator logic in zowel speler als elevator blueprint. dat is niet goed. vgm wordt de speler gebruikt. ga de functie in elevator weghalen.
	- #fixed knop G werkt nu. Alarmknop nog niet.
- liftdeuren soms niet open in de spa... #fixed --> niet zeker of 100% fixed maar er miste een bool aan het einde van de door check. ook miste er een aparte logica voor de buitenknop voor de andere levels. --- #problem nog steeds gaat hij niet open. speelt wel geluid af. laatste constatering: ga naar speeltuin daarna naar de spa. druk op knop open.
- level 1 extra [als speler terugkeert] doet iets blokkeren bij de trap - waarschijnlijk van het uitschakelen van elementen, maar ben er nog niet achter wat --> collision van onzichtbare liftelementen stond nog aan.
	- items toegevoegd die worden ingevuld aan de hand van de levels die gedaan zijn. getest met setgameprogress in gameinstancemanager.
- in gameinstance manager haalt hij nu elke save game de current level name toe en voegt hij het level ervoor toe aan de levelprogress. - nog niet volledig getest
- wat meshes hiervandaan gehaald, best prima website: https://archibase.co/#gsc.tab=0 en https://free3d.io/model/Graves-Task-Lamp/a098b568#gsc.tab=0
### 06 november
- geen print strings. EnableAllScreenMessages al aan gezet maar dat werkt niet.
	- blijkbaar dit gedaan in player blueprint: `Event BeginPlay` → `Execute Console Command` met `DisableAllScreenMessages` --> wee tniet of dit het heeft opgelost
- #fixed overlay dot verdween: heeft iets te doen met de savegame die ik heb toegevoegd in begin van elke level: maakte geen overlay aan na message --- message is echter niet te zien.
### 05 november
- elevator systeem aangebracht: G knop en alarmknop werken nog niet. ook heb ik knop 4 nog niet getest.
### 23 aug
- laatste edit IHBH. Bijna alle bugs er uit. 
- in SPA even de messages uitgezet: moet hier naar kijken ivm lichtbouwen: bij het aan en uit zetten van de glijbaan klaagt hij daarover. 
- speeltuin geoptimaliseerd: had veel movable lights. 
- flooring_withhole_above [stage2] heeft alsnog collision, lijkt. ff naar kijken in toekomst.
### 18 en  20 Aug
- playtesten en bugs verwijderen
- crouch half height LERP https://dev.epicgames.com/community/learning/tutorials/LPP9/unreal-engine-first-person-smooth-crouching-and-sliding

### 17 Aug
- unreal build gemaakt. had een te nieuwe versie van 2022 staan, en wilde niet builden. Nu naar oudere. Hoe:
	-  Open **Visual Studio Installer**.
	- Klik bij **Visual Studio Community 2022** op **Modify**.
	- Open **Individual components**.
	- Zoek op: `14.38`
	- Vink aan: **MSVC v143 - VS 2022 C++ x64/x86 build tools (v14.38-17.8)
- lift reset gefikst [als je een rondje doet dat hij weer terug bij het begin is].
- idle timer gefikst
- lift reset netter gemaakt.
- ipnut controller gefikst
- game demo af.
### 16 Aug
- aan build werken. LVL loop gemaakt voor demo #greyspace
### 14 Aug
- hotel lvl uitgebreid, level progressie afgemaakt.
### 13 Aug
- had probleem met #raycast setup en #selection systeem: was niet goed opgezet én de #mouseclick was ook redundant opgezet. Aangepast. Moet dan ook gefikst worden voor #mazegame #witsendlabyrinth.
- game progression wordt nu: lange lombard hal [stage1] --> kinderspeeltuin [stage3] --> zwembad [stage2] --> waterlabyrinth [stage5] --> hotel [stage 6]
- hotel kamers begonnen, lift systeem geimplementeerd

### 11 Augustus
- klaarmaken voor grey space. Kratje maken voor Jarno. nodig:
	- [x] logische controller input
	- een systeem dat makkelijk te plaatsen is in de grey space
	- een computer die daar lang en veilig kan staan en de game kan runnen
	- game bouwen: loop maken
	- game automatisch starten on boot
	- pc quickboot optie als vastloopt
	- win notif en updates uitschakelen
	- verlengkabel en stekkerdoos
	- kijken voor script zodat de game niet zo maar kan worden afgesloten of geminimaliseerd [miss met de controller prima te doen]
	- formulieren printen voor bugs
	- formulieren online voor bugs + QR code uitprinten
	- zitzakken regelen? anders kratten van grey space aanvragen
	- stroompunt regelen in grey space
	- startscherm met instructies in-game
	- idle-timer: 10 minuten, terug naar begin.
	- evt logging voor fouten.
	- reservekabels meegeven en reservecontroller
	- speaker meegeven 
- 
### 1 Augustus
- begonnen met lift systeem en logische level voortgang 
### 29 juli
- hotel level begonnen,, samples gemaakt
- floortexture begonnen
- schema gemaakt voor hotel level [movement]
### 28 Juli
- nieuw level gemaakt. nog beetje aankleden
- gebruikt de mazegame maze techniek
### 21 juli
- crouch sounds added, maar werkt nog niet?
- graffiti lvl 1 added
- lvl 2 extra fx post processing en water fx
- sound earthquake toegevoegd
### 30 april
- carpet sounds  [rubber] added
### 29 april
- stage 3 uitgewerkt [zie ook 05-28 april]
### 05 april 2025
- installed on new pc: plugins missing - Quixel
- knoppen toegevoegd en stage 2 verder uitgewerkt - meshes gemaakt.
### 02 march 2026
- posted on steam and changed artwork
### 17 Febu 2026
- https://ambientcg.com/list?type=material%2Cdecal%2Catlas&sort=popular #textures #texture
### 16 Feb 2026
- scootmobiel lift werkend. kleine aanpassingen aan textures. audio toegevoegd. widget menu's strakgetrokken: moet nog interactiviteit in gameplay, en alles moet gecentraliseerd worden in de savegame ipv in de widgets zelf.
### 15 Feb 2026
- issue met graphics settings: in load settings zat een loop: event construct en start worden beiden getriggered. link tussen de 2 losgemaakt. geen idee of issues gaat geven.

### 31 Dec 2025
- exit 8 gespeeld: idee - tel de geheimen die de speler vindt / de progress die de speler heeft. zorg ervoor dat ze de game opnieuw willen spelen voor meerdere achievements [bijv. rode bal in zwembad gezien: rode bal achievement]
- de game heeft géén staminapunten - wellicht is dat ook een ding dat ik moet uitzetten.
### 29 Dec 2025
- https://www.youtube.com/watch?v=Pb7gyePkAbc checking stamina
	- was een rare setting in input actions [pressed]. hoorde daar niet en zorgde ervoor dat rennen aan en direct weer uitging
- breathing werkt nu [rennen en lopen]
- footsteps toegevoegd aan renanimatie MF
- stamina en e.v.t. staminabar incl. savegame entry en ui optie aan/uit in menu
- paar van de graphics settings omgezet naar savegame in gameinstancemanager en diverse gameplay settings omgezet
- unreal engine blijft menu ipv menuingame laten zien ondanks dat er duideliujk menuingame moet worden geladen.
### 25 Okt
- bought 'the exit 8', a game simialr in genre - still need to play
### 17 Okt 2025
- Steamworks aangepast
### 09 Aug 2025
- added debugger object to be able to run through levels easier.
- improved lots of meshes [mainly stage 2]
- added beginning of headbob settings in camshake_walk > needs centralised multiplier variables [perhaps in future savegame] > needs to be copied to camshake_idle
- added run button [doesnt work fully]
- savegame implementation - menu prevents from testing: can't find exactly where regular game menu [opposed to in game menu] is still triggered.
### 08 Aug 2025
- ported to 5.3
- version control via git LFS / #Azure https://dev.azure.com/alystervodka/
- new wall texture
- settings menu implementation [graphics]
- https://www.youtube.com/watch?v=OCBYMQzG44U game uitgebracht na IHBH 
## 6 march 2024
- researching portals
- researching water collision and water bodies https://www.youtube.com/watch?v=J3BlkZF0484
- nice read on liminal spaces / backrooms https://vapor95.com/blogs/darknet/liminal-space-dreamcore-and-weirdcore

## 13 March
- thinking of applying for a residency at #Rupert https://rupert.lt/open-call-12th-edition-of-the-alternative-education-programme/

### Stappenplan: 

Step 1: Preparation and Research (June - July 2024)

- **Week 1-2**: Define specific research questions and themes related to liminal spaces, dream worlds, and memories. Identify key literature, artworks, and scientific studies.
- **Week 3-4**: Conduct in-depth research. Interview experts in psychology, dreaming, and virtual reality (VR). Collect inspirational examples of liminal spaces in media and art.
- **Week 5-6**: Analyze collected data and start drafting your thesis. Develop a conceptual framework for your VR world based on your findings.

Step 2: Concept Development and Planning (August 2024)

- **Week 1**: Finalize your thesis. Define the core aspects of your VR world such as setting, atmosphere, interaction mechanisms, and narrative elements.
- **Week 2-3**: Start the development of a detailed project plan. Determine the software and tools needed for creating the VR experience. Create a timeline for the development phase.
- **Week 4**: Begin collecting or creating assets (3D models, textures, sounds) and setting up the VR environment in a suitable game engine (e.g., Unreal Engine or Unity).

Step 3: Development of the VR World (September - October 2024)

- **Week 1-4 (September)**: Begin building the VR world. Implement basic functionalities like movement and interaction with the environment. Test early prototypes and iterate based on feedback.
- **Week 5-8 (October)**: Add more complex elements such as advanced interactions, sound effects, and narrative layers. Continue testing and refining the experience. Collaborate with sound designers or musicians for an immersive audio experience.

Step 4: Finalization and Distribution (November 2024)

- **Week 1-2**: Finalize the VR experience. Perform comprehensive tests to identify and fix bugs. Optimize performance for various VR systems.
- **Week 3**: Prepare promotional material such as trailers and screenshots. Plan the launch and distribution of your VR world. Consider platforms like SteamVR, Oculus Store, or a dedicated website.
- **Week 4**: Launch your VR world. Organize a virtual or physical launch event. Start distribution on selected platforms. Monitor feedback and prepare for potential updates or expansions.

Throughout the process, ensure regular documentation and reflection, both for personal growth and for sharing with your audience or fellow participants in Rupert's Alternative Education Programme. This approach aligns with Rupert’s ethos of decentralized knowledge exchange, intersectionality, and process-oriented R&D, offering you a supportive environment for exploring transdisciplinarity, decentralisation, thematic investigation, and acknowledging the labor involved in artistic and cultural activities.

example application:
**  
Proposal for Rupert’s Alternative Education Programme**

**Project Title: Exploring Liminal Spaces through Virtual Reality**

**Introduction** I propose to develop a Virtual Reality (VR) world that delves into the exploration of liminal spaces, dream worlds, and the mechanics of memory. This project aims to offer first-person immersive experiences akin to video games, where users navigate through various representations of liminalities, blending academic research with artistic production.

**Alignment with Rupert's AEP Ethos**

- **Decentralised Knowledge Exchange**: This VR project will serve as a platform for sharing and generating knowledge across disciplines, inviting participants from diverse backgrounds to contribute their interpretations of liminal spaces. It embodies the essence of decentralised knowledge exchange by allowing users to experience and contribute to the evolving narrative of liminality.
- **Intersectionality**: By incorporating narratives and aesthetics from various cultures and identities, the project will explore liminality in a manner that embraces intersectionality, ensuring a multifaceted exploration of dream worlds and memory mechanics.
- **Process-Oriented R&D**: The development of this VR world will be documented and shared with the Rupert community, highlighting the research and iterative design processes, thus contributing to the programme’s emphasis on process-oriented research and development.

**Project Development Phases** The project will unfold in two main phases over the six-month period:

1. **Research and Thesis Writing (June - July)**: Initial months will focus on interdisciplinary research, synthesising findings into a thesis that lays the conceptual foundation for the VR world.
2. **Development and Expansion (August - November)**: The subsequent months will be dedicated to the VR world's development, aiming for a prototype ready for Rupert’s final show and potential inclusion in virtual game stores.

**Engagement and Contribution** I plan to actively engage with the Rupert community by:

- Participating in and contributing to workshops and seminars, sharing insights from the VR development process.
- Proposing a workshop on VR and liminality, offering participants hands-on experience with VR tools and discussing the role of virtual spaces in artistic expression.

**Final Show and Publication Potential** The culmination of this project will be an immersive VR experience showcased at Rupert’s final show, offering a unique, interactive exploration of the programme’s themes. Additionally, the project’s development process, from conceptualisation to execution, will be documented for potential inclusion in Rupert’s publication, contributing to broader academic and artistic discourse.

**Long-term Vision and Engagement with Rupert’s Community** Beyond the programme, I envision expanding the VR world, exploring new liminal spaces and narratives. I am keen to maintain engagement with Rupert’s alumni network, exploring collaborative opportunities and further contributing to Rupert’s legacy of innovative, interdisciplinary exploration.

**Conclusion** This project not only aligns with Rupert’s ethos of decentralised knowledge exchange, intersectionality, and process-oriented R&D but also represents an opportunity to push the boundaries of academic and artistic exploration in the digital realm. I am excited about the prospect of contributing to and growing with Rupert’s vibrant community.

By highlighting the innovative nature of the VR project and its alignment with Rupert's values, this proposal aims to demonstrate the potential impact and relevance of the project within Rupert’s Alternative Education Programme.

### Application:
https://rupert.lt/ruperts-alternative-education-programme-application-form/

Dear applicant,

Thank you for your interest in #Rupert’s Alternative Education Programme (12 June and 22 November 2024). You can read the full description of the programme [here](https://rupert.lt/alternative-education/).

If you have any further questions concerning the programme or the application, please refer to the frequently asked questions section or email us at info@rupert.lt.

Please submit the following information in English by 24 MARCH, 23:59 (EEST).

Thank you!

Full name
Esther de Bruijn [artist name: Alyster]

Date of birth
25-06-1990

Country of residence
Netherlands

E-mail address
alyster.vodka@gmail.com

Phone number
0031611413880

Please include the country code

Website
www.alyster.vodka

Social media
https://www.instagram.com/studio_vodka/ 

###### Short biography
Alyster is an artist, researcher & engineer currently based in the Hague, the Netherlands, specialising in XR technology & interactive [3D] world building. After getting their Bachelor's degree at the Royal Academy of Art in The Hague, Alyster has been creating many different art and design pieces as well as teaching arts and technology and doing research in the field of collaborative XR environments.

Alyster's primary interest resides in constructing worlds and environments - in whichever way, be it writing, game design, 3D rendering, art installations or in performances. They have a soft spot for solving puzzles, which is why they often work with [visual] programming based software. What fuels them most is expanding my knowledge, which is why their skillset is always growing into different directions. Some may call that generalism, but it can also be viewed as a branching form of specialism. 

Alyster has a deep interest for psychology and biology, and researches and explores how the human brain responds to certain experiences. 

- 1600 max characters

###### Reasons for applying
I really want to work with liminal space and research the psychological effects that it has on people, and why sometimes these spaces call to us in melancholic way. I want to break out of the rules of conventional videogames and create something truly devoid of normal game mechanics, but something that could be viewed as one. Virtual 3D spaces are the closest we have to entering a lucid dreamstate. I am dreaming of dedicating all my time to this, to I have the means to fully focus on it. In my daily life I have too many distractions and too many responsibilities. I would like to make these less focused, and put my full focus on researching, experimenting, creating everything needed to make this into a finished artwork. Since I graduated in 2018, I haven't been able to grab that full dedication to a project as I could during my Bachelor's degree - back then I made a virtual reality experiment on Peer Pressure - I enjoyed it to the fullest, and I am looking forward to do this again with all the years of experience and knowledge I gained.

- 1600 max characters

###### Please provide the name (optional) and short description of the project you will be developing during the Alternative Education Programme

Project Name: I Have Been Here Before?
Project Description: 
First and foremost, this project is a research into liminal spaces and dreamspaces. The outcome will be a visual exploration into 3D first-person digital liminal space with a focus on narrative, which impacts the psyche and induces states of nostalgia. I am keen to discover why and how to trigger or leverage this in a digital environment where one can tailor the setting as they would in a laboratory. I aim to play with one's expectations of both liminal spaces and, inevitably, video game environments, given the common association of these spaces with gaming.

I will utilise Unreal Engine and, potentially, sensors or XR equipment to delve into a genre that could be termed 'dreamcore'. This genre uses liminal space to create environments that feel both real and unreal simultaneously. My research will explore internet culture and the fascination with terms such as 'dreamcore', 'weirdcore', and 'liminal space' that has emerged since the late 2010s.

A quick run through of liminal space:
A brief overview of liminal space reveals it as the 'negative space' of locations. It exists in a state of limbo – seemingly empty, yet containing objects, allowing for interaction and exploration. Liminal space is typically devoid of life or any recent indications of it, marking it as a place of transition. Although not intended to be frightening or unsettling, it often evokes a sense of unease and uncertainty, raising questions about our presence and purpose.

The focus of this exploration is 'dreamcore', a relatively new term that encapsulates the mix of unease and nostalgia experienced in liminal spaces. It suggests a familiar, yet distant, sense of having encountered these spaces before.

Targets:
- A [short] thesis or essay where I record my research and summarise my findings
- Multiple virtual environments that can be traversed through the use of sensors or controllers, on some screen [monitor, projector or VR headset]
- A video or short film that explores these environments and captures the dreamstate

- 2200 max characters

###### What other commitments do you have for the period of the programme?
I have obligations between the 30th of July 2024 and the 11th of August - in this time I am abroad - and I work for an art collective. The latter is part-time and flexible, and most of it can be done remotely. I might need to find other sources of income during the programme depending on what expenses I need to make, and what income I can create.

E.g. full-time or part-time work, studies, other residencies, else

CV & Portfolio

Please upload your CV and portfolio of no more than 5 projects or works (the number of images for each work is unlimited) in English as one PDF.

Accepted file types: pdf, Max. file size: 12 MB.

## 17 March
- working on application
- emailed the makers of ' #dreamcore ' - another liminal space game quite similar to mine
- adding collisions, removed portal system, working with real space instead and teleports
- adding footsteps, fixing issue - materials werent assigned in the editor settings https://sound-effects.bbcrewind.co.uk/search?cat=Footsteps&resultSize=190 #foley
- fixed most problems in stage 1, added some weird chairs, stage 1 is as good as finished, works.
- stage 2 needs fixing on the blueprinting part, but most logic is now in there. 
- #physicsmaterial water does not work for some reason. footsteps just don't show up. No idea where the problem lies.--> this was because the material was still set to 'tiles' in the settings.

## 18 March 2024
- fixed level 1. is finished for now. think about how to make the overlap between levels
- replaced stairs with Unreal generated stairs [!]
- looked up some reading material on liminal space and dreamcore
- fixed materials and uv mappings with the modelng tools
- https://www.youtube.com/watch?v=dMGJv23ezrc want to implement #niagra water mechanics.
- DOF settings: ![[Pasted image 20240319024559.png]]

## 19 March
- abolishing the sinking floor mechanism in stage 2, it is too finicky and doesn't have the desired effect. maybe later when i implement a swimming system.
- created stage 3 : an empty level with an arch in it [arch self made as well]
- moved all triggerbox stuff from stage 2 to the level blueprint - however had some issues with the floor_big not showing up, turned around the counter and the istriggered.
- adding waterslides
- tons of crashes on the metal thread plate material ??
- fixed materials of multiple arches
- had to move everything in the level up 100 units because of some really weird thing with the #physicsmaterial : below -120 it simply did not work. no explanations available online.
- fixed things not spawning or spawning
- built all levels, then building whole game
- had to make new google acc because old one is blocked out. super annoying : Ihavebeenherebefore.alyster@gmail.com
- posted on itch

## 20 March 2024
- Geert tested game, gave feedback
- added menu item 'continue' and an 'are you sure you want to quit?'
- added small hint for where you should walk
- new idea: ending of stage 1 should be going into the elevator and then moving 'down'
- turned off all online subsystem plugins so it doesn't ask for firewall. If ever posting on #steam make sure to turn this back on!
- built 1.3.2
- added this temporary system in order to have continue button - change to #savegame system later : ![[Pasted image 20240320154331.png]] set up was done in a persistent level named #menuLVL . Set to always load in #Stage1 #Stage2 #Stage3 
- fixed chair having no collision
- fixed some performance issues with lighting and dynamic shadows, turned them off for the water and floor_big objects
- diminished resolution of all textures in order to get 60fps.
- still a bit choppy, maybe make VCR effect, because it actually looks kinda cool
## 22 March
- APPLICATION #Rupert SENT.
- check more residencies: 11
	- https://artistcommunities.org/directory/residencies
	- https://www.magazine.artconnect.com/artist-opportunities/funded-art-residencies-to-know-about
- if accepted at rupert, check : https://gamedev.camp/ukraine for jobs in LT 
	- https://www.oak9e.com
https://www.transartists.org/en/transartists-calls?page=1
https://starts.eu/opportunities/open-call-for-s-t-arts-air/
general xr residency: https://v2.nl/pages/rit-opencall2024