# AnyDB

AnyDB je distribuirana višeprotokolna baza podataka napisana u čistom Rustu, izgrađena na [TiKV](https://github.com/tikv/tikv) ključ-vrijednost pohrani i bezblokirajućem raspoređivanju po jezgri, s ugrađenom podrškom za četiri protokola: PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) i Valkey(Redis).

Više protokola konvergira na istu distribuiranu pohranu, multi-tenancy i metryjsku osnovu, čime se izbjegava zasebno održavanje klastera za različite engineove; istovremeno podržava glatku horizontalnu ekspanziju ispod reda veličine deset milijuna te gostovanje neaktivnih spojeva razinedeset milijuna.

Osim kao samostalna primarna baza, AnyDB može se izravno povezati kao replika postojećih primarnih bazii PostgreSQL(PG), MariaDB(MySQL), Oracle i Valkey(Redis) za udaljene sigurnosne kopije, preusmjeravanje analitike samo za čitanje i postepenu migraciju.

## Podrška protokola

Poslužitelj po zadanoj postavci aktivira sve protokole; po potrebi se mogu skratiti putem Cargo feature prekidača; svaki protokol sluša na zasebnom portu i odvajaju se po konfigurabilnom prefiksu vlastiti Keyspace-ovi, pa jedan TiKV klaster može hostirati više međusobno neovisnih instanci AnyDB-a.

| Protokol | Zadani port | Feature prekidač | Opseg kompatibilnosti i replikacije |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | PostgreSQL 19 protokol i `pgoutput` dvostruko logičko replikiranje |
| MariaDB(MySQL) | `3306` | `mariadb` | MariaDB 11.8 protokol i dvostruko Binlog replikiranje |
| Oracle(IvorySQL) | `1521` | `oracle` | Semantika prema [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS protokol i logički tok promjena |
| Valkey(Redis) | `6379` | `valkey` | Valkey 9.2 protokol (zadano RESP2, podržava `HELLO 3` nadogradnju na RESP3), Lua 5.1/Function (zadano RESP2, podržava `setresp(3)` za aktiviranje RESP3) i `PSYNC2`/AOF replikaciju |

Regresijski testovi kompatibilnosti glavnog toka, otvorenih aplikacija i upravljačkih alata nalaze se u [compat](https://atomgit.com/anydb/compat).

## Replike i udaljene sigurnosne kopije

Kroz ugrađene tokove replikacije pojedinih protokola, AnyDB može sinkronizirati podatke kao replika bez izmjena postojećeg primarnog poslovnog baze i aplikacijskog koda:

- Udaljena sigurnosna kopija: pretplaćivanje na promjene primarnog poslužitelja između podruma, središnje persistiranje u isti TiKV klaster.
- Samo za čitanje i izvještavanje: preuzimanje poslovnih upita samo za čitanje, izvoz statistike i preuzimanje sigurnosnih kopija, čime se smanjuje opterećenje izvornog primarnog poslužitelja.
- Dvostruko sprječavanje petlje i postepeno prebacivanje: kroz identifikator izvora transakcije izbjegava se replikacija u petlji; podržava se dvostruko pisanje i usporedba te vježbanje prebacivanja tijekom migracije.

## Multi-tenancy i upravljanje

- Izolacija tenanta i baza podataka: podržava `u64` razinu tenanta i `u64` razinu identifikatora baze; neaktivni tenant zauzima otprilike 1 KB metapodataka, bez dodjele zasebnog niti praznog Regiona.
- Raspoređivanje spojeva i dehidracija: temeljem [hio](https://crates.io/crates/hio) implementacija vezanosti po jezgri i bezblokirajućeg mrežnog event loopa; stanje neaktivnih spojeva može se dehidrirati i parkirati radi kontrole donje granice memorije.
- Četverostruko upravljanje istekom: na razinama tenanta, baze podataka, korisnika i sesije uzima se najmanja nenulta vrijednost kao gornja granica isteka, jedinstveno ograničavajući spore upite i duge transakcije.
- Razbijanje troškova po potrošnji: u realnom vremenu evidencija čitanja/pisanja, računanja i pohrane po tenantu, bazi podataka i korisniku, za izgradnju sustava naplate multi-tenancy.

## Masovni kontejneri i kineska tokenizacija

- Pohrana kontejnera stotnjamilijunske razine: Hash, Set, ZSet, List, Stream, Bitmap pod Valkey(Redis) razbijaju se po verzioniranim potključevima i pohranjuju u TiKV-u; brisanje velikih kontejnera izvršava se preklokom verzije uz pozadinsko asinhrono čišćenje; blokirajuće redove budi tok promjena i međujezgrena obavijest.
- Kineska tokenizacija i full-text pretraga: SQL full-text pretraga i Valkey pretraga dijele [mcut](https://crates.io/crates/mcut) kinesku tokenizaciju i [lexf](https://crates.io/crates/lexf) morfemsko spajanje za izgradnju inverznog indeksa.

## Struktura modula

| Katalog | Nadležnost |
| --- | --- |
| `core/` | Tipovi neovisni o protokolu, aritmetičko kodiranje, serializacija n-ki i vektorska evaluacija izraza |
| `codec/` | Binarno kodiranje i alati za generiranje koda |
| `kv/` | TiKV gRPC transportni sloj, kontrola protoka, Keyspace handle i transakcijska koordinacija |
| `engine/` | Katalog metapodataka, AutoID, indeksi, transakcijska pohrana, online DDL, particioniranje i full-text pretraga |
| `pg/` | PostgreSQL wire protokol, mrežno povezivanje, SPI, logička replikacija i poslužitelj |
| `sql/` | SQL parsiranje, optimizator, generiranje plana izvođenja, sustavski pogledi, proceduralni jezik i triggeri |
| `plugin/` | Ugrađeni ekstenzijski pluginovi i PG C ABI kompatibilni adapter |
| `app/` | Ugrađeni runtime, servisni daemon i CLI alati |
| `tests/` | Jedrni testovi kompatibilnosti i end-to-end provjere |

## Brzo pokretanje kontejnera

Klonirajte zasebni [AnyDB repozitorij za implementaciju kontejnera](https://github.com/anydb-run/docker) kako biste jednim klikom isprobali demonstracijski klaster ili lokalno razvojno okruženje s ugrađenom konzolom:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimalni demonstracijski klaster (trajno pohranjivanje podataka u ./data/pd i ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Ili pokrenite lokalno razvojno okruženje jednim klikom s pgAdmin konzolom bez lozinke
cd dev && ./up.js
```

Korisnici na kineskoj mreži mogu umjesto toga upotrijebiti AtomGit adresu `https://atomgit.com/anydb/docker.git`; više informacija o konfiguraciji i parametrima potražite u [docker](https://atomgit.com/anydb/docker).

## Izgradnja i pokretanje

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfiguraciona datoteka koristi [NestedText](https://nestedtext.org/) format (parsea [serde_nt](https://crates.io/crates/serde_nt)):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: naziv API v2 Keyspacea.
- `auto_create_keyspace`: hoće li se Keyspace automatski kreirati putem PD-a ako nedostaje.
- `worker_core_cnt`: broj radnih jezgri; dodatno se automatski dodjeljuje 1 infrastrukturna jezgra za CDC i GC.
- `plain_listen`: adresa poslušanja poslužitelja u plain-textu.
- `admin_listen`: adresa poslušanja upravljačkog sučelja i metrika nadzora.
- `default_tenant_timeout`: zadani predložak isteka za novi tenanta (milisekunde, `0` označava bez ograničenja).
- `tls_mode`: način sigurnosti prijenosa, podržava `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: lista adresa PD čvorova razdvojenih zarezom.

Rezultati performance testova i usporedba dostupni su u [bench](https://atomgit.com/anydb/bench).
