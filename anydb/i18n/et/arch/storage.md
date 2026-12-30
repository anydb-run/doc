# Objektide salvestuskiht

Objektide salvestuskiht on kogu süsteemi püsiv salvestusalus, mis kasutab peer-to-peer sõlmade arhitektuuri, suudab luua konsensust ilma väliste teenusteta, salvestab andmeid paranduskoodide ja hierarhilise läbipaistva kompressiooni abil ning toetab võrgus peatusteta soojas skaleerimist.

## S3 protokoli toetus

- Standardne liides toimib kohe:

  Välisseikadelt on natiivne S3 protokoli toetus, mis toetab signatuuripõhist autentimist, jagatud üleslaadimist, versioonihaldust, serveripoolset krüptimist, juurdepääsustrateegiaid, üle päritolu seadistust ning elutsükli automaatset aegumise puhastamist.

  Olemasolevad S3 kliendid ja tööriistad erinevates programmeerimiskeeltes ühenevad otse ilma muudatusteta.

- Suurte ja väikeste objektide integreeritud optimeerimine:

  Väikesed objektid pakitakse automaatselt kokku enne kirjutamist, et vältida indeksi läbisöömist hulkade väikeste failide tõttu; suured objektid kasutavad vooltöötlust lugemiseks ja kirjutamiseks, ilma et kogu fail mälupuhterisse laimata.

  Salvestusanumate ja objektide metaandmete jaoks taaskasutatakse hajutatud võtete-ja-väärtuste kihti, tegeliku andmeplaatide andmed suunatakse otse objektide salvestuskihti.

## Paranduskoodide salvestus

- Paindlik seadistamine klastrisuuruse järgi:

  Paranduskood jagab andmed `K` andmeplaadiks ning arvutab `M` kontrollplaadi, kokku `K+M` plaati, mis hajutatakse erinevatele sõlmadele või kõvatelgedele.

  Olgu kahjustatud andmeplaadid või kontrollplaadid, kui samaaegselt kahjustada ei ületa `M` plaati, saab algset andmet täielikult taastada mistahes `K` ülejäänud plaadi põhjal.

  Näiteks `2+1` (kokku 3 plaati) puhul taastab ükski kahjustatud plaat 2 ülejäänud plaadi põhjal; `4+2` (kokku 6 plaati) puhul taastub andmed ka siis, kui kahjustada samaaegselt 2 plaati.

  Ühe sõlme puhul on vaikimisi otsekirjutamine (`1+0`) ilma lisareduundantsuseta.

  Mida rohkem sõlmi klastris, seda rohkemale andmeplaadile saab kontrollplaate jaotada ja seda väiksemaks jääb üksuse efektiivne salvestuskulu.

  3-sõlmeline väike klaster toetab `2+1` konfiguratsiooni, mis vajab vaid 1,5 korda suuremat mahtuvust ning säästab kolme kope võrral 50% kõvatelget; 6 või enam plaatidega saab kasutada `4+2`, samas 1,5-kordse mahtuvusega taludes kahe plaadi samaaegset häbitamist; 10 või enam plaatidega suur klaster toetab `8+2` või `16+4`, vajates vaid 1,25 korda suuremat mahtuvust ning säästes kolme kope eest 58% või enam kõvatelget.

- Aeglaste plaatide ohutamine ja paralleelne lugemine:

  Süsteem jälgib reaalaegses iga kõvatelge tervist ning valetab aeglase või riknele plaadi automaatselt üle.

  Lugemisel võetakse mitmelt plaadilt paralleelselt andmed ning kui `K` plaati on kogunenud, taastatakse täielik andmed kohe, ilma et ükski aeglane plaat aeglustaks üldist vastusaja.

- Taustservi iseenda parandamine ja automaatne välvamine:

  Taustservis toimu korrapärased ülevaatused parandavad kahjustatud või puuduvate andmeplaatide.

  Kui tuvastatakse, et elus lugemiskirjutus on koormatud, vähendab iseenda parandamine automaatselt kiirust ning ei võta äri liini.

## Hierariline läbipaistev kompressioon

- Kuum ja külm andmete klasside kompressioon:

  Põhikiht integreerib puhtalt Rustis rakendatud `mzstd` (Zstandard) ja LZ4.

  Kuum andmed kasutavad kiire kompressiooni, säilitades madalat latentsust; soe ja külm andmed kasutavad kõrge kompressioonisuhtega `mzstd` ning toetavad jagatud sõnastikku; andmebaaside salvestuste, JSON, logide ja teksti puhul saab tavaliselt säästa veel 50% kuni 75% ruumi.

- Kompressioneeritavate andmete automaatne ohutamine:

  Süsteem tuvastab automaatselt juba kompressioonitud formaadid (JPEG, PNG, WebP, MP4, GZIP jne) ning krüpteeritud kõrge entropa andmed; kompressioneerimatu andmed salvestatakse otse algse kujul, ilma CPU raiskamata. Kui kompressiooniga kasu on minimaalne, salvestatakse algne andmed automaatselt.

- Kordne kulusiudendus:

  Paranduskoodide ja läbipaistva kompressiooni koosmõjul saab võrreldes traditsioonilise kompressioonimata kolme kope lahendusega tavapäraste teksti ja struktureeritud andmete kõvatelgemaa kasutust tavaliselt vähendada neljandiku kuni kaheksandiku võrra.

## Võrgus soojas skaleerimine ja elegantne väljalülitamine

- Uue pooli võrgus uuendamine (nt `2+1` → `8+2`):

  Olemasoleva salvestuspooli `K+M` plaadistus on lukustatud; skaleerimiseks ei pea vanaid plaate tühistama ega andmeid ümberarvutama.

  Pärast klastris väikesemalt suuremal skaalale laienemist piisab, kui uued masinad korrigeerida ruumisäästla suhtega (nt `8+2`) uueks pooliks. Süsteem esiteebib kõigi uute sõlmade olevust võrgus, plaatide arvu sobivust ning aadresside mittetumbe, seejärel saab aatomiliselt võrgus seata, kogu aeg peatusteta.

  Iga sõlm jälgib taustservis pidevalt klastris topoloogia muutusi; sõlme lisamisel, eemaldamisel või aadressi muudamisel värskendatakse ühendusi automaatselt soojalt, ilma teenust uuesti käimata.

- Kaalude järgi uute andmete suunamine:

  Iga pooli kirjutuskaalu saab sõltumatult seada. Uue pooli käivitamisel kaalu suurendamine suunab uued andmed automaatselt ruumisäästla uuele poolile, vanad andmed jäävad algse pooli ja lugemine toimub tavapäraselt.

- Kiirusega piiratud tühistamine ja vanade poolide ohutu väljalülitamine:

  Vanade `2+1` poolide või vanade masinate väljalülitamiseks määratakse vanale pooli kaalule väärtus 0, sisestades tühistamise oleku.

  Taustservis liigutatakse aeglane andmed uuele pooli kiirusega piiratud, toetades katkestuse jätkamist ja sisu kontrollimist; indeksi ümberlülitamisel kustutatakse vana andmed. Parallelne kirjutamine ohutatakse automaatselt; pärast tühistamist saab vana pooli ohutult välja lülitada või vana masina taasta.

## Konsensuse protokoll ja kooskõlaruteerimine

- QuePaxa tunnistaja konsensus:

  Põhineb arendatud [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) alusel, mis haldab klastris liikmesust, plaatide jaotust ning peamis-paigalduse vahetust, ilma sõltumata eraldise metaandmete klastrist.

  Normaalsetes tingimustes piisab ühe võrgus ringi kinnitamiseks; võrgus nihestuse või sõlme rikke korral lülitatakse automaatselt konvergent, vältides aju lõhkumist (split-brain).

- MementoHash kooskõlaruteerimine:

  Põhineb [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) alusel, mis kaardistab plaadid ühtlaselt kõigile sõlmadele, ilma raskete virtuaalsõlmte ringi hooldamata.

  Sõlme lisamisel või eemaldamisel liigutatakse vaid mõjutatud väike andmeosa, vältides skaleerimisest tingitud andmete ülekandumist kogu võrgus.

## Kohalik kausta ja Linux toore kõvatelge otsekirjutamine

Arendus ja kerge deploy loevad ja kirjutavad otse kohalikku kausta, kohe kasutuskõlblik.

Linuxi tootmisklaster suudab otse üle võtta toored kõvateljed, mööda minnes failisüsteemist ning vähendades lisakoormust.

## Järgmine samm

- [Relatsioonide andmebaasi kiht](./db.md): hajutatud võtete-ja-väärtuste mootor, kaksik taseme puhverdamine ja PostgreSQL ühilduv rakendus, mis ehitatakse objektide salvestuse peale.
- [Objektide salvestuse käivitamine ja rakendus](../storage/provision.md): salvestuspoolide ja juurdepääsuvõtmete seadistamine.
- [Lugemiskirjutamine ja kliendi ühendumine](../storage/usage.md): objektide lugemine ja kirjutamine AWS CLI ja SDK kaudu.
- [Võrgus skaleerimine ja operatsioonide haldus](../storage/ops.md): esiteebamine, uue pooli ühendamine, kaalude järgi suunamine ja vanade poolide tühistamine.
- [Konfiguratsiooni faili viide](../deploy/config.md): `obj.nt` ja `s3.nt` täielikud konfiguratsiooni parameetrite kirjeldused.
