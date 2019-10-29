## [Azure Monitor](https://docs.microsoft.com/en-us/azure/azure-monitor/overview)

Platforma za nadgledanje podataka. Svi podaci koje prikuplja AM mogu se svrstati u dva osnovna tipa: metrike i logovi. Metrike su numeričke vrijednosti koje opisuju neki aspekat sistema u određenom trenutku. Lagane su i sposobne podržavati skoro pa trenutne scenarije. Logovi sadrže različite tipove podataka organizirane u zapise sa različitim setovima svojstva za svaki tip. Telemetrije poput događaja i tragova (traces) su pohranje kao logovi uz dodatak podataka o performansama, kako bi sve sve skupa povezala za analizu.

![https://docs.microsoft.com/en-us/azure/azure-monitor/media/overview/overview.png](https://docs.microsoft.com/en-us/azure/azure-monitor/media/overview/overview.png)
## [Application Insights](https://docs.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview)
Application Insights je platforma za analizu podataka pod okriljem AM-a. AI zapravo predstavlja proširivi Application Performance Management servis za web developere na različitim platformama. Nadgleda dostupnost, performanse, i korištenost web aplikacija postavljenih bilo na oblaku, bilo na lokalno.

### [Uspostavljanje AI](https://docs.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview#how-does-application-insights-work)
Instalira se mali instrumentacijski paket u aplikaciju, i uspostavi se AI resurs na Micorsoft Azure portalu. Instrumentacija potom nadgleda aplikaciju i šalje telemetrijske podatke AM-u. Resurs i aplikacija se povezuju preko instrumentacijskoga ključa. Osim web servis aplikacije mogu se instrumentirati i pozadinske komponente ili JS u samoj web stranici (telemetrija od strane klijenta). 

![Application Insights instrumentation in your app sends telemetry to your Application Insights resource.](https://docs.microsoft.com/en-us/azure/azure-monitor/app/media/app-insights-overview/diagram.png)
Utjecaj na performanse aplikacije je vrlo mali, pošto su pozivi za praćenje ne-blokirajući, serijalizirani, te poslani u različitim nitima.

### [Integracija u nopCommerce](https://github.com/Volki312/nopApplicationInsightsPlugin)
AI je integriran u nopCommerce web shop aplikaciju na način da se instalira kao klasični nopCommerce plugin. Potrebno je napraviti [novi AI resurs na Azure portalu](https://docs.microsoft.com/en-us/azure/azure-monitor/app/create-new-resource) te slijediti upute za instalaciju [nopCommerceAI plugina](https://github.com/Volki312/nopApplicationInsightsPlugin). Onog trenutka kada se instalira plugin, vezu sa AI resursom se može testirati na način opisan u sljedećim cjelinama.

### [Što nadgleda AI?](https://docs.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview#what-does-application-insights-monitor)
AI je namjenjen developerima, kako bi im pomogao shvatiti kako je njihova aplikacija korištena i kakvih je performansi.

Nadgleda:
- ***Request rates, response times, and failure rates*** - ukoliko je vrijeme odgovora i količina neuspjeha velika dok je povišen broj zahtjeva, može se lako povući zaključak da web aplikacija ima problem sa resursiranjem.
- ***Dependency rates, response times, and failure rates*** - moguće da neka vanjska zavisnost usporava rad
-   ***Exceptions*** - prijavljuju se ujedno iznimke i servera i klijenta
-   ***Page views and load performance*** - izvješteni od strane klijentskog preglednika
-   ***AJAX calls*** sa web stranica - vrijeme odgovora, količina neuspjeha i poziva
-   ***User and session counts***.
-   ***Performance counters*** - performanse server mašina poput CPU, memorije, i korištenja mreže
-   ***Host diagnostics*** od Dockera ili Azurea
-   ***Diagnostic trace logs*** iz aplikacije - omogućuje povlačenje poveznica između pratiteljskih događaja sa zahtjevima
-   ***Custom events* i *metrics*** - mogućnost pisanja vlastitih događaja i metrika koje bi se pratile (bilo u server ili klijent kodu) kako bi se popratili poslovni događaji poput kupnja artikla i slično.

### [Gdje se nadgleda AI?](https://docs.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview#where-do-i-see-my-telemetry)
Postoje brojni načini za pregledavanje podataka. Navesti ću ih sve, ali kroz ostatak dokumentacije primjeri će biti sa nadgledanjem putem Azure portala.

| Preglednici: | Vizualni prikaz: |
|--|--|
| ***[Smart detection and manual alerts](https://docs.microsoft.com/en-us/azure/azure-monitor/app/proactive-diagnostics)*** - automatske obavijesti se prilagode na normalne uzorke telemetrije vaše aplikacije, te se oglase kada se pojavi nešto neobičajno | ![Alert sample](https://docs.microsoft.com/en-us/azure/azure-monitor/app/media/app-insights-overview/alerts-tn.png)                |
| ***[Application map](https://docs.microsoft.com/en-us/azure/azure-monitor/app/app-map)*** - komponente vaše aplikacije sa ključnim metrikama i obavijestima| ![Application map](https://docs.microsoft.com/en-us/azure/azure-monitor/app/media/app-insights-overview/appmap-tn.png) |
| ***[Profiler](https://docs.microsoft.com/en-us/azure/azure-monitor/app/profiler-overview)*** - istraživanje izvršiteljskih profila određenih zahtjeva | ![Profiler](https://docs.microsoft.com/en-us/azure/azure-monitor/app/media/app-insights-overview/profiler.png) |
| ***[Usage analysis](https://docs.microsoft.com/en-us/azure/azure-monitor/app/usage-overview)*** - analiziranje segmentacije korisnika i njihovo zadržavanje na stranicama | ![Retention tool](https://docs.microsoft.com/en-us/azure/azure-monitor/app/media/app-insights-overview/retention.png) |
| ***[Diagnostic search for instance data](https://docs.microsoft.com/en-us/azure/azure-monitor/app/diagnostic-search)*** - pretraživanje i filtriranje događaja poput zahtjeva, iznimki, poziva zavisnosti, log tragova i pregleda stranica | ![Search telemetry](https://docs.microsoft.com/en-us/azure/azure-monitor/app/media/app-insights-overview/search-tn.png) |
| ***[Metrics Explorer for aggregated data](https://docs.microsoft.com/en-us/azure/azure-monitor/app/metrics-explorer)*** - istraživanje, filtriranje i segmentacija grupiranih podataka poput količine zahtjeva, neuspjeha, i iznimki; vrijeme odgovora... | ![Metrics](https://docs.microsoft.com/en-us/azure/azure-monitor/app/media/app-insights-overview/metrics-tn.png)|
| ***[Dashboards](https://docs.microsoft.com/en-us/azure/azure-monitor/app/overview-dashboard)*** - na jednom mjestu podaci sa više različitih izvora. Odličan za više-sastavne aplikacije i za stalni prikaz stanja | ![Dashboards sample](https://docs.microsoft.com/en-us/azure/azure-monitor/app/media/app-insights-overview/dashboard-tn.png)|
| ***[Live Metrics Stream](https://docs.microsoft.com/en-us/azure/azure-monitor/app/live-stream)*** - skoro neposredni pokazatelji performansi. Super za provjeru da sve redi kako je očekivano | ![Live metrics sample](https://docs.microsoft.com/en-us/azure/azure-monitor/app/media/app-insights-overview/live-metrics-tn.png) |
| ***[Analytics](https://docs.microsoft.com/en-us/azure/azure-monitor/app/analytics)*** - Kusto upitni jezik koji omogućuje ručnu analizu performansi i korištenja aplikacije | ![Analytics sample](https://docs.microsoft.com/en-us/azure/azure-monitor/app/media/app-insights-overview/analytics-tn.png) |
| ***[Visual Studio](https://docs.microsoft.com/en-us/azure/azure-monitor/app/visual-studio)*** - pregled performansi podataka u kodu  | ![Visual studio](https://docs.microsoft.com/en-us/azure/azure-monitor/app/media/app-insights-overview/visual-studio-tn.png) |
| ***[Snapshot debugger](https://docs.microsoft.com/en-us/azure/azure-monitor/app/snapshot-debugger)*** - debugiranje snimki live operacija sa vrijednostima parametara | ![Visual studio](https://docs.microsoft.com/en-us/azure/azure-monitor/app/media/app-insights-overview/snapshot.png) |
| ***[Power BI](https://docs.microsoft.com/en-us/azure/azure-monitor/app/export-power-bi)*** - integracija korisničkih metrika sa ostalim poslovnim cjelinama | ![Power BI](https://docs.microsoft.com/en-us/azure/azure-monitor/app/media/app-insights-overview/power-bi.png) |
| ***[REST API](https://dev.applicationinsights.io/)*** - omogućava pisanje koda za pokretanje upita o metrici i "sirovim" podacima | ![REST API](https://docs.microsoft.com/en-us/azure/azure-monitor/app/media/app-insights-overview/rest-tn.png) |
| ***[Continuous export](https://docs.microsoft.com/en-us/azure/azure-monitor/app/export-telemetry)*** - serijalizirani izvoz podataka u pohranu u trenutku dolaska | ![Export](https://docs.microsoft.com/en-us/azure/azure-monitor/app/media/app-insights-overview/export-tn.png) |

## [Live Metrics Stream](https://docs.microsoft.com/en-us/azure/azure-monitor/app/live-stream)

Početna točka AI resursa. Nakon prispajanja aplikacije na AI, ovdje se svraća kako bi se provjerila valjanost veze. Podaci se generiraju u stvarnome vremenu, za razliku od ostalih dijelova AI koji imaju zakašnjenja 3-10 minuta. Najčešće ćemo napisati malu [powershell skriptu](https://gist.github.com/Volki312/6c9e226bd4f221cc2858d6f15d97aa65#file-ping-ps) koja će pozivati zahtjeve na server. 

![LMS example](https://i.ibb.co/2MZs0J1/LMS.png)
LMS je neinvazivan dijagnostički alat i koristi se za:
- Potvrdu eliminacije problema gledajući performansu aplikacije uživo i brojeći neuspjehe 
- Promatranje učinka testnih preopterećenja i dijagnoza problema uživo
- Fokusiranje na specifične test sesije ili filtriranje poznatih problema, na način da se odabiru i filtriraju metrike koje se žele pratiti
- Dobivanje tragova iznimki čim se dogode
- Eksperimentiranje sa filterima kako bi se pronašli najrelevantniji ključni pokazatelji performanse (KPI)
- Nadgledanje bilokojih windows  pratitelja performansi uživo
- Jednostavno otkrivanje server problema i filtriranje svih KPI-ova problematičnoga servera

Live Metrics Stream ćemo naći na Azure Portalu na način da uđemo u željeni resurs, te sa bočnog izbornika potražimo [**Investigate -> Live Metrics Stream**](https://i.ibb.co/jMSmn2s/LMS.png) 

## [ILogger logs](https://docs.microsoft.com/en-us/azure/azure-monitor/app/ilogger)

ASP.NET Core podržava *logging API* koji radi sa raznim *built-in* i *third-party* logging providerima. Logiranje se radi pozivom **Log( )** ili neke njene varijante na *ILogger* instancama.
**ApplicationInsightsLoggerProivder** može stajati samostalno, odnosno bez ostalih AI telemetrija, no to nije standard. Za naučiti više o logiranju, baciti oko na [Logging in ASP.NET Core](https://docs.microsoft.com/hr-hr/aspnet/core/fundamentals/logging/?view=aspnetcore-3.0).

Logovi emitirani putem ILogger, a ozbiljnosti *Warning* ili veće, su automatski uhvaćeni. Prateći [ILogger dokumentaciju](https://docs.microsoft.com/en-us/azure/azure-monitor/app/ilogger#control-logging-level) može se naučiti odrediti koje razine logova uhvatiti sa AI.

## [Dependencies](https://docs.microsoft.com/en-us/azure/azure-monitor/app/asp-net-dependencies)

Kolektiranje zavisnosti omogućeno je po standardu. AI SDK-ovi za .NET i .NET Core su prepakirani sa **DependencyTrackingTelemetryModule**, odnosno telemetrijski modul koji automatski prikuplja zavisnosti. DependencyTrackingTelemetryModule je uključen u [ovaj](https://www.nuget.org/packages/Microsoft.ApplicationInsights.DependencyCollector/) NuGet paket. Uključen je kada se instalira bilo koji od paketa **[Microsoft.ApplicationInsights.Web](https://www.nuget.org/packages/Microsoft.ApplicationInsights.Web/)** ili **[Microsoft.ApplicationInsights.AspNetCore](https://www.nuget.org/packages/Microsoft.ApplicationInsights.AspNetCore/)**

Modul prati sljedeće zavisnosti automatski:

| Zavisnosti | Detalji |
|--|--|
| Http/Https | Lokalni ili udaljeni http/https pozivi |
| WCF pozivi | Praćeni automatski samo ako su Http-bazirana povezivanja korištena |
| SQL | Pozivi učinjeni sa *SqlClient*. Pogledaj [ovdje](https://docs.microsoft.com/en-us/azure/azure-monitor/app/asp-net-dependencies#advanced-sql-tracking-to-get-full-sql-query) za hvatanje SQL queryja |
| [Azure Storage (Blob, Table, Queue)](https://www.nuget.org/packages/WindowsAzure.Storage/) | Pozivi napravljeni sa Azure Storage Client |
| [EventHub Client SDK](https://www.nuget.org/packages/Microsoft.Azure.EventHubs) | Verzije 1.1.0 i iznad |
| [ServiceBus Client SDK](https://www.nuget.org/packages/Microsoft.Azure.ServiceBus) | Verzije 3.0.0 i iznad |
| Azure Cosmos DB | Praćeni automatski samo ako se koriste HTTP/HTTPS. TCP način neće biti uhvaćen sa AI|

Za web stranice, AI JS SDK automatski prikuplja i AJAX pozive kao zavisnosti.

Može se implementirati i [ručno praćenje zavinosti](https://docs.microsoft.com/en-us/azure/azure-monitor/app/asp-net-dependencies#manually-tracking-dependencies) ili [napredno SQL praćenje](https://docs.microsoft.com/en-us/azure/azure-monitor/app/asp-net-dependencies#advanced-sql-tracking-to-get-full-sql-query).

Svi zahtjevi na server naše web aplikacije su povezani na pozive zavisnosti, iznimke, i druge događaje koji su praćeni dok aplikacija procesuira zahtjev. Ukoliko je neki zahtjev spor, moguće da je problem u sporom odgovoru od zavisnosti. Za detekciju problema potrebna je dodatna [dijagnoza sporog zahtjeva](https://docs.microsoft.com/en-us/azure/azure-monitor/app/asp-net-dependencies#diagnosis).

[Praćenje zavisnosti na Azure portalu u **Logs (Analytics)**](https://docs.microsoft.com/en-us/azure/azure-monitor/app/asp-net-dependencies#logs-analytics) je moguće sa Kusto upitnim jezikom. Primjerice izlistavanje neuspjelih poziva na zavisnosti:

![enter image description here](https://i.ibb.co/yp8NvXT/KQL.png)
Logs (Analytics) ćemo naći na Azure Portalu na način da uđemo u željeni resurs, te sa bočnog izbornika potražimo [**Monitoring -> Logs (Analytics)**](https://i.ibb.co/P1tgDNC/Logs.png) 

## [Performance counters](https://docs.microsoft.com/hr-hr/azure/azure-monitor/app/web-monitor-performance)

Podrška za *Performance counters* je ograničena, više na [linku](https://docs.microsoft.com/en-us/azure/azure-monitor/app/asp-net-core#performance-counters). Ukratko, ukoliko se aplikacija vrti na linuxu, za malo više funkcionalnosti bit će potrebno nadograditi SDK verziju na 2.8.0 ili više.

Neću previše izmišljati toplu vodu, nego pročitajte sve na linku o [brojačima performansi](https://docs.microsoft.com/hr-hr/azure/azure-monitor/app/web-monitor-performance#view).

## [EventCounter](https://docs.microsoft.com/en-us/azure/azure-monitor/app/eventcounters)

EventCounterCollectionModule je omogućen po standardu, i prikupljati će standardni set brojača iz .NET Core 3.0 aplikacija. [EventCounter](https://docs.microsoft.com/en-us/azure/azure-monitor/app/eventcounters) tutorial nabraja sve brojače iz liste standardnih brojača. Također ima i [instrukcije za mijenjanje liste](https://docs.microsoft.com/en-us/azure/azure-monitor/app/eventcounters#customizing-counters-to-be-collected).

## [Client-side telemetry](https://i.ibb.co/L0bTv2p/imports.jpg)

Kako bi mogli prikupljati klijentske komponente, potrebno je omogućiti *Client-side telemetry*. Postoje dva načina za uključiti klijentsku telemetriju u web aplikaciju: [npm bazirana uspostava](https://docs.microsoft.com/en-us/azure/azure-monitor/app/javascript#npm-based-setup) te [uspostava putem snippeta](https://docs.microsoft.com/en-us/azure/azure-monitor/app/javascript#snippet-based-setup). 

Npm nam nije zanimljiv jer je u cilju ukomponirati AI u nopCommerce temu, te izbjeći ručnu instalaciju kako bi olakšali krajnjem korisniku posao. Ono što zapravo želimo je ubaciti snippet u našu web aplikaciju, i to direktoriju naše nopCommerce teme. Razlog je taj što tema ima kontrolu nad `<head></head>` u svakoj stranici web aplikacije (**Head.cshtml**), te se tema uvijek može lako uključiti i isključiti, ovisno o tome je li želimo ukomponirati klijentsku telemetriju ili ne.

Snippet nećemo hard kodirati, već ćemo slijediti druge [upute za uključivanje klijentske telemetrije u web aplikaciju](https://docs.microsoft.com/en-us/azure/azure-monitor/app/asp-net-core#enable-client-side-telemetry-for-web-applications). Dodati ćemo linije u [Head.cshtml](https://i.ibb.co/x5xyFJW/head.jpg) i [_ViewImports.cshtml](https://i.ibb.co/L0bTv2p/imports.jpg). Dependency injection će odraditi svoj dio i automatski detektirati i uključiti instrumentacijski ključ kojega već koristi AI resurs.

Standardna AI tema koja omogućuje *client-side telemetry* nalazi se i na [GitHub repozitoriju](https://github.com/Volki312/nopApplicationInsightsTheme) sa uputama za instalaciju.

//TODO: podaci koje prikupljamo sa klijentskom telemetrijom, fiddler/chrome dev tools

## Javascript error monitoring
//TODO

## [Sampling](https://docs.microsoft.com/en-us/azure/azure-monitor/app/sampling)
//TODO

## [Usage (user behaviour analytics)](https://docs.microsoft.com/en-us/azure/azure-monitor/app/usage-overview)

- [Users, sessions, events](https://docs.microsoft.com/en-us/azure/azure-monitor/app/usage-segmentation)
- [Funnels](https://docs.microsoft.com/en-us/azure/azure-monitor/app/usage-funnels)
- [Cohorts](https://docs.microsoft.com/en-us/azure/azure-monitor/app/usage-cohorts)
- [Impact](https://docs.microsoft.com/en-us/azure/azure-monitor/app/usage-impact)
- [Retention](https://docs.microsoft.com/en-us/azure/azure-monitor/app/usage-retention)
- [User Flows](https://docs.microsoft.com/en-us/azure/azure-monitor/app/usage-flows)
