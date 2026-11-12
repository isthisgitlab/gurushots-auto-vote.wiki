# Balsošanas uzstādījumi

[Home](Home) · [English](EN-Settings-Voting)

Šie uzstādījumi nosaka redzamības sliekšņus, balsošanu pirms izaicinājuma beigām, ikdienas balsošanas periodus un pauzes. Norādītais laiks darbojas tikai tad, ja attiecīgā iespēja ir ieslēgta un nav cita noteikuma ar augstāku prioritāti.

Šī pamācība apraksta pašreizējo izstrādes versiju. Pirms salīdzini to ar savu lietotni, izlasi, [uz kurām versijām pamācība attiecas](Home#versiju-tvērums).

## Atver vajadzīgos uzstādījumus

Nospied zobrata pogu un atver **Uzstādījumi → Pamata → Vispārīgi**, lai mainītu redzamības un vispārīgos uzstādījumus. Sadaļā **Uzstādījumi → Laika noteikumi** atrodas **Beigu loga redzamība**, **Pēdējā minūte**, **Plānotā balsošana** un **Balsošanas pauze**. Maini tālāk aprakstītos uzstādījumus un nospied **Saglabāt**.

Lai mainītu tikai vienu izaicinājumu, atver tā uzstādījumus. **Scenārijs** un **Tikai manuāli** jāizvēlas tur vai profilā. Tos nevar norādīt kā kopējās noklusējuma vērtības.

## Uz ko attiecas vērtības un kā tās izvēlas

Ja nav norādīts citādi, tālāk aprakstītajiem uzstādījumiem ir kopēja noklusējuma vērtība, ko var mainīt katram izaicinājumam.

Izaicinājumā, kuram jau esi pievienojies, lietotne vispirms izmanto aktīvās scenārija fāzes vērtību. Ja fāze vērtību nenosaka, tālākā secība ir: pašam izaicinājumam norādītā vērtība, atbilstošo noteikumu un profila vērtības, saglabātais kopējais noklusējums un visbeidzot lietotnē iebūvētais noklusējums. Katram uzstādījumam noteikumus pārbauda to saglabātajā secībā. Vēlāks noteikums var norādīt vērtību, kuru agrāks nav noteicis.

**Scenārijs** un **Tikai manuāli** attiecas uz atsevišķiem izaicinājumiem. **Pēdējās minūtes pārbaudes biežums** ir kopējs.

Ilgumu ievadi stundu un minūšu laukos. Ikdienas laikus izvēlies pulksteņa laukos. Tie darbojas pēc lietotnē izvēlētās laika joslas.

Slēdžus ieslēdz vai izslēdz. Skaitļu laukos ievadi veselus skaitļus.

Pilna lēmumu secība un pārklāšanās piemēri ir lapā [Balsošana un tās laiki](LV-Voting-and-Timing).

## Parastā redzamība un vispārīgā vadība

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/core-general.png)

| Uzstādījums | Noklusējums; robežas | Mērķis un piemērs |
|---|---|---|
| **Redzamība** | 100 %; 1–100 %. | Sāk parasto balsošanu, kad redzamība ir zem šī sliekšņa. Piemēram, ja norādīts 80, lietotne gaida pie 85 %, bet sāk balsot pie 79 %. |
| **Redzamības mērķis** | `0`; 0–100 %. | Nosaka, līdz kādai redzamībai turpināt parasto balsošanas mēģinājumu. `0` izmanto laukā **Redzamība** norādīto vērtību. Ja mērķis ir lielāks par nulli, tas nedrīkst būt zem sliekšņa. Piemēram, slieksnis 80 un mērķis 95 sāk balsošanu zem 80 % un turpina līdz 95 %. |
| **Tikai Boost režīms** | Izslēgts; slēdzis. | Aizliedz automātisko balsošanu. Šo aizliegumu pārbauda pirms Flash un pārējiem balsošanas noteikumiem. Piemēram, ieslēdz, lai redzamību nemainītu ar balsošanu, bet atsevišķi ieslēgta Boost izmantošana darbotos. Tas neizslēdz visas pārējās automātiskās darbības. |
| **Balsot par jaunu foto** | Izslēgts; slēdzis. | Jauns foto var sākt balsošanu arī tad, ja redzamība ir starp piemērotā noteikuma slieksni un mērķi. Piemēram, pie 80/95 un 85 % jauns foto var izraisīt balsošanu līdz 95 %. Pie 95 % tas balsošanu neizraisa. Aizliegumiem joprojām ir priekšroka. |
| **Tikai manuāli** | Izslēgts; slēdzis; tikai izaicinājumam. | Šajā izaicinājumā aptur automātisku pievienošanos, foto iesniegšanu un apmaiņu, balsošanu, Boost izmantošanu, Turbo iegūšanu un izmantošanu, atslēgu un uzpilžu izmantošanu, kā arī scenārija darbības. Piemēram, ieslēdz izaicinājumam, kuru vēlies vadīt pats. Tiešās manuālās darbības paliek pieejamas. Kopējā manuālā balsošana šo izaicinājumu izlaiž, un **Palaist** tajā neveic automātiskās darbības. |
| **Scenārijs** | Nekas nav izvēlēts; izvēlies saglabātu scenāriju. | Izaicinājuma uzstādījumos atver **Scenārijs**. Piemēram, izvēlies saglabāto Vakara plānu. Lai noņemtu scenāriju no izaicinājuma, izvēlies **Nav**. |

Pauzes laikā saglabāto jaunā foto balsošanas pieprasījumu izvērtē pēc pauzes. Tas negarantē balsošanu, ja noteiktais mērķis jau sasniegts.

Kamēr darbojas scenārija fāze, tās uzstādījumi var aizstāt pašam izaicinājumam norādītās vērtības. Fāze nevar mainīt izaicinājumam izvēlēto scenāriju vai izslēgt **Tikai manuāli**. Pirms ar fāzi maini balsošanas uzstādījumus, izlasi [Scenāriji](LV-Scenarios).

### Piemērs: atsevišķs sākšanas un apstāšanās līmenis

1. Atver **Uzstādījumi → Pamata → Vispārīgi** vai izvēlētā izaicinājuma uzstādījumus. Laukā **Redzamība** ievadi 80.
2. Laukā **Redzamības mērķis** ievadi 95.
3. Atstāj **Balsot par jaunu foto** izslēgtu, ja nevēlies, lai jauni foto izraisītu balsošanu 80–95 % intervālā.
4. Nospied **Saglabāt** un pārbaudi vērtības, kas darbojas šajā izaicinājumā.

Pie 79 % parastā balsošana tiecas uz 95 %. Pie 85 % tā gaida. Flash, plānotā balsošana, balsošana pirms Boost un noslēguma balsošana joprojām var izmantot 100 %.

## Beigu loga redzamība

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/final-window.png)

Šiem sešiem uzstādījumiem ir kopējas noklusējuma vērtības, ko var mainīt katram izaicinājumam.

| Uzstādījums | Noklusējums; robežas | Mērķis un piemērs |
|---|---|---|
| **Izmantot beigu loga redzamību** | Izslēgts; slēdzis. | Pirms izaicinājuma beigām izmanto citu redzamības slieksni un mērķi. Piemēram, ieslēdz, lai pēdējā stundā retāk atjaunotu redzamību ar parasto balsošanu. |
| **Beigu loga ilgums** | 1 stunda; no 1 minūtes līdz 720 stundām. | Izmanto stundu un minūšu laukus. Piemēram, izvēlies 2 stundas un 0 minūtes, lai beigu loga slieksnis un mērķis sāktu darboties 2 stundas pirms beigām. Nulle nav atļauta. |
| **Beigu loga redzamība** | 100 %; 1–100 %, ne vairāk par laukā **Redzamība** norādīto vērtību. | Slieksnis, zem kura beigu logā sāk atjaunot redzamību ar balsošanu. Piemēram, ja norādīts 40, lietotne gaida pie 55 % un sāk balsot zem 40 %, ja agrāks noteikums nenosaka citādi. |
| **Beigu loga redzamības mērķis** | `0`; 0–100 %. | Mērķis beigu logā. `0` izmanto laukā **Beigu loga redzamība** norādīto vērtību. Ja mērķis ir lielāks par nulli, tas nedrīkst būt zem šī sliekšņa. Piemēram, slieksnis 40 un mērķis 60 atjauno redzamību līdz 60 %. |
| **Balsot pirms beigu loga** | Izslēgts; slēdzis. | Ap beigu loga sākumu izmanto parasto slieksni un mērķi. Jābūt ieslēgtam **Izmantot beigu loga redzamību**. Piemēram, papildini redzamību pirms pārejas uz zemāku atjaunošanas slieksni. |
| **Cik laicīgi pirms beigu loga** | 15 minūtes; 1–59 minūtes. | Norāda, cik agri pirms beigu loga sākuma atļaut šo papildināšanu. Tā turpinās tikpat ilgi pēc beigu loga sākuma. Piemēram, ja norādītas 15 minūtes un beigu logs sākas 19:00, papildināšana darbojas 18:45–19:15. Nulle nav atļauta. Lai to izslēgtu, izmanto slēdzi. |

### Piemērs: retāka papildināšana, saglabājot noslēguma balsošanu

Izvēlies parasto redzamības slieksni un mērķi 80/95, beigu loga ilgumu 1 stunda un beigu loga slieksni un mērķi 40/60. Ieslēdz beigu loga noteikumu un papildināšanu ap tā sākumu. Papildināšanas laikam norādi 15 minūtes.

Ja izaicinājums beidzas 20:00, papildināšana izmanto 80/95 no 18:45 līdz 19:15. Pēc tam beigu loga noteikums izmanto 40/60. Vēlāk pēdējo minūšu noteikumam joprojām ir priekšroka, un tas tiecas uz 100 %.

Šis plāns nesamazina jau esošo redzamību. Ja redzamība ir 90 %, pārejot uz 60 % mērķi, lietotne vienkārši gaida. Plānotajai balsošanai var būt priekšroka pār šo papildināšanu. Tad tā tiecas uz 100 %.

## Balsošana pēdējās minūtēs

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/last-minute.png)

Nosaukums **Pēdējā minūte** apzīmē tavu izvēlēto periodu pirms izaicinājuma beigām. Tam nav jābūt tieši vienu minūti garam.

| Uzstādījums | Noklusējums; robežas; uz ko attiecas | Mērķis un piemērs |
|---|---|---|
| **Balsot tikai pēdējās minūtes laikā** | Izslēgts; slēdzis; katram izaicinājumam. | Aizliedz automātisko balsošanu pirms noslēguma perioda. Piemēram, ieslēdz ar 10 minūšu slieksni, lai balsotu tikai beigās. Flash ir priekšroka pār šo aizliegumu. Balsošana pirms Boost to neatceļ. |
| **Pēdējās minūtes slieksnis** | 10 minūtes; 1–59 minūtes; katram izaicinājumam. | Nosaka, kad pirms beigām sākt noslēguma balsošanu līdz 100 %. Piemēram, 20 sāk to 20 minūtes pirms beigām arī tad, ja balsošana tikai beigās ir izslēgta. |
| **Pēdējās minūtes pārbaudes biežums** | 1 minūte; 1–59 minūtes; visai lietotnei. | Nosaka, cik bieži pārbaudīt izaicinājumus noslēguma periodā un dažos automātiskās iesniegšanas periodos. Piemēram, 2 nozīmē pārbaudes aptuveni ik pēc 2 minūtēm, kamēr darbojas šis biežums. Tas nenosaka paša noslēguma perioda ilgumu. |

Ja izaicinājums beidzas 20:00 un slieksnis ir 10 minūtes, noslēguma balsošana sākas 19:50. Vienas minūtes pārbaudes biežums dod vairākas iespējas pirms beigām. Tīkla kavējumi, agrākas cikla darbības vai ierīces miegs tomēr var traucēt izpildi.

Izvēlies pārbaudes intervālu, kas ir pietiekami īss taviem balsošanas periodiem. Trīsdesmit minūšu intervāls nevar nodrošināt atkārtotas pārbaudes desmit minūšu noslēguma periodā.

## Plānotā balsošana

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/scheduled-voting.png)

Atver **Uzstādījumi → Laika noteikumi → Plānotā balsošana** vai paša izaicinājuma uzstādījumus. Šī iespēja palielina redzamību ar balsošanu. Tā neiesniedz foto un neizmanto uzpildes. Pēc izmaiņām nospied **Saglabāt**.

| Uzstādījums | Noklusējums; robežas | Mērķis un piemērs |
|---|---|---|
| **Izmantot plānoto balsošanu** | Izslēgts; slēdzis. | Ieslēdz balsošanu norādītajos ikdienas laikos un noteiktu laiku pirms izaicinājuma beigām. Piemēram, ieslēdz, lai balsotu spēles kārtu sākumā. |
| **Balsošanas laiki** | Nav laiku; līdz sešiem dažādiem ikdienas laikiem no 00:00 līdz 23:59. | Nospied **Pievienot laiku** un katrā rindā izvēlies laiku, piemēram, 09:00 un 18:00. Noņem visas rindas, lai izslēgtu balsošanu pēc ikdienas laikiem. |
| **Balsošana pirms beigām** | Nav intervālu; līdz sešiem dažādiem intervāliem, katrs no 1 minūtes līdz 720 stundām. | Nospied **Pievienot intervālu** un ievadi stundas un minūtes. Piemēram, atsevišķās rindās pievieno 10 stundas un 4 stundas. Rinda ar 0 stundām un 0 minūtēm nenosaka balsošanas sākumu. |
| **Balsošanas logs (minūtes)** | 60 minūtes; vesels skaitlis 5–720. | Nosaka, cik ilgi drīkst balsot pēc katra plānotā sākuma. Piemēram, 30 kopā ar `09:00` ļauj noteikumam darboties līdz 09:30. |
| **Tikai plānotā balsošana** | Izslēgts; slēdzis. | Ja ir norādīts aktīvs grafiks, aizliedz parasto un beigu loga balsošanu ārpus plānotajiem periodiem. Piemēram, ieslēdz, lai parastā balsošana darbotos kārtu sākumā. Flash, noslēguma balsošanai un balsošanai pirms Boost joprojām ir priekšroka. |

Balsošanas sākumam pietiek ar laiku no viena saraksta. Ikdienas laikam un laikam pirms izaicinājuma beigām nav jāsakrīt. Vienā sarakstā ieraksti nedrīkst atkārtoties. Ja nav norādīts neviens sākuma laiks, grafiks nedarbojas. Slēdži vieni paši nenosaka, kad balsot.

### Piemērs: divu kārtu sākumi

Atver **Uzstādījumi → Laika noteikumi → Plānotā balsošana**. Ieslēdz **Izmantot plānoto balsošanu**. Ar **Pievienot laiku** izveido rindas 09:00 un 18:00. Laukā **Balsošanas logs (minūtes)** ievadi 30 un ieslēdz **Tikai plānotā balsošana**. Nospied **Saglabāt**. Ja automātiskā balsošana ir apturēta, galvenajā ekrānā nospied **Sākt automātisko balsošanu**.

Plānotais noteikums tiecas uz 100 % no 09:00 līdz 09:30 un no 18:00 līdz 18:30. Ārpus šiem logiem parastā sliekšņa balsošana gaida. Pauze var bloķēt šos logus, bet noslēguma balsošana paliek izņēmums.

Ja automātiskā balsošana ir apturēta visu plānoto periodu, lietotne to vēlāk neatkārto. Ja vēlies parasto balsošanu arī starp plānotajiem periodiem, atstāj **Tikai plānotā balsošana** izslēgtu.

## Balsošanas pauzes

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/voting-pause.png)

Atver **Uzstādījumi → Laika noteikumi → Balsošanas pauze** vai paša izaicinājuma uzstādījumus. Ieslēdz vai izslēdz slēdzi, izvēlies sākuma laikus un ilgumu, tad nospied **Saglabāt**.

Šiem četriem uzstādījumiem ir kopējas noklusējuma vērtības, ko var mainīt katram izaicinājumam.

| Uzstādījums | Noklusējums; robežas | Mērķis un piemērs |
|---|---|---|
| **Balsošanas pauze** | Izslēgts; slēdzis. | Ieslēdz parastās automātiskās balsošanas pauzes. Piemēram, ieslēdz pauzi naktij. |
| **Pauzes laiki** | Nav laiku; līdz sešiem dažādiem ikdienas laikiem no 00:00 līdz 23:59. | Katram sākumam nospied **Pievienot laiku** un izvēlies laiku, piemēram, 01:30. Noņem visas rindas, lai izslēgtu ikdienas pauzes. |
| **Pauze pirms beigām** | Nav intervālu; līdz sešiem dažādiem intervāliem, katrs no 1 minūtes līdz 720 stundām. | Nospied **Pievienot intervālu** un ievadi stundas un minūtes. Piemēram, 6 stundas sāk pauzi 6 stundas pirms beigām. Rinda, kurā abi lauki ir nulle, nenosaka pauzes sākumu. |
| **Pauzes ilgums (minūtes)** | 240 minūtes; vesels skaitlis 5–720. | Katras pauzes ilgums. Piemēram, 270 kopā ar `01:30` aptur balsošanu līdz 06:00. |

Pauze var sākties gan norādītajā ikdienas laikā, gan noteiktu laiku pirms izaicinājuma beigām. Abiem sākumiem nav jāsakrīt, tāpat kā plānotajā balsošanā.

Pauze aizliedz plānoto balsošanu un parasto vai beigu loga sliekšņa balsošanu. Flash, noslēguma balsošanai un balsošanai pirms Boost ir priekšroka pār pauzi. Manuālās balsis, Boost un Turbo netiek apturēti.

Piemērs: nakts pauzei ieslēdz **Balsošanas pauze**, pievieno `01:30` un norādi 270 minūtes. Paturi plānoto balsošanu 09:00, ja vēlies balsot vēlākās rīta kārtas sākumā. Lietotne turpina pārbaudes pauzes laikā un var veikt citas atsevišķi ieslēgtas darbības.

## Saglabātas izvēles pārskatīšana

Atver paša izaicinājuma uzstādījumus. Ar attiecīgo atiestatīšanas pogu noņem izaicinājumam norādīto vērtību, lai lietotne atkal izmantotu atbilstošo noteikuma vai profila vērtību. Tāpēc pēc atiestatīšanas var darboties šī vērtība, nevis lietotnē iebūvētais noklusējums.

Nospied **Saglabāt** un pārskati gaidāmās darbības izaicinājuma kartītē. Saglabāšana var ietekmēt jau notiekošu balsošanu. Gaidāmās darbības rāda pašreizējo plānu. Tās negarantē, ka savienojums un foto atbilstība ļaus izpildīt katru darbību.

## Saistītās lapas

[Balsošana un tās laiki](LV-Voting-and-Timing) · [Lietotnes uzstādījumi](LV-Settings-Application) · [Boost un Turbo uzstādījumi](LV-Settings-Boost-and-Turbo) · [Izaicinājumu noteikumi un profili](LV-Challenge-Rules-and-Profiles) · [Scenāriji](LV-Scenarios) · [Piemēri](LV-Examples)
