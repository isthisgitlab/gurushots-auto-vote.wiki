# Darba sākšana

[Home](Home) · [English](EN-Getting-Started)

Uzstādiet lietotni ierīcē, kura balsos, piesakieties un pārskatiet atļautās darbības. Vienam kontam izmantojiet tikai vienu aktīvu balsošanas instanci.

Šajā pamācībā redzamība un ekspozīcija apzīmē vienu un to pašu GuruShots procentu rādītāju. Latviešu saskarnē meklējiet nosaukumu Redzamība.

Šis ir neatkarīgs, neoficiāls projekts. Tas nav saistīts ar GuruShots, un GuruShots to nav apstiprinājis un nesponsorē. Automatizācija var izraisīt konta ierobežošanu vai apturēšanu. Neviens uzstādījumu kopums negarantē konta drošību vai rezultātus.

## Izvēlieties lejupielādi

Stabilās versijas failus meklējiet [stabilā laidiena lapā](https://github.com/isthisgitlab/gurushots-auto-vote/releases/latest). Šīs pamācības sagatavošanā noteiktā stabilā versija ir `1.15.7`. Konkrētās beta versijas faili ir [v1.15.8-beta.0 laidiena lapā](https://github.com/isthisgitlab/gurushots-auto-vote/releases/tag/v1.15.8-beta.0).

Pamācība apraksta izstrādes momentuzņēmumu. Tajā var būt izmaiņas, kuru nav nevienā no šīm lejupielādēm. Izlasiet [versiju tvērumu](Home#versiju-tvērums), īpaši pirms attālās piekļuves izmantošanas.

Izvēlieties operētājsistēmai un procesoram atbilstošu failu:

| Ierīce | Lejupielāde |
| --- | --- |
| Windows x64 | Pārnēsājamais `.exe` fails |
| macOS ar Apple silicon | arm64 `.dmg` vai `.app.zip` |
| Linux x64 | Atbilstošais `.AppImage` |
| Android 8 vai jaunāks | `.apk` |

Pilnajā lejupielādē ir vietējais attēlu modelis, kas palīdz pārbaudīt foto tēmu. Lite lejupielādē tā nav, tāpēc automātiskā atlase darbojas bez vizuālās pārbaudes. Snap Turbo parasti vajadzīgs modelis. Atsevišķa iespēja ļauj sniegt vienkāršotas atbildes bez tā; pirms ieslēgšanas izlasiet [Pilnās un lite būves](LV-Desktop-Android-and-Web#pilnās-un-lite-būves). Modelis var kļūdīties vai nespēt novērtēt foto.

## Uzstādīšana datorā

1. Lejupielādējiet failu no izvēlētā laidiena lapas.
2. Windows vidē atveriet pārnēsājamo izpildfailu. macOS vidē atveriet DMG vai arhīvu un pārvietojiet lietotni uz Applications. Linux vidē faila atļaujās atļaujiet AppImage izpildi un atveriet to.
3. Atveriet lietotni un izlasiet paziņojumu par tās neatkarīgo statusu.

Lejupielādēm nav izdevēja paraksta. Windows var parādīt SmartScreen brīdinājumu, bet macOS var parādīt Gatekeeper brīdinājumu. Pirms turpināšanas pārbaudiet faila izcelsmi.

Ja macOS bloķē nepazīstama izstrādātāja lietotni, vispirms pārbaudiet tās izcelsmi. Ja izvēlaties turpināt, pēc bloķētās atvēršanas atveriet sistēmas sadaļu System Settings → Privacy & Security un izmantojiet Open Anyway, ja macOS to piedāvā. Šis izņēmums nepārbauda lietotnes uzticamību. Sekojiet savai macOS versijai atbilstošajai [Apple pamācībai](https://support.apple.com/en-ie/102445).

## Uzstādīšana Android ierīcē

1. Lejupielādējiet APK no izvēlētā laidiena lapas.
2. Atveriet failu un atļaujiet uzstādīšanu izmantotajai pārlūkprogrammai vai failu pārvaldniekam.
3. Atļaujiet paziņojumus un neierobežotu akumulatora izmantošanu.
4. Android uzstādījumos pārbaudiet precīzu modinājumu atļauju.

Android un ierīces ražotāja ierobežojumi joprojām var apturēt darbu fonā. Izlasiet [platformu ierobežojumus](LV-Desktop-Android-and-Web).

## Pieteikšanās un sesijas saglabāšana

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/login.png)

1. Pieteikšanās logā izvēlieties valodu un tēmu.
2. Laukā Lietotājvārds ievadiet savu GuruShots e-pastu, bet laukā Parole ievadiet paroli.
3. Ja vēlaties saglabāt sesiju, atzīmējiet Saglabāt pieteikšanos. Nospiediet Pieteikties.

Pēc noklusējuma pieteikšanās saglabāšana ir izslēgta. Ja tā ir izslēgta un automātiskā balsošana apturēta, nākamajā atvēršanas reizē var būt jāpiesakās atkārtoti. Ieslēgta Android balsošanas sesija saglabā darbam fonā vajadzīgo piekļuvi.

Lietotne saglabā autentifikācijas pilnvaru vietējā ierīcē. Neizpaudiet lietotnes datu mapes saturu. Atteikšanās no konta noņem pašreiz saglabāto pilnvaru, bet neizdzēš visus uzstādījumus, žurnālus un saglabātās datnes. Vairāk lasiet par [datiem un privātumu](LV-Troubleshooting-and-Data).

## Pārbaude pirms sākšanas

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/overview.png)

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/challenge-settings.png)

1. Nospiediet augšējās joslas zobratu Uzstādījumi. Atveriet Lietotnes uzstādījumi un pārbaudiet lauku Laika josla. Ikdienas grafiki izmanto šo laika joslu; noklusējums ir Europe/Riga.
2. Sadaļā Pamata pārskatiet balsošanu, Boost, Turbo un valūtas darbības. Sadaļā Foto pārskatiet iesniegšanu un pievienošanos. Sadaļā Laika noteikumi pārskatiet grafikus un pauzes.
3. Nospiediet Saglabāt. Ja vienam izaicinājumam vajadzīga cita darbība, atveriet tā kartītes zobratu, mainiet vērtības un nospiediet Saglabāt arī tur.
4. Galvenajā logā nospiediet Sākt automātisko balsošanu un pārbaudiet pirmā cikla statusu. Datorā lietotnes izvēlnē izvēlieties Palīdzība → Žurnāli. Android vai pārī savienotā tālrunī izmantojiet dokumenta formas pogu Žurnāli augšējā joslā, lai redzētu izpildītās un izlaistās darbības.

Noklusējuma vērtības nenozīmē, ka visas darbības ir izslēgtas. Automātiska Boost izmantošana un Turbo iegūšana ir ieslēgta. Parastā automātiskā iesniegšana, pievienošanās, atslēgu izmantošana, foto maiņa un ekspozīcijas papildināšana ar valūtu ir izslēgta. Ārkārtas iesniegšana darbojas atsevišķi: noklusējuma logs ir piecas minūtes. Tajā lietotne var iesniegt trūkstošos foto un izmantot pieejamu Boost vai iegūtu Turbo.

Lai apturētu viena izaicinājuma automātiskās darbības, atveriet tā kartītes zobratu → Pamata → Vispārīgi. Ieslēdziet Tikai manuāli un nospiediet Saglabāt. Kartītes manuālās darbības paliek pieejamas.

## Viena aktīva balsošanas instance

Neļaujiet datoram un Android lietotnei vienlaikus patstāvīgi balsot vienam kontam. Pirms citas ierīces sākšanas pašreizējā balsotājā nospiediet Apturēt automātisko balsošanu.

Pārī savienots tālrunis vada datora lietotni. Tālruņa lapas aizvēršana neaptur datora balsošanu. Datora loga aizvēršana vai datora iemigšana neļauj tam turpināt darbu parastajā režīmā.

Saistītās lapas: [Ikdienas lietošana](LV-Daily-Use) · [Piemēri](LV-Examples) · [Attālā piekļuve](LV-Remote-Access)
