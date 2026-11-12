# Problēmas un dati

[Home](Home) · [English](EN-Troubleshooting-and-Data)

Vispirms pārbaudiet uzstādīto versiju, skarto izaicinājumu un jaunāko izlaišanas iemeslu. Tukšs lauks, neveiksmīgs pieprasījums vai nezināms rezultāts nepierāda, ka darbība nav notikusi.

## Cēloņa atrašana

| Pazīme | Iespējamais cēlonis un nākamais solis |
| --- | --- |
| Jāpiesakās vai beidzies pilnvaras derīgums | Piesakieties atkārtoti; ja tas atkārtojas, pārbaudiet sistēmas pulksteni |
| Tīkla kļūdas | Pārbaudiet savienojumu un ugunsmūri; ja GuruShots nav pieejams, mēģiniet vēlāk |
| Pieprasījumiem beidzas gaidīšanas laiks | Pārskatiet `apiTimeout`; vajadzības gadījumā palieliniet to atļautajā 1–300 sekunžu diapazonā |
| Pieprasījumu biežuma ierobežojums | Apturiet liekos balsotājus, pārtrauciet pieprasījumus un atsāciet ar vienu instanci |
| Balsošana ieslēgta, bet nekas nenotiek | Pārbaudiet ekspozīciju, aktīvo slieksni, Manual Only, Only Boost, pēdējo minūšu režīmu, pauzes, grafikus un scenāriju |
| Vote darbojas citādi nekā Run | Vote tieši mērķē uz 100 %; Run ievēro automātiskos noteikumus |
| Foto netiek piedāvāts | Atjaunojiet atbilstību; foto var būt izmantots citur, uzvarējis, noraidīts vai izslēgts ar atlasi |
| Foto šķiet neatbilstošs tēmai | Pārskatiet tēmas birkas un izvēlētos foto; modeļa vērtējums negarantē atbilstību |
| Vizuālā pārbaude nav pieejama | Lite būve, trūkstoši modeļa faili, izpildes kļūme vai vietas trūkums; atlase var turpināties bez vizuāliem pierādījumiem |
| Boost vai Turbo netiek izmantots | Pārbaudiet pieejamību, laiku, mērķi, piesaistu konfliktus, jauna foto gaidīšanu un tēmas nenoteiktību |
| Termiņš nokavēts miega laikā | Ierīce nevarēja rīkoties; atstājiet to nomodā vai izvēlieties piemērotu pastāvīgi darbināmu ierīci |
| Android apstājas fonā | Pārbaudiet paziņojumus, akumulatoru, ražotāja ierobežojumus un precīzu modinājumu atļaujas |
| Attālā piekļuve nesavienojas | Pārbaudiet datoru, atslēgas maiņu, versijas, tālruņu skaitu un macOS vietējā tīkla atļauju |
| Logs ir ārpus ekrāna | Izmantojiet komandrindas `reset-windows` |
| Otrā palaišana nerāda logu | Esošā instance var būt sastingusi; aizveriet tās procesu sistēmas uzdevumu pārvaldniekā un atveriet lietotni no jauna |
| Uzstādījumus nevar saglabāt | Izlasiet atkopšanas paziņojumu; pārbaudiet mapes īpašnieku, piekļuvi un vietu diskā |
| Maksas pievienošanās rezultāts nav zināms | Pirms maksājuma ieraksta noņemšanas pārbaudiet GuruShots atlikumu un izaicinājumu |
| Scenārijs apturēts | Izlasiet progresa kļūdu; neatiestatiet to, kamēr nav skaidras atkārtošanas sekas |

Parasto pieprasījumu atkārtošanu nosaka `apiMaxRetries` un `apiRetryBaseDelayMs`. Tie neatļauj atkārtot tēriņu ar nezināmu rezultātu. Valūtas tēriņa pieprasījums tiek nosūtīts vienu reizi.

## Tēmas nenoteiktība un nezināms rezultāts

Tās ir atšķirīgas problēmas.

`protectUncertainAutoSubmits` attiecas uz pierādījumiem, ka automātiski iesniegtais foto attēlo izaicinājuma tēmu. Tas nenozīmē nezināmu tīkla iesniegšanas rezultātu. Lietotāja izvēlētajiem un manuāli iesniegtajiem foto šī tēmas nenoteiktības reģistrēšana netiek piemērota.

Ja vizuālu pierādījumu nav, semantiskā un tēmas birku informācija joprojām var noteikt nenoteiktības atzīmi. Trūkstošs modelis vai atteikšanās vērtēt negarantē, ka foto šādu atzīmi nesaņems.

Ja aizsardzība ieslēgta:

- Parasts ar atslēgu atbloķēts Boost var izlaist nenoteiktu mērķi.
- Piesaistīts mērķis, mērķis piesaistes atbrīvošanas brīdī, pēc gaidīšanas laika pieejams Boost un ārkārtas gadījumi apiet šo Boost pārbaudi.
- Turbo izlaiž nenoteiktu mērķi, ja vien tas nav piesaistīts vai nav ārkārtas logs.

Nezināms tīkla rezultāts nozīmē, ka lietotne nav saņēmusi apstiprinājumu. Pirms atkārtotas iesniegšanas, tēriņa vai attālas darbības pārbaudiet īsto izaicinājumu.

## Žurnālu apskate, neizpaužot konta datus

Atveriet žurnālu logu tulkotam tiešsaistes skatam. Saglabātie faili ir angļu valodā. Šīs komandrindas komandas tikai lasa žurnālus:

```sh
./gurucli logs --error --lines=50
./gurucli logs --settings --lines=50
./gurucli logs --follow
```

Žurnālos var būt ar kontu saistītas vērtības. Slēpšana attiecas tikai uz zināmiem laukiem. Pirms fragmentu kopīgošanas tos pārbaudiet.

Paša būvētas lietotnes var rakstīt neapstrādātus atkļūdošanas žurnālus ar piekļuves datiem, autentifikācijas pilnvarām, savienošanas atslēgām un API datiem. Tos nekad neaugšupielādējiet. Publicētās būves un Android šādu žurnālu neraksta.

Problēmas pieteikumā norādiet versiju, operētājsistēmu, darbību, gaidīto un novēroto rezultātu. Pievienojiet tikai pārbaudītus fragmentus bez piekļuves datiem. [GitHub problēmu pieteikumi ir publiski](https://github.com/isthisgitlab/gurushots-auto-vote/issues).

## Lietotnes datu atrašana

| Sistēma | Publicētās lietotnes datu mape |
| --- | --- |
| macOS | `~/Library/Application Support/gurushots-auto-vote/` |
| Windows | `%APPDATA%\gurushots-auto-vote\` |
| Linux | `~/.config/gurushots-auto-vote/` |
| Android | Privātā lietotnes krātuve |

Datora lietotne un publicētā komandrinda izmanto vienu mapi. Pirmkoda palaišana izmanto blakus esošo `gurushots-auto-vote-dev` mapi.

`config.json` ir pašreizējais uzstādījumu avots. Tajā vienkāršā tekstā ir arī saglabātā autentifikācijas pilnvara. Citos failos glabājas progress, metadati, žurnāli, kešatmiņas un savienošanas stāvoklis. Pilnā komandrindas būve tur var izpakot attēlu modeļa izpildvidi.

Nemainiet autentifikāciju un iekšējo sesijas stāvokli ar roku. Četras negrupētās shēmas vērtības pārvalda lietotne:

| Atslēga | Nozīme |
| --- | --- |
| `autovoteRunning` | Vai bija ieslēgta automātiskā sesija |
| `autovoteStartedLaunch` | Ar sesiju saistītās palaišanas laiks |
| `skipUpdateVersion` | Izlaistās atjauninājuma versijas stāvoklis, kur to glabā uzstādījumos |
| `noticeAcknowledgedVersion` | Apstiprinātā neatkarības paziņojuma versija |

Lietotne mēģina atļaut failu lasīšanu tikai jūsu kontam. Failu sistēma bez piemērotām atļaujām var atstāt datus pieejamus citiem vietējiem lietotājiem. Uzskatiet šo vietu par privātu arī tad, ja saglabāšana izdodas.

## Uzstādījumu atkopšana

Atkopšanas paziņojums paskaidro, vai pašlaik tiek izmantotas noklusējuma vērtības un vai saglabāšana ir bloķēta.

Ja bojāto `config.json` var pārvietot, lietotne saglabā to kā `config.json.corrupt-<timestamp>` un izmanto noklusējuma vērtības. Bojātajā kopijā joprojām var būt autentifikācijas pilnvara. Izdzēsiet kopiju, kad tā vairs nav vajadzīga.

Ja failu nevar nolasīt vai pārvietot, saglabāšana paliek bloķēta, lai to nepārrakstītu. Atjaunojiet piekļuvi un ļaujiet lietotnei lasīt vēlreiz.

Gaidoša importa gadījumā Retry mēģina vēlreiz. Start fresh izvēlas noklusējuma vērtības un atstāj importa avotu vietā. Komandrindā vajadzīgs `--force`, lai izvēlētos noklusējuma vērtības laikā, kad imports vēl varētu izdoties. Pirms izmantošanas izvērtējiet sekas.

Importa pārskats norāda neatrisinātas profilu vai scenāriju atsauces. Pārskata atzīmēšana kā apskatīta šīs atsauces neizlabo.

Saglabātajos `settings.json` un `settings.json.original` var būt pieteikšanās dati. Atteikšanās no konta šīs kopijas nenoņem. Tie nav pašreizējais uzstādījumu avots.

## Apzināta atiestatīšana un dzēšana

Uzstādījumu atiestatīšana atšķiras no visu datu dzēšanas. Izaicinājuma vērtības noņemšana atjauno mantošanu. Profila piemērošana aizstāj izaicinājuma vērtības. Scenārija atiestatīšana noņem progresu un tēriņu skaitītājus, tāpēc pabeigtas darbības un darbības ar nezināmu rezultātu var atkārtoties.

Visu vietējo datu dzēšana ir neatgriezeniska. Tā noņem saglabāto pieteikšanos, uzstādījumus, profilus, scenārijus, progresu, krātuves, statistiku, žurnālus, fona pakalpojuma stāvokli un izpakoto komandrindas izpildvidi. Tā neizdzēš GuruShots kontu, neatceļ iesniegtos foto un neatmaksā resursus.

1. Apturiet automātisko balsošanu un sagaidiet pašreizējā cikla beigas.
2. Aizveriet citas datora, tīmekļa un komandrindas sesijas, kas izmanto šos datus.
3. Lietotnes uzstādījumu sadaļā About and data atveriet Danger zone un Delete all local data.
4. Izlasiet un apstipriniet dzēšanu.

Dzēšanai komandrindā vispirms aizveriet datora lietotni un apturiet tīmekļa serveri. Tikai pēc datu zuduma pieņemšanas izpildiet:

```sh
./gurucli reset-data --yes
```

Komanda atsakās dzēst, kamēr cita sesija izmanto datus. Pēc dzēšanas datora lietotne atgriežas pieteikšanās logā. Tīmekļa serveris jāpalaiž no jauna. Android lietotnes krātuves tīrīšana vai atinstalēšana arī noņem vietējos datus.

Lejupielādēts datora atjauninājuma uzstādītājs var palikt ārpus datu mapes lietotāja kešatmiņas mapē `gurushots-auto-vote-updater`. Tālruņa grāmatzīmes, vēsture un saglabātās savienošanas saites jānoņem atsevišķi.

## Privātums ikdienā

Konta pieprasījumiem lietotne nosūta autentifikācijas pilnvaru GuruShots, izmantojot HTTPS. Vietējā attēlu analīze darbojas ierīcē. Tas nenozīmē, ka uzstādījumus, žurnālus vai attālo piekļuvi var droši publicēt.

Projekta vietnes privātuma apraksts ir atsevišķs no lietotnes konta datu apstrādes. Attālo releju ierobežojumi aprakstīti sadaļā [Attālā piekļuve](LV-Remote-Access).

Atteikšanās no konta noņem pašreiz saglabāto pilnvaru, bet atstāj citus vietējos datus. Ja atteikšanās ziņo, ka saglabāšana neizdevās, neuzskatiet pilnvaru par noņemtu. Izlabojiet uzstādījumu glabāšanas problēmu un mēģiniet vēlreiz.

Saistītās lapas: [Komandrinda](LV-CLI) · [Attālā piekļuve](LV-Remote-Access) · [Dators, Android un tīmeklis](LV-Desktop-Android-and-Web) · [Lietotnes uzstādījumi](LV-Settings-Application)
