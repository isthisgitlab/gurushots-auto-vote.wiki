# Foto un pievienošanās uzstādījumi

[Home](Home) · [English](EN-Settings-Photos-and-Joining)

Šie uzstādījumi vada foto izvēli, iesniegšanu un pievienošanos jauniem izaicinājumiem. Noklusējumi attiecas uz **1.15.8-beta.0**, nevis garantē stabilās **1.15.7** versijas darbību.

Projekts ir neatkarīgs. Tas nav saistīts ar GuruShots, un GuruShots to neatbalsta un nesponsorē. Automatizācija var izraisīt konta ierobežošanu vai darbības apturēšanu. Darbini vienu balsošanas instanci.

## Tvērums, vērtības un mantošana

Ja nav norādes “kopējs”, katram uzstādījumam ir kopējais noklusējums un iespēja norādīt vērtību noteikumā, profilā vai konkrētam izaicinājumam. Jau pievienotam izaicinājumam visaugstākā prioritāte ir aktīvās scenārija fāzes vērtībām. Tālāk seko paša izaicinājuma vērtības, atbilstošie noteikumi un profils, tad kopējie un shēmas noklusējumi.

Pirms pievienošanās lietotne nosaka pievienošanās slēdzi, atlases filtrus, laikus un viena izaicinājuma monētu limitu no piemērojamajiem noteikumiem un profiliem, tad kopējiem noklusējumiem. Šiem laukiem tā neizmanto konkrētajam identifikatoram saglabātas vērtības. Discover saglabātie izvēlēto foto uzstādījumi un Tikai manuāli joprojām darbojas. Piemēram, vienam nosaukumam izveido noteikumu ar 75 % pievienošanās laiku.

Scenārija foto saraksts neizvēlas pirmo foto pirms pievienošanās. Tam izmanto atklāto izaicinājumu sarakstā saglabāto izvēli, piemērojamos noteikumus un kopējos noklusējumus.

Slēdži pieņem ieslēgts/izslēgts (`true`/`false`). Tukšs saraksts noņem attiecīgo priekšroku vai ierosinātāju. Augstākā saglabātā slānī skaidri tukša vērtība var apturēt mantošanu. Taču foto izvēles notīrīšana atklāto izaicinājumu logā noņem tā paša sarakstu un atjauno mantošanu.

Pilnajā shēmā ir 107 atslēgas: 103 grupēti uzstādījumi un četras negrupētas iekšējas vērtības. Šī lapa aptver foto, pievienošanos un kopējo gaidāmo izaicinājumu logu.

## Iesniegšanas slēdži un laiki

| Nosaukums un atslēga | Noklusējums un robežas | Nozīme un piemērs |
|---|---|---|
| Automātiski iesniegt trūkstošos foto — `autoSubmit` | Izslēgts; slēdzis | Ieslēdz parasto plānoto iesniegšanu brīvajās vietās. Izmanto izaicinājumam, kurā vēlāk jāpapildina iesniegumi. |
| Automātiskās iesniegšanas grafiks — `autoSubmitSchedule` | Divi iesniegumi pie 1 800 sekundēm līdz beigām, trīs pie 1 200, četri pie 600. Līdz trim rindām ar atšķirīgiem veseliem skaitļiem 2–4 un veselu sekunžu nobīdi 0–2 592 000 jeb 30 dienas. | Rinda nozīmē “sasniegt vismaz šo skaitu, kad atlicis tik daudz laika vai mazāk”. Tukšs saraksts izslēdz relatīvos ierosinātājus. Nulle nozīmē pašu beigu brīdi, tādēļ uz to nevar paļauties iesniegšanai pirms slēgšanas. |
| Automātiskās iesniegšanas pulksteņa laiki — `autoSubmitTime` | Tukšs; līdz sešiem `HH:MM` laikiem | Ikdienas logi lietotnes laika joslā. Piemēram, 07:00 ierosina rīta iesniegšanu papildus relatīvajam grafikam. |
| Automātiskās iesniegšanas pulksteņa logs (minūtes) — `autoSubmitWindowMinutes` | 60; vesels skaitlis 5–720 minūtes | Katra pulksteņa loga ilgums. Pie 07:00 un 60 cikli šajā stundā var pievienot foto. Vajag ieslēgtu automātisko iesniegšanu un vismaz vienu pulksteņa laiku. |
| Ārkārtas iesniegšana — `emergencySubmit` | 300 sekundes; jebkurš galīgs nenegatīvs sekunžu skaits. Shēmā nav noteikta maksimuma. | Beigu logs ārkārtas iesniegšanai un Boost/Turbo izņēmumiem. `0` izslēdz abus. Piemēram, 300 ir pēdējās piecas minūtes. |

Noklusējums ir tukšs saraksts. Atļauti līdz sešiem atšķirīgiem laikiem formātā `HH:MM` no `00:00` līdz `23:59`. Laikus nedrīkst atkārtot. Piemēram, `["07:00","19:00"]` ir derīgs saraksts, bet `["07:00","07:00"]` nav derīgs. Tukšs saraksts izslēdz pulksteņa ierosinātājus.

Lietotnes grafika redaktorā foto laiks 0 stundas un 0 minūtes noņem šī foto relatīvā grafika rindu. Tā var atstāt vēlākas vietas iesniegšanu bez šī grafika. Tas atšķiras no komandrindā norādītas rindas ar nulli sekunžu: tā norāda izaicinājuma beigu brīdi un negarantē iesniegšanu pirms slēgšanas. Citi pulksteņa logi un ārkārtas iesniegšana joprojām var pieprasīt foto.

Parastā iesniegšana pievieno ne vairāk kā vienu foto ciklā. Pulksteņa logs tiecas aizņemt visas atļautās vietas. Relatīvais un pulksteņa grafiks papildina viens otru: darbojas lielākais pašlaik pieprasītais iesniegumu skaits.

Mazākiem izaicinājumiem noklusējuma grafiks nobīdās. Divu foto izaicinājumā otrais izmanto pēdējo 600 sekunžu robežu. Trīs foto izaicinājumā otrais un trešais izmanto pēdējās divas robežas. Nokavētu mērķi lietotne panāk pa vienam foto ciklā.

Tukšs relatīvais grafiks neizslēdz pulksteņa logus vai ārkārtas iesniegšanu. Automātiskās iesniegšanas izslēgšana neizslēdz manuālās pogas, tiešas scenāriju darbības, jauna foto Boost/Turbo ceļus vai ārkārtas iesniegšanu.

Ārkārtas iesniegšanas logu izvēlies ne garāku par pēdējo minūšu balsošanas logu, lai visā ārkārtas periodā būtu paredzētas biežākas pārbaudes. Pēdējais brīdis tiek ievadīts minūtēs, bet `emergencySubmit` glabā sekundes. Aizvērta lietotne termiņā nedarbosies.

## Foto tagi un atkāpes

| Nosaukums un atslēga | Noklusējums un robežas | Nozīme un piemērs |
|---|---|---|
| Obligātie tagi — `mustIncludeTags` | Tukšs; līdz 50 netukšiem tekstiem, katrs 1–50 rakstzīmes | Prasa visu tagu atbilstību. Norādi `bird` un `water`, ja abiem jābūt foto tagos. |
| Vēlamie tagi — `shouldIncludeTags` | Tukšs; tās pašas robežas | Priekšroka bez obligātas prasības. Pievieno `sunset`, ja tas ir vēlams, bet citi foto nav jāizslēdz. |
| Iesniegt arī bez tagu sakritības — `submitWithoutTagMatch` | Ieslēgts; slēdzis | Atļauj atkāpi, ja nekas neiztur obligātos tagus. Izslēdz, ja tā vietā jāatstāj tukša vieta. Ārkārtas iesniegšana var apiet obligātos filtrus. |
| Ignorēt šos vārdus izaicinājumu nosaukumos — `ignoreTitleWords` | Pilnais saraksts zemāk; tās pašas tagu saraksta robežas | Pirms tēmas noteikšanas noņem raksturojošus vārdus. Izņem vārdu, ja tas pats ir tēma. |

Pilnais noklusējuma ignorējamo vārdu saraksts:

`epic`, `dramatic`, `captivating`, `fascinating`, `powerful`, `beautiful`, `amazing`, `stunning`, `incredible`, `breathtaking`, `gorgeous`, `glorious`, `spectacular`, `magical`, `majestic`, `striking`, `wonderful`, `awesome`, `lovely`, `perfect`, `ultimate`, `extreme`, `favorite`, `favourite`, `melodic`, `little`, `creative`, `creatively`.

Nosaukumā “Epic Lighthouses” vārda `epic` ignorēšana palīdz meklēt bākas. Nepievieno īstu tēmu tikai tāpēc, ka attiecīgais vārds dažreiz darbojas kā īpašības vārds.

Noteikumu obligātie un vēlamie tagi var tikt pievienoti faktiskajiem sarakstiem. Šie ir foto tagi. Tālāk aprakstītie pievienošanās tagi pieder pašam izaicinājumam.

## Izvēlētie foto un tēmas aizsardzība

| Nosaukums un atslēga | Noklusējums un robežas | Nozīme un piemērs |
|---|---|---|
| Izvēlētie foto — `chosenPhotos` | Tukšs; līdz 20 atšķirīgiem identifikatoriem. Katrā 1–64 burti, cipari, `_` vai `-`. | Dod priekšroku izvēlētajiem foto. Izmanto izvēles logu, nevis izdomā identifikatorus. Ainavu saraksts var kalpot atkārtotiem ainavu izaicinājumiem, ja foto ir pieejami. |
| Iesniegt tikai izvēlētos foto — `chosenPhotosOnly` | Izslēgts; slēdzis | Ja darbojas izvēlēto saraksts, parastā automātiskā pievienošanās un iesniegšana izmanto tikai derīgus foto no tā. Ieslēdz, ja nevēlies parastu automātisku aizvietošanu ar citu bibliotēkas foto. |
| Izmantot izvēlētos foto tādā secībā, kādā tos izvēlējos — `chosenPhotosInOrder` | Izslēgts; slēdzis | Izmanto pirmo derīgo foto saglabātajā secībā, nevis vērtē izvēlētos savā starpā. Noder plānotai iesniegumu secībai. Bez saraksta neko nemaina. |
| Saudzēt automātiski iesniegtos foto bez skaidras atbilstības — `protectUncertainAutoSubmits` | Ieslēgts; slēdzis | Ierobežo daļu automātisko Boost/Turbo darbību foto bez skaidriem tēmas pierādījumiem. Atstāj ieslēgtu, ja nevēlies parastajā automatizācijā izmantot šīs iespējas neskaidram saturam. |

Izvēlētajiem foto joprojām jāatbilst dalības prasībām. Šī atkāpe darbojas tikai tad, ja ieslēgta iesniegšana bez tagu sakritības. Ja atļauti tikai izvēlētie foto, obligāto tagu atkāpi vērtē tikai šajā sarakstā. Citādi to vērtē visā pieejamo kandidātu kopā. Ja cits kandidāts atbilst visiem obligātajiem tagiem, neatbilstošs izvēlētais foto atkāpi nesaņem.

Lietotne izņem iesniegtos foto tikai no paša izaicinājuma izvēlēto foto saraksta, ja nav ieslēgta iesniegšana tikai no šī saraksta. Kad paša izaicinājuma saraksts iztukšojas, lietotne to noņem un var atsākties mantošana. Mantotos sarakstus lietotne nemaina. Ja atļauti tikai izvēlētie foto, saraksts paliek un jau iesniegtos foto izlaiž. Saraksts nerezervē vienu foto vairākiem izaicinājumiem.

Manuālā pievienošanās, +1/+N, ārkārtas iesniegšana, daži manuālie ieteikumi un jau apmaksātas pievienošanās atkārtota iesniegšana ir izņēmumi. Automātiskā apmaiņa un scenārija labākā foto apmaiņa ierobežojumu ievēro. Pirms paļaujies uz tukšām vietām, izlasi foto ceļvedi.

Tēmas aizsardzība nav neskaidra tīkla iesnieguma aizsardzība. Bez pieņemtiem vizuāliem pierādījumiem neskaidrību var noteikt arī semantiskie dati un tēmas tagi. Izvēlētie un manuālie foto ir izņēmumi.

Boost aizsardzība pieļauj piespraustu mērķi, mērķi Turbo rezervācijas atbrīvošanas brīdī, Boost ar savu aktīvu termiņu un izaicinājuma ārkārtas logu. Turbo aizsardzība pieļauj piespraustu mērķi un ārkārtas logu. Šie izņēmumi negarantē darbības izpildi.

## Automātiskā pievienošanās un atlases filtri

| Nosaukums un atslēga | Noklusējums un vērtības | Nozīme un piemērs |
|---|---|---|
| Automātiski pievienoties izaicinājumiem — `autoJoin` | Izslēgts; slēdzis | Automātiskajos ciklos atrod un pievieno atbilstošus atvērtus izaicinājumus. Sāc ar šauru noteikumu. |
| Tikai šiem tipiem — `autoJoinTypes` | Tukšs teksts; tipi ar komatiem | Tukšs nozīmē visus. `flash,exhibition` parasto atlasi ierobežo ar šiem tipiem. |
| Nekad nepievienoties šiem tipiem — `autoJoinExcludeTypes` | Tukšs teksts; tipi ar komatiem | Izslēdz tipus. `flash` izslēdz Flash arī bez iekļaujoša saraksta. |
| Tikai izaicinājumi ar tagiem — `autoJoinChallengeTags` | Tukšs teksts; izaicinājumu tagi ar komatiem | Iekļauj izaicinājumus ar atbilstošu tagu. Izmanto vēlamajai izstādei redzamo tagu. Tukšs neprasa tagu. |
| Nekad izaicinājumi ar tagiem — `autoJoinExcludeChallengeTags` | Tukšs teksts; izaicinājumu tagi ar komatiem | Izslēdz atbilstošus tagus. Norādi nevēlamajai grupai redzamo tagu. Tukšs neko neizslēdz. |

Četriem teksta sarakstiem nav skaitlisku mērvienību vai fiksēta shēmas garuma limita. Ārējās atstarpes noņem, un burtu reģistru neņem vērā. Izmanto faktiskos GuruShots tipus un tagus.

Apzināta noteikuma atļauja var apiet gan iekļaujošos, gan izslēdzošos tipu un tagu sarakstus. Profila piešķiršana tikai pēc tipa, foto skaita vai ilguma pati par sevi šādu atkāpi nedod. Laika, monētu un atbilstības pārbaudes paliek spēkā.

Tikai manuāli aptur automātisko pievienošanos. Gaidāmam izaicinājumam automātiski nepievienojas pirms tā atvēršanas.

## Pievienošanās laiki

Arī pagājušā laika procenti var būt daļskaitļi, piemēram, 75,5 %.

| Nosaukums un atslēga | Noklusējums un robežas | Nozīme un piemērs |
|---|---|---|
| Pievienoties pēc stundām no sākuma — `autoJoinAfterHoursFromStart` | 0; 0–720 stundas, atļautas daļas | Gaida pēc sākuma. `6` nozīmē sešas stundas. `0` izslēdz šo nosacījumu. |
| Pievienoties pēc % no izaicinājuma — `autoJoinAfterPercentElapsed` | 0; 0–99 % | Gaida attiecīgo ilguma daļu. `75` nozīmē pēdējo ceturtdaļu. `0` izslēdz šo nosacījumu. |
| Pievienoties tikai tuvu beigām — `autoJoinWithinHoursOfEnd` | 0; 0–720 stundas, atļautas daļas | Pievienojas, kad atlicis tik daudz laika vai mazāk. 2,5 stundas nozīmē divas stundas un trīsdesmit minūtes. `0` izslēdz šo nosacījumu. |

Darbojas tikai pirmais pozitīvais nosacījums: pēc sākuma, pagājušie procenti, tad pirms beigām. Visas nulles ļauj pievienoties, tiklīdz pārējais atbilst.

Trīs vērtības manto kā vienu grupu. Skaidra nulle augstākā noteikumā var atcelt mantoto gaidīšanu. Gaidīšanu pēc sākuma ierobežo līdz 99 % no zināmā izaicinājuma ilguma. Logs pirms beigām šo ierobežojumu neizmanto. Piemēram, divu stundu izaicinājumā sešu stundu gaidīšana ļauj pievienoties pēc aptuveni 118,8 minūtēm. Sešu stundu logs pirms beigām ļauj pievienoties jau pēc atvēršanas, ja pārējie nosacījumi izpildās. Trūkstoši vajadzīgie laika dati atliek pievienošanos.

Dažāda ilguma izaicinājumiem 75 % bieži ir vieglāk saprast nekā vienu fiksētu nobīdi pēc sākuma. Tas ir laika piemērs, nevis garantija, ka vēl būs vieta un derīgi foto.

## Monētu limiti un gaidāmo izaicinājumu logs

| Nosaukums un atslēga | Noklusējums un robežas | Tvērums, nozīme un piemērs |
|---|---|---|
| Maks. monētu par izaicinājumu — `autoJoinMaxCoins` | 0; vesels skaitlis 0–1 000 000 monētu | Atsevišķi piemērojams izaicinājumam. `0` atļauj tikai bezmaksas pievienošanos. `20` atļauj cenu līdz 20, ievērojot cikla budžetu un atlikumu. |
| Monētu budžets ciklā — `autoJoinCycleCoinBudget` | 0; vesels skaitlis 0–1 000 000 monētu | Kopējs. `0` izslēdz maksas automātisko pievienošanos. `40` ierobežo vienu pievienošanās ciklu ar 40 monētām. |
| Cik stundas uz priekšu rādīt gaidāmos izaicinājumus — `discoverUpcomingHours` | 24; vesels skaitlis 0–168 stundas | Kopējs. Nosaka, cik tālu uz priekšu rādīt vēl nesāktos izaicinājumus. `0` rāda tikai atvērtos. |

Maksas automatizācijai abiem monētu limitiem jābūt virs nulles. Cikla budžets nav visu turpmāko tēriņu limits. Manuāli apstiprināta pievienošanās izmanto savu apstiprināto cenu.

Pirms jaunas maksas atbloķēšanas lietotne izvēlas foto un pārbauda faktisko cenu. Neskaidrs maksājums saglabā maksājuma atmiņu. **I wasn’t charged** to noņem un var atļaut maksāt vēlreiz, tādēļ vispirms pārbaudi GuruShots.

## Divi praktiski varianti

Tikai izvēlētajiem foto sagatavo sarakstu, ieslēdz tikai tā izmantošanu un saglabāto secību, tad automātisko iesniegšanu. Ja pārējām vietām jāpaliek tukšām, ārkārtas iesniegšanu uzstādi uz 0. Manuālās darbības joprojām var izvēlēties citādi.

Bezmaksas vēlai pievienošanai ieslēdz automātisko pievienošanos, norādi 75 % pagājušā laika, pārējos laikus atstāj uz 0 un abus monētu limitus uz 0. Pārbaudi atbilstošos noteikumus: augstāka laiku grupa vai skaidra pievienošanās atļauja var mainīt rezultātu.

## Saistītās lapas

[Foto izvēle un iesniegšana](LV-Photos-and-Submission) · [Pievienošanās izaicinājumiem](LV-Joining-Challenges) · [Izaicinājumu noteikumi un profili](LV-Challenge-Rules-and-Profiles) · [Scenāriji](LV-Scenarios)
