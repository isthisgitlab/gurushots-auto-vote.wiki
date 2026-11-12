# Lietotnes uzstādījumi

[Home](Home) · [English](EN-Settings-Application)

Lietotnes preferences nosaka saskarni, pulksteņa laiku interpretāciju, pieteikšanās saglabāšanu un pieprasījumu darbību. Tās ir atsevišķas no izaicinājumu balsošanas uzstādījumiem un vērtībām, ko lietotne pārvalda pati.

Šī pamācība apraksta pašreizējo izstrādes versiju. Pirms salīdzināšanas ar savu lietotni izlasiet [versiju tvērumu](Home#versiju-tvērums).

Pilnajā shēmā ir **107 atslēgas: 103 grupēti uzstādījumi un četras negrupētas iekšējā stāvokļa vērtības**. Ārpus shēmas esošās lietotnes preferences šim skaitam nepieskaita.

## Uzstādījuma atrašana un saglabāšana

1. Atveriet **Uzstādījumi** un izvēlieties **Lietotnes uzstādījumi**, lai mainītu saskarnes un savienojuma preferences.
2. Filtrā meklējiet uzstādījuma redzamo nosaukumu vai aprakstu.
3. Mainiet vērtību un izvēlieties **Saglabāt**.
4. Pirms aiziešanas pārbaudiet izceltās nederīgās vērtības.

Ja filtrs atrod uzstādījuma nosaukumu, nosaukumu atbilstībai ir priekšroka pār atbilstību tikai aprakstā. Atbilstošs sadaļas virsraksts var parādīt visu sadaļu. Notīriet filtru, ja blakus esošs uzstādījums šķiet pazudis.

Galvenā saglabāšanas darbība neaizstāj profilu, noteikumu vai scenāriju redaktoru atsevišķo saglabāšanu. Izmantojiet to pašu vadīklas un ievērojiet brīdinājumus par nesaglabātu darbu. Sadaļas paslēpšana ar filtru nenozīmē, ka tās izmaiņas ir atmestas.

Atiestatīšanas vadīkla atjauno piemērojamo noklusējumu. Izaicinājuma vērtības noņemšana var atklāt noteikuma vai profila vērtību, nevis shēmas noklusējumu. Pirms mantotās darbības atiestatīšanas izlasiet [Izaicinājumu noteikumi un profili](LV-Challenge-Rules-and-Profiles).

## Izskats un valoda

Šīs ir lietotnes preferences, nevis shēmas atslēgas.

| Saskarnes nosaukums un atslēga | Noklusējums un atļautās vērtības | Darbība un piemērs |
|---|---|---|
| **Tēma** — `theme` | `light`; izvēlieties tālāk norādītu atbalstīto tēmu. | Maina saskarnes krāsas. Piemēram, `dark` dod tumšāku skatu un nemaina balsošanu. |
| **Valoda** — `language` | `en`; `en` vai `lv`. | Izvēlas angļu vai latviešu saskarni. Piemēram, pārslēdziet valodu uz latviešu, saglabājot tās pašas balsošanas vērtības. |

Atbalstītie tēmu identifikatori:

`light`, `dark`, `cupcake`, `bumblebee`, `emerald`, `corporate`, `synthwave`, `retro`, `cyberpunk`, `valentine`, `halloween`, `garden`, `forest`, `aqua`, `lofi`, `pastel`, `fantasy`, `wireframe`, `black`, `luxury`, `dracula`, `cmyk`, `autumn`, `business`, `acid`, `lemonade`, `night`, `coffee`, `winter`, `dim`, `nord`, `sunset`, `caramellatte`, `abyss`, `silk`.

Parasti šīs preferences pieder darbojošajai lietotnei. Pārī savienotā tālvadības lapā tēmu, valodu un abas kompakto kartīšu preferences glabā pašā tālvadības ierīcē. Tālruņa skata maiņa nemaina saimniekierīces balsošanu.

## Laika josla un papildu joslas

**Laika josla** (`timezone`) pēc noklusējuma ir `Europe/Riga`. Tā nosaka ikdienas pulksteņa noteikumus, beigu laika interpretāciju un laiku attēlojumu. Tā ir globāla, nevis katram izaicinājumam atsevišķa.

Iebūvētās izvēles ietver `Europe/Riga` un `UTC`. Ar laika joslas vadīklu var pievienot atbalstītu IANA joslu, piemēram, `Europe/London`. Vērtība `local` izmanto ierīces laika joslu.

Ja vērtības nav, izmanto `Europe/Riga`. Tukša vai nezināma vērtība nozīmē UTC. Atpazītie nosaukumi ir atkarīgi no platformas laika joslu datiem, tāpēc pēc papildu joslas pievienošanas pārbaudiet attēlotos laikus.

Piemērs: ikdienas balsošanas laiks `09:00` seko Europe/Riga, kamēr tā ir izvēlēta, arī tad, ja dators atrodas citur. Relatīvs nosacījums, piemēram, 4 stundas pirms beigām, joprojām seko izaicinājuma faktiskajam termiņam.

`customTimezones` noklusējums ir `[]`. Tas ir izvēlnes papildu pieņemto laika joslu saraksts, nevis otra aktīvā josla. Pievienojot `Europe/London`, to var izvēlēties, bet aktīvā josla nemainās, kamēr to neizvēlaties. Sarakstā ir virknes, un shēma nenosaka ierakstu skaita ierobežojumu. Iebūvētās izvēles ar papildu ierakstu noņemšanas vadīklu nevar izdzēst.

Pāreja uz vasaras vai ziemas laiku var mainīt ikdienas notikumu brīžus. Skatiet [Balsošana un tās laiki](LV-Voting-and-Timing).

## Pārbaudes biežums

Abi pārbaudes biežuma lauki pieņem daļskaitļus. Piemēram, 1,5 minūtes ir 90 sekundes.

Saskarne pārāk mazu `Max` vērtību palielina līdz `Min`. Ja saglabātā `Max` vērtība ir mazāka par `Min`, parastā plānošana izmanto `Min` kā nemainīgu intervālu.

Lietotnes pārbaudes biežumam ir divi lauki:

| Lauks un atslēga | Noklusējums | Robežas un mērvienība |
|---|---|---|
| **Min** — `checkFrequencyMin` | 3 | 1–60 minūtes. |
| **Max** — `checkFrequencyMax` | 3 | 1–60 minūtes |

Abi ir globāli. Vienādas vērtības dod nemainīgu parasto intervālu. Atšķirīgas vērtības ļauj katram ciklam izvēlēties nejaušu intervālu šajās robežās.

Piemērs: Min 3 un Max 5 nozīmē parastās pārbaudes ar 3–5 minūšu intervālu. Tas neaizliedz agrāku pārbaudi pie svarīga termiņa.

Nav jāsamazina parastais intervāls tikai tāpēc, lai atdarinātu noslēguma balsošanu. **Pēdējās minūtes pārbaudes biežums** atsevišķi nosaka biežākās noslēguma pārbaudes. Laiku lapā aprakstīti svarīgie brīži, minimālā pauze un atkārtošana pēc ielādes kļūmes.

## Pieprasījumu atkārtošana un gaidīšanas laiks

Gaidīšanas laiks pieņem arī sekunžu daļskaitļus. Piemēram, 1,5 sekundes ir 1500 milisekundes.

Šīs ir globālas lietotnes preferences. Tās nevar atsevišķi noteikt katram izaicinājumam.

| Saskarnes nosaukums vai saglabātā preference | Noklusējums | Atļautās vērtības un piemērs |
|---|---|---|
| **Atkārtoti mēģinājumi** — `apiMaxRetries` | 3 | Vesels skaitlis 0–10. `0` izslēdz īslaicīgu kļūmju atkārtošanu. Piemēram, 2 atļauj divus atkārtojumus pēc sākotnējā piemērotā pieprasījuma. |
| **Pauze starp mēģinājumiem (ms)** — `apiRetryBaseDelayMs` | 1000 ms | Vesels skaitlis 100–10 000 ms; saskarnes solis ir 100 ms. Tā ir augošās atkārtojumu pauzes sākumvērtība, nevis nemainīga kopējā pauze. Piemēram, 2000 sāk ar 2 sekunžu pamatu. |
| **Gaidīšanas laiks** — `apiTimeout` | 30 sekundes | 1–300 sekundes. Šai saglabātajai pieprasījumu preferencei pašreizējā lietotnes uzstādījumu panelī nav skaitliska lauka. Piemēram, 60 ļauj parastam pieprasījumam gaidīt līdz minūtei pirms noildzes apstrādes. |

Atkārtojumi attiecas uz piemērotām īslaicīgām kļūmēm. Tas nenozīmē, ka atkārto katru darbību. Valūtas tērēšanai ir atsevišķs vienreizējas nosūtīšanas ceļš; neskaidrs rezultāts nav atļauja tērēt vēlreiz.

Garāks gaidīšanas laiks var pagarināt neveiksmīgu ciklu. Tas neizlabo nepareizus pieteikšanās datus un negarantē, ka noilgušais pieprasījums nesasniedza GuruShots.

## Pieteikšanās saglabāšana

**Saglabāt pieteikšanos** (`stayLoggedIn`) ir pieteikšanās ekrāna preference. Noklusējums ir `false`; atļauts `true` vai `false`.

Ieslēdziet to, ja vēlaties saglabāt pieteikšanos nākamajām palaišanas reizēm. Atstājiet izslēgtu, ja vēlaties pieteikties atkārtoti. Piemēram, koplietotā datorā saglabāšanu var atstāt izslēgtu, bet personīgai bez uzraudzības darbojošai instancei tā var būt vajadzīga darbības atsākšanai.

Šī preference pati nesāk balsošanu. Pieteikšanās un automātiskās balsošanas atjaunošana ir atsevišķas darbības.

Neievietojiet saglabātos autentifikācijas datus atbalsta pieteikumā, wiki piemērā vai koplietotā konfigurācijā.

## Palaišana, atrašana un kompaktās kartītes

Šie četri ieraksti pieder grupētajai shēmai.

| Saskarnes nosaukums un atslēga | Noklusējums; vērtības; tvērums | Skaidrojums un piemērs |
|---|---|---|
| **Gaidīt pēc palaišanas, pirms atsākt automātisko balsošanu** — `autovoteStartupDelay` | 60 sekundes; vesels skaitlis 0–3600; globāls. | Atliek pārtrauktas automātiskās sesijas atjaunošanu. `0` atsāk uzreiz. Piemēram, 120 dod iespēju pēc palaišanas pārskatīt uzstādījumus, pirms automatizācija atsāk darbības. |
| **Cik stundas uz priekšu rādīt gaidāmos izaicinājumus** — `discoverUpcomingHours` | 24 stundas; vesels skaitlis 0–168; globāls. | Atrašanas skatā iekļauj gaidāmos izaicinājumus šajā periodā. `0` rāda tikai atvērtos. Piemēram, 48 ļauj sagatavot foto izaicinājumiem, kas sāksies divu dienu laikā. |
| **Kompaktas kartītes** — `compactCards` | `false`; loģiska vērtība; globāls noklusējums ar izaicinājumu vērtībām. | Izmanto mazāku izaicinājuma kartīti. Piemēram, lielāko daļu atstājiet kompaktu, bet svarīgo izaicinājumu detalizētu. Tas maina attēlojumu, nevis automatizāciju. |
| **Darbības kompaktajās kartītēs** — `compactCardActions` | `false`; loģiska vērtība; globāls. | Rāda darbību pogas kompaktajās kartītēs. Piemēram, ieslēdziet, lai manuālās darbības būtu pieejamas bez katras kartītes izvēršanas. Tas nemaina detalizēto kartīšu automatizāciju. |

Palaišanas gaidīšanas laikā tūlītējas sākšanas poga sāk sesiju, bet atteikšanās no atsākšanas atceļ atjaunošanu. Gaidīšanu skaita no lietotnes palaišanas, nevis uzstādījumu loga atvēršanas.

Tieša CLI komanda `start` šo atjaunošanas pauzi negaida. Arī jau darbojošos Android vietējo pakalpojumu var pārņemt bez jaunas gaidīšanas.

Gaidāma izaicinājuma atrašana tam nepievienojas pirms sākuma. Arī iepriekšēja foto izvēle pati par sevi nepievienojas izaicinājumam.

Tālvadības lapā kompakto kartīšu preferences pieder tās ierīces skatam. Tās nemaina saimniekierīces darbību mērķus.

## Shēmas iekšējais stāvoklis

Šīm četrām shēmas atslēgām nav uzstādījumu grupas. Tās pārvalda lietotnes darbības, nevis parastie maināmie lauki.

| Atslēga | Noklusējums un derīgā forma | Mērķis un piemērs |
|---|---|---|
| `autovoteRunning` | `false`; loģiska vērtība. | Saglabā sākšanas un apturēšanas stāvokli atjaunošanai. Sākot balsošanu, to atzīmē; nākamajā palaišanā var piedāvāt atsākšanu. |
| `autovoteStartedLaunch` | `0`; nenegatīvs vesels skaitlis, milisekundes kopš Unix laika sākuma. | Norāda palaišanu, kurā sesija patiešām sākta. `0` nozīmē nezināmu vai nekad nesāktu. Datora miega un aizvēršanas darbības var atšķirt aktīvu sesiju no gaidāmas atjaunošanas. |
| `skipUpdateVersion` | `''`; virkne. | Saglabā izlaisto atjauninājuma versiju platformās, kas izmanto šo vērtību. Tukša virkne nozīmē, ka tādas nav. To pārvalda atjauninātāja izlaišanas darbība; darbvirsma izmanto arī atjauninājumu metadatus. |
| `noticeAcknowledgedVersion` | `0`; nenegatīvs vesels skaitlis. | Saglabā neoficiālās lietotnes paziņojuma apstiprinājumu. `0` nozīmē, ka tas nav apstiprināts. Jaunāka paziņojuma versija var prasīt apstiprinājumu vēlreiz. |

Nesāciet sesiju, rediģējot šīs vērtības. Izmantojiet saskarnes vai CLI darbības, lai darbības stāvoklis atbilstu saglabātajam.

## Citi lietotnes saglabātie dati

Tālāk norādītais neietilpst četrās iekšējās shēmas atslēgās:

- `app.mock` izvēlas demonstrācijas darbību. Izlaistajās būvēs noklusējums ir izslēgts, bet izstrādes vidē tas var būt ieslēgts. Demonstrācijas darbības nav darbības reālā GuruShots kontā.
- `app.onboardingCompleted` noklusējums ir `false`; tas saglabā ievada pabeigšanu.
- `app.windowBounds` glabā datora logu novietojumu un izmērus. Sākotnējais pieteikšanās un galvenā loga izmērs ir 800 × 960, bet novietojumu izvēlas sistēma.
- `auth` glabā pieteikšanās stāvokli, arī privātās autentifikācijas vērtības un pēdējo lietotājvārdu.
- `defaults`, `profiles`, `rules` un `challenges` glabā globālās vērtības, atkārtoti izmantojamos profilus, sakārtotos noteikumus un izaicinājumu izvēles vai piespraudes.
- `scenarios` glabā scenāriju dokumentus. Izpildes progress un citi ieraksti, piemēram, foto vecums un valūtas lietošanas vēsture, ir pārvaldīts stāvoklis, nevis rediģējamas uzstādījumu rindas.
- `version` un `imported` apraksta konfigurācijas formātu un importa ierakstu.

Piemēram, datora loga pārvietošana maina loga stāvokli, nevis balsošanas vērtību. Foto piespraušana maina izaicinājuma izvēles, nevis pievieno jaunu shēmas uzstādījumu.

`config.json` ir saglabāto uzstādījumu patiesības avots. Izņēmums ir tālvadības vietējās skata preferences. Nemainiet autentifikācijas vai darbības stāvokli ar roku, lai labotu sesiju; izmantojiet [Problēmu novēršana un dati](LV-Troubleshooting-and-Data).

## Saistītās lapas

[Balsošanas uzstādījumi](LV-Settings-Voting) · [Boost un Turbo uzstādījumi](LV-Settings-Boost-and-Turbo) · [Balsošana un tās laiki](LV-Voting-and-Timing) · [Tālvadība](LV-Remote-Access) · [Darbvirsma, Android un tīmeklis](LV-Desktop-Android-and-Web) · [CLI](LV-CLI)
