---
title: "Bentisk sekundærproduksjon (produksjonsdata) grabb"
updated: "2026-12-18"
organization: "Havforskningsinstituttet"
logo: "https://register.geonorge.no/data/organizations/971349077_hi_liten.png"
---

# Produktspesifikasjon: Bentisk sekundærproduksjon (produksjonsdata) grabb

*Bentisk sekundærproduksjon med kolonidannende dyr (Årlig produksjon i kJoule per kvadratmeter) fra grabb i norske havområder som er undersøkt av MAREANO. 

Datasettet er en del av den tematiske datasettserien «Produktivitet – Bentisk sekundærproduksjon», som består av datasett med modellert sekundærproduksjon (årlig produksjon i kilojoule per kvadratmeter) fra innsamlingsredskapene grabb og bomtrål som tematiske datasett, med og uten kolonidannende dyr i spesifikke områder som er undersøkt av MAREANO programmet.*

**Nøkkelord:** Bentisk sekundærproduksjon, kolonidannende dyr, mareano, havbunn, marin areal- og miljøplanlegging, sårbarhetsanalyser, Vurdering av effekter av aktiviteter på havbunnen, energiflyt næringsnett økosystemmodeller, Havområder, Natur

**Emnekategorier:** Kyst og sjø

**Geografisk område**:
Norske havområder

## Om spesifikasjonen


> **Denne versjonen av produktspesifikasjonen:** <br>
> **Opprettet dato:** 15.12.2026<br>
> **Endret dato:** 18.12.2026<br>
> **Språk:** nor<br>
> **Kontaktinformasjon:** Havforskningsinstituttet, [mona.maria.fuhrmann@hi.no](mailto:mona.maria.fuhrmann@hi.no)

## Om produktet


> **Romlig representasjonstype:** Vektor<br>
> **Unik identifikator:** <https://data.geonorge.no/sosi/artsmangfold/bentisk_sekunderproduksjon_grabb><br>
> **Kontaktinformasjon:** Havforskningsinstituttet, [mona.maria.fuhrmann@hi.no](mailto:mona.maria.fuhrmann@hi.no)
>
> **Romlig oppløsning:**
>
> **Ekvivalent målestokk**: 50000
>
> **Begrensninger:**
>
> **Juridiske begrensninger**:
>
> - **Tilgangsbegrensninger**: Åpne data
> - **Bruksbegrensninger**: Lisens
> - **Lisens**: Creative Commons BY 4.0 (CC BY 4.0)
> - **Lisenslenke**: <https://creativecommons.org/licenses/by/4.0/>
>
> **Sikkerhetsbegrensninger**:
>
> - **Klassifisering**: Ugradert

### Formål

Forskning og formidling

### Bruksområde

Datasettet kan brukes som et verktøy for marin areal- og miljøplanlegging, sårbarhetsanalyser og i forbindelse med å vurdere effekter av aktiviteter på havbunnen. Dataene finner applikasjon i økosystem-modeller og næringsnett-analyser der energiflyten er av særlig interesse.

## Omfang

### Hele datasettet

**Nivå**: dataset

**Nivåbeskrivelse**: Gjelder hele datasettet. Hvis omfang ikke er oppgitt under en overskrift, gjelder teksten for hele datasettet og alle leveranser

### BentiskSekundærproduksjonGrabb-20270101

**Nivå**: dataset

**Nivåbeskrivelse**: Datamodell (SOSI UML (XMI))

## Datainnhold og struktur



### Datamodell - BentiskSekundærproduksjonGrabb-20270101



<a href="bentisksekundrproduksjongrabb-20270101/bentisksekundrproduksjongrabb-20270101_feature_catalogue.png" title="Klikk for stor visning"><img src="bentisksekundrproduksjongrabb-20270101/bentisksekundrproduksjongrabb-20270101_feature_catalogue.png" alt="Datamodell BentiskSekundærproduksjonGrabb-20270101" style="max-width: 100%; height: auto;" /></a>



➡️ [Se full datamodell for omfang "BentiskSekundærproduksjonGrabb-20270101" (diagram per pakke og objektkatalog)](bentisksekundrproduksjongrabb-20270101/objektkatalog.html)

## Referansesystem

| EPSG-kode | Navn på referansesystem |
| --- | --- |
| [EPSG:25833](https://epsg.io/25833) | [EUREF89 UTM sone 33, 2d](https://register.geonorge.no/epsg-koder) |
| [EPSG:3035](https://epsg.io/3035) | [EUREF89 / ETRS89-LAEA Europe](https://register.geonorge.no/epsg-koder) |
| [EPSG:4258](https://epsg.io/4258) | [EUREF 89 Geografisk (ETRS 89) 2d](https://register.geonorge.no/epsg-koder) |

## Datakvalitet

**Nivå**: dataset

**Kvalitetsmål**: SOSI produktspesifikasjon: Bentisk sekundærproduksjon (produksjonsdata) grabb

- **Beskrivende resultat**: Dataene er ikke vurdert iht produktspesifikasjonen

**Kvalitetsmål**: Sosi applikasjonsskjema

- **Beskrivende resultat**: GML-filer er ikke vurdert i henhold til applikasjonsskjema

**Kvalitetsmål**: Prosentvis oppfyllelse av FAIR-prinsipper

- **Målebeskrivelse**: Angir fullstendighet i forhold til krav fra FAIR-prinsippene (The FAIR Guiding Principles for scientific data management and stewardship)
- **Resultat**: 85

## Datafangst og produksjon

Sekundærproduksjon er beregnet for prøver fra hver lokalitet (stasjon) ved å bruke en empirisk modell utviklet av Brey (2001, 2012). Denne modellen bruker kunstige nevrale nettverk (ANN) for å estimere produktivitet (P/B y-1) fra følgende parametere: gjennomsnittlig kroppsmasse i energi (joule), gjennomsnittlig årlig bunnvanntemperatur (°C), dybde (m) og artsparametere: Taksonomiske, funksjonelle og miljømessige parametere, samt en markør for kommersiell utnyttelse. Modellen er implementert i R-pakken BenthicPro (version 1.0., Andresen & Brey 2018). Basis for produksjonsberegninger er bentisk biomasse fra prøver tatt med grabb og bomtrål. Gjennomsnittlig kroppsmasse for hver takson per stasjon er beregnet ved å dele biomasse på dens forekomst (tetthet) og konvertert til energi (kJ per gram våtvekt) ved hjelp av tilgjengelige konverteringsfaktorer fra Brey sin publiserte database (Brey et al. 2010), og en nyere database kompilert av Gogina et al. (2022). Der ingen konverteringsfaktor var tilgjengelig på artsnivå, er konverteringsfaktoren for den neste høyere taksonomiske rang brukt, mest på familienivå. Informasjon om taksonomi og funksjonelle egenskaper brukt som inputparametere er samlet fra litteraturen og onlineressurser, blant annet «Arctic trait database» (Degen et al. 2019). For børstemark er publikasjoner av Fauchald (1979) og den oppdaterte versjonen av Jumars et al. (2015) brukt til å samle informasjon om fôringsatferd. For marine isopoder er i tillegg informasjon fra <https://bmig.org.uk/species/> samlet inn. Se under «lenker» i produktarket for mer informasjon. Markøren for kommersiell utnyttelse er alltid satt til null, siden ingen av artene har blitt kommersielt utnyttet. Dybde er fartøyets målinger av dyp ved prøvetagningslokaliteten. Gjennomsnittlig årlig bunntemperatur fra 2006-2020 kommer fra SVIM modellen i Barentshavet (4 km oppløsning), se Lien et al. (2014) for detaljer. Modellen dekker ikke alle kystnære stasjoner, så for disse stasjonene er det tatt verdier fra nærmeste stasjon. 
Bentisk produksjon (P) er så beregnet fra P = P/B (y-1) * B (kJ m-1 y-1) for hver taxon på hver stasjon. Totale produksjonsestimater per stasjon er gitt som summen av produksjonen av alle taxa på hver stasjon. P/B-verdier per stasjon er beregnet fra summert produksjon over summert Biomasse (P/B).

Pelagiske dyr, meiofauna og juvenile dyr ble ekskludert fra produksjonsestimater. For kolonidannende dyr er det ikke mulig å bestemme individuell kroppsmasse, og produksjonsbergening innebærer en del usikkerhet. I tillegg er skorpedannende dyr ofte knust. Fragmenter er som regel ekskludert fra beregningene. For hele kolonier, for eksempel koralldyr, er antall beregnet fra antall tellbare kolonier, eller satt til 1 om antall ikke er tilgjengelig. For grabbprøver er det rapportert lite kolonidyr, men for bomtrålprøver utgjør disse dyrene en større del av biomassen. Med hensyn til denne usikkerheten presenteres bentisk sekundærproduksjon både med og uten kolonidannende dyr for begge redskaper.

## Vedlikehold

**Vedlikeholdsfrekvens**: Etter behov

**Status**: Kontinuerlig oppdatert

## Leveranse

| Tjeneste | Endepunkt | Type | Format | Leveranseenheter |
| --- | --- | --- | --- | --- |
| Geonorge nedlastning | [Lenke](https://nedlasting.geonorge.no/api/capabilities/5f912a35-d9af-4324-b32a-9f4199fe0154) | GEONORGE:DOWNLOAD | FGDB, GML, GPKG, PostGIS | landsfiler |
| Atom Feed | [Lenke](http://nedlasting.geonorge.no/geonorge/ATOM-feeds/BentiskSekundaerproduksjonGrabb_AtomFeedFGDB.xml) | W3C:AtomFeed | FGDB | landsfiler |
| Atom Feed | [Lenke](http://nedlasting.geonorge.no/geonorge/ATOM-feeds/BentiskSekundaerproduksjonGrabb_AtomFeedGML.xml) | W3C:AtomFeed | GML | landsfiler |
| Atom Feed | [Lenke](http://nedlasting.geonorge.no/geonorge/ATOM-feeds/BentiskSekundaerproduksjonGrabb_AtomFeedGPKG.xml) | W3C:AtomFeed | GPKG | landsfiler |
| Atom Feed | [Lenke](http://nedlasting.geonorge.no/geonorge/ATOM-feeds/BentiskSekundaerproduksjonGrabb_AtomFeedPOSTGIS.xml) | W3C:AtomFeed | PostGIS | landsfiler |
| GeoPackage: bentisksekundrproduksjongrabb-20270101 | [Lenke](https://raw.githubusercontent.com/ToreFreddyB/produktspesifikasjon_HI/main/produktspesifikasjon/bentisk-sekundaerproduksjon-produksjonsdata-grabb/bentisksekundrproduksjongrabb-20270101/bentisksekundrproduksjongrabb-20270101.gpkg) | Nedlasting | GPKG |  |

## Metadata

**Metadatastandard**: ISO19115

**Metadatastandardversjon**: 2003

**Metadatadato**: 18.12.2026

**språk**: nor

**Kontakt**:

- **Organisasjon**: Havforskningsinstituttet
- **Kontaktperson**: datahjelp@hi.no
- **Logo**: <https://register.geonorge.no/data/organizations/971349077_hi_liten.png>
- **Epost**: datahjelp@hi.no
- **rolle**: pointOfContact

**Metadataidentifikator**:

- **Utsteder**: Geonorge
- **kode**: 5f912a35-d9af-4324-b32a-9f4199fe0154
- **koderom**: <https://kartkatalog.geonorge.no/metadata/>
- **Metadatalenke**: <https://kartkatalog.geonorge.no/metadata/5f912a35-d9af-4324-b32a-9f4199fe0154>

## Tilleggsinformasjon

Beregning av bentisk sekundærproduksjon: 

Sekundærproduksjon er estimert for hver stasjon ved å bruke den empiriske modellen utviklet av Brey (2001, 2012). Denne modellen bruker kunstige nevrale nettverk (ANN) for å estimere produktivitet (P/B y-1) fra følgende parametere: gjennomsnittlig kroppsmasse i energi (joule), gjennomsnittlig årlig bunnvannstemperatur (°C), dybde (m) og artsparametere (taksonomiske, funksjonelle og miljømessige parametere, samt en markør for kommersiell utnyttelse). Modellen er implementert i R pakken BenthicPro (version 1.0., Andresen & Brey 2018). Basis for produksjonsberegninger er bentisk biomasse fra prøver tatt med grabb og bomtrål (innsamlingsmetodikk). Gjennomsnittlig kroppsmasse for hver takson per stasjon ble kalkulert ved å dele biomasse på dens forekomst (tetthet) og ble konverterte til energi (kJ per gram våtvekt) ved hjelp av tilgjengelige konverteringsfaktorer fra Brey sin publisert database (Brey et al. 2010) og en nyere database kompilert av Gogina et al. (2022). Når ingen konverteringsfaktor var tilgjengelig på artsnivå, ble konverteringsfaktoren for den neste høyere taksonomiske rang brukt (mest på familie nivå). Informasjon om taksonomi og funksjonelle egenskaper brukt som inputparametere ble samlet fra litteraturen og online ressurser, blant annet «Arctic trait database» (Degen et al. 2019). For børstemark ble publikasjonene av Fauchald (1979) og den oppdaterte versjonen av Jumars et al. (2015) brukt til å samle informasjon om fôringsatferd. For marine isopoder ble i tillegg informasjon fra <https://bmig.org.uk/species/> samlet inn. 
Markøren for kommersiell utnyttelse ble alltid satt til null siden ingen arter har blitt kommersielt utnyttet. Dybde ble tatt fra stasjonsmålinger. Gjennomsnittlig årlig bunntemperatur fra 2006-2020 ble tatt fra SVIM modellen i Barentshavet (4 km opplysning), se Lien et al. (2014) for detaljer. Modellen dekker ikke alle kystnære stasjoner, så for disse stasjonene blir det tatt verdier fra nærmeste stasjon. 
Bentisk produksjon (P) ble så beregnet fra P = P/B (y-1) * B (kJ m-1 y-1) for hver taxon på hver stasjon. Totale produksjonsestimater per stasjon er da gitt som summen av produksjonen av alle taxa på hver stasjon. P/B-verdier per stasjon er beregnet fra summert produksjon over summert Biomasse (P/B).

Pelagiske dyr, meiofauna og juvenile dyr ble ekskludert fra produksjonsestimater. For kolonidannende dyr er det ikke mulig å bestemme individuell kroppsmasse, og produksjonsbergening innebærer en del usikkerhet. I tillegg er skorpedannende dyr ofte knust. Fragmenter er som regel ekskludert fra beregningene. For hele kolonier, for eksempel koralldyr, er antall beregnet fra antall tellbare kolonier, eller satt til 1 om antall ikke er tilgjengelig. For grabbprøver er det rapportert lite kolonidyr, men for bomtrålprøver utgjør disse dyrene en større del av biomassen. Med hensyn til denne usikkerheten presenteres bentisk sekundærproduksjon både med og uten kolonidannende dyr.

Lenker til videre informasjon finnes i produktarket.

- **Hjelp:** [https://mareano.no/](https://mareano.no/)
- **Produktark:** [https://register.geonorge.no/produktark/bentisk-sekundærproduksjon](https://register.geonorge.no/produktark/bentisk-sekundærproduksjon)
- **Produktside:** [mareano.no](mareano.no)
