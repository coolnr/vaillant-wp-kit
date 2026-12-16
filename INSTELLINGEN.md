# Instellingen van de testinstallatie

*Stand: 16 december 2026.* Volledig overzicht van alle Vaillant-instellingen van de [testinstallatie](README.md#mijn-testinstallatie): aroTHERM plus VWL 75/6, VWZ AI, sensoCOMFORT VRC 720f, uniSTOR plus 300 l, 50 l buffervat, vloerverwarming in één zone.

Gebruik dit als referentie, niet als voorschrift. Wat goed werkt hangt af van je huis, je afgiftesysteem en je hydrauliek. Onderaan staat [wat we geleerd hebben](#wat-we-geleerd-hebben) en een [logboek van alle wijzigingen](#wijzigingen-in-de-instellingen).

## Waar stel je wat in?

| Niveau | Waar | Zichtbaar in Home Assistant? |
|---|---|---|
| **A. Via eBUS** | sensoCOMFORT (regelaar, ebusd `BASV3`) en binnenunit (ebusd `HMU`) | Ja: `number.…` / `select.…` (lezen en schrijven), tijdprogramma's als `sensor.…` (alleen lezen) |
| **B. Via myVAILLANT** | App of cloud-integratie (myPyllant) | Ja, via de cloud. Deels dezelfde instellingen als A |
| **C. Installateursniveau** | Installateursmenu van de sensoCOMFORT / VWZ AI | Meestal **niet**: alleen handmatig op de regelaar |
| **D. Hydrauliek** | Pompen, verdeler en kranen in de installatie zelf | Nee |

Het is steeds dezelfde instelling in de regelaar: wijzig je hem via HA, de app of de sensoCOMFORT, dan geldt de laatste wijziging.

---

## A. Via eBUS (sensoCOMFORT)

In de tabel staat de ebusd-naam. In HA heet de entity `number.<prefix>_<naam>` of `select.<prefix>_<naam>`, in kleine letters (bij de testinstallatie is de prefix `heating_ebusd_basv3`).

### Verwarming (circuit 1, vloer)

| Instelling | Waarde | ebusd-naam | Toelichting |
|---|---|---|---|
| Stooklijn | **0,40** | `Hc1HeatCurve` | Zie [stooklijn](#stooklijn-hoe-we-op-040-uitkwamen). Lager gaf korte runs en een te koude badkamer |
| Zelflerende stooklijn | uit | `AdaptHeatCurve` | |
| Kamerinvloed | **active** | `Hc1RoomTempModulation` | Was expanded, zie [README](README.md#kamerinvloed-active-of-expanded). Corrigeert in de praktijk weinig: de WP stuurt vooral op de stooklijn |
| Min. aanvoer verwarmen | 17 °C | `Hc1HeatingFlowTempMin` | |
| Max. aanvoer verwarmen | 45 °C | `Hc1HeatingFlowTempMax` | |
| Zomergrens (verwarmen uit boven) | **17 °C** | `Hc1SummerTempLimit` | Gemiddelde buitentemperatuur (was 15) |
| Extra aanvoertemperatuur | 0 K | `Hc1ExcessTemp` | De vloerbuffer-blueprint verhoogt dit tijdelijk |
| Verlaagd bedrijf | normal | `Hc1SetbackMode` | Geen nachtverlaging |
| Circuit aan | on | `Hc1Status` | |
| Buffer-laadoffset | 8 K | `BufferChargeOffset` | |
| Correctie buitenvoeler | 0 K | `OffsetOutsideTemp` | |

### Zone 1

| Instelling | Waarde | ebusd-naam | Toelichting |
|---|---|---|---|
| Modus | **manueel** | `Z1OpMode` | Constante temperatuur, het tijdprogramma wordt niet gebruikt |
| Gewenste temperatuur | **20,5 °C** | `Z1ManualTemp` | Was 21. Met 20,5 en stooklijn 0,40 is het huis even warm en zuiniger bij zacht weer |
| Verlaagde temperatuur | 19 °C | `Z1SetbackTemp` | Niet in gebruik (modus manueel) |
| Vakantietemperatuur | 20 °C | `Z1HolidayTemp` | |
| Quick veto | 30 °C | `Z1QuickVetoTemp` | |
| Speciale functie | auto | `Z1SFMode` | |
| Kamervoeler | in de regelaar | `Z1RoomZoneMapping` = VRC700 | |

### Warm water

| Instelling | Waarde | ebusd-naam | Toelichting |
|---|---|---|---|
| Basis-setpoint | **48 °C (nov–feb) / 38 °C (mrt–okt)** | `HwcTempDesired` | Seizoensafhankelijk via een helper, zie [warm water in de winter](#warm-water-in-de-winter). De kit verhoogt tijdelijk: zonne-boost 54–58 °C, legionella 60 °C |
| Laadhysterese | 6 K | `CylinderChargeHyst` | Laadt pas 6 K onder het setpoint (bij 48: onder 42 °C) |
| Laadoffset | 10 K | `CylinderChargeOffset` | Aanvoer = boiler-setpoint + offset |
| Max. aanvoer warm water | 80 °C | `HwcFlowTempMax` | |
| Max. laadtijd | **Uit** | `MaxCylinderChargeTime` | Op eBUS is **Uit = 15**. Bereik: Uit, 20…120 min. Zie [max. laadtijd](#max-laadtijd-boiler-uit) |
| Blokkeertijd na laden | 30 min | `HwcLockTime` | Alleen lezen. Met max. laadtijd Uit niet meer van belang |
| Modus | auto | `HwcOpMode` | Met tijdvenster |
| Tijdvenster laden | **13:00–17:00**, elke dag | `HwcTimer_*` | Alleen lezen. Valt samen met het boostvenster van de kit |
| Speciale functie | auto | `HwcSFMode` | "1x laden" = eenmalige lading, ook buiten het venster |
| Warm water aan | yes | `HwcEnabled` | |
| Parallel laden | uit | `HwcParallelLoading` | |
| Legionella van Vaillant | **uit** | `HwcLegionellaDay` | Legionella regelt de kit op zon |
| Circulatiepomp | 06:00–22:00 | `CcTimer_*` | Alleen lezen |

### Binnenunit (HMU)

| Instelling | Waarde | ebusd-naam | Toelichting |
|---|---|---|---|
| **Boiler-laadmodus** | **Eco** | `HwcMode` (eigen definitie) | Eco / Normaal / Balans. Staat **niet** in de officiële ebusd-config; lezen en schrijven kan met het optionele package [`vaillant_wp_boiler_laadmodus.yaml`](packages/vaillant_wp_boiler_laadmodus.yaml). Zie [boiler-laadmodus](#boiler-laadmodus-eco) |
| Waterdruk | 1,5–1,6 bar | `FlowPressure` | Alleen lezen, stappen van ±0,1 bar. Bewaakt door het package [`vaillant_wp_bewaking.yaml`](packages/vaillant_wp_bewaking.yaml) |

### Koelen

| Instelling | Waarde | ebusd-naam |
|---|---|---|
| Koelen toegestaan op circuit 1 | on | `Hc1CoolingEnabled` |
| Koelmodus zone 1 | **uit** (koelen gaat met de hand) | `Z1CoolingOpMode` |
| Koel-setpoints (manueel / verlaagd / tijdprogramma) | 22,5 °C | `Z1CoolingManualTemp`, `Z1CoolingSetbackTemp`, `Z1CoolingTimer_*` |
| Min. aanvoer koelen | 18 °C | `Hc1CoolingFlowTempMin` |
| Dauwpuntbewaking / offset | aan / 0 K | `Hc1DewPointMonitoring`, `Hc1DewPointOffset` |

### Systeem

| Instelling | Waarde | ebusd-naam | Toelichting |
|---|---|---|---|
| Systeem uit | no | `GlobalSystemOff` | |
| Blokkering energiebedrijf geldt voor | heatpumpandbackup | `ESCO` | |
| Multifunctioneel relais | zone | `MultiRelaySetting` | |
| Stille modus: tijdvakken | **geen** | `SilentTimer_*` | Alleen lezen. Zie C: stille modus |
| Circuit 2 en 3 | uit | `Hc2*`, `Hc3*` | Niet aanwezig |

---

## B. Via myVAILLANT (cloud)

Deze instellingen zie je in de app en via de myVAILLANT-integratie. De meeste zijn dezelfde als in A.

| Instelling | Waarde | Gelijk aan (A) |
|---|---|---|
| Stooklijn | 0,40 | `Hc1HeatCurve` |
| Verwarming uit boven buitentemperatuur | 17 °C | `Hc1SummerTempLimit` |
| Min. aanvoertemperatuur | 17 °C | `Hc1HeatingFlowTempMin` |
| Warm water-modus | Tijdgestuurd | `HwcOpMode` = auto |
| Boost warm water (eenmalige lading) | uit, naar behoefte | `HwcSFMode` "1x laden" |
| Afwezigheid, handmatig koelen, ventilatieboost | uit | |

Gebruik de cloud alleen waar eBUS geen alternatief biedt. eBUS is lokaal en sneller. Let op: de boost van myVAILLANT stopt na ±1 uur, ook met max. laadtijd Uit.

---

## C. Installateursniveau

Deze staan in het installateursmenu van de sensoCOMFORT of de VWZ AI (installateurscode 17). Ze zijn meestal niet in Home Assistant te zien. Noteer zelf wat je instelt.

| Instelling | Waarde | Toelichting |
|---|---|---|
| Energie-integraal: startwaarde (D.230) | **−100 °min** | Het minimum op deze VWZ AI (de handleiding noemt −120, dat kan hier niet). Hoe lager, hoe langer de WP wacht voordat hij start. De actuele waarde is wel uit te lezen: `sensor.ebusd_hmu_energyintegral` |
| Compressor-hysterese verwarmen (D.267) | **10 K** | Was 5 K. Voorkomt een korte extra run na het boilerladen |
| Configuratie gebouwcircuitpomp (D.122) | **Auto** | Minimaal 50 % op deze VWZ AI (niet 30 % zoals in de handleiding). Getest: 50 % gaf méér flow dan Auto. Zie [WP-pomp](#wp-pomp-auto-laten-staan) |
| Max. restopvoerhoogte (D.231) | n.v.t. | Staat niet in het menu van deze VWZ AI |
| Max. boilerlaadtijd | **Uit** | Installateursniveau → Installatieconfiguratie → Warm water. Ook via eBUS (zie A) |
| Stille modus (fluistermodus) | 40 % | Beperkt alleen het maximale toerental. Er zijn geen tijdvakken ingesteld (zie A, systeem), dus mogelijk feitelijk niet actief |

---

## D. Hydrauliek (handmatig)

Bij de testinstallatie is op 30 november de oude verdeler (met eigen pomp, mengunit en een keerklep die water liet rondpompen) vervangen door een **kunststof verdeler zonder pomp**, gevoed door de bufferpomp.

| Onderdeel | Stand | Toelichting |
|---|---|---|
| WP-pomp (intern) | Auto | ±1200 l/h tijdens verwarmen, ±880 l/h tussen runs |
| Bufferpomp (= vloerpomp na de buffer) | **constante druk, laagste-op-één-na stand** (bij deze pomp "HD3") | Constante druk past bij vloerverwarming met zonemotoren: proportionele druk liet de vloerflow wegzakken als de thermostaten sloten |
| Verdeler, flowmeters | per groep ingeregeld | Warme kamers ±0,4–0,5 l/min, badkamer vol open. De **flowmeters bepalen de verdeling**, de kamerthermostaten zijn alleen een rem voor warme kamers |
| Kamerthermostaten | woonkamer 20,5, badkamer en werkkamer hoger, één slaapkamer dicht | Laat een paar groepen altijd open, zodat de WP zijn warmte kwijt kan |
| Waterdruk | 1,5–1,6 bar (koud) | Bijvullen via het vulpunt bij de binnenunit |

---

## Wat we geleerd hebben

Korte samenvattingen van wat in drie maanden meten is uitgezocht. Handig als je installatie erop lijkt.

### Stooklijn: hoe we op 0,40 uitkwamen
- 0,2–0,25 was te krap: het huis zakte langzaam af, de badkamer het eerst.
- 0,3 was rond 0 °C te krap (na een vorstnacht was het hele huis gezakt).
- 0,35 met setpoint 20,5 was goed voor de woonkamer, maar de badkamer (klein vloeroppervlak, buizen 15 cm uit elkaar) bleef achter.
- **0,40** (sinds 9 december): alle kamers op doel, verbruik per graaddag niet merkbaar hoger (schatting ±5 % meer stroom).
- Regel: **de stooklijn volgt de lastigste kamer**; warme kamers rem je met hun flowmeter en thermostaat, niet met de stooklijn.

### Compressorstarts bij zacht weer
- Op minimumvermogen levert deze 7 kW-WP ±2,7–3,2 kW warmte. Bij 8–10 °C buiten vraagt het huis maar ±1–1,5 kW. Aan/uit is dan onvermijdelijk: **10–15 starts per dag bij zacht weer zijn normaal** voor een WP die ruim gedimensioneerd is.
- Bij vorst draait hij juist uren achter elkaar (1–2 starts per dag).
- Een lagere stooklijn geeft **kortere** runs: hij verlaagt alleen de afslaggrens, het vermogen kan niet lager.
- Wat niet hielp: de energie-integraal kan niet dieper dan −100; een lagere WP-pomp gaf méér flow; de max. restopvoerhoogte staat niet in het menu.
- Een nachtpauze (WP 's nachts uit) bespaart ±3 starts per nacht, maar 's ochtends is het ±0,3 °C kouder. Niet gedaan.

### Energie-integraal
- Regelt op de **WP-aanvoer** (niet op de buffervoeler): integraal ≈ som per minuut van (aanvoer − gevraagde aanvoer). Getoetst met R² 0,84.
- Loopt de aanvoer ongeveer gelijk met de gevraagde aanvoer, dan blijft de integraal hangen en loopt de WP door. Zo bedoeld.
- Springt terug naar de startwaarde na een setpointwijziging of een herstart van de regelaar.

### Warm water in de winter
- 38 °C was in de winter krap: na twee avonddouches was de boiler leeg tot de volgende middag.
- Daarom **48 °C van november t/m februari**, 38 °C van maart t/m oktober (dan helpt de zonne-boost). Zie het optionele package [`vaillant_wp_basis_seizoen.yaml`](packages/vaillant_wp_basis_seizoen.yaml).
- De boilervoeler zit **onderin**. Na flink tappen leest hij 12–15 °C terwijl bovenin nog warm water is. Een lage waarde betekent dus niet dat het warme water op is.
- Vorstbeveiliging: onder ±10 °C onderin laadt de Vaillant zelf even tot ±15 °C, ook buiten het venster. Niet instelbaar.

### Max. laadtijd boiler: Uit
- Met een max. laadtijd (90 of 120 min) stopte een lading halverwege, volgde 30 min blokkeertijd en dan een tweede start.
- Met **Uit** loopt de lading door tot het setpoint, zonder extra start. De vloer staat zo lang stil; de woonkamer zakt ±0,1 °C per 2 uur.
- Op eBUS is Uit = 15 (een stand 15 min bestaat niet). 0 schrijven wordt ook Uit.

### Boiler-laadmodus: Eco
- **Normaal** laadt op vol toerental (±3,2 kW), **Balans** eerst vol en vanaf ±45 °C retour langzaam, **Eco** de hele lading langzaam (±1,2–2 kW).
- Eco past beter bij winterzon: geen piek van 3,2 kW die je toch van het net haalt. Een lading duurt ±30 % langer.
- Het register staat niet in de officiële ebusd-config. Het schrijfformaat is afgekeken van het telegram dat de binnenunit zelf stuurt (zie het package).

### WP-pomp: Auto laten staan
- Vaillant adviseert bij een buffer een vast toerental, zo dat de WP-flow iets groter is dan de vloerflow.
- Op deze VWZ AI is het minimum 50 %, en dat gaf **meer** flow (1.265 l/h, ook tussen runs) en meer kortsluiting via de buffer. Terug op Auto.
- Kortsluiting via de buffer (retour WP − retour vloer) ligt nu op ±2–4 K. Helemaal 0 lukt alleen als beide flows gelijk zijn.

---

## Wijzigingen in de instellingen

| Datum | Wijziging | Waarom |
|---|---|---|
| 12 okt 2026 | Kamerinvloed expanded → active | Zon in de regelaarkamer zette de verwarming voor het hele huis uit |
| 20 okt 2026 | Compressor-hysterese 5 → 10 K | Geen korte run meer na het boilerladen |
| 20 okt 2026 | Stooklijn 0,25 → 0,2 | Test: kan het met lagere aanvoer? |
| 21 okt 2026 | Stooklijn 0,2 → 0,25 | Huis zakte 0,2–0,5 °C per dag af, badkamer het meest |
| 24 okt 2026 | Zone 1 21 → 20,5 °C | Woonkamer te warm |
| 26 okt 2026 | Stooklijn 0,25 → 0,3 | Badkamer te koud |
| 16 nov 2026 | Stooklijn 0,3 → 0,35, zone 1 terug op 20,5 °C | 0,3 was te krap na een vorstnacht |
| 16 nov 2026 | Basis-setpoint boiler seizoensafhankelijk (winter 42) | 38 °C te krap in de winter |
| 21 nov 2026 | Boiler-laadmodus Balans → Eco | Minder netstroom bij winterzon |
| 25 nov 2026 | Max. laadtijd boiler → Uit | Geen tweede start meer halverwege een lading |
| 30 nov 2026 | Nieuwe verdeler zonder pomp; bufferpomp op constante druk | Oude verdeler pompte water rond via de buffer (kortsluiting 4–5 K) |
| 2–10 dec 2026 | Flowmeters per groep ingeregeld | Woonkamer te warm, badkamer te koud |
| 5 dec 2026 | Basis-setpoint boiler winter 42 → 48 °C | Na twee avonddouches was de boiler leeg |
| 9 dec 2026 | Stooklijn 0,35 → 0,40 | Badkamer zakte drie dagen op rij |
| 14 dec 2026 | Test WP-pomp 50 % → terug op Auto | 50 % gaf meer flow en meer kortsluiting |
