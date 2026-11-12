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
| macOS vai Linux terminālis | Atbilstošais komandrindas izpildfails |

Windows komandrindas lejupielādes nav. Pilnajā būvē ir vietējais attēlu modelis. Lite būvē tā un tā izpildvides nav, tāpēc automātiskā atlase darbojas bez vizuālās pārbaudes. Snap Turbo vajadzīgs modeļa atbalsts, ja vien nav ieslēgta īpašā darbība bez modeļa. Modelis var kļūdīties vai atteikties vērtēt.

## Uzstādīšana datorā

1. Lejupielādējiet failu no izvēlētā laidiena lapas.
2. Windows vidē atveriet pārnēsājamo izpildfailu. macOS vidē atveriet DMG vai arhīvu un pārvietojiet lietotni uz Applications. Linux vidē faila atļaujās atļaujiet AppImage izpildi un atveriet to.
3. Atveriet lietotni un izlasiet paziņojumu par tās neatkarīgo statusu.

Lejupielādēm nav izdevēja paraksta. Windows var parādīt SmartScreen brīdinājumu, bet macOS var parādīt Gatekeeper brīdinājumu. Pirms turpināšanas pārbaudiet faila izcelsmi.

Ja izvēlaties noņemt karantīnas atzīmi lejupielādētajai macOS lietotnei standarta vietā, izmantojiet:

```sh
xattr -rd com.apple.quarantine /Applications/GuruShotsAutoVote.app
```

Komanda noņem karantīnas atzīmi šai lietotnei. Tā nepārbauda lejupielādi un neapliecina tās uzticamību.

## Uzstādīšana Android ierīcē

1. Lejupielādējiet APK no izvēlētā laidiena lapas.
2. Atveriet failu un atļaujiet uzstādīšanu izmantotajai pārlūkprogrammai vai failu pārvaldniekam.
3. Atļaujiet paziņojumus un neierobežotu akumulatora izmantošanu.
4. Android uzstādījumos pārbaudiet precīzu modinājumu atļauju.

Android un ierīces ražotāja ierobežojumi joprojām var apturēt darbu fonā. Izlasiet [platformu ierobežojumus](LV-Desktop-Android-and-Web).

## Pieteikšanās un sesijas saglabāšana

1. Izvēlieties valodu un izskata motīvu.
2. Pieteikšanās logā ievadiet savu GuruShots e-pastu un paroli.
3. Izvēlieties, vai saglabāt pieteikšanos, un piesakieties.

Pēc noklusējuma pieteikšanās saglabāšana ir izslēgta. Ja tā ir izslēgta un automātiskā balsošana apturēta, nākamajā atvēršanas reizē var būt jāpiesakās atkārtoti. Ieslēgta Android balsošanas sesija saglabā darbam fonā vajadzīgo piekļuvi.

Lietotne saglabā autentifikācijas pilnvaru vietējā ierīcē. Neizpaudiet lietotnes datu mapes saturu. Atteikšanās no konta noņem pašreiz saglabāto pilnvaru, bet neizdzēš visus uzstādījumus, žurnālus un saglabātās datnes. Vairāk lasiet par [datiem un privātumu](LV-Troubleshooting-and-Data).

## Pārbaude pirms sākšanas

1. Atveriet uzstādījumus un pārbaudiet laika joslu. Ikdienas grafiki izmanto lietotnes laika joslu; noklusējuma vērtība ir `Europe/Riga`.
2. Pārskatiet balsošanas, Boost, Turbo, iesniegšanas un valūtas uzstādījumus.
3. Ja vajadzīgs, atveriet atsevišķa izaicinājuma uzstādījumus.
4. Sāciet automātisko balsošanu un pārbaudiet pirmā cikla statusu un žurnālu.

Noklusējuma vērtības nenozīmē, ka visas darbības ir izslēgtas. Automātiska Boost izmantošana un Turbo iegūšana ir ieslēgta. Parastā automātiskā iesniegšana, pievienošanās, atslēgu izmantošana, foto maiņa un ekspozīcijas papildināšana ar valūtu ir izslēgta. Ārkārtas iesniegšana darbojas atsevišķi: noklusējuma logs ir piecas minūtes. Tajā lietotne var iesniegt trūkstošos foto un izmantot pieejamu Boost vai iegūtu Turbo.

Ieslēdziet Manual Only, ja vēlaties apturēt visas konkrētā izaicinājuma automātiskās darbības. Manuālās darbības paliek pieejamas.

## Viena aktīva balsošanas instance

Nedarbiniet datora lietotni, komandrindu un Android balsotāju vienlaikus vienam kontam. Pirms ierīces maiņas apturiet pašreizējo balsotāju.

Pārī savienots tālrunis vada datora lietotni. Tālruņa lapas aizvēršana neaptur datora balsošanu. Datora loga aizvēršana vai datora iemigšana neļauj tam turpināt darbu parastajā režīmā.

Saistītās lapas: [Ikdienas lietošana](LV-Daily-Use) · [Piemēri](LV-Examples) · [Attālā piekļuve](LV-Remote-Access) · [Komandrinda](LV-CLI)
