# Valūtu, misiju un paziņojumu uzstādījumi

[Home](Home) · [English](EN-Settings-Currency-Missions-and-Notifications)

Šie uzstādījumi nosaka automātiskos spēles resursu tēriņus, palīdzību misiju izpildē, balvu saņemšanu un atgādinājumus. Noklusējuma vērtības attiecas uz **1.15.8-beta.0**. Stabilajā **1.15.7** versijā darbība var atšķirties.

Projekts ir neatkarīgs. Tas nav saistīts ar GuruShots, un GuruShots to neatbalsta un nesponsorē. Automatizācija var izraisīt konta ierobežošanu vai darbības apturēšanu. Vienam kontam vienlaikus ļauj balsot tikai vienai lietotnei.

## Vajadzīgo vadīklu atvēršana

Automātiskajiem tēriņiem un rezervēm atver **Uzstādījumi → Pamata → Atslēgas, apmaiņas un uzpildes**. Misijām, balvām un atgādinājumiem atver **Uzstādījumi → Lietotnes uzstādījumi** un atrodi **Misijas**, **Balvas** vai **Paziņojumi**. Tās ir grupas šajā sadaļā, nevis atsevišķas cilnes. Maini vadīklas un nospied **Saglabāt**. Automātiskam darbam galvenajā ekrānā nospied **Sākt automātisko balsošanu**.

## Uz ko attiecas uzstādījumi un kad drīkst tērēt

Automātiskai resursu izmantošanai ir kopējas noklusējuma vērtības, ko var mainīt noteikumos, profilos un izaicinājumos. Ja uzstādījumu drīkst mainīt scenārija fāzē, lietotne vispirms izmanto aktīvās fāzes vērtību.

Rezerves, visas misiju iespējas, balvu saņemšana un paziņojumi ir kopēji. Scenārija fāze tiem nevar norādīt atšķirīgu vērtību.

Slēdžus ieslēdz vai izslēdz. Automātiska atslēgu izmantošana, foto apmaiņa un redzamības uzpilde pēc noklusējuma ir izslēgta.

Šajos uzstādījumos automātiskai atslēgu izmantošanai, foto apmaiņai un redzamības uzpildei jāizpildās visiem norādītajiem laika nosacījumiem. Ilgums 0 vai pagājušie procenti 0 noņem attiecīgo nosacījumu. Ja visi trīs ir 0, laiks papildu ierobežojumu nerada.

Gaidīšanu pēc sākuma un pirms beigām ievadi stundu un minūšu laukos. Izmanto veselus skaitļus, minūtes no 0 līdz 59 un kopējo ilgumu ne vairāk par 720 stundām. Abi lauki uz nulles noņem šo nosacījumu. Procentu laukos izmanto veselus skaitļus no 0 līdz 99. Trūkstoša vajadzīgā laika informācija neatļauj tērēt.

Piemēram, izvēlies 11 stundas un 0 minūtes pēc sākuma, 7 stundas un 0 minūtes pirms beigām un 50 pagājušo procentu laukā. Jāizpildās visiem trim nosacījumiem: pagājušas vismaz 11 stundas, atlikušas ne vairāk kā septiņas stundas un pagājusi vismaz puse izaicinājuma ilguma. Savukārt automātiskā pievienošanās izmanto pirmo laika nosacījumu, kura vērtība ir virs nulles.

## Automātiska atslēgu izmantošana

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/currency.png)

| Uzstādījums | Noklusējums un robežas | Skaidrojums un piemērs |
|---|---|---|
| Automātiski izmantot atslēgu | Izslēgts; slēdzis | Izmanto atslēgu, lai atbloķētu bloķētu Boost vai Boost, kura laiks ir nokavēts, ja izaicinājums to piedāvā. Ieslēdz tikai tur, kur tas ir atslēgas vērts. Atbloķēšana pati vēl neizmanto Boost. |
| Atslēga: pēc laika no sākuma | 0 stundas un 0 minūtes; veselas stundas un minūtes, kopā līdz 720 stundām. | Izvēlies 11 stundas un 0 minūtes, lai lietotne gaidītu 11 stundas pēc sākuma. Ja abos laukos ir nulle, šis nosacījums nedarbojas. |
| Atslēga: pēdējā laikā līdz beigām | 0 stundas un 0 minūtes; veselas stundas un minūtes, kopā līdz 720 stundām. | Izvēlies 7 stundas un 0 minūtes, lai atbloķēšana būtu atļauta pēdējās septiņās stundās. Ja abos laukos ir nulle, šis nosacījums nedarbojas. |
| Atslēga: pēc % no izaicinājuma | 0; 0–99 % | `75` gaida, līdz pagājušas trīs ceturtdaļas izaicinājuma ilguma. `0` atceļ ierobežojumu. |

Automātiskai atbloķēšanai vajag nolasāmu atlikumu virs atslēgu rezerves un izaicinājumu, kas pašlaik piedāvā darbību.

Pēc atbloķēšanas parasto Boost izmantošanu nosaka **Automātiski izmantot Boost** un **Boost laiks (atbloķēts ar atslēgu)**. Laiks 0 izslēdz automātisku Boost izmantošanu pēc šī laika uzstādījuma arī tad, ja atslēgas noteikums vēl atļauj Boost atbloķēt.

## Automātiskās apmaiņas uzstādījumi

| Uzstādījums | Noklusējums un robežas | Skaidrojums un piemērs |
|---|---|---|
| Automātiski apmainīt foto | Izslēgts; slēdzis | Tērē apmaiņu, lai aizstātu iesniegumu ar atbilstošu foto. Ieslēdz konkrētam izaicinājumam vai profilam. |
| Apmaiņa: pēc laika no sākuma | 0 stundas un 0 minūtes; veselas stundas un minūtes, kopā līdz 720 stundām. | Izvēlies 72 stundas un 0 minūtes: tas gaida trīs dienas pēc sākuma. Abi lauki uz nulles noņem nosacījumu. |
| Apmaiņa: pēdējā laikā līdz beigām | 0 stundas un 0 minūtes; veselas stundas un minūtes, kopā līdz 720 stundām. | Izvēlies 24 stundas un 0 minūtes: tas atļauj apmaiņu pēdējā dienā. Abi lauki uz nulles noņem nosacījumu. |
| Apmaiņa: pēc % no izaicinājuma | 0; 0–99 % | `80` gaida 80 % ilguma. `0` atceļ ierobežojumu. |
| Apmaināmais foto | 0; vesels skaitlis 0–4 | 1–4 norāda iesniegtā foto vietu pēc kārtas. `0` nozīmē pēdējo foto. Ja izvēlētais foto ir aizsargāts, lietotne var meklēt citu derīgu foto, virzoties atpakaļ pa iesniegto foto sarakstu. |
| Apmainīt foto ar vismazāk balsīm | Izslēgts; slēdzis | Ignorē vietas izvēli un ņem derīgo foto ar vismazāk balsīm. Noder, ja vājākais nav vienmēr pēdējais. |
| Atļaut apmainīt foto ar Boost, Turbo vai Guru izvēli | Izslēgts; slēdzis | Atļauj aizstāt aizsargātu foto, arī tad, ja tas ir piesprausts kā attiecīgais mērķis. Atstāj izslēgtu, lai neizņemtu foto, kuram ir Boost, Turbo vai Guru izvēles atzīme. Guru izvēles aizsardzība darbojas tikai tad, ja lietotne var nolasīt vajadzīgos datus. |
| Apmainīt tikai zem balsu skaita | 0; vesels skaitlis 0–1 000 000 balsu | Stingra robeža. `100` atļauj mazāk par 100 balsīm. `0` noņem balsu nosacījumu. |
| Maks. apmaiņu šajā izaicinājumā | 1; vesels skaitlis 1–10 apmaiņas | Aptur parasto automātisko apmaiņu pie šī skaita. `2` atļauj divas uzskaitītas apmaiņas. Nulle nav izslēgšanas vērtība: izslēdz galveno slēdzi. |

Ja lietotne var nolasīt apmaiņu vēsturi no servera, limitā ieskaita arī tur norādītās manuālās apmaiņas. Ja vēstures nav, ierīcē saglabātā uzskaite ietver tikai parastās automātiskās apmaiņas. Manuālās un scenāriju apmaiņas tajā neietilpst. Ja automātiskās apmaiņas iznākums nav zināms, tā paliek uzskaitīta.

Pirms tērēt apmaiņu, lietotne izvēlas jauno foto. Tā ievēro izvēlēto foto priekšroku. Ja atļauti tikai izvēlētie foto un nav derīga aizvietotāja, apmaiņa nenotiek. Parastā automātiskā apmaiņa neatgriež iepriekš izņemtu foto.

Balsis, Boost, Turbo un Guru izvēle paliek pie sākotnējā foto. Lai to atgrieztu, vajadzīga vēl viena apmaiņa, un foto joprojām jāatbilst izaicinājuma prasībām.

## Automātiskās redzamības uzpildes uzstādījumi

Laukā **Uzpildīt, ja redzamība zem** ievadi veselus procentus. Pēc slēdža, sliekšņa, laika un maksimuma izvēles nospied **Saglabāt**.

| Uzstādījums | Noklusējums un robežas | Skaidrojums un piemērs |
|---|---|---|
| Automātiski izmantot uzpildi | Izslēgts; slēdzis | Izmanto uzpildi tikai tad, ja zemu redzamību nevar pietiekami atjaunot ar balsošanu. Noder, ja Flash izaicinājumā vairs nepietiek foto, par kuriem balsot. |
| Uzpildīt, ja redzamība zem | 50; 1–100 % | Redzamībai jābūt zem sliekšņa, un ar balsošanu nedrīkst būt iespējams šo slieksni sasniegt. `50` neiedarbojas pie precīzi 50 %. |
| Uzpilde: pēc laika no sākuma | 0 stundas un 0 minūtes; veselas stundas un minūtes, kopā līdz 720 stundām. | Izvēlies 1 stundu un 0 minūtes, lai lietotne gaidītu stundu pēc sākuma. Ja abos laukos ir nulle, šis nosacījums nedarbojas. |
| Uzpilde: pēdējā laikā līdz beigām | 0 stundas un 0 minūtes; veselas stundas un minūtes, kopā līdz 720 stundām. | Izvēlies 0 stundas un 30 minūtes, lai uzpilde būtu atļauta pēdējā pusstundā. Ja abos laukos ir nulle, šis nosacījums nedarbojas. |
| Uzpilde: pēc % no izaicinājuma | 0; 0–99 % | `90` atļauj izmantot uzpildi tikai pēdējā desmitdaļā. `0` noņem nosacījumu. |
| Maks. automātisko uzpilžu šajā izaicinājumā | 1; vesels skaitlis 1–10 uzpildes | Ierobežo parastās automātiskās uzpildes. `2` atļauj divas. Lai uzpildes netērētu, izslēdz galveno slēdzi. |

Uzpilde palielina redzamību līdz 100 %, nevis tikai līdz slieksnim. Slieksnis nosaka, kad tēriņš ir pamatots.

Ja redzamība ir 40 % un ar balsošanu var sasniegt 60 %, pie 50 % sliekšņa lietotne uzpildi netērē. Ja nolasāmie dati rāda, ka ar balsošanu var sasniegt tikai 45 %, uzpildes izmantošana var atbilst nosacījumiem. Ja balsošanas datus nevar nolasīt, lietotne šādu secinājumu neizdara.

Limits neietver manuālās, misiju vai scenāriju uzpildes. Ja parastās automātiskās uzpildes mēģinājumam nav izmantojamas atbildes, lietotne to joprojām ieskaita limitā. Ja vajadzīgo uzskaiti nevar nolasīt, lietotne aptur turpmāku automātisko uzpilžu izmantošanu.

Android ierīcē šīs uzpildes veic fona pakalpojums, kamēr automātiskā balsošana ir ieslēgta.

## Kopējās valūtu rezerves

| Uzstādījums | Noklusējums un robežas | Piemērs |
|---|---|---|
| Paturēt vismaz (atslēgas) | 0; vesels skaitlis 0–1 000 atslēgu | Norādi 2, lai pēc automātiska tēriņa paliktu vismaz divas atslēgas. |
| Paturēt vismaz (apmaiņas) | 0; vesels skaitlis 0–1 000 apmaiņu | Norādi 5, lai piecas paturētu manuāliem lēmumiem. |
| Paturēt vismaz (uzpildes) | 0; vesels skaitlis 0–1 000 uzpilžu | Norādi 3, lai automātiskās un misiju uzpildes apstātos pie atlikuma trīs. |

Nulle nozīmē, ka rezerves nav. Automātiskam tēriņam vajag nolasāmu atlikumu, kas pēc darbības nav zem rezerves. Arī scenāriji ievēro šīs rezerves.

Tiešas manuālās darbības izaicinājumu kartītēs var samazināt resursu atlikumu zem rezervēm. Rezerves neaizliedz visas konta darbības un neierobežo monētu tēriņus pievienojoties. Pirms apstiprināšanas pārbaudi, kādi resursi tiks izmantoti.

## Misiju uzstādījumi

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/missions.png)

Atver **Uzstādījumi → Lietotnes uzstādījumi → Misijas**. Visi pieci slēdži ir kopēji un pēc noklusējuma izslēgti. Ieslēdz vajadzīgo palīdzību, nospied **Saglabāt** un, ja balsošana apturēta, **Sākt automātisko balsošanu**. Pilns agrākas pievienošanās piemērs ir [misiju ceļvedī](LV-Missions-and-Rewards).

| Uzstādījums | Darbība, atkarība un piemērs |
|---|---|
| Taupīt Turbo misijām | Atliek Turbo iegūšanu līdz attiecīgai misijai vai brīdim, kad līdz norādītajam izmantošanas laikam palikusi stunda. Jābūt ieslēgtai automātiskajai Turbo iegūšanai. Noder, ja pārāk agra Turbo iegūšana neatstāj iespējas misijām. Iesāktu spēli lietotne pabeidz uzreiz. |
| Pievienoties nekavējoties misiju laikā | Pievienošanās vai Turbo iegūšanas misijā ļauj agrāk pievienoties piemērotiem atvērtiem izaicinājumiem, kuriem atļauta automātiskā pievienošanās. Izaicinājumu filtri un monētu limiti joprojām darbojas. Lai pievienotos agrāk pievienošanās misijai, jābūt atlicis pietiekami daudz piemērotu izaicinājumu tās pabeigšanai. Turbo misijai lietotne pievienojas tikai tik izaicinājumiem, cik vēl vajag, sākot ar tiem, kas beidzas drīzāk. |
| Izmantot uzpildes misijām | Pirms balsošanas izmanto uzpildi, ja redzamība ir zem 100 % un misijai vēl vajadzīgs progress. Vienā ciklā izmanto ne vairāk kā vienu uzpildi katram izaicinājumam. Ievēro rezervi. Ieslēdz tikai tad, ja balva ir tēriņa vērta. |
| Izmantot Boost misijām | Agrāk izmanto bezmaksas vai jau atbloķētu Boost. Jābūt ieslēgtam **Automātiski izmantot Boost**, un attiecīgajam laikam jābūt lielākam par nulli. Atslēgu netērē. Noder misijai bez automātiskas atslēgu izmantošanas. |
| Balsot misijām | Sadala misijai vēl vajadzīgās balsis starp izaicinājumiem, negaidot parasto slieksni, un apstājas pie 100 %. Var pārsniegt zemāku beigu loga mērķi. Joprojām darbojas **Tikai Boost režīms**, balsošanas tikai pēdējās minūtēs, pauzes un tikai plānotās balsošanas ierobežojumi. Palaižot tikai vienu izaicinājumu, šo darbību neveic. |

Lietotne neveic All-star misiju automātiski. Papildu balsošana misijām izlaiž Flash, bet parastā Flash balsošana var palīdzēt izpildīt attiecīgo misiju.

Misijām izmantotās uzpildes lietotne uzskaita atsevišķi. Uz tām neattiecas parasto automātisko uzpilžu limits. Lietotne pārtrauc tēriņus, kad misijas prasība ir izpildīta vai apstiprinātas uzpildes vairs nepalielina progresu. Vispirms pārbaudi rezerves.

## Balvu saņemšana

Atver **Uzstādījumi → Lietotnes uzstādījumi → Balvas**. **Automātiski saņemt balvas** ir kopējs slēdzis, pēc noklusējuma izslēgts. Ieslēdz to un nospied **Saglabāt**, lai atļautu saņemšanu automātiskās balsošanas laikā.

Automātiskās darbības laikā lietotne saņem pieejamos resursus no pabeigtiem izaicinājumiem un balvas no pabeigtām misijām. Tā pārbauda balvas ne biežāk kā reizi stundā. Šī iespēja nerada balvas un nesaņem visu veidu balvas automātiski.

Piemēram, ieslēdz to, lai automātiskās balsošanas laikā savāktu pabeigto izaicinājumu resursus arī ar izslēgtiem visiem pieciem palīdzības slēdžiem.

## Paziņojumu uzstādījumi

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/notifications.png)

Atver **Uzstādījumi → Lietotnes uzstādījumi → Paziņojumi**. Izvēlies vajadzīgos paziņojumus, laukā **Cik laicīgi brīdināt** norādi minūtes un nospied **Saglabāt**. Visas šīs izvēles ir kopējas.

| Uzstādījums | Noklusējums | Nozīme un piemērs |
|---|---|---|
| Paziņojumi no scenārijiem | Ieslēgts | Atļauj scenārija ziņas vidēs, kas tās atbalsta. Atstāj ieslēgtu, ja scenārijā paredzēts atgādināt pārskatīt izaicinājumu. |
| Paziņot pirms Boost | Izslēgts | Brīdina par gaidāmu Boost izmantošanu. Var atgādināt atstāt lietotni darboties. |
| Paziņot pirms Turbo | Izslēgts | Brīdina, pirms lietotne automātiski izmanto iegūtu Turbo foto. Ja brīdinājumam izvēlētas 10 minūtes, tas var pienākt pirms plānotās izmantošanas. Tas nav brīdinājums par spēles sākšanu. |
| Paziņot pirms automātiskās iesniegšanas | Izslēgts | Brīdina pirms plānotas foto iesniegšanas, kuras laiks noteikts attiecībā pret izaicinājuma beigām. |
| Paziņot pirms ārkārtas iesniegšanas | Izslēgts | Brīdina pirms ārkārtas perioda. Tas neizslēdz šajā periodā atļautos izņēmumus. |
| Cik laicīgi brīdināt | 5; vesels skaitlis 1–60 minūtes | Norāda, cik agri pirms darbības brīdināt. Izvēlies 10, lai brīdinājums pienāktu aptuveni desmit minūtes iepriekš, ja lietotne to pamana notiekošā ciklā. |

Brīdinājumi ir atkarīgi no faktiski notikušajiem cikliem. Rets pārbaudes intervāls var aizkavēt paziņojumus vai neļaut brīdināt izvēlētajā laikā. Operētājsistēma var paziņojumus apslāpēt. Ne atgādinājums, ne scenārija ziņa neuztur datoru nomodā.

Scenāriju sistēmas paziņojumus atbalsta darbvirsmas lietotne. Android paziņojumu atļauja nenodrošina visu darbvirsmas paziņojumu darbību. Ja paziņojuma nav, pārbaudi sistēmas paziņojumu atļauju un apskati scenāriju vai gaidāmo darbību lietotnē.

## Praktiski varianti

Lai taupītu resursus, atstāj tēriņu slēdžus izslēgtus un norādi vēlamās rezerves. Ja vēlāk ieslēgsi scenārijus vai misiju uzpildes, šīs rezerves ievēros gan scenāriju darbības, gan misiju uzpildes. Manuālās darbības paliek tavā ziņā.

Ja vēlies piesardzīgi izmantot parastās automātiskās uzpildes, ieslēdz tās vienam izaicinājumam. Paturi 50 % slieksni un vienas uzpildes limitu, tad norādi rezervi. Ja redzamība ir 40 % un nolasāmie dati rāda, ka ar balsošanu var sasniegt 55 %, lietotne uzpildi netērē.

Palīdzībai bez valūtu tēriņiem ieslēdz Turbo taupīšanu misijām un balsošanu misijām. Atstāj misiju uzpildes un automātiskās atslēgas izslēgtas. Atsevišķi pārbaudi balsošanas ierobežojumus un parastos Boost/Turbo uzstādījumus.

## Saistītās lapas

[Valūtu darbības](LV-Currency-Actions) · [Misijas un balvas](LV-Missions-and-Rewards) · [Scenāriji](LV-Scenarios) · [Pievienošanās izaicinājumiem](LV-Joining-Challenges)
