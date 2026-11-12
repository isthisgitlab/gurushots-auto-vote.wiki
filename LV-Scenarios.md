# Scenāriji

[Home](Home) · [English](EN-Scenarios)

Scenārijs ir tavs plāns jau pievienotam izaicinājumam. Tajā apvienotas nosauktas fāzes, pagaidu uzstādījumi un sakārtoti noteikumi. To vari izveidot vizuāli, nerakstot JSON.

Lapa attiecas uz **1.15.8-beta.0**. Stabilajā **1.15.7** versijā darbība var atšķirties. Projekts ir neatkarīgs. Tas nav saistīts ar GuruShots, un GuruShots to neatbalsta un nesponsorē. Automatizācija var izraisīt konta ierobežošanu vai darbības apturēšanu. Izmanto vienu balsošanas instanci.

## Kā darbojas fāzes un noteikumi

Scenārijs sākas izvēlētajā fāzē. Katrai fāzei ir uzstādījumi un noteikumi. Fāzes uzstādījumi pārspēj visus citus slāņus, arī šim izaicinājumam manuāli norādītu vērtību. Aizejot no fāzes, tās vērtības vairs nav spēkā.

Fāze nedrīkst mainīt **Scenāriju** vai **Tikai manuāli**. Kopējus uzstādījumus, piemēram, valūtu rezerves vai paziņojumu slēdžus, fāzē norādīt nevar.

Izpildītājs izvēlas pirmo gatavo noteikumu saglabātajā secībā un izpilda darbības to secībā. Pēc noteikuma pabeigšanas tas pārbauda vēlreiz. Tādēļ vienā ciklā var izpildīties vairāki atšķirīgi noteikumi. Vienu noteikumu tajā pašā ciklā neizvēlas otrreiz. Atgriešanās jau apmeklētā fāzē atliek turpinājumu uz nākamo ciklu.

Scenārija soļi darbojas pirms parastās Turbo iegūšanas, automātiskās atslēgu un apmaiņu izmantošanas, termiņu darbībām un balsošanas. Parastā automatizācija turpinās pēc tam, izmantojot iegūtās fāzes uzstādījumus. Scenārija piešķiršana pati par sevi pārējās darbības neizslēdz.

Novērs nevēlamu pārklāšanos ar fāzes uzstādījumiem. Ja iesniegšanu un Boost jāvada scenārijam, izslēdz to parasto automatizāciju. Ja ārkārtas darbības traucētu plānam, uzstādi Ārkārtas iesniegšanu uz 0. Misiju iespējas paliek kopējas, tādēļ pārbaudi arī tās.

## Izveido un piešķir scenāriju

1. Atver **Uzstādījumi → Scenāriji → Jauns scenārijs**.
2. Paliec cilnē **Veidotājs**.
3. Ievadi **Nosaukumu**, neobligātu **Aprakstu** un **Sākas fāzē**.
4. Pievieno fāzes un nosauc tās.
5. Pievieno vajadzīgos **Uzstādījumus šajā fāzē**.
6. Pievieno noteikumus, nosacījumus un sakārtotas darbības.
7. Laukā **Simulēt izaicinājumam** izvēlies izaicinājumu un nospied **Simulēt**.
8. Izlabo kļūdas un nospied **Saglabāt scenāriju**.
9. Izaicinājuma uzstādījumos izvēlies to laukā **Scenārijs**.

Scenāriju bibliotēka tiek saglabāta atsevišķi no galvenās uzstādījumu formas. Saglabāts, bet nepiešķirts scenārijs neko nedara.

Kartītes kompasa rindā redzams scenārijs, fāze, nākamā pārbaude un pēdējā problēma. **Tikai manuāli** aptur scenārija soļus, nezaudējot progresu.

## Nosaukumi, lauki un ierobežojumi

**Nosaukums** identificē saglabāto scenāriju. Tas pieņem 1–60 rakstzīmes, sākas ar burtu vai ciparu un atļauj burtus, ciparus, atstarpes un `. _ - ' ( )`. Ārējās atstarpes tiek noņemtas. Rezervēti nosaukumi netiek pieņemti.

**Apraksts** nav obligāts. Tajā var būt līdz 500 rakstzīmēm. Tas paskaidro plānu, bet nemaina darbību.

Dokumenta formāta **version** ir 1. Tā ir scenārija formāta, nevis lietotnes versija.

**Fāzes nosaukums**, **Sākas fāzē**, darbības **Fāze** un **Atmiņas vieta** izmanto identifikatorus. Sāc ar ASCII burtu, pēc tam izmanto burtus, ciparus, `_` vai `-`, kopā līdz 32 rakstzīmēm. Piemēri: `buildup`, `finalDay`, `held`.

**Noteikuma nosaukums** ir attēlojams apzīmējums līdz 60 rakstzīmēm. Noteikumam ir arī iekšējs `id`, kas scenārijā nedrīkst atkārtoties. Vajadzības gadījumā pārbaudītājs to piešķir. Rediģējot plānu ar saglabātu progresu, saglabā identifikatorus.

Ja fāzē norādi `exposure`, norādi arī `exposureTarget`. Ja norādi `finalWindowExposure`, norādi arī `finalWindowExposureTarget`. Nevienu no šiem pāriem nedrīkst norādīt daļēji.

JSON laukā `id` atļautas 1–40 ASCII rakstzīmes: burti, cipari, `_` un `-`. Aprakstā, noteikuma nosaukumā un paziņojumā nedrīkst būt rindas pārtraukumu vai vadības rakstzīmju. Ilgumu norādi veselās sekundēs, sākot no 0, vai tekstā ar veselām ilguma daļām. Atļautās vienības ir `d`, `h`, `m` un `s`. Vajag vismaz vienu fāzi un vismaz vienu darbību katrā noteikumā. Nezināmus JSON laukus pārbaudītājs noraida.

Atļauti 50 saglabāti scenāriji, 20 fāzes scenārijā, 30 noteikumi fāzē, 20 nosacījumi sarakstā, 10 darbības noteikumā un četri nosacījumu ligzdošanas līmeņi. Importa teksts nedrīkst pārsniegt 256 KiB.

Ilgumus vari norādīt sekundēs vai, piemēram, kā `90m`, `6h`, `5d` un `1d 6h`, līdz 60 dienām. Pulksteņa laiki ir 24 stundu formātā `HH:MM`.

Diapazonam jānorāda **Vismaz**, **Ne vairāk kā** vai abi. Minimums nedrīkst pārsniegt maksimumu. Robežas ir iekļautas. Laikam līdz beigām vismaz viena un ne vairāk kā divas dienas nozīmē posmu no divām līdz vienai dienai pirms beigām.

## Nosaki atkārtošanos

| Izpilda | Identifikators | Nozīme |
|---|---|---|
| Katrā palaišanā, kamēr nosacījumi izpildās | `always` | Var darboties katrā ciklā. Tas ir noklusējums. |
| Tikai vienreiz | `once` | Vienreiz šī izaicinājuma scenārija progresā, līdz atiestatīšanai. |
| Vienreiz katras fāzes sākumā | `oncePerPhase` | Var atkārtoties pēc aiziešanas un atkārtotas ieiešanas fāzē. |
| Vienreiz dienā | `oncePerDay` | Vienreiz kalendāra dienā lietotnes laika joslā. |

Vienreiz dienā nenozīmē ieplānotu izpildi pusnaktī. Nosacījumiem joprojām jāizpildās ciklā, kas patiešām darbojas.

Noteikums bez nosacījumiem vienmēr ir gatavs, ja atkārtošanās ierobežojums to atļauj. Tēriņu noteikumiem pievieno skaidrus nosacījumus un piemērotu atkārtošanos.

## Visi nosacījumu veidi

Noteikuma augšējā līmeņa nosacījumiem jāizpildās visiem. **Salīdzinājums** piedāvā `<`, `<=`, `=`, `!=`, `>=` un `>`. Laukā **Vērtība** norādi skaitli.

| Veidotāja nosacījums | Identifikators | Lauki un piemērs |
|---|---|---|
| Diennakts laiks | `dailyWindow` | **No**, **Līdz** lietotnes laika joslā. 22:00–06:00 šķērso pusnakti. Laiki nedrīkst būt vienādi. |
| Laiks līdz beigām | `beforeEnd` | Neobligāts minimālais un maksimālais ilgums. Maksimums `1d` izvēlas pēdējo dienu. |
| Laiks kopš sākuma | `afterStart` | Neobligāts minimālais un maksimālais pagājušais ilgums. Minimums `3d` liek gaidīt trīs dienas. |
| Laiks šajā fāzē | `inPhaseFor` | Neobligāts ilguma minimums un maksimums kopš ieiešanas fāzē. Minimums `4m` dod četru minūšu gaidīšanu. |
| Pagājusī izaicinājuma daļa (%) | `elapsedPercent` | Minimums un maksimums 0–100 %. Minimums 75 izvēlas pēdējo ceturtdaļu. |
| Iesniegumu skaits | `entries` | Salīdzina pašreizējo skaitu. Pirms iesniegšanas vari prasīt `< 3`. |
| Brīvās iesniegumu vietas | `freeSlots` | Salīdzina brīvās vietas. Pirms jauna foto prasi `> 0`. |
| Redzamība (%) | `exposure` | Salīdzina pašreizējo redzamību. Pirms uzpildes vari prasīt `< 50`. |
| Mana vieta izaicinājumā | `challengeRank` | Salīdzina vietu izaicinājumā. Mazāks pozitīvs skaitlis ir labāks. |
| Manas balsis izaicinājumā | `challengeVotes` | Salīdzina kopējo balsu skaitu izaicinājumā. |
| Boost stāvoklis | `boostState` | Laukā **Jebkurš no** izvēlies vienu vai vairākus stāvokļus. |
| Turbo stāvoklis | `turboState` | Laukā **Jebkurš no** izvēlies vienu vai vairākus stāvokļus. |
| Mans atlikums | `balance` | Izvēlies atslēgas, apmaiņas, uzpildes vai monētas un salīdzini atlikumu. Tas neaizstāj tēriņu pārbaudes. |
| Ir atcerēts foto | `memorySet` | Norādi atmiņas vietu. Nosacījums ir patiess, ja tajā glabājas foto. Tas nepierāda dalību izaicinājumā. |
| Viens no maniem iesniegumiem | `entry` | Izvēlies iesniegumu, mērījumu, salīdzinājumu un vērtību. Ātruma laukiem vari norādīt mērīšanas periodu. |
| Visi šie | `all` | Jāizpildās visiem iekšējiem nosacījumiem. |
| Jebkurš no šiem | `any` | Jāizpildās vismaz vienam iekšējam nosacījumam. |
| Ne šis | `not` | Apgriež viena iekšējā nosacījuma rezultātu. |

Boost stāvokļi ir `LOCKED` — bloķēts, `MISSED` — nokavēts, `AVAILABLE` — pieejams, `AVAILABLE_KEY` — atbloķēts ar atslēgu, `USED` — izmantots un `UNAVAILABLE` — nav pieejams.

Turbo stāvokļi ir `FREE` — var spēlēt bez maksas, `IN_PROGRESS` — spēle notiek, `TIMER` — gaida laika atskaiti, `WON` — iegūts, `LOCKED` — bloķēts un `USED` — izmantots.

Iesnieguma mērījumi:

- `votes`: foto balsis;
- `rank`: foto vieta;
- `votesPerHour`: izmērītais balsu pieaugums stundā;
- `speedRatio`: ātrums pret pārējo izmērāmo iesniegumu ātruma mediānu;
- `boosted`: vai foto ir Boost;
- `turbo`: vai foto ir Turbo;
- `boosting`: vai Boost darbojas tieši tagad.

Loģiskajiem laukiem izmanto jā/nē un tikai `=` vai `!=`. Skaitliskajiem laukiem norādi skaitli. **Mērīšanas periods** attiecas tikai uz balsīm stundā un ātruma attiecību. Noklusējums ir viena stunda.

Ātruma mērījumiem vajag vismaz desmit minūšu vēsturi. Attiecībai vajag arī citu izmērāmu iesniegumu. Trūkstošu mērījumu neuzskata par nulli tikai tāpēc, lai nosacījums izpildītos.

Piemēram, ātruma attiecība `>= 2` nozīmē vismaz divreiz lielāku ātrumu par salīdzinājuma ātrumu. Tā nav beigu vietas prognoze.

## Visi iesniegumu atlasītāji

**Kurš iesniegums** izvēlas mērķi izaicinājumā, nevis norāda bibliotēkas foto.

| Atlasītājs | Identifikators | Lauki |
|---|---|---|
| Iesniegums vietā | `slot` | **Vieta** 1–4. Vērtība 0 jeb pēdējā izvēlas pēdējo iesniegumu. |
| Visvairāk balsu | `mostVotes` | Iesniegums ar visvairāk balsīm. |
| Vismazāk balsu | `fewestVotes` | Iesniegums ar vismazāk balsīm. |
| Labākā vieta | `bestRank` | Labāk ierindotais iesniegums. |
| Sliktākā vieta | `worstRank` | Sliktāk ierindotais iesniegums. |
| Ar Boost | `boosted` | Iesniegums ar Boost. |
| Ar Turbo | `turbo` | Iesniegums ar Turbo. |
| Atcerētais foto | `memory` | **Atmiņas vieta**, kuras foto pašlaik jābūt iesniegtam. |
| Ātrākais (balsis stundā) | `fastest` | Neobligāts mērīšanas periods, pēc noklusējuma viena stunda. |

Salīdzinošie atlasītāji un Ātrākais piedāvā izlaist iesniegumus ar Boost vai Turbo. Pēc noklusējuma šī izvēle ir izslēgta. Scenārijs atsakās apmainīt Guru izvēlētu mērķi tikai tad, ja atlasītājam ieslēgta foto ar Boost vai Turbo izlaišana. Atlasei pēc vietas vai atmiņas šīs iespējas nav.

Ja vairākiem iesniegumiem atlases rezultāts ir vienāds, atlasītājs izvēlas pirmo sarakstā. Labākās un sliktākās vietas atlase izlaiž iesniegumus bez pozitīvas vietas. Ja pārējie izmērāmie iesniegumi negūst balsis, bet izvēlētais foto tās gūst, tā ātruma attiecība pārsniedz jebkuru galīgu robežu. Ja negūst balsis arī izvēlētais foto, attiecība ir 0.

Atlasītājs var neko neatrast. Trūkstoša atcerētā foto vietā netiek patvaļīgi izvēlēts cits iesniegums.

## Visas darbības un to lauki

| Darbība | Identifikators | Ko norādīt un ko tā dara |
|---|---|---|
| Iesniegt foto (jauns iesniegums) | `enterPhoto` | **Foto**: vislabāk atbilstošais vai atcerētais. Neobligāti **Atcerēties kā** saglabā iesniegtā foto identitāti. Vajag brīvu vietu. |
| Apmainīt iesniegumu | `swap` | **Kurš iesniegums**, **Ielikt vietā** labāko vai atcerēto foto. Neobligāti atceras izņemto un ielikto foto. Tērē apmaiņu. |
| Izmantot Boost iesniegumam | `boost` | **Kurš iesniegums** saņem pieejamo Boost. Atslēgu neizmanto. |
| Izmantot Turbo iesniegumam | `turbo` | **Kurš iesniegums** saņem iegūto Turbo. Iegūšanas spēli nespēlē. |
| Atbloķēt Boost ar atslēgu | `unlockBoost` | Papildu lauku nav. Tērē atslēgu, ja tas atļauts. |
| Uzpildīt redzamību (tērē uzpildi) | `fillExposure` | Papildu lauku nav. Tērē uzpildi redzamībai. Foto neiesniedz. |
| Balsot līdz redzamībai | `vote` | **Līdz redzamībai (%)**, vesels skaitlis 1–100. Ja balsošana nav pieejama, tā var beigties agrāk. |
| Atcerēties iesnieguma foto | `remember` | **Atmiņas vieta** un **Kurš iesniegums**. Saglabā foto identitāti. |
| Aizmirst atcerēto foto | `forget` | Notīra norādīto **Atmiņas vietu**. Foto no izaicinājuma neizņem. |
| Pāriet uz fāzi | `goto` | Esošas **Fāzes** nosaukums. Sāk darboties tās uzstādījumi. |
| Sūtīt man paziņojumu | `notify` | Netukša **Ziņa** līdz 120 rakstzīmēm. Rādīšana atkarīga no platformas un paziņojumu uzstādījumiem. |

Darbību pāriet uz fāzi novieto pēdējo. Fāze mainās tikai pēc visa noteikuma pabeigšanas. Ja vēlāka darbība pārtrauc noteikumu, atsākšana neatjauno agrāko gaidāmo fāzes maiņu.

Scenārija darbības, kas norāda atcerētu foto, izmanto šo foto tieši. Uzstādījums **Iesniegt tikai izvēlētos foto** šo izvēli neierobežo.

Atmiņa glabā identitāti, nevis foto kopiju vai rezervāciju. Foto vēlāk var kļūt nederīgs. Plānā izmantotai atmiņas vietai kaut kur tajā pašā plānā jābūt darbībai, kas tajā ieraksta.

Apmaiņa nepārnes balsis, Boost, Turbo vai Guru izvēli uz ienākošo foto. Tie paliek pie sākotnējā foto.

Darbību secību maini ar **Uz augšu** un **Uz leju**. Piemēram, vispirms atceries vai apmaini foto un tikai pēc tam mēģini darboties ar iegūto mērķi.

## Tēriņu limiti un parastā automatizācija

**Tēriņu limiti** ļauj atsevišķi norādīt apmaiņas, atslēgas un uzpildes. Tukšs lauks nozīmē, ka scenārijam sava limita nav. Katrs pieņem veselu skaitli 0–100 000. Nulle neatļauj nevienu attiecīgās valūtas tēriņu.

Limiti attiecas uz šī izaicinājuma scenārija progresu. Tie nav visa konta budžeti. Atiestatīšana sāk skaitīšanu no jauna. Darbojas arī kopējās valūtu rezerves.

Boost un Turbo izmanto izaicinājuma iespējas, bet tiem nav atsevišķu šo valūtu limitu lauku. Importa priekšskatījumā apskati katru Boost, Turbo, apmaiņas, atslēgas un uzpildes darbību.

Automātiskā Boost izslēgšana aptur parasto automātisko Boost. Tā neatceļ skaidri norādītu scenārija Boost darbību. Arī parastā automatizācijas slēdža ieslēgšana pati neizveido scenārija darbību: vajag gatavu noteikumu.

## Piemērs: rīta iesniegumi un Boost pēdējā dienā

Piemērs paredzēts jau pievienotam vairāku dienu izaicinājumam ar līdz četrām foto vietām. Tas netērē atslēgas, apmaiņas vai uzpildes.

1. Izveido scenāriju `Daily entries`.
2. Pievieno fāzes `buildup`, `finalDay` un `done`. Sāc fāzē `buildup`.
3. Visus trīs tēriņu limitus uzstādi uz 0.
4. Katrā fāzē izslēdz parasto automātisko iesniegšanu, Boost un Turbo izmantošanu, atslēgas, apmaiņas un redzamības uzpildes. Ārkārtas iesniegšanu uzstādi uz 0.
5. Fāzē `buildup` vispirms pievieno noteikumu “Pēdējā diena” ar izpildi Tikai vienreiz.
6. Norādi laiku līdz beigām ne vairāk kā `1d`. Darbība: pāriet uz `finalDay`.
7. Kā otro pievieno noteikumu “Rīta foto” ar izpildi Vienreiz dienā.
8. Norādi diennakts laiku 07:00–09:00, laiku līdz beigām ne vairāk kā `5d` un brīvās vietas `> 0`.
9. Pievieno jauna foto iesniegšanu, izvēloties vislabāk atbilstošo foto.
10. Fāzē `finalDay` pievieno vienreizēju noteikumu, kas prasa pieejamu vai ar atslēgu atbloķētu Boost.
11. Pievieno Boost labāk ierindotajam iesniegumam un pāreju uz `done`.
12. Simulē, saglabā un piešķir scenāriju izaicinājumam.

Pēdējās dienas pāreja ir virs rīta noteikuma, tādēļ tā saņem priekšroku, ja gatavi abi. Izpildītājs tajā pašā ciklā var pārbaudīt arī jaunās fāzes noteikumu.

Atslēga netiek tērēta, lai radītu pieejamu Boost. Ja tas nekļūst pieejams, noteikums gaida. Parastā balsošana seko mantotajiem balsošanas uzstādījumiem. Kopējās misiju iespējas joprojām var mainīt parasto darbību.

Plāns negarantē Boost pēdējā dienā. Var trūkt derīga mērķa, lietotne var būt bezsaistē vai Boost var nebūt pieejams.

## Piemērs: atceries foto un vēlāk atgriez to

Piemērs rāda atmiņu un divas apmaiņas, kas tērē resursus. Tas nav solījums par priekšrocību sacensībā.

1. Izveido `Remember and return` ar fāzēm `explore`, `holding` un `done`. Sāc fāzē `explore`.
2. Apmaiņu limitu uzstādi uz 2, atslēgu un uzpilžu limitus uz 0.
3. Visās fāzēs izslēdz parasto automātisko iesniegšanu, apmaiņu, Boost un Turbo izmantošanu. Ārkārtas iesniegšanu uzstādi uz 0.
4. Fāzē `explore` pievieno noteikumu ar izpildi Tikai vienreiz.
5. Prasi vismaz `3d` kopš sākuma, vismaz `1d` līdz beigām un apmaiņu atlikumu `>= 3`.
6. Pievieno apmaiņu. Izvēlies Visvairāk balsu un ieslēdz foto ar Boost vai Turbo izlaišanu.
7. Vietā liec vislabāk atbilstošo foto. Izņemto atceries kā `held`, bet ielikto kā `replacement`.
8. Pievieno pāreju uz `holding`.
9. Fāzē `holding` pievieno vienreizēju noteikumu: līdz beigām ne vairāk kā `1d` un atmiņas vietā `held` ir foto.
10. Apmaini atcerēto `replacement` foto pret atcerēto `held` foto.
11. Pievieno pāreju uz `done`.
12. Kopējo apmaiņu rezervi uzstādi uz 1. Pirms saglabāšanas un piešķiršanas simulē plānu.

Sākuma atlikums trīs ļauj veikt divas apmaiņas un paturēt vienu. Citi tēriņi līdz otrajai darbībai var mainīt atlikumu. Arī atcerētais sākotnējais foto var kļūt nepieejams. Tādēļ atgriešana nav garantēta.

Pirmās apmaiņas atmiņas atšķir izņemto foto no pagaidu aizvietotāja. Vien ar atmiņas esamības pārbaudi nepietiek, lai pierādītu to pašreizējo izmantojamību.

## Veidnes, imports un eksports

Izvēlies sākšanu no veidnes, norādi piemēru un pievieno kopiju. Bibliotēkā ir:

- `exhibitionDoubleDip`: vairāku fāžu izstādes piemērs ar atcerētiem foto;
- `eveningBoost`: Boost vakara logā pirms pēdējās dienas;
- `morningSwap`: vājāka foto ikrīta apmaiņa pēc trim dienām;
- `topTenTurbo`: iegūta Turbo izmantošana pēc iekļūšanas pirmajā desmitniekā.

Veidnes ir rediģējami piemēri. Tās nedarbojas, līdz ir nokopētas, saglabātas un piešķirtas.

Imports pārbauda dokumentu un rāda fāzes, tēriņu darbības un limitus. Pirms apstiprināšanas apskati tos. Tukšs, pārāk liels, bojāts vai nederīgs dokuments tiek atteikts.

Eksports sagatavo kopīgojamu scenārija tekstu. Kontam piederīgie izvēlētie foto netiek iekļauti. Izlasi paziņojumu par izlaistajiem uzstādījumiem un pēc importa sagatavo savus foto. Nekad nepievieno plānam akreditācijas datus, savienošanas saites vai privātus konta datus.

Pārdēvēšana maina saglabāto nosaukumu. Dzēšana noņem scenāriju. Ja izaicinājums atsaucas uz trūkstošu scenāriju, lietotne tā vietā neizdomā citu plānu.

## Priekšskatījums, kļūmes un atiestatīšana

Simulācija pieņem nesaglabātus veidotāja labojumus un veido laika gaitu līdz beigām. Tā pieņem, ka darbības izdodas un balsis un vietas paliek pašlaik nolasītās. Tā netērē resursus un neprognozē nākotnes balsis, atbilstību, tīkla atbildes vai reālu izdošanos.

Lietotne pārbauda pašreizējos izaicinājuma datus foto iesniegšanai, apmaiņai, Boost un Turbo izmantošanai un valūtas tēriņiem. Tā nepārbauda noteikuma sākotnējos nosacījumus pirms katras darbības. Pēc pārtraukuma noteikums turpinās no nepabeigtās darbības. Tas var turpināties arī pēc sākotnējā laika loga beigām.

Ja pirmā darbība nav iespējama, noteikums apstājas. Vēlākā ciklā lietotne var pārbaudīt tā nosacījumus vēlreiz. Ja agrāka darbība jau ir pabeigta, lietotne var izlaist neiespējamo darbību un turpināt noteikumu. Piemēram, pēc foto atcerēšanās neizdevusies Boost mērķa atlase var netraucēt pārejai uz citu fāzi. Pieprasījuma kļūme vai nenolasāmi dati aptur noteikumu, lai to turpinātu vēlāk.

Pirms apmaiņas, atslēgas vai uzpildes tēriņa lietotne saglabā gaidāmās darbības ierakstu. Ja tā nevar saglabāt ierakstu, tā netērē. Nezināmu tēriņu tā ieskaita scenārija limitā un vēlāk pārbauda izaicinājumu, nevis atkārto tēriņu. Ja dati joprojām nav nolasāmi, pārbaude gaida. Ja nolasāmi dati neapstiprina tēriņu, noteikums beidzas bez atlikušajām darbībām. Režīmā `always` noteikums gaida atkārtotu ieiešanu fāzē vai progresa atiestatīšanu. Citi atkārtošanās režīmi saglabā savus ierobežojumus.

Ja progress ir bojāts vai noņemta aktīvā fāze vai nepabeigtais noteikums, scenārijs apstājas, nevis sākas no jauna. Izlabo plānu vai apskati atiestatīšanas brīdinājumu. Ja atiestatīšanas stāvokli nevar saglabāt, atiestatīšana nav notikusi.

Scenārija atiestatīšana notīra progresu un tēriņu skaitītājus. Pabeigtie noteikumi var kļūt gatavi vēlreiz. Var atkārtoties arī tēriņš ar neskaidru iznākumu. Visu izaicinājumu atiestatīšana skar visus to plānus.

Parastā Android būvē scenārijus izpilda fona pakalpojums. Neizdevusies progresa ielāde lietotnes logā nepierāda bojājumu. Pirms atiestatīšanas atver lietotni no jauna vai ļauj atkārtot ielādi. Ja pakalpojums nevar nolasīt progresu, tas aptur plānus un mēģina vēlākos ciklos.

Komandas `scenario-template` un `export-scenario` pārraksta norādītu esošu failu bez papildu apstiprinājuma. Izmanto jaunu faila nosaukumu, ja iepriekšējais saturs jāsaglabā.

## CLI uzziņa

```text
gurucli list-scenarios
gurucli scenario-template <template-id> [file]
gurucli import-scenario <file> [--overwrite] [--yes]
gurucli export-scenario "<name>" [file]
gurucli rename-scenario "<old>" "<new>"
gurucli delete-scenario "<name>"
gurucli scenario-status --challenge=<id>
gurucli scenario-dry-run --challenge=<id>
gurucli scenario-simulate --challenge=<id>
gurucli scenario-reset --challenge=<id>
gurucli scenario-reset --all
gurucli scenario-vocabulary
gurucli set-setting scenario "<name>" --challenge=<id>
```

Kvadrātiekavas apzīmē neobligātus argumentus. Pašas iekavas neraksti. Statuss, vārdnīca, sausā pārbaude un simulācija netērē resursus. Imports, pārdēvēšana, dzēšana, piešķiršana un atiestatīšana maina saglabāto konfigurāciju vai progresu. Eksports un veidnes izvade var rakstīt failus.

## Saistītās lapas

[Izaicinājumu noteikumi un profili](LV-Challenge-Rules-and-Profiles) · [Valūtu darbības](LV-Currency-Actions) · [Foto izvēle un iesniegšana](LV-Photos-and-Submission) · [CLI](LV-CLI)
