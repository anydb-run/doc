<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Klikněte a vyzkoušejte distribuovanou databázi AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

V éře umělé inteligence se hlavní užívatelé databází postupně mění z lidí na inteligentní agenty.

Jeden rozhovor, jedna úloha, jedna generace aplikace – databáze se vytváří kdekoliv a kdykoliv a nepřetržitě roste.

Tento nový model neomezených databází přímo prolomuje tradiční architektoniku databází:

- Neúnosný počet mikrodatabází:

  Tradiční databáze přiřazují procesy, sdílenou paměť a pooly připojení per instance; i při prázdném běhu zabírají značné množství paměti.

  Tváří v tvář nekonečným mikrodatovým úložištím, která lze kdykoli vytvořit a která dlouhodobě spí, se hardware ocitá na hranici svých možností a zbývá jen bezmocně přihlížet.

- Vysoká složitost provozu:

  S klesajícími náklady na vývoj se „vytvořit web jedinou větou" stává standardem.

  Zřizování prostředí pro agenty a konfigurace klíčů se stává novým provozním nákladem.

  Databáze, objektové úložiště, domény, certifikáty, e-mail a plánované úlohy, atd.

  Několik služeb běží každá samostatně, což zvyšuje náklady na údržbu.

- Omezená škálovatelnost:

  Řešení jako [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) jsou postavena na SQLite a objektovém úložišti – sice lehký start, ale kapacita jedné databáze je omezena na 10 GB a zápisy jsou vázány na serializaci na jednom bodě.

  Jakmile u některé náhodně vytvořené aplikace prudce vzroste provoz i objem dat, brzy narazí na architektonický strop kapacity a propustnosti.

Nová éra vyžaduje novou architekturu.

AnyDB vzniklo právě pro tohle. Je postaveno od nuly v jazyce Rust a jako plně integrovaná základna pro nekonečné databáze je navrženo speciálně pro éru umělé inteligence.

AnyDB = objektové úložiště + databáze + serverless runtime funkcí + plánované úlohy + e-mailový server + automatické požadování certifikátů + DNS rozbor + …

## Výhody architektury

### Podpora nekonečných databází a nekonečných tabulek

Při vytvoření každé tradiční databáze nebo tabulky je nutno v souborovém systému založit nový adresář a několik fyzických souborů a zkopírovat systémové adresáře. To zabere několik MB disku a značné množství paměti i souborových deskriptorů. Při vytvoření desítek tisíc takových objektů pak uzel selže.

V AnyDB představuje každá organizace, databáze i tabulka pouze lehké číslované prefixy v jednotném prostoru klíčů. Nevytvářejí se žádné fyzické soubory ani se nepřidělují samostatné procesy či pevné paměťové pooly.

Vytvoření prázdné organizace nebo prázdné databáze zvýší využití disku pouze přibližně o 1 KB metadat; prázdná tabulka přidá jen několik set bajtů metadat.

Data i metadata se načítají podle potřeby a při nečinnosti se automaticky odstraňují: i kdyby v clusteru ležely miliony databází a tabulek vytvořených inteligentními agenty, které poté dlouhodobě spí, jejich spotřeba paměti bez požadavků prakticky klesne na nulu a při požadavku okamžitě zareagují.

### Jedna platforma pokrývá celý stack a snižuje operační náklady

Jedna obrazová kopie sjednoceně poskytuje všechny kapacity potřebné pro backend celého webu a stačí je aktivovat podle potřeby:

- Distribuovaná relační databáze (kompatibilní s PostgreSQL, s vestavěnou podporou vektorů a fulltextového vyhledávání)
- Valkey – klíč–hodnotové čtení a zápis, Lua skripty a čítací replikace (zapnutí na požádání)
- Úložiště objektů kompatibilní se S3
- Bezserverový runtime funkcí
- Distribuované plánované úlohy
- Poštovní server
- Automatizované žádosti o certifikáty
- Autoritativní DNS

Nemusíte opakovaně konfigurovat klíče napříč desítkami cloudových služeb – pro jednu organizaci stačí unifikovaný grant, kvóty a jednonásledkové zrušení.

Sloučení bezserverového runtime funkcí, databázového enginu a úložiště objektů do jediného procesu navíc přímo odstraní náklady na komunikaci mezi službami a výrazně zvýší výkon:

- Odpadají náklady na více síťové skoky a brány:

  V tradiční cloudové architektuře musí funkce při dotazu na databázi projít sítí, handshake TLS a proxy poolu spojení (ve stejném datovém centru obvykle 1 až 5 ms, mezi regiony nebo přes HTTP bránu často 10 až 30 ms); čtení či zápis funkcí nebo databáze do cloudového úložiště objektů navíc vyžaduje HTTPS, podpisovou autentizaci a přeposílání přes bránu (jedna operace trvá 10 až 50 ms, dlouhé ocasní případy často 50 až 150 ms).

  Stačí, aby jeden obchodní požadavek obsahoval několik dotazů na databázi a jedno či dvě čtení či zápisy souborů, a samotné cesty tam a zpět mezi službami spotřebují desítky až stovky milisekund.

- Přímé spojení uvnitř procesu výrazně zrychluje celý okruh:

  AnyDB integruje vestavěný runtime funkcí `workerd`, databázový engin a úložiště objektů do jediného procesu a sdílí mezi nimi stejný eventový smyčkový mechanismus `hio`. Funkce tak přistupují k databázi na stejném uzlu, úložišti objektů a spouštěčům událostí přímo prostřednictvím interních kanálů procesu – bez HTTP, bez dodatečných šifrovacích handshake, bez přeposílání externí bránou.

  Jednotlivé dotazy na databázi a operace se soubory na stejném uzlu se zkracují na úroveň 0,1 až 0,5 ms (i interní přímé spojení QUIC mezi uzly clusteru trvá jen 0,5 až 2 ms).

  Ve srovnání s tradičními architekturami složenými z více služeb lze latenci jedné komunikace s úložištěm a databází snížit 10 až 50krát. U typických rozhraní a úloh inteligentních agentů, které v rámci jednoho požadavku postupně dotazují databázi, čtou a zapisují soubory a spouštějí zpětná volání, se doba odezvy celého okruhu obvykle zrychlí 5 až 20krát a výrazně se zúží také dlouhý ocas latence při vysoké souběžnosti.

### Výrazně nižší náklady na úložiště

- Úložiště objektů: erasure coding a vrstvená transparentní komprese

  Oproti tradičním třem replikám, které zabírají trojnásobek místa na disku, vyžaduje erasure coding pouze 1,5násobek (u malých clusterů `2+1`, `4+2`), nebo dokonce 1,25násobek (u velkých clusterů `8+2`, `16+4`). Už samotná redundantnost tak ušetří 50 % až více než 58 % místa.

  Navíc vrstvená transparentní komprese `mzstd` a LZ4, plně implementovaná v jazyce Rust, u logů, objektů ve formátu JSON a textových dat obvykle umožní ušetřit dalších 50 % až 75 % (již komprimované audio a video i obrázky se automaticky přeskočí, aby se nemarnila výpočetní kapacita).

- Relační databáze: výrazné snížení nákladů oproti tradiční trojreplikové PostgreSQL

  Vysoce dostupná PostgreSQL se tradičně nasazuje v konfiguraci s jedním masterem a dvěma slavy, tedy třemi replikami. Úplné kopie dat tabulek, indexů a logů se proto ukládají ve všech třech replikách.

  PostgreSQL navíc výchoze spouští kompresi jednotlivých hodnot (TOAST, pomocí `pglz` nebo `lz4`) pouze u velkých polí větších než 2 KB. Množství malých řádků, krátkých textů a indexových stránek v běžných obchodních tabulkách se proto prakticky nekomprimuje.

  AnyDB komprimuje tabulky a indexy jako celky po blocích pomocí vrstvené komprese (teplá vrstva používá LZ4, teplá a studená vrstva kompresi `mzstd` s vyšším kompresním poměrem a podporou sdílených slovníků) a následně je ukládá pomocí erasure codingu (1,5násobek nebo 1,25násobek). Pozadí navíc potřebuje provést pouze jednu slučovací operaci.

  Díky kombinaci komprese a výhod erasure codingu zabírá systém i při převaze dlouhých textů (které PostgreSQL již komprimuje pomocí TOAST) obvykle jen třetinu až pětinu místa tradiční trojreplikové konfigurace. Pokud převažují běžné malé řádky a početné indexy, lze využití disku snížit dokonce na pětinu až desetinu.

### Překročení limitů jedné DB a hladké horizontální škálování

- Lehký start, bez migrace při prudkém růstu:

  Základ AnyDB je od samého počátku postaven na distribuovaném fragmentovaném úložišti.

  Mikro-DB vytvořená na přestočnou se při prudkém nárůstě provozu automaticky rozšíří napříč shardy i uzly – bez down-time splitu ani migrace napříč enginy.

- Bezstavová výpočetní vrstva:

  Veškerá trvalá data jsou uložena ve vrstvě úložiště objektů. Výpočetní uzly si lokálně ponechávají pouze zrychlovací mezipaměť, kterou lze kdykoli bez obav odstranit.

  Počet výpočetních uzlů lze podle zátěže kdykoli navyšovat nebo snižovat. I při nečekaném výpadku není nutné zachraňovat lokální disk; po uplynutí pronájmu (výchoze 15 sekund, podle potřeby konfigurovatelného) jej automaticky převezmou jiné uzly a žádné již potvrzené transakce se neztratí.

- Podpora živého rozšiřování:

  Ukládací uzly i úložné pooly lze bez přerušení služby online rozšiřovat, aniž by bylo nutné vypínat systém, přesouvat databáze nebo znovu vytvářet stará data.

  Například na začátku lze na 3 strojích vytvořit úložný pool `2+1`. S rostoucím objemem dat lze přidat nové stroje, přímo namontovat nový pool podle úspornějšího poměru `8+2` a zvýšením jeho váhy zajistit, aby nová data automaticky proudila právě do něj.

  Při odstavení starých strojů stačí snížit váhu starého poolu na 0. Pozadí pak automaticky zpomalí přenos, přesune stará data do nového poolu a uvolní cestu pro běžné čtení a zápis. Po úplném přesunu lze starý pool bezpečně vyřadit.

- Background merge oddělený od online dotazů:

  Slučování dat a sběr nepotřebných dat, které intenzivně využívají disk, lze přesunout na samostatné levné stroje a spouštět asynchronně. Tím se neukracuje výpočetní kapacita ani disková šířka pásma potřebná pro online dotazy a latence zůstává stabilní i při vysoké souběžnosti.

### Vlastní runtime na nízké úrovni a uspávání spojení

- Vlastní asynchronní runtime a síťová knihovna:

  Základ tvoří vlastní knihovna [hio](https://atomgit.com/anydb/hio), která kompletně pokrývá asynchronní plánování, I/O souborů a síťové stacky TCP, UDP, TLS, HTTP a QUIC. Na Linuxu výchoze využívá `io_uring` a automaticky se přizpůsobuje `epoll`.

  Používá architekturu s jedním vláknem na jádro, přičemž pracovní vlákna jsou jednoznačně svázána s jádry CPU. Každé jádro má vlastní eventový smyčkový mechanismus a paměťový pool, což odstraňuje konkurenci o zámky mezi jádry i přepínání kontextu na kritických cestách.

  V porovnání 103 benchmark scénářů na 11 crossplatformních hardwarových zařízeních průměrné zrychlení ×1.4 oproti mainstreamovým Rust async runtime.

- Obrovský počet idle připojení téměř nezabírá paměť:

  Praktické testy na Linuxu ukázaly, že 20 000 nečinných TCP spojení zabírá pouze 311,2 KiB haldové paměti, tedy v průměru 15 bajtů na spojení.

  Jakmile spojení upadne do nečinnosti, systém uvolní jeho čtecí a zapisovací mezipaměť i kontext provádění a ponechá jen nepatrnou značku monitorující port, takže již nepromrhává paměť.

  U spojení, která dlouhodobě nevykazují žádnou aktivitu, se stavy relací dále centralizovaně balí; uvolněná fyzická paměť se pravidelně uspořádá a vrátí operačnímu systému.

  Jakmile klient odešle nový požadavek, systém spojení okamžitě probudí a obnoví jeho stav, aniž by to aplikace jakkoli vnímala.

## Rychlý start

Jediným příkazem pomocí Dockeru spustíte jednoúčelový instance s trvalým svazkem (heslo nahraďte svým):

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Další informace o místním vývoji, kontrolách stavu a orchestraci pomocí Compose najdete v dokumentaci [Vývojové prostředí](./deploy/dev.md); instalaci binárních souborů na fyzické stroje v produkci a vytváření vysoce dostupných clusterů pak v dokumentaci [Produkční cluster](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` slouží pouze k nastavení výchozího hesla pro PostgreSQL; pokud chcete současně inicializovat přístupové klíče objektového úložiště S3, podívejte se na [Inicializace a správa přihlašovacích údajů](./deploy/init.md).

## Navigace v dokumentaci

- [Přehled architektury](./arch/overview.md): rozvrstvení celého stacku, správa více tenantů a mechanismy integrace jednotlivých vrstev v jednom procesu.
- [Vrstva objektového úložiště](./arch/storage.md): kompatibilita s protokolem S3, erasní kódy, vrstvená komprese, dynamické rozšiřování, konsenzusní směrování a přímý zápis na fyzické disky.
- [Vrstva relační databáze](./arch/db.md): kompatibilita s PostgreSQL, klíč-hodnotový engine pro objektové úložiště, dvouúrovňová mezipaměť, bezstavové výpočty a distribuované transakce.
- [Prostředí pro spouštění funkcí a doplňkové služby](./arch/runtime.md): integrované prostředí pro spouštění funkcí `workerd`, distribuované plánované úlohy, e-maily, certifikáty a DNS.
- [Vývojové prostředí](./deploy/dev.md): rychlé spuštění jednoho uzlu pomocí Dockeru, ověření trvalého úložiště, správa více organizací a orchestrace pomocí Compose.
- [Produkční klaster](./deploy/cluster.md): instalační balíčky v podobě binárních souborů pro Linux a nasazení pomocí systemd, tříuzlová vysoká dostupnost a klaster s oddělenými výpočetními a úložnými prostředky.
- [Inicializace a správa přihlašovacích údajů](./deploy/init.md): heslo pro jeden uzel, inicializace všech enginů (PostgreSQL a klíče S3) a obnovení přístupů administrátora root.
- [Rozdělení kontrolní roviny a tokeny](./deploy/control.md): rozdělení mezi databázi a HTTP rozhraní, nativní autorizace rolí a jednotný model tokenů.
- [Zprovoznění a oprávnění PostgreSQL](./pg/provision.md): správa více organizací a databází, udělování rolí a vestavěná rozšíření.
- [Zprovoznění a autorizace Valkey](./valkey/provision.md), včetně [spojení a čtení/zápisu](./valkey/usage.md), [spuštění Lua skriptů](./valkey/lua.md), [čítací replikace](./valkey/replica.md) a [dotazování na spotřebu](./valkey/metering.md).
- [Zprovoznění a nasazení objektového úložiště](./storage/provision.md): úložné pooly, přístupové klíče, připojení klientů a online rozšiřování.
- [Zprovoznění a nasazení prostředí pro spouštění funkcí](./fn/provision.md): zveřejňování funkcí, volání spouštěčů a vazba v rámci procesu.
- [Reference konfiguračních souborů](./deploy/config.md): kompletní popis souboru `node.nt`, souborů `.nt` pro jednotlivé volitelné role a environmentálních proměnných.
- [DNS](./dns/provision.md): autoritativní zóny a záznamy, dynamicky generované e-mailové záznamy.
- [Automatizace certifikátů](./cert/provision.md): automatické vydávání a obnovování certifikátů pomocí ACME, jejich teplé načítání a doručení do více koncových bodů.
- [E-mailová služba](./mail/provision.md): zprovoznění e-mailové domény, DKIM, směrování a přeposílání e-mailů a účty pro odesílání.

## Sestavení ze zdrojového kódu

Pokud chcete zmenšit velikost binárních souborů podle jednotlivých rolí nebo se zapojit do vývoje jádra, můžete si přímo zklonovat open-source úložiště `anydb` a provést sestavení (předem nainstalujte nástrojový řetězec Rust a [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Stáhnutí izolované verze workerd s pevně stanovenou verzí (potřebné pro vyřešení závislostí pracovního prostoru aplikace)
./sync.js

# Sestavení serverové části (anydbd) a příkazového nástroje (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Výchozí sestavení již zahrnuje PostgreSQL, S3, objektové úložiště, distribuovaný klíč-hodnotový engine, konsenzus, plánované úlohy, DNS a e-mailové funkce, takže není třeba instalovat Bazel. Pokud chcete do sestavení zahrnout také bezserverové prostředí pro spouštění funkcí (`workerd`), nainstalujte Bazel a poté povolte funkci `worker_workerd`.

Příklady samostatného sestavení podle kombinace rolí:

```sh
# Sestavte pouze úložnou základnu (objekty, klíč-hodnota, konsenzus a kompaktace)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Sestavte pouze brány PostgreSQL a S3
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Chcete-li se zapojit do vývoje a spustit testovací sadu, proveďte `./init.sh` pro instalaci sdílených vývojových skriptů a poté spusťte `./test.sh`; před sestavením můžete také použít `./sync.js --dry-run` pro předběžnou kontrolu adresáře pracovního prostoru. Další informace o ověřování pracovního prostoru, testování podle modulů a offline sestavení najdete v dokumentu [Sestavení a testování v jediném úložišti](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Související repozitáře a další čtení

- [Oficiální obrazy na Docker Hub](https://hub.docker.com/r/anydb/anydb): předem sestavené obrazy pro architektury Linux AMD64 a ARM64.
- [Orchestrace kontejnerů a vývojové prostředí jedním kliknutím](https://github.com/anydb-run/docker): orchestrace vývoje na jednom stroji i s dvěma databázemi, srovnávací prostředí s nativním PostgreSQL a webová konzole.
- [Sada testů kompatibility](https://atomgit.com/anydb/compat): end-to-end ověření kompatibility s reálnými ovladači a open-source aplikacemi.
- [Pracovní prostor pro hodnocení výkonu](https://atomgit.com/anydb/bench): benchmarkové testy YCSB, TPC-H a smíšených zátěží objektového úložiště.
