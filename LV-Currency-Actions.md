# Valūtu darbības

[Home](Home) · [English](EN-Currency-Actions)

Atslēgas atbloķē Boost, apmaiņas aizstāj iesniegtus foto, bet uzpildes atjauno redzamību. Lai pievienotos dažiem izaicinājumiem, jāiztērē monētas. Katram resursam ir savs atlikums. Pieejama Boost un iegūta Turbo izmantošana netērē uzpildi.

Lapa attiecas uz **1.15.8-beta.0**. Stabilajā **1.15.7** versijā darbība var atšķirties. Projekts ir neatkarīgs. Tas nav saistīts ar GuruShots, un GuruShots to neatbalsta un nesponsorē. Automatizācija var izraisīt konta ierobežošanu vai darbības apturēšanu. Vienam kontam vienlaikus ļauj balsot tikai vienai lietotnei.

## Pārbaudi atlikumus pirms tēriņiem

Pirms tēriņiem galvenajā logā apskati atslēgu, apmaiņu, uzpilžu un monētu atlikumus. Arī tēriņa apstiprinājums ļauj pārskatīt attiecīgo atlikumu, ja tas ir pieejams.

Nenolasāms atlikums nenozīmē ne nulli, ne atļauju tērēt. Automātiskā darbība tiek atteikta, ja vajadzīgo atlikumu nevar noteikt.

Automātiskie atslēgu, apmaiņu un redzamības uzpilžu noteikumi pēc noklusējuma ir izslēgti. Atver **Uzstādījumi → Pamata → Atslēgas, apmaiņas un uzpildes**, pārskati slēdžus, nosacījumus, limitus un rezerves, tad nospied **Saglabāt**. Resursus var tērēt arī misiju uzpildes un scenāriju darbības. Pievienojoties ar monētām, jāievēro atsevišķi monētu limiti.

## Atbloķē Boost ar atslēgu

Atslēga var atbloķēt bloķētu vai nokavētu Boost, ja GuruShots piedāvā šo darbību.

Atbloķēšana pati neizmanto Boost foto. Parastā automātiskā izmantošana joprojām ir atkarīga no automātiskās Boost izmantošanas un ar atslēgu atbloķētā Boost laika. Vērtība 0 izslēdz Boost automātisku izmantošanu pēc šī laika nosacījuma.

Manuālai atbloķēšanai apskati izaicinājuma atslēgas darbību un apstiprini tēriņu. Automātiskai izmantošanai papildus jāizpildās laika noteikumam un jāpaliek atslēgu rezervei.

Piemēram, saglabā divu atslēgu rezervi un atļauj automātisku izmantošanu tuvu beigām. Ja ir trīs atslēgas, vienu var iztērēt. Ja ir divas, automātiskā darbība gaida. Manuāla darbība var samazināt atlikumu zem šīs rezerves.

## Apmaini iesniegtu foto

Apmaiņa aizstāj esošu iesniegumu ar citu atbilstošu foto un tērē vienu apmaiņu. Tā nav iesniegšana tukšā vietā.

Balsis, Boost, Turbo un Guru izvēle paliek pie foto. Tie nepāriet uz aizvietotāju. Izņemot spēcīgu foto, tā ieguldījums var pazust no aktīvajiem iesniegumiem.

Automātiskā atlase izmanto norādīto vietu vai foto ar vismazāk balsīm, ja šī iespēja ieslēgta. Vieta 0 nozīmē pēdējo iesniegumu. Ja aizsargātus iesniegumus nedrīkst mainīt, atlase meklē derīgu mērķi atpakaļ no norādītās vietas.

Pēc noklusējuma automātiskā apmaiņa saudzē foto ar Boost, Turbo vai zināmu Guru izvēli, kā arī attiecīgus vēl gaidāmu darbību piespraustos mērķus. **Atļaut apmainīt foto ar Boost, Turbo vai Guru izvēli** šo aizsardzību atvieglo. Guru izvēles noteikšana ir atkarīga no pieejamajiem servera datiem.

**Apmainīt tikai zem balsu skaita** ir stingra robeža. Vērtība 100 atļauj foto ar 99 balsīm, bet ne ar 100. Nulle atceļ balsu pārbaudi.

Aizvietotāja atlase dod priekšroku izvēlētajiem foto. Ja ir izvēlēto saraksts un darbojas tikai tā izmantošana, lietotne netērē apmaiņu bez derīga izvēlētā aizvietotāja. Automātiskā apmaiņa neatgriež iepriekš no tā paša izaicinājuma izņemtu foto.

## Atgriez sākotnējo foto apzināti

Kartīte var piedāvāt atgriezt reģistrēto sākotnējo foto. Tas tērē vēl vienu apmaiņu. Foto un izaicinājumam joprojām jāatļauj šī darbība.

Apmaiņas atmiņa nav rezervācija. Izņemtais foto var kļūt nepieejams. Pirms apstiprināšanas pārbaudi gan izņemamo, gan ievietojamo foto.

Scenāriju apmaiņas atšķiras no parastās automātiskās apmaiņas. Scenārijs var saglabāt izņemto foto ar nosaukumu un vēlāk pieprasīt tieši to. Tas atsakās apmainīt Guru izvēlētu foto tikai tad, ja foto atlasei ieslēgta foto ar Boost vai Turbo izlaišana. Izvēloties foto pēc vietas vai saglabātā nosaukuma, šīs iespējas nav.

## Izmanto uzpildi redzamībai

Uzpilde palielina redzamību līdz 100 %. Tā neiesniedz foto un nepievieno iesnieguma vietu.

Manuāli uzpildi var izmantot, kad izaicinājums to atļauj. Automātiskai uzpildei pēc redzamības noteikuma jāizpildās arī šiem nosacījumiem:

1. Slēdzim un laika nosacījumiem jāatļauj darbība.
2. Redzamībai jābūt zem norādītā sliekšņa.
3. Pieejamā balsošana nedrīkst spēt sasniegt šo slieksni.
4. Rezervei un automātiskajam skaita limitam jāatļauj tēriņš.

Piemēram, ja slieksnis ir 50 % un redzamība 40 %, uzpilde nav vajadzīga, ja balsošana var sasniegt 65 %. Tā var būt vajadzīga, ja nolasāmi balsošanas dati rāda, ka 50 % sasniegt nevar.

Ja neizdodas saņemt vai nolasīt foto, par kuriem var balsot, tas nepierāda, ka balsošana nepalīdzēs. Lietotne uz šāda pieņēmuma pamata automātiski neizmanto uzpildi.

Misiju uzpildēm ir cits noteikums. Tās var izmantot, kamēr redzamība ir zem 100 %, lai palielinātu misijas progresu, arī tad, ja palīdzētu balsošana. Scenāriju uzpildes ievēro plāna nosacījumus un tēriņu limitus.

## Izproti laikus un rezerves

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/currency.png)

Katrai automātiskajai resursu izmantošanas darbībai jāizpildās visiem laika nosacījumiem, kuru vērtība nav nulle:

- kopš sākuma pagājis pietiekams laiks;
- līdz beigām atlicis ne vairāk par norādīto laiku;
- pagājusi vajadzīgā izaicinājuma daļa.

Tas atšķiras no pievienošanās laikiem, kuros darbojas viena prioritārā alternatīva.

Kopējās atslēgu, apmaiņu un uzpilžu rezerves pēc noklusējuma ir 0. Automātiskie tēriņi, arī scenāriji un misiju uzpildes, neatstāj atlikumu zem rezerves. Manuālās darbības kartītē var šo automātisko ierobežojumu apiet.

Automātiskā skaita limits nav visa konta budžets. Apmaiņu un uzpilžu limiti attiecas uz izaicinājumu vai scenāriju. Rezerves sargā kontā paliekošos resursus.

## Skaita uzskaite un neskaidri iznākumi

Ja serveris sniedz apmaiņu vēsturi, izaicinājuma apmaiņu limitā ieskaita arī tajā redzamās manuālās apmaiņas. Ja vēstures nav, lietotne savā uzskaitē skaita tikai parastās automātiskās apmaiņas. Manuālās un scenāriju apmaiņas šajā uzskaitē neietilpst.

Izaicinājuma automātisko redzamības uzpilžu limits skaita tikai parastās automātiskās uzpildes. Tas neierobežo misiju un scenāriju uzpildes.

Automātisks tēriņš bez izmantojamas atbildes var būt noticis. Tas paliek ieskaitīts attiecīgajā automātisko tēriņu uzskaitē. Nenolasāma uzskaite aptur no tās atkarīgos tēriņus. Dzēšot ierakstus, skaitīšana sākas no jauna un var atļaut papildu tēriņus.

Pirms neskaidras manuālas darbības atkārtošanas pārbaudi GuruShots. Kļūdas ziņa nepierāda, ka serveris neko neizdarīja.

## Izmanto resursus izaicinājuma kartītē

Atver izaicinājuma kartīti, lai redzētu foto darbības. Pogas parādās tikai tad, ja izaicinājums piedāvā attiecīgo darbību un lietotnei pietiek informācijas tās piedāvāšanai.

### Atbloķē Boost vai uzpildi redzamību

1. Atslēgas izmantošanai nospied **Atbloķēt**. Uzpildei nospied **Uzpildīt redzamību**.
2. Izlasi apstiprinājumu, pārbaudot tērējamo resursu un pieejamo atlikumu.
3. Apstiprini tikai tad, ja vēlies šo tēriņu tagad.
4. Pirms neskaidras darbības atkārtošanas pārbaudi atjaunoto izaicinājumu.

Atbloķēšana tērē atslēgu, bet neizmanto Boost. Redzamības uzpilde tērē uzpildi un paceļ redzamību līdz 100 %; foto tā neiesniedz.

### Izvēlies aizvietotāju

1. Pie izņemamā foto nospied **Apmainīt**.
2. Apskati piedāvāto aizvietotāju. Citai izvēlei nospied **Izvēlēties citu foto…**.
3. Izvēles logā ielādē vai meklē foto, izvēlies vienu un nospied **Izmantot šo foto**.
4. Pārbaudi pašreizējo un jauno foto un resursa brīdinājumu, tad apstiprini apmaiņu.

Piemēram, lai aizstātu trešo iesniegumu, pie trešā foto nospied **Apmainīt**. Šim nolūkam nav jāmaina automātiskās apmaiņas vietas uzstādījums. Jaunā foto izvēle vēl netērē apmaiņu; tēriņu atļauj apstiprinājums.

### Atgriez saglabāto sākotnējo foto

Ja pie pašreizējā aizvietotāja piedāvāta **Apmainīt atpakaļ**, nospied to un pārskati sākotnējo foto un izmaksas. Apstiprini tikai pēc abu foto pārbaudes. Tas izmanto vēl vienu apmaiņu. Piedāvājums negarantē, ka sākotnējais foto joprojām drīkst piedalīties.

Lai izmantotu pieejamu Boost vai iegūtu Turbo, pie vajadzīgā foto nospied **🚀 Boost** vai **⚡ Turbo**. Šīs darbības neizmanto atslēgu vai monētas. Par pievienošanos ar monētām un rīcību nezināma rezultāta gadījumā lasi lapā [Pievienošanās izaicinājumiem](LV-Joining-Challenges).

## Saistītās lapas

[Valūtu, misiju un paziņojumu uzstādījumi](LV-Settings-Currency-Missions-and-Notifications) · [Pievienošanās izaicinājumiem](LV-Joining-Challenges) · [Misijas un balvas](LV-Missions-and-Rewards) · [Scenāriji](LV-Scenarios)
