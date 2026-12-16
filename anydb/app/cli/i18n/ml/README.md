# anydb_cli

`anydb` എന്നത് anydb-യുടെ ഏകീകൃത കമാൻഡ്-ലൈൻ പ്രവേശനബിന്ദുവാണ്: PostgreSQL v3-നായുള്ള ശുദ്ധ-Rust ഇന്ററാക്ടീവ് ക്ലയന്റ് എന്ന നിലയിലും സംഘടനകൾ, ഡാറ്റാബേസുകൾ, റോളുകൾ, റെപ്ലിക്കേഷൻ, ബില്ലിങ് എന്നിവയ്ക്കുള്ള ഒറ്റത്താവള ഓപ്പറേഷൻ ഉപകരണമെന്ന നിലയിലും ഇത് പ്രവർത്തിക്കുന്നു. ബൈനറിയുടെ പേര് `anydb` ആണ്, ക്രേറ്റിന്റെ പേര് `anydb_cli` ആണ്; എംബെഡ് ചെയ്ത എഞ്ചിനോടൊപ്പം സമാന്തരമായി ബിൽഡ് ചെയ്യാൻ കഴിയുന്നതിനായി ഇത് മനഃപൂർവം `app/embed`-നെ ആശ്രയിക്കുന്നില്ല.

പ്രോട്ടോക്കോൾ ലെയർ [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)-ലെ ഫ്രെയിമിങ്ങും TLS ട്രാൻസ്പോർട്ടും നേരിട്ട് പുനഃപ്രയോജനപ്പെടുത്തുന്നു; അതുപോലെ [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)-യിലെ സ്റ്റാർട്ടപ്പ് പാക്കറ്റുകൾ, SCRAM-SHA-256, `RowDescription`, `DataRow` എന്നിവയുടെ എൻകോഡിങ്/ഡീകോഡിങ്ങും പുനഃപ്രയോജനപ്പെടുത്തുന്നു. കീസ്പേസ്, ഹെൽത്ത്-ചെക്ക് കമാൻഡുകൾ എന്നിവ PD HTTP API v2 വഴി ആക്സസ് ചെയ്യുന്നതാണ്; TiKV ക്ലയന്റ് റൺടൈം ആരംഭിക്കേണ്ടതില്ല.

## സവിശേഷതകൾ

- ഒറ്റ-കോർ `hio` റൺടൈമിൽ, കണക്ഷനുകൾ, TLS, PD HTTP അഭ്യർത്ഥനകൾ എന്നിവയെല്ലാം നിലവിലെ കോറിൽ തന്നെയാണ് കൈകാര്യം ചെയ്യുന്നത്; ത്രെഡുകൾക്കിടയിൽ പങ്കിടുന്ന സ്റ്റേറ്റ് ഒന്നുമില്ല.
- `clap_args` കമാൻഡ്-ലൈൻ പാർസിങ് കൈകാര്യം ചെയ്യുകയും `--version` / `--help` എന്നിവയുടെ സ്വയംകൃത പിന്തുണ നൽകുകയും ചെയ്യുന്നു; ഓരോ സബ്കമാൻഡിനും സ്വന്തം സമർപ്പിത ഹെൽപ്പ് പേജുണ്ട്.
- `serde_nt` NestedText കോൺഫിഗറേഷൻ വായിക്കുന്നു; പ്രാധാന്യക്രമം കമാൻഡ് ലൈൻ > എൻവയർൺമെന്റ് വേരിയബിളുകൾ > `.nt` > ഡിഫോൾട്ടുകൾ എന്നിങ്ങനെയാണ്.
- അൺക്രിപ്റ്റ്, MD5, SCRAM-SHA-256 (RFC 5802 / 7677) എന്നിവയ്ക്ക് പ്രമാണീകരണം പിന്തുണയ്ക്കുന്നു.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` എന്നവയും `--no-tls` എന്നതും ട്രാൻസ്പോർട്ട് സുരക്ഷ നിയന്ത്രിക്കുന്നു; `--no-tls`-നാണ് ഏറ്റവും ഉയർന്ന പ്രാധാന്യം.
- ഫലങ്ങൾ ഏകീകൃതമായി അലൈൻ ചെയ്ത ടേബിളുകളായോ, CSV ആയോ, JSON ആയോ പുറത്തുവിടുന്നു; JSON-ൽ പൂർണ്ണസംഖ്യകൾ, ഫ്ലോട്ടിങ്-പോയിന്റ് സംഖ്യകൾ, ബൂളിയൻ മൂല്യങ്ങൾ എന്നിവ സ്വന്തം തരങ്ങൾ നിലനിർത്തുന്നു; മറ്റെല്ലാ മൂല്യങ്ങളും സ്ട്രിങ്ങുകളായാണ് പുറത്തുവിടുന്നത്.
- സെർവർ `42501` തിരികെ നൽകുമ്പോൾ, പ്രക്രിയ ശൂന്യമല്ലാത്ത കോഡോടെ അവസാനിക്കുകയും നടപടിയെടുക്കാവുന്ന ഒരു HINT അച്ചടിക്കുകയും ചെയ്യുന്നു.

## ബിൽഡ് ചെയ്യലും റൺ ചെയ്യലും

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

നിങ്ങൾക്ക് ഇത് നേരിട്ട് റൺ ചെയ്യാനും കഴിയും:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ആഗോള ഓപ്ഷനുകൾ

| ഓപ്ഷൻ | വിവരണം |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd വിലാസം, ഡിഫോൾട്ട് `127.0.0.1` |
| `--port <PORT>` | പോർട്ട്, ഡിഫോൾട്ട് `5432` |
| `--user <USER>` | ലോഗിൻ റോൾ; `role@org` എന്ന രീതിയിൽ എഴുതാം |
| `--password <PASSWORD>` | പാസ്‌വേഡ്; നൽകിയിട്ടില്ലെങ്കിൽ `PGPASSWORD` വായിക്കും |
| `--database <DATABASE>` | ലക്ഷ്യ ഡാറ്റാബേസ് |
| `--org <ORG>` | സെഷൻ org; `role@org`-ലുള്ള org-നെക്കാൾ മുൻഗണന നൽകും |
| `--keyspace-prefix <PREFIX>` | API v2 കീസ്പേസ് പ്രീഫിക്സ്, ഡിഫോൾട്ട് `anydb` |
| `--pd <PD>` | PD HTTP വിലാസം, ഡിഫോൾട്ട് `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | `sslmode` അവഗണിച്ച് ക്ലിയർടെക്സ്റ്റ് നിർബന്ധിതമാക്കുക |
| `--format <FORMAT>` | `table`, `json`, `csv`; ഡിഫോൾട്ട് `table` |
| `--config <PATH>` | ഒരു `.nt` കോൺഫിഗറേഷൻ ഫയൽ വായിക്കുന്നു |

സ്പഷ്ടമായി നൽകിയിട്ടുള്ള `--keyspace-prefix` anydbd-യിലേക്ക് `keyspace` സ്റ്റാർട്ടപ്പ് പരാമീറ്ററായി അയക്കപ്പെടുകയും, `keyspace` / `doctor` സബ്കമാൻഡുകൾക്ക് PD API v2-യിലേക്ക് ആക്സസ് ചെയ്യാൻ ഒരേസമയം ഉപയോഗിക്കപ്പെടുകയും ചെയ്യുന്നു.

ലോഗിൻ റൂട്ടിംഗ് `pg/server`-നോട് ഒത്തുചേർത്തിരിക്കുന്നു:

1. `--org` എന്നത് `org` സ്റ്റാർട്ടപ്പ് പരാമീറ്ററിലൂടെയും `options=-c org=...` വഴിയും കൈമാറപ്പെടുന്നു.
2. `--user role@org` എന്നത് സമഗ്ര റോൾ പേര് റെസല്യൂഷനിന് നേരിട്ട് സെർവറിലേക്ക് കൈമാറുന്നു.
3. TLS SNI `--host` ഉപയോഗിക്കുന്നു; ഒരു സർട്ടിഫിക്കേറ്റ് `<org>.domain` പരമ്പരാഗത രീതിയെ മറികടക്കുമ്പോൾ, സെർവർ ഏറ്റവും ഇടതുവശത്തുള്ള ലേബലിൽനിന്ന് org റെസോൾവ് ചെയ്യുന്നു.

## കോൺഫിഗറേഷൻ ഫയലുകൾ

NestedText കോൺഫിഗറേഷൻ ഉദാഹരണം:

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

`default_org_timeout` എന്നത് `org create` / `org set-timeout` എന്നിവയിൽ ടൈമൗട്ട് പരാമീറ്ററുകൾ സ്പഷ്ടമായി നൽകിയിട്ടില്ലെങ്കിൽ മാത്രം `statement_timeout`-ന് ഫാൾബാക്കായി പ്രവർത്തിക്കുന്നു. CLI ഒരു ആഗോള കർശന പരിധി ഏർപ്പെടുത്തുന്നില്ല; org, ഡാറ്റാബേസ്, റോൾ, സെഷൻ എന്നീ ലെയറുകളിലെ പൂജ്യമല്ലാത്ത മൂല്യങ്ങളിൽ ഏറ്റവും ചെറുതാണ് പ്രാബല്യമുള്ള പരിധി.

## സബ്കമാൻഡുകൾ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ആവർത്തിക്കാവുന്നതാണ്. ഇന്ററാക്ടീവ് മോഡിൽ പ്രസ്താവനകൾ `;`-ൽ അവസാനിക്കുന്നു; `\q`, `quit`, അല്ലെങ്കിൽ `exit` എന്നിവ സെഷൻ അവസാനിപ്പിക്കുന്നു. `RowDescription`, `DataRow` എന്നിവ പ്രോട്ടോക്കോൾ ലെയർ നേരിട്ട് പാർസ് ചെയ്യുന്നു; ടേബിൾ മോഡ് കോളം വീതങ്ങൾ കണക്കാക്കാൻ വരികൾ ശേഖരിക്കുന്നു; CSV / JSON എന്നിവയും പിന്തുണയ്ക്കപ്പെടുന്നു.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ഡിഫോൾട്ടായി ലോഡ്-ഓൺലി നടപ്പാക്കുന്നു; keyspace ഇല്ലെങ്കിൽ `POST /pd/api/v2/keyspaces` അഭ്യർത്ഥന അയയ്ക്കാൻ `--auto-create` ചേർക്കുക. സ്റ്റേറ്റ് `ENABLED` അല്ലെങ്കിൽ `state` പൂജ്യമല്ലാത്ത എക്സിറ്റ് കോഡ് തിരികെ നൽകുന്നു.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` നിലവിലെ സെഷനിൽ `SET anydb.org` നിർവഹിക്കുന്നു; പ്രോസസ് അവസാനിച്ച ശേഷം അത് തുടർന്നുനിൽക്കില്ല. തുടർന്നുള്ള കമാൻഡുകൾക്ക് `--org acme` സ്പഷ്ടമായി കൈമാറണം.

ടൈംഔട്ട് പാരാമീറ്ററുകൾ `ms`, `s`, `m`, `h`, `d` എന്നീ സഫിക്സുകൾ പിന്തുണയ്ക്കുന്നു; ഇവ `CREATE ORG ... WITH (...)` അല്ലെങ്കിൽ `ALTER ORG ... SET (...)` ഉൽപ്പാദിപ്പിക്കുന്നു.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` നിലവിലെ org പരിധി കവിയുകയോ intra-org പരിധി `0`-മായി സജ്ജീകരിക്കുകയോ ചെയ്താൽ, സെർവർ `42501` തിരികെ നൽകും; CLI അത് അതേപടി പ്രദർശിപ്പിച്ച് മൂല്യം കുറയ്ക്കാനോ `OrgAdmin`-നെ ബന്ധപ്പെടാനോ നിർദേശിക്കും. `RESET` ചെയ്താൽ ചൈൽഡ് ലെയർ org പരിധി വീണ്ടും പാരമ്പര്യമായി സ്വീകരിക്കും.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

റോളുകൾ `SYS_META_ROLE`-ൽ (ഫിസിക്കൽ ടേബിൾ 14) സംഭരിക്കപ്പെടുകയും org അനുസരിച്ച് വേർതിരിക്കപ്പെടുകയും ചെയ്യുന്നു; ഒരേ പേരുള്ള റോൾ മറ്റ് org-കളിൽ കാണാനാവില്ല. `--conn-limit`-ഉം ടൈംഔട്ട് പരിധികളും org-ന്റെ മേൽപരിധിയാൽ അതുപോലെ നിയന്ത്രിക്കപ്പെടുന്നു.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) വഴി കീസെറ്റ് പേജിനേഷൻ നടത്തുന്നു; ഓരോ റോയും O(1) മെമ്മറിയിൽ സ്ട്രീം ചെയ്ത് 256-ബിറ്റ് നിർണായക XOF ഹാഷ് (`ihash`) കണക്കാക്കുന്നു. ഓരോ ബ്ലോക്കിലും റോ എണ്ണവും ഹാഷും താരതമ്യം ചെയ്യുന്നു; ആദ്യത്തെ വ്യത്യാസം കണ്ടെത്തുമ്പോൾ സ്ഥിരീകരിച്ച റോകളുടെ എണ്ണം പുറത്തുവിടുകയും നോൺ-സീറോ എക്സിറ്റ് കോഡ് തിരികെ നൽകുകയും ചെയ്യും. `--sslmode` / `--no-tls` രണ്ട് അറ്റങ്ങളിലും ഒരേസമയം പ്രയോഗിക്കുന്നു.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, `pg_billing_usage_daily` എന്നിവയിൽ നിന്നുള്ള വായനയ്ക്ക്-മാത്രം ക്വറികൾ. ഗ്ലോബൽ ഫോർമാറ്റ് `table` ആയിരിക്കുമ്പോൾ `export` സ്വയം CSV-യിലേക്ക് മാറും; JSON ആയി എക്സ്പോർട്ട് ചെയ്യാൻ `--format json` ഉപയോഗിക്കുക.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

PD പതിപ്പ്, API v2 keyspace സ്ഥിതി, Region എണ്ണം, Store പട്ടിക (PD നൽകിയിട്ടുണ്ടെങ്കിൽ `slow_score` ഉൾപ്പെടെ), PostgreSQL പോർട്ടിലെ plaintext connectivity, `SSLRequest` പ്രതികരണം എന്നിവ ക്രമാനുഗതമായി പരിശോധിക്കുന്നു. PD, TiKV (Region എണ്ണം അല്ലെങ്കിൽ Store സ്ഥിതി), PostgreSQL പരിശോധനകൾ പരാജയപ്പെടുകയാണെങ്കിൽ, ഒരു keyspace അപ്രത്യക്ഷമോ നിഷ്ക്രിയമോ ആണെങ്കിൽ, ഒരു Store ഓഫ്‌ലൈനോ tombstoned-ോ ആണെങ്കിൽ, അല്ലെങ്കിൽ `slow_score` 1-ൽ കവിയുന്നുവെങ്കിൽ പൂജ്യമല്ലാത്ത exit code തിരികെ നൽകുന്നു; പൂർണ്ണ diagnostic output ഇതിനോടകം ഉത്പാദിപ്പിക്കപ്പെടുന്നു.

## TLS കുറിപ്പുകൾ

- `disable`: plaintext `StartupMessage` മാത്രമേ അയയ്ക്കൂ.
- `allow`: ആദ്യം plaintext `StartupMessage` അയയ്ക്കുന്നു; സെർവർ അത് നിരസിക്കുകയാണെങ്കിൽ (ഉദാ. `28000`), വീണ്ടും കണക്റ്റ് ചെയ്ത് `SSLRequest` വഴി TLS-ലേക്ക് upgrade ചെയ്യുന്നു. libpq-യുമായി പൊരുത്തപ്പെടുന്നു.
- `prefer`: ആദ്യം `SSLRequest` അയയ്ക്കുന്നു; സെർവർ അംഗീകരിച്ചാൽ TLS-ലേക്ക് upgrade ചെയ്യുന്നു, നിരസിക്കുകയോ handshake പരാജയപ്പെടുകയോ ചെയ്താൽ plaintext-ലേക്ക് fallback ചെയ്യുന്നു.
- `require`: TLS upgrade നിർബന്ധമാണ്, എന്നാൽ certificate validate ചെയ്യില്ല (libpq semantics-ുമായി പൊരുത്തപ്പെടുന്നു).
- `verify-ca`: certificate chain validate ചെയ്യുന്നു, hostname validate ചെയ്യുന്നില്ല; `verify-full`: chain-ഉം hostname-ഉം രണ്ടും validate ചെയ്യുന്നു. Root certificate ആദ്യം `SSL_CERT_FILE`-ൽ നിന്ന് വായിക്കുന്നു; അല്ലെങ്കിൽ സാധാരണ system bundles (Debian, RHEL, Alpine, മറ്റ് paths) ക്രമാനുഗതമായി പരിശോധിക്കുന്നു, അവസാനം `SSL_CERT_DIR` directory-ലേക്ക് fallback ചെയ്യുന്നു.

## അറിയപ്പെടുന്ന പരിമിതികൾ

- `repl slot-status` എന്നത് `pg_replication_slots`-ൽ നിന്നുള്ള raw LSN പുറത്തുവിടുന്നു; `pgoutput`-ന്റെയും TiKV `ResolvedTs`-ന്റെയും end-to-end latency-ന് TiKV/CDC runtime-ലേക്ക് നേരിട്ടുള്ള കക്ഷൻ ആവശ്യമാണ്, ഈ CLI അത് സ്ഥാപിക്കുന്നില്ല.
- `doctor` എന്നത് PD, keyspace, മൊത്തം Region എണ്ണം, Store health (PD പുറത്തുവിടുന്ന `slow_score` ഉൾപ്പെടെ), PG port reachability എന്നിവ റിപ്പോർട്ട് ചെയ്യുന്നു; ഓരോ table-ലെയും Region distribution-ഉം hotspot detection-ഉം അധിക PD statistics interfaces ആവശ്യമാണ്.

## പരീക്ഷണങ്ങൾ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

പരീക്ഷണ coverage:

- `clap_args` പാർസിങ്, `serde_nt` കോൺഫിഗറേഷൻ പ്രാധാന്യം, `--sslmode` / `--no-tls`, `role@org` ലക്ഷ്യ ഫോർമാറ്റിങ്.
- SQL ജനറേഷൻ, ദൈർഘ്യ പാർസിങ്, JSON/CSV ഫോർമാറ്റിങ്, ഹാഷ് ചങ്കിങ് ലോജിക്.
- `pg/net` listener-ൽ നിർമിച്ച ഒരു ലഘു mock PG Wire responder: cleartext, SCRAM-SHA-256 authentication, `shell -c`, `billing current`, `org create` DDL pass-through validation, `42501` passthrough.
- `sslmode=allow` എന്നത് plaintext `28000` ഉപയോഗിച്ച് നിരസിക്കപ്പെട്ട ശേഷം വീണ്ടും കണക്റ്റ് ചെയ്ത് TLS-ലേക്ക് upgrade ചെയ്യുന്നു; `hash_page` error-നുശേഷവും connection reuse ചെയ്യാൻ കഴിയുന്ന അവസ്ഥയിൽ തുടരുന്നു.
- ഒരു Store ഓഫ്‌ലൈനിലോ അമിതഭാരത്തിലോ ആയിരിക്കുമ്പോൾ, Region എണ്ണം ലഭ്യമല്ലാത്തപ്പോൾ, അല്ലെങ്കിൽ ആവശ്യമായ TLS നിരസിക്കപ്പെടുമ്പോൾ `doctor` പൂജ്യമല്ലാത്ത എക്സിറ്റ് കോഡ് തിരികെ നൽകുന്നുവെന്ന് സ്ഥിരീകരിക്കുന്നതിനായി PD, PG എൻഡ്‌പോയിന്റുകൾ സിമുലേറ്റ് ചെയ്യുന്നു.
