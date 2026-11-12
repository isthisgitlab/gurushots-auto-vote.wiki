# Attālā piekļuve

[Home](Home) · [English](EN-Remote-Access)

Attālā piekļuve ļauj tālrunī vadīt datorā atvērto lietotni. Balsošanu turpina dators. Tam jābūt nomodā, ar tīkla savienojumu un atvērtu lietotni.

Šī lapa atbilst [izstrādes versijas tvērumam](Home#versiju-tvērums). Neuzskatiet, ka stabilajā `1.15.7` vai publicētajā beta versijā attālā piekļuve darbojas tieši tāpat.

## Vispirms par savienošanas saiti

Savienošanas saitē ir vadības atslēga. Ikviens, kurš iegūst saiti vai tās QR kodu, var izpildīt atļautās darbības, arī tērēt atslēgas, maiņas, ekspozīcijas papildinājumus un monētas. Tā nav tikai apskates lapa.

Nepublicējiet saiti problēmas pieteikumā, ziņojumā, ekrānattēlā vai koplietojamā piezīmē. Neievietojiet to pakalpojumos, kuri sinhronizē vai kopīgo starpliktuves saturu.

## Tālruņa savienošana

1. Datorā atveriet lietotnes uzstādījumu attālās piekļuves sadaļu.
2. Atļaujiet vadību no tālruņa.
3. Parādiet QR kodu vai kopējiet saiti.
4. Atveriet saiti tālrunī.
5. Pirms darbības nosūtīšanas sagaidiet savienojuma apstiprinājumu.

Savienoto lapu var pievienot tālruņa sākuma ekrānam. Tas saglabā piekļuvi savienošanas saitei. Datorā redzams pievienoto tālruņu skaits. Vienlaikus var būt savienoti līdz trim tālruņiem.

Tālrunī nav vēlreiz jāpiesakās GuruShots kontā. Pieteikšanās un atteikšanās no konta notiek datorā.

## Vadība tālrunī

Tālrunī var apskatīt izaicinājumus un valūtas atlikumus, mainīt atļautos uzstādījumus un pieprasīt atbalstītās darbības. Automātiskā balsošana turpina darboties datorā.

Motīvs, valoda, `compactCards` un `compactCardActions` ir tālruņa vietējās skata izvēles. To maiņa attālajā lapā nemaina datora skatu.

Dažas darbības paliek datorā:

- Pieteikšanās un atteikšanās no konta.
- Attālās piekļuves ieslēgšana, izslēgšana un savienojuma atiestatīšana.
- Atjauninājumu lejupielāde un uzstādīšana.
- Vietējo datu dzēšana un visu uzstādījumu vai kopējo noklusējuma vērtību atiestatīšana.
- Vietējo žurnālu failu lasīšana.
- Scenāriju importēšana un visu scenāriju progresa atiestatīšana.

Attālajā lapā var redzēt tiešsaistes žurnāla iepriekšējos ierakstus un veikt dažas šaurākas izmaiņas, piemēram, atiestatīt viena izaicinājuma scenārija progresu. Šīm darbībām ir tādas pašas sekas kā datorā.

## Ja tēriņa rezultāts nav zināms

Tēriņa pieprasījums tiek nosūtīts vienu reizi, kamēr savienojums darbojas. Tas netiek ievietots rindā nosūtīšanai vēlāk.

Ja savienojums pārtrūkst pēc pieprasījuma nosūtīšanas, rezultāts var nebūt zināms. Tas nenozīmē, ka darbība nav notikusi. Dators vai GuruShots jau var būt pieņēmis pieprasījumu.

1. Atjaunojiet savienojumu vai pārbaudiet datora lietotni.
2. Atjaunojiet izaicinājuma datus un valūtas atlikumu.
3. Pirms atkārtošanas pārbaudiet, vai darbība jau notikusi.

Neatiestatiet maksājuma ierakstu vai scenārija progresu tikai tāpēc, lai noņemtu paziņojumu par nezināmu rezultātu. Atiestatīšana var atļaut atkārtotu samaksu vai darbības atkārtošanu.

## Savienojuma atiestatīšana un noņemšana

Ja saite varētu būt izpausta, datorā atiestatiet savienojumu. Lietotne izveido jaunu atslēgu, atvieno visus tālruņus un padara veco saiti nederīgu. Uzticamos tālruņus savienojiet no jauna.

Dators glabā savienošanas datus lietotnes datu mapes failā `remote-access.json`. Visu vietējo datu dzēšana noņem arī šo failu.

Saites kopijas tālrunī var palikt grāmatzīmēs, sākuma ekrāna ikonās, pārlūkošanas vēsturē un tās sinhronizētajās kopijās, starpliktuvē un QR lasītāja vēsturē. Atvērtā cilne izmanto arī sesijas krātuvi. Cilnes aizvēršana noņem sesijas kopiju, bet ne pārējās. Saglabātās saites un attiecīgā vēsture jāizdzēš atsevišķi.

## Android attālais režīms

Datora vadību var atvērt Android pieteikšanās ekrānā un uzstādījumos. Ievadiet datorā nokopēto savienošanas saiti. Pirms attālā režīma atvēršanas lietotne aptur tālruņa paša balsošanu.

Atvienošanās aizver attālo režīmu un noņem Android saglabāto savienošanas atslēgu. Tālruņa automātiskā balsošana paliek izslēgta, līdz to ieslēdzat. Pirms cita balsotāja sākšanas pārbaudiet, kura ierīce pašlaik balso.

## Savienojuma problēmas un privātums

| Statuss vai pazīme | Pārbaude |
| --- | --- |
| Savienojas vai ir bezsaistē | Dators ir nomodā, lietotnes logs atvērts un tīkls pieejams |
| Pēc atslēgas maiņas nevar savienoties | Noskenējiet pašreizējo QR kodu |
| Pievienots pārāk daudz tālruņu | Aizveriet citu savienoto lapu un pārlādējiet |
| Pārlūkprogramma ir pārāk veca | Atjauniniet pārlūkprogrammu |
| Jāatjaunina datora vai tālruņa lietotne | Atjauniniet paziņojumā norādīto pusi |
| Šajā tīklā nevar savienoties | Izmēģiniet citu tīklu vai Wi-Fi |
| macOS savienojums paliek gaidīšanas stāvoklī | Sistēmas privātuma uzstādījumos atļaujiet piekļuvi vietējam tīklam |
| Savienojums darbojas caur relejiem | Izmantoti publiski releji; darbība var būt lēnāka |

Pašreizējā izstrādes versija izmanto publiskus Nostr relejus un STUN. Releji var redzēt savienojuma informāciju, šifrētu datplūsmu, laiku un aptuveno ziņojumu izmēru. Tie var ierakstīt šifrētos ziņojumus. Ja kāds vēlāk iegūst savienošanas atslēgu, viņš var spēt atšifrēt ierakstītos ziņojumus. Arī savienotais dators redz tālruņa IP adresi. Šifrēšana neatceļ šos privātuma ierobežojumus.

Saistītās lapas: [Dators, Android un tīmeklis](LV-Desktop-Android-and-Web) · [Ikdienas lietošana](LV-Daily-Use) · [Problēmas un dati](LV-Troubleshooting-and-Data)
