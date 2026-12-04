# Butadieenopslag T-1001: opleverpakket (concept, publieke versie 3)

Dit is de uitvoer van AIISO voor een fictief testproject: een boltank van 2000 m³ voor butadieen met vijf pompen,
een pijprek, trappentorens en een bedieningsbordes. Het model is opgebouwd uit een eigen P&ID van twee bladen.
Er zit geen klantdata in.

**Status: concept.** Niets hiervan is vrijgegeven voor fabricage of bouw. Elk stuk draagt zijn label (concept,
indicatief, informatief of as-modelled), en dat label geldt. Het pakket bevat fouten en hiaten, en daarom staat het
hier: we willen weten wat beter moet.

## Wat we vragen

Bekijk de stukken zoals u dat met het werk van een engineeringbureau zou doen, en zeg het ons zonder omwegen:

- Wat klopt niet of zou u nooit zo tekenen, bestellen of bouwen?
- Wat is opvulling zonder waarde?
- Wat ontbreekt om er echt mee te kunnen werken?

## Nieuw in deze versie

De tekeningen hebben een nieuwe huisstijl. Die geldt voor elke isometrie (per branch en per lijn) en elk spoolblad:

- een kader met coördinatenraster volgens ISO 5457;
- een titelblok volgens ISO 7200, met het AIISO-logo en MAKER "AIISO";
- een statusvak. Daarin komt TER CONTROLE zodra een blad geen open tekencontroles meer heeft. In dit pakket heeft
  elk blad nog open controles, dus op alle 319 bladen staat "CONCEPT, niet voor uitgifte", met het aantal open
  controles.
- een vak voor het tekeningnummer, rechtsonder. Dit project heeft nog geen sjabloon voor het tekeningnummer, dus in
  het vak staat n.t.b. (nog te bepalen), net als bij de eigenaar.
- een vak GOEDGEKEURD dat leeg blijft: niets in dit pakket is goedgekeurd.

De SVG-bladen hebben het lettertype AIISO Sans ingebed (SIL Open Font License 1.1). Het lasboek toont zijn iso's in
de nieuwe stijl. De formulierbladen van het lasboek, de aanzichten, het SU-blad, de steundetailbladen en de P&ID houden
hun eerdere kader.

## Inhoud

| Map | Inhoud | Label | Bestanden |
|---|---|---|---|
| 00-Overzicht | transmittal, documentregister, botsingen, status per lijn, vrijgavestatus, modelreview | concept | 7 |
| 01-PID | het model als DEXPI en als schema | as-modelled | 2 |
| 02-Model-3D | IFC4, IFC2X3, DXF, GLB en STEP (AP242, AP214) van het hele model; STEP per branch | concept, GLB informatief | 58 |
| 03-Isos | isometrieën per branch (PDF, SVG, DXF) en per lijn (PDF, SVG), en alle iso's in één PDF | concept | 334 |
| 04-PCF | PCF per branch en per lijn | concept | 29 |
| 05-Fabricage | spoolbladen, snij- en laslijsten per spool, MTO per branch en per lijn, snijlijsten, lasmappen en buiglijsten per lijn, lasboek | concept, lijsten per lijn indicatief | 442 |
| 06-Supports-en-staal | steunlijst, steundetails (PDF, DXF, xlsx, csv), staalrapport, staalsnijlijst, SU-blad | concept, staalrapport indicatief | 10 |
| 08-Tekeningen-en-views | zeven automatische aanzichten en 14 details (PDF, SVG, DXF), zeven beelden (PNG) | informatief | 70 |
| 09-Lijsten | lijnlijst, instrumentenlijst, kleppenlijst, equipmentlijst, isolatie- en schilderlijst, MTO, hoeveelheden, oorzaak-gevolg | concept, hoeveelheden indicatief | 16 |

Samen 968 bestanden. De tekeningen en lijsten zijn in het Nederlands.

## Wat we zelf al weten

- 42 PCF-bestanden zijn ingehouden: de snijlengte bij de kleine aftakkingen met insteeklas is nog open.
- Er is geen stressrapport. Voor geen van de 19 lijnen is bepaald of ze stresskritisch zijn, dus er zijn ook geen
  stress-PCF en geen nozzle- en ankerlasten.
- De lijnlijst rust op 209 aannames (ontwerp- en bedrijfsdruk, temperatuur, testdruk, vloeistofgroep, isolatie) die
  geen procesingenieur bevestigd heeft. Het lasboek neemt er 114 van over.
- De last is bij alle 146 steunen onbekend, en 34 steunen hebben nog geen detail. De detailbibliotheek en de
  shoe-maten zijn niet geverifieerd. Alles in 06 blijft concept tot de supportsengineer en de constructeur akkoord
  geven.
- De interne controle vindt nog 30 harde fouten in de staalsamenstellingen, zoals te slanke trapbomen.
- In versie 1 meldden we dat het bordes van de bol maar één toegang heeft en dat een tweede vluchtweg ontbreekt. Dat
  hebben we voor deze revisie niet opnieuw nagekeken.
- Op 24 iso's staat nog een interne model-id in de zichtbare tekst (in de materiaaltabel). Op twee bladen ligt een
  lasnummer tegen een verloopstuk.
- 13 items van de P&ID-lijst ontbreken in het model: instrumenten (zoals AT-1005), strainers (zoals ST-1131),
  overdrukventielen (zoals TSV-1002) en regelklep PV-1001. Bij drie afsluiters (HV-1121A, HV-1121B, HV-1131) wijkt de
  DN in het model af van de P&ID.
- De aanzichten zijn automatisch gekozen, niet door een engineer. Op vier aanzichten ontbreken maten of lijnnummers,
  en op de plattegrond kloppen de verborgen lijnen niet.
- In STEP en GLB hebben 112 onderdelen geschatte catalogusmaten; ze staan in een eigen kleur. 15 gereserveerde
  volumes zijn weggelaten. In de GLB zijn enkele staalstaven als blok getekend.
- Van de kleppen zijn fabrikant, datasheet en massa nog open. De massa's van de equipment zijn schattingen.
- De tie-in-lijst ontbreekt, omdat het model geen tie-ins heeft.
- Er is nog geen certificaatmatrix, geen hydrotestpakket en geen spoolstatus.
- De mappen 07, 10, 11 en 12 uit de standaardindeling zijn leeg of weggelaten.

## Wat uit deze publieke versie is weggelaten

- De ontwerpreview en het volledigheidsrapport, omdat het om interne toetsregels gaat.
- De bronvermeldingen van catalogusmaten en -gewichten in de snijlijsten, de MTO (csv en xlsx), de PCF-bestanden en
  het hoeveelhedenrapport. Alleen die velden of kolommen zijn leeggemaakt; de rest van elk bestand staat er nog.
- De inhoudspagina en de manifesten met controlesommen, omdat ze naar weggelaten stukken verwijzen. Het
  documentregister in 00-Overzicht noemt die stukken nog wel. De controlesommen van de aangepaste bestanden kloppen
  daar niet meer.
- Map 12-Bron met de projectbundel en de catalogus.
- De CNC-bestanden (DSTV-NC en plaat-DXF). Die blijven ingehouden tot de constructeur akkoord geeft.
- Elke leveranciersvariant of leveranciersbron.
- Logs en bestanden met een machinepad.
- De DWG-bestanden. Dezelfde tekeningen staan als DXF in het pakket.

Revisie van het model: `c505551`.
