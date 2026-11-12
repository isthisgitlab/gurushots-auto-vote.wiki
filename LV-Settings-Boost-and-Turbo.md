# Boost un Turbo uzstādījumi

[Home](Home) · [English](EN-Settings-Boost-and-Turbo)

Šie uzstādījumi nosaka Boost un Turbo izmantošanas laiku, mērķa foto un jauna foto iesniegšanas mēģinājumus. Turbo iegūšana ir atsevišķa no izmantošanas, un atslēgas tērēšana ir atsevišķa no Boost izmantošanas.

Šī pamācība apraksta pašreizējo izstrādes versiju. Pirms salīdzināšanas ar savu lietotni izlasiet [versiju tvērumu](Home#versiju-tvērums).

## Tvērums un vērtību nozīme

Ilguma vērtības pieņem arī galīgus sekunžu daļskaitļus. Piemēram, `boostFreshEntryWait=180.5` nozīmē 180,5 sekundes. Saskarne ilgumu rāda stundās un minūtēs.

Visiem tālāk aprakstītajiem Boost un Turbo uzstādījumiem ir globāli noklusējumi un izaicinājumu vērtības, izņemot **Spēlēt Snap bez vizuālā modeļa**, kas ir globāls.

Izaicinājumā ar aktīvu scenāriju fāzes uzstādījumam ir augstākā prioritāte. Tālāk seko izaicinājuma tiešā vērtība, atbilstošo noteikumu un profila vērtības, globālais noklusējums un shēmas noklusējums.

Loģiskās vērtības ir `true` un `false`. Ilgumu glabā nenegatīvās sekundēs, bet saskarne piedāvā laika laukus. Boost un Turbo pamata ilguma pārbaudes nenosaka maksimālo vērtību. Pozitīvs ilgums nav ierobežots tikai ar pēdējo stundu.

`boostTime`, `keyUnlockedBoostTime` un `turboTime` vērtība nulle izslēdz attiecīgo parasto izmantošanas ceļu. `boostFreshEntryWait` nulle noņem gaidīšanu pēc foto vecuma. Tas atšķiras no redzamības mērķa nulles, kas izmanto sliekšņa vērtību.

## Boost laiks un redzamības sagatavošana

| Pašreizējais saskarnes nosaukums un atslēga | Noklusējums; robežas | Skaidrojums un piemērs |
|---|---|---|
| **Automātiski izmantot Boost** — `autoBoost` | `true`; loģiska vērtība. | Atļauj pieejama Boost parasto automātisko izmantošanu. Tas neieslēdz atslēgu tērēšanu. Piemēram, atstājiet ieslēgtu, lai izmantotu bezmaksas Boost pirms tā derīguma beigām. |
| **Boost laiks** — `boostTime` | 3600 sekundes, 1 stunda; nenegatīvas sekundes. | Izmanto Boost ar savu termiņu, kad atlikušais derīgums ir šajā intervālā. `0` izslēdz šo ceļu. Piemēram, derīguma beigas 16:00 un vērtība 1800 nozīmē izmantošanu no 15:30. |
| **Boost laiks (atbloķēts ar atslēgu)** — `keyUnlockedBoostTime` | 900 sekundes, 15 minūtes; nenegatīvas sekundes. | Boost bez sava atpakaļskaitījuma izmanto izaicinājuma beigas. `0` izslēdz šo ceļu. Piemēram, beigas 20:00 un vērtība 1800 ļauj jau atbloķētu Boost izmantot no 19:30. Tas pats neatbloķē Boost. |
| **Uzpildīt redzamību pirms Boost** — `voteBeforeBoost` | `false`; loģiska vērtība. | Ieslēdz balsošanu līdz 100 % pirms parastās Boost izmantošanas. Tā tērē balsis, nevis fill valūtu. Vajadzīga automātiskā Boost izmantošana, pieejams Boost un pozitīva attiecīgā veida laika vērtība. Piemēram, ieslēdziet redzamības sagatavošanai. |
| **Cik laicīgi pirms Boost** — `voteBeforeBoostLeadMin` | 15 minūtes; 1–59 minūtes, atļauti daļskaitļi. | Iepriekšējās balsošanas loga ilgums. Nulle nav atļauta. Piemēram, 15 minūtes pirms 15:00 Boost sākas 14:45 un beidzas tieši pirms 15:00. |

Abi Boost laika lauki seko dažādiem termiņiem. Viena mainīšana neaizstāj otru.

Balsošanai pirms Boost ir priekšroka pār balsošanas pauzi un tikai plānoto balsošanu. Tā neatceļ Tikai Boost režīmu, Tikai manuāli vai agrāku aizliegumu balsot ārpus pēdējām minūtēm. Tā neatliek Boost līdz pilnai redzamībai.

### Piemērs: vakarā izmantojams atbloķēts Boost

Izaicinājumam, kas beidzas 20:00, izvēlieties atbloķētā Boost laiku 900, ieslēdziet balsošanu pirms Boost un atstājiet 15 minūšu laiku.

Kad Boost ir pieejams, balsošana var sagatavot redzamību no 19:30 līdz brīdim tieši pirms 19:45. Boost laiks pienāk 19:45. Atbloķējiet to atsevišķi, manuāli vai ar ieslēgtu atslēgas noteikumu. Ja tas vēl ir bloķēts, iepriekšējā sagatavošana nav aktīvs pieejama Boost logs.

## Boost mērķis un jauna foto iespējas

| Pašreizējais saskarnes nosaukums un atslēga | Noklusējums; robežas | Skaidrojums un piemērs |
|---|---|---|
| **Boost foto** — `boostImageIndex` | 1; vesels skaitlis 0–4. | Vēlamā foto vieta. `0` nozīmē pēdējo foto. Piemēram, 2 sāk izvēli ar otro foto; Turbo konflikts var likt izvēlēties citu derīgu foto. Derīgai Boost piespraudei ir priekšroka. |
| **Boost jaunam iesniegtam foto** — `boostNewSubmit` | `false`; loģiska vērtība. | Mēģina iesniegt jaunu foto, kad pienāk Boost laiks, arī ar izslēgtu parasto automātisko iesniegšanu. Vajadzīga brīva vieta un derīgs foto. Piemēram, saglabājiet tukšu vietu vēlākam Boost foto. |
| **Boost jaunam iesniegtam foto tikai konflikta gadījumā** — `boostNewSubmitOnConflict` | `false`; loģiska vērtība. | Mēģina jaunu foto tikai tad, ja esošajiem traucē Turbo vai tā rezervācija. Piemēram, izmantojiet, ja vienīgais foto jau rezervēts Turbo. Vienmēr jauna foto iespējai ir priekšroka. |
| **Iesniegt Boost piesprausto foto, kad pienāk Boost laiks** — `boostPinnedSubmit` | `true`; loģiska vērtība. | Var iesniegt trūkstošo Boost piesprausto foto, ja tas ir izvēlēto foto sarakstā un ir brīva vieta. Piemēram, saglabājiet to izvēlētajos foto un atstājiet vietu. Tas neapmaina citu foto. |
| **Gaidīt pirms Boost jaunam foto** — `boostFreshEntryWait` | 180 sekundes, 3 minūtes; nenegatīvas sekundes. | Atliek Boost tikko pamanītam mērķim. `0` nozīmē negaidīt. Piemēram, 15:00 pamanīts foto var gaidīt līdz 15:03, ja vien līdz Boost termiņam tad nepaliktu mazāk nekā 60 sekundes. |

Derīgai paša Boost piespraudei ir priekšroka pār jauna foto iespējām. Ja piespraustā foto nav, Boost gaida, izņemot gadījumu, kad piespraustā foto iesniegšana var to pievienot. Boost piespraude foto ar Turbo nepārceļ Boost uz citu foto.

Ja jauna foto mēģinājums nav iespējams, lietotne var izmantot derīgu esošo mērķi. Tā nevar izveidot papildu vietu vai izmantot Boost foto ar Turbo. Veiksmīgi iesniegtu gaidošo Boost foto atceras, kamēr darbojas gaidīšana.

### Piemērs: atsevišķi Boost un Turbo mērķi

Piespraudiet pirmo foto Turbo un atstājiet tukšu vietu. Ieslēdziet Boost jauna foto iespēju tikai konflikta gadījumā. Ja, pienākot Boost laikam, neviens esošais foto to nevar saņemt, lietotne mēģina iesniegt vēl vienu.

Šim plānam vajag brīvu vietu un derīgu kandidātu. Viena foto izaicinājumā tas nevar izveidot otro vietu. Ja abi vajadzīgie foto jau iesniegti, tiešāka izvēle ir Boost un Turbo piespraust diviem dažādiem foto.

## Boost pirms datora miega

| Pašreizējais saskarnes nosaukums un atslēga | Noklusējums; robežas | Skaidrojums un piemērs |
|---|---|---|
| **Boost pirms miega** — `boostOnSleep` | `true`; loģiska vērtība; katram izaicinājumam, darbojas datorā. | Automātiskās balsošanas laikā mēģina agrāk izmantot pieejamu Boost, kura laiks pienāktu 30 minūšu laikā. Piemēram, 20 minūšu attālu Boost var izmantot, kad liekat datoram aizmigt. |

Miega mēģinājums neiesniedz jaunu foto un izlaiž parasto gaidīšanu jaunam foto. Piespraudes, konflikti un piemērojamā neskaidrības aizsardzība joprojām ir svarīgi. Tas ir mēģinājums, jo dators var zaudēt savienojumu pirms atbildes saņemšanas.

Izslēgšana nenoņem brīdinājumu par aizvēršanu, ja Boost laiks pienāk 60 minūšu laikā. Neviena no šīm iespējām nenodrošina turpmākus ciklus guļošā datorā.

## Turbo iegūšana un izmantošana

| Pašreizējais saskarnes nosaukums un atslēga | Noklusējums; robežas | Skaidrojums un piemērs |
|---|---|---|
| **Automātiski iegūt Turbo** — `autoTurbo` | `true`; loģiska vērtība. | Spēlē atpazītu pieejamu spēli vai turpina to. Turbo izmantošanas laiks to neierobežo. Piemēram, iegūstiet pusdienlaikā un saglabājiet vēlākai izmantošanai. |
| **Automātiski izmantot Turbo** — `useTurbo` | `false`; loģiska vērtība. | Ieslēdz iegūta Turbo parasto automātisko izmantošanu. Piemēram, ieslēdziet izmantošanai pēdējās 2 stundās. Iegūšana viena pati to neieslēdz. |
| **Turbo izmantošanas laiks** — `turboTime` | 7200 sekundes, 2 stundas; nenegatīvas sekundes. | Izmantošanas intervāls pirms izaicinājuma beigām. `0` izslēdz parasto ceļu. Piemēram, 3600 ar beigām 20:00 ļauj izmantot no 19:00. |
| **Turbo foto** — `turboImageIndex` | 1; vesels skaitlis 0–4. | Vēlamā foto vieta; `0` nozīmē pēdējo. Piemēram, 2 sāk ar otro foto. Boost un aktīvas Boost rezervācijas var mainīt izvēli. Derīgai paša Turbo piespraudei ir priekšroka. |
| **Turbo jaunam iesniegtam foto** — `turboNewSubmit` | `false`; loģiska vērtība. | Mēģina iesniegt jaunu derīgu foto, kad pienāk Turbo laiks. Vajadzīga brīva vieta. Piemēram, saglabājiet vietu vēlākam Turbo foto bez parastās automātiskās iesniegšanas. |
| **Turbo jaunam iesniegtam foto tikai konflikta gadījumā** — `turboNewSubmitOnConflict` | `false`; loģiska vērtība. | Mēģina jaunu foto tikai tad, ja esošajiem mērķiem traucē Boost vai tā rezervācija. Piemēram, izveidojiet otro mērķi, ja vienīgajam foto jau ir Boost. Vienmēr jauna foto iespējai ir priekšroka. |
| **Spēlēt Snap bez vizuālā modeļa** — `snapYesWithoutModel` | `false`; loģiska vērtība; globāls. | Ja nav izmantojama vizuālā modeļa, atļauj Snap atbildes bez tā: “Jā” foto jautājumiem un augstāko vērtējumu video. Piemēram, lite būves lietotājs var apzināti ieslēgt šo iespēju, nevis atstāt Snap neizspēlētu. Tā nepārbauda tēmas precizitāti. |

Turbo piespraude ir saistoša: ja foto nav, gaida; ja piespraustajam foto ir Boost, Turbo neizmanto. Turbo nav Boost piespraustā foto iesniegšanas iespējas vai gaidīšanas pēc jauna foto vecuma.

Android fona pakalpojums Snap nespēlē. Atverot lietotni, var rasties atsevišķa iespēja spēlēt pašā lietotnē. Automātiskie cikli parasti ierobežo atbildēšanu līdz vienai Snap spēlei ciklā. Neatbalstīta vai nepieejama spēle nekļūst spēlējama tikai tāpēc, ka pienācis izmantošanas laiks.

### Piemērs: iegūt agri un izmantot vēlu

Atstājiet automātisko Turbo iegūšanu ieslēgtu, ieslēdziet automātisko izmantošanu un iestatiet Turbo izmantošanas laiku uz 7200. Izaicinājumā, kas beidzas 20:00, pusdienlaikā iegūts Turbo gaida pēdējo divu stundu logu.

Ja ieslēgta arī Turbo saglabāšana misijām, iegūšana var gaidīt misiju vai brīdi stundu pirms izmantošanas loga. Šajā piemērā tas ir 17:00. Misijas iespēja ir globāla, pēc noklusējuma izslēgta un aprakstīta lapā [Misijas un balvas](LV-Missions-and-Rewards).

## Kopīgā tēmas atbilstības aizsardzība

Šis uzstādījums pieder automātiskajai iesniegšanai, bet ietekmē abas darbību grupas.

| Pašreizējais saskarnes nosaukums un atslēga | Noklusējums; robežas; tvērums | Skaidrojums un piemērs |
|---|---|---|
| **Saudzēt automātiski iesniegtos foto bez skaidras atbilstības** — `protectUncertainAutoSubmits` | `true`; loģiska vērtība; globāls noklusējums ar izaicinājumu vērtībām. | Dažos gadījumos netērē automātiskos resursus foto bez pārliecinošiem tēmas pierādījumiem. Piemēram, parastais Turbo var izlaist nepiespraustu foto ar neskaidru atbilstību, neizmantojot tam iegūto resursu. |

Tā ir tēmas neskaidrība pēc iesniegšanas, nevis neskaidrība par tīkla pieprasījuma izdošanos.

Vizuāls noraidījums var dot nepietiekamas atbilstības signālu. Ja vizuālu pierādījumu nav, ierakstītājs pārbauda arī semantisko un tēmas tagu atbilstību. Tāpēc modeļa atturēšanās vai lite būve negarantē izņēmumu. Izvēlētie foto un manuālā iesniegšana ir izņēmumi.

Abām darbībām izņēmumi atšķiras:

| Darbība | Kad šī neskaidrības pārbaude neizlaiž mērķi |
|---|---|
| Boost | Mērķis ir piesprausts, izvēlēts otras rezervācijas atbrīvošanas brīdī, saņem Boost ar savu aktīvu termiņu vai ir izaicinājuma ārkārtas logā. |
| Turbo | Mērķis ir piesprausts vai ir izaicinājuma ārkārtas logā. |

Aizsardzības izslēgšana noņem šo konkrēto pārbaudi, nevis foto derīguma prasības, konfliktus vai piespraudes ierobežojumus.

## Ārkārtas izņēmumi un nulles vērtības

**Ārkārtas iesniegšana** (`emergencySubmit`) pieder automātiskajai iesniegšanai. Noklusējums ir 300 sekundes jeb 5 minūtes pirms izaicinājuma beigām. Atļautas nenegatīvas sekundes bez shēmas maksimuma; `0` izslēdz ārkārtas logu. Ir globāli noklusējumi un izaicinājumu vērtības.

Tā var iesniegt trūkstošos foto un izmantot pieejamu Boost vai iegūtu Turbo arī tad, ja parastās izmantošanas slēdzis ir izslēgts vai laiks ir nulle. Piemēram, izslēgta automātiskā Turbo izmantošana nesaglabā iegūto Turbo cauri ieslēgtam pēdējo 5 minūšu ārkārtas logam.

Ārkārtas darbība joprojām nevar izmantot Boost un Turbo vienam foto vai pārcelt saistošu paša mērķa piespraudi. Tikai manuāli aptur arī automātiskās ārkārtas darbības.

Plānam bez automātiskas izmantošanas pārskatiet šos nosacījumus kopā:

1. Pēc vajadzības izslēdziet parastos Boost un Turbo izmantošanas slēdžus.
2. Iestatiet ārkārtas iesniegšanu uz nulli, ja nevēlaties arī ārkārtas izmantošanu vai foto iesniegšanu.
3. Pārbaudiet piešķirtajos scenārijos tiešas Boost, Turbo vai atbloķēšanas darbības.

Ja ārkārtas intervāls nav garāks par pēdējo minūšu periodu, tas ietilpst laikā, kad parasti darbojas biežākas pārbaudes. Salīdziniet mērvienības: ārkārtas laiku glabā sekundēs, bet Pēdējās minūtes slieksni — minūtēs.

## Misijas, manuālās darbības un tērēšana

Boost izmantošana misijām ir globāla un pēc noklusējuma izslēgta. Tā var agrāk izmantot pieejamu Boost bez jaunas atslēgas tērēšanas. Vajadzīga automātiskā Boost izmantošana un pozitīva attiecīgā Boost veida laika vērtība.

Turbo saglabāšana misijām ir globāla un pēc noklusējuma izslēgta. Tā atliek pieejamas Turbo spēles sākšanu, nevis ieslēdz automātisko izmantošanu.

Atslēgu izmantošanai, foto apmaiņai un redzamības fill ir atsevišķi slēdži, laika nosacījumi un rezerves. Jauna foto iesniegšana netērē fill. Tieša manuālā tērēšana var apiet automātisko rezervju noteikumus.

Manuālā izmantošana pieprasa resursu tagad, negaidot parasto automātisko laiku. Piespraude tikai izvēlas turpmāko foto. Pirms apstiprināšanas pārskatiet darbību un mērķi.

## Saistītās lapas

[Boost](LV-Boost) · [Turbo](LV-Turbo) · [Balsošanas uzstādījumi](LV-Settings-Voting) · [Foto un pievienošanās uzstādījumi](LV-Settings-Photos-and-Joining) · [Valūtas, misiju un paziņojumu uzstādījumi](LV-Settings-Currency-Missions-and-Notifications) · [Scenāriji](LV-Scenarios)
