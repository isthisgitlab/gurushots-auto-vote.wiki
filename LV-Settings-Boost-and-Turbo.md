# Boost un Turbo uzstādījumi

[Home](Home) · [English](EN-Settings-Boost-and-Turbo)

Šie uzstādījumi nosaka Boost un Turbo izmantošanas laiku, mērķa foto un jauna foto iesniegšanas mēģinājumus. Turbo iegūšana ir atsevišķa no izmantošanas, un atslēgas tērēšana ir atsevišķa no Boost izmantošanas.

Šī pamācība apraksta pašreizējo izstrādes versiju. Pirms salīdzināšanas ar savu lietotni izlasiet [versiju tvērumu](Home#versiju-tvērums).

## Tvērums un vērtību nozīme

Atveriet **Uzstādījumi → Pamata → Boost** vai **Uzstādījumi → Pamata → Turbo**. Vienam izaicinājumam atveriet tā paša uzstādījumus. Mainiet tālāk aprakstītos slēdžus un laukus, tad nospiediet **Saglabāt**. Automātiskiem cikliem galvenajā ekrānā nospiediet **Sākt automātisko balsošanu**.

Visiem tālāk aprakstītajiem Boost un Turbo uzstādījumiem ir globāli noklusējumi un izaicinājumu vērtības, izņemot **Spēlēt Snap bez vizuālā modeļa**, kas ir globāls.

Izaicinājumā ar aktīvu scenāriju fāzes uzstādījumam ir augstākā prioritāte. Tālāk seko izaicinājuma tiešā vērtība, atbilstošo noteikumu un profila vērtības, globālais noklusējums un iebūvētais noklusējums.

Slēdžus ieslēdziet vai izslēdziet. Ilgumu ievadiet veselās stundās un minūtēs; minūšu laukā izmantojiet 0–59. Šīm ilguma vadīklām nav parādīts stundu maksimums. Pusstundai izvēlieties 0 stundas un 30 minūtes.

Laukos **Boost laiks**, **Boost laiks (atbloķēts ar atslēgu)** un **Turbo izmantošanas laiks** izvēlieties 0 stundas un 0 minūtes, lai izslēgtu attiecīgo parasto izmantošanu. Laukā **Gaidīt pirms Boost jaunam foto** šī pati izvēle noņem gaidīšanu. Redzamības mērķa nulle savukārt izmanto sliekšņa vērtību.

## Boost laiks un redzamības sagatavošana

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/boost.png)

| Uzstādījums | Noklusējums; robežas | Skaidrojums un piemērs |
|---|---|---|
| **Automātiski izmantot Boost** | Ieslēgts; slēdzis. | Atļauj pieejama Boost parasto automātisko izmantošanu. Tas neieslēdz atslēgu tērēšanu. Piemēram, atstājiet ieslēgtu, lai izmantotu bezmaksas Boost pirms tā derīguma beigām. |
| **Boost laiks** | 1 stunda; veselas stundas un minūtes no nulles. | Izmanto paša Boost derīguma beigas. Ja tās ir 16:00, izvēlieties 0 stundas un 30 minūtes izmantošanai no 15:30. Abi lauki uz nulles izslēdz šo parasto ceļu. |
| **Boost laiks (atbloķēts ar atslēgu)** | 0 stundas un 15 minūtes; veselas stundas un minūtes no nulles. | Jau atbloķētam Boost izmanto izaicinājuma beigas. Ja tās ir 20:00, izvēlieties 0 stundas un 30 minūtes izmantošanai no 19:30. Abi lauki uz nulles izslēdz parasto ceļu. Tas neatbloķē Boost. |
| **Uzpildīt redzamību pirms Boost** | Izslēgts; slēdzis. | Ieslēdz balsošanu līdz 100 % pirms parastās Boost izmantošanas. Tā tērē balsis, nevis fill valūtu. Vajadzīga automātiskā Boost izmantošana, pieejams Boost un pozitīva attiecīgā veida laika vērtība. Piemēram, ieslēdziet redzamības sagatavošanai. |
| **Cik laicīgi pirms Boost** | 15 minūtes; veselas minūtes 1–59. | Iepriekšējās balsošanas loga ilgums. Nulle nav atļauta. Piemēram, 15 minūtes pirms 15:00 Boost sākas 14:45 un beidzas tieši pirms 15:00. |

Abi Boost laika lauki seko dažādiem termiņiem. Viena mainīšana neaizstāj otru.

Balsošanai pirms Boost ir priekšroka pār balsošanas pauzi un tikai plānoto balsošanu. Tā neatceļ Tikai Boost režīmu, Tikai manuāli vai agrāku aizliegumu balsot ārpus pēdējām minūtēm. Tā neatliek Boost līdz pilnai redzamībai.

### Piemērs: vakarā izmantojams atbloķēts Boost

Atveriet **Uzstādījumi → Pamata → Boost**. Izaicinājumam ar beigām 20:00 laukā **Boost laiks (atbloķēts ar atslēgu)** izvēlieties 0 stundas un 15 minūtes, ieslēdziet **Uzpildīt redzamību pirms Boost**, laukā **Cik laicīgi pirms Boost** atstājiet 15 un nospiediet **Saglabāt**.

Kad Boost ir pieejams, balsošana var sagatavot redzamību no 19:30 līdz brīdim tieši pirms 19:45. Boost laiks pienāk 19:45. Atbloķējiet to atsevišķi, manuāli vai ar ieslēgtu atslēgas noteikumu. Ja tas vēl ir bloķēts, iepriekšējā sagatavošana nav aktīvs pieejama Boost logs.

## Boost mērķis un jauna foto iespējas

| Uzstādījums | Noklusējums; robežas | Skaidrojums un piemērs |
|---|---|---|
| **Boost foto** | 1; vesels skaitlis 0–4. | Vēlamā foto vieta. `0` nozīmē pēdējo foto. Piemēram, 2 sāk izvēli ar otro foto; Turbo konflikts var likt izvēlēties citu derīgu foto. Derīgai Boost piespraudei ir priekšroka. |
| **Boost jaunam iesniegtam foto** | Izslēgts; slēdzis. | Mēģina iesniegt jaunu foto, kad pienāk Boost laiks, arī ar izslēgtu parasto automātisko iesniegšanu. Vajadzīga brīva vieta un derīgs foto. Piemēram, saglabājiet tukšu vietu vēlākam Boost foto. |
| **Boost jaunam iesniegtam foto tikai konflikta gadījumā** | Izslēgts; slēdzis. | Mēģina jaunu foto tikai tad, ja esošajiem traucē Turbo vai tā rezervācija. Piemēram, izmantojiet, ja vienīgais foto jau rezervēts Turbo. Vienmēr jauna foto iespējai ir priekšroka. |
| **Iesniegt Boost piesprausto foto, kad pienāk Boost laiks** | Ieslēgts; slēdzis. | Var iesniegt trūkstošo Boost piesprausto foto, ja tas ir izvēlēto foto sarakstā un ir brīva vieta. Piemēram, saglabājiet to izvēlētajos foto un atstājiet vietu. Tas neapmaina citu foto. |
| **Gaidīt pirms Boost jaunam foto** | 0 stundas un 3 minūtes; veselas stundas un minūtes no nulles. | Atliek Boost tikko pamanītam mērķim. Abi lauki uz nulles noņem gaidīšanu. Piemēram, 15:00 pamanīts foto var gaidīt līdz 15:03, ja vien līdz Boost termiņam tad nepaliktu mazāk nekā minūte. |

Derīgai paša Boost piespraudei ir priekšroka pār jauna foto iespējām. Ja piespraustā foto nav, Boost gaida, izņemot gadījumu, kad piespraustā foto iesniegšana var to pievienot. Boost piespraude foto ar Turbo nepārceļ Boost uz citu foto.

Ja jauna foto mēģinājums nav iespējams, lietotne var izmantot derīgu esošo mērķi. Tā nevar izveidot papildu vietu vai izmantot Boost foto ar Turbo. Veiksmīgi iesniegtu gaidošo Boost foto atceras, kamēr darbojas gaidīšana.

### Piemērs: atsevišķi Boost un Turbo mērķi

Piespraudiet pirmo foto Turbo un atstājiet tukšu vietu. Ieslēdziet Boost jauna foto iespēju tikai konflikta gadījumā. Ja, pienākot Boost laikam, neviens esošais foto to nevar saņemt, lietotne mēģina iesniegt vēl vienu.

Šim plānam vajag brīvu vietu un foto, kas atbilst izaicinājuma dalības prasībām. Viena foto izaicinājumā tas nevar izveidot otro vietu. Ja abi vajadzīgie foto jau iesniegti, tiešāka izvēle ir Boost un Turbo piespraust diviem dažādiem foto.

## Boost pirms datora miega

| Uzstādījums | Noklusējums; robežas | Skaidrojums un piemērs |
|---|---|---|
| **Boost pirms miega** | Ieslēgts; slēdzis; katram izaicinājumam, darbojas datorā. | Automātiskās balsošanas laikā mēģina agrāk izmantot pieejamu Boost, kura laiks pienāktu 30 minūšu laikā. Piemēram, 20 minūšu attālu Boost var izmantot, kad liekat datoram aizmigt. |

Miega mēģinājums neiesniedz jaunu foto un izlaiž parasto gaidīšanu jaunam foto. Piespraudes, konflikti un piemērojamā neskaidrības aizsardzība joprojām ir svarīgi. Tas ir mēģinājums, jo dators var zaudēt savienojumu pirms atbildes saņemšanas.

Izslēgšana nenoņem brīdinājumu par aizvēršanu, ja Boost laiks pienāk 60 minūšu laikā. Neviena no šīm iespējām nenodrošina turpmākus ciklus guļošā datorā.

## Turbo iegūšana un izmantošana

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/turbo.png)

| Uzstādījums | Noklusējums; robežas | Skaidrojums un piemērs |
|---|---|---|
| **Automātiski iegūt Turbo** | Ieslēgts; slēdzis. | Spēlē atpazītu pieejamu spēli vai turpina to. Turbo izmantošanas laiks to neierobežo. Piemēram, iegūstiet pusdienlaikā un saglabājiet vēlākai izmantošanai. |
| **Automātiski izmantot Turbo** | Izslēgts; slēdzis. | Ieslēdz iegūta Turbo parasto automātisko izmantošanu. Piemēram, ieslēdziet izmantošanai pēdējās 2 stundās. Iegūšana viena pati to neieslēdz. |
| **Turbo izmantošanas laiks** | 2 stundas un 0 minūtes; veselas stundas un minūtes no nulles. | Izmanto laiku pirms izaicinājuma beigām. Ja tās ir 20:00, izvēlieties 1 stundu un 0 minūtes parastai izmantošanai no 19:00. Abi lauki uz nulles izslēdz šo ceļu. |
| **Turbo foto** | 1; vesels skaitlis 0–4. | Vēlamā foto vieta; `0` nozīmē pēdējo. Piemēram, 2 sāk ar otro foto. Boost un aktīvas Boost rezervācijas var mainīt izvēli. Derīgai paša Turbo piespraudei ir priekšroka. |
| **Turbo jaunam iesniegtam foto** | Izslēgts; slēdzis. | Mēģina iesniegt jaunu derīgu foto, kad pienāk Turbo laiks. Vajadzīga brīva vieta. Piemēram, saglabājiet vietu vēlākam Turbo foto bez parastās automātiskās iesniegšanas. |
| **Turbo jaunam iesniegtam foto tikai konflikta gadījumā** | Izslēgts; slēdzis. | Mēģina jaunu foto tikai tad, ja esošajiem mērķiem traucē Boost vai tā rezervācija. Piemēram, izveidojiet otro mērķi, ja vienīgajam foto jau ir Boost. Vienmēr jauna foto iespējai ir priekšroka. |
| **Spēlēt Snap bez vizuālā modeļa** | Izslēgts; slēdzis; globāls. | Ja nav izmantojama vizuālā modeļa, atļauj Snap atbildes bez tā: “Jā” foto jautājumiem un augstāko vērtējumu video. Piemēram, lite būves lietotājs var apzināti ieslēgt šo iespēju, nevis atstāt Snap neizspēlētu. Tā nepārbauda tēmas precizitāti. |

Turbo piespraude ir saistoša: ja foto nav, gaida; ja piespraustajam foto ir Boost, Turbo neizmanto. Turbo nav Boost piespraustā foto iesniegšanas iespējas vai gaidīšanas pēc jauna foto vecuma.

Android fona pakalpojums Snap nespēlē. Atverot lietotni, var rasties atsevišķa iespēja spēlēt pašā lietotnē. Automātiskie cikli parasti ierobežo atbildēšanu līdz vienai Snap spēlei ciklā. Neatbalstīta vai nepieejama spēle nekļūst spēlējama tikai tāpēc, ka pienācis izmantošanas laiks.

### Piemērs: iegūt agri un izmantot vēlu

Atveriet **Uzstādījumi → Pamata → Turbo**. Atstājiet **Automātiski iegūt Turbo** ieslēgtu, ieslēdziet **Automātiski izmantot Turbo**, laukā **Turbo izmantošanas laiks** izvēlieties 2 stundas un 0 minūtes un nospiediet **Saglabāt**. Izaicinājumā ar beigām 20:00 pusdienlaikā iegūts Turbo gaida pēdējo divu stundu logu.

Ja ieslēgta arī Turbo saglabāšana misijām, iegūšana var gaidīt misiju vai brīdi stundu pirms izmantošanas loga. Šajā piemērā tas ir 17:00. Misijas iespēja ir globāla, pēc noklusējuma izslēgta un aprakstīta lapā [Misijas un balvas](LV-Missions-and-Rewards).

## Kopīgā tēmas atbilstības aizsardzība

Lai atrastu **Saudzēt automātiski iesniegtos foto bez skaidras atbilstības**, atveriet **Uzstādījumi → Foto → Automātiskā iesniegšana**. Atstājiet slēdzi ieslēgtu tālāk aprakstītajai aizsardzībai vai izslēdziet šo konkrēto pārbaudi, tad nospiediet **Saglabāt**.

| Uzstādījums | Noklusējums; robežas; tvērums | Skaidrojums un piemērs |
|---|---|---|
| **Saudzēt automātiski iesniegtos foto bez skaidras atbilstības** | Ieslēgts; slēdzis; globāls noklusējums ar izaicinājumu vērtībām. | Dažos gadījumos neizmanto Boost vai Turbo automātiski iesniegtam foto, kas varētu neatbilst izaicinājuma tēmai. Piemēram, parastā Turbo darbība var izlaist nepiespraustu foto ar apšaubāmu atbilstību, neizmantojot tam iegūto Turbo. |

Šis uzstādījums attiecas uz iesniegtā foto atbilstību izaicinājuma tēmai. Tas nepasaka, vai iesniegšana ir izdevusies. Ja lietotne nevar apstiprināt iesniegšanu, pirms atkārtota mēģinājuma pārbaudiet izaicinājumu.

Lietotne var uzskatīt automātiski iesniegtu foto par iespējami neatbilstošu tēmai, ja attēla pārbaude tēmu neapstiprina. Ja pārbaude nesniedz atbildi vai nav pieejama, lietotne salīdzina arī foto aprakstošo vārdu nozīmi un tēmas tagus ar izaicinājuma tēmu. Tas var notikt arī lite būvē. Šo aizsardzību nepiemēro foto, kurus izvēlējāties paši vai iesniedzāt manuāli.

Abām darbībām izņēmumi atšķiras:

| Darbība | Kad šī aizsardzība tomēr atļauj izmantot foto |
|---|---|
| Boost | Foto ir piesprausts Boost; to izvēlas brīdī, kad Turbo vairs to nerezervē; ir pieejams Boost ar savu derīguma termiņu; vai izaicinājums ir ārkārtas iesniegšanas logā. |
| Turbo | Foto ir piesprausts Turbo vai izaicinājums ir ārkārtas iesniegšanas logā. |

Šīs aizsardzības izslēgšana neatceļ foto dalības prasības, Boost un Turbo mērķu konfliktus vai piespraužu ierobežojumus.

## Ārkārtas izņēmumi un nulles vērtības

Atveriet **Uzstādījumi → Foto → Automātiskā iesniegšana → Ārkārtas iesniegšana** vai izaicinājuma paša uzstādījumus. Noklusējums ir 0 stundas un 5 minūtes pirms beigām. Izvēlieties veselas stundas un minūtes; abi lauki uz nulles izslēdz ārkārtas logu. Nospiediet **Saglabāt**. Stundu laukam nav parādīts maksimums.

Tā var iesniegt trūkstošos foto un izmantot pieejamu Boost vai iegūtu Turbo arī tad, ja parastās izmantošanas slēdzis ir izslēgts vai laiks ir nulle. Piemēram, izslēgta automātiskā Turbo izmantošana nesaglabā iegūto Turbo cauri ieslēgtam pēdējo 5 minūšu ārkārtas logam.

Ārkārtas darbība joprojām nevar izmantot Boost un Turbo vienam foto vai pārcelt saistošu paša mērķa piespraudi. Tikai manuāli aptur arī automātiskās ārkārtas darbības.

Plānam bez automātiskas izmantošanas pārskatiet šos nosacījumus kopā:

1. Pēc vajadzības izslēdziet parastos Boost un Turbo izmantošanas slēdžus.
2. Iestatiet ārkārtas iesniegšanu uz nulli, ja nevēlaties arī ārkārtas izmantošanu vai foto iesniegšanu.
3. Pārbaudiet piešķirtajos scenārijos tiešas Boost, Turbo vai atbloķēšanas darbības.

Ja vēlaties biežākas pārbaudes visā ārkārtas logā, tas nedrīkst būt garāks par **Pēdējās minūtes slieksni**. Piemēram, 0 stundas un 5 minūtes ietilpst 10 minūšu noslēguma periodā.

## Misijas, manuālās darbības un tērēšana

Abiem tālāk aprakstītajiem misiju slēdžiem atveriet **Uzstādījumi → Lietotnes uzstādījumi → Misijas**. Mainiet slēdzi un nospiediet **Saglabāt**.

Boost izmantošana misijām ir globāla un pēc noklusējuma izslēgta. Tā var agrāk izmantot pieejamu Boost bez jaunas atslēgas tērēšanas. Vajadzīga automātiskā Boost izmantošana un pozitīva attiecīgā Boost veida laika vērtība.

Turbo saglabāšana misijām ir globāla un pēc noklusējuma izslēgta. Tā atliek pieejamas Turbo spēles sākšanu, nevis ieslēdz automātisko izmantošanu.

Atslēgu izmantošanai, foto apmaiņai un redzamības fill ir atsevišķi slēdži, laika nosacījumi un rezerves. Jauna foto iesniegšana netērē fill. Tieša manuālā tērēšana var apiet automātisko rezervju noteikumus.

Manuālā izmantošana pieprasa resursu tagad, negaidot parasto automātisko laiku. Piespraude tikai izvēlas turpmāko foto. Pirms apstiprināšanas pārskatiet darbību un mērķi.

## Saistītās lapas

[Boost](LV-Boost) · [Turbo](LV-Turbo) · [Balsošanas uzstādījumi](LV-Settings-Voting) · [Foto un pievienošanās uzstādījumi](LV-Settings-Photos-and-Joining) · [Valūtas, misiju un paziņojumu uzstādījumi](LV-Settings-Currency-Missions-and-Notifications) · [Scenāriji](LV-Scenarios)
