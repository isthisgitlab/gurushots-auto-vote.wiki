# Foto un pievienošanās uzstādījumi

[Home](Home) · [English](EN-Settings-Photos-and-Joining)

Šie uzstādījumi nosaka, kā lietotne izvēlas un iesniedz foto un pievienojas jauniem izaicinājumiem. Noklusējuma vērtības attiecas uz [pamācībā norādīto versiju](Home#versiju-tvērums).

Projekts ir neatkarīgs. Tas nav saistīts ar GuruShots, un GuruShots to neatbalsta un nesponsorē. Automatizācija var izraisīt konta ierobežošanu vai darbības apturēšanu. Vienam kontam vienlaikus ļauj balsot tikai vienai lietotnei.

## Foto un pievienošanās vadīklu atvēršana

Nospied zobrata pogu un atver **Uzstādījumi → Foto**. Foto izvēlei un iesniegšanai atrodi **Automātiskā iesniegšana**, bet pievienošanai — **Automātiskā pievienošanās**. Maini tālāk aprakstītos uzstādījumus un nospied **Saglabāt**. Lai mainītu vienu izaicinājumu, kuram jau esi pievienojies, atver tā uzstādījumus. Lai sāktu automātiskos ciklus, galvenajā ekrānā nospied **Sākt automātisko balsošanu**.

## Uz ko attiecas vērtības un kā tās izvēlas

Ja nav norādes “kopējs”, katram uzstādījumam ir kopēja noklusējuma vērtība, ko var mainīt noteikumā, profilā vai konkrētam izaicinājumam. Izaicinājumā, kuram jau esi pievienojies, lietotne vispirms izmanto aktīvās scenārija fāzes vērtību. Ja fāze vērtību nenosaka, tālākā secība ir: paša izaicinājuma vērtības, atbilstošie noteikumi un profils, tad kopējie un lietotnē iebūvētie noklusējumi.

Pirms pievienošanās lietotne izvēlas pievienošanās slēdža, atlases filtru, laiku un viena izaicinājuma monētu limita vērtības no atbilstošajiem noteikumiem un profiliem. Ja tur vērtības nav, tā izmanto kopējos noklusējumus. Šiem laukiem lietotne neizmanto pašam izaicinājumam saglabātās vērtības, kamēr vēl neesi tam pievienojies. Atklāto izaicinājumu skatā saglabātā foto izvēle un **Tikai manuāli** joprojām darbojas. Piemēram, konkrētam nosaukumam izveido noteikumu ar 75 % pievienošanās laiku.

Pirms pievienošanās pirmo foto neizvēlas no scenārija foto saraksta. Lietotne izmanto atklāto izaicinājumu sarakstā saglabāto foto izvēli, atbilstošos noteikumus un kopējos noklusējumus.

Slēdžus ieslēdz vai izslēdz. Noņem nevajadzīgās laika rindas, lai lietotne nesāktu darbību šajos laikos. Ja paša izaicinājuma uzstādījumā norādi tukšu izvēli, tā var atcelt no noteikuma, profila vai kopējiem uzstādījumiem saņemto priekšroku. Savukārt, notīrot foto izvēli atklāto izaicinājumu logā, atkal sāk darboties no noteikuma, profila vai kopējiem uzstādījumiem saņemtais saraksts.

Lapas beigās aprakstīto kopējo gaidāmo izaicinājumu periodu meklē **Uzstādījumi → Pamata → Vispārīgi**.

## Iesniegšanas slēdži un laiki

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/auto-submit.png)

| Uzstādījums | Noklusējums un robežas | Nozīme un piemērs |
|---|---|---|
| Automātiski iesniegt trūkstošos foto | Izslēgts; slēdzis | Ieslēdz parasto plānoto iesniegšanu brīvajās vietās. Izmanto izaicinājumam, kurā vēlāk jāiesniedz papildu foto. |
| Automātiskās iesniegšanas grafiks | Foto 2: 0 stundas 30 minūtes; Foto 3: 0 stundas 20 minūtes; Foto 4: 0 stundas 10 minūtes. Katrai rindai atļautas līdz 720 stundām, minūtes 0–59 un kopējais ilgums ne vairāk par 720 stundām. | Ievadi, cik ilgi pirms beigām izaicinājumā jābūt vismaz norādītajam foto skaitam. Ja abos laukos ir nulle, šī rinda pati nenosaka iesniegšanas sākumu. Piemēram, Foto 3 ar 0 stundām 20 minūtēm prasa vismaz trīs foto pēdējās 20 minūtēs. |
| Automātiskās iesniegšanas pulksteņa laiki | Nav laiku; līdz sešiem dažādiem ikdienas laikiem no 00:00 līdz 23:59. | Katram laikam nospied **Pievienot laiku**, piemēram, norādi 07:00 un 19:00. Tie darbojas pēc lietotnes laika joslas. Noņem visas rindas, lai izslēgtu iesniegšanu pēc ikdienas laikiem. |
| Automātiskās iesniegšanas pulksteņa logs (minūtes) | 60; vesels skaitlis 5–720 minūtes | Nosaka, cik ilgi pēc katra ikdienas laika drīkst iesniegt foto. Ja sākums ir 07:00 un ilgums 60, cikli šajā stundā var iesniegt foto. Jābūt ieslēgtai automātiskajai iesniegšanai un norādītam vismaz vienam ikdienas laikam. |
| Ārkārtas iesniegšana | 0 stundas un 5 minūtes; veselas stundas un minūtes, minūtes 0–59. Stundu maksimums nav parādīts. | Nosaka periodu pirms beigām ārkārtas iesniegšanai un Boost/Turbo izņēmumiem. Izvēlies 0 stundas un 0 minūtes, lai izslēgtu abus. Piemēram, 0 stundas un 5 minūtes nozīmē pēdējās piecas minūtes. |

Katru pulksteņa laiku pievieno atsevišķā rindā. Nepievieno 07:00 divreiz; atkārtotus laikus nepieņem. Rīta un vakara logam pievieno vienu rindu 07:00 un otru 19:00.

Ja foto grafika rindā ir 0 stundas un 0 minūtes, tā pati nenosaka iesniegšanas sākumu. Vēlāka rinda joprojām var prasīt tik daudz foto, ka aizpildās arī šī vieta. Foto iesniegšanu var prasīt arī ikdienas laiki un ārkārtas iesniegšana.

Parastā iesniegšana pievieno ne vairāk kā vienu foto ciklā. Iesniegšana pēc ikdienas laika paredz aizpildīt visas atļautās vietas. Grafiks pirms izaicinājuma beigām un ikdienas laiki papildina viens otru: lietotne izmanto lielāko foto skaitu, ko pašlaik prasa kāds no tiem.

Izaicinājumos ar mazāk foto noklusējuma grafiks pielāgojas foto skaitam. Divu foto izaicinājumā otro foto paredzēts iesniegt pēdējās 10 minūtēs. Trīs foto izaicinājumā otrajam un trešajam foto izmanto pēdējās divas grafika robežas. Ja vajadzīgais foto skaits nav sasniegts laikā, lietotne to papildina pa vienam foto ciklā.

Tukšs grafiks pirms izaicinājuma beigām neizslēdz iesniegšanu ikdienas laikos vai ārkārtas iesniegšanu. Izslēdzot parasto automātisko iesniegšanu, joprojām darbojas manuālās pogas, tiešas scenāriju darbības, jauna foto iesniegšana Boost vai Turbo izmantošanai un ārkārtas iesniegšana.

Laukā **Ārkārtas iesniegšana** izvēlies ilgumu, kas nav garāks par laukā **Pēdējās minūtes slieksnis** norādīto ilgumu, lai visā ārkārtas periodā būtu biežākas pārbaudes. Piemēram, 0 stundas un 5 minūtes ietilpst 10 minūšu noslēguma periodā. Ja lietotne ir aizvērta, tā šajā laikā nedarbojas.

## Foto tagi un atkāpes

Atver **Uzstādījumi → Foto → Automātiskā iesniegšana** vai paša izaicinājuma uzstādījumus. Attiecīgajā laukā ievadi tagus, atdalot tos ar komatiem. Ja vajag, maini **Iesniegt arī bez tagu sakritības** un nospied **Saglabāt**.

| Uzstādījums | Noklusējums un robežas | Nozīme un piemērs |
|---|---|---|
| Obligātie tagi | Tukšs; līdz 50 netukšiem tekstiem, katrs 1–50 rakstzīmes | Foto jābūt visiem norādītajiem tagiem. Norādi `bird` un `water`, ja abiem jābūt foto tagos. |
| Vēlamie tagi | Tukšs; tās pašas robežas | Dod priekšroku foto ar šiem tagiem, bet neprasa to obligātu sakritību. Pievieno `sunset`, ja tas ir vēlams, bet citi foto nav jāizslēdz. |
| Iesniegt arī bez tagu sakritības | Ieslēgts; slēdzis | Atļauj iesniegt foto bez visu obligāto tagu sakritības, ja neviens foto tiem visiem neatbilst. Izslēdz, ja tā vietā jāatstāj tukša vieta. Ārkārtas iesniegšana var apiet obligātos filtrus. |
| Ignorēt šos vārdus izaicinājumu nosaukumos | Pilnais saraksts zemāk; tās pašas tagu saraksta robežas | Nosakot tēmu, neņem vērā šos raksturojošos vārdus. Izņem vārdu no saraksta, ja tas pats nosauc tēmu. |

Pilnais noklusējuma ignorējamo vārdu saraksts:

`epic`, `dramatic`, `captivating`, `fascinating`, `powerful`, `beautiful`, `amazing`, `stunning`, `incredible`, `breathtaking`, `gorgeous`, `glorious`, `spectacular`, `magical`, `majestic`, `striking`, `wonderful`, `awesome`, `lovely`, `perfect`, `ultimate`, `extreme`, `favorite`, `favourite`, `melodic`, `little`, `creative`, `creatively`.

Nosaukumā “Epic Lighthouses” vārda `epic` ignorēšana palīdz meklēt bākas. Nepievieno ignorējamo vārdu sarakstam pašu tēmas vārdu tikai tāpēc, ka tas dažreiz lietots kā īpašības vārds.

Noteikumos norādītos obligātos un vēlamos tagus lietotne var pievienot izmantotajiem sarakstiem. Šeit runa ir par foto tagiem. Tālāk aprakstītie pievienošanās tagi attiecas uz pašu izaicinājumu.

## Izvēlētie foto un tēmas aizsardzība

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/chosen-photos.png)

| Uzstādījums | Noklusējums un robežas | Nozīme un piemērs |
|---|---|---|
| Izvēlētie foto | Nav izvēlētu foto; līdz 20 dažādiem foto. | Nospied **Izvēlēties foto**, atlasi vajadzīgos bibliotēkas foto, apstiprini izvēli un saglabā uzstādījumus. Piemēram, sagatavo ainavu foto ainavu izaicinājumam. Pieejamība joprojām ir svarīga. |
| Iesniegt tikai izvēlētos foto | Izslēgts; slēdzis | Ja izaicinājumam ir spēkā izvēlēto foto saraksts, parastā automātiskā pievienošanās un iesniegšana izmanto tikai derīgus foto no šī saraksta. Ieslēdz, ja nevēlies, lai lietotne šo darbību laikā tā vietā automātiski izvēlētos citu bibliotēkas foto. |
| Izmantot izvēlētos foto tādā secībā, kādā tos izvēlējos | Izslēgts; slēdzis | Izmanto pirmo derīgo foto saglabātajā secībā, nevis vērtē izvēlētos savā starpā. Noder plānotai iesniegumu secībai. Bez saraksta neko nemaina. |
| Saudzēt automātiski iesniegtos foto bez skaidras atbilstības | Ieslēgts; slēdzis | Dažos gadījumos neizmanto Boost vai Turbo automātiski iesniegtiem foto, kas varētu neatbilst izaicinājuma tēmai. Atstāj ieslēgtu, ja vēlies šo aizsardzību. Tālāk norādītie izņēmumi joprojām darbojas. |

Izvēlētajiem foto joprojām jāatbilst izaicinājuma dalības prasībām. Lai lietotne drīkstētu iesniegt foto bez visiem obligātajiem tagiem, jābūt ieslēgtam **Iesniegt arī bez tagu sakritības**. Ja ieslēgts **Iesniegt tikai izvēlētos foto**, lietotne meklē visu obligāto tagu sakritību tikai izvēlētajā sarakstā. Citādi tā apsver iesniegšanai arī citus foto. Ja foto ārpus izvēlētā saraksta atbilst visiem obligātajiem tagiem, lietotne neatceļ šīs prasības neatbilstošam izvēlētajam foto.

Ja nav ieslēgta iesniegšana tikai no izvēlēto foto saraksta, lietotne pēc iesniegšanas izņem foto no pašam izaicinājumam saglabātā saraksta. Kad tas iztukšojas, lietotne sarakstu noņem un var atkal izmantot sarakstu no pārējiem uzstādījumiem atbilstoši iepriekš aprakstītajai prioritātei. Šos pārējos sarakstus lietotne nemaina. Ja atļauti tikai izvēlētie foto, saraksts paliek un lietotne izlaiž jau iesniegtos foto. Saraksts nerezervē foto izmantošanai vairākos izaicinājumos.

**Iesniegt tikai izvēlētos foto** ierobežo atlasi tikai tad, ja izaicinājumam ir spēkā izvēlēto foto saraksts. Manuālā pievienošanās, foto pievienošanas pogas, ārkārtas iesniegšana un manuālie ieteikumi var izmantot citus foto. Arī atkārtota iesniegšana pēc pievienošanās mēģinājuma, par kuru saglabāts monētu tēriņa ieraksts, var izmantot citus foto. Šāds ieraksts var nozīmēt arī to, ka tēriņa iznākums nav zināms. **Tikai manuāli** aptur arī automātisku atkārtotu iesniegšanu pēc šāda mēģinājuma. Automātiskā foto apmaiņa un labākā pieejamā foto izvēle scenārijā ievēro izvēlēto foto ierobežojumu. Ja scenārijā tieši norādīts iepriekš atcerēts foto, tas izmanto šo foto. Pirms paļaujies, ka vietas paliks tukšas, izlasi foto ceļvedi.

Šī aizsardzība attiecas uz foto atbilstību izaicinājuma tēmai. Ja attēla pārbaude nesniedz atbildi, atbilstība nav apstiprināta. Lietotne ar izaicinājuma tēmu var salīdzināt arī foto aprakstošo vārdu nozīmi un tēmas tagus. Tāpēc tā var uzskatīt foto par iespējami neatbilstošu arī bez attēla pārbaudes, tostarp lite versijā. Paša izvēlētie un manuāli iesniegtie foto ir izņēmumi. Ja nav apstiprinājuma par pašu iesniegšanu, pirms atkārtota mēģinājuma pārbaudi izaicinājumu. Šis uzstādījums nepasaka, vai iesniegšana izdevās.

Boost gadījumā šo aizsardzību nepiemēro, ja foto ir piesprausts Boost, foto izvēlas brīdī, kad Turbo vairs to nerezervē, ir pieejams Boost ar savu derīguma termiņu vai darbība notiek izaicinājuma ārkārtas iesniegšanas periodā. Turbo gadījumā izņēmums ir Turbo piesprausts foto vai darbība šajā ārkārtas periodā. Šie izņēmumi negarantē darbības izpildi.

## Automātiskā pievienošanās un atlases filtri

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/auto-join.png)

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/discover.png)

| Uzstādījums | Noklusējums un vērtības | Nozīme un piemērs |
|---|---|---|
| Automātiski pievienoties izaicinājumiem | Izslēgts; slēdzis | Automātiskajos ciklos atrod piemērotus atvērtus izaicinājumus un pievienojas tiem. Sāc ar šauru noteikumu. |
| Uzreiz pievienoties īsiem izaicinājumiem | Izslēgts (`false`); kopējs slēdzis; no versijas 1.16.2 | `autoJoinShortChallengesImmediately`: izaicinājumiem, kas ilgst mazāk nekā 24 stundas, pievienojas pirmajā piemērotajā ciklā, negaidot pievienošanās laiku un neprasot misiju. Izmanto kopējo ilgumu, nevis atlikušo laiku. Ja ilgums ir tieši 24 stundas vai ilgāks vai nav nolasāms, darbojas parastie laika nosacījumi. Pievienošanās slēdzis, atlase, **Tikai manuāli**, vietu un foto atbilstības pārbaudes un monētu limiti paliek spēkā. |
| Tikai šiem tipiem | Tukšs teksts; tipi ar komatiem | Tukšs nozīmē visus. `flash,exhibition` parasto atlasi ierobežo ar šiem tipiem. |
| Nekad nepievienoties šiem tipiem | Tukšs teksts; tipi ar komatiem | Izslēdz tipus. `flash` izslēdz Flash arī bez iekļaujoša saraksta. |
| Tikai izaicinājumi ar tagiem | Tukšs teksts; izaicinājumu tagi ar komatiem | Iekļauj izaicinājumus ar atbilstošu tagu. Izmanto vēlamajai izstādei redzamo tagu. Tukšs neprasa tagu. |
| Nekad izaicinājumi ar tagiem | Tukšs teksts; izaicinājumu tagi ar komatiem | Izslēdz atbilstošus tagus. Norādi nevēlamajai grupai redzamo tagu. Tukšs neko neizslēdz. |

Attiecīgajos teksta laukos ievadi faktiskos izaicinājumu tipus vai tagus ar komatiem. Burtu reģistrs un atstarpes ap ierakstu sakritību nemaina. Šiem laukiem nav parādīts rakstzīmju limits. Nospied **Saglabāt**.

Noteikumā skaidri norādīta pievienošanās atļauja var apiet gan atļauto, gan izslēgto tipu un tagu sarakstus. Profila piešķiršana tikai pēc tipa, foto skaita vai ilguma pati par sevi šādu izņēmumu nedod. Laika, monētu un atbilstības pārbaudes paliek spēkā.

Tikai manuāli aptur automātisko pievienošanos. Gaidāmam izaicinājumam automātiski nepievienojas pirms tā atvēršanas.

## Pievienošanās laiki

Atver **Uzstādījumi → Foto → Automātiskā pievienošanās**. Abām ilguma vadīklām izmanto veselas stundas un minūtes, bet pagājušajam laikam — veselus procentus. Nospied **Saglabāt**.

| Uzstādījums | Noklusējums un robežas | Nozīme un piemērs |
|---|---|---|
| Pievienoties pēc stundām no sākuma | 0 stundas un 0 minūtes; līdz 720 stundām, minūtes 0–59, kopā ne vairāk par 720 stundām. | Ievadi gaidīšanu pēc sākuma, piemēram, 6 stundas un 0 minūtes. Abi lauki uz nulles noņem šo nosacījumu. |
| Pievienoties pēc % no izaicinājuma | 0; 0–99 % | Gaida attiecīgo ilguma daļu. `75` nozīmē pēdējo ceturtdaļu. `0` izslēdz šo nosacījumu. |
| Pievienoties tikai tuvu beigām | 0 stundas un 0 minūtes; līdz 720 stundām, minūtes 0–59, kopā ne vairāk par 720 stundām. | Ievadi intervālu pirms beigām, piemēram, 2 stundas un 30 minūtes. Abi lauki uz nulles noņem šo nosacījumu. |

Kopējais slēdzis **Uzreiz pievienoties īsiem izaicinājumiem** atceļ šo trīs laika lauku gaidīšanu izaicinājumiem, kas ilgst mazāk nekā 24 stundas. Tas nemaina atļauto izaicinājumu atlasi vai monētu tēriņus. Skati [Pievienošanos izaicinājumiem](LV-Joining-Challenges#īsiem-izaicinājumiem-pievienojies-uzreiz).

Ja vairākos laika nosacījumos ir vērtība virs nulles, darbojas tikai pirmais šādā secībā: laiks pēc sākuma, pagājušie procenti, laiks pirms beigām. Ja visur ir nulle, lietotne var pievienoties, tiklīdz izpildās pārējie nosacījumi.

Visas trīs laika vērtības lietotne pārņem no viena uzstādījumu avota. Noteikumā ar augstāku prioritāti norādīta nulle var atcelt zemākas prioritātes uzstādījumos noteikto gaidīšanas laiku. Gaidīšanu pēc sākuma ierobežo līdz 99 % no zināmā izaicinājuma ilguma. Logs pirms beigām šo ierobežojumu neizmanto. Piemēram, divu stundu izaicinājumā sešu stundu gaidīšana ļauj pievienoties pēc aptuveni 118,8 minūtēm. Sešu stundu logs pirms beigām ļauj pievienoties jau pēc atvēršanas, ja pārējie nosacījumi izpildās. Trūkstoši vajadzīgie laika dati atliek pievienošanos.

Dažāda ilguma izaicinājumiem 75 % bieži ir vieglāk saprast nekā vienu fiksētu nobīdi pēc sākuma. Tas ir laika piemērs, nevis garantija, ka vēl būs vieta un derīgi foto.

## Monētu limiti un gaidāmo izaicinājumu logs

| Uzstādījums | Noklusējums un robežas | Uz ko attiecas, nozīme un piemērs |
|---|---|---|
| Maks. monētu par izaicinājumu | 0; vesels skaitlis 0–1 000 000 monētu | Var norādīt atsevišķi katram izaicinājumam. `0` atļauj pievienoties tikai bez monētu tērēšanas. `20` atļauj iztērēt līdz 20 monētām, ievērojot cikla budžetu un atlikumu. |
| Monētu budžets ciklā | 0; vesels skaitlis 0–1 000 000 monētu | Kopējs. `0` neļauj automātiski tērēt monētas pievienojoties. `40` ierobežo vienu pievienošanās ciklu ar 40 monētām. |
| Cik stundas uz priekšu rādīt gaidāmos izaicinājumus | 24; veselas stundas 0–168; kopējs. | Atver **Uzstādījumi → Pamata → Vispārīgi**. Piemēram, izvēlies 48, lai rādītu izaicinājumus, kas sāksies divu dienu laikā. Nulle rāda tikai atvērtos. Saglabā un atver izaicinājumu meklēšanas skatu. |

Lai lietotne drīkstētu automātiski tērēt monētas pievienojoties, abiem monētu limitiem jābūt virs nulles. Cikla budžets neierobežo visus turpmākos tēriņus kopā. Manuāla pievienošanās ievēro atsevišķi apstiprināto monētu skaitu.

Pirms pievienošanās, kurai vajadzīgas monētas, lietotne izvēlas foto un pārbauda vajadzīgo monētu skaitu. Tā saglabā arī mēģinājumu ar nezināmu tēriņa iznākumu un ieskaita to cikla budžetā tāpat kā apstiprinātu tēriņu. Atklāto izaicinājumu skatā **Mēģināt iesniegt vēlreiz** atkārto foto iesniegšanu, netērējot monētas vēlreiz, kamēr saglabāts šis ieraksts. **Monētas netika ieturētas** izmanto tikai pēc tam, kad GuruShots esi pārbaudījis un apstiprinājis, ka monētas nav iztērētas. Ieraksta noņemšana var atļaut tās iztērēt vēlreiz. Ja saglabātās ziņas par monētu tēriņu nevar nolasīt, lietotne neveic jaunu automātisku monētu tēriņu.

## Divi praktiski varianti

Ja vēlies izmantot tikai izvēlētos foto, sagatavo sarakstu, ieslēdz **Iesniegt tikai izvēlētos foto** un **Izmantot izvēlētos foto tādā secībā, kādā tos izvēlējos**, tad ieslēdz automātisko iesniegšanu. Ja pārējām vietām jāpaliek tukšām, ārkārtas iesniegšanai norādi 0. Manuālās darbības joprojām var izmantot citus foto.

Lai pievienotos vēlu un netērētu monētas, ieslēdz automātisko pievienošanos un norādi 75 % pagājušā laika. Pārējos laikus un abus monētu limitus atstāj uz 0. Pārbaudi atbilstošos noteikumus: laiku vērtības ar augstāku prioritāti vai skaidri norādīta pievienošanās atļauja var mainīt rezultātu.

## Saistītās lapas

[Foto izvēle un iesniegšana](LV-Photos-and-Submission) · [Pievienošanās izaicinājumiem](LV-Joining-Challenges) · [Izaicinājumu noteikumi un profili](LV-Challenge-Rules-and-Profiles) · [Scenāriji](LV-Scenarios)
