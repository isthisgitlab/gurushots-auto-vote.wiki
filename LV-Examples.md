# Piemēri

[Home](Home) · [English](EN-Examples)

Šie piemēri parāda uzstādījumu mijiedarbību. Vispirms izmēģiniet tos vienam izaicinājumam. Pirms plašākas piemērošanas pārbaudiet mantotās vērtības, aktīvā scenārija uzstādījumus un žurnālu.

Laika vērtības izmanto attiecīgās atslēgas mērvienības. Pulksteņa laiki atbilst lietotnes laika joslai. Aprakstītajai darbībai vajadzīgi nolasāmi dati, atbilstoši foto, tīkls un ieslēgts balsotājs. Tā nav darbību vai rezultātu garantija.

## Pirmā sesija ar manuālu vadību

Mērķis: apskatīt vienu izaicinājumu un pašam veikt pirmo darbību.

1. Šim izaicinājumam ieslēdziet `manualPhotosOnly=true`.
2. Pārskatiet foto, ekspozīciju un pieejamos resursus.
3. Izmantojiet atsevišķā izaicinājuma Vote, kad vēlaties balsot līdz 100 %.
4. Izslēdziet Manual Only tikai pēc automātisko darbību pārskatīšanas.

Gaidāmā darbība: šim izaicinājumam nenotiek automātiska balsošana, iesniegšana, Boost, Turbo, valūtas vai scenārija darbības. Vote All to izlaiž, bet atsevišķais manuālais Vote darbojas. Citi izaicinājumi netiek ietekmēti.

Ierobežojums: arī Run šim izaicinājumam neko nedara. Automātiskās darbības jāieslēdz apzināti.

## Balsošana tikai tuvu beigām

Mērķis: neveikt parasto balsošanu līdz pēdējām desmit minūtēm.

Norādiet `voteOnlyInLastMinute=true` un `lastMinuteThreshold=10`.

Gaidāmā darbība: parasts izaicinājums, kas beidzas 18:00, gaida pēdējo desmit minūšu logu un tad balso līdz 100 %. Parastais trīs minūšu pārbaužu intervāls pie robežas var saīsināties, bet tas negarantē tīkla darbību tieši 17:50.

Izņēmumi: Flash pārbaude ir pirms šā ierobežojuma. Manuālais Vote paliek pieejams. Šī iespēja ierobežo automātisko balsošanu, nevis visas Boost, Turbo un iesniegšanas darbības.

## Nakts pauze

Mērķis: apturēt parasto balsošanu no 01:30 līdz 06:00.

Norādiet:

- `useVotingPause=true`
- `votingPauseTime=["01:30"]`
- `votingPauseDurationMinutes=270`

Gaidāmā darbība: pauzes laikā nenotiek parastā balsošana pēc sliekšņa un balsošana pēc grafika.

Izņēmumi: Flash, pēdējo minūšu balsošanai un piemērotai balsošanai pirms Boost ir augstāka prioritāte. Boost un Turbo izmanto atsevišķas darbības. Ja pauzes laikā parādās jauns foto, tā balsošanas pieprasījums saglabājas līdz pauzes beigām. Arī tad tas nevar pārsniegt spēkā esošo ekspozīcijas mērķi.

Ierobežojums: parastās balsošanas pauzē ekspozīcija var samazināties.

## Balsošana ap spēļu kārtām

Mērķis: papildināt ekspozīciju divos dienas logos.

Norādiet `useScheduledFill=true`, `scheduledFillTime=["08:00","20:00"]`, `scheduledFillWindowMinutes=30` un `scheduledFillReplaces=true`.

Gaidāmā darbība: abos logos automātiskā balsošana mērķē uz 100 %. Ārpus tiem parastā un noslēguma posma balsošana pēc sliekšņa ir bloķēta.

Izņēmumi: Flash, pēdējo minūšu un pirms Boost balsošanas noteikumi var stāties spēkā agrāk. Pauze, kas pārklājas ar grafika logu, bloķē šo logu. Vārds “Fill” atslēgās nenozīmē ekspozīcijas papildinājuma valūtas tērēšanu.

## Atsevišķs slieksnis un mērķis

Mērķis: ļaut ekspozīcijai samazināties pirms lielākas papildināšanas.

Norādiet `exposure=80`, `exposureTarget=95` un `voteOnNewEntry=true`.

Gaidāmā darbība parastajā noteikumā:

| Ekspozīcija | Atklāts jauns foto | Rezultāts |
| --- | --- | --- |
| 79 % | Nē | Balso līdz 95 % |
| 85 % | Nē | Gaida |
| 85 % | Jā | Balso līdz 95 % |
| 95 % | Jā | Gaida |

Jauns foto ļauj pārvarēt atstarpi starp slieksni un mērķi. Tas neļauj pārsniegt piemērojamā noteikuma mērķi vai apiet bloķēšanu.

`exposureTarget=0` nozīmē izmantot sliekšņa vērtību, nevis izslēgt balsošanu. Mainot vērtības komandrindā, saglabājiet derīgu starppāri. Pirms mērķa norādīšanas zem pašreizējā sliekšņa vispirms pazeminiet slieksni.

## Zemāka ekspozīcija pirms pēdējā kāpinājuma

Mērķis: parasti uzturēt 95 %, pēdējā stundā atļaut zemāku līmeni un beigās sasniegt 100 %.

Norādiet:

- `exposure=90`, `exposureTarget=95`
- `useFinalWindowExposure=true`, `finalWindowDuration=3600`
- `finalWindowExposure=40`, `finalWindowExposureTarget=60`
- `voteBeforeFinalWindow=true`, `voteBeforeFinalWindowLeadMin=15`
- `lastMinuteThreshold=10`

Ja beigas ir 18:00, papildināšanas logs ap noslēguma posma sākumu ir 16:45–17:15. Tas izmanto parasto 90/95 pāri, arī pirmās 15 minūtes pēdējā stundā. Pulksten 17:20 darbojas noslēguma posma 40/60 pāris. Pēdējās desmit minūtēs augstākas prioritātes balsošana mērķē uz 100 %.

Ierobežojums: zems noslēguma slieksnis apzināti pieļauj zemāku ekspozīciju. Grafika logs var tā vietā mērķēt uz 100 %, bet pauze var bloķēt šos parastos papildinājumus.

## Boost un Turbo dažādiem foto

Mērķis: izmantot Boost pirmajam foto un iegūtu Turbo otrajam.

Norādiet `boostImageIndex=1`, `turboImageIndex=2`, `autoBoost=true`, `useTurbo=true` un `autoTurbo=true`. Var arī piesaistīt katru iespēju konkrētam foto.

Gaidāmā darbība: resursiem ir dažādi mērķi un atsevišķi laika noteikumi. Turbo iegūšana atšķiras no tā izmantošanas.

Izņēmumi: trūkstošs vai neatbilstošs foto var apturēt darbību. Turbo piesaiste gaida, ja foto nav izaicinājumā vai tam ir Boost. Jauna foto gaidīšanas laiks un aizsardzība neskaidras tēmas atbilstības gadījumā var aizkavēt parastās automātiskās darbības. Piesaiste ir apzināta foto izvēle un apiet šo tēmas aizsardzību. Tā nerada brīvu vietu un nepadara noraidītu foto derīgu.

## Iesniegt tikai izvēlētos foto

Mērķis: ierobežot parasto automātisko atlasi.

1. Izvēlēto foto sarakstā norādiet vajadzīgos foto.
2. Ieslēdziet `chosenPhotosOnly=true`.
3. Ja svarīga secība, ieslēdziet `chosenPhotosInOrder=true`.
4. Ieplānotai iesniegšanai ieslēdziet `autoSubmit`.

Gaidāmā darbība: parastā automātiskā pievienošanās un iesniegšana izmanto derīgos foto no šā saraksta. Sakārtotā izvēlē priekšroka ir pirmajam izmantojamajam foto.

Ierobežojumi: citur izmantots vai GuruShots noraidīts foto var atstāt sarakstu bez derīgas izvēles. Ārkārtas iesniegšanai un apzinātām manuālām darbībām ir izņēmumi. Lai apturētu visas automātiskās darbības, izmantojiet Manual Only.

## Papildu foto iesniegšana pa posmiem

Mērķis: pievienot nākamos foto, tuvojoties beigām.

Ieslēdziet `autoSubmit`. Saglabājiet noklusējuma `autoSubmitSchedule`: divi foto, kad atlikušas 30 minūtes, trīs foto, kad atlikušas 20 minūtes, un četri foto, kad atlikušas 10 minūtes.

Gaidāmā darbība: parastā automātiskā iesniegšana pievieno ne vairāk kā vienu foto ciklā. Vēla sākšana atgūst nokavēto vairākos ciklos. Ja izaicinājumā atļauts mazāk foto, grafiks pielāgojas pieejamajām vietām.

`emergencySubmit=300` atsevišķi atļauj trūkstošos foto pēdējās piecās minūtēs arī tad, ja parastā automātiskā iesniegšana ir izslēgta. Tā var atvieglot parastos atlases ierobežojumus un izmantot pieejamu Boost vai iegūtu Turbo, lai gan parastie automātiskās izmantošanas slēdži ir izslēgti. Ja šo ārkārtas darbību nevēlaties, norādiet `emergencySubmit=0`.

## Maksas pievienošanās robežas

Mērķis: atļaut nelielus maksājumus, ierobežojot katru automātiskās pievienošanās ciklu.

Norādiet `autoJoin=true`, `autoJoinMaxCoins=20` un `autoJoinCycleCoinBudget=40`. Pievienojiet sev vajadzīgos tipu un izaicinājumu birku ierobežojumus.

Gaidāmā darbība: maksas izaicinājumam jāiekļaujas gan tā vienas pievienošanās robežā, gan atlikušajā cikla budžetā. Bezmaksas izaicinājumiem pozitīvs monētu budžets nav vajadzīgs. Nākamajā ciklā budžets sākas no jauna; 40 nav dienas vai kopējais tēriņu ierobežojums.

Pirms jauna maksājuma lietotne izvēlas derīgu foto un vēlreiz pārbauda cenu. Tas negarantē rezultātu. Ja maksājuma atbilde nav zināma, pirms ieraksta noņemšanas pārbaudiet GuruShots. Ieraksta noņemšana var atļaut atkārtotu samaksu.

Manuālai pievienošanai komandrindā vispirms apskatiet cenu. Izdomātais ID jāaizstāj:

```sh
./gurucli join 12345
```

Ja izvēlaties apstiprināt ne vairāk kā 20 monētu maksājumu:

```sh
./gurucli join 12345 --yes --max-coins=20
```

Manuālas pievienošanās apstiprinājumu neaizstāj automātiskais cikla budžets.

## Valūtas rezervju saglabāšana

Mērķis: atstāt piecas atslēgas, desmit maiņas un trīs papildinājumus vēlākām manuālām izvēlēm.

Norādiet `currencyReserveKeys=5`, `currencyReserveSwaps=10` un `currencyReserveFills=3`.

Gaidāmā darbība: automātiskās darbības, kas ievēro rezerves, saglabā šos daudzumus. Scenārija tēriņu robežas pievieno vēl vienu ierobežojumu. Arī `missionUseFills` ievēro papildinājumu rezervi.

Ierobežojums: paredzētu automātisko darbību var izlaist, lai gan atlikums nav nulle. Manuālās valūtas darbības var rezerves neievērot. Pārskatiet apstiprinājumu un neuzskatiet, ka rezerve aizsargā katru pogas nospiešanu.

## Divu posmu plāns vairāku dienu izaicinājumam

Mērķis: sākumā izmantot zemāku parasto slieksni un pēdējā dienā to paaugstināt, ar scenārija darbībām netērējot atslēgas, maiņas vai papildinājumus.

1. Scenāriju sadaļā izveidojiet scenāriju `Two-stage example`.
2. Izveidojiet posmus `Early` un `Finish`. Sākuma posmam izvēlieties `Early`.
3. Posma `Early` uzstādījumos norādiet `exposure=70` un `exposureTarget=85`.
4. Pievienojiet vienreiz izpildāmu noteikumu ar nosacījumu par laiku līdz beigām, maksimumu `1d` un darbību pāriet uz `Finish`.
5. Posma `Finish` uzstādījumos norādiet `exposure=90` un `exposureTarget=100`.
6. Saglabājiet un piešķiriet scenāriju vienam vairāku dienu izaicinājumam, kurā jau piedalāties.
7. Apskatiet pašreizējā stāvokļa priekšskatījumu un simulāciju.

Gaidāmā darbība: posms nosaka parastās ekspozīcijas vērtības. Kad pēdējā dienā izpildās noteikums, posms mainās. Parastā balsošana izmanto jaunā posma vērtības.

Izņēmumi: Flash, pēdējo minūšu, pauzes, grafika un noslēguma posma noteikumi saglabā savu darbību. Nevēlamās automātisko tēriņu iespējas izslēdziet atsevišķi; scenārijs neaptur citas automātiskās darbības. Posma uzstādījumiem ir augstāka prioritāte nekā izaicinājuma paša vērtībām. Simulācija pieņem veiksmīgas darbības un neparedz balsis vai vietu.

Neatiestatiet īsto progresu tikai priekšskatījuma maiņai. Atiestatīšana var atkārtot darbības un sākt tēriņu skaitīšanu no jauna.

## Viena datora vadība tālrunī

Mērķis: apskatīt un vadīt datoru, neizveidojot otru balsotāju.

Sāciet balsošanu datorā, ieslēdziet attālo piekļuvi un tālrunī atveriet privāto savienošanas saiti. Sagaidiet savienojumu. Atstājiet datoru nomodā ar atvērtu logu.

Gaidāmā darbība: tālrunis vada šo datora instanci. Tālruņa motīva un kompaktā skata izvēle nemaina datoru.

Ierobežojums: saite piešķir arī tēriņu tiesības. Pārtrūkstot savienojumam, tēriņa rezultāts var nebūt zināms. Ja saite izpausta, atiestatiet savienojumu. Pirms atkārtošanas pārbaudiet darbības rezultātu.

## Android kā balsotājs

Mērķis: darbināt sesiju tālrunī, nevis datorā.

Apturiet datora un komandrindas balsošanu. Android ierīcē atļaujiet paziņojumus, neierobežotu akumulatora izmantošanu un vajadzīgās precīzo modinājumu atļaujas. Sāciet balsošanu un pēc ekrāna izslēgšanas pārbaudiet pastāvīgo paziņojumu.

Gaidāmā darbība: priekšplāna pakalpojums plāno ciklus fonā. Ražotāja ierobežojumi un tīkla zudums tos joprojām var pārtraukt. Fona pakalpojums bez saskarnes izlaiž Snap Turbo.

Šim risinājumam neizmantojiet datora vadības režīmu. Tas pārvērš tālruni par vadības ierīci un aptur tā paša balsotāju.

Saistītās lapas: [Balsošana un laiks](LV-Voting-and-Timing) · [Scenāriji](LV-Scenarios) · [Foto un pievienošanās uzstādījumi](LV-Settings-Photos-and-Joining) · [Valūtas, misiju un paziņojumu uzstādījumi](LV-Settings-Currency-Missions-and-Notifications)
