# Dators, Android un tīmeklis

[Home](Home) · [English](EN-Desktop-Android-and-Web)

Izvēlieties platformu, kura būs pieejama vajadzīgajā darbību laikā. Kopīgi uzstādījumi neatceļ operētājsistēmas ierobežojumus. Kontam izmantojiet vienu aktīvu balsotāju.

## Platformu salīdzinājums

| Platforma | Kam jādarbojas | Būtiskie ierobežojumi |
| --- | --- | --- |
| Datora lietotne | Atvērts lietotnes logs, nomodā esošs dators un tīkls | Miegs un loga aizvēršana pārtrauc balsošanu; dators nodrošina attālo piekļuvi |
| Komandrinda | `start` process, nomodā esošs dators un tīkls | Nav Windows lejupielādes; vienreizējas komandas beidz darbu |
| Android | Ieslēgts priekšplāna balsošanas pakalpojums un tīkls | Darbu fonā ietekmē akumulatora politika, precīzu modinājumu atļauja un ražotāja ierobežojumi |
| Tīmekļa saskarne no pirmkoda | Vietējais serveris un pārlūka cilne | Cilnes aizvēršana aptur balsošanu; nav datora savienošanas pakalpojuma un atjauninājumu uzstādīšanas |
| Pārī savienots tālrunis | Datora lietotne | Vada datoru, nevis patstāvīgi balso |

Nevienā platformā nav garantēta nepārtraukta pieejamība, precīzs darbības laiks vai veiksmīgi tīkla pieprasījumi.

## Datora miegs un aizvēršana

Datora lietotnei vajadzīgs atvērts logs. Nepaļaujieties, ka pēc loga aizvēršanas fonā palikušais process turpinās balsot.

`boostOnSleep` pēc noklusējuma ir ieslēgts. Datoram sākot iemigt, lietotne var mēģināt izmantot Boost, kas paredzēts tuvāko 30 minūšu laikā. Tā ievēro kopīgos Boost noteikumus. Aizvēršanas brīdinājums pievērš uzmanību tiem pašiem drīzumā paredzētajiem Boost.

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

Android fona pakalpojums bez redzamas saskarnes izlaiž Snap Turbo spēles. Pilnā modeļa pieejamība atvērtā lietotnē nenozīmē, ka visas Turbo spēles ir pieejamas arī fonā.

Datora vadības režīms aptur Android paša balsotāju. Atvienošanās to neieslēdz no jauna.

## Pilnās un lite būves

Pilnajās būvēs ir vietējais attēlu modelis un tā izpildvide. Lite būvēs to nav. Foto atlase turpina izmantot citus vērtēšanas datus, bet vizuālā pārbaude nav pieejama.

`snapYesWithoutModel` pēc noklusējuma ir izslēgts. Ieslēdzot šo iespēju, atbalstītā Snap darbība bez modeļa atbild Yes un vērtējamiem video piešķir augstāko vērtējumu. Tas nenodrošina attēlu izpratni un negarantē uzvaru.

Pilnā komandrindas būve vajadzības brīdī izpako modeļa izpildvidi lietotnes datu mapē. Brīvajai vietai jābūt lielākai par lejupielādētā faila izmēru. Ja izpakošana neizdodas, pārbaudiet vietu diskā un atļaujas.

Modelis var atteikties vērtēt. Arī bez vizuāliem pierādījumiem lietotne var atzīmēt neskaidru atbilstību tēmai, izmantojot semantisko un tēmas birku informāciju.

## Atjauninājumi

Izmantojiet [stabilos laidienus](https://github.com/isthisgitlab/gurushots-auto-vote/releases/latest) vai [norādīto beta laidienu](https://github.com/isthisgitlab/gurushots-auto-vote/releases/tag/v1.15.8-beta.0). Pirms gaidāt izstrādes iespējas lejupielādē, izlasiet [versiju tvērumu](Home#versiju-tvērums).

Datora atjauninājuma logs var piedāvāt izlaist versiju, atgādināt vēlāk, lejupielādēt un pārstartēt lietotni. Beta kanāla izvēle var mainīt pārbaudāmos laidienus. Lite datora būves izlaiž pirmslaidienus.

Android piedāvā APK atjauninājumus un salīdzina lejupielādēto failu ar publicēto kontrolsummu. Ja pārbaudi vai uzstādīšanu nevar pabeigt, izmantojiet lietotnes piedāvāto laidiena lapu. Uzstādīšanai joprojām vajadzīgs Android sistēmas apstiprinājums. Lite lietotnes izmanto lite atjauninājumu failus.

Tīmekļa saskarne atver laidiena informāciju, nevis uzstāda atjauninājumu. Komanda `check-updates` ziņo par jaunākiem laidieniem, bet neaizstāj izpildfailu.

## Papildu iespēja: tīmekļa saskarne no pirmkoda

Šī iespēja paredzēta lietotājam, kuram jau ir pirmkoda kopija, nvm un repozitorijā norādītā pnpm versija. Ikdienas datora lietošanai tā nav vajadzīga.

Pirmkoda mapē uzstādiet atkarības:

```sh
source ~/.nvm/nvm.sh && nvm use && pnpm install
```

Palaidiet tīmekļa saskarni:

```sh
source ~/.nvm/nvm.sh && nvm use && pnpm web
```

Citam portam izmantojiet:

```sh
source ~/.nvm/nvm.sh && nvm use && pnpm web --port=5000
```

Ports `0` ļauj izvēlēties jebkuru brīvu portu. Atveriet servera parādīto adresi. Tajā ir konkrētās palaišanas piekļuves pilnvara; neizpaudiet adresi un nenoņemiet tās fragmentu.

Atstājiet atvērtu serveri un pārlūka cilni. Tīmekļa saskarne izmanto tos pašus izstrādes kopijas uzstādījumus un pieteikšanos kā no pirmkoda palaistā datora lietotne un komandrinda. Pirms cita balsotāja sākšanas apturiet iepriekšējo. Izstrādes dati glabājas atsevišķā `gurushots-auto-vote-dev` mapē.

Pirmkoda būvēs pēc noklusējuma var būt ieslēgts simulācijas režīms. Tas imitē API un neapliecina darbības īstajā kontā. Pirms sākšanas pārbaudiet redzamo režīmu.

Saistītās lapas: [Darba sākšana](LV-Getting-Started) · [Attālā piekļuve](LV-Remote-Access) · [Komandrinda](LV-CLI) · [Problēmas un dati](LV-Troubleshooting-and-Data)
