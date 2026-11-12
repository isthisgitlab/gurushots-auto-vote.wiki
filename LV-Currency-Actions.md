# Valūtu darbības

[Home](Home) · [English](EN-Currency-Actions)

Atslēgas atbloķē Boost, apmaiņas aizstāj iesniegtus foto, uzpildes atjauno redzamību, bet monētas var atvērt maksas izaicinājumus. Katrai valūtai ir savs atlikums. Pieejama Boost un iegūta Turbo izmantošana netērē uzpildi.

Lapa attiecas uz **1.15.8-beta.0**. Stabilajā **1.15.7** versijā darbība var atšķirties. Projekts ir neatkarīgs. Tas nav saistīts ar GuruShots, un GuruShots to neatbalsta un nesponsorē. Automatizācija var izraisīt konta ierobežošanu vai darbības apturēšanu. Darbini vienu balsošanas instanci.

## Pārbaudi atlikumus pirms tēriņiem

Resursu atlikumus apskati sadaļā **Bankroll** angļu saskarnē. CLI komanda `gurucli bankroll` un tās aizstājvārds `gurucli coins` rāda visus četrus atlikumus: atslēgas, apmaiņas, uzpildes un monētas.

Nenolasāms atlikums nenozīmē ne nulli, ne atļauju tērēt. Automātiskā darbība tiek atteikta, ja vajadzīgo atlikumu nevar noteikt.

Automātiskie atslēgu, apmaiņu un redzamības uzpilžu noteikumi pēc noklusējuma ir izslēgti. Misiju uzpildes un scenāriju darbības ir atsevišķi iespējamie tēriņu ceļi. Maksas pievienošanai ir savi monētu limiti.

## Atbloķē Boost ar atslēgu

Atslēga var atbloķēt bloķētu vai nokavētu Boost, ja GuruShots piedāvā šo darbību.

Atbloķēšana pati neizmanto Boost foto. Parastā automātiskā izmantošana joprojām ir atkarīga no automātiskās Boost izmantošanas un ar atslēgu atbloķētā Boost laika. Ja šis laiks ir 0, attiecīgais automātiskais ceļš atbloķēto Boost neizmanto.

Manuālai atbloķēšanai apskati izaicinājuma atslēgas darbību un apstiprini tēriņu. Automātiskai izmantošanai papildus jāizpildās laika noteikumam un jāpaliek atslēgu rezervei.

Piemēram, saglabā divu atslēgu rezervi un atļauj automātisku izmantošanu tuvu beigām. Ja ir trīs atslēgas, vienu var iztērēt. Ja ir divas, automātiskā darbība gaida. Manuāla darbība var pārsniegt šo rezervi.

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

Scenāriju apmaiņas atšķiras no parastās automātiskās apmaiņas. Scenārijs var atcerēties izņemto foto ar nosaukumu un vēlāk to skaidri pieprasīt. Scenārijs atsakās apmainīt Guru izvēlētu mērķi tikai tad, ja atlasītājam ieslēgta foto ar Boost vai Turbo izlaišana. Atlasei pēc vietas vai atmiņas šīs iespējas nav.

## Izmanto uzpildi redzamībai

Uzpilde palielina redzamību līdz 100 %. Tā neiesniedz foto un nepievieno iesnieguma vietu.

Manuālu uzpildi var izmantot, kad izaicinājums to atļauj. Automātiskais redzamības noteikums ir izvēlīgāks:

1. Slēdzim un laika nosacījumiem jāatļauj darbība.
2. Redzamībai jābūt zem norādītā sliekšņa.
3. Pieejamā balsošana nedrīkst spēt sasniegt šo slieksni.
4. Rezervei un automātiskajam skaita limitam jāatļauj tēriņš.

Piemēram, ja slieksnis ir 50 % un redzamība 40 %, uzpilde nav vajadzīga, ja balsošana var sasniegt 65 %. Tā var būt vajadzīga, ja nolasāmi balsošanas dati rāda, ka 50 % sasniegt nevar.

Neizdevies vai nenolasāms balsojamo foto pieprasījums nav pierādījums, ka balsošana nepalīdzēs. Automātiskā uzpilde uz šāda pieņēmuma pamata netērē.

Misiju uzpildēm apzināti ir cits noteikums. Tās var tērēt zem 100 %, lai virzītu misiju, arī tad, ja balsošana palīdzētu. Scenāriju uzpildes pakļaujas plāna nosacījumiem un tēriņu limitiem.

## Izproti laikus un rezerves

Katrai automātiskajai valūtas darbībai jāizpildās visiem nenulles laika nosacījumiem:

- kopš sākuma pagājis pietiekams laiks;
- līdz beigām atlicis ne vairāk par norādīto laiku;
- pagājusi vajadzīgā izaicinājuma daļa.

Tas atšķiras no pievienošanās laikiem, kuros darbojas viena prioritārā alternatīva.

Kopējās atslēgu, apmaiņu un uzpilžu rezerves pēc noklusējuma ir 0. Automātiskie tēriņi, arī scenāriji un misiju uzpildes, neatstāj atlikumu zem rezerves. Manuālās kartītes un CLI darbības var šo automātisko ierobežojumu apiet.

Automātiskā skaita limits nav visa konta budžets. Apmaiņu un uzpilžu limiti attiecas uz izaicinājumu vai scenāriju. Rezerves sargā kontā paliekošos resursus.

## Skaita uzskaite un neskaidri iznākumi

Ja serveris dod apmaiņu vēsturi, izaicinājuma maksimālais apmaiņu skaits ņem vērā šo vēsturi, arī manuālās apmaiņas. Ja vēstures nav, vietējā uzskaite skaita tikai lietotnes parastās automātiskās apmaiņas. Manuālās un scenāriju apmaiņas šajā uzskaitē neietilpst.

Izaicinājuma automātisko redzamības uzpilžu limits skaita tikai parastās automātiskās uzpildes. Tas neierobežo misiju un scenāriju uzpildes.

Automātisks tēriņš bez izmantojamas atbildes var būt noticis. Tas paliek ieskaitīts attiecīgajā automātisko tēriņu uzskaitē. Nenolasāma uzskaite aptur no tās atkarīgos tēriņus. Dzēšot ierakstus, skaitīšana sākas no jauna un var atļaut papildu tēriņus.

Pirms neskaidras manuālas darbības atkārtošanas pārbaudi GuruShots. Kļūdas ziņa nepierāda, ka serveris neko neizdarīja.

## CLI darbības

Šīs komandas tērē resursus. Pirms izmantošanas aizstāj vietturus.

```text
gurucli unlock-boost --challenge=<id> --yes
gurucli swap --challenge=<id> --image=<entered-photo-id> --to=<replacement-photo-id> --yes
gurucli swap-back --challenge=<id> --image=<current-photo-id> --yes
gurucli fill-exposure --challenge=<id> --yes
```

Komandā `swap-back` norādi pašlaik iesniegtā aizvietotāja identifikatoru. Komanda bez `--image` parāda saglabātos foto atgriešanas piedāvājumus.

Bez `--to` apmaiņa var automātiski izvēlēties aizvietotāju. `--image` norāda izņemamo iesniegumu. Pirms `--yes` izmantošanas izlasi parasto komandas atbildi.

Izaicinājuma iespējas izmanto šādi:

```text
gurucli boost --challenge=<id> --image=<photo-id>
gurucli turbo --challenge=<id> --image=<photo-id>
```

Šīs komandas izmanto pieejamo Boost vai iegūto Turbo. Tās neatļauj atslēgas tēriņu vai maksas pievienošanos. Monētu tēriņi un maksājumu atkopšana aprakstīti pievienošanās ceļvedī.

## Saistītās lapas

[Valūtu, misiju un paziņojumu uzstādījumi](LV-Settings-Currency-Missions-and-Notifications) · [Pievienošanās izaicinājumiem](LV-Joining-Challenges) · [Misijas un balvas](LV-Missions-and-Rewards) · [Scenāriji](LV-Scenarios)
