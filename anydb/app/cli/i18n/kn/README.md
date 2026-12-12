# anydb_cli

`anydb` ಎಂಬುದು anydb ನ ಏಕೀಕೃತ ಕಮಾಂಡ್ ಲೈನ್ ಪ್ರವೇಶ ಬಿಂದುವಾಗಿದೆ: ಇದು ಶುದ್ಧ Rust ನಿರ್ಮಾಣದ PostgreSQL v3 ಇಂಟರ್‌ಅಕ್ಟಿವ್ ಕ್ಲೈಂಟ್ ಆಗಿದ್ದಂತೆಯೇ, ಟೆನೆಂಟ್‌ಗಳು, ಡೇಟಾಬೇಸ್‌ಗಳು, ಪಾತ್ರಗಳು, ರಪ್ಲಿಕೇಷನ್ ಮತ್ತು ಬಿಲ್ಯಿಂಗ್‌ಗೆ ಒಂದೇ ಸ್ಥಾನದ ಕಾರ್ಯಸಾಧ್ಯತೆ ಉಪಕರಣವೂ ಹೌದು. ಬೈನರಿಯ ಹೆಸರು `anydb`, ಕ್ರೇಟ್ ಹೆಸರು `anydb_cli`, ಉದ್ದೇಶಪೂರ್ವಕವಾಗಿ `app/embed` ಮೇಲೆ ಅವಲಂಬನೆ ಇಲ್ಲ, ಆದ್ದರಿಂದ ಅಂತರ್ಗತ ಎಂಜಿನ್‌ನ ಜೊತೆಗೆ ಸಮಾಂತರವಾಗಿ ನಿರ್ಮಿಸಬಹುದು.

ಪ್ರೋಟೋಕಾಲ್ ಪದರ [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) ನ ಫ್ರೇಮಿಂಗ್ ಮತ್ತು TLS ಸಾಗಣೆಯನ್ನು, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) ನ ಸ್ಟಾರ್ಟ್‌ಅಪ್ ಪ್ಯಾಕೆಟ್‌ಗಳನ್ನು, SCRAM-SHA-256, `RowDescription` ಮತ್ತು `DataRow` ಕೋಡ್‌ಡಿಕೋಡಿಂಗ್ ಅನ್ನು ನೇರವಾಗಿ ಪುನರ್‌ಬಳಕೆ ಮಾಡಿಕೊಳ್ಳುತ್ತದೆ. ಕೀಸ್‌ಪೇಸ್ ಮತ್ತು ಪರಿಶೀಲನೆ ಕಮಾಂಡ್‌ಗಳು PD HTTP API v2 ಮೂಲಕ ಪ್ರವೇಶಿಸುತ್ತವೆ; TiKV ಕ್ಲೈಂಟ್ ರನ್‌ಟೈಮ್ ಅನ್ನು ಪ್ರಾರಂಭಿಸಬೇಕೆಂದಿಲ್ಲ.

## ಲಕ್ಷಣಗಳು

- ಏಕ-ಕೋರ್ `hio` ರನ್‌ಟೈಮ್ — ಸಂಪರ್ಕಗಳು, TLS ಮತ್ತು PD HTTP ಅನುಮೋದನೆಗಳು ಒಟ್ಟು ಸದ್ಯದ ಕೋರ್‌ನಲ್ಲಿ ಮುಗಿಯುತ್ತವೆ, ಕ್ರಾಸ್-ಥ್ರೀಡ್ ಹಂಚಿಕೆ ಸ್ಥಿತಿ ಇಲ್ಲ.
- `clap_args` ಕಮಾಂಡ್ ಲೈನ್ ಪಾರ್ಸಿಂಗ್ ಅನ್ನು ನಿರ್ವಹಿಸುತ್ತದೆ, ಸ್ವಯಂಚಾಲಿತ `--version` / `--help` ಬೆಂಬಲಿಸುತ್ತದೆ; ಪ್ರತಿ ಉಪಕಮಾಂಡ್‌ಗೆ ಸ್ವತಂತ್ರ ಸಹಾಯ ಪುಟವಿದೆ.
- `serde_nt` NestedText ಕಾನ್ಫಿಗ್ ಅನ್ನು ಓದುತ್ತದೆ; ಆದ್ಯತೆ ಕಮಾಂಡ್ ಲೈನ್ > ಪರಿಸರ ವೇರಿಯಬಲ್‌ಗಳು > `.nt` > ಮೂಲ ಮೌಲ್ಯಗಳೆಂದು ಏಕರೂಪವಾಗಿದೆ.
- ಪ್ರಮಾಣೀಕರಣವು ಕ್ಲೀರ್‌ಟೆಕ್ಸ್ಟ್, MD5 ಮತ್ತು SCRAM-SHA-256 (RFC 5802 / 7677) ಬೆಂಬಲಿಸುತ್ತದೆ.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ಮತ್ತು `--no-tls` ಸಾಗಣೆ ಸುರಕ್ಷತೆಯನ್ನು ನಿಯಂತ್ರಿಸುತ್ತವೆ; `--no-tls` ಗೆ ಅತ್ಯಧಿಕ ಆದ್ಯತೆ.
- ಫಲಿತಾಂಶಗಳನ್ನು ಸಮರ್ಪಿತ ಟೇಬಲ್‌ಗಳು, CSV ಅಥವಾ JSON ಆಗಿ ಏಕರೂಪವಾಗಿ ಹೊರಹಾಕಲಾಗುತ್ತದೆ; JSON ನಲ್ಲಿ ಪೂರ್ಣಾಂಕ, ಛೇದಮಾನ್ಯ ಮತ್ತು ಸತ್ಯ/ಮಿಥ್ಯ ಮೌಲ್ಯಗಳು ಮೂಲ ಪ್ರಕಾರಗಳನ್ನು ಕಾಪಾಡಿಕೊಳ್ಳುತ್ತವೆ, ಉಳಿದವುಗಳನ್ನು ಸ್ಟ್ರಿಂಗ್ ಆಗಿ ಹೊರಹಾಕಲಾಗುತ್ತದೆ.
- `42501` ಅನ್ನು ಸರ್ವರ್ ವಾಪಸ್ಸಿಸಿದಾಗ, ಪ್ರಕ್ರಿಯೆ ಶೂನ್ಯವಲ್ಲದ ಕೋಡ್‌ನಲ್ಲಿ ನಿರ್ಗಮಿಸಿ ಕಾರ್ಯಸಾಧ್ಯ HINT ಅನ್ನು ಮುದ್ರಿಸುತ್ತದೆ.

## ನಿರ್ಮಾಣ ಮತ್ತು ಚಾಲನೆ

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

ನೇರವಾಗಿ ಚಾಲನೆ ಮಾಡಬಹುದು:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ಸಾರ್ವತ್ರಿಕ ಆಯ್ಕೆಗಳು

| ಆಯ್ಕೆ | ವಿವರಣೆ |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ವಿಳಾಸ, ಮೂಲ `127.0.0.1` |
| `--port <PORT>` | ಪೋರ್ಟ್, ಮೂಲ `5432` |
| `--user <USER>` | ಲಾಗಿನ್ ಪಾತ್ರ, `role@tenant` ಎಂದು ಬರೆಯಬಹುದು |
| `--password <PASSWORD>` | ಪಾಸ್‌ವರ್ಡ್; ನೀಡದಿದ್ದರೆ `PGPASSWORD` ಓದಲಾಗುತ್ತದೆ |
| `--database <DATABASE>` | ಗುರಿ ಡೇಟಾಬೇಸ್ |
| `--tenant <TENANT>` | ಸೆಷನ್ ಟೆನೆಂಟ್; `role@tenant` ನಲ್ಲಿನ ಟೆನೆಂಟ್‌ಗಿಂತ ಆದ್ಯತೆ |
| `--keyspace-prefix <PREFIX>` | API v2 ಕೀಸ್‌ಪೇಸ್ ಪ್ರಿಫಿಕ್ಸ್, ಮೂಲ `anydb` |
| `--pd <PD>` | PD HTTP ವಿಳಾಸ, ಮೂಲ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | ಬಲವಂತ ಪ್ಲೇನ್‌ಟೆಕ್ಸ್ಟ್, `sslmode` ನಿರ್ಲಕ್ಷಿಸುತ್ತದೆ |
| `--format <FORMAT>` | `table`, `json`, `csv`, ಮೂಲ `table` |
| `--config <PATH>` | `.nt` ಕಾನ್ಫಿಗ್ ಫೈಲ್ ಓದು |

ಸ್ಪಷ್ಟವಾಗಿ ನೀಡಿದ `--keyspace-prefix` ಅನ್ನು anydbd ಗೆ ಸ್ಟಾರ್ಟ್‌ಅಪ್ ಪ್ಯಾರಾಮೀಟರ್ `keyspace` ಆಗಿ ಕಳುಹಿಸಲಾಗುತ್ತದೆ, ಅದು `keyspace` / `doctor` ಉಪಕಮಾಂಡ್‌ಗಳೂ PD API v2 ಗೆ ಪ್ರವೇಶಿಸಲು ಬಳಸುತ್ತವೆ.

ಲಾಗಿನ್ ರೌಟಿಂಗ್ `pg/server` ಜೊತೆ ಸಮನ್ವಯವಾಗಿದೆ:

1. `--tenant` ಅನ್ನು ಸ್ಟಾರ್ಟ್‌ಅಪ್ ಪ್ಯಾರಾಮೀಟರ್ `tenant` ಮತ್ತು `options=-c tenant=...` ಮೂಲಕ ಪಟ್ಟೆ ಮಾಡಲಾಗುತ್ತದೆ.
2. `--user role@tenant` ಸಂಯುಕ್ತ ಪಾತ್ರ ಹೆಸ್ರನ್ನು ನೇರವಾಗಿ ಸರ್ವರ್‌ಗೆ ಪರಿಹರಿಸಲು ಕೊಡುತ್ತದೆ.
3. TLS SNI `--host` ಅನ್ನು ಬಳಸುತ್ತದೆ; ಪ್ರಮಾಣಪತ್ರಗಳು `<tenant>.domain` ಒಪ್ಪಂದದ ಪ್ರಕಾರ ಮುಚ್ಚುಮುಟ್ಟಾದಾಗ, ಸರ್ವರ್ ಅತ್ಯಂತ ಎಡದ ಲೇಬಲ್‌ನಿಂದ ಟೆನೆಂಟ್‌ ಅನ್ನು ಗುರುತಿಸುತ್ತದೆ.

## ಕಾನ್ಫಿಗ್ ಫೈಲ್

NestedText ಕಾನ್ಫಿಗ್ ಉದಾಹರಣೆ:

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

`default_tenant_timeout` ಕೇವಲ `tenant create` / `tenant set-timeout` ಯಾವುದೇ ಟೈಮ್‌ಅೌಟ್ ಪ್ಯಾರಾಮೀಟರ್ ಅನ್ನು ಸ್ಪಷ್ಟವಾಗಿ ನೀಡದಿದ್ದಾಗ, `statement_timeout` ಫಾಲ್‌ಬ್ಯಾಕ್ ಆಗಿ ಕಾರ್ಯನಿರ್ವಹಿಸುತ್ತದೆ. CLI ಯಾವುದೇ ಸಾರ್ವತ್ರಿಕ ಗರಿಷ್ಠ ಮಿತಿ ಹೇರುತ್ತಿಲ್ಲ; ಅಂತಿಮ ಮಿತಿ ಟೆನೆಂಟ್, ಡೇಟಾಬೇಸ್, ಪಾತ್ರ ಮತ್ತು ಸೆಷನ್ — ಈ ನಾಲ್ಕು ಪದರಗಳಲ್ಲಿ ಶೂನ್ಯವಲ್ಲದ ಕನಿಷ್ಠ ಮೌಲ್ಯದಿಂದ ನಿರ್ಧರಿಸಲ್ಪಡುತ್ತದೆ.

## ಉಪಕಮಾಂಡ್‌ಗಳು

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ಪುನರ್‌ವರ್ತಿಸಬಹುದಾದದ್ದು. ಇಂಟರ್‌ಅಕ್ಟಿವ್ ಮೋಡ್‌ನಲ್ಲಿ `;` ಆಗಿ ಉತ್ತರದ ಅಂತ್ಯ; `\q`, `quit`, `exit` ನಿರ್ಗಮಿಸಲು. `RowDescription` ಮತ್ತು `DataRow` ಪ್ರೋಟೋಕಾಲ್ ಪದರದಿಂದ ನೇರವಾಗಿ ಪಾರ್ಸಿಂಗ್ ಆಗುತ್ತವೆ; ಟೇಬಲ್ ಮೋಡ್ ಸತರಗಳನ್ನು ಸಂಗ್ರಹಿಸಿ ಸ್ತಂಭ ಅಗಲ ಲೆಕ್ಕಿಸುತ್ತದೆ; CSV / JSON ಕೂಡ ಬೆಂಬಲಿಸಲ್ಪಟ್ಟಿದೆ.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ಮೂಲವಾಗಿ ಕೇವಲ ಲೋಡ್ ಮಾಡುತ್ತದೆ; ಕೊರತೆ ಇದ್ದಾಗ `--auto-create` ಸೇರಿಸಿ `POST /pd/api/v2/keyspaces` ಮೂಲಕ ಹೋಗಿ. ಸ್ಥಿತಿ `ENABLED` ಅಲ್ಲದಿದ್ದಾಗ `state` ಶೂನ್ಯವಲ್ಲದ ನಿರ್ಗಮನ ಕೋಡ್ ವಾಪಸ್ಸಿಸುತ್ತದೆ.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` ಸದ್ಯದ ಸೆಷನ್‌ನಲ್ಲಿ `SET anydb.tenant` ಚಾಲಿಸುತ್ತದೆ, ಪ್ರಕ್ರಿಯೆ ನಿರ್ಗಮಿಸಿದ ನಂತರ ಸಂರಕ್ಷಿತವಾಗುವುದಿಲ್ಲ; ಪರವರ್ತನೆಯ ಕಮಾಂಡ್‌ಗಳಿಗೆ ಸ್ಪಷ್ಟವಾಗಿ `--tenant acme` ಪಟ್ಟೆ ಮಾಡಿ.

ಟೈಮ್‌ಅೌಟ್ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳಿಗೆ `ms`, `s`, `m`, `h`, `d` ಪ್ರತ್ಯೇಕ ಬೆಂಬಲ; ಇವು `CREATE TENANT ... WITH (...)` ಅಥವಾ `ALTER TENANT ... SET (...)` ಉತ್ಪಾದಿಸುತ್ತವೆ.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` ಸದ್ಯದ ಟೆನೆಂಟ್ ಮಿತಿ ಮೀರಿದಾಗ ಅಥವಾ ಟೆನೆಂಟ್ ಒಳಗಿನ ಮಿತಿಯನ್ನು `0` ಆಗಿ ಸೆಟ್ ಮಾಡಿದಾಗ, ಸರ್ವರ್ `42501` ವಾಪಸ್ಸಿಸುತ್ತದೆ; CLI ಅದನ್ನು ಇರುವ ಪ್ರಕಾರ ತೋರಿಸಿ ಮೌಲ್ಯ ಕಡಿಮೆ ಮಾಡೋದು ಅಥವಾ `TenantAdmin` ಸಂಪರ್ಕಿಸಿ ಎಂದು ಸೂಚಿಸುತ್ತದೆ. `RESET` ಉಪ-ಪದರಗಳು ಟೆನೆಂಟ್ ಮಿತಿಯನ್ನು ಮತ್ತೆ ಪಡೆಯಲು ಮಾಡುತ್ತದೆ.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ಪಾತ್ರಗಳು `SYS_META_ROLE` (ಭೌತಿಕ ಟೇಬಲ್ 14) ನಲ್ಲಿ ಸಂಗ್ರಹಿಸಲ್ಪಡುತ್ತವೆ, ಟೆನೆಂಟ್‌ಗಳಾಗಿ ಪ್ರತ್ಯೇಕವಾಗಿವೆ; ಏಕನಾಮದ ಪಾತ್ರವು ಬೇರೆ ಟೆನೆಂಟ್‌ಗಳಲ್ಲಿ ಕಾಣಿಸುವುದಿಲ್ಲ. `--conn-limit` ಮತ್ತು ಟೈಮ್‌ಅೌಟ್ ಮಿತಿಗಳು ಟೆನೆಂಟ್ ಮೇಲ್‌ಮಿತಿಯಿಂದಲೂ ನಿಯಂತ್ರಿತವಾಗಿವೆ.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` ನಿರ್ದಿಷ್ಟ `ORDER BY <pk>` ಅನ್ನು ಅನುಸರಿಸಿ keyset ಪುಟೀಕರಣವನ್ನು ನಿರ್ವಹಿಸುತ್ತದೆ (`WHERE (pk...) > (last_pk...)`), ಸಾಲು ಬೇರೆ ಸಾಲಾಗಿ ಪ್ರವಾಹಿತವಾಗಿ 256-ಬಿಟ್ ನಿರ್ಣಾಯಕ XOF ಹ್ಯಾಶ್ (`ihash`) ಅನ್ನು ಲೆಕ್ಕಹಾಕುತ್ತದೆ; ಮೆಮೊರಿ ಬಳಕೆ O(1). ಪ್ರತಿ ಬ್ಲಾಕ್‌ನಲ್ಲಿ ಸಾಲುಗಳ ಸಂಖ್ಯೆ ಮತ್ತು ಹ್ಯಾಶ್‌ಗಳನ್ನು ಹೋಲಿಸಲಾಗುತ್ತದೆ; ಮೊದಲ ವ್ಯತ್ಯಾಸದಲ್ಲಿ ಪರಿಶೀಲಿಸಲಾದ ಸಾಲುಗಳ ಸಂಖ್ಯೆಯನ್ನು ಹೊರಹಾಕಿ ಶೂನ್ಯವಲ್ಲದ ಎಕ್ಸಿಟ್ ಕೋಡ್ ಅನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ. `--sslmode` / `--no-tls` ಎರಡೂ ತುದಿಗಳಿಗೆ ಏಕಕಾಲದಲ್ಲಿ ಅನ್ವಯಿಸುತ್ತದೆ.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ಮತ್ತು `pg_billing_usage_daily` ಅನ್ನು ಕೇವಲ-ಓದು ಪ್ರಶ್ನೆಗಳಾಗಿ ಪಡೆಯಲಾಗುತ್ತದೆ. `export` ಸಮಗ್ರ ಫಾರ್ಮಾಟ್ ಆಗಿ `table` ಆಗಿರುವಾಗ ಸ್ವಯಂಚಾಲಿತವಾಗಿ CSVಗೆ ಬದಲಾಗುತ್ತದೆ; JSON ಅನ್ನು ರಫ್ತು ಮಾಡಲು `--format json` ಅನ್ನು ಬಳಸಬಹುದು.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

ಕ್ರಮವಾಗಿ PD ಆವೃತ್ತಿ, API v2 keyspace ಸ್ಥಿತಿ, Regionಗಳ ಸಂಖ್ಯೆ, Storeಗಳ ಪಟ್ಟಿ (`slow_score` ಸಹಿತ, PD ಒದಗಿಸಿದರೆ), ಹಾಗೂ PostgreSQL ಪೋರ್ಟ್‌ನ ಸ್ಪಷ್ಟ-ಪಠ್ಯ ಸಂಪರ್ಕಸಾಧ್ಯತೆ ಮತ್ತು `SSLRequest` ಪ್ರತಿಕ್ರಿಯೆಯನ್ನು ಪರಿಶೀಲಿಸಲಾಗುತ್ತದೆ. PD, TiKV (Regionಗಳ ಸಂಖ್ಯೆ ಅಥವಾ Store ಸ್ಥಿತಿ) ಅಥವಾ PostgreSQL ಪತ್ತೆಹಚ್ಚುವಿಕೆ ವಿಫಲವಾದರೆ, ಅಥವಾ keyspace ಅಸ್ತಿತ್ವದಲ್ಲಿಲ್ಲದಿದ್ದರೆ, ಸಕ್ರಿಯವಾಗಿಲ್ಲದಿದ್ದರೆ, Store ಆಫ್‌ಲೈನ್ ಆಗಿದ್ದರೆ, tombstone ಸ್ಥಿತಿಯಲ್ಲಿದ್ದರೆ ಅಥವಾ `slow_score` 1ಕ್ಕಿಂತ ಹೆಚ್ಚಿದ್ದರೆ ಶೂನ್ಯವಲ್ಲದ ಎಕ್ಸಿಟ್ ಕೋಡ್ ಅನ್ನು ಹಿಂತಿರುಗಿಸಲಾಗುತ್ತದೆ; ಆದರೂ ರೋಗನಿರ್ಣಯದ ಪರಿಣಾಮಗಳನ್ನು ಸಂಪೂರ್ಣವಾಗಿ ಹೊರಹಾಕಲಾಗುತ್ತದೆ.

## TLS ವಿವರಣೆ

- `disable`: ಸ್ಪಷ್ಟ-ಪಠ್ಯದ `StartupMessage` ಅನ್ನು ಮಾತ್ರ ಕಳುಹಿಸಲಾಗುತ್ತದೆ.
- `allow`: ಮೊದಲು ಸ್ಪಷ್ಟ-ಪಠ್ಯದ `StartupMessage` ಅನ್ನು ಕಳುಹಿಸಲಾಗುತ್ತದೆ; ಸರ್ವರ್ ನಿರಾಕರಿಸಿದರೆ (ಉದಾ. `28000`), ಮರುಸಂಪರ್ಕಿಸಿ `SSLRequest` ಮೂಲಕ TLSಗೆ ಅಪ್‌ಗ್ರೇಡ್ ಮಾಡಲಾಗುತ್ತದೆ. libpqಗೆ ಹೊಂದಿಕೆಯಾಗುತ್ತದೆ.
- `prefer`: ಮೊದಲು `SSLRequest` ಅನ್ನು ಕಳುಹಿಸಲಾಗುತ್ತದೆ; ಸರ್ವರ್ ಒಪ್ಪಿದರೆ TLSಗೆ ಅಪ್‌ಗ್ರೇಡ್ ಮಾಡಲಾಗುತ್ತದೆ, ನಿರಾಕರಿಸಿದರೆ ಅಥವಾ ಹ್ಯಾಂಡ್‌ಶೇಕ್ ವಿಫಲವಾದರೆ ಸ್ಪಷ್ಟ-ಪಠ್ಯಕ್ಕೆ ಹಿಂದಿರುಗಲಾಗುತ್ತದೆ.
- `require`: TLSಗೆ ಅಪ್‌ಗ್ರೇಡ್ ಮಾಡುವುದು ಕಡ್ಡಾಯ, ಆದರೆ ಪ್ರಮಾಣಪತ್ರಗಳನ್ನು ಪರಿಶೀಲಿಸುವುದಿಲ್ಲ (libpq ಅರ್ಥಕ್ಕೆ ಹೊಂದಿಕೆಯಾಗುತ್ತದೆ).
- `verify-ca`: ಪ್ರಮಾಣಪತ್ರ ಶೃಂಖಲೆಯನ್ನು ಪರಿಶೀಲಿಸಲಾಗುತ್ತದೆ, ಆದರೆ ಹೋಸ್ಟ್‌ನಾಮವನ್ನು ಪರಿಶೀಲಿಸುವುದಿಲ್ಲ; `verify-full`: ಪ್ರಮಾಣಪತ್ರ ಶೃಂಖಲೆ ಮತ್ತು ಹೋಸ್ಟ್‌ನಾಮ ಎರಡನ್ನೂ ಪರಿಶೀಲಿಸಲಾಗುತ್ತದೆ. ಮೂಲ ಪ್ರಮಾಣಪತ್ರವನ್ನು ಮೊದಲು `SSL_CERT_FILE`ನಿಂದ ಓದಲಾಗುತ್ತದೆ; ಅದು ಇಲ್ಲದಿದ್ದರೆ ಸಾಮಾನ್ಯ ಸಿಸ್ಟಂ bundleಗಳನ್ನು (Debian, RHEL, Alpine ಮುಂತಾದ ಪಥಗಳು) ಕ್ರಮವಾಗಿ ಪತ್ತೆಹಚ್ಚಲಾಗುತ್ತದೆ; ಕೊನೆಯಲ್ಲಿ `SSL_CERT_DIR` ಡೈರೆಕ್ಟರಿಗೆ ಹಿಂದಿರುಗಲಾಗುತ್ತದೆ.

## ತಿಳಿದಿರುವ ಮಿತಿಗಳು

- `repl slot-status` ಔಟ್‌ಪುಟ್ `pg_replication_slots`ನ ಮೂಲ LSN ಅನ್ನು ನೀಡುತ್ತದೆ; `pgoutput` ಅಂತ್ಯದಿಂದ ಅಂತ್ಯಕ್ಕೆ ವಿಳಂಬ ಮತ್ತು TiKV `ResolvedTs`ಗೆ TiKV/CDC ರನ್‌ಟೈಮ್‌ಗೆ ನೇರ ಸಂಪರ್ಕ ಅಗತ್ಯವಿದ್ದರೂ, ಈ CLI ಅಂತಹ ಸಂಪರ್ಕವನ್ನು ಸ್ಥಾಪಿಸುವುದಿಲ್ಲ.
- `doctor` PD, keyspace, Regionಗಳ ಒಟ್ಟು ಸಂಖ್ಯೆ, Store ಆರೋಗ್ಯ (PD ಬಹಿರಂಗಪಡಿಸಿದ `slow_score` ಸಹಿತ) ಮತ್ತು PG ಪೋರ್ಟ್‌ನ ಸಂಪರ್ಕಸಾಧ್ಯತೆಯನ್ನು ನೀಡುತ್ತದೆ; ಪ್ರತಿ ಕೋಷ್ಟಕದ Region ವಿತರಣೆ ಮತ್ತು ಹಾಟ್‌ಸ್ಪಾಟ್‌ಗಳಿಗೆ ಹೆಚ್ಚುವರಿ PD ಅಂಕಿಅಂಶಗಳ API ಅಗತ್ಯವಿದೆ.

## ಪರೀಕ್ಷೆ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

ಪರೀಕ್ಷೆಯ ವ್ಯಾಪ್ತಿ:

- `clap_args` ವಿಶ್ಲೇಷಣೆ, `serde_nt` ಕಾನ್ಫಿಗರೇಶನ್ ಆದ್ಯತೆ, `--sslmode` / `--no-tls` ಮತ್ತು `role@tenant` ಗುರಿ ಫಾರ್ಮಾಟಿಂಗ್.
- SQL ರಚನೆ, ಅವಧಿ ವಿಶ್ಲೇಷಣೆ, JSON/CSV ಫಾರ್ಮಾಟಿಂಗ್ ಮತ್ತು ಹ್ಯಾಶ್ ಬ್ಲಾಕಿಂಗ್ ತರ್ಕ.
- `pg/net` ಲಿಸನರ್ ಬಳಸಿ ನಿರ್ಮಿಸಿದ ಸಣ್ಣಪುಟ್ಟ mock PG Wire ಪ್ರತಿಕ್ರಿಯಾಕಾರ: cleartext ಮತ್ತು SCRAM-SHA-256 ಪ್ರಮಾಣೀಕರಣ, `shell -c`, `billing current`, `tenant create` DDLಗಳನ್ನು ಮೂಲ ರೂಪದಲ್ಲೇ ಪರಿಶೀಲಿಸುವುದು, ಹಾಗೂ `42501` ಪಾಸ್‌ಥ್ರೂ.
- `sslmode=allow` ಸ್ಪಷ್ಟ-ಪಠ್ಯವನ್ನು `28000` ನಿರಾಕರಿಸಿದ ನಂತರ ಮರುಸಂಪರ್ಕಿಸಿ TLSಗೆ ಅಪ್‌ಗ್ರೇಡ್ ಮಾಡುತ್ತದೆ; `hash_page` ದೋಷದ ನಂತರವೂ ಸಂಪರ್ಕವನ್ನು ಮರುಬಳಕೆ ಮಾಡಬಹುದು.
- PD ಮತ್ತು PG ಎಂಡ್‌ಪಾಯಿಂಟ್‌ಗಳನ್ನು ಅನುಕರಿಸಿ, ಆಫ್‌ಲೈನ್ ಅಥವಾ ಹೆಚ್ಚಿನ ಲೋಡ್‌ನಲ್ಲಿರುವ Storeಗಳು, ಅಸ್ತಿತ್ವದಲ್ಲಿಲ್ಲದ Regionಗಳ ಸಂಖ್ಯೆ, ಅಗತ್ಯ TLS ನಿರಾಕರಿಸಲ್ಪಟ್ಟ ಸಂದರ್ಭಗಳಲ್ಲಿ `doctor` ಶೂನ್ಯವಲ್ಲದ ಎಕ್ಸಿಟ್ ಕೋಡ್ ಅನ್ನು ಹಿಂತಿರುಗಿಸುವುದನ್ನು ಪರಿಶೀಲಿಸಲಾಗುತ್ತದೆ.
