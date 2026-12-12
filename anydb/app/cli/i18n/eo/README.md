# anydb_cli

`anydb` estas la unuigita komandlinia enirejo de anydb: ĝi estas kaj interaga PostgreSQL-v3-kliento plene realigita per Rust, kaj unu-loka operacia kaj prizorga ilo por lokantoj, datumbazoj, roloj, reprenado kaj fakturado. La binara dosiero nomiĝas `anydb`, kaj la crate nomiĝas `anydb_cli`; ĝi intence ne dependas de `app/embed`, do ĝi povas esti konstruita paralele kun la enkonstruita motoro.

La protokola tavolo rekte reuzas la kadrigadon kaj TLS-transsendon de [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), kaj la komencan paketon, SCRAM-SHA-256, kaj la kodadon/malkodadon de `RowDescription` kaj `DataRow` el [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Keyspace kaj inspektaj komandoj estas alireblaj per PD HTTP API v2, sen bezono lanĉi la klientan rultempon de TiKV.

## Funkcioj

- Unukerna `hio`-rultempo: konektoj, TLS kaj PD HTTP-rogoj estas plenumataj sur la nuna kerno, sen kundivido de stato inter fadenoj.
- `clap_args` respondecas pri komandlinia analizado kaj subtenas aŭtomatan `--version` / `--help`; ĉiu subkomando havas sian propran helppaĝon.
- `serde_nt` legas NestedText-konfigurojn; la prioritato estas fiksita: komandlinio > medikoj > `.nt` > defaŭlta valoro.
- Aŭtentigo subtenas cleartext, MD5 kaj SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` kaj `--no-tls` regas la transsendan sekurecon; `--no-tls` havas la plej altan prioritaton.
- Rezultoj estas unuece elsendataj kiel alineitaj tabeloj, CSV aŭ JSON; en JSON, entjeroj, flosnumeroj kaj buleaj valoroj konservas siajn originajn tipojn, dum ĉio alia estas elsendata kiel ĉeno.
- Kiam la servilo resendas `42501`, la procezo eliras kun nenula elira kodo kaj presas uzebleblan HINT.

## Konstruado kaj funkciigo

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Ankaŭ eblas rekte funkciigi:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globalaj opcioj

| Opcio | Priskribo |
| --- | --- |
| `--host <HOST>` | Adreso de PostgreSQL / anydbd, defaŭlte `127.0.0.1` |
| `--port <PORT>` | Haveno, defaŭlte `5432` |
| `--user <USER>` | Ensaluta rolo, skribebla kiel `role@tenant` |
| `--password <PASSWORD>` | Pasvorto; se ne donita, legas `PGPASSWORD` |
| `--database <DATABASE>` | Cella datumbazo |
| `--tenant <TENANT>` | Sesia lokanto; havas prioritaton super la lokanto en `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Antaŭmetaĵo de la API v2-keyspace, defaŭlte `anydb` |
| `--pd <PD>` | PD HTTP-adreso, defaŭlte `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Fortigas klaran transsendon kaj ignoras `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, defaŭlte `table` |
| `--config <PATH>` | Legas `.nt`-konfigurdosieron |

La eksplicite donita `--keyspace-prefix` estos sendita al anydbd kiel la komenciga parametro `keyspace`, kaj samtempe disponebla al la subkomandoj `keyspace` / `doctor` por aliri PD API v2.

La ensaluta rutado kongruas kun `pg/server`:

1. `--tenant` estas transdonata per la komenciga parametro `tenant` kaj `options=-c tenant=...`.
2. `--user role@tenant` rekte transdonas la kunmetitan rolon al la servilo por analizo.
3. TLS SNI uzas `--host`; kiam atestiloj estas supermetitaj laŭ la konvencio `<tenant>.domain`, la servilo akiras la lokanton laŭ la plej maldekstra etikedo.

## Konfigurdosieroj

Ekzemplo de NestedText-konfiguro:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` estas uzata kiel rezerviga `statement_timeout` nur kiam nek `tenant create` nek `tenant set-timeout` eksplicite ricevas ian tempoliman parametron. La CLI ne trudas ian globalan rigidan supran limon; la fina limo estas la nenula minimumo el la kvar niveloj: lokanto, datumbazo, rolo kaj sesio.

## Subkomandoj

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` povas esti ripetata. En interaga reĝimo, komandoj finiĝas per `;`, kaj `\q`, `quit` aŭ `exit` eliras. `RowDescription` kaj `DataRow` estas rekte analizataj de la protokola tavolo; la tabla reĝimo kolektas vicojn por kalkuli kolumnajn larĝojn, kaj ankaŭ CSV / JSON estas subtenataj.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` defaŭlte nur ŝargas; se ĝi mankas, aldonu `--auto-create` por plenumi `POST /pd/api/v2/keyspaces`. `state` resendas nenulan eliran kodon, se la stato ne estas `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` plenumas `SET anydb.tenant` en la nuna sesio, sed la ŝanĝo ne restas post la fino de la procezo; por postaj komandoj, eksplicite transdonu `--tenant acme`.

Tempolimaj parametroj subtenas la sufiksojn `ms`, `s`, `m`, `h` kaj `d`, kaj generas `CREATE TENANT ... WITH (...)` aŭ `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Kiam `SET` superas la supran limon de la nuna lokanto aŭ metas la supran limon en la lokanto al `0`, la servilo resendas `42501`; la CLI ĝin montras senŝanĝe kaj rekomendas malpliigi la valoron aŭ kontakti `TenantAdmin`. `RESET` igas la subnivelon denove heredi la supran limon de la lokanto.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roloj estas konservataj en `SYS_META_ROLE` (fizika tabelo 14) kaj izolataj laŭ lokanto; roloj kun la sama nomo ne estas videblaj en aliaj lokantoj. Ankaŭ `--conn-limit` kaj tempolimaj supraj limoj estas submetitaj al la plafonoj de la lokanto.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` faras klavsetan paĝadon laŭ `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), kaj flueme kalkulas por ĉiu vico determinan 256-bitan XOF-haŝon (`ihash`), kun memoruzo de O(1). Ĉiu bloko komparas la nombron de vicoj kaj la haŝon; ĉe la unua malkongruo ĝi eldonas la nombron de kontrolitaj vicoj kaj revenas kun nenula elira kodo. `--sslmode` / `--no-tls` efikas samtempe ambaŭflanke.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Nurlegaj demandoj al `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` kaj `pg_billing_usage_daily`. Kiam la ĝenerala formato estas `table`, `export` aŭtomate transiras al CSV; oni povas uzi `--format json` por eksporti JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Sekvice kontrolas la version de PD, la staton de la API v2 keyspace, la nombron de Regionoj, la liston de Store-oj (inkluzive de `slow_score`, se PD ĝin provizas), kaj la klareksan konekteblecon kaj la respondon al `SSLRequest` ĉe la PostgreSQL-pordo. Se la esplorado de PD, TiKV (la nombro de Regionoj aŭ la stato de Store-oj) aŭ PostgreSQL malsukcesas, aŭ se la keyspace mankas, ne estas aktivigita, Store-oj estas senretaj, havas tombŝtonon aŭ `slow_score` superas 1, la programo revenas kun nenula elira kodo, sed la diagnozaj rezultoj tamen estas plene eldonataj.

## Pri TLS

- `disable`: sendu nur klareksan `StartupMessage`.
- `allow`: unue sendu klareksan `StartupMessage`; se la servilo rifuzas (ekz. per `28000`), rekonectiĝu kaj altigu al TLS per `SSLRequest`. Kongruas kun libpq.
- `prefer`: unue sendu `SSLRequest`; se la servilo akceptas, altigu al TLS; se ĝi rifuzas aŭ la manŝako malsukcesas, revenu al klarekso.
- `require`: devas altigi TLS, sed ne kontrolas la atestilojn (la semantiko kongruas kun libpq).
- `verify-ca`: kontrolu la atestilan ĉenon sed ne la gastan nomon; `verify-full`: kontrolu kaj la atestilan ĉenon kaj la gastan nomon. Por la radaj atestiloj unue estas legita `SSL_CERT_FILE`; alie oni sinsekve provas oftajn sistemajn atestilarojn (vojojn de Debian, RHEL, Alpine ktp.), kaj fine revenas al la dosierujo `SSL_CERT_DIR`.

## Konataj limoj

- `repl slot-status` eldonas la originan LSN de `pg_replication_slots`; por la finfineca prokrasto de `pgoutput` kaj la `ResolvedTs` de TiKV necesas rekta konekto al la funkciiga tempo de TiKV/CDC, sed ĉi tiu CLI ne starigas tian konekton.
- `doctor` donas informojn pri PD, keyspace, la totala nombro de Regionoj, la sano de Store-oj (inkluzive de la `slow_score` publikigita de PD) kaj la atingebleco de la PG-pordo; la Regiona distribuo kaj varmpunktoj por ĉiu tablo postulas aliajn statistikajn interfacojn de PD.

## Testado

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testa kovrado:

- Analizo de `clap_args`, prioritatoj de agordo de `serde_nt`, `--sslmode` / `--no-tls` kaj la formatado de celoj `role@tenant`.
- Generado de SQL, analizo de daŭroj, formatado de JSON/CSV kaj logiko de haŝaj blokoj.
- Malpeza mock PG Wire-respondilo starigita per la aŭskultilo de `pg/net`: klareksa kaj SCRAM-SHA-256-aŭtentigo, `shell -c`, `billing current`, DDL de `tenant create` kontrolataj senŝanĝe, kaj trapaso de `42501`.
- `sslmode=allow`: kiam klarekso estas rifuzita per `28000`, rekonectiĝu kaj altigu al TLS; post eraro en `hash_page` la konekto ankoraŭ povas esti refaruzata.
- Simulu la finpunktojn de PD kaj PG por kontroli, ke `doctor` revenas kun nenula elira kodo kiam Store-oj estas senretaj aŭ tro ŝarĝitaj, kiam mankas la Regiona nombro, aŭ kiam necesa TLS estas rifuzita.
