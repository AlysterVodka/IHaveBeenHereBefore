Interactions are managed at:
mostly player, unless specific for level

### Systeem in hotel level
geregeld in HotelBlockManagement. 
- De eerste rij wordt eerst gespawned met daar aan vast allemaal kamers. 1 of 2 types kamer hebben een gang, die gaat naar de 2e rij. 
	- sommige kamers spawnen een item uit een array. momenteel is dat overal dezelfde ---> naar kijken
- rij 2 heeft alleen maar deuren en geen kamers. deze sluiten aan op de bestaande kamers. 
	- echter moet rij 2 specifiek deuren hebben die 1 kant op gaan. zo voorkomen we gaten. dit is er nog niet op 2-12-2026.
- 3e rij doet hetzelfde als 1e rij en verwijderd ook blokken in rij 2 en vervangt deze met deuren waar er  meer kamers zijn. 

#### Post processing settings:
bloom:
- method standard
- intensity 0.3
exposure
- metering mode auto exposure basic
- exposure compensation: 0.1
- min ev: -7
- max ev: 5
chromatic abberation
- intensity: 1
dirt mask
- 1.0
lens flares
- intensity: 0.1
- tint: white
- bokeysize ; 3.0
DOF
- sensor width 24.5
- squeeze 1.0
- focal distance 50
- depth blur 0
color grading
- temperature : white balance
- temp: 6716
- tint: 0.048
color grading: global
- saturation: Y = 0.9
- contrast Y 1
- offset Y 0.002
colorgrading: shadows
contrast: R 0.81, B0.81, G0.81, Y1.0
film grain
- intensity 0.8
- shadow 1
- midtone 0.5
- highlight 0.2
- texel size 1.2
ambient occlusion
intensity 0.5
radius 200

