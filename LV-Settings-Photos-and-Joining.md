# Foto un pievienošanās uzstādījumi

[Home](Home) · [English](EN-Settings-Photos-and-Joining)

Šie uzstādījumi vada foto izvēli, iesniegšanu un pievienošanos jauniem izaicinājumiem. Noklusējumi attiecas uz **1.15.8-beta.0**, nevis garantē stabilās **1.15.7** versijas darbību.

Projekts ir neatkarīgs. Tas nav saistīts ar GuruShots, un GuruShots to neatbalsta un nesponsorē. Automatizācija var izraisīt konta ierobežošanu vai darbības apturēšanu. Darbini vienu balsošanas instanci.

## Foto un pievienošanās vadīklu atvēršana

Atver zobratu **Uzstādījumi → Foto**. Foto izvēlei un iesniegšanai atrodi **Automātiskā iesniegšana**, bet pievienošanai — **Automātiskā pievienošanās**. Maini tālāk aprakstītās vadīklas un nospied **Saglabāt**. Vienam jau pievienotam izaicinājumam izmanto tā paša uzstādījumus. Lai sāktu automātiskos ciklus, galvenajā ekrānā nospied **Sākt automātisko balsošanu**.

## Tvērums, vērtības un mantošana

Ja nav norādes “kopējs”, katram uzstādījumam ir kopējais noklusējums un iespēja norādīt vērtību noteikumā, profilā vai konkrētam izaicinājumam. Jau pievienotam izaicinājumam visaugstākā prioritāte ir aktīvās scenārija fāzes vērtībām. Tālāk seko paša izaicinājuma vērtības, atbilstošie noteikumi un profils, tad kopējie un iebūvētie noklusējumi.

Pirms pievienošanās lietotne nosaka pievienošanās slēdzi, atlases filtrus, laikus un viena izaicinājuma monētu limitu no piemērojamajiem noteikumiem un profiliem, tad kopējiem noklusējumiem. Šiem laukiem tā neizmanto atsevišķi saglabātās vērtības izaicinājumam, kuram vēl neesi pievienojies. Atklāto izaicinājumu skatā saglabātā foto izvēle un **Tikai manuāli** joprojām darbojas. Piemēram, vienam nosaukumam izveido noteikumu ar 75 % pievienošanās laiku.

Scenārija foto saraksts neizvēlas pirmo foto pirms pievienošanās. Tam izmanto atklāto izaicinājumu sarakstā saglabāto izvēli, piemērojamos noteikumus un kopējos noklusējumus.

Slēdžus ieslēdz vai izslēdz. Noņem nevajadzīgās laika rindas, lai apturētu šos sākumus. Izaicinājuma paša tukša izvēle var apturēt mantotu priekšroku. Foto izvēles notīrīšana atklāto izaicinājumu logā savukārt atjauno mantoto sarakstu.

Lapas beigās aprakstīto kopējo gaidāmo izaicinājumu periodu meklē **Uzstādījumi → Pamata → Vispārīgi**.

## Iesniegšanas slēdži un laiki

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/auto-submit.png)

| Uzstādījums | Noklusējums un robežas | Nozīme un piemērs |
|---|---|---|
| Automātiski iesniegt trūkstošos foto | Izslēgts; slēdzis | Ieslēdz parasto plānoto iesniegšanu brīvajās vietās. Izmanto izaicinājumam, kurā vēlāk jāpapildina iesniegumi. |
| Automātiskās iesniegšanas grafiks | Foto 2: 0 stundas 30 minūtes; Foto 3: 0 stundas 20 minūtes; Foto 4: 0 stundas 10 minūtes. Katrai rindai atļautas līdz 720 stundām, minūtes 0–59 un kopējais ilgums ne vairāk par 720 stundām. | Ievadi, cik ilgi pirms beigām lietotnei jāsasniedz vismaz šāds foto skaits. Abi lauki uz nulles noņem rindas paša sākumu. Piemēram, Foto 3 ar 0 stundām 20 minūtēm pieprasa vismaz trīs foto pēdējās 20 minūtēs. |
| Automātiskās iesniegšanas pulksteņa laiki | Nav laiku; līdz sešiem dažādiem ikdienas laikiem no 00:00 līdz 23:59. | Katram laikam izmanto **Pievienot laiku**, piemēram, 07:00 un 19:00. Tie izmanto lietotnes laika joslu. Visu rindu noņemšana aptur pulksteņa sākumus. |
| Automātiskās iesniegšanas pulksteņa logs (minūtes) | 60; vesels skaitlis 5–720 minūtes | Katra pulksteņa loga ilgums. Pie 07:00 un 60 cikli šajā stundā var pievienot foto. Vajag ieslēgtu automātisko iesniegšanu un vismaz vienu pulksteņa laiku. |
| Ārkārtas iesniegšana | 0 stundas un 5 minūtes; veselas stundas un minūtes, minūtes 0–59. Stundu maksimums nav parādīts. | Izmanto noslēguma intervālu ārkārtas iesniegšanai un Boost/Turbo izņēmumiem. Izvēlies 0 stundas un 0 minūtes, lai izslēgtu abus. Piemēram, 0 stundas un 5 minūtes nozīmē pēdējās piecas minūtes. |

Katru pulksteņa laiku pievieno atsevišķā rindā. Nepievieno 07:00 divreiz; atkārtotus laikus nepieņem. Rīta un vakara logam pievieno vienu rindu 07:00 un otru 19:00.

Foto grafika laiks 0 stundas un 0 minūtes noņem rindas paša sākumu. Vēlāka rinda joprojām var pieprasīt tik daudz iesniegumu, ka aizpildās arī šī vieta. Foto var pieprasīt arī pulksteņa logi un ārkārtas iesniegšana.

Parastā iesniegšana pievieno ne vairāk kā vienu foto ciklā. Pulksteņa logs tiecas aizņemt visas atļautās vietas. Relatīvais un pulksteņa grafiks papildina viens otru: darbojas lielākais pašlaik pieprasītais iesniegumu skaits.

Mazākiem izaicinājumiem noklusējuma grafiks nobīdās. Divu foto izaicinājumā otrais izmanto pēdējo 10 minūšu robežu. Trīs foto izaicinājumā otrais un trešais izmanto pēdējās divas robežas. Nokavētu mērķi lietotne panāk pa vienam foto ciklā.

Tukšs relatīvais grafiks neizslēdz pulksteņa logus vai ārkārtas iesniegšanu. Automātiskās iesniegšanas izslēgšana neizslēdz manuālās pogas, tiešas scenāriju darbības, jauna foto Boost/Turbo ceļus vai ārkārtas iesniegšanu.

Izvēlies **Ārkārtas iesniegšanu**, kas nav garāka par **Pēdējās minūtes slieksni**, lai visā logā būtu biežākas pārbaudes. Piemēram, 0 stundas un 5 minūtes ietilpst 10 minūšu noslēgumā. Aizvērta lietotne termiņā nedarbojas.

## Foto tagi un atkāpes

Atver **Uzstādījumi → Foto → Automātiskā iesniegšana** vai izaicinājuma paša uzstādījumus. Attiecīgajā laukā ievadi tagus ar komatiem. Ja vajag, maini atkāpes slēdzi un nospied **Saglabāt**.

| Uzstādījums | Noklusējums un robežas | Nozīme un piemērs |
|---|---|---|
| Obligātie tagi | Tukšs; līdz 50 netukšiem tekstiem, katrs 1–50 rakstzīmes | Prasa visu tagu atbilstību. Norādi `bird` un `water`, ja abiem jābūt foto tagos. |
| Vēlamie tagi | Tukšs; tās pašas robežas | Priekšroka bez obligātas prasības. Pievieno `sunset`, ja tas ir vēlams, bet citi foto nav jāizslēdz. |
| Iesniegt arī bez tagu sakritības | Ieslēgts; slēdzis | Atļauj atkāpi, ja nekas neiztur obligātos tagus. Izslēdz, ja tā vietā jāatstāj tukša vieta. Ārkārtas iesniegšana var apiet obligātos filtrus. |
| Ignorēt šos vārdus izaicinājumu nosaukumos | Pilnais saraksts zemāk; tās pašas tagu saraksta robežas | Pirms tēmas noteikšanas noņem raksturojošus vārdus. Izņem vārdu, ja tas pats ir tēma. |

Pilnais noklusējuma ignorējamo vārdu saraksts:

`epic`, `dramatic`, `captivating`, `fascinating`, `powerful`, `beautiful`, `amazing`, `stunning`, `incredible`, `breathtaking`, `gorgeous`, `glorious`, `spectacular`, `magical`, `majestic`, `striking`, `wonderful`, `awesome`, `lovely`, `perfect`, `ultimate`, `extreme`, `favorite`, `favourite`, `melodic`, `little`, `creative`, `creatively`.

Nosaukumā “Epic Lighthouses” vārda `epic` ignorēšana palīdz meklēt bākas. Nepievieno īstu tēmu tikai tāpēc, ka attiecīgais vārds dažreiz darbojas kā īpašības vārds.

Noteikumu obligātie un vēlamie tagi var tikt pievienoti faktiskajiem sarakstiem. Šie ir foto tagi. Tālāk aprakstītie pievienošanās tagi pieder pašam izaicinājumam.

## Izvēlētie foto un tēmas aizsardzība

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/chosen-photos.png)

| Uzstādījums | Noklusējums un robežas | Nozīme un piemērs |
|---|---|---|
| Izvēlētie foto | Nav izvēlētu foto; līdz 20 dažādiem foto. | Nospied **Izvēlēties foto**, atlasi vajadzīgos bibliotēkas foto, apstiprini izvēli un saglabā uzstādījumus. Piemēram, sagatavo ainavu foto ainavu izaicinājumam. Pieejamība joprojām ir svarīga. |
| Iesniegt tikai izvēlētos foto | Izslēgts; slēdzis | Ja darbojas izvēlēto saraksts, parastā automātiskā pievienošanās un iesniegšana izmanto tikai derīgus foto no tā. Ieslēdz, ja nevēlies parastu automātisku aizvietošanu ar citu bibliotēkas foto. |
| Izmantot izvēlētos foto tādā secībā, kādā tos izvēlējos | Izslēgts; slēdzis | Izmanto pirmo derīgo foto saglabātajā secībā, nevis vērtē izvēlētos savā starpā. Noder plānotai iesniegumu secībai. Bez saraksta neko nemaina. |
| Saudzēt automātiski iesniegtos foto bez skaidras atbilstības | Ieslēgts; slēdzis | Dažos gadījumos neizmanto Boost vai Turbo automātiski iesniegtiem foto, kas varētu neatbilst izaicinājuma tēmai. Atstāj ieslēgtu, ja vēlies šo aizsardzību. Tālāk norādītie izņēmumi joprojām darbojas. |

Izvēlētajiem foto joprojām jāatbilst izaicinājuma dalības prasībām. Lai lietotne drīkstētu iesniegt foto bez visiem obligātajiem tagiem, jābūt ieslēgtam **Iesniegt arī bez tagu sakritības**. Ja ieslēgts **Iesniegt tikai izvēlētos foto**, lietotne meklē visu obligāto tagu sakritību tikai izvēlētajā sarakstā. Citādi tā apsver iesniegšanai arī citus foto. Ja foto ārpus izvēlētā saraksta atbilst visiem obligātajiem tagiem, lietotne neatceļ šīs prasības neatbilstošam izvēlētajam foto.

Lietotne izņem iesniegtos foto tikai no paša izaicinājuma izvēlēto foto saraksta, ja nav ieslēgta iesniegšana tikai no šī saraksta. Kad paša izaicinājuma saraksts iztukšojas, lietotne to noņem un var atsākties mantošana. Mantotos sarakstus lietotne nemaina. Ja atļauti tikai izvēlētie foto, saraksts paliek un jau iesniegtos foto izlaiž. Saraksts nerezervē vienu foto vairākiem izaicinājumiem.

**Iesniegt tikai izvēlētos foto** ierobežo atlasi tikai tad, ja ir piemērojams izvēlēto foto saraksts. Manuālā pievienošanās, foto pievienošanas pogas, ārkārtas iesniegšana, manuālie ieteikumi un jau apmaksātas pievienošanās atkārtota iesniegšana var izmantot citus foto. **Tikai manuāli** joprojām aptur automātisku atkopšanas iesniegšanu. Automātiskā apmaiņa un scenārija labākā pieejamā foto atlase ievēro izvēlēto foto ierobežojumu; scenārijs ar tieši norādītu atcerētu foto izmanto to. Pirms paļaujies uz tukšām vietām, izlasi foto ceļvedi.

Šī aizsardzība attiecas uz foto atbilstību izaicinājuma tēmai. Attēla pārbaude bez atbildes neapstiprina atbilstību: lietotne var salīdzināt arī foto aprakstošo vārdu nozīmi un tēmas tagus ar izaicinājuma tēmu. Tāpēc tā var uzskatīt foto par iespējami neatbilstošu arī bez attēla pārbaudes, tostarp lite būvē. Paša izvēlētie un manuāli iesniegtie foto ir izņēmumi. Ja nav apstiprinājuma par pašu iesniegšanu, pirms atkārtota mēģinājuma pārbaudi izaicinājumu; šis uzstādījums nepasaka, vai iesniegšana izdevās.

Boost gadījumā šī aizsardzība neaptur foto, kas piesprausts Boost, foto, ko izvēlas, kad Turbo vairs to nerezervē, pieejamu Boost ar savu derīguma termiņu vai darbību izaicinājuma ārkārtas iesniegšanas logā. Turbo gadījumā izņēmums ir Turbo piesprausts foto vai darbība šajā ārkārtas logā. Šie izņēmumi negarantē darbības izpildi.

## Automātiskā pievienošanās un atlases filtri

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/auto-join.png)

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/discover.png)

| Uzstādījums | Noklusējums un vērtības | Nozīme un piemērs |
|---|---|---|
| Automātiski pievienoties izaicinājumiem | Izslēgts; slēdzis | Automātiskajos ciklos atrod un pievieno atbilstošus atvērtus izaicinājumus. Sāc ar šauru noteikumu. |
| Tikai šiem tipiem | Tukšs teksts; tipi ar komatiem | Tukšs nozīmē visus. `flash,exhibition` parasto atlasi ierobežo ar šiem tipiem. |
| Nekad nepievienoties šiem tipiem | Tukšs teksts; tipi ar komatiem | Izslēdz tipus. `flash` izslēdz Flash arī bez iekļaujoša saraksta. |
| Tikai izaicinājumi ar tagiem | Tukšs teksts; izaicinājumu tagi ar komatiem | Iekļauj izaicinājumus ar atbilstošu tagu. Izmanto vēlamajai izstādei redzamo tagu. Tukšs neprasa tagu. |
| Nekad izaicinājumi ar tagiem | Tukšs teksts; izaicinājumu tagi ar komatiem | Izslēdz atbilstošus tagus. Norādi nevēlamajai grupai redzamo tagu. Tukšs neko neizslēdz. |

Attiecīgajos teksta laukos ievadi faktiskos izaicinājumu tipus vai tagus ar komatiem. Burtu reģistrs un atstarpes ap ierakstu sakritību nemaina. Šiem laukiem nav parādīts rakstzīmju limits. Nospied **Saglabāt**.

Apzināta noteikuma atļauja var apiet gan iekļaujošos, gan izslēdzošos tipu un tagu sarakstus. Profila piešķiršana tikai pēc tipa, foto skaita vai ilguma pati par sevi šādu atkāpi nedod. Laika, monētu un atbilstības pārbaudes paliek spēkā.

Tikai manuāli aptur automātisko pievienošanos. Gaidāmam izaicinājumam automātiski nepievienojas pirms tā atvēršanas.

## Pievienošanās laiki

Atver **Uzstādījumi → Foto → Automātiskā pievienošanās**. Abām ilguma vadīklām izmanto veselas stundas un minūtes, bet pagājušajam laikam — veselus procentus. Nospied **Saglabāt**.

| Uzstādījums | Noklusējums un robežas | Nozīme un piemērs |
|---|---|---|
| Pievienoties pēc stundām no sākuma | 0 stundas un 0 minūtes; līdz 720 stundām, minūtes 0–59, kopā ne vairāk par 720 stundām. | Ievadi gaidīšanu pēc sākuma, piemēram, 6 stundas un 0 minūtes. Abi lauki uz nulles noņem šo nosacījumu. |
| Pievienoties pēc % no izaicinājuma | 0; 0–99 % | Gaida attiecīgo ilguma daļu. `75` nozīmē pēdējo ceturtdaļu. `0` izslēdz šo nosacījumu. |
| Pievienoties tikai tuvu beigām | 0 stundas un 0 minūtes; līdz 720 stundām, minūtes 0–59, kopā ne vairāk par 720 stundām. | Ievadi intervālu pirms beigām, piemēram, 2 stundas un 30 minūtes. Abi lauki uz nulles noņem šo nosacījumu. |

Darbojas tikai pirmais pozitīvais nosacījums: pēc sākuma, pagājušie procenti, tad pirms beigām. Visas nulles ļauj pievienoties, tiklīdz pārējais atbilst.

Trīs vērtības manto kā vienu grupu. Skaidra nulle augstākā noteikumā var atcelt mantoto gaidīšanu. Gaidīšanu pēc sākuma ierobežo līdz 99 % no zināmā izaicinājuma ilguma. Logs pirms beigām šo ierobežojumu neizmanto. Piemēram, divu stundu izaicinājumā sešu stundu gaidīšana ļauj pievienoties pēc aptuveni 118,8 minūtēm. Sešu stundu logs pirms beigām ļauj pievienoties jau pēc atvēršanas, ja pārējie nosacījumi izpildās. Trūkstoši vajadzīgie laika dati atliek pievienošanos.

Dažāda ilguma izaicinājumiem 75 % bieži ir vieglāk saprast nekā vienu fiksētu nobīdi pēc sākuma. Tas ir laika piemērs, nevis garantija, ka vēl būs vieta un derīgi foto.

## Monētu limiti un gaidāmo izaicinājumu logs

| Uzstādījums | Noklusējums un robežas | Tvērums, nozīme un piemērs |
|---|---|---|
| Maks. monētu par izaicinājumu | 0; vesels skaitlis 0–1 000 000 monētu | Atsevišķi piemērojams izaicinājumam. `0` atļauj tikai bezmaksas pievienošanos. `20` atļauj cenu līdz 20, ievērojot cikla budžetu un atlikumu. |
| Monētu budžets ciklā | 0; vesels skaitlis 0–1 000 000 monētu | Kopējs. `0` izslēdz maksas automātisko pievienošanos. `40` ierobežo vienu pievienošanās ciklu ar 40 monētām. |
| Cik stundas uz priekšu rādīt gaidāmos izaicinājumus | 24; veselas stundas 0–168; kopējs. | Atver **Uzstādījumi → Pamata → Vispārīgi**. Piemēram, izvēlies 48, lai rādītu divu dienu laikā sākošos izaicinājumus. Nulle rāda tikai atvērtos. Saglabā un atver izaicinājumu atrašanas skatu. |

Maksas automatizācijai abiem monētu limitiem jābūt virs nulles. Cikla budžets nav visu turpmāko tēriņu limits. Manuāli apstiprināta pievienošanās izmanto savu apstiprināto cenu.

Pirms jaunas maksas pievienošanās lietotne izvēlas foto un pārbauda cenu. Neskaidru maksājumu atceras un ieskaita cikla budžetā tāpat kā apstiprinātu. Atklāto izaicinājumu skatā **Mēģināt iesniegt vēlreiz** atkārto foto iesniegšanu bez jaunas samaksas, kamēr maksājuma ieraksts paliek. **Monētas netika ieturētas** izmanto tikai pēc pārbaudes GuruShots, kas apstiprina, ka samaksas nebija: ieraksta noņemšana var atļaut jaunu maksājumu. Nenolasāma maksājuma informācija aptur jaunu automātisku maksājumu.

## Divi praktiski varianti

Tikai izvēlētajiem foto sagatavo sarakstu, ieslēdz tikai tā izmantošanu un saglabāto secību, tad automātisko iesniegšanu. Ja pārējām vietām jāpaliek tukšām, ārkārtas iesniegšanu uzstādi uz 0. Manuālās darbības joprojām var izvēlēties citādi.

Bezmaksas vēlai pievienošanai ieslēdz automātisko pievienošanos, norādi 75 % pagājušā laika, pārējos laikus atstāj uz 0 un abus monētu limitus uz 0. Pārbaudi atbilstošos noteikumus: augstāka laiku grupa vai skaidra pievienošanās atļauja var mainīt rezultātu.

## Saistītās lapas

[Foto izvēle un iesniegšana](LV-Photos-and-Submission) · [Pievienošanās izaicinājumiem](LV-Joining-Challenges) · [Izaicinājumu noteikumi un profili](LV-Challenge-Rules-and-Profiles) · [Scenāriji](LV-Scenarios)
