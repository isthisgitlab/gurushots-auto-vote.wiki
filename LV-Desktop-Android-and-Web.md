# Dators, Android un tīmeklis

[Home](Home) · [English](EN-Desktop-Android-and-Web)

Izvēlieties platformu, kura būs pieejama vajadzīgajā darbību laikā. Kopīgi uzstādījumi neatceļ operētājsistēmas ierobežojumus. Kontam izmantojiet vienu aktīvu balsotāju.

## Platformu salīdzinājums

| Platforma | Kam jādarbojas | Būtiskie ierobežojumi |
| --- | --- | --- |
| Datora lietotne | Atvērts lietotnes logs, nomodā esošs dators un tīkls | Miegs un loga aizvēršana pārtrauc balsošanu; dators nodrošina attālo piekļuvi |
| Android | Ieslēgts priekšplāna balsošanas pakalpojums un tīkls | Darbu fonā ietekmē akumulatora politika, precīzu modinājumu atļauja un ražotāja ierobežojumi |
| Balsošanas saskarne pārlūkā | Pārlūka cilne un pakalpojums, kas nodrošina lapu | Balsošanas cilnes aizvēršana aptur tās balsošanu; tā nenodrošina datora savienošanu pārī un neuzstāda atjauninājumus |
| Pārī savienots tālrunis | Datora lietotne | Vada datoru, nevis patstāvīgi balso |

Nevienā platformā nav garantēta nepārtraukta pieejamība, precīzs darbības laiks vai veiksmīgi tīkla pieprasījumi.

## Datora miegs un aizvēršana

Datora lietotnei vajadzīgs atvērts logs. Nepaļaujieties, ka pēc loga aizvēršanas fonā palikušais process turpinās balsot.

Atveriet Uzstādījumi → Pamata → Boost un atrodiet Boost pirms miega. Pēc noklusējuma tas ir ieslēgts; pēc maiņas nospiediet Saglabāt. Datoram sākot iemigt, lietotne var mēģināt izmantot Boost, kas paredzēts tuvāko 30 minūšu laikā, ievērojot parastos Boost noteikumus. Aizvēršanas brīdinājums pievērš uzmanību tiem pašiem drīzumā paredzētajiem Boost.

Tie ir mēģinājumi rīkoties laikus. Tīkls var pazust, pirms saņemts apstiprinājums. Šīs iespējas neturpina balsošanu miega laikā un neaptver visus vēlākos termiņus. Ja darbam jāturpinās, atstājiet datoru nomodā.

## Android balsošana fonā

Vajadzīgs Android 8 vai jaunāks. Uzstādiet APK no laidiena lapas, atļaujiet paziņojumus un neierobežotu akumulatora izmantošanu, kā arī pārbaudiet precīzu modinājumu atļauju. Android 12 vidē tā var būt jāpiešķir manuāli.

Sāciet automātisko balsošanu atvērtā lietotnē. Pastāvīgs priekšplāna paziņojums rāda darbu fonā. Katru fona ciklu sāk sistēmas modinājums. Lietotnes noņemšana no neseno lietotņu saraksta atšķiras no piespiedu apturēšanas, tomēr ražotāja akumulatora vadība var pārtraukt pakalpojumu.

Pēc atļauju maiņas:

1. Atveriet lietotni.
2. Sāciet automātisko balsošanu.
3. Pārbaudiet paziņojumā redzamo pēdējā cikla informāciju.
4. Pārbaudiet to vēlreiz pēc ekrāna izslēgšanas.

Ja cikli apstājas, pārbaudiet gan Android akumulatora uzstādījumus, gan ražotāja akumulatora pārvaldnieku.

Android balsošana fonā izlaiž Snap Turbo spēles. Pilnā modeļa pieejamība atvērtā lietotnē nenozīmē, ka visas Turbo spēles ir pieejamas arī fonā.

Datora vadības režīms aptur Android paša balsotāju. Atvienošanās to neieslēdz no jauna.

## Pilnās un lite būves

Pilnajā versijā foto attēlu pārbaude notiek pašā ierīcē. Lite versijā šīs pārbaudes nav. Lietotne joprojām var izvēlēties foto pēc tagiem un citiem vērtēšanas datiem, bet nevar tos pārbaudīt vizuāli.

Atveriet Uzstādījumi → Pamata → Turbo un atrodiet Spēlēt Snap bez vizuālā modeļa. Pēc noklusējuma tā ir izslēgta. Ja ieslēdzat to un nospiežat Saglabāt, atbalstītās Snap spēles bez modeļa uz foto jautājumiem atbild Jā un vērtējamiem video piešķir augstāko vērtējumu. Tas nenodrošina attēlu izpratni un negarantē uzvaru.

Modelis var nespēt novērtēt foto. Arī bez vizuāla rezultāta lietotne var atzīmēt vāju atbilstību tēmai pēc foto birkām un teksta sakritības. Lite nenozīmē, ka katrs automātiski izvēlētais foto tiks uzskatīts par skaidri atbilstošu tēmai.

## Atjauninājumi

Izmantojiet [stabilos laidienus](https://github.com/isthisgitlab/gurushots-auto-vote/releases/latest) vai [norādīto beta laidienu](https://github.com/isthisgitlab/gurushots-auto-vote/releases/tag/v1.15.8-beta.0). Pirms gaidāt izstrādes iespējas lejupielādē, izlasiet [versiju tvērumu](Home#versiju-tvērums).

Datora atjauninājuma logs var piedāvāt izlaist versiju, atgādināt vēlāk, lejupielādēt un pārstartēt lietotni. Beta kanāla izvēle var mainīt pārbaudāmos laidienus. Lite datora būves izlaiž pirmslaidienus.

Android piedāvā APK atjauninājumus un salīdzina lejupielādēto failu ar publicēto kontrolsummu. Ja pārbaudi vai uzstādīšanu nevar pabeigt, izmantojiet lietotnes piedāvāto laidiena lapu. Uzstādīšanai joprojām vajadzīgs Android sistēmas apstiprinājums. Lite lietotnes izmanto lite atjauninājumu failus.

Pārlūka saskarne atver laidiena informāciju, nevis uzstāda atjauninājumu. Datorā izmantojiet atjauninājuma loga pogas Lejupielādēt atjauninājumu un Restartēt tagad, kad tās tiek piedāvātas. Pirms turpināšanas saglabājiet darbu un pārskatiet pārstartēšanu.

## Lietošana pārlūkā

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/login.png)

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/overview.png)

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/challenge-settings.png)

Tālruņa vadībai datorā atveriet Uzstādījumi → Lietotnes uzstādījumi → Attālinātā piekļuve un sekojiet lapai [Attālā piekļuve](LV-Remote-Access). Neizpaudiet savienošanas saiti. Tālruņa vadības lapas aizvēršana neaptur datora balsotāju.

Balsošanas saskarne pārlūkā atšķiras no pārī savienotas vadības lapas. Ja jau izmantojat šādu saskarni, atstājiet tās balsošanas cilni atvērtu un lapu nodrošinošo pakalpojumu ieslēgtu. Datora lietotnē nav pogas atsevišķa pārlūka balsošanas pakalpojuma uzstādīšanai vai sākšanai. Ja tāds jums nav pieejams, izmantojiet datora vai Android lietotni.

Neieslēdziet patstāvīgu balsošanu abās vietās. Privātu pārlūka piekļuves saiti aizsargājiet tāpat kā piekļuves datus. Ja ekrānā redzams Testa režīms, darbības ir simulētas un neapliecina darbības jūsu GuruShots kontā.

Saistītās lapas: [Darba sākšana](LV-Getting-Started) · [Attālā piekļuve](LV-Remote-Access) · [Problēmas un dati](LV-Troubleshooting-and-Data)
