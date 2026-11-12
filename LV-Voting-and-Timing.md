# Balsošana un tās laiki

[Home](Home) · [English](EN-Voting-and-Timing)

Automātiskā balsošana palielina redzamību tad, kad to atļauj izaicinājuma aktīvais balsošanas noteikums. Noteikums nosaka gan balsošanas sākumu, gan mērķi. Boost, Turbo, foto iesniegšanai un valūtas izmantošanai ir atsevišķi nosacījumi.

Šī pamācība apraksta pašreizējo izstrādes versiju. Pirms salīdzini to ar savu lietotni, izlasi [par pamācībā aprakstītajām versijām](Home#versiju-tvērums).

GuruShots Auto Voter ir neatkarīgs, neoficiāls projekts. Tas nav saistīts ar GuruShots, un GuruShots to neatbalsta un nesponsorē. Automatizācija var izraisīt konta ierobežošanu vai apturēšanu. Vienam kontam vienlaikus ļauj balsot tikai vienai lietotnei. Pārī savienotā tālvadības lapa vada to pašu lietotni.

## Balsot, Palaist un nepārtraukta balsošana

**Balsot** ir tiešs pieprasījums balsot līdz 100 % redzamībai. Šī darbība negaida parasto redzamības slieksni, plānoto balsošanas logu vai balsošanas pauzes beigas. Izaicinājumam jābūt sākušamies, vēl atvērtam un ar redzamību zem 100 %.

**Balsot visur** manuāli balso aktīvajos izaicinājumos. Izaicinājumus ar ieslēgtu **Tikai manuāli** šī darbība izlaiž. Atsevišķā šādā izaicinājumā joprojām vari nospiest **Balsot**.

**Palaist** izpilda vienu automātisko darbību ciklu. Tajā lietotne var iegūt vai izmantot Turbo, izmantot Boost, iesniegt foto, tērēt atļautos resursus un balsot pēc automātiskajiem noteikumiem. Tātad **Palaist** var veikt arī citas darbības, ne tikai balsot.

Nepārtraukta automātiskā balsošana atkārto šos ciklus. Apturēšana atceļ turpmāko automātisko darbu. Jau nosūtīts pieprasījums tomēr var būt izpildīts.

Galvenajā logā:

1. Atrodi vajadzīgo izaicinājumu.
2. Nospied **Balsot** manuālai balsošanai vai **Palaist** vienam ieslēgto automātisko darbību ciklam.
3. Nospied **Sākt automātisko balsošanu**, lai atkārtotu ciklus visiem izaicinājumiem.
4. Nospied **Apturēt automātisko balsošanu**, kad vēlies apturēt automātiskās darbības.

Piemēram, nospied **Balsot**, ja vēlies tagad palielināt redzamību, nepalaižot pārējās izaicinājuma automātiskās darbības. Pirms nospied **Palaist** vai sāc automātisko balsošanu, pārskati foto, Boost, Turbo un resursu izmantošanas uzstādījumus: šīs pogas var izraisīt arī citas darbības un tēriņus.

## Slieksnis un mērķis

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/core-general.png)

Nospied augšējās joslas zobratu **Uzstādījumi**, atver **Pamata** un atrodi **Vispārīgi**. Laukos **Redzamība** un **Redzamības mērķis** norādi vērtības, tad nospied **Saglabāt**. Šīs vērtības izmanto izaicinājumiem, kuriem nav norādītas citas. Lai mainītu viena izaicinājuma vērtības, atver tā kartītes zobratu.

**Slieksnis** nosaka, vai redzamība ir pietiekami zema, lai sāktu balsot. **Mērķis** nosaka, līdz kādai redzamībai turpināt šo balsošanas mēģinājumu.

Ja **Redzamība** ir 80 % un **Redzamības mērķis** ir 95 %:

- Pie 79 % parastā balsošana sākas un tiecas uz 95 %.
- Pie 85 % tā gaida, jo redzamība nav zem 80 %.
- Pēc 95 % sasniegšanas nākamie cikli gaida, līdz redzamība atkal nokrītas zem 80 %.

Mērķa vērtība `0` nozīmē izmantot sliekšņa vērtību. Tā neizslēdz balsošanu. Slieksnis 80 % un mērķis `0` nozīmē balsošanu līdz 80 %.

Mērķis nav solījums, ka GuruShots nodrošinās pietiekami daudz foto, par kuriem balsot, vai ka pieprasījums izdosies. Redzamība var mainīties arī starp datu nolasīšanas reizēm.

## Kuram automātiskajam noteikumam ir priekšroka

Vispirms lietotne izlaiž izaicinājumus, kuru datus nevar droši nolasīt. **Tikai manuāli** aptur izaicinājuma automātiskās darbības, arī scenārijus.

Iebūvētā balsošanas pārbaude izmanto tālāk norādīto secību. Pirmais piemērojamais noteikums nosaka rezultātu. Vēlāks noteikums nevar atcelt agrāku aizliegumu.

| Secība | Noteikums | Rezultāts |
|---|---|---|
| 1 | Ieslēgts **Tikai Boost režīms** | Automātiski nebalso. |
| 2 | Izaicinājums vēl nav sācies | Automātiski nebalso. |
| 3 | Izaicinājums ir beidzies | Automātiski nebalso. |
| 4 | Izaicinājuma veids ir Flash | Balso līdz 100 %. |
| 5 | Ieslēgts **Balsot tikai pēdējās minūtes laikā**, bet šis periods vēl nav sācies | Automātiski nebalso. |
| 6 | Sācies periods, ko nosaka **Pēdējās minūtes slieksnis** | Balso līdz 100 %. |
| 7 | Aktīvs ieslēgtais balsošanas logs pirms Boost | Balso līdz 100 %. |
| 8 | Aktīva ieslēgtā balsošanas pauze | Atliek automātisko balsošanu. |
| 9 | Aktīvs ieslēgtais plānotās balsošanas logs | Balso līdz 100 %. |
| 10 | Aktīvam grafikam ieslēgta **Tikai plānotā balsošana**, bet pašlaik nav tā loga | Neizmanto parasto vai beigu loga balsošanu. |
| 11 | Aktīvs redzamības papildināšanas logs ap beigu loga sākumu | Izmanto parasto slieksni un mērķi. |
| 12 | Ieslēgta beigu loga redzamība un sācies šis logs | Izmanto beigu loga slieksni un mērķi. |
| 13 | Nekas no iepriekšējā nav piemērojams | Izmanto parasto slieksni un mērķi. |

Sestās rindas noslēguma balsošana darbojas arī tad, ja **Balsot tikai pēdējās minūtes laikā** ir izslēgts. Šis slēdzis ierobežo agrāku balsošanu; tas neieslēdz pašu noslēguma balsošanu.

**Tikai Boost režīms** aizliedz automātisko balsošanu. Tas neizslēdz visas pārējās automātiskās iespējas. Ja izaicinājumā nevēlies nekādas automātiskas darbības, izmanto **Tikai manuāli**.

## Noteikumu pārklāšanās piemēri

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/final-window.png)

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/last-minute.png)

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/scheduled-voting.png)

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/voting-pause.png)

Atver **Uzstādījumi → Laika noteikumi**. Tur ir **Balsošanas pauze**, **Plānotā balsošana**, **Beigu loga redzamība** un **Pēdējā minūte**. Iespēja **Uzpildīt redzamību pirms Boost** un lauks, kurā norādi, cik laicīgi balsot, ir sadaļā **Pamata → Boost**. Pēc izmaiņām nospied **Saglabāt**. Viena izaicinājuma uzstādījumus maini ar tā kartītes zobratu.

Septiņi piemēri rāda, kā šīs saskarnes iespējas mijiedarbojas. Visi laiki šajos piemēros ir lietotnes izvēlētajā laika joslā. Ja nav norādīts citādi, izaicinājums ir atvērts, tā dati ir nolasāmi, tas nav Flash un tam nav ieslēgts Tikai manuāli.

### Nakts pauze un noslēguma balsošana

Norādi pauzes sākumu 01:30 un ilgumu 270 minūtes, lai tā beigtos 06:00. Pēdējās minūtes slieksnim norādi 10 minūtes.

Izaicinājums beidzas 03:00. Plkst. 02:40 pie 70 % redzamības pauze aptur parasto balsošanu. Plkst. 02:50 priekšroka ir noslēguma balsošanai, kas tiecas uz 100 %, lai gan pauze vēl turpinās.

Arī Flash izaicinājums pie 70 % pauzes laikā tiecas uz 100 %, jo Flash noteikumu pārbauda agrāk.

### Pauze un plānota kārta

Ieplāno balsošanu plkst. 05:30 ar 60 minūšu logu. Atstāj pauzi no 01:30 līdz 06:00.

Plkst. 05:40 priekšroka ir pauzei. Pirmajā ciklā pēc pauzes beigām plānotais logs joprojām ir aktīvs līdz 06:30, tāpēc balsošana var tiekties uz 100 %.

Ja šī loga ilgums būtu tikai 20 minūtes, tas beigtos pauzes laikā. Nokavēto logu vēlāk neatkārto.

### Balsošana tikai beigās un balsošana pirms Boost

Izaicinājums beidzas 20:00. Ar atslēgu atbloķētais Boost paredzēts pēdējām 15 minūtēm, un balsošanas laiks pirms Boost ir 15 minūtes.

Bez citiem ierobežojumiem balsošana pirms Boost darbojas no 19:30 līdz brīdim tieši pirms 19:45. Taču, ja ieslēgta balsošana tikai pēdējās minūtēs ar 10 minūšu slieksni, plkst. 19:35 balsot nevar. Šis agrākais aizliegums ir svarīgāks par balsošanu pirms Boost.

Plkst. 19:50 noslēguma balsošana tiecas uz 100 %. Boost izmantošanu pārbauda atsevišķi, un tam nav obligāti jāgaida šī balsošana.

### Balsošana pirms Boost pauzes laikā

Atstāj tās pašas 20:00 beigas, 15 minūšu laiku atbloķētam Boost un 15 minūšu balsošanas laiku pirms tā. Izslēdz balsošanu tikai beigās un norādi pauzi, kas ietver 19:35.

Plkst. 19:35 balsošanai pirms Boost ir priekšroka pār pauzi, un tā tiecas uz 100 %. Pašu Boost izmanto atsevišķa darbība. Iepriekšējais balsošanas logs dod agrākiem cikliem iespēju palielināt redzamību.

### Tikai plānotā balsošana un noslēguma balsošana

Ieplāno balsošanu 10 un 4 stundas pirms beigām. Ieslēdz **Tikai plānotā balsošana**.

Ārpus šiem logiem parastā un beigu loga balsošana gaida. Kad palikušas 10 minūtes un Pēdējās minūtes slieksnis ir 10 minūtes, noslēguma balsošana tomēr tiecas uz 100 %. Izņēmumi ir arī Flash un atļautā balsošana pirms Boost.

### Redzamības papildināšana ap beigu loga sākumu

Izaicinājums beidzas 20:00. Norādi šādas vērtības:

- Parasto slieksni 80 % un parasto mērķi 95 %.
- Beigu loga ilgumu 1 stunda.
- Beigu loga slieksni 40 % un tā mērķi 60 %.
- Ieslēgtu Balsot pirms beigu loga ar 15 minūšu laiku.

Papildināšanas logs darbojas no 18:45 līdz 19:15. Plkst. 19:05 pie 70 % tas izmanto parasto 80 % slieksni un tiecas uz 95 %, lai gan beigu logs jau ir sācies.

Pēc 19:15 darbojas beigu loga noteikums. Plkst. 19:20 pie 55 % tas gaida, jo 55 % nav zem 40 % sliekšņa. Pie 39 % tas tiecas uz 60 %.

Plkst. 19:50 desmit minūšu noslēguma balsošana aizstāj abus pārus un tiecas uz 100 %.

### Plānotais logs un papildināšana pirms beigu loga

Iepriekšējam piemēram pievieno plānoto balsošanas logu no 18:30 līdz 19:30.

Plkst. 19:05 pie 70 % priekšroka ir plānotajai balsošanai, kas tiecas uz 100 %. Papildināšana ap beigu loga sākumu tiektos uz 95 %, bet tai ir zemāka prioritāte.

## Balsošana pēc jauna foto parādīšanās

Atver **Uzstādījumi → Pamata → Vispārīgi**, ieslēdz **Balsot par jaunu foto** un nospied **Saglabāt**. Ja izvēle paredzēta tikai vienam izaicinājumam, norādi to šī izaicinājuma kartītes zobrata uzstādījumos.

**Balsot par jaunu foto** pēc noklusējuma ir izslēgts. Ja to ieslēdz, jauns foto var izraisīt balsošanu arī tad, ja redzamība ir starp piemērojamā noteikuma slieksni un tā augstāko mērķi.

Ja slieksnis ir 80 % un mērķis ir 95 %:

- Jauns foto pie 85 % var izraisīt balsošanu līdz 95 %.
- Jauns foto pie 95 % vai 100 % neizraisa papildu balsošanu.
- Zem 80 % jau darbojas parastā balsošana.

Lietotne pārbauda, kuri foto ir iesniegti. Foto secības maiņa pati par sevi nenozīmē jaunu foto.

Jauns foto neatceļ Tikai manuāli, Tikai Boost režīmu, balsošanu tikai beigās, balsošanas pauzi vai tikai plānotās balsošanas aizliegumu. Pauzes laikā lietotne saglabā jaunā foto balsošanas pieprasījumu. Pēc pauzes lēmumu nosaka tobrīd spēkā esošais noteikums un redzamība. Balsošana joprojām nevar pārsniegt šī noteikuma mērķi.

Automātiski iesniegtu foto var pamanīt tajā pašā ciklā. Tas vēl negarantē balsošanu pēc iesniegšanas: jāņem vērā slēdzis, aizliegumi un noteiktais mērķis.

## Misijas un scenāriji

**Balsot misijām** var pievienot ierobežotu misijas balsošanu tad, kad parastā balsošana gaida pie sava sliekšņa. Tā apstājas pie 100 %, izlaiž Flash un ievēro balsošanas aizliegumus. Vienam izaicinājumam paredzēta palaišana neveic misijas balsošanu.

Scenāriji ir atsevišķi darbību plāni. Tie darbojas pirms iebūvētajām izaicinājuma darbībām un var tieši pieprasīt balsošanu vai mainīt aktīvos uzstādījumus. Fāzes uzstādījumiem ir augstākā prioritāte, arī pār izaicinājuma manuālo vērtību. Tikai manuāli tomēr neļauj scenārijam darboties.

Pirms apvieno šīs iespējas ar laika plānu, izlasi [Misijas un balvas](LV-Missions-and-Rewards) un [Scenāriji](LV-Scenarios).

## Kad notiek nākamā pārbaude

Pārbaudes biežumu maini sadaļā **Uzstādījumi → Lietotnes uzstādījumi**. **Pēdējās minūtes pārbaudes biežums** ir sadaļā **Laika noteikumi → Pēdējā minūte**. Pēc izmaiņām nospied **Saglabāt**.

Parastajām pārbaudēm lietotne nejauši izvēlas intervālu starp laukos **Min** un **Max** norādītajām vērtībām. Abu noklusējums ir 3 minūtes, tāpēc intervāls ir nemainīgs. Laiku skaita no iepriekšējā cikla sākuma, tāpēc cikla darba ilgumu nepieskaita vēlreiz.

Lietotne var ieplānot agrāku pārbaudi, tuvojoties svarīgam brīdim:

- Noslēguma balsošanas perioda sākumam.
- Plānotās balsošanas vai automātiskās foto iesniegšanas laikam.
- Foto iesniegšanas slieksnim pirms izaicinājuma beigām.
- Balsošanas logam pirms beigu loga vai Boost.
- Gaidīšanas beigām pirms Boost jaunam foto vai piespraudes aizsardzības beigām.
- Valūtas noteikuma vai scenārija laika nosacījuma izpildei.

Piemēram, ja parastā pārbaude būtu 19:52, bet noslēguma balsošana sākas 19:50, lietotne nākamo ciklu plāno agrāk.

Noslēguma periodā lietotne izmanto **Pēdējās minūtes pārbaudes biežumu**, pēc noklusējuma 1 minūti. Šo biežāko pārbaudi var izmantot arī aktīvs vai izpildei pienācis automātiskās iesniegšanas grafiks. Visas darbības izmanto kopīgu ciklu grafiku, nevis katra sāk atsevišķu balsošanas ciklu.

Pēc ieilguša cikla joprojām ir vismaz 5 sekunžu pauze. Ja izaicinājumu ielāde neizdodas, nākamā parastā gaidīšana nepārsniedz 30 sekundes. Šie nosacījumi neatjauno pazudušu tīkla savienojumu.

Balsošanas pauze neaptur pārbaudes. Lietotnei joprojām jāpārbauda citi izaicinājumi un darbības ar termiņu. Pauzes beigām nav atsevišķas tūlītējas pārbaudes; balsošana atsākas nākamajā piemērotajā ciklā.

Flash pats neieslēdz noslēguma pārbaudes biežumu. Citas ieslēgtās darbības joprojām var ietekmēt nākamās pārbaudes laiku.

## Pulksteņa laiki, nokavēti logi un miegs

Ikdienas `HH:MM` laiki izmanto **Laika joslu** lietotnes uzstādījumos, kas var atšķirties no ierīces vietējās joslas. Relatīvie laiki, piemēram, 4 stundas pirms beigām, seko izaicinājuma termiņam.

Plānotā balsošana uztur redzamību visa loga laikā. Tā nav tikai viena iepriekš ieplānota balsošanas reize. Ja lietotne atsāk darbu, kamēr logs vēl ir spēkā, tā var turpināt balsot. Ja viss logs jau pagājis, to neatkārto. Pāreja uz vasaras vai ziemas laiku var mainīt ikdienas notikuma faktisko brīdi.

Lai lietotne ievērotu laika plānu, tai jādarbojas. Miega režīmā dators nevar balsot. Aizverot darbvirsmas balsošanas logu vai tīmekļa balsošanas cilni, tās cikls apstājas. Android fona pakalpojums darbojas citādi; tam svarīgas ierīces atļaujas un akumulatora ierobežojumi.

Darbvirsmas **Boost pirms miega** mēģina izmantot Boost pirms datora aizmigšanas. Tā nenodrošina balsošanu miega laikā. Izlasi [Boost](LV-Boost) un [Darbvirsma, Android un tīmeklis](LV-Desktop-Android-and-Web).

## Saistītās lapas

[Visi balsošanas uzstādījumi](LV-Settings-Voting) · [Lietotnes uzstādījumi](LV-Settings-Application) · [Boost](LV-Boost) · [Turbo](LV-Turbo) · [Izaicinājumu noteikumi un profili](LV-Challenge-Rules-and-Profiles) · [Problēmu novēršana un dati](LV-Troubleshooting-and-Data)
