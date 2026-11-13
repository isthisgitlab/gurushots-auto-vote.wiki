# Boost un Turbo uzstādījumi

[Home](Home) · [English](EN-Settings-Boost-and-Turbo)

Šie uzstādījumi nosaka Boost un Turbo izmantošanas laiku, mērķa foto un jauna foto iesniegšanas mēģinājumus. Turbo iegūšana ir atsevišķa no izmantošanas, un atslēgas tērēšana ir atsevišķa no Boost izmantošanas.

Šī lapa attiecas uz [pamācībā norādīto versiju](Home#versiju-tvērums).

## Uz ko attiecas uzstādījumi un ko nozīmē vērtības

Atver **Uzstādījumi → Pamata → Boost** vai **Uzstādījumi → Pamata → Turbo**. Lai mainītu tikai vienu izaicinājumu, atver tā uzstādījumus. Maini tālāk aprakstītos slēdžus un laukus, tad nospied **Saglabāt**. Lai sāktu automātiskos ciklus, galvenajā ekrānā nospied **Sākt automātisko balsošanu**.

Visiem tālāk aprakstītajiem Boost un Turbo uzstādījumiem ir kopējas noklusējuma vērtības, ko var mainīt katram izaicinājumam. Izņēmums ir **Spēlēt Snap bez vizuālā modeļa** — tas attiecas uz visu lietotni.

Izaicinājumā ar aktīvu scenāriju lietotne vispirms izmanto tā pašreizējās fāzes vērtību. Ja fāze vērtību nenosaka, tālākā secība ir: pašam izaicinājumam norādītā vērtība, atbilstošo noteikumu un profila vērtības, kopējais noklusējums un lietotnē iebūvētais noklusējums.

Slēdžus ieslēdz vai izslēdz. Ilgumu ievadi stundās un minūtēs veselos skaitļos. Minūšu laukā izmanto 0–59. Stundu laukiem maksimālā vērtība nav parādīta. Pusstundai izvēlies 0 stundas un 30 minūtes.

Laukos **Boost laiks**, **Boost laiks (atbloķēts ar atslēgu)** un **Turbo izmantošanas laiks** izvēlies 0 stundas un 0 minūtes, lai izslēgtu attiecīgo parasto izmantošanu. Laukā **Gaidīt pirms Boost jaunam foto** šī pati izvēle noņem gaidīšanu. Savukārt redzamības mērķim norādīta nulle nozīmē, ka lietotne izmanto sliekšņa vērtību.

## Boost laiks un redzamības sagatavošana

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/boost.png)

| Uzstādījums | Noklusējums; robežas | Skaidrojums un piemērs |
|---|---|---|
| **Automātiski izmantot Boost** | Ieslēgts; slēdzis. | Atļauj pieejama Boost parasto automātisko izmantošanu. Tas neieslēdz atslēgu tērēšanu. Piemēram, atstāj ieslēgtu, lai izmantotu bezmaksas Boost pirms tā derīguma beigām. |
| **Boost laiks** | 1 stunda; stundas un minūtes veselos skaitļos no nulles. | Laiku rēķina pirms paša Boost derīguma beigām. Ja Boost derīgs līdz 16:00, izvēlies 0 stundas un 30 minūtes, lai to varētu izmantot no 15:30. Ja abos laukos ir nulle, šis laika uzstādījums neizraisa automātisku Boost izmantošanu. |
| **Boost laiks (atbloķēts ar atslēgu)** | 0 stundas un 15 minūtes; stundas un minūtes veselos skaitļos no nulles. | Jau atbloķētam Boost laiku rēķina pirms izaicinājuma beigām. Ja izaicinājums beidzas 20:00, izvēlies 0 stundas un 30 minūtes, lai Boost varētu izmantot no 19:30. Ja abos laukos ir nulle, šis laika uzstādījums neizraisa automātisku Boost izmantošanu. Šis uzstādījums pats neatbloķē Boost. |
| **Uzpildīt redzamību pirms Boost** | Izslēgts; slēdzis. | Ieslēdz balsošanu līdz 100 % pirms parastās Boost izmantošanas. Tā palielina redzamību ar balsīm, nevis izmanto uzpildi. Jābūt ieslēgtam **Automātiski izmantot Boost**, Boost jābūt pieejamam, un attiecīgā veida laika vērtībai jābūt lielākai par nulli. Piemēram, ieslēdz, lai pirms Boost palielinātu redzamību. |
| **Cik laicīgi pirms Boost** | 15 minūtes; veselas minūtes 1–59. | Nosaka, cik ilgi pirms Boost laika drīkst balsot redzamības palielināšanai. Nulle nav atļauta. Piemēram, ja norādītas 15 minūtes un Boost laiks ir 15:00, šis balsošanas periods sākas 14:45 un beidzas tieši pirms 15:00. |

Abi Boost laika lauki seko dažādiem termiņiem. Viena mainīšana neaizstāj otru.

Balsošanai pirms Boost ir priekšroka pār balsošanas pauzi un tikai plānoto balsošanu. Tā neatceļ Tikai Boost režīmu, Tikai manuāli vai agrāku aizliegumu balsot ārpus pēdējām minūtēm. Tā neatliek Boost līdz pilnai redzamībai.

### Piemērs: vakarā izmantojams atbloķēts Boost

Atver **Uzstādījumi → Pamata → Boost**. Izaicinājumam, kas beidzas 20:00, laukā **Boost laiks (atbloķēts ar atslēgu)** izvēlies 0 stundas un 15 minūtes. Ieslēdz **Uzpildīt redzamību pirms Boost**. Laukā **Cik laicīgi pirms Boost** atstāj 15 un nospied **Saglabāt**.

Ja Boost ir pieejams, balsošana var palielināt redzamību no 19:30 līdz brīdim tieši pirms 19:45. Boost izmantošanas laiks pienāk 19:45. Atbloķē Boost atsevišķi — manuāli vai ar ieslēgtu atslēgas izmantošanas noteikumu. Kamēr Boost ir bloķēts, šis balsošanas periods pirms tā izmantošanas nedarbojas.

## Boost mērķis un jauna foto iespējas

| Uzstādījums | Noklusējums; robežas | Skaidrojums un piemērs |
|---|---|---|
| **Boost foto** | 1; vesels skaitlis 0–4. | Norāda, kuru iesniegto foto izvēlēties pēc kārtas. `0` nozīmē pēdējo foto. Piemēram, 2 sāk izvēli ar otro foto. Ja tam traucē Turbo, lietotne var izvēlēties citu derīgu foto. Ja Boost piespraustais foto ir derīgs, tam ir priekšroka. |
| **Boost jaunam iesniegtam foto** | Izslēgts; slēdzis. | Mēģina iesniegt jaunu foto, kad pienāk Boost laiks, arī ar izslēgtu parasto automātisko iesniegšanu. Vajadzīga brīva vieta un derīgs foto. Piemēram, atstāj tukšu vietu vēlākam Boost foto. |
| **Boost jaunam iesniegtam foto tikai konflikta gadījumā** | Izslēgts; slēdzis. | Mēģina iesniegt jaunu foto tikai tad, ja esošajiem foto traucē Turbo vai tā rezervācija. Piemēram, izmanto, ja vienīgais foto jau rezervēts Turbo. Ja ieslēgts arī **Boost jaunam iesniegtam foto**, tam ir priekšroka. |
| **Automātiski iesniegt Boost piesprausto foto** | Ieslēgts; slēdzis. | Ja Boost piespraustais foto vēl nav izaicinājumā, tas ir izvēlēto foto sarakstā un iesniegšana ir atļauta, to iesniedz nākamajā automātiskajā iesniegšanā. Ja Boost laiks pienāk agrāk, foto var iesniegt tad. Vajadzīga brīva vieta. Šī iespēja neapmaina citu foto. Boost izmantošanas laiks un gaidīšana jaunam foto nemainās. Kamēr šo foto vēl var iesniegt, automātiskā iesniegšana pēdējo brīvo vietu patur tam. Piemēram, paturi šo foto izvēlēto sarakstā un atstāj tam vietu. |
| **Gaidīt pirms Boost jaunam foto** | 0 stundas un 3 minūtes; stundas un minūtes veselos skaitļos no nulles. | Atliek Boost izmantošanu tikko pamanītam foto. Ja abos laukos ir nulle, gaidīšanas nav. Piemēram, 15:00 pamanītam foto Boost var gaidīt līdz 15:03, ja vien līdz Boost termiņam tad nepaliktu mazāk nekā minūte. |

Ja Boost piespraustais foto ir derīgs, tam ir priekšroka pār jauna foto iesniegšanas iespējām. Ja piespraustā foto izaicinājumā nav, Boost gaida. Izņēmums ir iespēja šo foto iesniegt, ja ieslēgts attiecīgais slēdzis. Ja Boost piespraustajam foto ir Turbo, lietotne tā vietā neizvēlas citu foto.

Ja jaunu foto nevar iesniegt, lietotne var izmantot Boost derīgam foto, kas jau ir izaicinājumā. Tā nevar izveidot papildu vietu vai izmantot Boost foto ar Turbo. Kamēr darbojas gaidīšana, lietotne atceras tai veiksmīgi iesniegto Boost foto.

### Piemērs: atsevišķi Boost un Turbo mērķi

Piespraud pirmo foto Turbo un atstāj tukšu vietu. Ieslēdz **Boost jaunam iesniegtam foto tikai konflikta gadījumā**. Ja, pienākot Boost laikam, neviens esošais foto to nevar saņemt, lietotne mēģina iesniegt vēl vienu.

Šim plānam vajag brīvu vietu un foto, kas atbilst izaicinājuma dalības prasībām. Viena foto izaicinājumā tas nevar izveidot otro vietu. Ja abi vajadzīgie foto jau iesniegti, tiešāka izvēle ir Boost un Turbo piespraust diviem dažādiem foto.

## Boost pirms datora miega

| Uzstādījums | Noklusējums; robežas | Skaidrojums un piemērs |
|---|---|---|
| **Boost pirms miega** | Ieslēgts; slēdzis; katram izaicinājumam, darbojas datorā. | Automātiskās balsošanas laikā mēģina agrāk izmantot pieejamu Boost, kura laiks pienāktu 30 minūšu laikā. Piemēram, Boost, kura laiks pienāktu pēc 20 minūtēm, lietotne var izmantot, kad datoru pārslēdz miega režīmā. |

Pirms datora miega lietotne neiesniedz jaunu foto un negaida parasto laiku pēc jauna foto pamanīšanas. Tā joprojām ievēro piespraudes, Boost un Turbo konfliktus un attiecīgo aizsardzību, ja foto atbilstība izaicinājuma tēmai nav skaidra. Lietotne mēģina izmantot Boost, taču dators var zaudēt savienojumu pirms atbildes saņemšanas.

Izslēdzot šo iespēju, paliek brīdinājums par lietotnes aizvēršanu, ja Boost laiks pienāk 60 minūšu laikā. Neviena no šīm iespējām nenodrošina turpmākus ciklus, kamēr dators ir miega režīmā.

## Turbo iegūšana un izmantošana

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/turbo.png)

| Uzstādījums | Noklusējums; robežas | Skaidrojums un piemērs |
|---|---|---|
| **Automātiski iegūt Turbo** | Ieslēgts; slēdzis. | Spēlē vai turpina pieejamu spēli, ko lietotne atpazīst. **Turbo izmantošanas laiks** iegūšanu neierobežo. Piemēram, iegūsti Turbo pusdienlaikā un paturi vēlākai izmantošanai. |
| **Automātiski izmantot Turbo** | Izslēgts; slēdzis. | Ieslēdz iegūta Turbo parasto automātisko izmantošanu. Piemēram, ieslēdz, lai Turbo izmantotu pēdējās 2 stundās. Turbo iegūšana pati par sevi šo slēdzi neieslēdz. |
| **Turbo izmantošanas laiks** | 2 stundas un 0 minūtes; stundas un minūtes veselos skaitļos no nulles. | Laiku rēķina pirms izaicinājuma beigām. Ja izaicinājums beidzas 20:00, izvēlies 1 stundu un 0 minūtes, lai parastā izmantošana būtu atļauta no 19:00. Ja abos laukos ir nulle, parastā izmantošana ir izslēgta. |
| **Turbo foto** | 1; vesels skaitlis 0–4. | Norāda, kuru iesniegto foto izvēlēties pēc kārtas. `0` nozīmē pēdējo. Piemēram, 2 sāk ar otro foto. Boost un aktīvas Boost rezervācijas var mainīt izvēli. Ja Turbo piespraustais foto ir derīgs, tam ir priekšroka. |
| **Turbo jaunam iesniegtam foto** | Izslēgts; slēdzis. | Mēģina iesniegt jaunu derīgu foto, kad pienāk Turbo laiks. Vajadzīga brīva vieta. Piemēram, atstāj vietu vēlākam Turbo foto arī tad, ja parastā automātiskā iesniegšana ir izslēgta. |
| **Turbo jaunam iesniegtam foto tikai konflikta gadījumā** | Izslēgts; slēdzis. | Mēģina iesniegt jaunu foto tikai tad, ja esošajiem foto traucē Boost vai tā rezervācija. Piemēram, izmanto, ja vienīgajam foto jau ir Boost un vajadzīgs otrs foto Turbo izmantošanai. Ja ieslēgts arī **Turbo jaunam iesniegtam foto**, tam ir priekšroka. |
| **Spēlēt Snap bez vizuālā modeļa** | Izslēgts; slēdzis; visai lietotnei. | Ja vizuālais modelis nav izmantojams, atļauj Snap atbildēt bez tā: “Jā” uz foto jautājumiem un ar augstāko vērtējumu video. Piemēram, lite versijas lietotājs var apzināti ieslēgt šo iespēju, lai Snap tiktu izspēlēts. Šādi lietotne nepārbauda atbilstību tēmai. |

Lietotne ievēro Turbo piespraudi: ja foto izaicinājumā nav, tā gaida. Ja piespraustajam foto ir Boost, lietotne Turbo neizmanto. Turbo nav iespējas iesniegt piesprausto foto, kāda ir Boost. Turbo arī negaida noteiktu laiku pēc jauna foto pamanīšanas.

Android fona pakalpojums Snap nespēlē. Atverot lietotni, var rasties atsevišķa iespēja spēlēt pašā lietotnē. Automātiskie cikli parasti ierobežo atbildēšanu līdz vienai Snap spēlei ciklā. Neatbalstīta vai nepieejama spēle nekļūst spēlējama tikai tāpēc, ka pienācis izmantošanas laiks.

### Piemērs: iegūt agri un izmantot vēlu

Atver **Uzstādījumi → Pamata → Turbo**. Atstāj **Automātiski iegūt Turbo** ieslēgtu un ieslēdz **Automātiski izmantot Turbo**. Laukā **Turbo izmantošanas laiks** izvēlies 2 stundas un 0 minūtes un nospied **Saglabāt**. Izaicinājumā, kas beidzas 20:00, pusdienlaikā iegūts Turbo gaida pēdējās divas stundas.

Ja ieslēgta arī Turbo taupīšana misijām, lietotne var atlikt iegūšanu līdz misijai vai brīdim, kad līdz izmantošanas perioda sākumam palikusi stunda. Šajā piemērā tas ir 17:00. Šī misiju iespēja attiecas uz visu lietotni, pēc noklusējuma ir izslēgta un aprakstīta lapā [Misijas un balvas](LV-Missions-and-Rewards).

## Kopīgā tēmas atbilstības aizsardzība

Lai atrastu **Saudzēt automātiski iesniegtos foto bez skaidras atbilstības**, atver **Uzstādījumi → Foto → Automātiskā iesniegšana**. Atstāj slēdzi ieslēgtu, ja vēlies tālāk aprakstīto aizsardzību. Izslēdz to, ja nevēlies tieši šo pārbaudi. Nospied **Saglabāt**.

| Uzstādījums | Noklusējums; robežas; uz ko attiecas | Skaidrojums un piemērs |
|---|---|---|
| **Saudzēt automātiski iesniegtos foto bez skaidras atbilstības** | Ieslēgts; slēdzis; kopējs noklusējums, ko var mainīt katram izaicinājumam. | Dažos gadījumos neizmanto Boost vai Turbo automātiski iesniegtam foto, kas varētu neatbilst izaicinājuma tēmai. Piemēram, parastā Turbo darbība var izlaist nepiespraustu foto ar apšaubāmu atbilstību, neizmantojot tam iegūto Turbo. |

Šis uzstādījums attiecas uz iesniegtā foto atbilstību izaicinājuma tēmai. Tas nepasaka, vai iesniegšana ir izdevusies. Ja lietotne nevar apstiprināt iesniegšanu, pirms atkārtota mēģinājuma pārbaudi izaicinājumu.

Lietotne var uzskatīt automātiski iesniegtu foto par iespējami neatbilstošu tēmai, ja attēla pārbaude atbilstību neapstiprina. Ja pārbaude nesniedz atbildi vai nav pieejama, lietotne ar izaicinājuma tēmu salīdzina arī foto aprakstošo vārdu nozīmi un tēmas tagus. Tas var notikt arī lite versijā. Šo aizsardzību nepiemēro foto, kurus izvēlējies pats vai iesniedzi manuāli.

Abām darbībām izņēmumi atšķiras:

| Darbība | Kad šī aizsardzība tomēr atļauj izmantot foto |
|---|---|
| Boost | Foto ir piesprausts Boost; to izvēlas brīdī, kad Turbo vairs to nerezervē; ir pieejams Boost ar savu derīguma termiņu; vai izaicinājums ir ārkārtas iesniegšanas logā. |
| Turbo | Foto ir piesprausts Turbo vai izaicinājums ir ārkārtas iesniegšanas logā. |

Šīs aizsardzības izslēgšana neatceļ foto dalības prasības, Boost un Turbo mērķu konfliktus vai piespraužu ierobežojumus.

## Ārkārtas izņēmumi un nulles vērtības

Atver **Uzstādījumi → Foto → Automātiskā iesniegšana → Ārkārtas iesniegšana** vai paša izaicinājuma uzstādījumus. Noklusējums ir 0 stundas un 5 minūtes pirms beigām. Izvēlies stundas un minūtes veselos skaitļos. Ja abos laukos ir nulle, ārkārtas periods ir izslēgts. Nospied **Saglabāt**. Stundu laukam maksimālā vērtība nav parādīta.

Ārkārtas periodā lietotne var iesniegt trūkstošos foto un izmantot pieejamu Boost vai iegūtu Turbo arī tad, ja parastās izmantošanas slēdzis ir izslēgts vai laiks ir nulle. Piemēram, izslēgts **Automātiski izmantot Turbo** negarantē, ka iegūtais Turbo paliks neizmantots ieslēgtā pēdējo 5 minūšu ārkārtas periodā.

Arī ārkārtas periodā lietotne nevar izmantot Boost un Turbo vienam foto vai izvēlēties citu foto saistošas piespraudes vietā. **Tikai manuāli** aptur arī automātiskās ārkārtas darbības.

Ja nevēlies automātisku izmantošanu, pārskati šos nosacījumus kopā:

1. Pēc vajadzības izslēdz parastos Boost un Turbo izmantošanas slēdžus.
2. Ārkārtas iesniegšanai norādi nulli, ja nevēlies arī ārkārtas izmantošanu vai foto iesniegšanu.
3. Pārbaudi, vai piešķirtajos scenārijos nav tiešu Boost, Turbo vai atbloķēšanas darbību.

Ja vēlies biežākas pārbaudes visā ārkārtas periodā, tas nedrīkst būt garāks par laukā **Pēdējās minūtes slieksnis** norādīto ilgumu. Piemēram, 0 stundas un 5 minūtes ietilpst 10 minūšu noslēguma periodā.

## Misijas, manuālās darbības un tērēšana

Abus tālāk aprakstītos misiju slēdžus meklē **Uzstādījumi → Lietotnes uzstādījumi → Misijas**. Maini slēdzi un nospied **Saglabāt**.

Boost izmantošana misijām attiecas uz visu lietotni un pēc noklusējuma ir izslēgta. Tā var agrāk izmantot pieejamu Boost, netērējot jaunu atslēgu. Jābūt ieslēgtam **Automātiski izmantot Boost**, un attiecīgā Boost veida laika vērtībai jābūt lielākai par nulli.

Turbo taupīšana misijām attiecas uz visu lietotni un pēc noklusējuma ir izslēgta. Tā atliek pieejamas Turbo spēles sākšanu. Tā neieslēdz automātisko Turbo izmantošanu.

Atslēgu izmantošanai, foto apmaiņai un uzpilžu izmantošanai ir atsevišķi slēdži, laika nosacījumi un rezerves. Jauna foto iesniegšana neizmanto uzpildi. Tieši pieprasīts manuāls tēriņš var samazināt resursu atlikumu zem automātiskajām darbībām noteiktās rezerves.

Ar manuālo izmantošanu pieprasi resursu izmantot tagad, negaidot parasto automātiskās izmantošanas laiku. Piespraude tikai norāda foto turpmākai izmantošanai. Pirms apstiprini, pārbaudi darbību un izvēlēto foto.

## Saistītās lapas

[Boost](LV-Boost) · [Turbo](LV-Turbo) · [Balsošanas uzstādījumi](LV-Settings-Voting) · [Foto un pievienošanās uzstādījumi](LV-Settings-Photos-and-Joining) · [Valūtas, misiju un paziņojumu uzstādījumi](LV-Settings-Currency-Missions-and-Notifications) · [Scenāriji](LV-Scenarios)
