# Valūtu, misiju un paziņojumu uzstādījumi

[Home](Home) · [English](EN-Settings-Currency-Missions-and-Notifications)

Šie uzstādījumi vada automātiskos valūtu tēriņus, palīdzību misijām, balvu saņemšanu un atgādinājumus. Noklusējumi attiecas uz **1.15.8-beta.0**. Stabilajā **1.15.7** versijā darbība var atšķirties.

Projekts ir neatkarīgs. Tas nav saistīts ar GuruShots, un GuruShots to neatbalsta un nesponsorē. Automatizācija var izraisīt konta ierobežošanu vai darbības apturēšanu. Darbini vienu balsošanas instanci.

## Vajadzīgo vadīklu atvēršana

Automātiskajiem tēriņiem un rezervēm atver **Uzstādījumi → Pamata → Atslēgas, apmaiņas un uzpildes**. Misijām, balvām un atgādinājumiem atver **Uzstādījumi → Lietotnes uzstādījumi** un atrodi **Misijas**, **Balvas** vai **Paziņojumi**. Tās ir grupas šajā sadaļā, nevis atsevišķas cilnes. Maini vadīklas un nospied **Saglabāt**. Automātiskam darbam galvenajā ekrānā nospied **Sākt automātisko balsošanu**.

## Tvērums un kopīgie laika noteikumi

Valūtu automatizācijai ir kopējie noklusējumi un atsevišķas vērtības noteikumos, profilos un izaicinājumos. Atļautajiem uzstādījumiem vispirms darbojas aktīvās scenārija fāzes vērtības.

Rezerves, visas misiju iespējas, balvu saņemšana un paziņojumi ir kopēji. Scenārija fāze tiem nevar norādīt atšķirīgu vērtību.

Slēdžus ieslēdz vai izslēdz. Automātiskās atslēgas, apmaiņas un redzamības uzpildes pēc noklusējuma ir izslēgtas.

Valūtu laika nosacījumiem jāizpildās visiem. Ilgums 0 vai pagājušie procenti 0 noņem attiecīgo nosacījumu. Ja visi trīs ir 0, laiks papildu ierobežojumu nerada.

Gaidīšanu pēc sākuma un pirms beigām ievadi stundu un minūšu laukos. Izmanto veselus skaitļus, minūtes no 0 līdz 59 un kopējo ilgumu ne vairāk par 720 stundām. Abi lauki uz nulles noņem šo nosacījumu. Procentu laukos izmanto veselus skaitļus no 0 līdz 99. Trūkstoša vajadzīgā laika informācija neatļauj tērēt.

Piemēram, izvēlies 11 stundas un 0 minūtes pēc sākuma, 7 stundas un 0 minūtes pirms beigām un 50 pagājušajiem procentiem. Jāizpildās visiem trim: pagājušas vismaz 11 stundas, atlikušas ne vairāk kā septiņas stundas un pagājusi vismaz puse ilguma. Automātiskā pievienošanās savukārt izmanto pirmo aktīvo laika izvēli.

## Automātiskās atslēgas uzstādījumi

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/currency.png)

| Uzstādījums | Noklusējums un robežas | Skaidrojums un piemērs |
|---|---|---|
| Automātiski izmantot atslēgu | Izslēgts; slēdzis | Ar atslēgu atbloķē piedāvātu bloķētu vai nokavētu Boost. Ieslēdz tikai tur, kur tas ir atslēgas vērts. Boost vēl netiek izmantots. |
| Atslēga: pēc laika no sākuma | 0 stundas un 0 minūtes; veselas stundas un minūtes, kopā līdz 720 stundām. | Izvēlies 11 stundas un 0 minūtes: tas gaida 11 stundas pēc sākuma. Abi lauki uz nulles noņem nosacījumu. |
| Atslēga: pēdējā laikā līdz beigām | 0 stundas un 0 minūtes; veselas stundas un minūtes, kopā līdz 720 stundām. | Izvēlies 7 stundas un 0 minūtes: tas atļauj atbloķēšanu pēdējās septiņās stundās. Abi lauki uz nulles noņem nosacījumu. |
| Atslēga: pēc % no izaicinājuma | 0; 0–99 % | `75` gaida trīs ceturtdaļas ilguma. `0` atceļ ierobežojumu. |

Automātiskai atbloķēšanai vajag nolasāmu atlikumu virs atslēgu rezerves un izaicinājumu, kas pašlaik piedāvā darbību.

Pēc atbloķēšanas parasto izmantošanu nosaka automātiskais Boost un ar atslēgu atbloķētā Boost laiks. Laiks 0 izslēdz šo izmantošanas ceļu, pat ja atslēgas noteikums vēl var atbloķēt.

## Automātiskās apmaiņas uzstādījumi

| Uzstādījums | Noklusējums un robežas | Skaidrojums un piemērs |
|---|---|---|
| Automātiski apmainīt foto | Izslēgts; slēdzis | Tērē apmaiņu, lai aizstātu iesniegumu ar atbilstošu foto. Ieslēdz konkrētam izaicinājumam vai profilam. |
| Apmaiņa: pēc laika no sākuma | 0 stundas un 0 minūtes; veselas stundas un minūtes, kopā līdz 720 stundām. | Izvēlies 72 stundas un 0 minūtes: tas gaida trīs dienas pēc sākuma. Abi lauki uz nulles noņem nosacījumu. |
| Apmaiņa: pēdējā laikā līdz beigām | 0 stundas un 0 minūtes; veselas stundas un minūtes, kopā līdz 720 stundām. | Izvēlies 24 stundas un 0 minūtes: tas atļauj apmaiņu pēdējā dienā. Abi lauki uz nulles noņem nosacījumu. |
| Apmaiņa: pēc % no izaicinājuma | 0; 0–99 % | `80` gaida 80 % ilguma. `0` atceļ ierobežojumu. |
| Apmaināmais foto | 0; vesels skaitlis 0–4 | 1–4 izvēlas vietu. `0` nozīmē pēdējo iesniegumu. Aizsargātu foto gadījumā atlase var meklēt atpakaļ citu derīgu iesniegumu. |
| Apmainīt foto ar vismazāk balsīm | Izslēgts; slēdzis | Ignorē vietas izvēli un ņem derīgo foto ar vismazāk balsīm. Noder, ja vājākais nav vienmēr pēdējais. |
| Atļaut apmainīt foto ar Boost, Turbo vai Guru izvēli | Izslēgts; slēdzis | Atļauj aizsargātu iesniegumu un attiecīgu piesprausto mērķu aizstāšanu. Atstāj izslēgtu, lai neizņemtu foto ar izmantotu iespēju. Guru izvēles aizsardzība ir atkarīga no nolasāmiem datiem. |
| Apmainīt tikai zem balsu skaita | 0; vesels skaitlis 0–1 000 000 balsu | Stingra robeža. `100` atļauj mazāk par 100 balsīm. `0` noņem balsu nosacījumu. |
| Maks. apmaiņu šajā izaicinājumā | 1; vesels skaitlis 1–10 apmaiņas | Aptur parasto automātisko apmaiņu pie šī skaita. `2` atļauj divas uzskaitītas apmaiņas. Nulle nav izslēgšanas vērtība: izslēdz galveno slēdzi. |

Ja pieejama servera apmaiņu vēsture, limits izmanto to, ieskaitot manuālās apmaiņas. Ja vēstures nav, vietējā uzskaite aptver tikai parastās automātiskās apmaiņas. Manuālās un scenāriju apmaiņas tajā neietilpst. Neskaidra automātiska apmaiņa paliek uzskaitīta.

Ienākošais foto tiek izvēlēts pirms tēriņa. Izvēlēto foto priekšroka darbojas. Ja atļauti tikai izvēlētie un nav derīga aizvietotāja, apmaiņa nenotiek. Parastā automātiskā apmaiņa neatgriež iepriekš izņemtu foto.

Balsis, Boost, Turbo un Guru izvēle paliek pie sākotnējā foto. Atgriešana prasa vēl vienu apmaiņu un pašreizēju atbilstību.

## Automātiskās redzamības uzpildes uzstādījumi

Laukā **Uzpildīt, ja redzamība zem** ievadi veselus procentus. Pēc slēdža, sliekšņa, laika un maksimuma izvēles nospied **Saglabāt**.

| Uzstādījums | Noklusējums un robežas | Skaidrojums un piemērs |
|---|---|---|
| Automātiski izmantot uzpildi | Izslēgts; slēdzis | Tērē uzpildi tikai tad, ja zemu redzamību nevar pietiekami atgūt ar balsošanu. Noder izsmeltam Flash balsojamo foto kopumam. |
| Uzpildīt, ja redzamība zem | 50; 1–100 % | Redzamībai jābūt stingri zem sliekšņa, un balsošana nedrīkst spēt to sasniegt. `50` neiedarbojas pie precīzi 50 %. |
| Uzpilde: pēc laika no sākuma | 0 stundas un 0 minūtes; veselas stundas un minūtes, kopā līdz 720 stundām. | Izvēlies 1 stundu un 0 minūtes: tas gaida stundu pēc sākuma. Abi lauki uz nulles noņem nosacījumu. |
| Uzpilde: pēdējā laikā līdz beigām | 0 stundas un 0 minūtes; veselas stundas un minūtes, kopā līdz 720 stundām. | Izvēlies 0 stundas un 30 minūtes: tas atļauj uzpildi pēdējā pusstundā. Abi lauki uz nulles noņem nosacījumu. |
| Uzpilde: pēc % no izaicinājuma | 0; 0–99 % | `90` ierobežo ar pēdējo desmitdaļu. `0` noņem nosacījumu. |
| Maks. automātisko uzpilžu šajā izaicinājumā | 1; vesels skaitlis 1–10 uzpildes | Ierobežo parastās automātiskās uzpildes. `2` atļauj divas. Tēriņu izslēgšanai izmanto galveno slēdzi. |

Uzpilde palielina redzamību līdz 100 %, nevis tikai līdz slieksnim. Slieksnis nosaka, kad tēriņš ir pamatots.

Ja redzamība ir 40 % un balsošana var sasniegt 60 %, pie 50 % sliekšņa uzpilde netiek tērēta. Ja nolasāmi dati rāda, ka sasniedzami tikai 45 %, tā var atbilst. Nenolasāmi balsošanas dati šādu secinājumu neatļauj.

Limits neietver manuālās, misiju vai scenāriju uzpildes. Parasta automātiska uzpilde bez izmantojamas atbildes paliek uzskaitīta. Nenolasāma vajadzīgā uzskaite aptur turpmāko automātisko uzpildīšanu.

Android ierīcē šīs uzpildes veic fona pakalpojums, kamēr automātiskā balsošana ir ieslēgta.

## Kopējās valūtu rezerves

| Uzstādījums | Noklusējums un robežas | Piemērs |
|---|---|---|
| Paturēt vismaz (atslēgas) | 0; vesels skaitlis 0–1 000 atslēgu | Norādi 2, lai pēc automātiska tēriņa paliktu vismaz divas atslēgas. |
| Paturēt vismaz (apmaiņas) | 0; vesels skaitlis 0–1 000 apmaiņu | Norādi 5, lai piecas paturētu manuāliem lēmumiem. |
| Paturēt vismaz (uzpildes) | 0; vesels skaitlis 0–1 000 uzpilžu | Norādi 3, lai automātiskās un misiju uzpildes apstātos pie atlikuma trīs. |

Nulle nozīmē, ka rezerves nav. Automātiskam tēriņam vajag nolasāmu atlikumu, kas pēc darbības nav zem rezerves. Arī scenāriji ievēro šīs rezerves.

Tiešas manuālās darbības izaicinājumu kartītēs var tērēt zem rezervēm. Rezerves neaizliedz visas konta darbības un neierobežo maksas pievienošanās monētas. Pirms apstiprināšanas pārbaudi redzamās izmaksas.

## Misiju uzstādījumi

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/missions.png)

Atver **Uzstādījumi → Lietotnes uzstādījumi → Misijas**. Visi pieci slēdži ir kopēji un pēc noklusējuma izslēgti. Ieslēdz vajadzīgo palīdzību, nospied **Saglabāt** un, ja balsošana apturēta, **Sākt automātisko balsošanu**. Pilns agrākas pievienošanās piemērs ir [misiju ceļvedī](LV-Missions-and-Rewards).

| Uzstādījums | Darbība, atkarība un piemērs |
|---|---|
| Taupīt Turbo misijām | Atliek iegūstamu Turbo līdz attiecīgai misijai vai vienai stundai pirms uzstādītā izmantošanas laika. Vajag automātisko Turbo iegūšanu. Noder, ja agrīna iegūšana neatstāj iespējas misijām. Iesākta spēle tiek pabeigta uzreiz. |
| Pievienoties nekavējoties misiju laikā | Pievienošanās vai Turbo iegūšanas misijā ļauj agrāk pievienoties piemērotiem atvērtiem izaicinājumiem, kuriem atļauta automātiskā pievienošanās. Izaicinājumu filtri un monētu limiti joprojām darbojas. Pievienošanās misijai jāpaliek pietiekami daudz piemērotu izaicinājumu, lai to pabeigtu. Turbo misijai lietotne pievienojas tikai vēl vajadzīgajiem izaicinājumiem, sākot ar tiem, kas beidzas drīzāk. |
| Izmantot uzpildes misijām | Tērē zem 100 % pirms balsošanas, ne vairāk kā vienu uzpildi izaicinājumam ciklā, kamēr misijai vajag progresu. Ievēro rezervi. Ieslēdz tikai tad, ja balva ir tēriņa vērta. |
| Izmantot Boost misijām | Agrāk izmanto bezmaksas vai jau atbloķētu Boost. Vajag automātisko Boost un nenulles attiecīgo laiku. Atslēgu netērē. Noder misijai bez atslēgu automatizācijas. |
| Balsot misijām | Sadala trūkstošās balsis starp izaicinājumiem, negaidot parasto slieksni, un apstājas pie 100 %. Var pārsniegt zemāku beigu loga mērķi. Paliek Tikai Boost, pēdējā brīža, pauzes un tikai grafika ierobežojumi. Viena izaicinājuma palaišana to neveic. |

All-star misija netiek automatizēta. Papildu misiju balsošana izlaiž Flash. Parastā Flash balsošana var virzīt attiecīgo misiju.

Misiju uzpildēm ir misijas uzskaite, nevis parastais automātisko uzpilžu limits. Tēriņi beidzas pēc prasības izpildes vai tad, ja apstiprinātas uzpildes nevirza progresu. Vispirms pārbaudi rezerves.

## Balvu saņemšana

Atver **Uzstādījumi → Lietotnes uzstādījumi → Balvas**. **Automātiski saņemt balvas** ir kopējs slēdzis, pēc noklusējuma izslēgts. Ieslēdz to un nospied **Saglabāt**, lai atļautu saņemšanu automātiskās balsošanas laikā.

Automātiskās darbības laikā tas saņem pieejamos resursus no pabeigtiem izaicinājumiem un balvas no pabeigtām misijām. Pārbaude notiek ne biežāk kā reizi stundā. Tas nerada balvas un neautomatizē visus balvu veidus.

Piemēram, ieslēdz to, lai automātiskās balsošanas laikā savāktu pabeigto izaicinājumu resursus arī ar izslēgtiem visiem pieciem palīdzības slēdžiem.

## Paziņojumu uzstādījumi

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/notifications.png)

Atver **Uzstādījumi → Lietotnes uzstādījumi → Paziņojumi**. Izvēlies vajadzīgos paziņojumus, laukā **Cik laicīgi brīdināt** norādi minūtes un nospied **Saglabāt**. Visas šīs izvēles ir kopējas.

| Uzstādījums | Noklusējums | Nozīme un piemērs |
|---|---|---|
| Paziņojumi no scenārijiem | Ieslēgts | Atļauj scenārija ziņas atbalstītajās vidēs. Atstāj ieslēgtu plāna atgādinājumam pārskatīt izaicinājumu. |
| Paziņot pirms Boost | Izslēgts | Brīdina par gaidāmu Boost darbību. Noder atgādinājumam atstāt lietotni darboties. |
| Paziņot pirms Turbo | Izslēgts | Brīdina pirms iegūta Turbo automātiskās izmantošanas foto. Ja brīdinājumam izvēlētas 10 minūtes, tas var pienākt pirms plānotās izmantošanas. Tas nav brīdinājums par spēles sākšanu. |
| Paziņot pirms automātiskās iesniegšanas | Izslēgts | Brīdina pirms plānotas, ar termiņu saistītas foto iesniegšanas. |
| Paziņot pirms ārkārtas iesniegšanas | Izslēgts | Brīdina pirms ārkārtas loga. Tā izņēmumus neizslēdz. |
| Cik laicīgi brīdināt | 5; vesels skaitlis 1–60 minūtes | Laiks, cik agri pirms darbības brīdināt. Norādi 10 aptuveni desmit minūšu brīdinājumam, ja darbojošs cikls to pamana. |

Brīdinājumi ir atkarīgi no faktiski notikušajiem cikliem. Rets pārbaudes intervāls var aizkavēt paziņojumus vai neļaut brīdināt izvēlētajā laikā. Operētājsistēma var paziņojumus apslāpēt. Ne atgādinājums, ne scenārija ziņa neuztur datoru nomodā.

Scenāriju sistēmas paziņojumus atbalsta darbvirsmas lietotne. Android paziņojumu atļauja nenodrošina visu darbvirsmas paziņojumu darbību. Ja paziņojuma nav, pārbaudi sistēmas paziņojumu atļauju un apskati scenāriju vai gaidāmo darbību lietotnē.

## Praktiski varianti

Resursu saglabāšanai atstāj tēriņu slēdžus izslēgtus un uzstādi vēlamās rezerves. Ja vēlāk ieslēgsi scenāriju vai misiju uzpildes, šie automātiskie ceļi rezerves joprojām ievēros. Manuālās darbības paliek tavā ziņā.

Piesardzīgam parastās uzpildes noteikumam ieslēdz to vienam izaicinājumam, paturi 50 % slieksni un vienas uzpildes limitu, tad norādi rezervi. Pie 40 % redzamības nolasāma iespēja ar balsīm sasniegt 55 % novērš tēriņu.

Palīdzībai bez valūtu tēriņiem ieslēdz Turbo taupīšanu misijām un balsošanu misijām. Atstāj misiju uzpildes un automātiskās atslēgas izslēgtas. Atsevišķi pārbaudi balsošanas ierobežojumus un parastos Boost/Turbo uzstādījumus.

## Saistītās lapas

[Valūtu darbības](LV-Currency-Actions) · [Misijas un balvas](LV-Missions-and-Rewards) · [Scenāriji](LV-Scenarios) · [Pievienošanās izaicinājumiem](LV-Joining-Challenges)
