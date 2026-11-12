# Balsošanas uzstādījumi

[Home](Home) · [English](EN-Settings-Voting)

Ar šiem uzstādījumiem izvēlas redzamības sliekšņus, noslēguma balsošanas periodus, ikdienas balsošanas logus un pauzes. Laika vērtība darbojas tikai tad, ja attiecīgā iespēja ir ieslēgta un agrākam noteikumam nav priekšrokas.

Šī pamācība apraksta pašreizējo izstrādes versiju. Pirms salīdzināšanas ar savu lietotni izlasiet [versiju tvērumu](Home#versiju-tvērums).

## Tvērums, mantošana un mērvienības

Ja nav norādīts citādi, tālāk aprakstītajiem uzstādījumiem ir globāls noklusējums un atsevišķas izaicinājumu vērtības.

Izaicinājumā, kuram jau esat pievienojies, aktīvās scenārija fāzes vērtībai ir augstākā prioritāte. Tālāk seko izaicinājuma tiešā vērtība, atbilstošo noteikumu un profila vērtības, saglabātais globālais noklusējums un visbeidzot shēmas noklusējums. Noteikumi vērtības nosaka atsevišķi to saglabātajā secībā. Vēlāks noteikums var piešķirt vērtību, kuru agrāks nav norādījis.

`scenario` un `manualPhotosOnly` ir tikai izaicinājumiem. `lastMinuteCheckFrequency` ir globāls.

Ilgumu glabā sekundēs arī tad, ja saskarne izmanto stundas un minūtes. Ikdienas laiki izmanto `HH:MM` lietotnes laika joslā.

Loģiskajām vērtībām `true` nozīmē ieslēgts, bet `false` — izslēgts. Redzamības procenti un tālāk norādītie 1–59 minūšu lauki var būt daļskaitļi. Ja norādīts vesels skaitlis, daļskaitlis nav atļauts.

Pilna lēmumu secība un pārklāšanās piemēri ir lapā [Balsošana un tās laiki](LV-Voting-and-Timing).

## Parastā redzamība un vispārīgā vadība

| Saskarnes nosaukums un atslēga | Noklusējums; robežas | Mērķis un piemērs |
|---|---|---|
| **Redzamība** — `exposure` | 100 %; 1–100 %. | Sāk parasto balsošanu zem šī sliekšņa. Piemēram, 80 gaida pie 85 %, bet sāk pie 79 %. |
| **Redzamības mērķis** — `exposureTarget` | `0`; 0–100 %. | Nosaka parastā balsošanas mēģinājuma mērķi. `0` izmanto Redzamības vērtību. Pozitīvam mērķim jābūt vismaz sliekšņa līmenī. Piemēram, slieksnis 80 un mērķis 95 sāk zem 80 % un turpina līdz 95 %. |
| **Tikai Boost režīms** — `onlyBoost` | `false`; loģiska vērtība. | Aizliedz automātisko balsošanu pirms Flash un pārējiem balsošanas noteikumiem. Piemēram, ieslēdziet, lai redzamību nemainītu ar balsošanu, bet neatkarīgi ieslēgtais Boost darbotos. Tas neizslēdz visas pārējās automātiskās darbības. |
| **Balsot par jaunu foto** — `voteOnNewEntry` | `false`; loģiska vērtība. | Ļauj jaunam foto pārvarēt atstarpi starp uzvarējušā noteikuma slieksni un mērķi. Piemēram, pie 80/95 un 85 % jauns foto var izraisīt balsošanu līdz 95 %; pie 95 % tas nevar. Aizliegumiem joprojām ir priekšroka. |
| **Tikai manuāli** — `manualPhotosOnly` | `false`; loģiska vērtība; tikai izaicinājumam. | Aptur automātisku pievienošanos, iesniegšanu, apmaiņu, balsošanu, Boost, Turbo, atslēgas, fill un scenārija darbības šajā izaicinājumā. Piemēram, ieslēdziet īpašam izaicinājumam, ko vadāt pats. Tiešas manuālās darbības paliek pieejamas; kopējā manuālā balsošana to izlaiž, un Palaist neveic automātisko darbu. |
| **Scenārijs** — `scenario` | `''`; virkne līdz 60 rakstzīmēm; tikai izaicinājumam. | Piešķir saglabātu scenāriju pēc nosaukuma. Tukšs nozīmē, ka tāda nav. Nezināms nosaukums nepalaiž scenāriju. Piemēram, piešķiriet saglabāto `Vakara plāns` vienam izaicinājumam tā uzstādījumos vai ar profilu/noteikumu. |

Pauzes laikā saglabāto jaunā foto balsošanas pieprasījumu izvērtē pēc pauzes. Tas negarantē balsošanu, ja noteiktais mērķis jau sasniegts.

Scenārija fāzes uzstādījumi tās darbības laikā var aizstāt izaicinājuma manuālās vērtības. Fāze nevar piešķirt `scenario` vai izslēgt Tikai manuāli. Pirms balsošanas vadības maiņas ar fāzi izlasiet [Scenāriji](LV-Scenarios).

### Piemērs: atsevišķs sākšanas un apstāšanās līmenis

1. Iestatiet Redzamību uz 80.
2. Iestatiet Redzamības mērķi uz 95.
3. Atstājiet Balsot par jaunu foto izslēgtu, ja nevēlaties, lai jauni foto izraisītu balsošanu 80–95 % atstarpē.
4. Saglabājiet un pārbaudiet izaicinājuma piemērotās vērtības.

Pie 79 % parastā balsošana tiecas uz 95 %. Pie 85 % tā gaida. Flash, plānotā balsošana, balsošana pirms Boost un noslēguma balsošana joprojām var izmantot 100 %.

## Beigu loga redzamība

Šiem sešiem uzstādījumiem ir izaicinājumu vērtības un globāli noklusējumi.

| Saskarnes nosaukums un atslēga | Noklusējums; robežas | Mērķis un piemērs |
|---|---|---|
| **Izmantot beigu loga redzamību** — `useFinalWindowExposure` | `false`; loģiska vērtība. | Ieslēdz citu redzamības pāri pirms beigām. Piemēram, ieslēdziet, lai pēdējā stundā samazinātu parasto atjaunošanas balsošanu. |
| **Beigu loga ilgums** — `finalWindowDuration` | 3600 sekundes, 1 stunda; vesels skaitlis 60–2 592 000 sekundes, līdz 30 dienām. | Nosaka beigu loga pāra sākumu. Piemēram, 7200 sāk to 2 stundas pirms beigām. Nulle nav atļauta. |
| **Beigu loga redzamība** — `finalWindowExposure` | 100 %; 1–100 %, ne vairāk par parasto Redzamību. | Atjaunošanas slieksnis beigu logā. Piemēram, 40 gaida pie 55 % un sāk zem 40 %, ja agrāks noteikums nenosaka citādi. |
| **Beigu loga redzamības mērķis** — `finalWindowExposureTarget` | `0`; 0–100 %. | Mērķis beigu logā. `0` izmanto Beigu loga redzamību. Pozitīvai vērtībai jābūt vismaz šī sliekšņa līmenī. Piemēram, slieksnis 40 un mērķis 60 atjauno līdz 60 %. |
| **Balsot pirms beigu loga** — `voteBeforeFinalWindow` | `false`; loģiska vērtība. | Ap beigu loga sākumu izmanto parasto slieksni un mērķi. Vajadzīgs Izmantot beigu loga redzamību. Piemēram, papildiniet redzamību pirms pārejas uz zemu atjaunošanas slieksni. |
| **Cik laicīgi pirms beigu loga** — `voteBeforeFinalWindowLeadMin` | 15 minūtes; 1–59 minūtes. | Papildināšanas logs sākas tik agri pirms robežas un turpinās tikpat ilgi pēc tās. Piemēram, 15 pie 19:00 robežas dod 18:45–19:15. Nulle nav atļauta; izslēgšanai izmantojiet slēdzi. |

### Piemērs: retāka papildināšana, saglabājot noslēguma balsošanu

Izvēlieties parasto redzamību 80/95, beigu loga ilgumu 1 stunda un beigu loga redzamību 40/60. Ieslēdziet beigu loga noteikumu un papildināšanu ap tā sākumu ar 15 minūšu laiku.

Ja izaicinājums beidzas 20:00, papildināšana izmanto 80/95 no 18:45 līdz 19:15. Pēc tam beigu loga noteikums izmanto 40/60. Vēlāk pēdējo minūšu noteikumam joprojām ir priekšroka, un tas tiecas uz 100 %.

Šis plāns nesamazina esošo redzamību. Pie 90 % pāreja uz 60 % mērķi nozīmē tikai gaidīšanu. Arī plānotā balsošana var uzvarēt papildināšanu un tiekties uz 100 %.

## Balsošana pēdējās minūtēs

Nosaukums “Pēdējā minūte” attiecas uz jūsu izvēlēto noslēguma periodu, nevis obligāti vienu minūti.

| Saskarnes nosaukums un atslēga | Noklusējums; robežas; tvērums | Mērķis un piemērs |
|---|---|---|
| **Balsot tikai pēdējās minūtes laikā** — `voteOnlyInLastMinute` | `false`; loģiska vērtība; katram izaicinājumam. | Aizliedz automātiskās balsis pirms noslēguma perioda. Piemēram, ieslēdziet ar 10 minūšu slieksni balsošanai tikai beigās. Flash ir agrāka priekšroka; balsošana pirms Boost šo aizliegumu neatceļ. |
| **Pēdējās minūtes slieksnis** — `lastMinuteThreshold` | 10 minūtes; 1–59 minūtes; katram izaicinājumam. | Nosaka noslēguma balsošanu līdz 100 %. Piemēram, 20 sāk to 20 minūtes pirms beigām arī tad, ja balsošana tikai beigās ir izslēgta. |
| **Pēdējās minūtes pārbaudes biežums** — `lastMinuteCheckFrequency` | 1 minūte; 1–59 minūtes; globāls. | Nosaka biežākās pārbaudes noslēguma periodā un dažos automātiskās iesniegšanas periodos. Piemēram, 2 nozīmē pārbaudes aptuveni ik pēc 2 minūtēm, kamēr aktīvs šis biežums. Tas nav paša noslēguma perioda ilgums. |

Ja izaicinājums beidzas 20:00 un slieksnis ir 10 minūtes, noslēguma balsošana sākas 19:50. Vienas minūtes pārbaudes biežums dod vairākas iespējas pirms beigām. Tīkla kavējumi, agrākas cikla darbības vai ierīces miegs tomēr var traucēt izpildi.

Izvēlieties pietiekami īsu pārbaudes intervālu saviem logiem. Trīsdesmit minūšu intervāls nevar nodrošināt atkārtotas pārbaudes desmit minūšu noslēguma periodā.

## Plānotā balsošana

Šiem pieciem uzstādījumiem ir izaicinājumu vērtības un globāli noklusējumi. Lai gan identifikatoros ir `scheduledFill`, šī iespēja balso. Tā neiesniedz foto un netērē fill valūtu.

| Saskarnes nosaukums un atslēga | Noklusējums; robežas | Mērķis un piemērs |
|---|---|---|
| **Izmantot plānoto balsošanu** — `useScheduledFill` | `false`; loģiska vērtība. | Ieslēdz norādītos pulksteņa un pirmsbeigu balsošanas logus. Piemēram, ieslēdziet spēles kārtu sākumiem. |
| **Balsošanas laiki** — `scheduledFillTime` | `[]`; līdz sešām unikālām `HH:MM` virknēm no `00:00` līdz `23:59`. | Ikdienas sākumi lietotnes laika joslā. Tukšs saraksts izslēdz šo sākumu veidu. Piemēram, `["09:00","18:00"]`. |
| **Balsošana pirms beigām** — `scheduledFillBeforeEnd` | `[]`; līdz sešām unikālām veselām nobīdēm, katra 1–2 592 000 sekundes. | Sāk logus pirms izaicinājuma beigām. Tukšs saraksts izslēdz šo veidu. Piemēram, `[36000,14400]` sāk 10 un 4 stundas pirms beigām. |
| **Balsošanas logs (minūtes)** — `scheduledFillWindowMinutes` | 60 minūtes; vesels skaitlis 5–720. | Katra plānotā loga ilgums. Piemēram, 30 kopā ar `09:00` uztur noteikumu līdz 09:30. |
| **Tikai plānotā balsošana** — `scheduledFillReplaces` | `false`; loģiska vērtība. | Ar aktīvu norādītu grafiku aizliedz parasto un beigu loga balsošanu ārpus logiem. Piemēram, ieslēdziet, lai parasto balsošanu saglabātu kārtu sākumiem. Flash, noslēguma balsošanai un balsošanai pirms Boost joprojām ir priekšroka. |

Abi sākumu saraksti ir alternatīvas. Nav vienlaikus jāsakrīt pulksteņa laikam un nobīdei pirms beigām. Vienā sarakstā nedrīkst atkārtot ierakstus. Bez sākumiem nav aktīva grafika; slēdži vieni paši neizveido balsošanas logu.

### Piemērs: divu kārtu sākumi

Ieslēdziet plānoto balsošanu, ievadiet Balsošanas laikus `["09:00","18:00"]`, izvēlieties 30 minūšu logu un ieslēdziet Tikai plānotā balsošana.

Plānotais noteikums tiecas uz 100 % no 09:00 līdz 09:30 un no 18:00 līdz 18:30. Ārpus šiem logiem parastā sliekšņa balsošana gaida. Pauze var bloķēt šos logus, bet noslēguma balsošana paliek izņēmums.

Ja visu logu instance ir apturēta, to vēlāk neatkārto. Ja vēlaties parasto balsošanu starp plānotajiem logiem, atstājiet Tikai plānotā balsošana izslēgtu.

## Balsošanas pauzes

Šiem četriem uzstādījumiem ir izaicinājumu vērtības un globāli noklusējumi.

| Saskarnes nosaukums un atslēga | Noklusējums; robežas | Mērķis un piemērs |
|---|---|---|
| **Balsošanas pauze** — `useVotingPause` | `false`; loģiska vērtība. | Ieslēdz parastās automātiskās balsošanas pauzes. Piemēram, ieslēdziet klusākajam nakts periodam. |
| **Pauzes laiki** — `votingPauseTime` | `[]`; līdz sešām unikālām `HH:MM` virknēm no `00:00` līdz `23:59`. | Ikdienas paužu sākumi lietotnes laika joslā. Tukšs saraksts izslēdz šo veidu. Piemēram, `["01:30"]`. |
| **Pauze pirms beigām** — `votingPauseBeforeEnd` | `[]`; līdz sešām unikālām veselām nobīdēm, katra 1–2 592 000 sekundes. | Pauzes sākumi attiecībā pret beigām. Tukšs saraksts izslēdz šo veidu. Piemēram, `[21600]` sāk pauzi 6 stundas pirms beigām. |
| **Pauzes ilgums (minūtes)** — `votingPauseDurationMinutes` | 240 minūtes; vesels skaitlis 5–720. | Katras pauzes ilgums. Piemēram, 270 ar `01:30` aptur līdz 06:00. |

Pulksteņa sākumi un sākumi pirms beigām ir alternatīvas, tāpat kā plānotajai balsošanai.

Pauze aizliedz plānoto balsošanu un parasto vai beigu loga sliekšņa balsošanu. Flash, noslēguma balsošanai un balsošanai pirms Boost ir priekšroka pār pauzi. Manuālās balsis, Boost un Turbo netiek apturēti.

Piemērs: nakts pauzei ieslēdziet Balsošanas pauzi, pievienojiet `01:30` un norādiet 270 minūtes. Saglabājiet plānoto balsošanu 09:00, ja vēlaties vēlākas rīta kārtas sākumu. Lietotne turpina pārbaudes pauzes laikā un var veikt neatkarīgi ieslēgtās darbības.

## Vērtību apskate un maiņa ar CLI

Tikai lasīšanas komandu pieraksts:

```text
gurucli list-settings --challenge=<challenge-id>
gurucli get-setting exposure --challenge=<challenge-id>
gurucli deadlines --challenge=<challenge-id>
```

Uzstādījumu maiņa:

```text
gurucli set-setting exposure 80 --challenge=<challenge-id>
gurucli set-setting exposureTarget 95 --challenge=<challenge-id>
gurucli set-setting scheduledFillTime '["09:00","18:00"]' --challenge=<challenge-id>
gurucli set-global-default lastMinuteCheckFrequency 1
gurucli reset-setting exposure --challenge=<challenge-id>
```

Pirms izmantošanas aizstājiet `<challenge-id>`. Šīs komandas lasa vai maina konfigurāciju un pašas nesāk nepārtrauktu balsošanu. Tomēr saglabātas izmaiņas var ietekmēt jau darbojošos instanci.

Izaicinājuma vērtības atiestatīšana noņem tās tiešo vērtību un var atklāt mantotu noteikuma vai profila vērtību. Gaidāmo darbību priekšskatījums ir konkrētā brīža aina, nevis veiksmīgas izpildes garantija.

## Saistītās lapas

[Balsošana un tās laiki](LV-Voting-and-Timing) · [Lietotnes uzstādījumi](LV-Settings-Application) · [Boost un Turbo uzstādījumi](LV-Settings-Boost-and-Turbo) · [Izaicinājumu noteikumi un profili](LV-Challenge-Rules-and-Profiles) · [Scenāriji](LV-Scenarios) · [Piemēri](LV-Examples)
