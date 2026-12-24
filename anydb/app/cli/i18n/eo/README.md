# anydb_cli

`anydb` estas la unuigita komandlinia enirejo de anydb: ĝi estas ne nur pura Rusta interaktiva kliento por PostgreSQL v3, sed ankaŭ kompreza operacia ilo por organizoj, datumbazoj, roloj, kopiado kaj fakturado. La binaria dosiero nomiĝas `anydb`, la crate nomiĝas `anydb_cli`, kaj ĝi intencite evitas dependecon de `app/embed`, por ebligi paralelan konstruadon kun enmetita inĝeno.

La protokola nivelo reuzas rekte la kadrigan formaton kaj TLS-transiron el [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), kiel ankaŭ la kodadon/dekodadon de lanĉpaketoj, SCRAM-SHA-256, `RowDescription` kaj `DataRow` el [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). La klajspacaj kaj sanaspegulaj komandoj aliras tra la PD HTTP API v2, sen devigo lanĉi TiKV-klientan funkciadon.

## Funkciaĵoj

- Sub la ununuka `hio`-funkcia medio, konektoj, TLS kaj PD HTTP-petoj ĉiuj traktatas sur la aktuala nuko; inter la fadenoj ne dividatas stato.
- `clap_args` respondecas pri la komandlinia analizo kaj aŭtomate provizas `--version` / `--help`; ĉiu subkomando havas sian propran helpopaĝon.
- `serde_nt` uzatas por legi NestedText-konfigurojn; la prioritato fiksas: komandlinio > ĉirkaŭa variablo > `.nt`-dosiero > defaŭlto.
- Aŭtentigo subtenas malĉifritan, MD5 kaj SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` kaj `--no-tls` servas por kontroli transportan sekurecon; el tio `--no-tls` havas la plej altan prioritacon.
- Rezultoj unue eldonatas en alineitaj tabeloj, CSV aŭ JSON; en JSON, entjeroj, nombroj kun flua komo kaj booleanoj konservas siajn naturajn tipojn, ĉiuj aliaj valoroj eldonatas kiel ĉenoj.
- Kiam la servilo revenas `42501`, la procezo finiĝas per nelzero elira kodo kaj eldonas uzeblan HINT-mesaĝon.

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
| `--user <USER>` | ensalona rolo, skribebla en `role@org`-formo |
| `--password <PASSWORD>` | pasvorto; se ne provizita, oni legas `PGPASSWORD` |
| `--database <DATABASE>` | Cella datumbazo |
| `--org <ORG>` | sesia organizaĵo; ĝia prioritato superas tiun en `role@org` |
| `--keyspace-prefix <PREFIX>` | klajspaca antaŭsufikso por API v2, defaŭlte `anydb` |
| `--pd <PD>` | PD HTTP-adreso, defaŭlte `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | fortas malĉifritan transporton, ignoras `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; defaŭlte `table` |
| `--config <PATH>` | Legas `.nt`-agorddosieron |

Eksplicite provizita `--keyspace-prefix` transdonatas kiel lanĉparametro `keyspace` al anydbd, kaj samtempe servas por la subkomandoj `keyspace` / `doctor` aliri PD API v2.

La ensalona trasekvo konformas al `pg/server`:

1. `--org` transdonatas per la lanĉparametro `org` kaj `options=-c org=...`.
2. `--user role@org` transdonas la malsimplan rolnomon rekte al la servilo por analizo.
3. TLS SNI uzas `--host`; kiam la atestilo kovras la `<org>.domain`-konvencion, la servilo elanalizos la org-nomon el la plej maldekstra etikedo.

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

`default_org_timeout` funkcias kiel faldavaloro por `statement_timeout` nur kiam la superaj paramtroj ne estas eksplicite indikitaj en `org create` / `org set-timeout`. La CLI ne metas globan malmoleblan limon; la efektive valanta limo estas la plej malgranda nelzero valoro inter la org-, datumbaza-, rola kaj sesia niveloj.

## Subkomandoj

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` povas repete uzi. En interakta reĝimo, frazoj finiĝas per `;`, kaj `\q`, `quit` aŭ `exit` povas fini la sesion. `RowDescription` kaj `DataRow` analiziĝas rekte de la protokola nivelo; la tabula reĝimo kolektas liniojn por kalkuli kolumnarĝon; CSV / JSON-formatoj ankaŭ subtenatas.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` defaŭlte nur plenumas ŝarĝadon; se la klajspaco ne ekzistas, oni aldonu `--auto-create` por sendi `POST /pd/api/v2/keyspaces`-peton. Kiam la stato ne estas `ENABLED`, `state` revenas per nelzero elira kodo.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` plenumas `SET anydb.org` en la nuna sesio, sed tiu agordo ne konserviĝas post la procezoj-elfino; postaj komandoj devas eksplicite transdoni `--org acme`.

Superaj paramtroj subtenas la sufiksojn `ms`, `s`, `m`, `h` kaj `d`, generante `CREATE ORG ... WITH (...)` aŭ `ALTER ORG ... SET (...)`.

### `datumbazo`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Kiam `SET` superas la nuan organizan limon, aŭ kiam la organiza interna limo metas al `0`, la servilo revenas `42501`; la CLI montras tiun eraron originale kaj sugestas malaltigi la valoron aŭ kontakti `OrgAdmin`. `RESET` faras, ke la subniveloj denove heredas la organizan limon.

### `rolo`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roloj ŝovatas en `SYS_META_ROLE` (fizika tabelo 14) kaj izolas laŭ organizaĵoj; roloj kun la sama nomo ne videblas en aliaj organizaĵoj. `--conn-limit` kaj superaj limoj ankaŭ limatas de la organiza limo.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` plenumas klajspacan paĝigon per `ORDER BY <pk>` (t.e. `WHERE (pk...) > (last_pk...)`), fluas laŭlinie kalkulante 256-bitan deterministan XOF-ŝmulkon (`ihash`) per O(1) memoro. Ĉiu bloko komparas linionombrojn kaj ŝmulkon; je la unua malkonordo, ĝi eldonas la kontrolitajn linionombrojn kaj revenas per nelzero elira kodo. `--sslmode` / `--no-tls` aplikiĝas samtempe ambaŭflanke.

### `uzado` / `fakturado`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Legolaj demandoj al `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` kaj `pg_billing_usage_daily`. Kiam la ĝenerala formato estas `table`, `export` aŭtomate revenas al CSV; por eksporti al JSON, uzu `--format json`.

### `kuracisto`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Sinsekve kontrolu la version de PD, la staton de la API v2 ŝlosilspaco, la nombron de Regionoj, la liston de Store-oj (se PD disponigas `slow_score`, kontrolu ankaŭ ĝin), kaj la klar-tekсан konekton kaj la respondon `SSLRequest` ĉe la PostgreSQL-pordo. Se la detekto de PD, TiKV (la nombro de Regionoj aŭ la stato de Store-oj) aŭ PostgreSQL malsukcesas, aŭ se la ŝlosilspaco mankas aŭ estas malŝaltita, se Store-oj estas senretaj aŭ tombigitaj, aŭ se `slow_score` superas 1, la programo redonas nenulan elirĉifron; tamen la kompleta diagnoza eligo estas generata.

## Notoj pri TLS

- `disable`: Sendu nur la klar-tekсан `StartupMessage`.
- `allow`: Unue sendu la klar-tekсан `StartupMessage`; se la servilo rifuzas ĝin (ekzemple per kodo `28000`), rekonectiĝu kaj suprengradigu al TLS per `SSLRequest`. La konduto kongruas kun libpq.
- `prefer`: Unue sendu `SSLRequest`; se la servilo akceptas ĝin, suprengradigu al TLS; se ĝi rifuzas aŭ la manŝakado malsukcesas, revenu al klar-tekса konekto.
- `require`: Suprengradigo al TLS estas deviga, sed atestiloj ne kontrolatas (la semantiko kongruas kun libpq).
- `verify-ca`: Kontrolu la atestilan ĉenon, sed ne la gastonomon; `verify-full`: kontrolu kaj la atestilan ĉenon kaj la gastonomon. Unue legu la radan atestilon el `SSL_CERT_FILE`; se ĝi ne trovatas, sinsekve provu la kutimajn sistemajn atestilpakojn (Debian, RHEL, Alpine kaj aliaj vojoj), kaj fine revenu al la dosierujo `SSL_CERT_DIR`.

## Konataj limigoj

- `repl slot-status` elmontras la originan LSN el `pg_replication_slots`; la fino-al-fina prokrasto de `pgoutput` kaj la `ResolvedTs` de TiKV postulas rektan konekton al la TiKV/CDC-runtimo, kion ĉi tiu CLI ne starigas.
- `doctor` raportas la staton de PD, la ŝlosilspacoj, la totalan nombron de Regionoj, la sanstaton de Store-oj (inkluzive de `slow_score` provizita de PD) kaj la atingeblecon de la PG-pordo; la tabloloka Regiona distribuo kaj la varmpunktodetekto postulas pliajn statistikajn interfacojn de PD.

## Testoj

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testa kovro:

- Parsado de `clap_args`, prioritatoj de la `serde_nt`-agordo, `--sslmode` / `--no-tls` kaj la celformato `role@org`.
- Generado de SQL, analizo daŭrojn, formatado de JSON/CSV kaj logiko de hasa dividado.
- Malpeza PG Wire-simula respondilo konstruita sur la `pg/net`-aŭskultilo: ĝi subtenas klar-tekсан kaj SCRAM-SHA-256-aŭtentigon, `shell -c`, DDL-travirebon de `billing current` kaj `org create`, kaj travirebon de `42501`.
- Kiam `sslmode=allow` estas uzata, post kiam la klar-tekса konekto estas rifuzita pro la eraro `28000`, ĝi rekonectiĝas kaj suprengradigas al TLS; eĉ se okazas la eraro `hash_page`, la konekto restas refaruzata.
- Simulu la finpunktojn de PD kaj PG por kontroli, ĉu `doctor` redonas nenulan elirĉifron kiam Store-oj estas senretaj aŭ troŝarĝitaj, kiam mankas la Regionnombro, aŭ kiam la bezonata TLS estas rifuzita.
