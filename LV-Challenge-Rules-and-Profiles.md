# Izaicinājumu noteikumi un profili

[Home](Home) · [English](EN-Challenge-Rules-and-Profiles)

Profils glabā atkārtoti izmantojamus uzstādījumus. Izaicinājuma noteikums nosaka, kuri izaicinājumi tos vai pašu profilu manto. Nosaukuma un grupas nosacījumi var atpazīt arī nākamo izaicinājuma atkārtojumu ar citu identifikatoru.

Lapa attiecas uz **1.15.8-beta.0**. Stabilajā **1.15.7** versijā darbība var atšķirties. Projekts ir neatkarīgs. Tas nav saistīts ar GuruShots, un GuruShots to neatbalsta un nesponsorē. Automatizācija var izraisīt konta ierobežošanu vai darbības apturēšanu. Darbini vienu balsošanas instanci.

## Izproti uzstādījumu slāņus

Jau pievienotam izaicinājumam uzvar pirmais slānis, kurā attiecīgā vērtība ir norādīta:

1. Aktīvā scenārija fāze.
2. Paša izaicinājuma skaidri norādīts uzstādījums.
3. Atbilstošie izaicinājumu noteikumi saglabātajā secībā.
4. Kopējais noklusējums.
5. Lietotnes iebūvētais noklusējums.

Fāze nepārraksta paša scenārija piešķiršanu. Fāzē nedrīkst norādīt Scenāriju vai Tikai manuāli.

Noteikumi nosaka katru vērtību atsevišķi. Viens var piegādāt redzamību, bet cits automātisko iesniegšanu. Noteikuma tiešā vērtība tiek apskatīta pirms tā izvēlētā profila vērtības.

Tiek mantots tikai viens atbilstošais profils: tas, kuru norāda pirmais atbilstošais noteikums ar piemērojamu profilu. Vēlāki noteikumi vēl var piegādāt tiešās vērtības, kas nav noteiktas agrāk.

Tikai manuāli un Scenārijs ir atsevišķu izaicinājumu izvēles, nevis kopēji noklusējumi. Ja izaicinājumam, noteikumam vai profilam nav attiecīgas izvēles, Tikai manuāli ir izslēgts un scenārijs nav izvēlēts.

## Atpazīsti atkārtotu izaicinājumu

Atver **Uzstādījumi → Izaicinājumu noteikumi**. Vienā noteikumā var apvienot šādus nosacījumus:

| Nosacījums | Nozīme |
|---|---|
| Nosaukumi | Pietiek ar vienu atbilstošu nosaukumu. Katram ir precīzas sakritības, sākuma vai ietvertā teksta režīms. Lielie un mazie burti nemaina rezultātu. |
| Izaicinājuma tags | GuruShots izaicinājuma tags, nevis foto tags. |
| Tips | Kartītē parādītais izaicinājuma tips, piemēram, Flash vai izstāde. |
| Foto skaits | Atļauto iesniegumu skaits. Lauks pieņem veselus skaitļus 1–10, lai gan pašreizējie izaicinājumi atļauj ne vairāk kā četrus foto. |
| Ilgst vismaz / ne ilgāk kā | Kopējais ilgums no sākuma līdz beigām stundās. Pieņem pozitīvas vērtības līdz 2 000 stundām. |
| Beigu laiks | Jebkurš norādītais `HH:MM` laiks lietotnes laika joslā, jebkurā datumā. |

Visām aizpildītajām nosacījumu grupām jāatbilst. Nosaukumu varianti un beigu laika varianti katrs darbojas pēc principa “jebkurš no šiem”. Tukšs lauks neierobežo atlasi.

Ja nav sākuma vai beigu datu, ilguma nosacījums neatbilst. Ja nav beigu laika, laika nosacījums neatbilst. Noteikums bez nosacījumiem neatbilst nekam.

Noteikuma nosaukums ir tikai attēlošanai. Nosaucot noteikumu “Putni”, tas nesāk atpazīt putnus. Noteikums, kurā ir tikai nosaukums, saglabājot tiek atmests.

## Pievieno un rediģē noteikumu

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/rules.png)

1. Atver zobratu **Uzstādījumi → Izaicinājumu noteikumi** un pievieno jaunu noteikumu.
2. Piešķir saprotamu nosaukumu, piemēram, “Garās izstādes”.
3. Aizpildi nosacījumus.
4. Izvēlies profilu vai norādi tiešo uzvedību.
5. Pārvieto noteikumu vajadzīgajā vietā.
6. Nospied **Saglabāt**.

Piemērā laukā **Tips** ievadi izstādes kartītē parādīto tipu un norādi vismaz 168 stundu ilgumu. Trīs dienu izstādei tas neatbildīs.

Tiešā uzvedība var norādīt automātisko pievienošanos, iesniegšanu, Tikai manuāli, scenāriju, izvēlētos foto, tikai izvēlēto foto izmantošanu, to secību, pievienošanās laikus un foto tagus. Atstāj mantošanu, ja šim noteikumam vērtība nav jānosaka.

Izvēloties noteikumu sarakstā, atveras tā forma. Ar bultām vari to pārvietot. Dzēšanai vajadzīgs otrs apstiprinājums. Saglabā, lai mainītais saraksts paliktu spēkā.

Līdzīgam noteikumam pievieno citu noteikumu un atkārto vajadzīgos nosacījumus. Izvēlies to pašu profilu, ja abiem jādala balsošanas, Boost vai Turbo izvēles. Noteikumu redaktorā nav noteikumu failu importa vai eksporta pogas.

## Kā secība maina rezultātu

Izveido divus profilus: “Nosaukuma redzamība” norāda redzamību 60 %, bet “Izstādes redzamība” norāda 80 %. Abos profilos automātisko iesniegšanu atstāj mantotu.

Pieņemsim, ka saglabāta šāda noteikumu secība:

1. Precīza nosaukuma noteikums piešķir profilu “Nosaukuma redzamība”.
2. Izstāžu noteikums piešķir profilu “Izstādes redzamība” un tieši ieslēdz automātisko iesniegšanu.
3. Četru foto noteikums tieši izslēdz automātisko iesniegšanu.

Atbilstošai četru foto izstādei ar šo precīzo nosaukumu redzamība būs 60 %, bet automātiskā iesniegšana būs ieslēgta. Pirmais noteikums piegādā izvēlēto profilu. Otrā noteikuma profils netiek izvēlēts, taču tā tiešā automātiskās iesniegšanas vērtība darbojas, jo pirmais noteikums šo vērtību atstāja mantotu. Trešais noteikums vairs nevar to aizstāt.

Ja precīzā nosaukuma noteikums neatbilst, izstāžu noteikums tā vietā var piegādāt sava profila 80 % redzamību.

Pašā izaicinājumā uzstādīta redzamība 90 % pārspēj šos noteikumus. Aktīvas scenārija fāzes redzamība 40 % savukārt pārspēj arī šo manuālo 90 % vērtību.

Aizejot no fāzes, atjaunojas parastā mantošana. Fāze savas vērtības nekopēja izaicinājuma saglabātajos uzstādījumos.

Foto tagiem ir papildu darbība: atbilstošo noteikumu tagi tiek pievienoti faktiskajiem obligāto un vēlamo tagu sarakstiem. Viens atbilstošs tagu noteikums ne vienmēr aptur vēlāku tagu pievienošanu.

## Kārtot noklusējuma secībā

**Kārtot noklusējuma secībā** ir palīgdarbība, nevis pastāvīga automātiska prioritāšu sistēma. Saglabājot paliek iegūtā vai tava manuālā secība.

Kārtošana salīdzina šādas prioritātes no augstākās uz zemāko:

1. Noteikumi ar nosaukumu paraugiem pirms noteikumiem bez tiem.
2. Precizitātes vērtējums: vājākais nosaukuma režīms un citu nosacījumu grupu skaits.
3. Garākais nosaukuma paraugs.
4. Foto skaita nosacījuma esamība.
5. Ilguma nosacījuma esamība.
6. Beigu laika nosacījuma esamība.
7. Tipa nosacījuma esamība.
8. Izaicinājuma taga nosacījuma esamība.

Precīza sakritība dod 3, sākuma sakritība 2, bet ietverts teksts 1 punktu. Ja vienā noteikumā ir vairāki režīmi, izmanto vājāko. Katra cita aizpildīta nosacījumu grupa dod vienu punktu.

Tādēļ precīza nosaukuma noteikums var iegūt tikpat punktu, cik sākuma sakritība ar vienu papildu grupas nosacījumu. Tad izšķir garākais nosaukums un nākamie salīdzinājumi. Pilnīgi vienādas prioritātes saglabā iepriekšējo savstarpējo secību.

Pēc kārtošanas vēlreiz izvēlies rediģējamo noteikumu. Redaktors atlasi notīra.

## Pievienošanās laiki veido vienu grupu

Trīs pievienošanās laiki netiek neatkarīgi savākti no dažādiem noteikumiem. Pirmais avots, kurā norādīts kāds no šiem laukiem, piegādā visu grupu. Skaidri norādīta nulle arī skaitās vērtība.

Grupā darbojas pirmā pozitīvā vērtība: laiks pēc sākuma, tad pagājušie procenti, tad laiks pirms beigām.

Piemēram, augstāks noteikums ar skaidri norādītiem 0 pagājušajiem procentiem neļauj mantot zemāka noteikuma gaidīšanu līdz 75 %. Visas nulles nozīmē, ka laika ierobežojuma nav.

Plašs automātiskās pievienošanās noteikums var apiet arī vispārīgos tipu un tagu filtrus. Pirms to ieslēdz visai grupai, izlasi pievienošanās ceļvedi.

## Izveido un maini profilus

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/profiles.png)

Atver **Uzstādījumi → Profili**. Izvēlnē redzams profila nosaukums un saglabāto vērtību skaits. Zvaigzne apzīmē iebūvētu profilu. Pieejami **Vienkārši piedalīties**, **Spēcīgs finišs** un **Maksimāla redzamība**. Pirms lietošanas apskati to faktiskās vērtības.

Lai izveidotu atsevišķu profilu:

1. Izvēlies esošu profilu kā sākumpunktu.
2. Atzīmē uzstādījumus, kas profilam jānosaka.
3. Jauna profila saglabāšanas laukā ievadi citu nosaukumu.
4. Saglabā.

Saglabājot ar citu jaunu nosaukumu, izvēlētais sākotnējais profils nemainās. Esoša nosaukuma izmantošana var to pārrakstīt ar apstiprinājumu.

Esošam profilam saglabāšanas poga saglabā izmaiņas, bet **Atmest izmaiņas** atjauno saglabāto formu. Tās ir pieejamas, kad ir nesaglabātas izmaiņas. Pārejot prom no rediģēšanas, vari atmest izmaiņas vai turpināt rediģēt.

Mantots tikai izaicinājumam paredzēts lauks rāda lietotnes iebūvēto izvēli. Profils var ieslēgt Tikai manuāli. Šīs profila izvēles noņemšana atjauno mantošanu, nevis piespiež izslēgt Tikai manuāli pret cita atbilstoša noteikuma izvēli.

Nosaukumiem apgriež ārējās atstarpes un neņem vērā burtu reģistru. Tukši un rezervēti nosaukumi, kā arī nederīgas vērtības tiek atteiktas. Tukšs profils ir atļauts. Saglabāšanu var atteikt arī konflikts ar zināmiem manuālajiem izaicinājumu uzstādījumiem.

## Piemēro, manto vai noņem profilu

Piešķirot profilu ar noteikumu, tas paliek mantots. Profila maiņa var ietekmēt visus atbilstošos izaicinājumus.

Atver izaicinājuma kartītes zobratu un atrodi **Profili**.

1. Izvēlies saglabāto profilu.
2. Nospied **Piemērot**.
3. Pārskati zemāk parādītās vērtības.
4. Nospied **Saglabāt**, lai saglabātu izaicinājuma izmaiņas.

Šādi profils uzstāda vērtības konkrētajam izaicinājumam. Tas atšķiras no profila mantošanas ar atkārtota izaicinājuma noteikumu.

Lai paturētu izaicinājuma pašreizējās izvēles atkārtotai lietošanai, ievadi profila nosaukumu un nospied **Saglabāt pašreizējos kā profilu**. Esoša profila aizstāšanai pārbaudi apstiprinājumu.

Kopējā cilnē Profili nav dzēšanas pogas. Izaicinājuma uzstādījumu profilu vadīklās tā ir: izvēlies profilu, nospied **Dzēst** un apstiprini ar **Apstiprināt dzēšanu?**. Dzēšana noņem profila piešķīrumus noteikumos, bet saglabā šo noteikumu tagus un tiešās vērtības.

Piemēram, piemēro vienam izaicinājumam profilu “Nosaukuma redzamība”, pārbaudi Redzamību un saglabā. Ja izvēlei jādarbojas katrā nākamajā atkārtojumā, piešķir profilu atbilstošā noteikumā. Pirms saglabāšanas pārskati plašus noteikumus: tie var ieslēgt automātisku iesniegšanu vai tēriņus.

## Saistītās lapas

[Pievienošanās izaicinājumiem](LV-Joining-Challenges) · [Scenāriji](LV-Scenarios) · [Foto un pievienošanās uzstādījumi](LV-Settings-Photos-and-Joining) · [Balsošanas uzstādījumi](LV-Settings-Voting)
