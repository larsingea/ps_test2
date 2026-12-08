### Datamodell

**Kilde:** [SOSI UML XMI-fil](https://sosi.geonorge.no/svn/SOSI/SOSI%20Del%203/Statens%20kartverk/NasjonaltGrunnkartForArealanalyse-20260101.xml)

#### Hoveddiagram NasjonaltGrunnkartForArealanalyse-20260101

<a href="sosi-uml_diagram_Hoveddiagram_NasjonaltGrunnkartForArealanalyse-20260101.svg" title="Klikk for stor visning"><img src="sosi-uml_diagram_Hoveddiagram_NasjonaltGrunnkartForArealanalyse-20260101.svg" alt="Datamodell SOSI UML - Hoveddiagram NasjonaltGrunnkartForArealanalyse-20260101" style="max-width: 100%; height: auto;" /></a>

#### Kodelister

<a href="sosi-uml_diagram_Kodelister.svg" title="Klikk for stor visning"><img src="sosi-uml_diagram_Kodelister.svg" alt="Datamodell SOSI UML - Kodelister" style="max-width: 100%; height: auto;" /></a>

#### Realiseringer fra SOSI- del 1

<a href="sosi-uml_diagram_Realiseringer_fra_SOSI-_del_1.svg" title="Klikk for stor visning"><img src="sosi-uml_diagram_Realiseringer_fra_SOSI-_del_1.svg" alt="Datamodell SOSI UML - Realiseringer fra SOSI- del 1" style="max-width: 100%; height: auto;" /></a>

#### GrunnkartFlate

En flate i Grunnkartet som representerer et sammenhengende areal med egenskaper som arealdekke, arealbruk, økosystemtype og tilhørende informasjon om kildedata, brukt som grunnlag for arealanalyser og -regnskap.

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
      <td>den geografiske avgrensingen av Grunnkartflaten</td>
      <td>GM_<wbr />Surface</td>
      <td>1</td>
    </tr>
    <tr>
      <td>arealdekke<wbr />Niva1</td>
      <td></td>
      <td><a href="#kodeliste-arealdekkeniva1">Arealdekke<wbr />Niva1</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>arealdekke<wbr />Niva2</td>
      <td></td>
      <td><a href="#kodeliste-arealdekkeniva2">Arealdekke<wbr />Niva2</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>arealdekke<wbr />Kode</td>
      <td></td>
      <td><a href="#kodeliste-arealdekkekode">Arealdekke<wbr />Kode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>grunnforhold</td>
      <td></td>
      <td><a href="#kodeliste-grunnforhold">Grunnforhold</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>grunnforhold<wbr />Kode</td>
      <td></td>
      <td><a href="#kodeliste-grunnforholdkode">Grunnforhold<wbr />Kode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>skogbonitet</td>
      <td></td>
      <td><a href="#kodeliste-skogbonitet">Skogbonitet</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>skogbonitet<wbr />Kode</td>
      <td></td>
      <td><a href="#kodeliste-skogbonitetkode">Skogbonitet<wbr />Kode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>arealbruk<wbr />Land<wbr />Hovedklasse</td>
      <td></td>
      <td><a href="#kodeliste-arealbruklandhovedklasse">Arealbruk<wbr />Land<wbr />Hovedklasse</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>arealbruk<wbr />Land<wbr />Underklasse</td>
      <td></td>
      <td><a href="#kodeliste-arealbruklandunderklasse">Arealbruk<wbr />Land<wbr />Underklasse</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>arealbruk<wbr />Land<wbr />Kode</td>
      <td></td>
      <td><a href="#kodeliste-arealbruklandkode">Arealbruk<wbr />Land<wbr />Kode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>arealbruk<wbr />Hav</td>
      <td></td>
      <td><a href="#kodeliste-arealbrukhav">Arealbruk<wbr />Hav</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>arealbruk<wbr />Hav<wbr />Kode</td>
      <td></td>
      <td><a href="#kodeliste-arealbrukhavkode">Arealbruk<wbr />Hav<wbr />Kode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>okosystemtype<wbr />Niva1</td>
      <td></td>
      <td><a href="#kodeliste-okosystemtypeniva1">Okosystemtype<wbr />Niva1</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>okosystemtype<wbr />Niva2</td>
      <td></td>
      <td><a href="#kodeliste-okosystemtypeniva2">Okosystemtype<wbr />Niva2</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>okosystemtype<wbr />Niva3</td>
      <td></td>
      <td><a href="#kodeliste-okosystemtypeniva3">Okosystemtype<wbr />Niva3</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>okosystemtype<wbr />Kode</td>
      <td></td>
      <td><a href="#kodeliste-okosystemtypekode">Okosystemtype<wbr />Kode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>grunnkart<wbr />Kilde</td>
      <td></td>
      <td><a href="#kodeliste-grunnkartkilde">Grunnkart<wbr />Kilde</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>arealbruk<wbr />Kilde</td>
      <td></td>
      <td><a href="#kodeliste-arealbrukkilde">Arealbruk<wbr />Kilde</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>kommunenummer</td>
      <td></td>
      <td><a href="#kodeliste-kommunenummer">Kommunenummer</a><br />(kodeliste)</td>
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
      <td>oppdateringsdato</td>
      <td>tidspunkt for siste endring på objektet<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

### Kodelister

#### <a id="kodeliste-arealdekkeniva1"></a>«CodeList» ArealdekkeNiva1

**Definisjon:** Viser hovedklasser for arealressurser med vekt på produksjonsgrunnlaget for jord- og skogbruk, som jordbruksareal, skog, vann og bebygd areal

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/arealdekkeniva1">https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/arealdekkeniva1</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-arealdekkeniva2"></a>«CodeList» ArealdekkeNiva2

**Definisjon:** Gir en mer detaljert inndeling av arealressursene innenfor hovedklassene, for eksempel fulldyrka jord, myr eller åpen fastmark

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/arealdekkeniva2">https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/arealdekkeniva2</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-arealdekkekode"></a>«CodeList» ArealdekkeKode

**Definisjon:** Standardisert tallkode for arealdekke på begge nivåer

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/arealdekkekode">https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/arealdekkekode</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-grunnforhold"></a>«CodeList» Grunnforhold

**Definisjon:** Grunnforhold gir informasjon om tjukkelse, type og utbredelse av jorddekket i alle områder under skoggrensen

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/grunnforhold">https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/grunnforhold</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-grunnforholdkode"></a>«CodeList» GrunnforholdKode

**Definisjon:** Standardisert tallkode for grunnforhold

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/grunnforholdkode">https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/grunnforholdkode</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-skogbonitet"></a>«CodeList» Skogbonitet

**Definisjon:** Et mål på arealets evne til å produsere trevirke, basert på trærnes høydevekst, alder, vegetasjonstype og forekomst av spesielle plantearter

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/skogbonitet">https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/skogbonitet</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-skogbonitetkode"></a>«CodeList» SkogbonitetKode

**Definisjon:** Standardisert tallkode for skogbonitet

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/skogbonitetkode">https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/skogbonitetkode</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-arealbruklandhovedklasse"></a>«CodeList» ArealbrukLandHovedklasse

**Definisjon:** Gir oversikt over bebygd og opparbeidet areal og beskriver den fysiske bruken av arealet, som bolig, næring eller samferdsel på et overordnet nivå.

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/temadata/ssbarealbruk/ssbarealbrukhovedklasse">https://register.geonorge.no/sosi-kodelister/temadata/ssbarealbruk/ssbarealbrukhovedklasse</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-arealbruklandunderklasse"></a>«CodeList» ArealbrukLandUnderklasse

**Definisjon:** Gir oversikt over bebygd og opparbeidet areal og beskriver den fysiske bruken av arealet, som bolig, næring eller samferdsel på et detaljert nivå.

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/temadata/ssbarealbruk/ssbarealbrukunderklasse">https://register.geonorge.no/sosi-kodelister/temadata/ssbarealbruk/ssbarealbrukunderklasse</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-arealbruklandkode"></a>«CodeList» ArealbrukLandKode

**Definisjon:** Standardisert tallkode for arealbruk på land for begge nivåer.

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/temadata/ssbarealbruk/ssbarealbrukkode">https://register.geonorge.no/sosi-kodelister/temadata/ssbarealbruk/ssbarealbrukkode</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-arealbrukhav"></a>«CodeList» ArealbrukHav

**Definisjon:** Klassifisering av stedbundet arealbruk i havområder.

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/temadata/ssbarealbruk/ssbarealbrukhav">https://register.geonorge.no/sosi-kodelister/temadata/ssbarealbruk/ssbarealbrukhav</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-arealbrukhavkode"></a>«CodeList» ArealbrukHavKode

**Definisjon:** Standardisert tallkode for arealbruk i hav.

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/temadata/ssbarealbruk/ssbarealbrukhavkode">https://register.geonorge.no/sosi-kodelister/temadata/ssbarealbruk/ssbarealbrukhavkode</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-okosystemtypeniva1"></a>«CodeList» OkosystemtypeNiva1

**Definisjon:** Økosystemklasse nivå 1 har 12 klasser, og deler kartet inn i hovedøkosystemer etter europeisk arealtypologi utviklet spesielt til bruk i naturregnskap (Eurostat)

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/okosystemtypeniva1">https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/okosystemtypeniva1</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-okosystemtypeniva2"></a>«CodeList» OkosystemtypeNiva2

**Definisjon:** Økosystemklasse nivå 2 gir en videre inndeling av de 12 klassene i nivå 1. Inndelingen følger europeisk arealtypologi utviklet spesielt til bruk i naturregnskap (Eurostat)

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/okosystemtypeniva2">https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/okosystemtypeniva2</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-okosystemtypeniva3"></a>«CodeList» OkosystemtypeNiva3

**Definisjon:** Økosystemklasse nivå 3 gir en videre inndeling av økosystemklasse 1 og 2. Inndelingen følger europeisk arealtypologi utviklet spesielt til bruk i naturregnskap (Eurostat)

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/okosystemtypeniva3">https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/okosystemtypeniva3</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-okosystemtypekode"></a>«CodeList» OkosystemtypeKode

**Definisjon:** Standardisert tallkode for økosystemtyper på alle tre nivåer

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/okosystemtypekode">https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/okosystemtypekode</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-grunnkartkilde"></a>«CodeList» GrunnkartKilde

**Definisjon:** Spesifiserer kilden for avgrensningen av grunnkart-flaten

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/grunnkartkilde">https://register.geonorge.no/sosi-kodelister/temadata/grunnkart-arealanalyse/grunnkartkilde</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-arealbrukkilde"></a>«CodeList» ArealbrukKilde

**Definisjon:** Spesifiserer kilden for arealbruksinformasjonen.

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/temadata/ssbarealbruk/ssbarealbrukkilde">https://register.geonorge.no/sosi-kodelister/temadata/ssbarealbruk/ssbarealbrukkilde</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-kommunenummer"></a>«CodeList» Kommunenummer

**Definisjon:** nummerering av kommunen i henhold til Statistisk sentralbyrå sin offisielle liste

Merknad: Det presiseres at kommune alltid skal ha 4 siffer, dvs. eventuelt med ledende null. Kommune benyttes for kopling mot en rekke andre registre som også benytter 4 siffer.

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/inndelinger/inndelingsbase/kommunenummer">https://register.geonorge.no/sosi-kodelister/inndelinger/inndelingsbase/kommunenummer</a></td>
    </tr>
  </tbody>
</table>
