- [x] post processing toch iets lichter maken. min ev100 op -7 zetten overal
- [ ] laatste level af
- [ ] bugfixes
- [ ] extra: bonus levels / easter eggs
- [ ] jump geluid passen bij ondergrond
- [ ] achievements in de game zetten [denk aan hoe, miss een soort dagboek in het menu? DREAM DIARY]

#### zondag 21-12:
- video maken van bouncy balls voor instagram
- video maken van rollen voor instagram
- video maken van hal doorlopen voor instagram
- wat screenshots schieten en uploaden op Steam
- Demo uploaden op Steam. Kies levels: 1,1b, 2 of 3. ---> CCC early access / playthrough alles behalve het laatste level? --> 5x Steam key maken hiervoor
- Extra Dummy Steam account maken
- Steam uitloggen op SKIKK / alles achter slot en grendel
#### Known bugs
##### algemeen
- [x] settings menu make sure it works fully
- [ ] licht vlekken
- [ ] HUD verdwijnt nog regelmatig
- [ ] level names faden niet meer : krijg error melding over timer event
##### stage 1 : hallway
- [ ] stoel 2 spawnt zichtbaar
	- [ ] 'cheating' loop weer terugzetten met 5 sec delay ipv 10
- [ ] earthquake stopt niet als de speler het gebied uit loopt
##### stage 2 : spa
- [ ] duikplankgeluid wordt afgekapt en er gebeurt niets nadat de quake klaar is
- [ ] lift gaat soms niet open in het begin
- [x] bij 2x naar beneden en dan naar beneden naar boven 3x is er een plafondplaat die collision houdt. speler is ook boven dan. in deze zelfde situatie zien we ook de glijbanen de gehele tijd na de reveal. water lagt.
- [ ] de trap teleport is glitchy en soms komt de speler vast te zitten
- [x] geluid glijbanen toevoegen
- [ ] onderwater geluid toevoegen [dampening / low pass filter?]
##### stage 3 : binnenspeeltuin
- [ ] licht vlekken
- [ ] jump geluid moet ook zacht zijn
- [x] te donker - ev in postprocessing of lichten aanpassen
- [ ] ballenbak anders maken / beter maken. miss gewoon een paar ballen er in ofzo. [kan je ze gooien?]
##### stage 4: doolhof
- [ ] onder water fx niet te zien, zowel in groot water als in het kleine poeltje boven
- [ ] kleine details toevoegen in doodlopende stukken [wat vind je in een zwembad?]
- [ ] denken aan interacties : 
	- [ ] paddestoel water aan/uit
	- [ ] pop ragdoll? [te veel werk wss]
##### stage 5: hotelkamers
- [ ] grote kamer toevoegen
- [ ] slide geluid slide toevoegen
- [ ] na de glijbaan blijft de half height van de crouch hangen?
- [ ] de crouch implement om niet te glichten werkt niet goed. nu uitgehaald, nakijken.
- [ ] HUD check in menu stoppen dat als hij verdwijnt dat hij iig terugkomt. nog niet achter waarom hij soms verdwijnt. verdwijnt ook zonder widget implement
- [ ] texture streaming nakijken: mipmaps mogelijk niet goed ingesteld
- [ ] wallpaper normal texture is scheef geplaatst
- [x] trappenhuis collider van de trap is te laag bij beide trappenhuizen
- [ ] mannequins toevoegen.
- [ ] de tweede lift vervangen voor een fake - binden aan 2 trappenhuizen met neplift.
- [ ] de donkere kamer met rommel moet meer divers + de luxe kamer met bad moet meer divers
- [ ] grote kamer: grote items in zetten
- [ ] trappenhuis: iets onder de trap zetten in sommige
##### stage 1b : hallway
- [ ] bonus ruimte aan toevoegen?
### extra
- [ ] easter egg kamers - miss eentje in stage 1b
- [ ] als alle levels uitgespeeld unlock daytime spelen voor de levels
- [ ] earthquakes and other strange anomalies that are tension heightening
- [ ] dark spaces
- [x] moving water https://www.youtube.com/watch?v=FqkS6Ke0ouE
	- [ ] https://www.youtube.com/watch?v=yL6OpVVevgg  #ingeborg
	- [ ] https://www.youtube.com/watch?v=RjU9Q_B2GR0
- [ ] kantoor
- [x] hotel
- [ ] meer briefjes / graffiti cues
- [ ] floaty https://www.versluis.com/2023/05/making-things-float-on-water-in-unreal-engine-5-1-and-5-2/

- [ ] soft body https://heyyocg.link/en/niagara-easy-soft-body-simulation/

### DEBUG KEYS TO REMOVE
lvl 1b : hallway, level blueprint heeft key 1 als debug
player blueprint - zie rood vak


### JANUARI LIJST
- [ ] debugging en kamer laatste level afmaken
- [ ] MARKETING!

### Achievements toevoegen aan Steam

- [ ] level 1
- [ ] level 1b
- [ ] level 2
- [ ] level 3
- [ ] level 4
- [ ] level 5 - uitgespeeld
- [ ] langer dan een uur gespeeld
- [ ] langer dan 2 uur gespeeld
- [ ] langer dan 5 uur gespeeld
#### level specifiek - lvl 2
- [ ] glijbaan
- [ ] springplank
- [ ] onder het level geglitched
#### level 3
- [ ] bouncy balls
- [ ] alle ballenbakken gezien
- [ ] rondje om het gebouw [kan dat?]
#### level 4
- [ ] pop op stoel
- [ ] kleedkamers
### level 5
- [ ] buste gevonden
- [ ] kikker
- [ ] banaan
- [ ] neplift
- [ ] poolroom
- [ ] tuin