# Komandrinda

[Home](Home) · [English](EN-CLI)

Komandrindā var apskatīt konta datus, veikt vienu darbību vai nepārtraukti darbināt automātisko stratēģiju. Tā izmanto tos pašus darbības noteikumus un datu mapi kā publicētā datora lietotne. Vienlaikus darbiniet vienu balsotāju.

Šī uzziņa atbilst [izstrādes momentuzņēmumam](Home#versiju-tvērums). Lejupielādētā izpildfaila komanda `help` apraksta tā paša komandas.

## Izpildfaila sagatavošana un pieteikšanās

Lejupielādējiet savai macOS vai Linux arhitektūrai atbilstošo izpildfailu no izvēlētā [stabilā](https://github.com/isthisgitlab/gurushots-auto-vote/releases/latest) vai [beta](https://github.com/isthisgitlab/gurushots-auto-vote/releases/tag/v1.15.8-beta.0) laidiena. Windows komandrindas lejupielādes nav.

Piemēros vietējā izpildfaila nosaukums ir `./gurucli`. Pārdēvējiet lejupielādēto failu par `gurucli` vai aizstājiet šo nosaukumu ar tā īsto ceļu.

macOS un Linux vidē atļaujiet izpildi:

```sh
chmod +x ./gurucli
```

Pārlūkā lejupielādētam macOS izpildfailam karantīnas noņemšana ir atsevišķa izvēle. Vispirms pārbaudiet tā izcelsmi:

```sh
xattr -d com.apple.quarantine ./gurucli
```

Atveriet palīdzību un piesakieties īstā terminālī:

```sh
./gurucli help
./gurucli login
```

Pieteikšanās interaktīvi prasa piekļuves datus. Ievades pāradresācija un ievades caurule netiek atbalstīta. Neievadiet paroli komandas argumentos. Ja parādās režīma izvēle, REAL izmanto GuruShots, bet MOCK imitē pieprasījumus izstrādes vajadzībām.

Tabulās `<id>`, `<key>`, `<value>`, nosaukumi un failu ceļi ir aizstājamas vietas. Nerakstiet leņķiekavas. Karodziņos izmantojiet `=`, kā parādīts. Nosaukumus ar atstarpēm un JSON sarakstu vērtības ievietojiet pēdiņās.

## Konta un izaicinājumu apskate

Šīs komandas apskata stāvokli, nevis pieprasa tēriņu.

| Komanda un atbalstītie argumenti | Darbība |
| --- | --- |
| `help`, `--help`, `-h` | Parāda komandu palīdzību |
| `status` | Parāda sesiju, uzstādījumus un pieejamo izaicinājumu vērtējumu |
| `bankroll`, `coins` | Parāda atslēgas, maiņas, ekspozīcijas papildinājumus un monētas |
| `challenges [--challenge=<id>]` | Parāda aktīvo izaicinājumu ID vai viena izaicinājuma datus un foto ID |
| `list [--challenge=<id>]` | Tā pati darbība kā `challenges` |
| `deadlines --challenge=<id>` | Parāda iesniegšanas, Boost un Turbo termiņus un konfliktus; neko netērē |
| `discover` | Parāda atvērtos izaicinājumus un gaidāmos `discoverUpcomingHours` robežās |
| `check-updates` | Pārbauda laidienus, bet tos neuzstāda |
| `licenses` | Parāda trešo pušu licences |

Gaidāmam izaicinājumam nevar pievienoties pirms sākuma. Foto izvēle vēl nenozīmē pievienošanos.

## Balsošana un pilnā automatizācija

| Komanda un atbalstītie argumenti | Darbība |
| --- | --- |
| `vote [--challenge=<id>]` | Viens manuāls cikls līdz 100 % ekspozīcijai, neievērojot uzstādītos balsošanas sliekšņus un logus |
| `run [--challenge=<id>]` | Viens automātiskās stratēģijas cikls, arī ieslēgtās darbības ārpus balsošanas |
| `start` | Nepārtraukta automātiskā stratēģija līdz apturēšanai ar Ctrl+C |
| `logout` | Noņem pašreiz saglabāto autentifikācijas pilnvaru un atjauno vides noklusējuma simulācijas režīma izvēli |

`vote` bez konkrēta izaicinājuma izlaiž Manual Only izaicinājumus. `vote --challenge=<id>` ļauj apzināti balsot arī tādā izaicinājumā. Konkrētam izaicinājumam komanda atgriež `1`, ja balsošana nenotika, un `0`, ja tā notika.

`run` ievēro Manual Only un automātisko noteikumu prioritāti. Tas var iesniegt foto, izmantot resursus un pievienoties izaicinājumiem, ja šīs iespējas ieslēgtas. Ārpus simulācijas režīma tas noņem arī vairs nepieejamu izaicinājumu uzstādījumus. Tā nav tikai apskates komanda.

`start` sāk darbu uzreiz, negaidot `autovoteStartupDelay`. Pirms cita balsotāja sākšanas apturiet to ar Ctrl+C.

## Tēriņu un iesniegšanas sekas

Boost atbloķēšana patērē atslēgu. Maiņa un atpakaļmaiņa patērē maiņu. Ekspozīcijas papildināšana patērē papildinājumu. Maksas pievienošanās patērē monētas. Boost un jau iegūta Turbo izmantošana patērē attiecīgo resursu. Manuālās valūtas darbības var neievērot automātisko darbību rezerves.

`unlock-boost`, `swap`, `swap-back` un `fill-exposure` bez `--yes` parāda cenu un neko netērē. Bezmaksas `join` darbojas uzreiz. Maksas `join` vajadzīgs `--yes`; `--max-coins` nosaka maksimālo cenu. Boost, Turbo izmantošanai un foto iesniegšanai nav šā paša `--yes` apstiprinājuma.

Pieprasījums bez atbildes jau var būt izpildīts. Pirms atkārtošanas atjaunojiet GuruShots un izaicinājuma datus. `submit` atgriež `2`, ja iesniegšanas rezultāts nav zināms, `1`, ja nekas nav iesniegts, un `0`, ja darbība izdevās.

`forget-payment` noņem aizsardzību pret neskaidra maksājuma atkārtošanu. Izmantojiet to tikai pēc pārbaudes GuruShots vietnē, ka monētas nav noņemtas. Nākamā pievienošanās var prasīt samaksu vēlreiz, arī automātiskā ciklā.

## Pievienošanās un foto komandas

| Komanda un atbalstītie argumenti | Darbība |
| --- | --- |
| `join <id> [--yes [--max-coins=<coins>]]` | Pievienojas atvērtam izaicinājumam; maksas cenu pārbauda pret apstiprināto robežu |
| `forget-payment <id>` | Noņem neapstiprināta pievienošanās maksājuma ierakstu |
| `boost --challenge=<id> [--image=<id>]` | Izmanto pieejamu Boost; var norādīt foto |
| `pin --challenge=<id> [--boost=<imageId\|none>] [--turbo=<imageId\|none>]` | Izveido vai noņem piesaisti; bez mērķa karodziņiem parāda piesaistes |
| `turbo --challenge=<id> [--image=<id>]` | Bez `--image` spēlē Turbo iegūšanai; ar to izmanto jau iegūtu Turbo |
| `submit --challenge=<id> [--all \| --image=<id>[,<id>…]]` | Parasti iesniedz vienu automātiski izvēlētu foto; `--all` aizņem visas brīvās vietas; `--image` iesniedz tieši norādītos foto |
| `unlock-boost --challenge=<id> [--yes]` | Patērē atslēgu Boost atbloķēšanai, bet to neizmanto |
| `swap --challenge=<id> --image=<id> [--to=<id>] [--yes]` | Aizstāj foto; bez `--to` piedāvā aizstājēju |
| `swap-back --challenge=<id> [--image=<id>] [--yes]` | Bez foto parāda piedāvājumus; ar foto atjauno tā saglabāto priekšgājēju |
| `fill-exposure --challenge=<id> [--yes]` | Patērē papildinājumu ekspozīcijas paaugstināšanai līdz 100 % |

Piesaiste maina mērķi, nevis laiku. `none` noņem attiecīgo piesaisti. Boost un Turbo vienlaikus nevar izmantot vienam foto. `turbo` atgriež `1`, ja iegūšana vai izmantošana neizdevās.

## Foto saraksts un ieteikumi

| Komanda un atbalstītie argumenti | Darbība |
| --- | --- |
| `list-photos [--challenge=<id>] [--search=<tag>] [--sort=votes\|newest\|oldest] [--stats [--limit=<n>]]` | Parāda bibliotēkas foto, pēc izvēles arī atbilstību un statistiku |
| `list-photos --challenge=<id> --suggest` | Sarindo piecus labākos ieteikumus, neko neiesniedzot |

`votes` ir noklusējuma servera secība. `newest` un `oldest` izmanto pievienošanas datumu bibliotēkā. Meklēšana atbilst precīzai birkai. Vismaz trīs rakstzīmju daļējs vaicājums var parādīt pilnas birkas.

`--stats` nolasa balsis, skatījumus, patikas un Guru picks. Noklusējums ir 30 foto; maksimālais ierobežojums ir 500. Nenolasāma statistika tiek parādīta kā nepieejama, nevis nulle.

`--suggest` vajadzīgs izaicinājums. To nevar apvienot ar meklēšanu, kārtošanu vai statistiku. Ieteikumi atspoguļo atlases noteikumus, nevis precīzi atkārto nākamo ieplānoto iesniegšanu.

## Uzstādījumi, profili un izaicinājumu noteikumi

| Komanda un atbalstītie argumenti | Darbība |
| --- | --- |
| `get-setting <key> [--challenge=<id>]` | Nolasa vērtību; izaicinājumam nolasa spēkā esošo vērtību |
| `set-setting <key> <value> [--challenge=<id>]` | Saglabā vērtību vai izaicinājuma vērtību |
| `set-global-default <key> <value>` | Saglabā pārbaudītu kopējo noklusējuma vērtību |
| `list-settings [--challenge=<id>]` | Parāda uzstādījumus, pēc izvēles vienam izaicinājumam |
| `reset-setting <key> [--challenge=<id>]` | Atiestata vērtību; izaicinājumam noņem tā paša vērtību |
| `reset-global-default <key>` | Atjauno viena balsošanas uzstādījuma sākotnējo kopējo vērtību |
| `reset-all-settings` | Uzreiz atiestata visus uzstādījumus |
| `reset-all-global-defaults [--yes]` | Parāda mainītās kopējās vērtības; ar `--yes` tās atiestata |
| `list-profiles` | Parāda saglabātos profilus |
| `save-profile "<name>" --challenge=<id>` | Saglabā izaicinājuma paša vērtības profilā |
| `apply-profile "<name>" --challenge=<id>` | Aizstāj izaicinājuma paša vērtības ar profilu |
| `delete-profile "<name>"` | Dzēš saglabātu profilu |
| `list-title-rules` | Parāda sakārtotos izaicinājumu noteikumus |
| `export-title-rules [file] [--overwrite]` | Izvada noteikumus vai raksta failā; aizstāšanai vajadzīgs karodziņš |
| `import-title-rules <file> [--yes]` | Pārbauda un parāda aizstāšanu; ar `--yes` importē |
| `title-profile --challenge=<id>` | Parāda piemērojamos noteikumu un profilu uzstādījumus |
| `help-settings` | Parāda detalizētu uzstādījumu palīdzību |

Noņemot izaicinājuma vērtību, atjaunojas mantošana. Var stāties spēkā noteikuma vai profila vērtība. Aktīvā scenārija posmam joprojām ir augstākā prioritāte. Profila piemērošana aizstāj izaicinājuma vērtības, nevis tikai pievieno atšķirīgās. Vispirms pārskatiet aizstāšanu.

Imports aizstāj attiecīgo saglabāto saturu. Eksportā var būt privāti nosaukumi, identifikatori un izvēles. Pirms kopīgošanas to pārbaudiet.

## Scenāriju komandas

Importētu scenāriju uztveriet kā izpildāmu plānu, kas var tērēt resursus.

Progresa atiestatīšana noņem pabeigto darbību vēsturi un sāk tēriņu skaitīšanu no jauna. Iepriekš pabeigtas darbības var atkārtoties, arī darbība ar nezināmu rezultātu. Scenārija dzēšana noņem tā piešķīrumus.

| Komanda un atbalstītie argumenti | Darbība |
| --- | --- |
| `list-scenarios` | Parāda scenārijus un pieejamās sagataves |
| `scenario-template <id> [file]` | Izvada sagatavi vai raksta failā |
| `import-scenario <file> [--overwrite] [--yes]` | Pārbauda un parāda plānu; `--yes` apstiprina importu, `--overwrite` atļauj aizstāšanu |
| `export-scenario "<name>" [file]` | Izvada scenāriju vai raksta failā |
| `rename-scenario "<old>" "<new>"` | Pārdēvē un atjauno piešķīrumus |
| `delete-scenario "<name>"` | Dzēš un noņem piešķīrumus |
| `scenario-status --challenge=<id>` | Parāda posmu un progresu |
| `scenario-dry-run --challenge=<id>` | Parāda pašreizējo lēmumu; neko netērē |
| `scenario-simulate --challenge=<id>` | Parāda iespējamo laika gaitu; neko netērē |
| `scenario-reset --challenge=<id>` | Aizmirst viena izaicinājuma progresu |
| `scenario-reset --all` | Aizmirst visu progresu; ļauj arī atgūties no nenolasāmas progresa krātuves |
| `scenario-vocabulary` | Parāda nosacījumu, atlases un darbību laukus |

Komandas `scenario-template` un `export-scenario` pārraksta norādītu esošu failu bez papildu apstiprinājuma. Izmanto jaunu faila nosaukumu, ja iepriekšējais saturs jāsaglabā.

Simulācija pieņem, ka darbības izdodas, un neparedz balsu vai vietas izmaiņas. Tā negarantē īsto rezultātu.

## Žurnāli, atkopšana un dzēšana

| Komanda un atbalstītie argumenti | Darbība |
| --- | --- |
| `logs [--error\|--api\|--settings\|--lexicon] [--lines=<n>] [--follow]` | Parāda kategoriju vai leksikona pārskatu; noklusējums ir 100 lietotnes žurnāla rindas |
| `reset-windows` | Atjauno logu novietojumu |
| `settings-recovery retry` | Atkārto gaidošu uzstādījumu importu |
| `settings-recovery start-fresh [--force]` | Sāk ar noklusējuma vērtībām; `--force` to atļauj arī tad, ja imports vēl varētu izdoties |
| `settings-recovery report` | Parāda neatrisinātās importa atsauces |
| `settings-recovery acknowledge` | Atzīmē importa pārskatu kā apskatītu |
| `reset-data --yes` | Neatgriezeniski dzēš vietējos lietotnes datus |

Izvēlieties ne vairāk kā vienu žurnāla kategoriju. `--lines` jābūt pozitīvam veselam skaitlim. `--follow` seko mainīgajiem žurnālu failiem līdz Ctrl+C; to nevar izmantot ar `--lexicon`.

Sākšana no jauna atstāj importa avota failu vietā. Tā nav atkārtota importa darbība. Pārskata atzīmēšana neizlabo tā atsauces.

Pirms `reset-data --yes` aizveriet datora lietotni, apturiet tīmekļa serveri un citas komandrindas sesijas vai sagaidiet to beigas. Komanda dzēš saglabāto pieteikšanos, uzstādījumus, profilus, scenārijus, progresu, krātuves, žurnālus un izpakoto izpildvidi. Tā neizdzēš GuruShots kontu un neatceļ jau nosūtītas darbības.

## Pirmā komandrindas sesija

Tālāk redzamie ID ir izdomāti. Aizstājiet tos ar sava konta vērtībām. Piemērs nolasa stāvokli un maina viena izaicinājuma turpmāko balsošanu. Tas neieslēdz balsotāju.

```sh
./gurucli challenges
./gurucli challenges --challenge=12345
./gurucli bankroll
./gurucli set-setting exposure 80 --challenge=12345
./gurucli set-setting exposureTarget 95 --challenge=12345
./gurucli list-settings --challenge=12345
./gurucli deadlines --challenge=12345
```

Izmantojot sākotnējās noklusējuma vērtības, vispirms samaziniet slieksni un pēc tam norādiet augstāko mērķi. Ja izaicinājumam jau ir savas vērtības, pirms piemēra izmantošanas tās pārbaudiet. Pirms nepārtrauktās darbības sākšanas pārskatiet mantotos noteikumus:

```sh
./gurucli start
```

## Papildu komandas darbam no pirmkoda

Esošajā pirmkoda mapē katrai komandai jāizmanto repozitorijā norādītā Node versija:

```sh
source ~/.nvm/nvm.sh && nvm use && pnpm cli:help
source ~/.nvm/nvm.sh && nvm use && pnpm cli:login
source ~/.nvm/nvm.sh && nvm use && pnpm cli:status
source ~/.nvm/nvm.sh && nvm use && pnpm cli:vote
source ~/.nvm/nvm.sh && nvm use && pnpm cli:start
```

`cli:vote` veic manuālu balsošanu. `cli:start` darbojas nepārtraukti. Tās nav tikai apskates komandas.

Saistītās lapas: [Ikdienas lietošana](LV-Daily-Use) · [Valūtas darbības](LV-Currency-Actions) · [Scenāriji](LV-Scenarios) · [Problēmas un dati](LV-Troubleshooting-and-Data)
