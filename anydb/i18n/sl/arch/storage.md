# Plasta za shranjevanje objektov

Plasta za shranjevanje objektov je trajnostna podlaga celotnega sistema. Uporablja zasnovo enakopravnih vozlišč, za vzpostavljanje konsenza ne potrebuje zunanjih storitev, podatke shranjuje s kodo za odpravo izgub in hierarhičnim prosojnim stiskanjem ter omogoča vmesno širjenje v živo brez prekinitve delovanja.

## Združljivost s protokolom S3

- Standardni vmesnik je takoj pripravljen za uporabo:

  Zunanje je vgrajeno združljiv s protokolom S3, podpira preverjanje pristopov z znaki, nalaganje v kosih, upravljanje različic, kriptiranje na strežniku, politike dostopa, medizvorske nastavitve in samodejno izčrpavanje ob poteku življenjskega cikla.

  Obstoječi S3 stranski programi in orodja za različne jezike se lahko neposredno povežejo brez kakršnihkoli sprememb.

- Optimizacija majhnih in velikih objektov:

  Majhni objekti se pred zapisom samodejno združijo v pakete, kar prepreči preobremenitev indeksa s preveč majhnimi datotekami; veliki objekti uporabljajo točkovni zapis in branje, pri čemer celotna datoteka ni predpomnjena v pomnilniku.

  Meta podutki shranilnic in objektov se ponovno uporabljajo iz distribuirane plasti tipa ključ-vrednost, dejstveni podatkovni bloki pa se neposredno zapišejo v sloj za shranjevanje objektov.

## Shranjevanje s kodo za odpravo izgub

- Gibka nastavitev glede na velikost skupine:

  Koda za odpravo izgub razdeli podatke na `K` podatkovnih blokov, izračuna še `M` preverjalnih blokov, skupaj `K+M` fragmentov, ki se shranijo razporejeno po različnih vozliščih ali diskih.

  Ne glede na to, ali so poškodovani podatkovni ali preverjalni bloki, dokler hkrati ne pade več kot `M` fragmentov, iz poljubnih preostalih `K` fragmentov lahko v celoti rekonstruiramo izvirne podatke.

  Na primer `2+1` skupaj 3 fragmenti, če pokvari katerikoli 1 fragment, ostalih 2 omogočita popolno obnovo; `4+2` skupaj 6 fragmentov, če hkrati pokvarita poljubna 2 fragmenta, je obnova prav tako popolna.

  Na enojnem vozlišču je privzeto neposredno zapisovanje (`1+0`), brez dodatne redundance.

  Več kot ima skupina vozlišč, lažje se preverjalni bloki razporedijo po več podatkovnih blokih, kar zniža strošek na enoto učinkovitega shrambenega prostora.

  Majhna skupina 3 vozlišč lahko uporabi `2+1`, kar zahteva le 1,5-kratni prostor in prihrani 50 % diskov glede na tri kopije; od 6 diskov naprej je mogoče nastaviti `4+2`, ki pri enakem 1,5-kratnem prostoru prenese hkratno odpoved dveh diskov; velike skupine z 10 in več diski lahko uporabijo `8+2` ali `16+4`, kar zahteva le 1,25-kratni prostor in prihrani 58 % ali več diskov glede na tri kopije.

- Pregledovanje počasnih diskov in sočasno branje:

  Sistem v realnem času spremlja stanje vsakega diska in ob zaznavi počasnega ali okvarjenega diska samodejno preskoči.

  Ob branju podatki hkrati potekajo z večih diskov; ko se zbere `K` fragmentov, se celotni podatki takoj sestavijo, tako da en sam počasni disk ne upočasni celotnega odziva.

- Ozadja samopoprava in samodejno odstopanje:

  V ozadju se redno izvajajo pregledi, ki popravijo poškodovane ali manjkajoče podatkovne fragmente.

  Kadar zazna povišano obremenitev zapisa in branja v živo, samopoprava samodejno zmanjša hitrost in popusti prioriteto, da ne iztegne pasovne širine poslovnih postopkov.

## Hierarhično prosojno stiskanje

- Stiskanje glede na toplotnost podatkov:

  Podlagi sta združena čista implementacija `mzstd` (Zstandard) v jeziku Rust in LZ4.

  Vroči podatki uporabljajo hitro stiskanje z nizko zakasnitvijo, topli in hladni podatki pa višjo stopnjo stiskanja z `mzstd` s skupnim slovarjem; za običajne podatke, kot so zbirke podatkov, JSON, dnevniški zapisi in besedila, je mogoče običajno dodatno prihraniti 50 do 75 % prostora.

- Samodejno preskočiti nestišljive podatke:

  Samodejno prepozna že stisnjene formate, kot so JPEG, PNG, WebP, MP4, GZIP, ter kriptirane podatke z visoko entropijo; če stiskanje ni mogoče, se podatki shranijo nespremenjeni, brez porabe procesorske moči; tudi pri zelo majhnem prihranku stiskanja se samodejno shrani izvirna vsebina.

- Kumulativno znižanje stroškov:

  Koda za odpravo izgub skupaj s prosojnim stiskanjem lahko pri pogostih besedilih in strukturiranih podatkih prostor na diskih zmanjša na četrtino do osmino v primerjavi s tradicionalno nestiskano rešitvijo s tremi kopijami.

## Vmesno širjenje v živo in elegantno izklop

- Vmesna nadgradnja novega bazena (npr. `2+1` v `8+2`):

  K+M na obstoječih diskih v bazenu shrambe ostane zaklenjen; širjenje ne zahteva ponovnega izračuna podatkov na starih diskih.

  Po širitvi skupine iz manjše konfiguracije zadostuje, da nove stroje uredite v nov bazen po širšem razmerju z manjšo porabo prostora (npr. `8+2`); sistem pred aktivacijo preveri, da so vsa nova vozlišča v živo, da se število diskov ujema in da ni konfliktov naslovov, nato pa sproži atomske aktivacije brez prekinitve delovanja.

  Vsako vozlišče v ozadju nenehno spremlja spremembe topologije skupine; ob dodajanju, odstranjevanju ali zamenjavi naslova vozlišča se povezave samodejno osvežijo v živo, brez ponovnega zagona storitve.

- Usmerjanje toka novih podatkov glede na uteži:

  Utež za zapisovanje se lahko ločeno nastavi za vsak bazen. Ko se nov bazen aktivira, se njegova utež poveča, novi podatki pa samodejno tečejo v nov, bolj prihranečen bazen; stari podatki ostanejo v prvotnem bazenu in se nadaljuje običajno branje.

- Izpraznitev s omejitvijo hitrosti in varno upokojitev starih bazenov:

  Kadar je treba upokojiti star bazen `2+1` ali izločiti stare stroje, nastavite utež starega bazena na 0, s čimer vstopi v stanje izpraznitve.

  V ozadju se stari podatki s omejitvijo hitrosti selijo v nov bazen, s podporo za nadaljevanje prekinitve in preverjanjem vsebine; po preklopu indeksa se stari podatki izbrišejo. Ob sočasnem zapisovanju se selitev samodejno umakne; ko je praznjenje končano, se stari bazen varno upokoji ali pa se stari stroji ponovno izkoristijo.

## Konsens protokol in usklajeno usmerjanje

- QuePaxa konsenz z opazovalci:

  Na podlagi lastnorazvijane [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) upravlja članstvo skupine, pripadnost kosov in preklap med primarnim in pomožnim vozliščem, brez odvisnosti od ločene skupine meta podatkov.

  V normalnih pogojih en mrežni krog zadošča za potrditev oddaje; ob motnjah v omrežju ali okvarami vozlišča se samodejno izvede preklap s konvergenco, da se prepreči razcepitev.

- MementoHash usklajeno usmerjanje:

  Na podlagi [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) so kosi enakomerno razporejeni med vozlišča, brez potrebe po vzdrževanju obtežnega obroča virtualnih vozlišč.

  Ob dodajanju ali izklapljanju vozlišča se preusadi le tisti majhen delež podatkov, ki je prizadeto, da se prepreči, da bi širitev sprožila masovno selitev podatkov po celotni skupini.

## Lokalne mape in neposreden zapis na siro disk pod Linuxom

Razvojna in lahka razporejanja neposredno uporabljajo lokalne mape, takoj pripravljene za uporabo.

Produkcijske skupine v Linuxu lahko neposredno prevzamejo siroke diske in s tem zaobidejo datotečni sistem ter zmanjšajo dodatne obremenitve.

## Naslednji koraki

- [Razvedbena plast](./db.md): Spoznajte distribuirani inženir tipa ključ-vrednost, zgrajen na plasti za shranjevanje objektov, z dvostopenjskim predpomnilom in združljivo implementacijo za PostgreSQL.
- [Aktivacija in namestitev objektne shrambe](../storage/provision.md): Nastavitev bazenov shrambe in dostopnih ključev.
- [Branje, zapis in povezovanje stranskih programov](../storage/usage.md): Uporaba AWS CLI in SDK za branje in zapisovanje objektov.
- [Vmesno širjenje in upravljanje](../storage/ops.md): Predhodna preverjanja, priključitev novih bazenov, usmerjanje z utežmi in izpraznitev starih bazenov.
- [Referenca konfiguracijskih datotek](../deploy/config.md): Celotna dokumentacija konfiguracijskih postavk `obj.nt` in `s3.nt`.
