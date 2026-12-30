# Přehled architektury

AnyDB integruje přístup k protokolu, funkční runtime, relační databázi i objektové úložiště s korekčním kódem do jednoho procesního základu a při potřebech je rozděluje na role, které lze nezávisle škálovat.

```mermaid
flowchart TD
  subgraph app["Funkční runtime a rozšířené služby"]
    direction LR
    WEB["DNS / certifikáty / e-mail<br>aktivace podle potřeby"]
    WK["Funkční runtime<br>vestavěné workerd"]
    CRON["Úlohové plánování<br>pg_cron / spouštěče"]
  end

  subgraph db["Vrstva databáze a rozhraní"]
    direction LR
    PG["Protokol PostgreSQL<br>pgvector / plnétextové vyhledávání"]
    KV["Distribuční klíče a hodnoty s transakcemi<br>LSM / dvoustupňová hybridní cache"]
    S3["S3 objektová brána<br>9000"]
  end

  subgraph obj["Vrstva objektového úložiště"]
    direction LR
    OBJ[("Objektové úložiště s korekčním kódem<br>vrstvená komprese / online horké rozšíření")]
    CON["Konsenzus QuePaxa<br>směrování MementoHash"]
  end

  subgraph base["Základní engine"]
    direction LR
    HIO["hio asynchronní runtime<br>io_uring / vazba na jádro / spánkování spojů"]
    DISK["Úložiště<br>lokální adresář / syrové NVMe na Linuxu"]
  end

  WEB --> WK
  CRON -. probudit .-> WK
  WK ==>|SQL čtení/zápis| PG
  WK ==>|čtení/zápis objektů| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. topologický člen .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Navigace vrstvené dokumentace

- [Vrstva objektového úložiště](./storage.md): Kompatibilita s protokolem S3, korekční kód, vrstvená komprese, horké rozšíření, směrování konsenzu a přímý zápis na syrový disk.
- [Vrstva relační databáze](./db.md): Kompatibilita s PostgreSQL, klíč-hodnotový engine pro objektové úložiště, dvoustupňová cache, výpočet bez stavy a distribuční transakce.
- [Funkční runtime a rozšířené služby](./runtime.md): Vestavěný funkční runtime `workerd`, distribuční úlohové plánování, e-mail, certifikáty a rozklad doménových jmen.

## Jak jsou vrstvy integrovány

Vrstvenost neznamená vzájemné překládání mezi řadou mikroslužeb. AnyDB sluje všechny schopnosti do jednoho celku pomocí dvou mechanismů.

- Přímá volání ve stejném procesu a transparentní přepínání mezi uzly:

  Při nasazení na jeden stroj se vrstvy volají přímo ve stejném procesu bez nákladů na síťovou serializaci.

  Po rozdělení na více strojů se stejné rozhraní automaticky přepne na meziuzlové volání po síti protokolem QUIC (ve vnitřní síti výchozí bez šifrování + kontrolní součet CRC32C pro snížení nákladů; přes veřejnou síť oboustranné šifrování a ověření TLS), horní logická vrstva zůstává nezměněna.

- Režim podle potřeby a řízení rolí pomocí adresářové struktury:

  Serverová část podporuje oříznutí modulů v době kompilace; v době běhu stačí do adresáře s konfigurací vložit příslušný soubor `.nt` a tím se určuje role daného stroje.

  Stejný obraz lze spustit buď jako všestranný jednotný uzel, nebo rozdělit na čistý uzel úložiště, uzlík konsenzu, uzel pozadí pro slučování nebo bezstavovou protokolovou bránu.

## Správa více najímajících

Jednotný mechanismus více najímajících proniká všemi protokoly a umožňuje obrovskému množství organizací bezpečně sdílet jeden cluster.

- Lehká izolace: data a oprávnění jsou oddělena podle organizace a databáze; nečinné organizace téměř nevyžadují trvalá vlákna ani paměť.
- Časové limity a kvóty: podpora čtyřúrovňových omezení časových limitů pro organizaci, databázi, roli a relaci; jednotná kontrola kvót prostředků pro PostgreSQL i S3.
- Měření v reálném čase: neustálé statistiky počtu operací, čtení/zápisu a využití úložiště dle organizace, snadné přímé napojení na účtování a rozdělování nákladů.

## Další kroky

- [Vrstva objektového úložiště](./storage.md): Podrobný pohled na návrh vrstvy perzistence.
- [Vrstva relační databáze](./db.md): Podrobný pohled na distribuční transakce a mechanismus cachování.
- [Funkční runtime a rozšířené služby](./runtime.md): Podrobný pohled na funkční runtime a úlohové plánování.
- [Vyvojářské prostředí](../deploy/dev.md): Rychlé spuštění instance s jedním uzlem přes Docker na lokálním stroji.
