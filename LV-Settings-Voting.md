# Balsošanas uzstādījumi

[Home](Home) · [English](EN-Settings-Voting)

Ar šiem uzstādījumiem izvēlas redzamības sliekšņus, noslēguma balsošanas periodus, ikdienas balsošanas logus un pauzes. Laika vērtība darbojas tikai tad, ja attiecīgā iespēja ir ieslēgta un agrākam noteikumam nav priekšrokas.

Šī pamācība apraksta pašreizējo izstrādes versiju. Pirms salīdzināšanas ar savu lietotni izlasiet [versiju tvērumu](Home#versiju-tvērums).

## Atveriet vajadzīgos uzstādījumus

Atveriet zobratu **Uzstādījumi → Pamata → Vispārīgi**, lai mainītu redzamību un vispārīgo vadību. Sadaļā **Uzstādījumi → Laika noteikumi** atrodas **Beigu loga redzamība**, **Pēdējā minūte**, **Plānotā balsošana** un **Balsošanas pauze**. Mainiet tālāk aprakstītās vadīklas un nospiediet **Saglabāt**.

Vienam izaicinājumam atveriet tā paša uzstādījumus, nevis mainiet kopējo noklusējumu. **Scenārijs** un **Tikai manuāli** ir izvēles tur vai profilā, nevis kopēji noklusējumi.

## Tvērums, mantošana un mērvienības

Ja nav norādīts citādi, tālāk aprakstītajiem uzstādījumiem ir globāls noklusējums un atsevišķas izaicinājumu vērtības.

Izaicinājumā, kuram jau esat pievienojies, aktīvās scenārija fāzes vērtībai ir augstākā prioritāte. Tālāk seko izaicinājuma tiešā vērtība, atbilstošo noteikumu un profila vērtības, saglabātais globālais noklusējums un visbeidzot iebūvētais noklusējums. Noteikumi vērtības nosaka atsevišķi to saglabātajā secībā. Vēlāks noteikums var piešķirt vērtību, kuru agrāks nav norādījis.

**Scenārijs** un **Tikai manuāli** attiecas uz atsevišķiem izaicinājumiem. **Pēdējās minūtes pārbaudes biežums** ir kopējs.

Ilgumu ievadiet redzamajos stundu un minūšu laukos. Ikdienas laiki izmanto pulksteņa laukus lietotnes izvēlētajā laika joslā.

Slēdžus ieslēdziet vai izslēdziet. Redzamajos skaitļu laukos ievadiet veselus skaitļus.

Pilna lēmumu secība un pārklāšanās piemēri ir lapā [Balsošana un tās laiki](LV-Voting-and-Timing).

## Parastā redzamība un vispārīgā vadība

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/core-general.png)

| Uzstādījums | Noklusējums; robežas | Mērķis un piemērs |
|---|---|---|
| **Redzamība** | 100 %; 1–100 %. | Sāk parasto balsošanu zem šī sliekšņa. Piemēram, 80 gaida pie 85 %, bet sāk pie 79 %. |
| **Redzamības mērķis** | `0`; 0–100 %. | Nosaka parastā balsošanas mēģinājuma mērķi. `0` izmanto Redzamības vērtību. Pozitīvam mērķim jābūt vismaz sliekšņa līmenī. Piemēram, slieksnis 80 un mērķis 95 sāk zem 80 % un turpina līdz 95 %. |
| **Tikai Boost režīms** | Izslēgts; slēdzis. | Aizliedz automātisko balsošanu pirms Flash un pārējiem balsošanas noteikumiem. Piemēram, ieslēdziet, lai redzamību nemainītu ar balsošanu, bet neatkarīgi ieslēgtais Boost darbotos. Tas neizslēdz visas pārējās automātiskās darbības. |
| **Balsot par jaunu foto** | Izslēgts; slēdzis. | Ļauj jaunam foto pārvarēt atstarpi starp uzvarējušā noteikuma slieksni un mērķi. Piemēram, pie 80/95 un 85 % jauns foto var izraisīt balsošanu līdz 95 %; pie 95 % tas nevar. Aizliegumiem joprojām ir priekšroka. |
| **Tikai manuāli** | Izslēgts; slēdzis; tikai izaicinājumam. | Aptur automātisku pievienošanos, iesniegšanu, apmaiņu, balsošanu, Boost, Turbo, atslēgas, fill un scenārija darbības šajā izaicinājumā. Piemēram, ieslēdziet īpašam izaicinājumam, ko vadāt pats. Tiešas manuālās darbības paliek pieejamas; kopējā manuālā balsošana to izlaiž, un Palaist neveic automātisko darbu. |
| **Scenārijs** | Nekas nav izvēlēts; izvēlieties saglabātu scenāriju. | Izaicinājuma uzstādījumos atveriet **Scenārijs**. Piemēram, izvēlieties saglabāto Vakara plānu. Lai noņemtu piešķīrumu, izvēlieties **Nav**. |

Pauzes laikā saglabāto jaunā foto balsošanas pieprasījumu izvērtē pēc pauzes. Tas negarantē balsošanu, ja noteiktais mērķis jau sasniegts.

Scenārija fāzes uzstādījumi tās darbības laikā var aizstāt izaicinājuma manuālās vērtības. Fāze nevar mainīt scenārija piešķīrumu vai izslēgt **Tikai manuāli**. Pirms balsošanas vadības maiņas ar fāzi izlasiet [Scenāriji](LV-Scenarios).

### Piemērs: atsevišķs sākšanas un apstāšanās līmenis

1. Atveriet **Uzstādījumi → Pamata → Vispārīgi** vai izvēlētā izaicinājuma uzstādījumus. Ievadiet **Redzamība** 80.
2. Iestatiet Redzamības mērķi uz 95.
3. Atstājiet Balsot par jaunu foto izslēgtu, ja nevēlaties, lai jauni foto izraisītu balsošanu 80–95 % atstarpē.
4. Saglabājiet un pārbaudiet izaicinājuma piemērotās vērtības.

Pie 79 % parastā balsošana tiecas uz 95 %. Pie 85 % tā gaida. Flash, plānotā balsošana, balsošana pirms Boost un noslēguma balsošana joprojām var izmantot 100 %.

## Beigu loga redzamība

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/final-window.png)

Šiem sešiem uzstādījumiem ir izaicinājumu vērtības un globāli noklusējumi.

| Uzstādījums | Noklusējums; robežas | Mērķis un piemērs |
|---|---|---|
| **Izmantot beigu loga redzamību** | Izslēgts; slēdzis. | Ieslēdz citu redzamības pāri pirms beigām. Piemēram, ieslēdziet, lai pēdējā stundā samazinātu parasto atjaunošanas balsošanu. |
| **Beigu loga ilgums** | 1 stunda; no 1 minūtes līdz 720 stundām. | Izmantojiet stundu un minūšu laukus. Piemēram, izvēlieties 2 stundas un 0 minūtes, lai beigu loga pāris sāktos 2 stundas pirms beigām. Nulle nav atļauta. |
| **Beigu loga redzamība** | 100 %; 1–100 %, ne vairāk par parasto Redzamību. | Atjaunošanas slieksnis beigu logā. Piemēram, 40 gaida pie 55 % un sāk zem 40 %, ja agrāks noteikums nenosaka citādi. |
| **Beigu loga redzamības mērķis** | `0`; 0–100 %. | Mērķis beigu logā. `0` izmanto Beigu loga redzamību. Pozitīvai vērtībai jābūt vismaz šī sliekšņa līmenī. Piemēram, slieksnis 40 un mērķis 60 atjauno līdz 60 %. |
| **Balsot pirms beigu loga** | Izslēgts; slēdzis. | Ap beigu loga sākumu izmanto parasto slieksni un mērķi. Vajadzīgs Izmantot beigu loga redzamību. Piemēram, papildiniet redzamību pirms pārejas uz zemu atjaunošanas slieksni. |
| **Cik laicīgi pirms beigu loga** | 15 minūtes; 1–59 minūtes. | Papildināšanas logs sākas tik agri pirms robežas un turpinās tikpat ilgi pēc tās. Piemēram, 15 pie 19:00 robežas dod 18:45–19:15. Nulle nav atļauta; izslēgšanai izmantojiet slēdzi. |

### Piemērs: retāka papildināšana, saglabājot noslēguma balsošanu

Izvēlieties parasto redzamību 80/95, beigu loga ilgumu 1 stunda un beigu loga redzamību 40/60. Ieslēdziet beigu loga noteikumu un papildināšanu ap tā sākumu ar 15 minūšu laiku.

Ja izaicinājums beidzas 20:00, papildināšana izmanto 80/95 no 18:45 līdz 19:15. Pēc tam beigu loga noteikums izmanto 40/60. Vēlāk pēdējo minūšu noteikumam joprojām ir priekšroka, un tas tiecas uz 100 %.

Šis plāns nesamazina esošo redzamību. Pie 90 % pāreja uz 60 % mērķi nozīmē tikai gaidīšanu. Arī plānotā balsošana var uzvarēt papildināšanu un tiekties uz 100 %.

## Balsošana pēdējās minūtēs

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/last-minute.png)

Nosaukums “Pēdējā minūte” attiecas uz jūsu izvēlēto noslēguma periodu, nevis obligāti vienu minūti.

| Uzstādījums | Noklusējums; robežas; tvērums | Mērķis un piemērs |
|---|---|---|
| **Balsot tikai pēdējās minūtes laikā** | Izslēgts; slēdzis; katram izaicinājumam. | Aizliedz automātiskās balsis pirms noslēguma perioda. Piemēram, ieslēdziet ar 10 minūšu slieksni balsošanai tikai beigās. Flash ir agrāka priekšroka; balsošana pirms Boost šo aizliegumu neatceļ. |
| **Pēdējās minūtes slieksnis** | 10 minūtes; 1–59 minūtes; katram izaicinājumam. | Nosaka noslēguma balsošanu līdz 100 %. Piemēram, 20 sāk to 20 minūtes pirms beigām arī tad, ja balsošana tikai beigās ir izslēgta. |
| **Pēdējās minūtes pārbaudes biežums** | 1 minūte; 1–59 minūtes; globāls. | Nosaka biežākās pārbaudes noslēguma periodā un dažos automātiskās iesniegšanas periodos. Piemēram, 2 nozīmē pārbaudes aptuveni ik pēc 2 minūtēm, kamēr aktīvs šis biežums. Tas nav paša noslēguma perioda ilgums. |

Ja izaicinājums beidzas 20:00 un slieksnis ir 10 minūtes, noslēguma balsošana sākas 19:50. Vienas minūtes pārbaudes biežums dod vairākas iespējas pirms beigām. Tīkla kavējumi, agrākas cikla darbības vai ierīces miegs tomēr var traucēt izpildi.

Izvēlieties pietiekami īsu pārbaudes intervālu saviem logiem. Trīsdesmit minūšu intervāls nevar nodrošināt atkārtotas pārbaudes desmit minūšu noslēguma periodā.

## Plānotā balsošana

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/scheduled-voting.png)

Atveriet **Uzstādījumi → Laika noteikumi → Plānotā balsošana** vai izaicinājuma paša uzstādījumus. Šī iespēja balso; tā neiesniedz foto un netērē uzpilžu valūtu. Pēc izmaiņām nospiediet **Saglabāt**.

| Uzstādījums | Noklusējums; robežas | Mērķis un piemērs |
|---|---|---|
| **Izmantot plānoto balsošanu** | Izslēgts; slēdzis. | Ieslēdz norādītos pulksteņa un pirmsbeigu balsošanas logus. Piemēram, ieslēdziet spēles kārtu sākumiem. |
| **Balsošanas laiki** | Nav laiku; līdz sešiem dažādiem ikdienas laikiem no 00:00 līdz 23:59. | Nospiediet **Pievienot laiku** un katrā rindā izvēlieties laiku, piemēram, 09:00 un 18:00. Noņemiet visas rindas, lai izslēgtu ikdienas sākumus. |
| **Balsošana pirms beigām** | Nav intervālu; līdz sešiem dažādiem intervāliem, katrs no 1 minūtes līdz 720 stundām. | Nospiediet **Pievienot intervālu** un ievadiet stundas un minūtes. Piemēram, atsevišķās rindās pievienojiet 10 stundas un 4 stundas. Rinda ar 0 stundām un 0 minūtēm nedod sākumu. |
| **Balsošanas logs (minūtes)** | 60 minūtes; vesels skaitlis 5–720. | Katra plānotā loga ilgums. Piemēram, 30 kopā ar `09:00` uztur noteikumu līdz 09:30. |
| **Tikai plānotā balsošana** | Izslēgts; slēdzis. | Ar aktīvu norādītu grafiku aizliedz parasto un beigu loga balsošanu ārpus logiem. Piemēram, ieslēdziet, lai parasto balsošanu saglabātu kārtu sākumiem. Flash, noslēguma balsošanai un balsošanai pirms Boost joprojām ir priekšroka. |

Abi sākumu saraksti ir alternatīvas. Nav vienlaikus jāsakrīt pulksteņa laikam un nobīdei pirms beigām. Vienā sarakstā nedrīkst atkārtot ierakstus. Bez sākumiem nav aktīva grafika; slēdži vieni paši neizveido balsošanas logu.

### Piemērs: divu kārtu sākumi

Atveriet **Uzstādījumi → Laika noteikumi → Plānotā balsošana**. Ieslēdziet **Izmantot plānoto balsošanu**, ar **Pievienot laiku** izveidojiet rindas 09:00 un 18:00, laukā **Balsošanas logs (minūtes)** ievadiet 30 un ieslēdziet **Tikai plānotā balsošana**. Nospiediet **Saglabāt**, tad galvenajā ekrānā **Sākt automātisko balsošanu**, ja tā ir apturēta.

Plānotais noteikums tiecas uz 100 % no 09:00 līdz 09:30 un no 18:00 līdz 18:30. Ārpus šiem logiem parastā sliekšņa balsošana gaida. Pauze var bloķēt šos logus, bet noslēguma balsošana paliek izņēmums.

Ja automātiskā balsošana ir apturēta visu plānoto logu, šo logu vēlāk neatkārto. Ja vēlaties parasto balsošanu starp plānotajiem logiem, atstājiet Tikai plānotā balsošana izslēgtu.

## Balsošanas pauzes

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/voting-pause.png)

Atveriet **Uzstādījumi → Laika noteikumi → Balsošanas pauze** vai izaicinājuma paša uzstādījumus. Izvēlieties slēdzi, sākuma laikus un ilgumu, tad nospiediet **Saglabāt**.

Šiem četriem uzstādījumiem ir izaicinājumu vērtības un globāli noklusējumi.

| Uzstādījums | Noklusējums; robežas | Mērķis un piemērs |
|---|---|---|
| **Balsošanas pauze** | Izslēgts; slēdzis. | Ieslēdz parastās automātiskās balsošanas pauzes. Piemēram, ieslēdziet klusākajam nakts periodam. |
| **Pauzes laiki** | Nav laiku; līdz sešiem dažādiem ikdienas laikiem no 00:00 līdz 23:59. | Katram sākumam izmantojiet **Pievienot laiku**, piemēram, 01:30. Noņemiet visas rindas, lai izslēgtu ikdienas pauzes. |
| **Pauze pirms beigām** | Nav intervālu; līdz sešiem dažādiem intervāliem, katrs no 1 minūtes līdz 720 stundām. | Izmantojiet **Pievienot intervālu** un ievadiet stundas un minūtes. Piemēram, 6 stundas sāk pauzi 6 stundas pirms beigām. Rinda ar abiem laukiem uz nulles nedod sākumu. |
| **Pauzes ilgums (minūtes)** | 240 minūtes; vesels skaitlis 5–720. | Katras pauzes ilgums. Piemēram, 270 ar `01:30` aptur līdz 06:00. |

Pulksteņa sākumi un sākumi pirms beigām ir alternatīvas, tāpat kā plānotajai balsošanai.

Pauze aizliedz plānoto balsošanu un parasto vai beigu loga sliekšņa balsošanu. Flash, noslēguma balsošanai un balsošanai pirms Boost ir priekšroka pār pauzi. Manuālās balsis, Boost un Turbo netiek apturēti.

Piemērs: nakts pauzei ieslēdziet Balsošanas pauzi, pievienojiet `01:30` un norādiet 270 minūtes. Saglabājiet plānoto balsošanu 09:00, ja vēlaties vēlākas rīta kārtas sākumu. Lietotne turpina pārbaudes pauzes laikā un var veikt neatkarīgi ieslēgtās darbības.

## Saglabātas izvēles pārskatīšana

Atveriet izaicinājuma paša uzstādījumus. Izmantojiet attiecīgo atiestatīšanas vadīklu, lai noņemtu izaicinājuma vērtību un atkal piemērotu mantoto noteikumu vai profilu. Tā var atklāt mantotu vērtību, nevis iebūvēto noklusējumu.

Nospiediet **Saglabāt** un pārskatiet gaidāmās darbības izaicinājuma kartītē. Saglabāšana var ietekmēt jau darbojošos balsošanu. Gaidāmās darbības rāda pašreizējo plānu, nevis garantē, ka savienojums un foto atbilstība atļaus katru darbību.

## Saistītās lapas

[Balsošana un tās laiki](LV-Voting-and-Timing) · [Lietotnes uzstādījumi](LV-Settings-Application) · [Boost un Turbo uzstādījumi](LV-Settings-Boost-and-Turbo) · [Izaicinājumu noteikumi un profili](LV-Challenge-Rules-and-Profiles) · [Scenāriji](LV-Scenarios) · [Piemēri](LV-Examples)
