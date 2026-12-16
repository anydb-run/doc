# anydb_cli

`anydb` estas la unuigita komandlinia enirejo por anydb: ĝi estas kaj interaga kliento en pura Rusto por PostgreSQL v3, kaj ĉiuflanka operacia ilo por organizaĵoj, datumbazoj, roloj, replikado kaj fakturado. La binara dosiero nomiĝas `anydb`, la kargo nomiĝas `anydb_cli`, kaj ĝi intence evitas dependi de `app/embed`, por ke ĝi povu esti konstruita paralele kun la enkonstruita motoro.

La protokola tavolo rekte reuzas la kadradon kaj TLS-transporton de [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), kaj la startajn paketojn, SCRAM-SHA-256, `RowDescription` kaj la kodadon/malkodadon de `DataRow` de [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Komandoj pri ŝlosilspaco kaj sanekzamenoj estas alireblaj per la PD HTTP API v2 kaj ne postulas lanĉi la klientan rultempon de TiKV.

## Funkcioj

- Sur unukerna `hio`-rultempo, konektoj, TLS kaj PD HTTP-petoj estas ĉiuj traktataj sur la nuna kerno, sen komuna stato inter fadenoj.
- `clap_args` traktas komandlinian parsadon kaj subtenas aŭtomatan `--version` / `--help`; ĉiu subkomando havas sian propran apartan helppaĝon.
- `serde_nt` legas NestedText-konfigurojn; la prioritato estas fiksita kiel komandlinio > medivariabloj > `.nt` > defaŭltoj.
- Aŭtentigo subtenas klartekston, MD5 kaj SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` kaj `--no-tls` regas la transportan sekurecon; `--no-tls` havas la plej altan prioritaton.
- Rezultoj estas unuforme eldonataj kiel alineitaj tabuloj, CSV aŭ JSON; en JSON, entjeroj, flosnombroj kaj buleoj konservas siajn denaskajn tipojn, dum ĉiuj aliaj valoroj estas eldonataj kiel ĉenoj.
- Kiam la servilo returnas `42501`, la procezo eliras kun nenula kodo kaj presas uzeblan HINT-on.

## Konstruado kaj Rulado

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Vi ankaŭ povas ruli ĝin rekte:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globalaj Opcioj

| Opcio | Priskribo |
| --- | --- |
| `--host <HOST>` | Adreso de PostgreSQL / anydbd, defaŭlte `127.0.0.1` |
| `--port <PORT>` | Porto, defaŭlte `5432` |
| `--user <USER>` | Ensaluta rolo, kiu povas esti skribita kiel `role@org` |
| `--password <PASSWORD>` | Pasvorto; se ne donita, ĝi legas `PGPASSWORD` |
| `--database <DATABASE>` | Cella datumbazo |
| `--org <ORG>` | Sesia organizaĵo; ĝi superregas la organizaĵon en `role@org` |
| `--keyspace-prefix <PREFIX>` | API v2 ŝlosilspaca prefikso, defaŭlte `anydb` |
| `--pd <PD>` | PD HTTP-adreso, defaŭlte `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Fortigas klaran tekston, ignorante `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; defaŭlte `table` |
| `--config <PATH>` | Legas `.nt`-agorddosieron |

Eksplicite donita `--keyspace-prefix` estas sendata al anydbd kiel la startparametro `keyspace` kaj samtempe estas uzata de la subkomandoj `keyspace` / `doctor` por aliri la PD API v2.

La ensaluta rutado kongruas kun `pg/server`:

1. `--org` estas transdonata per la startparametro `org` kaj `options=-c org=...`.
2. `--user role@org` transdonas la kunmetitan rolnomon rekte al la servilo por resolvo.
3. TLS SNI uzas `--host`; kiam atestilo superregas la konvencion `<org>.domain`, la servilo resolvas la organizon el la plej maldekstra etikedo.

## Agorddosieroj

Ekzemplo de NestedText-agordo:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` servas kiel rezervvaloro por `statement_timeout` nur kiam neniuj tempolimitaj parametroj estas eksplicite specifitaj en `org create` / `org set-timeout`. La CLI ne imponas ĝeneralan rigidan limon; la efika limo estas la plej malgranda nenula valoro inter la organizo-, datumbazo-, rolo- kaj sesioniveloj.

## Subkomandoj

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` estas ripetigebla. En interaga reĝimo, instrukcioj finiĝas per `;`, kaj `\q`, `quit` aŭ `exit` finas la sesion. `RowDescription` kaj `DataRow` estas rekte parsataj de la protokola tavolo; la tabula reĝimo kolektas vicojn por kalkuli kolumnajn larĝojn; ankaŭ CSV / JSON estas subtenataj.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` defaŭlte faras nur ŝarĝadon; se la keyspace mankas, aldonu `--auto-create` por sendi peton `POST /pd/api/v2/keyspaces`. `state` redonas nenulan elirkodon kiam la stato ne estas `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` plenumas `SET anydb.org` en la nuna sesio kaj ne konserviĝas post la eliro de la procezo; postaj komandoj devas eksplicite transdoni `--org acme`.

Tempolimaj parametroj subtenas la sufiksojn `ms`, `s`, `m`, `h`, kaj `d`, generante `CREATE ORG ... WITH (...)` aŭ `ALTER ORG ... SET (...)`.

### `datumbazo`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Kiam `SET` superas la nunan limon de la organizaĵo aŭ starigas internorgan limon al `0`, la servilo returnas `42501`; la CLI montras ĝin senŝanĝe kaj proponas malaltigi la valoron aŭ kontakti `OrgAdmin`. `RESET` igas la suban tavolon reheredi la limon de la organizaĵo.

### `rolo`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roloj estas konservataj en `SYS_META_ROLE` (fizika tabelo 14) kaj estas izolitaj laŭ organizaĵo; rolo kun la sama nomo estas nevidebla en aliaj organizaĵoj. `--conn-limit` kaj tempolimoj estas same limigitaj de la plafono de la organizaĵo.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` plenumas paĝumadon de ŝlosilaroj per `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), kalkulante fluante, vicon post vico, 256-bitan determinisman XOF-haŝon (`ihash`) kun O(1) memoro. Ĉiu bloko komparas la nombron de vicoj kaj la haŝon; ĉe la unua malkongruo ĝi elmontras la nombron de kontrolitaj vicoj kaj returnas nenulan elir-kodon. `--sslmode` / `--no-tls` validas samtempe por ambaŭ finoj.

### `uzado` / `fakturado`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Legraj demandoj kontraŭ `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, kaj `pg_billing_usage_daily`. `export` aŭtomate revenas al CSV kiam la ĝenerala formato estas `table`; uzu `--format json` por eksporti kiel JSON.

### `kuracisto`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Sinsekve kontrolas la version de PD, la staton de la ŝlosilsparo de API v2, la nombron de regionoj, la liston de stokejoj (inkluzive de `slow_score`, se ĝin provizas PD), kaj la konekteblecon per neĉifrita teksto krome la respondon de `SSLRequest` ĉe la pordo de PostgreSQL. Nenula elira kodo estas redonata, kiam la sondadoj de PD, TiKV (regiona nombro aŭ stokeja stato) aŭ de PostgreSQL malsukcesas, aŭ kiam ŝlosilsparo mankas aŭ estas malŝaltita, kiam stokejo estas malaktiva aŭ tombigita, aŭ kiam `slow_score` superas 1; la plena diagnoza eligo tamen estas produktata.

## Notoj pri TLS

- `disable`: Sendas nur neĉifritan `StartupMessage`.
- `allow`: Unue sendas neĉifritan `StartupMessage`; se la servilo ĝin rifuzas (ekz. `28000`), ĝi rekonatiĝas kaj suprengradigas al TLS per `SSLRequest`. Kongrua kun libpq.
- `prefer`: Unue sendas `SSLRequest`; suprengradigas al TLS se la servilo ĝin akceptas, kaj revenas al neĉifrita teksto se ĝi estas rifuzita aŭ la manŝakado malsukcesas.
- `require`: Suprengradigo al TLS estas deviga, sed la atestilo ne estas validigata (kongrua kun la semantiko de libpq).
- `verify-ca`: Validigas la atestilan ĉenon sed ne la gastonomon; `verify-full`: validigas kaj la ĉenon kaj la gastonomon. La radika atestilo unue estas legata el `SSL_CERT_FILE`; alie, kutimaj sistemaj atestilaj kolektaroj (Debian, RHEL, Alpine kaj aliaj vojoj) estas sinsekve sondataj, kun fina reveno al la dosierujo `SSL_CERT_DIR`.

## Konataj limigoj

- `repl slot-status` eligas la krudan LSN el `pg_replication_slots`; la fina-al-fina latenco por `pgoutput` kaj `ResolvedTs` de TiKV postulas rektan konekton al la rultempo de TiKV/CDC, kiun ĉi tiu CLI ne starigas.
- `doctor` raportas la staton de PD, la ŝlosilsparon, la totalan nombron de regionoj, la sanon de stokejoj (inkluzive de `slow_score`, publikigita de PD) kaj la atingeblecon de la PG-pordo; la regiona distribuo laŭ tabelo kaj la detektado de varmpunktoj postulas aliajn statistikajn interfacojn de PD.

## Testoj

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testa kovrado:

- Analizo de `clap_args`, prioritato de agordo de `serde_nt`, `--sslmode` / `--no-tls` kaj formatado de celoj de tipo `role@org`.
- Generado de SQL, analizo de daŭroj, formatado de JSON/CSV kaj logiko de hasha sekcado.
- Malpeza emula respondilo de PG Wire konstruita sur aŭskultilo de `pg/net`: neĉifrita kaj SCRAM-SHA-256-aŭtentigo, trapasa validigo de DDL por `shell -c`, `billing current` kaj `org create`, kaj trapaso de `42501`.
- `sslmode=allow` rekonatiĝas kaj suprengradigas al TLS post kiam neĉifrita teksto estas rifuzita per `28000`; la konekto restas reuzebla post eraro de `hash_page`.
- Simulas PD- kaj PG-finaĵojn por kontroli, ke `doctor` redonas nenulan elirĉifron kiam Stokejo estas eksterreta aŭ troŝarĝita, la nombro de regionoj mankas, aŭ la bezonata TLS estas rifuzita.
