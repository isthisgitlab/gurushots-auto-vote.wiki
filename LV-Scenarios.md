# Scenāriji

[Home](Home) · [English](EN-Scenarios)

Scenārijs ir tavs plāns jau pievienotam izaicinājumam. Tajā apvienotas nosauktas fāzes, pagaidu uzstādījumi un sakārtoti noteikumi. Veido to sadaļā **Uzstādījumi → Scenāriji → Jauns scenārijs → Veidotājs**, izmantojot tālāk izskaidrotās izvēles.

Lapa attiecas uz **1.15.8-beta.0**. Stabilajā **1.15.7** versijā darbība var atšķirties. Projekts ir neatkarīgs. Tas nav saistīts ar GuruShots, un GuruShots to neatbalsta un nesponsorē. Automatizācija var izraisīt konta ierobežošanu vai darbības apturēšanu. Izmanto vienu balsošanas instanci.

## Kā darbojas fāzes un noteikumi

Scenārijs sākas izvēlētajā fāzē. Katrai fāzei ir uzstādījumi un noteikumi. Fāzes uzstādījumi pārspēj visus citus slāņus, arī šim izaicinājumam manuāli norādītu vērtību. Aizejot no fāzes, tās vērtības vairs nav spēkā.

Fāze nedrīkst mainīt **Scenāriju** vai **Tikai manuāli**. Kopējus uzstādījumus, piemēram, valūtu rezerves vai paziņojumu slēdžus, fāzē norādīt nevar.

Izpildītājs izvēlas pirmo gatavo noteikumu saglabātajā secībā un izpilda darbības to secībā. Pēc noteikuma pabeigšanas tas pārbauda vēlreiz. Tādēļ vienā ciklā var izpildīties vairāki atšķirīgi noteikumi. Vienu noteikumu tajā pašā ciklā neizvēlas otrreiz. Atgriešanās jau apmeklētā fāzē atliek turpinājumu uz nākamo ciklu.

Scenārija soļi darbojas pirms parastās Turbo iegūšanas, automātiskās atslēgu un apmaiņu izmantošanas, termiņu darbībām un balsošanas. Parastā automatizācija turpinās pēc tam, izmantojot iegūtās fāzes uzstādījumus. Scenārija piešķiršana pati par sevi pārējās darbības neizslēdz.

Novērs nevēlamu pārklāšanos ar fāzes uzstādījumiem. Ja iesniegšanu un Boost jāvada scenārijam, izslēdz to parasto automatizāciju. Ja ārkārtas darbības traucētu plānam, uzstādi Ārkārtas iesniegšanu uz 0. Misiju iespējas paliek kopējas, tādēļ pārbaudi arī tās.

## Izveido un piešķir scenāriju

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/scenario-library.png)

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/scenario-builder.png)

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/scenario-builder-finish.png)

1. Atver **Uzstādījumi → Scenāriji → Jauns scenārijs**.
2. Paliec cilnē **Veidotājs**.
3. Ievadi **Nosaukumu**, neobligātu **Aprakstu** un **Sākas fāzē**.
4. Pievieno fāzes un nosauc tās.
5. Pievieno vajadzīgos **Uzstādījumus šajā fāzē**.
6. Pievieno noteikumus, nosacījumus un sakārtotas darbības.
7. Laukā **Simulēt izaicinājumam** izvēlies izaicinājumu un nospied **Simulēt**.
8. Izlabo kļūdas un nospied **Saglabāt scenāriju**.
9. Atver izaicinājuma kartītes zobratu, laukā **Scenārijs** izvēlies saglabāto plānu un nospied **Saglabāt**. Lai tas darbotos, galvenajā logā izmanto **Sākt automātisko balsošanu**.

Scenāriju bibliotēka tiek saglabāta atsevišķi no galvenās uzstādījumu formas. Saglabāts, bet nepiešķirts scenārijs neko nedara.

Kartītes kompasa rindā redzams scenārijs, fāze, nākamā pārbaude un pēdējā problēma. **Tikai manuāli** aptur scenārija soļus, nezaudējot progresu.

## Nosaukumi, lauki un ierobežojumi

**Nosaukums** identificē saglabāto scenāriju. Tas pieņem 1–60 rakstzīmes, sākas ar burtu vai ciparu un atļauj burtus, ciparus, atstarpes un `. _ - ' ( )`. Ārējās atstarpes tiek noņemtas. Rezervēti nosaukumi netiek pieņemti.

**Apraksts** nav obligāts. Tajā var būt līdz 500 rakstzīmēm. Tas paskaidro plānu, bet nemaina darbību.

Plānu veido ar **Pievienot fāzi**, **Pievienot uzstādījumu**, **Pievienot noteikumu**, **Pievienot nosacījumu** un **Pievienot darbību**. **Uz augšu** un **Uz leju** maina secību, bet **Noņemt** noņem izvēlēto daļu. Scenārijam vajag vismaz vienu fāzi un katram noteikumam vismaz vienu darbību.

**Fāzes nosaukumam** un **Atmiņas vietai** izmanto īsu nosaukumu līdz 32 rakstzīmēm. Sāc ar angļu alfabēta burtu un turpini ar tā paša alfabēta burtiem, cipariem, pasvītrojumiem vai defisēm. Piemēram, fāzi vari nosaukt “Sakums”, bet atmiņas vietu “Paturets”. **Sākas fāzē** un darbības **Fāze** ļauj izvēlēties kādu no izveidotajām fāzēm.

**Noteikuma nosaukums** ir attēlojams apzīmējums līdz 60 rakstzīmēm. Izvēlies tādu, kas paskaidro mērķi, piemēram, “Rīta foto”. Ja izaicinājumam jau ir scenārija progress, nenoņem nepabeigto noteikumu bez vajadzības: plāns var apstāties, ja noteikuma vairs nav.

Sadaļā **Uzstādījumi šajā fāzē** pievieno **Redzamību** kopā ar **Redzamības mērķi**, ja maini šo pāri. Mainot beigu loga pāri, pievieno **Beigu loga redzamību** kopā ar **Beigu loga redzamības mērķi**. Mērķim jābūt vismaz sliekšņa lielumā vai 0, lai izmantotu slieksni. Daļēju pāri saglabāšana noraida.

Aprakstu, noteikumu nosaukumus un paziņojumu ziņas raksti vienā rindā. Ilguma lauki pieņem veselas sekundes vai veselas laika daļas: d apzīmē dienas, h stundas, m minūtes un s sekundes. Piemēros izmantots šis pieraksts, jo to ievada redzamajos veidotāja ilguma laukos.

Atļauti 50 saglabāti scenāriji, 20 fāzes scenārijā, 30 noteikumi fāzē, 20 nosacījumi sarakstā, 10 darbības noteikumā un četri nosacījumu ligzdošanas līmeņi. Importa teksts nedrīkst pārsniegt 256 KiB.

Ilgumus vari norādīt sekundēs vai, piemēram, kā `90m`, `6h`, `5d` un `1d 6h`, līdz 60 dienām. Pulksteņa laiki ir 24 stundu formātā `HH:MM`.

Diapazonam jānorāda **Vismaz**, **Ne vairāk kā** vai abi. Minimums nedrīkst pārsniegt maksimumu. Robežas ir iekļautas. Laikam līdz beigām vismaz viena un ne vairāk kā divas dienas nozīmē posmu no divām līdz vienai dienai pirms beigām.

## Nosaki atkārtošanos

| Izpilda | Nozīme |
|---|---|
| Katrā palaišanā, kamēr nosacījumi izpildās | Var darboties katrā ciklā. Tas ir noklusējums. |
| Tikai vienreiz | Vienreiz šī izaicinājuma scenārija progresā, līdz atiestatīšanai. |
| Vienreiz katras fāzes sākumā | Var atkārtoties pēc aiziešanas un atkārtotas ieiešanas fāzē. |
| Vienreiz dienā | Vienreiz kalendāra dienā lietotnes laika joslā. |

Vienreiz dienā nenozīmē ieplānotu izpildi pusnaktī. Nosacījumiem joprojām jāizpildās ciklā, kas patiešām darbojas.

Noteikums bez nosacījumiem vienmēr ir gatavs, ja atkārtošanās ierobežojums to atļauj. Tēriņu noteikumiem pievieno skaidrus nosacījumus un piemērotu atkārtošanos.

## Visi nosacījumu veidi

Veidotājā atver noteikumu un sadaļā **Kad izpildās visi šie nosacījumi** izmanto **Pievienot nosacījumu**. Jāizpildās visiem šeit uzskaitītajiem nosacījumiem. Iekšējai grupai izvēlies **Visi šie**, **Jebkurš no šiem** vai **Ne šis**.

**Salīdzinājums** piedāvā mazāk par, ne vairāk kā, vienāds, nav vienāds, vismaz un vairāk par. Tos rāda kā `<`, `<=`, `=`, `!=`, `>=` un `>`. Laukā **Vērtība** ievadi skaitli. Piemēram, Brīvās iesniegumu vietas ar `>` un vērtību 0 prasa vietu vēl vienam foto.

| Veidotāja nosacījums | Lauki un piemērs |
|---|---|
| Diennakts laiks | **No**, **Līdz** lietotnes laika joslā. 22:00–06:00 šķērso pusnakti. Laiki nedrīkst būt vienādi. |
| Laiks līdz beigām | Neobligāts minimālais un maksimālais ilgums. Maksimums `1d` izvēlas pēdējo dienu. |
| Laiks kopš sākuma | Neobligāts minimālais un maksimālais pagājušais ilgums. Minimums `3d` liek gaidīt trīs dienas. |
| Laiks šajā fāzē | Neobligāts ilguma minimums un maksimums kopš ieiešanas fāzē. Minimums `4m` dod četru minūšu gaidīšanu. |
| Pagājusī izaicinājuma daļa (%) | Minimums un maksimums 0–100 %. Minimums 75 izvēlas pēdējo ceturtdaļu. |
| Iesniegumu skaits | Salīdzina pašreizējo skaitu. Pirms iesniegšanas vari prasīt `< 3`. |
| Brīvās iesniegumu vietas | Salīdzina brīvās vietas. Pirms jauna foto prasi `> 0`. |
| Redzamība (%) | Salīdzina pašreizējo redzamību. Pirms uzpildes vari prasīt `< 50`. |
| Mana vieta izaicinājumā | Salīdzina vietu izaicinājumā. Mazāks pozitīvs skaitlis ir labāks. |
| Manas balsis izaicinājumā | Salīdzina kopējo balsu skaitu izaicinājumā. |
| Boost stāvoklis | Laukā **Jebkurš no** izvēlies vienu vai vairākus stāvokļus. |
| Turbo stāvoklis | Laukā **Jebkurš no** izvēlies vienu vai vairākus stāvokļus. |
| Mans atlikums | Izvēlies atslēgas, apmaiņas, uzpildes vai monētas un salīdzini atlikumu. Tas neaizstāj tēriņu pārbaudes. |
| Ir atcerēts foto | Norādi atmiņas vietu. Nosacījums ir patiess, ja tajā glabājas foto. Tas nepierāda dalību izaicinājumā. |
| Viens no maniem iesniegumiem | Izvēlies iesniegumu, mērījumu, salīdzinājumu un vērtību. Ātruma laukiem vari norādīt mērīšanas periodu. |
| Visi šie | Jāizpildās visiem iekšējiem nosacījumiem. |
| Jebkurš no šiem | Jāizpildās vismaz vienam iekšējam nosacījumam. |
| Ne šis | Apgriež viena iekšējā nosacījuma rezultātu. |

Sadaļā **Boost stāvoklis → Jebkurš no** izvēlies vienu vai vairākas redzamās iespējas: **Bloķēts**, **Nokavēts**, **Pieejams**, **Atbloķēts ar atslēgu**, **Izmantots** vai **Nav pieejams**. Jau esoša Boost izmantošanai izvēlies Pieejams un Atbloķēts ar atslēgu. Pats nosacījums atslēgu netērē.

Sadaļā **Turbo stāvoklis → Jebkurš no** izvēles ir **Var spēlēt bez maksas**, **Spēle notiek**, **Gaida laika atskaites beigas**, **Uzvarēts**, **Bloķēts** un **Izmantots**. Izvēlies Uzvarēts, ja nākamajai darbībai jāizmanto jau iegūts Turbo.

Iesnieguma mērījumi:

- **balsis**: foto saņemtās balsis;
- **vieta**: foto vieta;
- **balsis stundā**: izmērītais balsu pieaugums stundā;
- **ātrums salīdzinājumā ar citiem maniem iesniegumiem (×)**: ātrums dalīts ar pārējo izmērāmo iesniegumu vidējo vērtību sakārtotā ātrumu saraksta vidū; ja salīdzināmo skaits ir pāra skaitlis, izmanto abu vidējo ātrumu aritmētisko vidējo;
- **ir Boost**: vai foto ir Boost;
- **ir Turbo**: vai foto ir Turbo;
- **Boost darbojas tagad**: vai Boost pašlaik ir aktīvs.

Laukiem ir Boost, ir Turbo un Boost darbojas tagad izvēlies **jā** vai **nē** un salīdzini ar `=` vai `!=`. Pārējiem mērījumiem norādi skaitli. **Mērīšanas periods** attiecas tikai uz balsīm stundā un ātruma attiecību. Noklusējums ir viena stunda.

Ātruma mērījumiem vajag vismaz desmit minūšu vēsturi. Attiecībai vajag arī citu izmērāmu iesniegumu. Trūkstošu mērījumu neuzskata par nulli tikai tāpēc, lai nosacījums izpildītos.

Piemēram, ātruma attiecība `>= 2` nozīmē vismaz divreiz lielāku ātrumu par salīdzinājuma ātrumu. Tā nav beigu vietas prognoze.

## Visi iesniegumu atlasītāji

Iesnieguma nosacījumā vai darbībā atver **Kurš iesniegums** un izvēlies, kā atrast iesniegto foto. Tas izvēlas mērķi izaicinājumā, nevis foto no bibliotēkas.

| Atlasītājs | Lauki |
|---|---|
| Iesniegums vietā | **Vieta** 1–4. Vērtība 0 jeb pēdējā izvēlas pēdējo iesniegumu. |
| Visvairāk balsu | Iesniegums ar visvairāk balsīm. |
| Vismazāk balsu | Iesniegums ar vismazāk balsīm. |
| Labākā vieta | Labāk ierindotais iesniegums. |
| Sliktākā vieta | Sliktāk ierindotais iesniegums. |
| Ar Boost | Iesniegums ar Boost. |
| Ar Turbo | Iesniegums ar Turbo. |
| Atcerētais foto | **Atmiņas vieta**, kuras foto pašlaik jābūt iesniegtam. |
| Ātrākais (balsis stundā) | Neobligāts mērīšanas periods, pēc noklusējuma viena stunda. |

Salīdzinošās izvēles un Ātrākais piedāvā **Izlaist iesniegumus ar Boost vai Turbo; Guru izvēlēto foto nekad neapmaina**. Pēc noklusējuma tas ir izslēgts. Ieslēgts tas izlaiž foto ar Boost vai Turbo. Apmaiņā tas atsakās no atlasīta Guru izvēlēta foto, nevis izvēlas citu. Izvēlēm Iesniegums vietā un Atcerētais foto šī slēdža nav, tādēļ nepaļaujies uz Guru izvēlētu mērķu aizsardzību tajās.

Ja vairākiem iesniegumiem atlases rezultāts ir vienāds, atlasītājs izvēlas pirmo sarakstā. Labākās un sliktākās vietas atlase izlaiž iesniegumus bez pozitīvas vietas. Ja pārējie izmērāmie iesniegumi negūst balsis, bet izvēlētais foto tās gūst, tā ātruma attiecība pārsniedz jebkuru galīgu robežu. Ja negūst balsis arī izvēlētais foto, attiecība ir 0.

Atlasītājs var neko neatrast. Trūkstoša atcerētā foto vietā netiek patvaļīgi izvēlēts cits iesniegums.

## Visas darbības un to lauki

Veidotājā atver noteikumu un sadaļā **Tad dari** izmanto **Pievienot darbību**. Izvēlies darbību un aizpildi tālāk aprakstītos redzamos laukus. **Foto** un **Ielikt vietā** ļauj izvēlēties **Vislabāk atbilstošais foto** vai **Atcerētais foto**. Atcerētajam foto norādi **Atmiņas vietu**.

| Darbība | Ko norādīt un ko tā dara |
|---|---|
| Iesniegt foto (jauns iesniegums) | **Foto**: vislabāk atbilstošais vai atcerētais. Neobligāti **Atcerēties kā** saglabā iesniegtā foto identitāti. Vajag brīvu vietu. |
| Apmainīt iesniegumu | **Kurš iesniegums**, **Ielikt vietā** labāko vai atcerēto foto. Neobligāti atceras izņemto un ielikto foto. Tērē apmaiņu. |
| Izmantot Boost iesniegumam | **Kurš iesniegums** saņem pieejamo Boost. Atslēgu neizmanto. |
| Izmantot Turbo iesniegumam | **Kurš iesniegums** saņem iegūto Turbo. Iegūšanas spēli nespēlē. |
| Atbloķēt Boost ar atslēgu | Papildu lauku nav. Tērē atslēgu, ja tas atļauts. |
| Uzpildīt redzamību (tērē uzpildi) | Papildu lauku nav. Tērē uzpildi redzamībai. Foto neiesniedz. |
| Balsot līdz redzamībai | **Līdz redzamībai (%)**, vesels skaitlis 1–100. Ja balsošana nav pieejama, tā var beigties agrāk. |
| Atcerēties iesnieguma foto | **Atmiņas vieta** un **Kurš iesniegums**. Saglabā foto identitāti. |
| Aizmirst atcerēto foto | Notīra norādīto **Atmiņas vietu**. Foto no izaicinājuma neizņem. |
| Pāriet uz fāzi | Izvēlies esošu **Fāzi**. Tās uzstādījumi sāk darboties pēc visa noteikuma pabeigšanas. |
| Sūtīt man paziņojumu | Netukša **Ziņa** līdz 120 rakstzīmēm. Rādīšana atkarīga no platformas un paziņojumu uzstādījumiem. |

Darbību pāriet uz fāzi novieto pēdējo. Fāze mainās tikai pēc visa noteikuma pabeigšanas. Ja vēlāka darbība pārtrauc noteikumu, atsākšana neatjauno agrāko gaidāmo fāzes maiņu.

Scenārija darbības, kas norāda atcerētu foto, izmanto šo foto tieši. Uzstādījums **Iesniegt tikai izvēlētos foto** šo izvēli neierobežo.

Atmiņa glabā identitāti, nevis foto kopiju vai rezervāciju. Foto vēlāk var kļūt nederīgs. Plānā izmantotai atmiņas vietai kaut kur tajā pašā plānā jābūt darbībai, kas tajā ieraksta.

Apmaiņa nepārnes balsis, Boost, Turbo vai Guru izvēli uz ienākošo foto. Tie paliek pie sākotnējā foto.

Darbību secību maini ar **Uz augšu** un **Uz leju**. Piemēram, vispirms atceries vai apmaini foto un tikai pēc tam mēģini darboties ar iegūto mērķi.

## Tēriņu limiti un parastā automatizācija

**Tēriņu limiti** ļauj atsevišķi norādīt apmaiņas, atslēgas un uzpildes. Tukšs lauks nozīmē, ka scenārijam sava limita nav. Katrs pieņem veselu skaitli 0–100 000. Nulle neatļauj nevienu attiecīgās valūtas tēriņu.

Limiti attiecas uz šī izaicinājuma scenārija progresu. Tie nav visa konta budžeti. Atiestatīšana sāk skaitīšanu no jauna. Darbojas arī kopējās valūtu rezerves.

Boost un Turbo izmanto izaicinājuma iespējas, bet tiem nav atsevišķu šo valūtu limitu lauku. Importa priekšskatījumā apskati katru Boost, Turbo, apmaiņas, atslēgas un uzpildes darbību.

Automātiskā Boost izslēgšana aptur parasto automātisko Boost. Tā neatceļ skaidri norādītu scenārija Boost darbību. Arī parastā automatizācijas slēdža ieslēgšana pati neizveido scenārija darbību: vajag gatavu noteikumu.

## Piemērs: rīta iesniegumi un Boost pēdējā dienā

Piemērs paredzēts jau pievienotam vairāku dienu izaicinājumam ar līdz četrām foto vietām. Tas netērē atslēgas, apmaiņas vai uzpildes.

1. Atver **Uzstādījumi → Scenāriji → Jauns scenārijs → Veidotājs** un nosauc plānu “Rīta iesniegumi”.
2. Ar **Pievienot fāzi** izveido “Sakums”, “Finals” un “Gatavs”. Laukā **Sākas fāzē** izvēlies Sakums.
3. **Tēriņu limitos** apmaiņām, atslēgām un uzpildēm norādi 0.
4. Katrā fāzē sadaļā **Uzstādījumi šajā fāzē** izslēdz **Automātiski iesniegt trūkstošos foto**, **Automātiski izmantot Boost**, **Automātiski izmantot Turbo**, **Automātiski izmantot atslēgu**, **Automātiski apmainīt foto** un **Automātiski izmantot uzpildi**. **Ārkārtas iesniegšanu** uzstādi uz 0.
5. Fāzē Sakums nospied **Pievienot noteikumu**. Nosauc to “Pēdējā diena” un laukā **Izpilda** izvēlies **Tikai vienreiz**.
6. Pievieno **Laiks līdz beigām**, laukā **Ne vairāk kā** norādot `1d`. Pievieno **Pāriet uz fāzi** un izvēlies Finals.
7. Kā otro pievieno “Rīta foto” ar **Izpilda → Vienreiz dienā**.
8. Pievieno **Diennakts laiks** no 07:00 līdz 09:00, **Laiks līdz beigām** ne vairāk kā `5d` un **Brīvās iesniegumu vietas** ar salīdzinājumu `>` un vērtību 0.
9. Pievieno **Iesniegt foto (jauns iesniegums)** un izvēlies **Vislabāk atbilstošais foto**.
10. Fāzē Finals pievieno vienreizēju noteikumu ar **Boost stāvoklis → Jebkurš no → Pieejams** un **Atbloķēts ar atslēgu**.
11. Pievieno **Izmantot Boost iesniegumam**, atlasot **Labākā vieta**, un pēc tā **Pāriet uz fāzi → Gatavs**.
12. Simulē izaicinājumam, nospied **Saglabāt scenāriju**, tad piešķir to izaicinājuma zobrata uzstādījumos un nospied **Saglabāt**.

Pēdējās dienas pāreja ir virs rīta noteikuma, tādēļ tā saņem priekšroku, ja gatavi abi. Izpildītājs tajā pašā ciklā var pārbaudīt arī jaunās fāzes noteikumu.

Atslēga netiek tērēta, lai radītu pieejamu Boost. Ja tas nekļūst pieejams, noteikums gaida. Parastā balsošana seko mantotajiem balsošanas uzstādījumiem. Kopējās misiju iespējas joprojām var mainīt parasto darbību.

Plāns negarantē Boost pēdējā dienā. Var trūkt derīga mērķa, lietotne var būt bezsaistē vai Boost var nebūt pieejams.

## Piemērs: atceries foto un vēlāk atgriez to

Piemērs rāda atmiņu un divas apmaiņas, kas tērē resursus. Tas nav solījums par priekšrocību sacensībā.

1. Atver **Uzstādījumi → Scenāriji → Jauns scenārijs → Veidotājs** un nosauc plānu “Atcerēties un atgriezt”. Izveido fāzes “Atlase”, “Gaidisana” un “Gatavs”, sākot fāzē Atlase.
2. Scenārija apmaiņu limitu uzstādi uz 2, atslēgu un uzpilžu limitus uz 0.
3. Visās fāzēs izslēdz **Automātiski iesniegt trūkstošos foto**, **Automātiski apmainīt foto**, **Automātiski izmantot Boost** un **Automātiski izmantot Turbo**. **Ārkārtas iesniegšanu** uzstādi uz 0.
4. Fāzē Atlase pievieno noteikumu ar **Izpilda → Tikai vienreiz**.
5. Pievieno **Laiks kopš sākuma** vismaz `3d`, **Laiks līdz beigām** vismaz `1d` un **Mans atlikums** ar valūtu apmaiņas, salīdzinājumu `>=` un vērtību 3.
6. Pievieno **Apmainīt iesniegumu**. Laukā **Kurš iesniegums** izvēlies **Visvairāk balsu** un ieslēdz iesniegumu ar Boost vai Turbo izlaišanu.
7. Laukā **Ielikt vietā** izvēlies **Vislabāk atbilstošais foto**. Laukā **Izņemto foto atcerēties kā** ieraksti “Paturets”, bet **Ielikto foto atcerēties kā** ieraksti “Aizvietotajs”.
8. Kā pēdējo darbību pievieno **Pāriet uz fāzi → Gaidisana**.
9. Fāzē Gaidisana pievieno vienreizēju noteikumu ar **Laiks līdz beigām** ne vairāk kā `1d` un **Ir atcerēts foto** atmiņas vietā Paturets.
10. Pievieno **Apmainīt iesniegumu**. Izvēlies **Atcerētais foto**, atmiņas vieta Aizvietotajs. Laukā **Ielikt vietā** izvēlies **Atcerētais foto**, atmiņas vieta Paturets.
11. Pēdējo pievieno **Pāriet uz fāzi → Gatavs**.
12. Sadaļā **Uzstādījumi → Pamata → Atslēgas, apmaiņas un uzpildes → Paturēt vismaz (apmaiņas)** norādi 1 un saglabā. Pirms scenārija saglabāšanas un piešķiršanas simulē to.

Sākuma atlikums trīs ļauj veikt divas apmaiņas un paturēt vienu. Citi tēriņi līdz otrajai darbībai var mainīt atlikumu. Arī atcerētais sākotnējais foto var kļūt nepieejams. Tādēļ atgriešana nav garantēta.

Pirmās apmaiņas atmiņas atšķir izņemto foto no pagaidu aizvietotāja. Vien ar atmiņas esamības pārbaudi nepietiek, lai pierādītu to pašreizējo izmantojamību.

## Veidnes, imports un eksports

Atver **Uzstādījumi → Scenāriji → Sākt no šablona…**, izvēlies piemēru un nospied **Pievienot kopiju**. Šablonu nosaukumi sarakstā ir angļu valodā:

- **Exhibition double-dip**: vairāku fāžu izstādes piemērs ar atcerētiem foto;
- **Evening boost before the last day**: Boost vakara logā pirms pēdējās dienas;
- **Morning swap of the weakest entry**: vājāka foto ikrīta apmaiņa pēc trim dienām;
- **Turbo in the top 10**: iegūta Turbo izmantošana pēc iekļūšanas pirmajā desmitniekā.

Veidnes ir rediģējami piemēri. Tās nedarbojas, līdz ir nokopētas, saglabātas un piešķirtas.

Lai izmantotu kopīgotu plānu, atver **Uzstādījumi → Scenāriji → Importēt…**. Ielīmē saņemto plānu tālāk redzamajā lielajā laukā. Nospied **Pārbaudīt**, apskati fāzes, tēriņu darbības un limitus, tad nospied **Importēt**. Ja aizstāj saglabātu plānu, pirms apstiprināšanas pārbaudi šo izvēli. Tukšus, pārāk lielus vai nederīgus plānus nepieņem.

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/scenario-import.png)

Saglabāta plāna kopīgošanai nospied tā pogu **Eksportēt**. Nokopē parādīto tekstu un beigās izmanto **Paslēpt**. Šis skats rāda tekstu, nevis automātiski saglabā failu. Kontam piederīgie izvēlētie foto netiek iekļauti. Izlasi šo paziņojumu un pēc importa sagatavo savus foto. Nekad nekopīgo akreditācijas datus, savienošanas saites vai privātus konta datus kopā ar plānu.

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/scenario-library.png)

Pārdēvēšana maina saglabāto nosaukumu. Dzēšana noņem scenāriju. Ja izaicinājums atsaucas uz trūkstošu scenāriju, lietotne tā vietā neizdomā citu plānu.

## Priekšskatījums, kļūmes un atiestatīšana

![Lietotnes ekrāns testa režīmā](https://raw.githubusercontent.com/wiki/isthisgitlab/gurushots-auto-vote/images/lv/scenario-simulation.png)

Simulācija pieņem nesaglabātus veidotāja labojumus un veido laika gaitu līdz beigām. Tā pieņem, ka darbības izdodas un balsis un vietas paliek pašlaik nolasītās. Tā netērē resursus un neprognozē nākotnes balsis, atbilstību, tīkla atbildes vai reālu izdošanos.

Lietotne pārbauda pašreizējos izaicinājuma datus foto iesniegšanai, apmaiņai, Boost un Turbo izmantošanai un valūtas tēriņiem. Tā nepārbauda noteikuma sākotnējos nosacījumus pirms katras darbības. Pēc pārtraukuma noteikums turpinās no nepabeigtās darbības. Tas var turpināties arī pēc sākotnējā laika loga beigām.

Ja pirmā darbība nav iespējama, noteikums apstājas. Vēlākā ciklā lietotne var pārbaudīt tā nosacījumus vēlreiz. Ja agrāka darbība jau ir pabeigta, lietotne var izlaist neiespējamo darbību un turpināt noteikumu. Piemēram, pēc foto atcerēšanās neizdevusies Boost mērķa atlase var netraucēt pārejai uz citu fāzi. Pieprasījuma kļūme vai nenolasāmi dati aptur noteikumu, lai to turpinātu vēlāk.

Pirms apmaiņas, atslēgas vai uzpildes tēriņa lietotne saglabā gaidāmās darbības ierakstu. Ja tā nevar saglabāt ierakstu, tā netērē. Nezināmu tēriņu tā ieskaita scenārija limitā un vēlāk pārbauda izaicinājumu, nevis atkārto tēriņu. Ja dati joprojām nav nolasāmi, pārbaude gaida. Ja nolasāmi dati neapstiprina tēriņu, noteikums beidzas bez atlikušajām darbībām. Ar izvēli **Katrā palaišanā, kamēr nosacījumi izpildās** noteikums tad gaida atkārtotu ieiešanu fāzē vai progresa atiestatīšanu. Citi atkārtošanās režīmi saglabā savus ierobežojumus.

Ja progress ir bojāts vai noņemta aktīvā fāze vai nepabeigtais noteikums, scenārijs apstājas, nevis sākas no jauna. Izlabo plānu vai apskati atiestatīšanas brīdinājumu. Ja atiestatīšanas stāvokli nevar saglabāt, atiestatīšana nav notikusi.

Scenārija atiestatīšana notīra progresu un tēriņu skaitītājus. Pabeigtie noteikumi var kļūt gatavi vēlreiz. Var atkārtoties arī tēriņš ar neskaidru iznākumu. Visu izaicinājumu atiestatīšana skar visus to plānus.

Parastā Android būvē scenārijus izpilda fona pakalpojums. Neizdevusies progresa ielāde lietotnes logā nepierāda bojājumu. Pirms atiestatīšanas atver lietotni no jauna vai ļauj atkārtot ielādi. Ja pakalpojums nevar nolasīt progresu, tas aptur plānus un mēģina vēlākos ciklos.

## Pārbaudi vai atiestati kartītē

Atver izaicinājuma kartīti un apskati scenārija rindu. Atver kartītes detaļas, lai izlasītu fāzi, pēdējo problēmu un pieejamās atkopšanas darbības.

1. Pirms plāna maiņas izlasi problēmas aprakstu.
2. Saglabātā plāna labošanai atver **Uzstādījumi → Scenāriji**, atrodi to un nospied **Rediģēt**. Labojumu saglabā ar **Saglabāt scenāriju**.
3. Ja šī izaicinājuma progress nav nolasāms vai noteikums apturēts pēc tēriņa ar nezināmu rezultātu, izmanto **Atiestatīt scenāriju…**, ja poga tiek piedāvāta.
4. Ja nav nolasāma visa progresa krātuve, kartīte tās vietā piedāvā **Atiestatīt visu izaicinājumu progresu…**. Tā notīra visu izaicinājumu progresu.
5. Pirms apstiprini ar **Atiestatīt**, izlasi brīdinājumu par atkārtotiem tēriņiem.

Parastam vai pabeigtam plānam nav vispārīgas progresa atiestatīšanas pogas. Ja trūkst scenārija, fāzes vai nepabeigtā noteikuma, tas pats par sevi nedod piekļuvi atiestatīšanas pogai. Īslaicīga Android progresa ielādes kļūme nepiedāvā atiestatīšanu.

Atiestatīšana nav atmaksa vai darbības atsaukšana. Tā var atkal atļaut pabeigtus noteikumus un neskaidrus tēriņus. Ja lietotne ziņo, ka atiestatīšanu nevarēja saglabāt, nekas nav atiestatīts. Īslaicīgas Android progresa nolasīšanas kļūmes gadījumā ļauj nolasīt vēlreiz vai atver lietotni no jauna, pirms lem par atiestatīšanu.

## Saistītās lapas

[Izaicinājumu noteikumi un profili](LV-Challenge-Rules-and-Profiles) · [Valūtu darbības](LV-Currency-Actions) · [Foto izvēle un iesniegšana](LV-Photos-and-Submission)
