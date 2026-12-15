### Datamodell

**Kilde:** [SOSI UML XMI-fil](https://sosi.geonorge.no/svn/SOSI/SOSI%20Del%203/Landbruksdirektoratet/Vernskog_20260101.xml)

<a href="vernskog-datamodell_feature_catalogue.png" title="Klikk for stor visning"><img src="vernskog-datamodell_feature_catalogue.png" alt="Datamodell Vernskog - datamodell" style="max-width: 100%; height: auto;" /></a>

#### Vernskog

Skog som tjener til vern for annen skog eller gir vern mot naturskader.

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
      <td>område</td>
      <td>den geografiske avgrensingen av stemmekretsen.</td>
      <td>GM_<wbr />Surface</td>
      <td>1</td>
    </tr>
    <tr>
      <td>vernskogtype</td>
      <td>Beskrivelse av hvor en finner de ulike typene vernskog. Vernskog mot fjellet, kysten eller mot naturskader.</td>
      <td><a href="#kodeliste-vernskogtype">Vernskogtype</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>vernskogsone</td>
      <td>En inndeling innad i vernskog som i forskriften gir føringer for skogbehandlingen.</td>
      <td><a href="#kodeliste-vernskogsone">Vernskogsone</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fylkesnummer</td>
      <td>nummerering av fylker</td>
      <td><a href="#kodeliste-fylkesnummer">Fylkesnummer</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>tidspunkt for siste endring på objektet<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde<br /><br />Merknad:<br />Kan også beskrive navn på person og årsak til oppdatering</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>merknad</td>
      <td>Kommentar til opphav som ikke dekkes av egenskapen opphav. F.eks. om det er brukt andre kartgrunnlag.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forvaltningsmyndighet</td>
      <td>Navn på ansvarlig forvaltningsmyndighet for vernskoggrensene.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>forskrift</td>
      <td>Link til lovdata med forskriften for fylket.</td>
      <td>Character<wbr />String</td>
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
  </tbody>
</table>

Relasjoner

**Assosiasjoner**
Vernskoggrense – rolle: acgrensesAvVernskoggrense – kardinalitet: 0..*

#### Vernskoggrense

Avgrensning av Vernskogen.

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
      <td>grense</td>
      <td>Geometri for avgrensingslinjer</td>
      <td>GM_<wbr />Curve</td>
      <td>1</td>
    </tr>
    <tr>
      <td>vernskogtype</td>
      <td>Beskrivelse av hvor en finner de ulike typene vernskog. Vernskog mot fjellet, kysten eller mot naturskader.</td>
      <td><a href="#kodeliste-vernskogtype">Vernskogtype</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>høyde</td>
      <td>Vernskogrensen når den følger høydekurve</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>følger<wbr />Terrengdetalj</td>
      <td>Opplysning om at grense følger naturlige skillelinjer i terrenget</td>
      <td><a href="#kodeliste-terrengdetaljkode">Terrengdetalj<wbr />Kode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>fylkesnummer</td>
      <td>nummerering av fylker</td>
      <td><a href="#kodeliste-fylkesnummer">Fylkesnummer</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>tidspunkt for siste endring på objektet<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>år</td>
      <td>Angir år for når vernskoggrensen er opprettet (ny) eller sist revidert (videreføring).</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde<br /><br />Merknad:<br />Kan også beskrive navn på person og årsak til oppdatering</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>merknad</td>
      <td>Kommentar til opphav som ikke dekkes av egenskapen opphav. F.eks. om det er brukt andre kartgrunnlag.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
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
      <td>kvalitet</td>
      <td>beskrivelse av kvaliteten på stedfestingen<br /><br />Merknad: Denne er identisk med ..KVALITET i tidligere versjoner av SOSI.</td>
      <td>Posisjonskvalitet<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- målemetode</td>
      <td>Tillatte verdier fra kodelisten målemetode. Kode 63 benyttes der høydekoter er brukt.</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>Høydekurver etter N5 har en nøyaktighet på 2 meter.  N50=4</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>forvaltningsmyndighet</td>
      <td>Navn på ansvarlig forvaltningsmyndighet for vernskoggrensene.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

### Kodelister

#### <a id="kodeliste-vernskogtype"></a>«CodeList» Vernskogtype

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/landskap/vernskog/vernskogtype">https://register.geonorge.no/sosi-kodelister/landskap/vernskog/vernskogtype</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-vernskogsone"></a>«CodeList» Vernskogsone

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/landskap/vernskog/vernskogsone">https://register.geonorge.no/sosi-kodelister/landskap/vernskog/vernskogsone</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-fylkesnummer"></a>«CodeList» Fylkesnummer

**Definisjon:** nummerering av fylker &lt;font color="#333333"&gt; &lt;/font&gt;
&lt;font color="#333333"&gt;
&lt;/font&gt;&lt;font color="#333333"&gt;Merknad: Inneholder fremtidige, gyldige og utgåtte nummer. Fylket skal alltid ha 2 sifre, dvs. eventuelt med ledende null.&lt;/font&gt;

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/inndelinger/inndelingsbase/fylkesnummer">https://register.geonorge.no/sosi-kodelister/inndelinger/inndelingsbase/fylkesnummer</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-terrengdetaljkode"></a>«CodeList» TerrengdetaljKode

**Definisjon:** Kodeliste for terrengdetaljer som en grense kan følge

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/landskap/vernskog/terrengdetaljkode">https://register.geonorge.no/sosi-kodelister/landskap/vernskog/terrengdetaljkode</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-målemetode"></a>«CodeList» Målemetode

**Definisjon:** metode som ligger til grunn for registrering av posisjon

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/landskap/vernskog/m%c3%a5lemetodevernskog">https://register.geonorge.no/sosi-kodelister/landskap/vernskog/m%c3%a5lemetodevernskog</a></td>
    </tr>
  </tbody>
</table>
