# Prehľad architektúry

AnyDB integruje protokolové napojenie, runtime funkcií, relačný databázový systém aj objektové úložisko s korekčným kódom do jedného procesného základu; podľa potreby sa rozdeľuje na uzly s definovanou rolou, ktoré je možné nezávisle škálovať.

```mermaid
flowchart TD
  subgraph app["Runtime funkcií a rozšírené služby"]
    direction LR
    WEB["DNS / certifikáty / e-mail<br>zapnutie podľa potreby"]
    WK["Runtime funkcií<br>vstavané workerd"]
    CRON["Plánované úlohy<br>pg_cron / spúšťače"]
  end

  subgraph db["Vrstva databázy a rozhraní"]
    direction LR
    PG["Protokol PostgreSQL<br>pgvector / fulltext vyhľadávanie"]
    KV["Distribúované kľúč-hodnotové dáta a transakcie<br>LSM / dvojúrovňová hybridná cache"]
    S3["S3 objektová brána<br>9000"]
  end

  subgraph obj["Vrstva objektového úložiska"]
    direction LR
    OBJ[("Objektové úložisko s korekčným kódom<br>hierarchická kompresia / online rozšírenie")]
    CON["QuePaxa konsenzus<br>MementoHash routing"]
  end

  subgraph base["Základný engine"]
    direction LR
    HIO["hio asynchrónny runtime<br>io_uring / viazanie na jadro / spánok pripojení"]
    DISK["Úložné médiá<br>lokálne adresáre / Linux raw NVMe"]
  end

  WEB --> WK
  CRON -. prebudenie .-> WK
  WK ==>|SQL čítanie a zapisovanie| PG
  WK ==>|objektové čítanie a zapisovanie| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. topologický člen .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Navigácia dokumentácie podľa vrstiev

- [Vrstva objektového úložiska](./storage.md): Kompatibilita s protokolom S3, korekčný kód, hierarchická kompresia, online rozšírenie, konsenzusové routing a priamy zápis na raw disk.
- [Vrstva relačnej databázy](./db.md): Kompatibilita s PostgreSQL, kľúč-hodnotový engine orientovaný na objektové úložisko, dvojúrovňová cache, bezstavové výpočty a distribúované transakcie.
- [Runtime funkcií a rozšírené služby](./runtime.md): Vstavaný runtime funkcií `workerd`, distribúované plánované úlohy, e-mail, certifikáty a vyhľadávanie doménových mien.

## Ako sa jednotlivé vrstvy integrujú

Vrstvenie neznamená, že viaceré sady mikroservisov neustále prepínajú požiadavky. AnyDB pomocou dvoch mechanizmov zjednotí všetky schopnosti do jedného celku.

- Priame volanie v rámci jedného procesu a transparentné prepínanie medzi uzlami:

  Pri nasadení na jeden stroj volajú jednotlivé vrstvy priamo v rámci toho istého procesu, bez nákladov na sieťovú serializáciu.

  Po rozložení na viaceré stroje sa tie isté rozhrania automaticky prepnú na medziazuzlové QUIC sieťové volania (vo vnútrofarebnej sieti predvolene bez šifrovania + overovanie CRC32C na zníženie nákladov, vo verejnej sieti obzstranné TLS šifrované overenie); logika vyšších vrstiev zostáva nezmenená.

- Krátenie podľa potreby a priečinkové riadenie rolí:

  Serverová časť umožňuje krátenie modulov v fáze kompilácie podľa potreby; v behu stačí do priečinka s konfiguráciou vložiť príslušný súbor `.nt`, čím sa určí rola daného stroja.

  Ten istý image možno spustiť ako univerzálny single-node, alebo rozdeliť na čistý uzel úložiska, svedecký uzel konsenzu, background mergový uzol alebo bezstavovú protokolovú bránu.

## Správania multi-tenant

Zjednotený multi-tenant mechanizmus preniká do všetkých protokolov a umožňuje veľkému počtu organizácií bezpečne zdieľať ten istý cluster.

- Ľahká izolácia: Izolácia dátových priestorov a oprávňovania podľa organizácie a databázy; nečinné organizácie takmer nezaberajú residentné vlákna a pamäť.
- Časové limity a kvóty: Podpora štyroch úrovní časových limitov (organizácia, databáza, rola, relácia) s jednotným obmedzením kvót zdrojov pre PostgreSQL aj S3.
- Meranie v reálnom čase: Kontinuálne štatistiky výpočtov, čítania, zapisovania a používania úložiska podľa organizácie, umožňujúce priamu integráciu s fakturáciou a rozdeľovaním nákladov.

## Ďalšie kroky

- [Vrstva objektového úložiska](./storage.md): Podrobnejšie o návrhu persistentného základu.
- [Vrstva relačnej databázy](./db.md): Podrobnejšie o distribúovaných transakciách a mechanizme cache.
- [Runtime funkcií a rozšírené služby](./runtime.md): Podrobnejšie o runtime funkcií a plánovaných úlohách.
- [Vývojové prostredie](../deploy/dev.md): Rýchle spustenie single-node instance pomocou Docker na lokálnom stroji.
