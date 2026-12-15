### Datamodell

**Kilde:** [SOSI UML XMI-fil](https://sosi.geonorge.no/svn/SOSI/SOSI%20Del%203/Havforskningsinstituttet/BentiskSekund%c3%a6rproduksjonGrabb-20270101.xml)

<a href="bentisksekundrproduksjongrabb-20270101_feature_catalogue.png" title="Klikk for stor visning"><img src="bentisksekundrproduksjongrabb-20270101_feature_catalogue.png" alt="Datamodell BentiskSekundærproduksjonGrabb-20270101" style="max-width: 100%; height: auto;" /></a>

#### BentiskSekundærprodGrabb

Stasjon der kartleggingsprosjektet Marine Grunnkart I Kystsonen har samlet inn videomateriale.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>posisjon</td>
      <td>sted som objektet eksisterer på.<br />Location where the object exists</td>
      <td>GM_<wbr />Point</td>
      <td>1</td>
    </tr>
    <tr>
      <td>stasjon<wbr />Id</td>
      <td>Referansestasjonsnummer (innen Mareano).</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>tokt<wbr />Nummer</td>
      <td>toktnummer ved Havforskningsinstituttet.<br />-- Definition --<br />Cruise number at IMR.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>antall<wbr />Prøver<wbr />Benyttet</td>
      <td>antall prøver brukt i beregningen<br />number of samples used in the calculation</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>redskap</td>
      <td>type redskap benyttet for prøvetakingen.<br />-- Definition --<br />Name of equipment used for the sampling.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>lengdegrad</td>
      <td>Lengdegrad (desimalgrad) for midtpunkt av trålhal.</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>breddegrad</td>
      <td>Breddegrad (desimalgrad) for midtpunkt av trålhal.</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>bunndyp</td>
      <td>Bunndyp på midtpunkt av trålhal.</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>produksjon_<wbr />k<wbr />J_<wbr />m2_<wbr />med_<wbr />kolonidyr</td>
      <td>Beregnet bentisk sekundærproduksjon med kolonidannende dyr (Årlig produksjon i kJoule per kvadratmeter)</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>produksjon_<wbr />k<wbr />J_<wbr />m2_<wbr />uten_<wbr />kolonidyr</td>
      <td>Beregnet bentisk sekundærproduksjon uten kolonidannende dyr (Årlig produksjon i kJoule per kvadratmeter)</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator av et objekt<br /><br />Merknad: Det er dataleverendørens ansvar å sørge for at den lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til et objekt, anbefales å være en http-URI<br /><br />Eksempel: <a href="http://data.geonorge.no/SentraltStedsnavnsregister/1.0">http://data.geonorge.no/SentraltStedsnavnsregister/1.0</a><br /><br />Merknad : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og må være registrert i data.geonorge.no eller data.norge.no</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans)</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>beskrivelse av kvaliteten på stedfestingen<br />Merknad: Denne er identisk med ..KVALITET i tidligere versjoner av SOSI.</td>
      <td>Posisjonskvalitet<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- målemetode</td>
      <td>metode for måling i grunnriss (x,y), og høyde (z) når metoden er den samme som ved måling i grunnriss</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td>dato for uttak fra en database<br />Merknad:<br />Skiller seg fra Kopidato ved at en ikke skiller på om det er uttak fra en originaldatabase eller en kopidatabase.</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde<br />Merknad:<br />Kan også beskrive navn på person og årsak til oppdatering</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

### Kodelister

#### <a id="kodeliste-målemetode"></a>«CodeList» Målemetode

**Definisjon:** metode som ligger til grunn for registrering av posisjon


-- Definition - -
method on which registration of position is based

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>true</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/generelle-konsepter/4.5/m%C3%A5lemetode">https://register.geonorge.no/sosi-kodelister/generelle-konsepter/4.5/m%C3%A5lemetode</a></td>
    </tr>
  </tbody>
</table>
