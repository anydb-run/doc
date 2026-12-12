# anydb_cli

`anydb` എന്നത് anydb-യുടെ ഏകീകൃത കമാൻഡ്-ലൈൻ പ്രവേശനബിന്ദുവാണ്: അത് ശുദ്ധ Rust-ൽ നിർമിച്ച PostgreSQL v3 ഇന്ററാക്ടീവ് ക്ലയന്റ് മാത്രമല്ല, ടെനന്റ്, ഡാറ്റാബേസ്, റോൾ, റെപ്ലിക്കേഷൻ, ബില്ലിങ് എന്നിവയ്ക്കുള്ള ഏകവിശ്രമ ഓപ്പറേഷൻ-മെയിന്റനൻസ് ഉപകരണം കൂടിയാണ്. ബൈനറിയുടെ പേര് `anydb` ആണ്, crate-ന്റെ പേര് `anydb_cli` ആണ്; `app/embed`-നെ മനഃപൂർവം ആശ്രയിക്കാത്തതിനാൽ എംബെഡഡ് എഞ്ചിനോടൊപ്പം സമാന്തരമായി ബിൽഡ് ചെയ്യാം.

പ്രോട്ടോക്കോൾ ലെയർ [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)-ലെ ഫ്രെയിം വിഭജനവും TLS ട്രാൻസ്മിഷനും, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)-ലെ സ്റ്റാർട്ടപ്പ് പാക്കറ്റും SCRAM-SHA-256-ഉം `RowDescription`, `DataRow` എന്നിവയുടെ എൻകോഡിങ്/ഡീകോഡിങ്ങും നേരിട്ട് പുനഃഉപയോഗിക്കുന്നു. keyspace-ഉം പരിശോധനാ കമാൻഡുകളും PD HTTP API v2 വഴി ആക്സസ് ചെയ്യുന്നതിനാൽ TiKV ക്ലയന്റ് റൺടൈം ആരംഭിക്കേണ്ടതില്ല.

## സവിശേഷതകൾ

- സിംഗിൾ-കോർ `hio` റൺടൈമിൽ കണക്ഷനുകളും TLS-ഉം PD HTTP അഭ്യർത്ഥനകളും നിലവിലെ കോറിൽ തന്നെ പൂർത്തിയാക്കുന്നു; ത്രെഡുകൾക്കിടയിൽ പങ്കിടുന്ന സ്റ്റേറ്റ് ഇല്ല.
- `clap_args` കമാൻഡ്-ലൈൻ പാർസിങ് നിർവഹിക്കുകയും സ്വയമേവ `--version` / `--help` പിന്തുണയ്ക്കുകയും ചെയ്യുന്നു; ഓരോ സബ്കമാൻഡിനും സ്വതന്ത്ര സഹായപേജുണ്ട്.
- `serde_nt` NestedText കോൺഫിഗറേഷൻ വായിക്കുന്നു; പ്രാധാന്യക്രമം സ്ഥിരമാണ്: കമാൻഡ്-ലൈൻ > എൻവയർൺമെന്റ് വേരിയബിളുകൾ > `.nt` > ഡിഫോൾട്ട് മൂല്യങ്ങൾ.
- പ്രാമാണീകരണത്തിന് cleartext, MD5, SCRAM-SHA-256 (RFC 5802 / 7677) എന്നിവ പിന്തുണയ്ക്കുന്നു.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` എന്നതും `--no-tls` എന്നതും ട്രാൻസ്മിഷൻ സുരക്ഷ നിയന്ത്രിക്കുന്നു; `--no-tls`-നാണ് ഏറ്റവും ഉയർന്ന പ്രാധാന്യം.
- ഫലങ്ങൾ ഏകീകൃതമായി അലൈൻ ചെയ്ത ടേബിൾ, CSV, JSON എന്നിവയിൽ ഔട്ട്പുട്ട് ചെയ്യുന്നു; JSON-ൽ പൂർണ്ണസംഖ്യകൾ, ഫ്ലോട്ടുകൾ, ബൂളിയൻ മൂല്യങ്ങൾ എന്നിവയുടെ നേറ്റീവ് ടൈപ്പുകൾ നിലനിർത്തുകയും ബാക്കിയുള്ളവ സ്ട്രിങ്ങുകളായി ഔട്ട്പുട്ട് ചെയ്യുകയും ചെയ്യുന്നു.
- `42501` സർവർ തിരികെ നൽകുമ്പോൾ, പ്രോസസ് നോൺ-സീറോ എക്സിറ്റ് കോഡോടെ പുറത്തുകടക്കുകയും പ്രവർത്തനക്ഷമമായ HINT പ്രിന്റ് ചെയ്യുകയും ചെയ്യുന്നു.

## ബിൽഡും റണ്ണും

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

നേരിട്ട് ഇങ്ങനെ റൺ ചെയ്യാം:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ഗ്ലോബൽ ഓപ്ഷനുകൾ

| ഓപ്ഷൻ | വിവരണം |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd വിലാസം; ഡിഫോൾട്ട് `127.0.0.1` |
| `--port <PORT>` | പോർട്ട്; ഡിഫോൾട്ട് `5432` |
| `--user <USER>` | ലോഗിൻ റോൾ; `role@tenant` എന്ന രൂപത്തിൽ എഴുതാം |
| `--password <PASSWORD>` | പാസ്വേഡ്; നൽകിയിട്ടില്ലെങ്കിൽ `PGPASSWORD` വായിക്കും |
| `--database <DATABASE>` | ലക്ഷ്യ ഡാറ്റാബേസ് |
| `--tenant <TENANT>` | സെഷൻ ടെനന്റ്; `role@tenant`-ലെ ടെനന്റിനെക്കാൾ പ്രാധാന്യം ഉയർന്നതാണ് |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace പ്രീഫിക്സ്; ഡിഫോൾട്ട് `anydb` |
| `--pd <PD>` | PD HTTP വിലാസം; ഡിഫോൾട്ട് `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | നിർബന്ധമായും ക്ലിയർടെക്സ്റ്റ് ഉപയോഗിക്കുക; `sslmode` അവഗണിക്കുക |
| `--format <FORMAT>` | `table`, `json`, `csv`; ഡിഫോൾട്ട് `table` |
| `--config <PATH>` | `.nt` കോൺഫിഗറേഷൻ ഫയൽ വായിക്കുക |

വ്യക്തമായി നൽകിയ `--keyspace-prefix` സ്റ്റാർട്ടപ്പ് പാരാമീറ്ററായ `keyspace` എന്ന പേരിൽ anydbd-യിലേക്ക് അയയ്ക്കുകയും അതോടൊപ്പം `keyspace` / `doctor` സബ്കമാൻഡുകൾക്ക് PD API v2 ആക്സസ് ചെയ്യാൻ നൽകുകയും ചെയ്യുന്നു.

ലോഗിൻ റൂട്ടിങ് `pg/server`-നോട് പൊരുത്തപ്പെടുന്നു:

1. `--tenant` സ്റ്റാർട്ടപ്പ് പാരാമീറ്ററായ `tenant`-ഉം `options=-c tenant=...` ഉപയോഗിച്ചും കൈമാറുന്നു.
2. `--user role@tenant` സംയുക്ത റോൾനാമം നേരിട്ട് സർവറിന് പാർസ് ചെയ്യാൻ ഏൽപ്പിക്കുന്നു.
3. TLS SNI-യ്ക്ക് `--host` ഉപയോഗിക്കുന്നു; സർട്ടിഫിക്കേറ്റ് `<tenant>.domain` എന്ന കൺവെൻഷൻ പാലിച്ച് ഓവർറൈറ്റ് ചെയ്യുമ്പോൾ, സർവർ ഏറ്റവും ഇടതുവശത്തുള്ള ലേബൽ ഉപയോഗിച്ച് ടെനന്റ് നിർണയിക്കും.

## കോൺഫിഗറേഷൻ ഫയലുകൾ

NestedText കോൺഫിഗറേഷൻ ഉദാഹരണം:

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

`default_tenant_timeout` എന്നത് `tenant create` / `tenant set-timeout` എന്നിവയിൽ വ്യക്തമായി ഏതെങ്കിലും ടൈമൗട്ട് പാരാമീറ്റർ നൽകിയിട്ടില്ലെങ്കിൽ മാത്രം `statement_timeout`-ന്റെ ബാക്കപ്പായി ഉപയോഗിക്കുന്നു. CLI യാതൊരു ഗ്ലോബൽ കർശന പരിധിയും ഏർപ്പെടുത്തുന്നില്ല; അന്തിമ പരിധി ടെനന്റ്, ഡാറ്റാബേസ്, റോൾ, സെഷൻ എന്നീ നാല് നിലകളിലെ നോൺ-സീറോ മൂല്യങ്ങളിൽ ഏറ്റവും ചെറുതായതാണ്.

## സബ്കമാൻഡുകൾ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ആവർത്തിച്ച് ഉപയോഗിക്കാം. ഇന്ററാക്ടീവ് മോഡിൽ `;` വാക്യം അവസാനിപ്പിക്കുന്നു; `\q`, `quit`, `exit` എന്നിവ പുറത്തുകടക്കുന്നു. `RowDescription`, `DataRow` എന്നിവ നേരിട്ട് പ്രോട്ടോക്കോൾ ലെയർ പാർസ് ചെയ്യുന്നു; ടേബിൾ മോഡ് കോളങ്ങളുടെ വീതം കണക്കാക്കാൻ റോക്കൾ ശേഖരിക്കും; CSV / JSON എന്നിവയും ഇതേ രീതിയിൽ പിന്തുണയ്ക്കുന്നു.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ഡിഫോൾട്ടായി ലോഡ് മാത്രം ചെയ്യുന്നു; അത് ഇല്ലെങ്കിൽ `--auto-create` ചേർത്ത് `POST /pd/api/v2/keyspaces` വഴി പ്രവർത്തിപ്പിക്കും. `state` സ്റ്റേറ്റ് `ENABLED` അല്ലാത്തപ്പോൾ നോൺ-സീറോ എക്സിറ്റ് കോഡ് തിരികെ നൽകും.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` നിലവിലെ സെഷനിൽ `SET anydb.tenant` നിർവഹിക്കുന്നു; പ്രോസസ് പുറത്തുകടക്കുമ്പോൾ അത് സൂക്ഷിച്ചുവെക്കുന്നില്ല. തുടർന്നുള്ള കമാൻഡുകൾക്ക് വ്യക്തമായി `--tenant acme` നൽകണം.

ടൈമൗട്ട് പാരാമീറ്ററുകൾക്ക് `ms`, `s`, `m`, `h`, `d` എന്നീ സഫിക്സുകൾ പിന്തുണയ്ക്കുന്നു; ഇവ `CREATE TENANT ... WITH (...)` അല്ലെങ്കിൽ `ALTER TENANT ... SET (...)` ആയി ജനറേറ്റ് ചെയ്യുന്നു.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` നിലവിലെ ടെനന്റിന്റെ പരിധി കവിയുകയോ ടെനന്റിനുള്ളിലെ പരിധി `0` ആക്കുകയോ ചെയ്യുമ്പോൾ, സർവർ `42501` തിരികെ നൽകും; CLI അത് അതേപടി പ്രദർശിപ്പിക്കുകയും മൂല്യം കുറയ്ക്കാനോ `TenantAdmin`-നെ ബന്ധപ്പെടാനോ നിർദേശിക്കുകയും ചെയ്യുന്നു. `RESET` ഉപയോഗിച്ച് ഉപനിലകൾ ടെനന്റിന്റെ പരിധി വീണ്ടും പാരമ്പര്യമായി സ്വീകരിക്കും.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

റോളുകൾ `SYS_META_ROLE`-ൽ (ഫിസിക്കൽ ടേബിൾ 14) സൂക്ഷിക്കുകയും ടെനന്റ് അനുസരിച്ച് വേർതിരിക്കുകയും ചെയ്യുന്നു; ഒരേ പേരുള്ള റോളുകൾ മറ്റു ടെനന്റുകളിൽ കാണാനാവില്ല. `--conn-limit`-ഉം ടൈമൗട്ട് പരിധികളും ടെനന്റിന്റെ മേൽപരിധിയാൽ നിയന്ത്രിക്കപ്പെടുന്നു.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` അനുസരിച്ച് കീസെറ്റ് പേജിന്റേഷൻ നടത്തുന്നു (`WHERE (pk...) > (last_pk...)`), ഓരോ വരിയായി സ്ട്രീം ചെയ്ത് 256-ബിറ്റ് നിർണായക XOF ഹാഷ് (`ihash`) കണക്കാക്കുന്നു; മെമ്മറി ഉപയോഗം O(1) ആണ്. ഓരോ ബ്ലോക്കിലെയും വരികളുടെ എണ്ണവും ഹാഷും താരതമ്യം ചെയ്യുകയും ആദ്യത്തെ വ്യത്യാസം കണ്ടെത്തിയപ്പോൾ പരിശോധിച്ച വരികളുടെ എണ്ണം പുറത്തുവിട്ട് ശൂന്യമല്ലാത്ത എക്സിറ്റ് കോഡ് തിരികെ നൽകുകയും ചെയ്യുന്നു. `--sslmode` / `--no-tls` രണ്ട് വശങ്ങളിലും ഒരേസമയം പ്രാബല്യത്തിലാകും.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, `pg_billing_usage_daily` എന്നിവയുടെ വായനാമാത്ര ക്വറികൾ. `export`-ന്റെ ആഗോള ഫോർമാറ്റ് `table` ആയിരിക്കുമ്പോൾ അത് സ്വയം CSV-യിലേക്ക് മാറും; JSON എക്സ്പോർട്ട് ചെയ്യാൻ `--format json` ഉപയോഗിക്കാം.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

ക്രമമായി PD പതിപ്പ്, API v2 keyspace സ്ഥിതി, Region-കളുടെ എണ്ണം, Store പട്ടിക (`slow_score` ഉൾപ്പെടെ, PD അത് ലഭ്യമാക്കുന്നുവെങ്കിൽ), PostgreSQL പോർട്ടിലെ പ്ലെയിൻ‌ടെക്സ്റ്റ് കണക്റ്റിവിറ്റി, `SSLRequest` പ്രതികരണം എന്നിവ പരിശോധിക്കുന്നു. PD, TiKV (Region-കളുടെ എണ്ണം അല്ലെങ്കിൽ Store സ്ഥിതി), അല്ലെങ്കിൽ PostgreSQL പരിശോധന പരാജയപ്പെട്ടാലും; keyspace ഇല്ലാത്തത്, സജീവമല്ലാത്തത്, Store ഓഫ്‌ലൈനായത്, ടോംബ്‌സ്റ്റോൺ ആയത്, അല്ലെങ്കിൽ `slow_score` 1-ൽ കൂടുതലായിരിക്കുന്നത് തുടങ്ങിയ സാഹചര്യങ്ങളിലും ശൂന്യമല്ലാത്ത എക്സിറ്റ് കോഡ് തിരികെ നൽകും; എന്നാൽ രോഗനിർണയ ഫലങ്ങൾ പൂർണമായി പുറത്തുവിടും.

## TLS വിശദീകരണം

- `disable`: പ്ലെയിൻ‌ടെക്സ്റ്റ് `StartupMessage` മാത്രം അയയ്ക്കുന്നു.
- `allow`: ആദ്യം പ്ലെയിൻ‌ടെക്സ്റ്റ് `StartupMessage` അയയ്ക്കുന്നു; സെർവർ നിരസിക്കുകയാണെങ്കിൽ (`28000` പോലെ) പുനഃകണക്റ്റ് ചെയ്ത് `SSLRequest` വഴി TLS-ലേക്ക് അപ്‌ഗ്രേഡ് ചെയ്യുന്നു. libpq-യുമായി പൊരുത്തപ്പെടുന്നു.
- `prefer`: ആദ്യം `SSLRequest` അയയ്ക്കുന്നു; സെർവർ അംഗീകരിച്ചാൽ TLS-ലേക്ക് അപ്‌ഗ്രേഡ് ചെയ്യുകയും നിരസിക്കുകയോ ഹാൻഡ്‌ഷേക്ക് പരാജയപ്പെടുകയോ ചെയ്താൽ പ്ലെയിൻ‌ടെക്സ്റ്റിലേക്ക് തിരികെ മാറുകയും ചെയ്യുന്നു.
- `require`: TLS-ലേക്ക് അപ്‌ഗ്രേഡ് ചെയ്യേണ്ടത് നിർബന്ധമാണ്; എന്നാൽ സർട്ടിഫിക്കറ്റ് പരിശോധിക്കില്ല (libpq-യുടെ സെമാന്റിക്കുമായി പൊരുത്തപ്പെടുന്നു).
- `verify-ca`: സർട്ടിഫിക്കറ്റ് ചെയിൻ മാത്രം പരിശോധിക്കുകയും ഹോസ്റ്റ്‌നാമം പരിശോധിക്കാതിരിക്കുകയും ചെയ്യുന്നു; `verify-full`: സർട്ടിഫിക്കറ്റ് ചെയിനും ഹോസ്റ്റ്‌നാമവും രണ്ടും പരിശോധിക്കുന്നു. റൂട്ട് സർട്ടിഫിക്കറ്റ് ആദ്യം `SSL_CERT_FILE`-ൽ നിന്ന് വായിക്കും; അതില്ലെങ്കിൽ Debian, RHEL, Alpine തുടങ്ങിയവയിലെ സാധാരണ സിസ്റ്റം ബണ്ടൽ പാതകൾ ക്രമമായി പരിശോധിക്കും; അവസാനം `SSL_CERT_DIR` ഡയറക്ടറിയിലേക്ക് തിരികെ മാറും.

## അറിയപ്പെട്ട പരിധികൾ

- `repl slot-status` `pg_replication_slots`-ന്റെ യഥാർഥ LSN പുറത്തുവിടുന്നു; `pgoutput`-ന്റെ എൻഡ്-ടു-എൻഡ് വൈകിപ്പും TiKV-യുടെ `ResolvedTs`-ഉം നിർണയിക്കാൻ TiKV/CDC റൺടൈമുമായി നേരിട്ടുള്ള കണക്ഷൻ ആവശ്യമാണ്; ഈ CLI ആ കണക്ഷൻ സൃഷ്ടിക്കുന്നില്ല.
- `doctor` PD, keyspace, Region-കളുടെ ആകെ എണ്ണം, Store ആരോഗ്യാവസ്ഥ (PD വെളിപ്പെടുത്തുന്ന `slow_score` ഉൾപ്പെടെ), PG പോർട്ട് എത്തിച്ചേരാവുന്നതാണോ എന്നിവ നൽകുന്നു; ഓരോ ടേബിളിലെയും Region വിതരണവും ഹോട്ട്‌സ്പോട്ടുകളും അറിയാൻ അധിക PD സ്റ്റാറ്റിസ്റ്റിക്സ് ഇന്റർഫേസുകൾ ആവശ്യമാണ്.

## പരീക്ഷണം

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

പരീക്ഷണ വ്യാപ്തി:

- `clap_args` പാർസിങ്, `serde_nt` കോൺഫിഗറേഷൻ പ്രാധാന്യക്രമം, `--sslmode` / `--no-tls`, `role@tenant` ലക്ഷ്യ ഫോർമാറ്റിങ് എന്നിവ.
- SQL ജനറേഷൻ, സമയാവധി പാർസിങ്, JSON/CSV ഫോർമാറ്റിങ്, ഹാഷ് ബ്ലോക്ക് ലോജിക് എന്നിവ.
- `pg/net` ലിസണർ ഉപയോഗിച്ച് നിർമിച്ച ലഘു mock PG Wire പ്രതികരണകർത്താവ്: cleartext-ഉം SCRAM-SHA-256-ഉം അധിനിഷ്ഠ, `shell -c`, `billing current`, `tenant create` DDL എന്നിവയുടെ യഥാർത്ഥ പരിശോധന, കൂടാതെ `42501` പാസ്‌ത്രൂ എന്നിവ.
- `sslmode=allow` ഉപയോഗിക്കുമ്പോൾ പ്ലെയിൻ‌ടെക്സ്റ്റ് `28000` നിരസിച്ച ശേഷം പുനഃകണക്റ്റ് ചെയ്ത് TLS-ലേക്ക് അപ്‌ഗ്രേഡ് ചെയ്യുന്നു; `hash_page` തെറ്റ് സംഭവിച്ച ശേഷവും കണക്ഷൻ പുനഃപ്രയോജനപ്പെടുത്താം.
- PD, PG എൻഡ്‌പോയിന്റുകൾ സിമുലേറ്റ് ചെയ്ത് ഓഫ്‌ലൈൻ അല്ലെങ്കിൽ അധികഭാരമുള്ള Store, ഇല്ലാത്ത Region എണ്ണം, നിർബന്ധിത TLS നിരസിക്കപ്പെട്ട സാഹചര്യങ്ങളിൽ `doctor` ശൂന്യമല്ലാത്ത എക്സിറ്റ് കോഡ് തിരികെ നൽകുന്നുവെന്ന് സ്ഥിരീകരിക്കുന്നു.
