# Piemēri

[Home](Home) · [English](EN-Examples)

Šie piemēri parāda, kā uzstādījumi darbojas kopā. Vispirms izmēģini tos vienam izaicinājumam. Pirms izmanto tos plašāk, pārbaudi arī no citiem uzstādījumiem saņemtās vērtības, aktīvā scenārija uzstādījumus un žurnālu.

Lai izmēģinātu piemēru vienam izaicinājumam, kuram jau esi pievienojies, atver tā kartītes zobratu. Augšējās joslas zobrats Uzstādījumi maina kopējās vērtības visiem attiecīgajiem izaicinājumiem. Izmanto redzamos stundu, minūšu un procentu laukus, pēc tam nospied Saglabāt. Pulksteņa laiki atbilst lietotnes laika joslai. Lai lietotne rīkotos, tai jāspēj nolasīt dati, jābūt piemērotiem foto, tīkla savienojumam un ieslēgtai automātiskajai balsošanai. Tas negarantē darbību izdošanos vai rezultātus.

## Pirmā sesija ar manuālu vadību

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/login.png)

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/overview.png)

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/challenge-settings.png)

Mērķis: apskatīt vienu izaicinājumu un pašam veikt pirmo darbību.

1. Atver izaicinājuma kartītes zobratu → Pamata → Vispārīgi.
2. Ieslēdz Tikai manuāli un nospied Saglabāt.
3. Kartītē pārskati foto, redzamību un pieejamos resursus. Nospied Balsot, kad apzināti vēlies balsot līdz 100 %.
4. Atgriezies tajos pašos uzstādījumos un izslēdz Tikai manuāli tikai pēc automātisko darbību pārskatīšanas.

Gaidāmā darbība: šajā izaicinājumā lietotne automātiski nebalso, neiesniedz foto, neizmanto Boost, neiegūst un neizmanto Turbo, netērē citus resursus un neveic scenārija darbības. Balsot visur šo izaicinājumu izlaiž, bet atsevišķā kartītes poga Balsot darbojas. Citus izaicinājumus tas neietekmē.

Ierobežojums: poga Palaist šajā režīmā ir paslēpta. Automātiskās darbības jāieslēdz apzināti.

## Balsošana tikai tuvu beigām

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/last-minute.png)

Mērķis: neveikt parasto balsošanu līdz pēdējām desmit minūtēm.

1. Atver izaicinājuma kartītes zobratu → Laika noteikumi → Pēdējā minūte.
2. Ieslēdz Balsot tikai pēdējās minūtes laikā. Laukā Pēdējās minūtes slieksnis norādi 10 minūtes.
3. Nospied Saglabāt. Ja balsošana apturēta, galvenajā logā nospied Sākt automātisko balsošanu.

Gaidāmā darbība: ja parasts izaicinājums beidzas 18:00, lietotne gaida pēdējās desmit minūtes un tad balso līdz 100 %. Tuvojoties šim brīdim, parastais trīs minūšu pārbaužu intervāls var saīsināties, bet tas negarantē tīkla darbību tieši 17:50.

Izņēmumi: lietotne vispirms pārbauda Flash noteikumu un tikai pēc tam šo ierobežojumu. Manuālā poga Balsot paliek pieejama. Šī iespēja ierobežo automātisko balsošanu, nevis visas Boost, Turbo un iesniegšanas darbības.

## Nakts pauze

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/voting-pause.png)

Mērķis: apturēt parasto balsošanu no 01:30 līdz 06:00.

1. Atver izaicinājuma kartītes zobratu → Laika noteikumi → Balsošanas pauze.
2. Ieslēdz Balsošanas pauze. Sadaļā Pauzes laiki nospied Pievienot laiku un ievadi 01:30.
3. Laukā Pauzes ilgums (minūtes) norādi 270 un nospied Saglabāt.
4. Pārbaudi nākamās pauzes informāciju. Lietotnē izvēlētajā laika joslā pauzei jābeidzas 06:00.

Gaidāmā darbība: pauzes laikā nenotiek parastā balsošana pēc sliekšņa un balsošana pēc grafika.

Izņēmumi: Flash, pēdējo minūšu balsošanai un atbilstošos apstākļos arī balsošanai pirms Boost ir augstāka prioritāte. Boost un Turbo izmantošanu nosaka atsevišķi. Ja pauzes laikā parādās jauns foto, lietotne saglabā pieprasījumu par to balsot līdz pauzes beigām. Arī tad balsošana nevar pārsniegt spēkā esošo redzamības mērķi.

Ierobežojums: parastās balsošanas pauzē redzamība var samazināties.

## Balsošana ap spēļu kārtām

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/scheduled-voting.png)

Mērķis: palielināt redzamību divos dienas laika posmos.

1. Atver izaicinājuma kartītes zobratu → Laika noteikumi → Plānotā balsošana.
2. Ieslēdz Izmantot plānoto balsošanu. Sadaļā Balsošanas laiki ar Pievienot laiku pievieno atsevišķas rindas 08:00 un 20:00.
3. Laukā Balsošanas logs (minūtes) norādi 30 un ieslēdz Tikai plānotā balsošana.
4. Nospied Saglabāt un pārbaudi formā parādīto nākamo balsošanas logu.

Gaidāmā darbība: abos norādītajos laika posmos automātiskā balsošana cenšas sasniegt 100 %. Ārpus tiem parastā un noslēguma posma balsošana pēc sliekšņa ir bloķēta.

Izņēmumi: Flash, pēdējo minūšu un balsošanas pirms Boost noteikumiem var būt priekšroka. Pauze, kas pārklājas ar plānoto balsošanas laiku, bloķē balsošanu šajā laikā. Plānotā balsošana palielina redzamību ar balsīm un neizmanto uzpildes.

## Atsevišķs slieksnis un mērķis

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/core-general.png)

Mērķis: ļaut redzamībai samazināties, pirms to atkal palielina līdz augstākam līmenim.

1. Atver izaicinājuma kartītes zobratu → Pamata → Vispārīgi.
2. Laukā Redzamība norādi 80 %, bet laukā Redzamības mērķis norādi 95 %.
3. Ieslēdz Balsot par jaunu foto un nospied Saglabāt.

Gaidāmā darbība parastajā noteikumā:

| Redzamība | Atklāts jauns foto | Rezultāts |
| --- | --- | --- |
| 79 % | Nē | Balso līdz 95 % |
| 85 % | Nē | Gaida |
| 85 % | Jā | Balso līdz 95 % |
| 95 % | Jā | Gaida |

Jauns foto ļauj sākt balsošanu arī tad, ja redzamība ir virs sliekšņa, bet zem mērķa. Tas neļauj pārsniegt piemērojamā noteikuma mērķi vai apiet balsošanas ierobežojumus.

Ja laukā Redzamības mērķis ir 0, lietotne izmanto lauka Redzamība slieksni. Nulle šeit neizslēdz balsošanu. Šajā piemērā atstāj mērķi 95 % un pirms pogas Saglabāt nospiešanas pārbaudi abus laukus.

## Zemāka ekspozīcija pirms pēdējā kāpinājuma

Šeit runa ir par lietotnē rādīto redzamību.

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/final-window.png)

Mērķis: parasti uzturēt 95 %, pēdējā stundā atļaut zemāku līmeni un beigās sasniegt 100 %.

1. Atver izaicinājuma kartītes zobratu → Pamata → Vispārīgi. Laukā Redzamība norādi 90 %, bet laukā Redzamības mērķis norādi 95 %.
2. Atver Laika noteikumi → Beigu loga redzamība. Ieslēdz Izmantot beigu loga redzamību un laukā Beigu loga ilgums norādi vienu stundu.
3. Laukā Beigu loga redzamība norādi 40 %, bet laukā Beigu loga redzamības mērķis norādi 60 %.
4. Ieslēdz Balsot pirms beigu loga. Laukā Cik laicīgi pirms beigu loga norādi 15 minūtes.
5. Sadaļā Pēdējā minūte laukā Pēdējās minūtes slieksnis norādi 10 minūtes. Nospied Saglabāt.

Ja izaicinājums beidzas 18:00, balsošanai ap noslēguma posma sākumu paredzēts laiks no 16:45 līdz 17:15. Šajā laikā slieksnis ir 90 % un mērķis 95 %, arī pirmās 15 minūtes pēdējā stundā. Pulksten 17:20 darbojas noslēguma posma slieksnis 40 % un mērķis 60 %. Pēdējās desmit minūtēs augstākas prioritātes balsošana cenšas sasniegt 100 %.

Ierobežojums: zems noslēguma slieksnis apzināti pieļauj zemāku redzamību. Plānotajā balsošanas laikā lietotne tā vietā var censties sasniegt 100 %, bet pauze var bloķēt šo parasto balsošanu.

## Boost un Turbo dažādiem foto

Mērķis: izmantot Boost pirmajam foto un iegūtu Turbo otrajam.

1. Atver izaicinājuma kartītes zobratu → Pamata → Boost. Ieslēdz Automātiski izmantot Boost un laukā Boost foto norādi 1.
2. Sadaļā Pamata → Turbo ieslēdz Automātiski iegūt Turbo un Automātiski izmantot Turbo. Laukā Turbo foto norādi 2.
3. Nospied Saglabāt. Kartītē pārbaudi, vai paredzētie foto ir šajās vietās.
4. Lai izvēlētos konkrētu foto, nevis vietu, atver Detaļas un izmanto Piespraust Boost vienam foto un Piespraust Turbo citam foto.

Gaidāmā darbība: Boost un Turbo paredzēti dažādiem foto, un katram ir savi laika noteikumi. Turbo iegūšana atšķiras no tā izmantošanas.

Izņēmumi: ja foto trūkst vai tas nav piemērots, darbība var nenotikt. Piesaistīto Turbo lietotne neizmanto, kamēr izvēlētā foto nav izaicinājumā vai tam ir Boost. Jauna foto gaidīšanas laiks un aizsardzība neskaidras tēmas atbilstības gadījumā var aizkavēt parastās automātiskās darbības. Piesaistot resursu konkrētam foto, tu apzināti izvēlies šo foto, tāpēc lietotne šo tēmas aizsardzību izlaiž. Piesaiste nerada brīvu vietu un nepadara noraidītu foto derīgu.

## Iesniegt tikai izvēlētos foto

Mērķis: ierobežot parasto automātisko atlasi.

1. Atver izaicinājuma kartītes zobratu → Foto → Automātiskā iesniegšana.
2. Laukā Izvēlētie foto nospied Izvēlēties foto. Izvēlies vajadzīgos foto un saglabā izvēli.
3. Ieslēdz Iesniegt tikai izvēlētos foto. Ja svarīga secība, ieslēdz arī Izmantot izvēlētos foto tādā secībā, kādā tos izvēlējos.
4. Ieslēdz Automātiski iesniegt trūkstošos foto, ja vēlies iesniegšanu pēc grafika. Nospied Saglabāt un pārbaudi izvēlēto foto sīktēlus un secību.

Gaidāmā darbība: parastā automātiskā pievienošanās un iesniegšana izmanto derīgos foto no šā saraksta. Ja ieslēgta izvēlētā secība, priekšroka ir pirmajam izmantojamajam foto.

Ierobežojumi: ja foto nav pieejami vai GuruShots tos noraida, var nepalikt neviens derīgs foto. Lai ierobežotu atlasi, vajadzīgs derīgs izvēlēto foto saraksts; slēdzis pats tādu neizveido. Ārkārtas iesniegšanai un apzinātām manuālām darbībām ir izņēmumi. Ja scenārija darbībā norādīts konkrēts iepriekš saglabāts foto, tā izmanto tieši šo foto. Ja saglabāts ieraksts par monētu tērēšanas mēģinājumu pievienojoties, lietotne var atkārtot foto iesniegšanu ar automātisku izvēli, ja vien nav ieslēgts Tikai manuāli. Lai apturētu visas automātiskās darbības, izmanto Tikai manuāli.

## Papildu foto iesniegšana pa posmiem

Mērķis: pievienot nākamos foto, tuvojoties beigām.

1. Atver izaicinājuma kartītes zobratu → Foto → Automātiskā iesniegšana.
2. Ieslēdz Automātiski iesniegt trūkstošos foto.
3. Sadaļā Automātiskās iesniegšanas grafiks atstāj Foto 2 pie 30 minūtēm līdz beigām, Foto 3 pie 20 minūtēm un Foto 4 pie 10 minūtēm.
4. Nospied Saglabāt. Tuvojoties šiem laikiem, kartītē pārbaudi gaidāmās darbības.

Gaidāmā darbība: parastā automātiskā iesniegšana pievieno ne vairāk kā vienu foto ciklā. Ja balsošanu sāk vēlu, lietotne trūkstošos foto iesniedz vairākos ciklos. Ja izaicinājumā atļauts mazāk foto, grafiks pielāgojas pieejamajām vietām.

Tajā pašā sadaļā laukā Ārkārtas iesniegšana pēc noklusējuma norādītas piecas minūtes. Tas atļauj atsevišķi iesniegt trūkstošos foto pēdējās piecās minūtēs arī tad, ja Automātiski iesniegt trūkstošos foto ir izslēgts. Lietotne var atkāpties no parastajiem atlases ierobežojumiem un izmantot pieejamu Boost vai iegūtu Turbo, arī ja parastie automātiskās izmantošanas slēdži ir izslēgti. Lai izslēgtu šo ārkārtas darbību, laukā Ārkārtas iesniegšana norādi nulli stundu un nulli minūšu, tad nospied Saglabāt.

## Monētu tēriņu ierobežošana pievienojoties

Mērķis: atļaut pievienoties, tērējot nelielu monētu skaitu, un ierobežot katra automātiskās pievienošanās cikla tēriņus.

1. Atver augšējās joslas zobratu Uzstādījumi → Foto → Automātiskā pievienošanās.
2. Ieslēdz Automātiski pievienoties izaicinājumiem. Laukā Maks. monētu par izaicinājumu norādi 20, bet laukā Monētu budžets ciklā norādi 40.
3. Pārskati tipu un izaicinājumu birku filtrus. Nospied Saglabāt.
4. Sāc automātisko balsošanu un pārbaudi pievienošanās rezultātus un resursu atlikumus. Lai izvēlētos izaicinājumus pēc nosaukuma, izmanto sadaļu Izaicinājumu noteikumi. Izaicinājuma kartītē norādītās vērtības nenosaka, kad lietotne pievienosies citiem izaicinājumiem.

Gaidāmā darbība: pievienošanās, kurai vajadzīgas monētas, nedrīkst pārsniegt ne viena izaicinājuma limitu, ne atlikušo cikla budžetu. Izaicinājumiem, kuriem monētas nav vajadzīgas, pozitīvs monētu budžets nav nepieciešams. Nākamajā ciklā budžets sākas no jauna; 40 nav dienas vai kopējais tēriņu ierobežojums.

Pirms monētu tērēšanas lietotne izvēlas derīgu foto un vēlreiz pārbauda vajadzīgo monētu skaitu. Tas negarantē veiksmīgu pievienošanos. Ja nav zināms, vai monētas iztērētas, pirms saglabātā ieraksta dzēšanas pārbaudi GuruShots. Ieraksta dzēšana var ļaut monētas iztērēt vēlreiz.

Lai pats pievienotos izaicinājumam par monētām, atver Atrast izaicinājumus un izvēlies pievienošanos vajadzīgajam izaicinājumam. Pirms apstiprināšanas izlasi vajadzīgo monētu skaitu un paredzēto atlikumu. Ja šādu monētu skaitu nevēlies tērēt, atcel darbību. Ja monētas nav vajadzīgas, pievienošanās notiek uzreiz. Manuāli apstiprinātais monētu tēriņš ir atsevišķs no automātiskā cikla budžeta.

Ja monētu tērēšanas mēģinājumam nav apstiprinātas atbildes, vajadzīgo monētu skaitu joprojām ieskaita attiecīgā cikla tēriņos un par to samazina atlikušo budžetu. Kamēr pārbaudi GuruShots, paturi saglabāto ierakstu par šo mēģinājumu. Atkārtota pievienošanās ar saglabātu ierakstu mēģina iesniegt foto, netērējot monētas vēlreiz. Dzēs ierakstu tikai pēc pārbaudes, ka monētas nav iztērētas. Ieraksta dzēšana var ļaut tās iztērēt vēlreiz.

## Valūtas rezervju saglabāšana

Mērķis: atstāt piecas atslēgas, desmit apmaiņas un trīs uzpildes vēlākām manuālām darbībām.

1. Atver Uzstādījumi → Pamata → Atslēgas, apmaiņas un uzpildes.
2. Laukā Paturēt vismaz (atslēgas) norādi 5, laukā Paturēt vismaz (apmaiņas) norādi 10, bet laukā Paturēt vismaz (uzpildes) norādi 3.
3. Nospied Saglabāt. Kad resursa atlikums sasniedz rezervi, pārbaudi atlikumu un izlaistās darbības skaidrojumu.

Gaidāmā darbība: automātiskās darbības, kas ievēro rezerves, atstāj norādītos resursu daudzumus. Scenārija tēriņu limiti ir papildu ierobežojums. Arī Izmantot uzpildes misijām ievēro uzpilžu rezervi.

Ierobežojums: lietotne var izlaist paredzētu automātisko darbību, lai gan atlikums nav nulle. Manuāla resursu izmantošana var rezerves neievērot. Pārskati apstiprinājumu un nepaļaujies, ka rezerve pasargā resursus pēc katras pogas nospiešanas.

## Divu posmu plāns vairāku dienu izaicinājumam

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/scenario-builder.png)

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/scenario-builder-finish.png)

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/scenario-simulation.png)

Mērķis: sākumā izmantot zemāku parasto slieksni un pēdējā dienā to paaugstināt, ar scenārija darbībām netērējot atslēgas, apmaiņas vai uzpildes.

1. Atver Uzstādījumi → Scenāriji → Jauns scenārijs. Paliec cilnē Veidotājs un ievadi nosaukumu Divu posmu piemērs.
2. Scenārija posmus lietotnē sauc par fāzēm. Ar Fāzes nosaukums un Pievienot fāzi izveido Sakums un Noslegums. Laukā Sākas fāzē izvēlies Sakums. Šajos īsajos fāžu nosaukumos lieto burtus bez diakritiskajām zīmēm, jo lauks to prasa.
3. Fāzes Sakums sadaļā Uzstādījumi šajā fāzē ar Pievienot uzstādījumu pievieno abus laukus Redzamība un Redzamības mērķis. Norādi 70 % un 85 %.
4. Fāzē Sakums nospied Pievienot noteikumu. Laukā Izpilda izvēlies Tikai vienreiz. Nospied Pievienot nosacījumu un izvēlies Laiks līdz beigām. Laukā Ne vairāk kā ievadi 1d, kas nozīmē vienu dienu.
5. Nospied Pievienot darbību, izvēlies Pāriet uz fāzi un norādi Noslegums. Atstāj fāzes maiņas darbību pēdējo.
6. Fāzes Noslegums sadaļā Uzstādījumi šajā fāzē pievieno abus laukus Redzamība un Redzamības mērķis. Norādi 90 % un 100 %. Nospied Saglabāt scenāriju.
7. Atver zobratu tāda vairāku dienu izaicinājuma kartītē, kuram jau esi pievienojies, un izvēlies Pamata → Vispārīgi. Laukā Scenārijs izvēlies Divu posmu piemērs un nospied Saglabāt.
8. Atgriezies scenārija redaktorā. Laukā Simulēt izaicinājumam izvēlies šo izaicinājumu un nospied Simulēt. Pārskati paredzēto fāzes maiņu, netērējot resursus.

Gaidāmā darbība: scenārija posms nosaka parastās redzamības vērtības. Kad pēdējā dienā izpildās noteikums, posms mainās. Parastā balsošana izmanto jaunā posma vērtības.

Izņēmumi: Flash, pēdējo minūšu, pauzes, grafika un noslēguma posma noteikumi turpina darboties. Nevēlamās automātisko tēriņu iespējas izslēdz atsevišķi; scenārijs neaptur citas automātiskās darbības. Posma uzstādījumiem ir augstāka prioritāte nekā izaicinājumam atsevišķi norādītajām vērtībām. Simulācija pieņem, ka darbības izdodas, un neparedz balsis vai vietu.

Neatiestati īsto progresu tikai tāpēc, lai mainītu priekšskatījumu. Atiestatīšana var ļaut atkārtot darbības un sākt tēriņu skaitīšanu no jauna.

## Viena datora vadība tālrunī

Mērķis: apskatīt un vadīt datoru, neizveidojot otru balsotāju.

1. Datora galvenajā logā nospied Sākt automātisko balsošanu.
2. Atver Uzstādījumi → Lietotnes uzstādījumi → Attālinātā piekļuve un ieslēdz Atļaut vadību no telefona.
3. Nospied Rādīt un tālrunī noskenē QR kodu. Sagaidi statusu Savienots.
4. Atstāj datoru nomodā ar atvērtu logu. Tālruņa lapā apskati tās pašas izaicinājumu kartītes.

Gaidāmā darbība: tālrunis vada šo datorā atvērto lietotni. Tālrunī izvēlētā tēma un kompaktais skats nemaina datora skatu.

Ierobežojums: saite ļauj arī tērēt resursus. Pārtrūkstot savienojumam, tēriņa rezultāts var nebūt zināms. Ja saite izpausta, atiestati savienojumu. Pirms atkārtošanas pārbaudi darbības rezultātu.

## Android kā balsotājs

Mērķis: darbināt sesiju tālrunī, nevis datorā.

1. Datorā nospied Apturēt automātisko balsošanu.
2. Android sistēmas uzstādījumos šai lietotnei atļauj paziņojumus, neierobežotu akumulatora izmantošanu un vajadzīgos precīzos modinājumus.
3. Atver Android lietotni un nospied Sākt automātisko balsošanu.
4. Izslēdz ekrānu, pēc tam pārbaudi pastāvīgo paziņojumu un pēdējā cikla informāciju.

Gaidāmā darbība: Android lietotne plāno ciklus un balso fonā. Šajā laikā redzams pastāvīgs paziņojums. Ražotāja ierobežojumi un tīkla zudums joprojām var pārtraukt ciklus. Balsošana fonā izlaiž Snap Turbo.

Šim risinājumam neizmanto datora vadības režīmu. Tajā tālrunis vada datoru un pats vairs nebalso.

Saistītās lapas: [Balsošana un laiks](LV-Voting-and-Timing) · [Scenāriji](LV-Scenarios) · [Foto un pievienošanās uzstādījumi](LV-Settings-Photos-and-Joining) · [Valūtas, misiju un paziņojumu uzstādījumi](LV-Settings-Currency-Missions-and-Notifications)
