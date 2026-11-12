# Darba sākšana

[Home](Home) · [English](EN-Getting-Started)

Uzstādi lietotni ierīcē, kas balsos, piesakies un pārskati atļautās darbības. Vienam kontam vienlaikus ļauj balsot tikai vienai lietotnei.

Redzamība ir GuruShots procentu rādītājs. Šajā pamācībā to sauc arī par ekspozīciju. Latviešu saskarnē meklē nosaukumu Redzamība.

Šis ir neatkarīgs, neoficiāls projekts. Tas nav saistīts ar GuruShots, un GuruShots to nav apstiprinājis un nesponsorē. Automatizācija var izraisīt konta ierobežošanu vai apturēšanu. Neviens uzstādījumu kopums negarantē konta drošību vai rezultātus.

## Izvēlies lejupielādi

Stabilās versijas failus meklē [stabilā laidiena lapā](https://github.com/isthisgitlab/gurushots-auto-vote/releases/latest). Pamācības pārbaudes laikā stabilā versija bija `1.15.7`. Konkrētās beta versijas faili ir [v1.15.8-beta.0 laidiena lapā](https://github.com/isthisgitlab/gurushots-auto-vote/releases/tag/v1.15.8-beta.0).

Pamācība apraksta vietējo izstrādes versiju. Tajā var būt izmaiņas, kuru nav nevienā no šīm lejupielādēm. Izlasi, [kuras versijas apraksta pamācība](Home#versiju-tvērums), īpaši pirms attālās piekļuves izmantošanas.

Izvēlies operētājsistēmai un procesoram atbilstošu failu:

| Ierīce | Lejupielāde |
| --- | --- |
| Windows x64 | Pārnēsājamais `.exe` fails |
| macOS ar Apple silicon | arm64 `.dmg` vai `.app.zip` |
| Linux x64 | Atbilstošais `.AppImage` |
| Android 8 vai jaunāks | `.apk` |

Pilnajā versijā ir attēlu atpazīšanas modelis, kas darbojas ierīcē un palīdz pārbaudīt, vai foto atbilst tēmai. Lite versijā tā nav, tāpēc lietotne foto izvēlas automātiski bez vizuālas pārbaudes. Snap Turbo parasti vajadzīgs modelis. Atsevišķa iespēja ļauj sniegt vienkāršotas atbildes bez tā; pirms ieslēgšanas izlasi [Pilnās un lite būves](LV-Desktop-Android-and-Web#pilnās-un-lite-būves). Modelis var kļūdīties vai nespēt novērtēt foto.

## Uzstādīšana datorā

1. Lejupielādē failu no izvēlētā laidiena lapas.
2. Windows vidē atver pārnēsājamo izpildfailu. macOS vidē atver DMG vai arhīvu un pārvieto lietotni uz Applications. Linux vidē faila atļaujās atļauj AppImage izpildi un atver to.
3. Atver lietotni un izlasi paziņojumu par tās neatkarīgo statusu.

Lejupielādētajiem failiem nav izdevēja paraksta. Windows var parādīt SmartScreen brīdinājumu, bet macOS var parādīt Gatekeeper brīdinājumu. Pirms turpināšanas pārbaudi faila izcelsmi.

Ja macOS bloķē nepazīstama izstrādātāja lietotni, vispirms pārbaudi tās izcelsmi. Ja izvēlies turpināt, pēc bloķētā atvēršanas mēģinājuma atver sistēmas sadaļu System Settings → Privacy & Security un izmanto Open Anyway, ja macOS to piedāvā. Šis izņēmums nepārbauda lietotnes uzticamību. Ievēro [Apple pamācību](https://support.apple.com/en-ie/102445), kas atbilst tavai macOS versijai.

## Uzstādīšana Android ierīcē

1. Lejupielādē APK no izvēlētā laidiena lapas.
2. Atver failu un atļauj uzstādīšanu izmantotajai pārlūkprogrammai vai failu pārvaldniekam.
3. Atļauj paziņojumus un neierobežotu akumulatora izmantošanu.
4. Android uzstādījumos pārbaudi precīzu modinājumu atļauju.

Android un ierīces ražotāja ierobežojumi joprojām var apturēt darbu fonā. Izlasi [platformu ierobežojumus](LV-Desktop-Android-and-Web).

## Pieteikšanās un sesijas saglabāšana

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/login.png)

1. Pieteikšanās logā izvēlies valodu un tēmu.
2. Laukā Lietotājvārds ievadi savu GuruShots e-pastu, bet laukā Parole ievadi paroli.
3. Ja vēlies saglabāt pieteikšanos, atzīmē Saglabāt pieteikšanos. Nospied Pieteikties.

Pēc noklusējuma pieteikšanās saglabāšana ir izslēgta. Ja tā ir izslēgta un automātiskā balsošana apturēta, nākamajā lietotnes atvēršanas reizē var būt jāpiesakās atkārtoti. Ja Android automātiskā balsošana ir ieslēgta, lietotne saglabā darbam fonā vajadzīgo piekļuvi.

Lietotne ierīcē saglabā piekļuves datus, ar kuriem tā var izmantot tavu GuruShots kontu. Neizpaud lietotnes datu mapes saturu. Atteikšanās no konta noņem pašreiz saglabātos piekļuves datus, bet neizdzēš visus uzstādījumus, žurnālus un saglabātos failus. Saglabātajās kopijās piekļuves dati var palikt. Vairāk lasi par [datiem un privātumu](LV-Troubleshooting-and-Data).

## Pārbaude pirms sākšanas

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/overview.png)

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/challenge-settings.png)

1. Nospied augšējās joslas zobratu Uzstādījumi. Atver Lietotnes uzstādījumi un pārbaudi lauku Laika josla. Ikdienas grafiki izmanto šo laika joslu; noklusējums ir Europe/Riga.
2. Sadaļā Pamata pārskati balsošanu, Boost, Turbo un resursu izmantošanu. Sadaļā Foto pārskati iesniegšanu un pievienošanos. Sadaļā Laika noteikumi pārskati grafikus un pauzes.
3. Nospied Saglabāt. Ja vienam izaicinājumam vajadzīgi citi uzstādījumi, atver tā kartītes zobratu, maini vērtības un nospied Saglabāt arī tur.
4. Galvenajā logā nospied Sākt automātisko balsošanu un pārbaudi pirmā cikla statusu. Datorā lietotnes izvēlnē izvēlies Palīdzība → Žurnāli. Android vai pārī savienotā tālrunī nospied dokumenta formas pogu Žurnāli augšējā joslā, lai redzētu izpildītās un izlaistās darbības.

Sākotnējie uzstādījumi nenozīmē, ka visas darbības ir izslēgtas. Automātiska Boost izmantošana un Turbo iegūšana ir ieslēgtas. Parastā automātiskā foto iesniegšana, pievienošanās, atslēgu izmantošana, foto apmaiņa un uzpilžu izmantošana ir izslēgtas. Ārkārtas iesniegšana darbojas atsevišķi: pēc noklusējuma tā ir atļauta pēdējās piecās minūtēs. Šajā laikā lietotne var iesniegt trūkstošos foto un izmantot pieejamu Boost vai iegūtu Turbo.

Lai apturētu viena izaicinājuma automātiskās darbības, atver tā kartītes zobratu → Pamata → Vispārīgi. Ieslēdz Tikai manuāli un nospied Saglabāt. Kartītes manuālās darbības paliek pieejamas.

## Vienam kontam vienlaikus ļauj balsot tikai vienai lietotnei

Vienam kontam vienlaikus ļauj balsot tikai vienai lietotnei. Pirms sāc balsošanu citā ierīcē, pašreiz izmantotajā lietotnē nospied Apturēt automātisko balsošanu.

Pārī savienots tālrunis vada datora lietotni. Tālruņa lapas aizvēršana neaptur datora balsošanu. Datora loga aizvēršana vai datora iemigšana neļauj tam turpināt darbu parastajā režīmā.

Saistītās lapas: [Ikdienas lietošana](LV-Daily-Use) · [Piemēri](LV-Examples) · [Attālā piekļuve](LV-Remote-Access)
