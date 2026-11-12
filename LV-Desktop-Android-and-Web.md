# Dators, Android un tīmeklis

[Home](Home) · [English](EN-Desktop-Android-and-Web)

Izvēlies ierīci un lietotnes veidu, kas varēs darboties vajadzīgajā laikā. Kopīgie uzstādījumi neatceļ operētājsistēmas ierobežojumus. Vienam kontam vienlaikus ļauj balsot tikai vienai lietotnei.

## Platformu salīdzinājums

| Platforma | Kam jādarbojas | Būtiskie ierobežojumi |
| --- | --- | --- |
| Datora lietotne | Atvērts lietotnes logs, nomodā esošs dators un tīkla savienojums | Miegs un loga aizvēršana pārtrauc balsošanu; dators nodrošina attālo piekļuvi |
| Android | Ieslēgta balsošana fonā ar pastāvīgu paziņojumu un tīkla savienojums | Darbu fonā ietekmē akumulatora uzstādījumi, precīzu modinājumu atļauja un ražotāja ierobežojumi |
| Balsošanas saskarne pārlūkā | Pārlūka cilne un pakalpojums, kas nodrošina lapu | Balsošanas cilnes aizvēršana aptur tās balsošanu; tā nenodrošina datora savienošanu pārī un neuzstāda atjauninājumus |
| Pārī savienots tālrunis | Datora lietotne | Vada datoru, nevis patstāvīgi balso |

Nevienā platformā nav garantēta nepārtraukta pieejamība, precīzs darbības laiks vai veiksmīgi tīkla pieprasījumi.

## Datora miegs un aizvēršana

Datora lietotnei vajadzīgs atvērts logs. Nepaļaujies, ka pēc loga aizvēršanas lietotne turpinās balsot, pat ja tā vēl darbojas fonā.

Atver Uzstādījumi → Pamata → Boost un atrodi Boost pirms miega. Pēc noklusējuma tas ir ieslēgts; pēc maiņas nospied Saglabāt. Datoram sākot iemigt, lietotne var mēģināt izmantot Boost, kas paredzēts tuvāko 30 minūšu laikā, ievērojot parastos Boost noteikumus. Aizvēršanas brīdinājums pievērš uzmanību tiem pašiem drīzumā paredzētajiem Boost.

Tie ir mēģinājumi rīkoties laikus. Tīkls var pazust, pirms saņemts apstiprinājums. Šīs iespējas neturpina balsošanu miega laikā un neaptver visus vēlākos termiņus. Ja darbam jāturpinās, atstāj datoru nomodā.

## Android balsošana fonā

Vajadzīgs Android 8 vai jaunāks. Uzstādi APK no laidiena lapas, atļauj paziņojumus un neierobežotu akumulatora izmantošanu, kā arī pārbaudi precīzu modinājumu atļauju. Android 12 vidē tā var būt jāpiešķir manuāli.

Sāc automātisko balsošanu atvērtā lietotnē. Pastāvīgais paziņojums rāda, ka balsošanas pakalpojums darbojas fonā. Katru fona ciklu sāk sistēmas modinājums. Lietotnes noņemšana no neseno lietotņu saraksta atšķiras no piespiedu apturēšanas, tomēr ražotāja akumulatora pārvaldība var pārtraukt pakalpojumu.

Pēc atļauju maiņas:

1. Atver lietotni.
2. Sāc automātisko balsošanu.
3. Pārbaudi paziņojumā redzamo pēdējā cikla informāciju.
4. Pārbaudi to vēlreiz pēc ekrāna izslēgšanas.

Ja cikli apstājas, pārbaudi gan Android akumulatora uzstādījumus, gan ražotāja akumulatora pārvaldnieku.

Android balsošana fonā izlaiž Snap Turbo spēles. Pilnā modeļa pieejamība atvērtā lietotnē nenozīmē, ka visas Turbo spēles ir pieejamas arī fonā.

Datora vadības režīms aptur Android lietotnes patstāvīgo balsošanu. Atvienošanās to neieslēdz no jauna.

## Pilnās un lite būves

Pilnajā versijā lietotne pārbauda foto attēlus pašā ierīcē. Lite versijā šīs pārbaudes nav. Lietotne joprojām var izvēlēties foto pēc birkām un citiem vērtēšanas datiem, bet nevar tos pārbaudīt vizuāli.

Atver Uzstādījumi → Pamata → Turbo un atrodi Spēlēt Snap bez vizuālā modeļa. Pēc noklusējuma šī iespēja ir izslēgta. Ja to ieslēdz un nospied Saglabāt, atbalstītās Snap spēles bez modeļa uz foto jautājumiem atbild Jā un vērtējamiem video piešķir augstāko vērtējumu. Tas nenozīmē, ka lietotne saprot attēlu saturu, un negarantē uzvaru.

Modelis var nespēt novērtēt foto. Arī tad, ja attēla pārbaude nedod rezultātu, lietotne var norādīt uz vāju atbilstību tēmai pēc foto birkām un teksta sakritības. Lite versijā lietotne neuzskata katru automātiski izvēlēto foto par skaidri atbilstošu tēmai.

## Atjauninājumi

Izmanto [stabilos laidienus](https://github.com/isthisgitlab/gurushots-auto-vote/releases/latest) vai [norādīto beta laidienu](https://github.com/isthisgitlab/gurushots-auto-vote/releases/tag/v1.15.8-beta.0). Pirms paļaujies uz izstrādes iespējām lejupielādētajā lietotnē, izlasi, [kuras versijas apraksta pamācība](Home#versiju-tvērums).

Datora atjauninājuma logs var piedāvāt izlaist versiju, atgādināt vēlāk, lejupielādēt atjauninājumu un pārstartēt lietotni. Izvēloties beta kanālu, var mainīties laidieni, kuros lietotne meklē atjauninājumus. Lite datora versijas izlaiž pirmslaidienus.

Android piedāvā APK atjauninājumus un salīdzina lejupielādētā faila kontrolsummu ar publicēto kontrolsummu. Kontrolsumma ir vērtība, ar kuru pārbauda, vai lejupielādētais fails sakrīt ar publicēto failu. Ja pārbaudi vai uzstādīšanu nevar pabeigt, izmanto lietotnes piedāvāto laidiena lapu. Uzstādīšanai joprojām vajadzīgs Android sistēmas apstiprinājums. Lite lietotnes izmanto lite atjauninājumu failus.

Pārlūka saskarne atver laidiena informāciju, nevis uzstāda atjauninājumu. Datorā izmanto atjauninājuma loga pogas Lejupielādēt atjauninājumu un Restartēt tagad, kad tās tiek piedāvātas. Pirms turpini, saglabā darbu un pārbaudi, vai vari pārstartēt lietotni.

## Lietošana pārlūkā

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/login.png)

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/overview.png)

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/challenge-settings.png)

Lai vadītu datoru no tālruņa, datorā atver Uzstādījumi → Lietotnes uzstādījumi → Attālinātā piekļuve un rīkojies pēc lapas [Attālā piekļuve](LV-Remote-Access) norādēm. Neizpaud savienošanas saiti. Tālruņa vadības lapas aizvēršana neaptur datora balsošanu.

Balsošanas saskarne pārlūkā atšķiras no pārī savienota tālruņa vadības lapas. Ja jau izmanto šādu saskarni, atstāj tās balsošanas cilni atvērtu un pakalpojumu, kas nodrošina lapu, ieslēgtu. Datora lietotnē nav pogas atsevišķa pārlūka balsošanas pakalpojuma uzstādīšanai vai sākšanai. Ja tāds tev nav pieejams, izmanto datora vai Android lietotni.

Vienam kontam vienlaikus ļauj balsot tikai vienai lietotnei. Privātu pārlūka piekļuves saiti aizsargā tāpat kā piekļuves datus. Ja ekrānā redzams Testa režīms, lietotne darbības tikai atdarina. Tas neapliecina, ka tās notikušas tavā GuruShots kontā.

Saistītās lapas: [Darba sākšana](LV-Getting-Started) · [Attālā piekļuve](LV-Remote-Access) · [Problēmas un dati](LV-Troubleshooting-and-Data)
