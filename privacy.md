---
layout: default
title: Privacy / Personvern
---

# Privacy policy / Personvernerklæring

[English](#english) · [Norsk nynorsk](#nynorsk)

<div lang="en" markdown="1">

## English {#english}


Effective date: 17.10.2026.<br>
Developer and controller for Ferjo: Hans Christian Haaland<br>
Privacy and support contact: ferjo@hlan.it  

### What Ferjo does

Ferjo displays ferry timetables and service messages. It has no user accounts, advertising or analytics SDKs. Journey planning sends selected coordinates to the Ferjo service. When notifications are enabled, favourite route identifiers are sent to the service. Some information leaves your device when the app or its widgets contact external services.

### Information on your device

Ferjo stores favourites, preferences and the identifier of the automatically selected favourite locally. The app and widgets share relevant settings and timetable caches through an Apple App Group. Cached schedules include terminal identifiers, service dates, departure information and fetch times. Route search is matched against the local catalogue. Saved journeys can contain selected endpoint coordinates; Ferjo does not keep a location history.

Preferences and favourites remain until changed or removed. Timetable records are usable for up to seven days after retrieval, with a limit of 120 records and a service-date window from yesterday through 14 days ahead. Pruning occurs when cache data is written; expired files may remain longer when the app is unused. Temporary location, driving estimates and service-message caches are held in memory. System backups may retain application data according to your Apple settings.

### Optional location

With your permission, Ferjo uses location to show nearby connections, automatically select your nearest favourite and estimate driving time to a terminal. Nearby selection happens on your device. The selected favourite identifier, rather than your coordinates, is shared with widgets. A timetable request can still reveal which terminal interests you.

For driving estimates, Apple Maps receives your starting location and the terminal destination through MapKit. Ferjo requests location while in use; it does not implement background location tracking. You can deny or revoke access in iOS Settings and continue browsing timetables and choosing favourites manually. Location-based features will be unavailable or use their existing fallback behaviour.

### Entur

The app and widgets send HTTPS requests directly to Entur for timetables. Journey planning can fall back to Entur and send selected endpoint coordinates. These requests contain stop identifiers, dates and query parameters, and identify the application as `ferjo-ios`. Entur also receives network metadata, including your IP address.

Entur’s API terms state that it logs IP addresses, request paths and the application-identification header for operations and security. Entur AS controls these logs and normally keeps them for 14 months, with longer retention for security or incident investigations. See [Entur’s API terms](https://developer.entur.no/terms-of-service) and [privacy information](https://om.entur.no/personvern/), including how to contact its data protection officer.

### Ferjo service, journey sharing and search

The Ferjo service provides disruptions, journey planning and sharing, and optional disruption notifications. Planning requests contain selected endpoint coordinates and the requested time. The service uses providers including Entur and Statens vegvesen for data and routing. Address and place-name searches send the search text directly to Kartverket. These services also receive network metadata such as IP addresses.

App Attest information protects requests. If you enable alerts, Ferjo sends an Apple push token and favourite route identifiers to the service. The backend currently does not log IP addresses; it logs some push messages and identifiers. Information stored by the Ferjo backend is retained for no more than 90 days. Other providers have their own practices and retention periods.

When you share a journey, Ferjo sends a dated itinerary, route geometry and exact endpoint coordinates to the service. Saved-place aliases are replaced with coordinates. Anyone with the link can open and save the journey, including people to whom it is forwarded; a recipient’s saved copy remains on their device after the link expires.

### Apple services and external links

Core Location supplies location according to your device permissions. Apple Maps processes driving-time requests. If you choose directions, Ferjo opens Apple Maps with the destination. Apple controls its own processing and retention; see [Apple Maps and privacy](https://www.apple.com/legal/privacy/data/en/apple-maps/).

External links open only when you choose them. The destination website or application may receive network metadata and apply its own privacy practices. This policy does not promise that external providers keep no information.

### Deleting data and your choices

You can remove favourites in Ferjo and change preferences in Settings. To remove the installed app’s local data, use Delete App in iOS Settings, rather than Offload App, which retains data. Shared-container and backup copies are managed by iOS; removing a widget alone does not erase favourites. Manage backups separately in your Apple settings. Deleting Ferjo does not delete logs already retained by Entur or Apple.

### Contact and privacy rights

Ferjo is developed and maintained by Hans Christian Haaland.

For privacy-related questions, requests concerning personal data,
or general support, contact [ferjo@hlan.it](mailto:ferjo@hlan.it).

This policy will be updated when Ferjo’s practices change. The published version will show its effective date.

### This website

This static website is hosted on GitHub Pages. Its source adds no analytics, tracking scripts or cookies. GitHub documents that Pages logs and stores visitors’ IP addresses for security, including when visitors are not signed in. Hosting is therefore not a promise that no information is collected. GitHub controls its own retention and processing; see [GitHub Pages data collection](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection) and the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). This site has no support form; contacting support will use the channel supplied before publication.

</div>

<div lang="nn" markdown="1">

## Norsk nynorsk {#nynorsk}


Gjeld frå: 17.10.2026.<br>
Utviklar og behandlingsansvarleg for Ferjo: Hans Christian Haaland.<br>
Kontakt for personvern og brukarstøtte: ferjo@hlan.it  

### Kva Ferjo gjer

Ferjo viser ferjeruter og driftsmeldingar. Appen har ingen brukarkontoar, reklame eller analyse-SDK-ar. Reiseplanlegging sender valde koordinatar til Ferjo-tenesta. Når varsel er slått på, vert identifikatorane for favorittsambanda sende til tenesta. Nokre opplysningar forlèt eininga når appen eller widgetane kontaktar eksterne tenester.

### Opplysningar på eininga di

Ferjo lagrar favorittar, innstillingar og identifikatoren til den automatisk valde favoritten lokalt. Appen og widgetane deler relevante innstillingar og mellomlagra rutetider gjennom ei Apple-appgruppe. Mellomlagra rutetider inneheld kaiidentifikatorar, datoar, avgangsinformasjon og tidspunkt for henting. Søk etter samband vert samanlikna med den lokale rutekatalogen. Lagra reiser kan innehalde koordinatane for valde start- og målpunkt; Ferjo lagrar ikkje ein posisjonshistorikk.

Innstillingar og favorittar vert verande til dei vert endra eller fjerna. Mellomlagra rutetider kan brukast i opptil sju dagar etter henting, med ei grense på 120 oppføringar og datoar frå i går til 14 dagar fram i tid. Opprydding skjer når nye data vert lagra; utgåtte filer kan liggje lenger når appen ikkje vert brukt. Mellombels posisjon, køyretidsestimat og driftsmeldingar vert haldne i minnet. Systemet sine tryggingskopiar kan innehalde appdata i samsvar med Apple-innstillingane dine.

### Valfri posisjonstilgang

Med løyve frå deg brukar Ferjo posisjonen til å vise samband i nærleiken, velje den næraste favoritten automatisk og rekne ut køyretida til ein ferjekai. Utvalet av nære samband skjer på eininga. Widgetane får identifikatoren til den valde favoritten, ikkje koordinatane dine. Ein førespurnad om rutetider kan likevel vise kva kai du er interessert i.

For køyretidsestimat får Apple Kart startposisjonen din og ferjekaien som reisemål gjennom MapKit. Ferjo ber om posisjon medan appen er i bruk; appen sporar ikkje posisjonen i bakgrunnen. Du kan avslå eller trekkje tilbake tilgangen i iOS-innstillingane og framleis sjå rutetider og velje favorittar manuelt. Posisjonsbaserte funksjonar vert då utilgjengelege eller brukar dei eksisterande reservevala.

### Entur

Appen og widgetane sender HTTPS-førespurnader direkte til Entur for rutetider. Reiseplanlegging kan bruke Entur som reserveløysing og sende koordinatane for valde start- og målpunkt. Førespurnadene inneheld stoppidentifikatorar, datoar og søkjeparameter, og identifiserer appen som `ferjo-ios`. Entur får òg nettverksmetadata, mellom anna IP-adressa di.

API-vilkåra til Entur seier at IP-adresser, førespurnadsstiar og appidentifikatoren vert logga for drift og tryggleik. Entur AS er ansvarleg for desse loggane og lagrar dei normalt i 14 månader, med lengre lagring ved tryggleiks- eller hendingsundersøkingar. Sjå [API-vilkåra til Entur](https://developer.entur.no/terms-of-service) og [personverninformasjonen](https://om.entur.no/personvern/), som òg forklarer korleis du kontaktar personvernombodet.

### Ferjo-tenesta, reisedeling og søk

Ferjo-tenesta leverer driftsmeldingar, reiseplanlegging og deling, og valfrie varsel om driftsavvik. Førespurnader om reiseplanlegging inneheld koordinatane for valde start- og målpunkt og ønskt tidspunkt. Tenesta brukar data og ruteplanlegging frå mellom andre Entur og Statens vegvesen. Adresse- og stadnamnsøk sender søkjeteksten direkte til Kartverket. Tenestene får òg nettverksmetadata som IP-adresser.

App Attest-informasjon vert brukt til å verne førespurnadene. Dersom du slår på varsel, sender Ferjo ein Apple-varslingstoken og identifikatorane for favorittsambanda dine til tenesta. Ferjo-tenesta loggar for tida ikkje IP-adresser; ho loggar nokre varselmeldingar og identifikatorar. Opplysningar lagra i Ferjo-tenesta vert ikkje lagra lenger enn 90 dagar. Andre leverandørar har eigne reglar og lagringstider.

Når du deler ei reise, sender Ferjo ein datert reiseplan, rutegeometri og dei nøyaktige koordinatane for start og mål til tenesta. Namn på lagra stader vert erstatta med koordinatar. Alle med lenkja kan opne og lagre reisa, også dei som får lenkja vidaresend; ein kopi mottakaren har lagra, vert verande på eininga etter at lenkja er gått ut.

### Apple-tenester og eksterne lenkjer

Core Location gjev posisjon i samsvar med løyva på eininga. Apple Kart handsamar førespurnader om køyretid. Når du vel vegvising, opnar Ferjo Apple Kart med reisemålet. Apple styrer si eiga handsaming og lagring; sjå [Apple Kart og personvern](https://www.apple.com/legal/privacy/data/en/apple-maps/).

Eksterne lenkjer vert berre opna når du vel dei. Nettstaden eller appen du opnar, kan få nettverksmetadata og ha eigne personvernreglar. Denne erklæringa lovar ikkje at eksterne leverandørar ikkje lagrar opplysningar.

### Sletting og vala dine

Du kan fjerne favorittar i Ferjo og endre vala dine i Innstillingar. Bruk Slett app i iOS-innstillingane for å fjerne lokale data frå den installerte appen, ikkje Fjern app utan å slette data. iOS styrer kopiar i delte lagringsområde og tryggingskopiar; å fjerne berre ein widget slettar ikkje favorittane. Administrer tryggingskopiar separat i Apple-innstillingane. Sletting av Ferjo slettar ikkje loggar som Entur eller Apple allereie har lagra.

### Kontakt og personvernrettar
Ferjo er utvikla og vert vedlikehalden av Hans Christian Haaland.

For spørsmål om personvern, førespurnader om personopplysningar
eller generell brukarstøtte, kontakt
[ferjo@hlan.it](mailto:ferjo@hlan.it).

Etter gjeldande lov kan du ha rett til innsyn, retting, sletting, avgrensing, å protestere mot handsaming eller å få utlevert opplysningar. Du kan òg klage til personvernstyresmakta, til dømes Datatilsynet i Noreg. Førespurnader om Entur sine eigne loggar bør rettast til Entur.

Erklæringa vert oppdatert når praksisen til Ferjo endrar seg. Den publiserte utgåva vil vise datoen ho gjeld frå.

### Denne nettstaden

Denne statiske nettstaden ligg på GitHub Pages. Kjeldekoden legg ikkje til analyseverktøy, sporingsskript eller informasjonskapslar. GitHub opplyser at Pages loggar og lagrar IP-adressene til vitjande for tryggleiksføremål, òg når dei ikkje er innlogga. Dette er difor ikkje ein lovnad om at ingen opplysningar vert samla inn. GitHub styrer si eiga lagring og handsaming; sjå [datainnsamling på GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection) og [personvernerklæringa til GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). 

Nettstaden har ikkje noko kontaktskjema; brukarstøtte vil bruke kontaktkanalen som må opplysast før publisering.

</div>
