# Boost

[Home](Home) · [English](EN-Boost)

Boost izmanto pieejamo izaicinājuma Boost vienam foto. Boost atbloķēšana, foto izvēle un Boost izmantošana ir atsevišķas darbības. Pirms laika izvēles pārbaudiet, kuram termiņam seko redzamais atpakaļskaitījums.

Šī pamācība apraksta pašreizējo izstrādes versiju. Pirms salīdzināšanas ar savu lietotni izlasiet [versiju tvērumu](Home#versiju-tvērums).

## Divi dažādi Boost termiņi

Nospiediet augšējās joslas zobratu un atveriet **Uzstādījumi → Pamata → Boost**, lai mainītu kopējos noklusējumus. Vienam izaicinājumam atveriet tā kartītes zobratu un atrodiet Boost. Pēc izmaiņām nospiediet **Saglabāt**. Vispirms pārbaudiet abus laika laukus: tie skaita laiku no dažādiem notikumiem.

**Boost ar savu termiņu** var izmantot līdz tā derīguma beigām. **Boost laiks** tiek skaitīts atpakaļ no šī brīža, nevis no izaicinājuma beigām. Noklusējums ir 1 stunda.

Ja Boost derīgums beidzas 16:00 un Boost laiks ir 1 stunda, parastā automātiskā izmantošana pienāk 15:00. Pats izaicinājums var beigties daudz vēlāk.

**Ar atslēgu atbloķētam Boost** nav atsevišķa derīguma atpakaļskaitījuma. **Boost laiks (atbloķēts ar atslēgu)** tiek skaitīts no izaicinājuma beigām. Noklusējums ir 15 minūtes.

Ja izaicinājums beidzas 20:00, šo Boost parasti var automātiski izmantot no 19:45. Atbloķēšana 14:00 pati par sevi nenozīmē izmantošanu 14:00.

Vērtība nulle izslēdz attiecīgo parastās izmantošanas laika nosacījumu. Abi termiņi ir neatkarīgi: Boost laiks ar vērtību nulle neizslēdz ar atslēgu atbloķētā Boost izmantošanu.

## Boost izmantošana un atslēgas tērēšana

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/boost.png)

**Automātiski izmantot Boost** pēc noklusējuma ir ieslēgts. Tas izmanto jau pieejamu Boost un pats par sevi neatļauj tērēt atslēgu.

Automātiska atslēgas izmantošana ir atsevišķa iespēja, kas jāieslēdz. Kartītes darbība **Atbloķēt** iztērē atslēgu un atbloķē Boost, bet to vēl neizmanto. Automātiskās valūtas rezerves ierobežo automātisko tērēšanu, nevis tiešu manuālu pieprasījumu.

Ja nevēlaties automātiski tērēt atslēgas, atstājiet automātisko atslēgas izmantošanu izslēgtu. Pārskatiet arī scenārijus: scenārijā var būt sava atbloķēšanas darbība.

Laika nosacījumi, rezerves un neskaidri maksājumu rezultāti aprakstīti lapā [Valūtas darbības](LV-Currency-Actions).

## Foto izvēle

Bez piespraudes **Boost foto** sāk ar izvēlēto vietu. Vērtības 1–4 norāda vietas; `0` nozīmē pēdējo iesniegto foto. Noklusējums ir 1.

Boost un Turbo nevar izmantot vienam foto. Ja izvēlētais foto konfliktē, lietotne meklē atpakaļ pa foto sarakstu un vajadzības gadījumā turpina no tā beigām. Arī aktīva Turbo piespraude var rezervēt foto, neļaujot tam izmantot Boost.

Piemēram, ja ir trīs foto, Boost foto ir 2 un otrajam foto jau ir Turbo, lietotne nākamo apsver pirmo foto. Tāpēc vietas izvēle nav tik precīza kā konkrēta foto piespraušana.

### Konkrēta foto piespraušana

Boost piespraude norāda foto, nevis tā pašreizējo vietu. Tā maina mērķi, nevis izmantošanas laiku.

1. Atveriet izaicinājuma kartīti, lai redzētu iesniegtos foto un to darbības.
2. Pie vajadzīgā foto nospiediet **Piespraust Boost**.
3. Pārbaudiet atzīmi **Piesprausts Boost** un pārliecinieties, ka Turbo paredzēts citam foto.
4. Pirms automatizācijas sākšanas pārskatiet gaidāmās darbības.

Lai noņemtu piespraudi, nospiediet **Piesprausts Boost** vēlreiz. Izvēlētu foto varat piespraust arī logā **Izvēlēties foto** un saglabāt ar **Izmantot šos foto**. Piespraude izvēlas nākotnes mērķi, nevis uzreiz izmanto Boost.

Derīgai Boost piespraudei ir priekšroka pār vietas izvēli un jauna foto iespējām. Ja piespraustā foto nav izaicinājumā, Boost gaida. Ja šim foto jau ir Turbo, Boost nepāriet uz citu foto arī ārkārtas iesniegšanas laikā.

**Iesniegt Boost piesprausto foto, kad pienāk Boost laiks** pēc noklusējuma ir ieslēgts. Tas var iesniegt trūkstošo piesprausto foto, ja tas ir arī izvēlēto foto sarakstā, ir brīva vieta un iesniegšana ir atļauta. Saglabāta nepārprotama iesniegšanas kļūme neļauj atkārtot mēģinājumus šajā Boost logā. Šī iespēja neatļauj apmainīt citu foto, lai atbrīvotu vietu.

Trūkstošai Turbo piespraudei nav līdzvērtīgas automātiskas iesniegšanas iespējas.

### Kad otras iespējas rezervācija atkāpjas

Otrai iespējai paredzēta piespraude var īslaicīgi bloķēt pieejamo mērķi. Ja otra iespēja vēl nav gatava un bloķētajai darbībai tuvojas pašas termiņš, ieslēgtais ārkārtas iesniegšanas intervāls var atbrīvot šo rezervāciju.

Boost ar savu termiņu šo brīdi skaita no Boost derīguma beigām. Turbo to skaita no izaicinājuma beigām. Gatavas iespējas rezervācija neatkāpjas. Ārkārtas iesniegšanas vērtība nulle izslēdz šo rezervācijas atbrīvošanu.

Šis izņēmums nepārceļ paša Boost piespraudi uz citu foto. Lai no tā nebūtu atkarīga darbība, piespraudiet Boost un Turbo diviem dažādiem derīgiem foto.

## Jauna foto iesniegšana Boost izmantošanai

**Boost jaunam iesniegtam foto** mēģina iesniegt jaunu foto, kad pienāk Boost laiks. Tas var darboties arī ar izslēgtu parasto automātisko iesniegšanu. Vajadzīga brīva vieta un derīgs foto.

**Boost jaunam iesniegtam foto tikai konflikta gadījumā** mēģina iesniegt foto tikai tad, ja esošajiem foto Boost traucē Turbo vai tā rezervācija. Ja ieslēgta vienmēr jauna foto iespēja, tai jau ir priekšroka.

Ja jaunu foto nevar iesniegt, lietotne var izmantot derīgu esošo mērķi. Tā neatrisina konfliktu, izmantojot Boost foto, kuram jau ir Turbo. Ja izaicinājums vairs nav aktīvo sarakstā, darbību izlaiž.

Pēc veiksmīgas jauna foto iesniegšanas lietotne to atceras, kamēr gaida Boost. Tā nemēģina katrā gaidīšanas ciklā iesniegt citu jaunu foto.

Piemērs: rezervējiet pirmo foto Turbo un atstājiet vienu brīvu vietu. Ieslēdziet Boost jauna foto iespēju tikai konflikta gadījumā. Ja pienāk Boost laiks un neviens esošais foto to nevar saņemt, lietotne mēģina iesniegt vēl vienu foto Boost izmantošanai. Ja piemērotu foto nevar iesniegt, konflikta dēļ Boost var palikt neizmantots.

## Gaidīšana pirms Boost jaunam foto

**Gaidīt pirms Boost jaunam foto** noklusējums ir 3 minūtes. Tas dod tikko pamanītam foto laiku izaicinājumā pirms Boost izmantošanas.

Foto vecumu skaita no brīža, kad lietotne to pirmoreiz pamanījusi, arī pēc pašas veiktas iesniegšanas. Jau esošu foto ar nezināmu iesniegšanas laiku šī gaidīšana neaiztur.

Ja gaidīšana ir 3 minūtes un foto pamanīts 15:00, Boost var gaidīt līdz 15:03. Lietotne izlaiž gaidīšanu, ja pēc tās līdz attiecīgajam termiņam paliktu mazāk nekā 60 sekundes. Boost ar savu termiņu izmanto derīguma beigas; atbloķētais Boost izmanto izaicinājuma beigas.

Ja derīgums beidzas 15:03:30, gaidīšana līdz 15:03 atstātu tikai 30 sekundes. Tāpēc Boost var izmantot uzreiz. Šis nosacījums palīdz nepārsniegt termiņu, bet negarantē savlaicīgu pieprasījuma izpildi.

## Redzamības palielināšana pirms Boost

Saskarnē šo iespēju sauc **Uzpildīt redzamību pirms Boost**. Tā palielina redzamību ar balsošanu un netērē uzpildes.

Pēc noklusējuma iespēja ir izslēgta. Ja to ieslēdz, **Cik laicīgi pirms Boost** nosaka balsošanas logu pirms parastā izmantošanas laika. Noklusējums ir 15 minūtes. Jābūt ieslēgtai automātiskai Boost izmantošanai, Boost jābūt pieejamam un attiecīgajai laika vērtībai jābūt lielākai par nulli.

Ja Boost derīgums beidzas 16:00, Boost laiks ir 1 stunda un iepriekšējais balsošanas laiks ir 15 minūtes, balsošana var tiekties uz 100 % no 14:45 līdz brīdim tieši pirms 15:00. Plkst. 15:00 pienāk Boost izmantošanas laiks.

Balsošanas pauze un tikai plānotā balsošana šo iepriekšējo balsošanu neaptur. Tikai manuāli, Tikai Boost režīms un balsošana tikai beigās ārpus tās loga joprojām var to aizliegt.

Šī iespēja neliek Boost gaidīt, līdz redzamība sasniedz 100 %. Darbības ar termiņu notiek pirms parastā balsošanas lēmuma. Neparasti liels ārkārtas iesniegšanas intervāls var izmantot Boost arī pirms parastā iepriekšējās balsošanas loga.

Pilna prioritāšu secība ar piemēriem ir lapā [Balsošana un tās laiki](LV-Voting-and-Timing).

## Aizsardzība neskaidras atbilstības gadījumā

**Saudzēt automātiski iesniegtos foto bez skaidras atbilstības** pēc noklusējuma ir ieslēgts. Tas attiecas uz automātiski izvēlēta foto atbilstību izaicinājuma tēmai, nevis neskaidru iesniegšanas rezultātu tīklā.

Lietotne var uzskatīt automātiski iesniegtu foto par iespējami neatbilstošu tēmai, ja attēla pārbaude tēmu neapstiprina. Ja šī pārbaude nesniedz atbildi, lietotne salīdzina arī foto aprakstošo vārdu nozīmi un tēmas tagus ar izaicinājuma tēmu. Tāpēc lietotne var uzskatīt foto par iespējami neatbilstošu arī tad, ja attēla pārbaude nav pieejama.

Manuāli iesniegtie un lietotāja izvēlētie foto ir izņēmumi.

Boost gadījumā šī aizsardzība var izlaist nepiespraustu ar atslēgu atbloķētā Boost mērķi ārpus ārkārtas loga. Šī pārbaude mērķi neizlaiž, ja tas ir piesprausts, izvēlēts rezervācijas atbrīvošanas brīdī, saņem Boost ar savu aktīvu termiņu vai atrodas izaicinājuma ārkārtas logā.

Šī aizsardzība neaptur katru Boost izmantošanu foto, kura atbilstība tēmai ir apšaubāma. Piespraude ir tieša foto izvēle, un termiņu izņēmumi joprojām var izmantot Boost. Gan pilnajā, gan lite būvē lietotne var uzskatīt foto par iespējami neatbilstošu tēmai, izmantojot pieejamās pārbaudes.

## Misijas un ārkārtas darbības

Iespēja **Izmantot Boost misijām** ir sadaļā **Uzstādījumi → Lietotnes uzstādījumi → Misijas**. **Ārkārtas iesniegšana** ir sadaļā **Foto → Automātiskā iesniegšana**. Pēc izmaiņām nospiediet **Saglabāt**. Konkrēta izaicinājuma ārkārtas ilgumu mainiet tā kartītes zobrata uzstādījumos.

Boost izmantošana misijām pēc noklusējuma ir izslēgta. Tā var agrāk izmantot jau pieejamu Boost aktīvai misijai. Tā netērē jaunu atslēgu. Automātiskai Boost izmantošanai jābūt ieslēgtai, un attiecīgā Boost veida laika vērtībai jābūt pozitīvai.

**Ārkārtas iesniegšana**, pēc noklusējuma 5 minūtes pirms izaicinājuma beigām, var izmantot pieejamu Boost arī tad, ja automātiskā Boost izmantošana ir izslēgta vai tās parastais laika nosacījums ir atspējots. Tā nerada nepieejamu Boost un neatceļ noteiktu mērķa piespraudi.

Lai izslēgtu šo ārkārtas izņēmumu, iestatiet ārkārtas iesniegšanu uz nulli. Lai vienā izaicinājumā apturētu visas automātiskās darbības, izmantojiet Tikai manuāli.

## Miegs un lietotnes aizvēršana datorā

**Boost pirms miega** pēc noklusējuma ir ieslēgts. Ja automātiskā balsošana darbojas, darbvirsmas lietotne mēģina agrāk izmantot pieejamu Boost, kura laiks pienāktu nākamo 30 minūšu laikā.

Tas ir mēģinājums, nevis garantija. Pieprasījums sacenšas ar datora aizmigšanu un savienojuma pārtrūkšanu. Neapstiprināta atbilde var nozīmēt, ka Boost izdevās izmantot, bet atbilde nepienāca. Pēc pamošanās pārbaudiet izaicinājumu.

Miega darbība izmanto esošu derīgu foto. Tā neiesniedz jaunu foto un negaida parasto laiku pirms Boost jaunam foto. Trūkstoša vai konfliktējoša Boost piespraude joprojām var apturēt izmantošanu.

Izslēdzot Boost pirms miega, izaicinājuma Boost saglabā parasto laiku. Tas neatceļ aizvēršanas brīdinājumu. Kamēr balsošana darbojas, lietotnes vai galvenā loga aizvēršana var brīdināt par Boost, kura laiks pienāk nākamo 60 minūšu laikā. Sistēmas izslēgšana, atjauninājuma uzstādīšana un daži citi aizvēršanas ceļi šo uzvedni neizmanto.

Šīs iespējas nenodrošina balsošanu datora miega laikā.

## Izmantojiet Boost pats

Atveriet izaicinājuma kartīti un atrodiet vajadzīgo iesniegto foto. Ja Boost ir pieejams, poga **🚀 Boost** pie šī foto to izmanto tagad, negaidot automātisko laiku. Foto, kuram jau ir Boost vai Turbo, šī poga netiek piedāvāta.

1. Pārbaudiet foto un izaicinājumā pieejamo Boost.
2. Pie šī foto nospiediet **🚀 Boost**.
3. Pirms atkārtota mēģinājuma izlasiet rezultātu kartītē.

Ja vispirms vajag atslēgu, kartītē izmantojiet **Atbloķēt** un pārbaudiet tēriņa apstiprinājumu. Tas iztērē atslēgu, bet vēl neizmanto Boost. Pēc veiksmīgas atbloķēšanas nospiediet Boost pie vajadzīgā foto.

Piemēram, otrā foto tūlītējai pastiprināšanai izmantojiet pogu pie otrā foto. Lai to rezervētu vēlākai automātiskai darbībai, izmantojiet **Piespraust Boost**. Gaidāmo darbību apskate un piespraudes saglabāšana Boost neizmanto.

Ja darbības rezultāts nav apstiprināts, pirms atkārtotas nospiešanas pārbaudiet izaicinājumu.

## Saistītās lapas

[Boost un Turbo uzstādījumi](LV-Settings-Boost-and-Turbo) · [Turbo](LV-Turbo) · [Foto un iesniegšana](LV-Photos-and-Submission) · [Valūtas darbības](LV-Currency-Actions) · [Misijas un balvas](LV-Missions-and-Rewards) · [Scenāriji](LV-Scenarios)
