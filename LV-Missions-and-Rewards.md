# Misijas un balvas

[Home](Home) · [English](EN-Missions-and-Rewards)

Misiju uzstādījumi pielāgo esošo automatizāciju aktīvai misijai. Tie nepabeidz visus misiju veidus, negarantē progresu un neatceļ resursu izmaksas.

Lapa attiecas uz **1.15.8-beta.0**. Stabilajā **1.15.7** versijā darbība var atšķirties. Projekts ir neatkarīgs. Tas nav saistīts ar GuruShots, un GuruShots to neatbalsta un nesponsorē. Automatizācija var izraisīt konta ierobežošanu vai darbības apturēšanu. Darbini vienu balsošanas instanci.

## Izvēlies palīdzību misijām

Visi pieci misiju uzstādījumi ir kopēji un pēc noklusējuma izslēgti. Ja palīdzība misijām ir ieslēgta, lietotne nolasa misijas vienreiz ciklā. Tā atpazīst atbalstītos uzdevumus pēc formulējuma un seko atlikušajai prasībai.

Palīdzība aptver pievienošanos izaicinājumiem, Turbo iegūšanu, uzpilžu un Boost izmantošanu un balsošanu par foto. All-star misija netiek automatizēta.

Balvas pieminēšana nenosaka misijas veidu. Piemēram, “pievienojies 3 izaicinājumiem un saņem 2 uzpildes” ir pievienošanās misija.

## Taupīt Turbo misijām

`missionSaveTurbos` atliek pieejama Turbo iegūšanu, lai vēlākai Turbo iegūšanas misijai paliktu iespēja to nopelnīt.

Gaidīšana beidzas, kad ir aktīva attiecīgā misija vai līdz izaicinājumam uzstādītajam Turbo izmantošanas brīdim palikusi viena stunda. Jau iesāktu spēli lietotne pabeidz bez šīs gaidīšanas.

Jābūt ieslēgtai automātiskai Turbo iegūšanai (`autoTurbo`). Turbo iegūšana un iegūta Turbo izmantošana ir atšķirīgas darbības. Parasto izmantošanu joprojām nosaka `useTurbo`.

Izmanto šo iespēju, ja agrīna Turbo iegūšana neatstāj iespējas nākamajai misijai. Lietotnei jāturpina darboties un regulāri pārbaudīt situāciju. Atlikšana negarantē, ka parādīsies piemērota misija.

## Pievienoties nekavējoties misiju laikā

`missionJoinEarly` var atcelt pievienošanās laika gaidīšanu pievienošanās vai Turbo iegūšanas misijas laikā.

Pievienošanās misijai tas darbojas tikai tad, ja ir pietiekami daudz izmantojamu atvērtu izaicinājumu, lai pabeigtu prasību. Citādi paliek parastais pievienošanās laiks.

Turbo misijai lietotne ņem vērā iespējas jau pievienotajos izaicinājumos, arī tās, kas vēl gaida laika atskaiti. Tā pievienojas tikai trūkstošajam izaicinājumu skaitam un dod priekšroku tiem, kas beigsies drīzāk.

Kandidātam jābūt atļautai automātiskajai pievienošanai. Tipu, tagu un monētu noteikumi paliek spēkā, ieskaitot apzinātu noteikuma atļauju. Šis uzstādījums neatļauj pārsniegt maksas pievienošanās limitus.

Piemēram, ja vajag vēl divas Turbo uzvaras un viena izmantojama iespēja jau gaida, misija var pamatot vienu papildu agrīnu pievienošanos. Tai nav jāpievieno visi atvērtie izaicinājumi.

## Izmantot uzpildes misijām

`missionUseFills` tērē uzpilžu valūtu, kamēr uzpilžu izmantošanas misijai vajag progresu.

Tas darbojas izaicinājumos zem 100 % redzamības, ne vairāk kā vienreiz katram izaicinājumam ciklā. Uzpilde notiek pirms balsošanas, jo balsošana var palielināt redzamību un novērst iespēju izmantot uzpildi.

Kopējā uzpilžu rezerve tiek ievērota. Misiju uzpildēm ir sava uzskaite. Tās neierobežo parastās automātiskās redzamības uzpildes maksimālais skaits konkrētajā izaicinājumā.

Tērēšana beidzas, kad misijas prasība izpildīta vai apstiprināta uzpilde nepalielina misijas progresu. Ja atbildes nav, uzpilde var būt iztērēta. Lietotne patur attiecīgo uzskaiti, nevis uzskata atkārtojumu par bezmaksas mēģinājumu.

Ieslēdz šo iespēju tikai tad, ja misijas pabeigšana ir uzpilžu vērta. Lai saglabātu piecas uzpildes, uzstādi rezervi uz 5. Pie piecu uzpilžu atlikuma automātiskā izmantošana misijām apstājas.

## Izmantot Boost misijām

`missionUseBoosts` var izmantot jau pieejamu Boost pirms parastā izmantošanas laika.

Tas izmanto bezmaksas vai jau ar atslēgu atbloķētu Boost. Atslēga netiek tērēta. Automātiska atslēgas izmantošana ir atsevišķs uzstādījums.

Jābūt ieslēgtai automātiskai Boost izmantošanai. Ja attiecīgais parastā vai ar atslēgu atbloķētā Boost laiks ir 0, šis ceļš misijai ir izslēgts. Ja izvēlēts jauna foto mērķis, joprojām jāņem vērā iesniegšana un gaidīšana.

Šī iespēja maina laiku. Tā neatceļ mērķu konfliktus un negarantē vēlamā foto pieejamību.

## Balsot misijām

`missionVote` sadala atlikušās misijas balsis starp izaicinājumiem, noapaļojot uz augšu. Tas var balsot, negaidot parasto redzamības slieksni.

Misijas balsošana apstājas pie 100 % redzamības. Tādēļ tā var pārsniegt zemāku beigu loga mērķi. Tā izlaiž izaicinājumus, kuros parastā balsošana jau darbojas vai redzamība jau ir 100 %.

Šo palīdzību joprojām ierobežo režīms Tikai Boost, balsošana tikai pēdējā brīdī, balsošanas pauze un balsošana tikai pēc grafika. Flash izaicinājumus šis papildu ceļš neapstrādā. To parastā balsošana līdz 100 % var palielināt Flash balsošanas misijas progresu.

Viena izaicinājuma automātiskā palaišana vai `run --challenge=<id>` neveic misijas balsošanu. Izmanto parasto visa konta ciklu.

Piemēram, ja trūkst 11 balsu un ir trīs piemēroti izaicinājumi, katram daļa noapaļojas līdz četrām balsīm. Faktiskais progress var pārsniegt prasīto, jo skaitās arī parastās balsis un noapaļotās daļas.

## Saņem pabeigto uzdevumu balvas

**Automātiski saņemt balvas** (`autoClaimPrizes`) ir atsevišķs uzstādījums. Tas pēc noklusējuma ir izslēgts un saņem pieejamos resursus no pabeigtiem izaicinājumiem un balvas no pabeigtām misijām.

Automātiskās balsošanas laikā pārbaude notiek ne biežāk kā reizi stundā. Ieslēgts uzstādījums nenozīmē jaunu saņemšanas pieprasījumu katrā ciklā. Balvai jābūt pieejamai, un serverim jāapstiprina saņemšana.

Lai to izmantotu:

1. Uzstādījumos ieslēdz automātisko balvu saņemšanu.
2. Sāc automātisko balsošanu.
3. Pēc pārbaudes apskati balvu statusu vai žurnālu.

Šī iespēja neautomatizē dienas bonusu vai neatbalstītu misiju. Pabeigtas misijas balvu var saņemt arī tad, ja lietotne tās izpildē nepalīdzēja.

## Apvieno iespējas apzināti

Turbo misijai vispirms ieslēdz Turbo taupīšanu misijām un automātisko iegūšanu. Agrīnu pievienošanos pievieno tikai tad, ja vēlies arī atbilstošu izaicinājumu agrāku sākšanu.

Uzpilžu misijai vispirms nosaki rezervi. Parastā automātiskā uzpilde ir cits lēmums: tā netērē uzpildi, ja balsošana var pietiekami atjaunot redzamību.

Android ierīcē misiju uzpildes veic fona pakalpojums, kamēr automātiskā balsošana ir ieslēgta. Atstāj vajadzīgās fona darbības un paziņojumu atļaujas. Datora miega režīms vai aizvērta pārlūka cilne nenodrošina turpmāku automatizācijas darbību.

## Saistītās lapas

[Valūtu darbības](LV-Currency-Actions) · [Valūtu, misiju un paziņojumu uzstādījumi](LV-Settings-Currency-Missions-and-Notifications) · [Pievienošanās izaicinājumiem](LV-Joining-Challenges) · [Turbo](LV-Turbo) · [Balsošana un laiki](LV-Voting-and-Timing)
