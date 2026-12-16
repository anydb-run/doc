# anydb_cli

`anydb` ಎಂಬುದು anydbಗಾಗಿ ಏಕೀಕೃತ ಕಮಾಂಡ್-ಲೈನ್ ಪ್ರವೇಶಬಿಂದುವಾಗಿದೆ: ಇದು PostgreSQL v3ಗಾಗಿ ಶುದ್ಧ-Rust ಇಂಟರ್‌ಯಾಕ್ಟಿವ್ ಕ್ಲೈಂಟ್ ಆಗಿರುವುದರ ಜೊತೆಗೆ ಸಂಸ್ಥೆಗಳು, ಡೇಟಾಬೇಸ್‌ಗಳು, ಪಾತ್ರಗಳು, ಪ್ರತಿಕೃತೀಕರಣ ಮತ್ತು ಬಿಲ್ಲಿಂಗ್‌ಗಾಗಿ ಒಂದೇ ಸ್ಥಳದಲ್ಲಿ ಎಲ್ಲಾ ಕಾರ್ಯಾಚರಣೆಗಳನ್ನು ನಿರ್ವಹಿಸುವ ಸಾಧನವೂ ಆಗಿದೆ. ಈ ಬೈನರಿಯ ಹೆಸರು `anydb`, ಕ್ರೇಟ್‌ನ ಹೆಸರು `anydb_cli`; ಅಂತರ್ನಿಹಿತ ಎಂಜಿನ್‌ನೊಂದಿಗೆ ಸಮಕಾಲಿಕವಾಗಿ ನಿರ್ಮಿಸಲು ಸಾಧ್ಯವಾಗುವಂತೆ ಇದು ಉದ್ದೇಶಪೂರ್ವಕವಾಗಿ `app/embed` ಅನ್ನು ಅವಲಂಬಿಸುವುದಿಲ್ಲ.

ಪ್ರೋಟೋಕಾಲ್ ಪದರವು [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)ನಿಂದ ಫ್ರೇಮಿಂಗ್ ಮತ್ತು TLS ಸಾರಣೆಯನ್ನು ನೇರವಾಗಿ ಮರುಬಳಕೆ ಮಾಡುತ್ತದೆ; ಅದೇ ರೀತಿ [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)ನಿಂದ ಸ್ಟಾರ್ಟ್‌ಅಪ್ ಪ್ಯಾಕೆಟ್‌ಗಳು, SCRAM-SHA-256, `RowDescription` ಮತ್ತು `DataRow` ಎನ್‌ಕೋಡಿಂಗ್/ಡಿಕೋಡಿಂಗ್‌ಗಳನ್ನು ಬಳಸುತ್ತದೆ. ಕೀಸ್ಪೇಸ್ ಮತ್ತು ಆರೋಗ್ಯ-ಪರಿಶೀಲನೆ ಕಮಾಂಡ್‌ಗಳನ್ನು PD HTTP API v2 ಮೂಲಕ ಪ್ರವೇಶಿಸಬಹುದು; ಇವುಗಳಿಗೆ TiKV ಕ್ಲೈಂಟ್ ರನ್‌ಟೈಮ್ ಅನ್ನು ಪ್ರಾರಂಭಿಸುವ ಅಗತ್ಯವಿಲ್ಲ.

## ವೈಶಿಷ್ಟ್ಯಗಳು

- ಏಕ-ಕೋರ್ `hio` ರನ್‌ಟೈಮ್‌ನಲ್ಲಿ, ಕನೆಕ್ಷನ್‌ಗಳು, TLS ಮತ್ತು PD HTTP ಅನುರೋಧಗಳನ್ನು ಪ್ರಸ್ತುತ ಕೋರ್‌ನಲ್ಲಿಯೇ ನಿರ್ವಹಿಸಲಾಗುತ್ತದೆ; ಥ್ರೆಡ್‌ಗಳ ನಡುವೆ ಯಾವುದೇ ಹಂಚಿಕೆಯ ಸ್ಥಿತಿ ಇರುವುದಿಲ್ಲ.
- `clap_args` ಕಮಾಂಡ್-ಲೈನ್ ಪಾರ್ಸಿಂಗ್ ಅನ್ನು ನಿರ್ವಹಿಸುತ್ತದೆ ಮತ್ತು ಸ್ವಯಂಚಾಲಿತ `--version` / `--help` ಅನ್ನು ಬೆಂಬಲಿಸುತ್ತದೆ; ಪ್ರತಿಯೊಂದು ಉಪಕಮಾಂಡ್‌ಗೂ ಅದರದೇ ಆದ ಸಮರ್ಪಿತ ಸಹಾಯ ಪುಟವಿದೆ.
- `serde_nt` NestedText ಕಾನ್ಫಿಗರೇಶನ್ ಅನ್ನು ಓದುತ್ತದೆ; ಆದ್ಯತೆಯ ಕ್ರಮವು ಕಮಾಂಡ್ ಲೈನ್ > ಪರಿಸರ ಚರಗಳು > `.nt` > ಡೀಫಾಲ್ಟ್‌ಗಳು ಎಂದು ನಿಶ್ಚಿತವಾಗಿದೆ.
- ಪ್ರಮಾಣೀಕರಣವು ಕ್ಲಿಯರ್‌ಟೆಕ್ಸ್ಟ್, MD5 ಮತ್ತು SCRAM-SHA-256 (RFC 5802 / 7677) ಅನ್ನು ಬೆಂಬಲಿಸುತ್ತದೆ.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ಮತ್ತು `--no-tls` ಸಾರಣೆ ಸುರಕ್ಷತೆಯನ್ನು ನಿಯಂತ್ರಿಸುತ್ತವೆ; `--no-tls`ಗೆ ಅತ್ಯಧಿಕ ಆದ್ಯತೆ ಇದೆ.
- ಫಲಿತಾಂಶಗಳನ್ನು ಸರಿಯಾಗಿ ಜೋಡಿಸಲಾದ ಕೋಷ್ಟಕಗಳು, CSV ಅಥವಾ JSON ಆಗಿ ಏಕರೂಪವಾಗಿ ಔಟ್‌ಪುಟ್ ಮಾಡಲಾಗುತ್ತದೆ; JSONನಲ್ಲಿ ಪೂರ್ಣಾಂಕಗಳು, ದಶಮಲವ ಸಂಖ್ಯೆಗಳು ಮತ್ತು ಬೂಲಿಯನ್ ಮೌಲ್ಯಗಳು ತಮ್ಮ ಮೂಲ ಪ್ರಕಾರಗಳನ್ನು ಉಳಿಸಿಕೊಳ್ಳುತ್ತವೆ, ಆದರೆ ಉಳಿದ ಎಲ್ಲಾ ಮೌಲ್ಯಗಳನ್ನು ಸ್ಟ್ರಿಂಗ್‌ಗಳಾಗಿ ಹೊರಹಾಕಲಾಗುತ್ತದೆ.
- ಸರ್ವರ್ `42501` ಅನ್ನು ಹಿಂತಿರುಗಿಸಿದಾಗ, ಪ್ರಕ್ರಿಯೆಯು ಶೂನ್ಯವಲ್ಲದ ಕೋಡ್‌ನೊಂದಿಗೆ ನಿಂತು, ಕ್ರಮಕೈಗೊಳ್ಳಲು ಸಾಧ್ಯವಾದ HINT ಅನ್ನು ಮುದ್ರಿಸುತ್ತದೆ.

## ನಿರ್ಮಾಣ ಮತ್ತು ಚಾಲನೆ

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

ನೀವು ಇದನ್ನು ನೇರವಾಗಿಯೂ ಚಾಲನೆ ಮಾಡಬಹುದು:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ಜಾಗತಿಕ ಆಯ್ಕೆಗಳು

| ಆಯ್ಕೆ | ವಿವರಣೆ |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ವಿಳಾಸ, ಡೀಫಾಲ್ಟ್ `127.0.0.1` |
| `--port <PORT>` | ಪೋರ್ಟ್, ಡೀಫಾಲ್ಟ್ `5432` |
| `--user <USER>` | ಲಾಗಿನ್ ಪಾತ್ರ; ಇದನ್ನು `role@org` ಎಂದು ಬರೆಯಬಹುದು |
| `--password <PASSWORD>` | ಪಾಸ್‌ವರ್ಡ್; ಒದಗಿಸದಿದ್ದರೆ `PGPASSWORD` ಅನ್ನು ಓದುತ್ತದೆ |
| `--database <DATABASE>` | ಗುರಿ ಡೇಟಾಬೇಸ್ |
| `--org <ORG>` | ಸೆಷನ್ ಸಂಸ್ಥೆ; `role@org`ನಲ್ಲಿರುವ ಸಂಸ್ಥೆಗಿಂತ ಹೆಚ್ಚಿನ ಆದ್ಯತೆ ಪಡೆಯುತ್ತದೆ |
| `--keyspace-prefix <PREFIX>` | API v2 ಕೀಸ್ಪೇಸ್ ಪೂರ್ವಪ್ರತ್ಯಯ, ಡೀಫಾಲ್ಟ್ `anydb` |
| `--pd <PD>` | PD HTTP ವಿಳಾಸ, ಡೀಫಾಲ್ಟ್ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | `sslmode` ಅನ್ನು ನಿರ್ಲಕ್ಷಿಸಿ, ಕ್ಲಿಯರ್‌ಟೆಕ್ಸ್ಟ್ ಅನ್ನು ಬಲವಂತವಾಗಿ ಬಳಸಿ |
| `--format <FORMAT>` | `table`, `json`, `csv`; ಡೀಫಾಲ್ಟ್ `table` |
| `--config <PATH>` | `.nt` ಕಾನ್ಫಿಗರೇಶನ್ ಫೈಲ್ ಅನ್ನು ಓದುತ್ತದೆ |

ಸ್ಪಷ್ಟವಾಗಿ ನೀಡಿದ `--keyspace-prefix` ಅನ್ನು anydbd ಗೆ `keyspace` ಸ್ಟಾರ್ಟ್‌ಅಪ್ ಪ್ಯಾರಾಮೀಟರ್ ಆಗಿ ಕಳುಹಿಸಲಾಗುತ್ತದೆ ಮತ್ತು ಅದೇ ಸಮಯದಲ್ಲಿ `keyspace` / `doctor` ಸಬ್‌ಕಮಾಂಡ್‌ಗಳು PD API v2 ಅನ್ನು ಪ್ರವೇಶಿಸಲು ಅದನ್ನು ಬಳಸುತ್ತವೆ.

ಲಾಗಿನ್ ರೂಟಿಂಗ್ `pg/server` ಗೆ ಅನುಗುಣವಾಗಿದೆ:

1. `--org` ಅನ್ನು `org` ಸ್ಟಾರ್ಟ್‌ಅಪ್ ಪ್ಯಾರಾಮೀಟರ್ ಮತ್ತು `options=-c org=...` ಮೂಲಕ ಪಾಸ್ ಮಾಡಲಾಗುತ್ತದೆ.
2. `--user role@org` ಸಂಯುಕ್ತ ರೋಲ್ ಹೆಸರನ್ನು ರೆಸಲ್ಯೂಶನ್ಗಾಗಿ ನೇರವಾಗಿ ಸರ್ವರ್‌ಗೆ ಪಾಸ್ ಮಾಡುತ್ತದೆ.
3. TLS SNI `--host` ಅನ್ನು ಬಳಸುತ್ತದೆ; ಪ್ರಮಾಣಪತ್ರವು `<org>.domain` ಪರಂಪರೆಯನ್ನು ಮೀರಿಸಿದಾಗ, ಸರ್ವರ್ ಎಡಭಾಗದ ಲೇಬಲ್‌ನಿಂದ org ಅನ್ನು ರೆಸಲ್ಯೂಸ್ ಮಾಡುತ್ತದೆ.

## ಕಾನ್ಫಿಗರೇಶನ್ ಫೈಲ್‌ಗಳು

NestedText ಕಾನ್ಫಿಗರೇಶನ್ ಉದಾಹರಣೆ:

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

`default_org_timeout` ಎಂಬುದು `org create` / `org set-timeout` ನಲ್ಲಿ ಸಮಯಮಿತಿ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳನ್ನು ಸ್ಪಷ್ಟವಾಗಿ ನಿರ್ದಿಷ್ಟಪಡಿಸದಿದ್ದಾಗ ಮಾತ್ರ `statement_timeout` ಗೆ ಫಾಲ್‌ಬ್ಯಾಕ್ ಆಗಿ ಕಾರ್ಯನಿರ್ವಹಿಸುತ್ತದೆ. CLI ಯಾವುದೇ ಜಾಗತಿಕ ಗರಿಷ್ಠ ಮಿತಿಯನ್ನು ವಿಧಿಸುವುದಿಲ್ಲ; ಪರಿಣಾಮಕಾರಿ ಮಿತಿಯು org, ಡೇಟಾಬೇಸ್, ರೋಲ್ ಮತ್ತು ಸೆಷನ್ ಪದರಗಳಲ್ಲಿನ ಶೂನ್ಯವಲ್ಲದ ಅತ್ಯಂತ ಚಿಕ್ಕ ಮೌಲ್ಯವಾಗಿರುತ್ತದೆ.

## ಸಬ್‌ಕಮಾಂಡ್‌ಗಳು

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ಅನ್ನು ಪುನರಾವರ್ತಿಸಬಹುದು. ಇಂಟರಾಕ್ಟಿವ್ ಮೋಡ್‌ನಲ್ಲಿ, ಸ್ಟೇಟ್‌ಮೆಂಟ್‌ಗಳು `;` ನಲ್ಲಿ ಮುಗಿಯುತ್ತವೆ ಮತ್ತು `\q`, `quit`, ಅಥವಾ `exit` ಸೆಷನ್ ಅನ್ನು ಮುಗಿಸುತ್ತವೆ. `RowDescription` ಮತ್ತು `DataRow` ಅನ್ನು ಪ್ರೋಟೋಕಾಲ್ ಪದರವೇ ನೇರವಾಗಿ ಪಾರ್ಸ್ ಮಾಡುತ್ತದೆ; ಟೇಬಲ್ ಮೋಡ್ ಕಾಲಮ್ ಅಗಲಗಳನ್ನು ಲೆಕ್ಕಹಾಕಲು ಸಾಲುಗಳನ್ನು ಸಂಗ್ರಹಿಸುತ್ತದೆ; CSV / JSON ಕೂಡ ಬೆಂಬಲಿತವಾಗಿವೆ.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ಡೀಫಾಲ್ಟ್ ಆಗಿ ಲೋಡ್-ಮಾತ್ರ ಕಾರ್ಯವನ್ನು ನಿರ್ವಹಿಸುತ್ತದೆ; keyspace ಇಲ್ಲದಿದ್ದರೆ, `POST /pd/api/v2/keyspaces` ಅನುರೋಧವನ್ನು ಹೊರಡಿಸಲು `--auto-create` ಸೇರಿಸಿ. ಸ್ಥಿತಿ `ENABLED` ಆಗಿಲ್ಲದಿದ್ದರೆ `state` ಶೂನ್ಯವಲ್ಲದ ಎಕ್ಸಿಟ್ ಕೋಡ್ ಅನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` ಪ್ರಸ್ತುತ ಸೆಷನ್‌ನಲ್ಲಿ `SET anydb.org` ಅನ್ನು ನಿರ್ವಹಿಸುತ್ತದೆ ಮತ್ತು ಪ್ರಕ್ರಿಯೆ ಮುಗಿದ ನಂತರ ಅದು ಸ್ಥಾಯಿಯಾಗಿ ಉಳಿಯುವುದಿಲ್ಲ; ಮುಂದಿನ ಕಮಾಂಡ್‌ಗಳು ಸ್ಪಷ್ಟವಾಗಿ `--org acme` ಅನ್ನು ಪಾಸ್ ಮಾಡಬೇಕು.

ಟೈಮ್‌ಔಟ್ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು `ms`, `s`, `m`, `h`, ಮತ್ತು `d` ಸಂಕೇತಗಳನ್ನು ಬೆಂಬಲಿಸುತ್ತವೆ, `CREATE ORG ... WITH (...)` ಅಥವಾ `ALTER ORG ... SET (...)` ಅನ್ನು ಉತ್ಪಾದಿಸುತ್ತವೆ.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` ಪ್ರಸ್ತುತ org ಮಿತಿವನ್ನು ಮೀರಿಸಿದಾಗ ಅಥವಾ org-ಒಳಗಿನ ಮಿತಿಯನ್ನು `0`ಗೆ ಸೆಟ್ ಮಾಡಿದಾಗ, ಸರ್ವರ್ `42501` ಅನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ; CLI ಅದನ್ನು ಅಂತೆಯೇ ಪ್ರದರ್ಶಿಸಿ, ಮೌಲ್ಯವನ್ನು ಕಡಿಮೆ ಮಾಡಲು ಅಥವಾ `OrgAdmin` ಅನ್ನು ಸಂಪರ್ಕಿಸಲು ಸಲಹೆ ನೀಡುತ್ತದೆ. `RESET` ಮಾಡಿದಾಗ ಉಪ-ಪದರವು org ಮಿತಿಯನ್ನು ಮತ್ತೆ ಅನುಗ್ರಹಿಸಿಕೊಳ್ಳುತ್ತದೆ.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ಪಾತ್ರಗಳು `SYS_META_ROLE` (ಭೌತಿಕ ಕೋಷ್ಟಕ 14) ನಲ್ಲಿ ಸಂಗ್ರಹಿಸಲ್ಪಡುತ್ತವೆ ಮತ್ತು org ಆಧಾರದಲ್ಲಿ ಪ್ರತ್ಯೇಕಿಸಲ್ಪಡುತ್ತವೆ; ಅದೇ ಹೆಸರಿನ ಪಾತ್ರವು ಇತರ org ಗಳಲ್ಲಿ ಕಾಣಿಸುವುದಿಲ್ಲ. `--conn-limit` ಮತ್ತು ಟೈಮ್‌ಔಟ್ ಮಿತಿಗಳು ಕೂಡ org ಮಿತಿ ನಿರ್ಬಂಧದಂತೆ ನಿಯಂತ್ರಿಸಲ್ಪಡುತ್ತವೆ.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` ಮೂಲಕ ಕೀಸೆಟ್ ಪುಟೀಕರಣವನ್ನು ನಿರ್ವಹಿಸುತ್ತದೆ (`WHERE (pk...) > (last_pk...)`), ಪ್ರತಿ ಸಾಲನ್ನು ಸ್ಟ್ರೀಮಿಂಗ್‌ಮಾಡಿ O(1) ಮೆಮೊರಿಯಲ್ಲಿ 256-ಬಿಟ್ ನಿರ್ಣಾಯಕ XOF ಹ್ಯಾಶ್‌ನು (`ihash`) ಲೆಕ್ಕಹಾಕುತ್ತದೆ. ಪ್ರತಿ ಬ್ಲಾಕ್ ಸಾಲುಗಳ ಸಂಖ್ಯೆ ಮತ್ತು ಹ್ಯಾಶ್ ಅನ್ನು ಹೋಲಿಸುತ್ತದೆ; ಮೊದಲ ವ್ಯತ್ಯಾಸವು ಪರಿಶೀಲಿಸಲಾದ ಸಾಲುಗಳ ಸಂಖ್ಯೆಯನ್ನು ಪ್ರದರ್ಶಿಸಿ, ಶೂನ್ಯವಲ್ಲದ ಎಕ್ಸಿಟ್ ಕೋಡ್ ಅನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ. `--sslmode` / `--no-tls` ಎರಡೂ ತುದಿಗಳಿಗೆ ಏಕಕಾಲದಲ್ಲಿ ಅನ್ವಯಿಸುತ್ತವೆ.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, ಮತ್ತು `pg_billing_usage_daily` ಗಳ ಮೇಲೆ ಓದಲು-ಮಾತ್ರ ಕ್ವೆರಿಗಳು. ಗ್ಲೋಬಲ್ ಫಾರ್ಮಾಟ್ `table` ಆಗಿದ್ದಾಗ `export` ಸ್ವಯಂಚಾಲಿತವಾಗಿ CSV ಗೆ ಹಿಂದೆ ಸರಿಯುತ್ತದೆ; JSON ಆಗಿ ರಫ್ತು ಮಾಡಲು `--format json` ಬಳಸಿ.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

PD ಆವೃತ್ತಿ, API v2 ಕೀಸ್ಪೇಸ್ ಸ್ಥಿತಿ, Region ಸಂಖ್ಯೆ, Store ಪಟ್ಟಿ (PD ಒದಗಿಸಿದ `slow_score` ಅನ್ನು ಸೇರಿಸಿ), ಮತ್ತು PostgreSQL ಪೋರ್ಟ್‌ನ plaintext ಸಂಪರ್ಕತೆ ಹಾಗೂ `SSLRequest` ಪ್ರತಿಕ್ರಿಯೆ — ಇವೆಲ್ಲವನ್ನೂ ಕ್ರಮಾನುಸಾರವಾಗಿ ಪರಿಶೀಲಿಸುತ್ತದೆ. PD, TiKV (Region ಸಂಖ್ಯೆ ಅಥವಾ Store ಸ್ಥಿತಿ), ಅಥವಾ PostgreSQL ಪರಿಶೀಲನೆಗಳು ವಿಫಲವಾದಾಗ, ಅಥವಾ ಕೀಸ್ಪೇಸ್ ಅನುಪಸ್ಥಿತ ಅಥವಾ ನಿಷ್ಕ್ರಿಯವಾಗಿದ್ದಾಗ, Store ಆಫ್‌ಲೈನ್ ಅಥವಾ ಟಾಂಬ್‌ಸ್ಟೋನ್ ಆಗಿದ್ದಾಗ, ಅಥವಾ `slow_score` 1ನ್ನು ಮೀರಿದಾಗ ಶೂನ್ಯವಲ್ಲದ exit code ಹಿಂತಿರುಗಿಸಲಾಗುತ್ತದೆ; ಆದರೂ ಸಂಪೂರ್ಣ ನಿರ್ಣಾಯಕ ಔಟ್‌ಪುಟ್ ಉತ್ಪಾದಿಸಲಾಗುತ್ತದೆ.

## TLS ಕುರಿತ ಟಿಪ್ಪಣಿಗಳು

- `disable`: plaintext `StartupMessage` ಅನ್ನು ಮಾತ್ರ ಕಳುಹಿಸುತ್ತದೆ.
- `allow`: ಮೊದಲು plaintext `StartupMessage` ಅನ್ನು ಕಳುಹಿಸುತ್ತದೆ; ಸರ್ವರ್ ಅದನ್ನು ತಿರಸ್ಕರಿಸಿದರೆ (ಉದಾ., `28000`), ಮರುಸಂಪರ್ಕಿಸಿ `SSLRequest` ಮೂಲಕ TLSಗೆ ಅಪ್‌ಗ್ರೇಡ್ ಮಾಡುತ್ತದೆ. libpqಗೆ ಅನುಗುಣವಾಗಿದೆ.
- `prefer`: ಮೊದಲು `SSLRequest` ಅನ್ನು ಕಳುಹಿಸುತ್ತದೆ; ಸರ್ವರ್ ಅದನ್ನು ಸ್ವೀಕರಿಸಿದರೆ TLSಗೆ ಅಪ್‌ಗ್ರೇಡ್ ಮಾಡುತ್ತದೆ, ತಿರಸ್ಕರಿಸಿದರೆ ಅಥವಾ ಹ್ಯಾಂಡ್‌ಶೇಕ್ ವಿಫಲವಾದರೆ plaintextಗೆ ಹಿಮ್ಮೆಟ್ಟುತ್ತದೆ.
- `require`: TLS ಅಪ್‌ಗ್ರೇಡ್ ಕಡ್ಡಾಯವಾಗಿದೆ, ಆದರೆ ಪ್ರಮಾಣಪತ್ರವನ್ನು ಪರಿಶೀಲಿಸುವುದಿಲ್ಲ (libpq ಅರ್ಥಶಾಸ್ತ್ರಕ್ಕೆ ಅನುಗುಣವಾಗಿದೆ).
- `verify-ca`: ಪ್ರಮಾಣಪತ್ರ ಶೃಂಖಲೆಯನ್ನು ಪರಿಶೀಲಿಸುತ್ತದೆ, ಆದರೆ hostname ಅನ್ನು ಪರಿಶೀಲಿಸುವುದಿಲ್ಲ; `verify-full`: ಶೃಂಖಲೆ ಮತ್ತು hostname ಎರಡನ್ನೂ ಪರಿಶೀಲಿಸುತ್ತದೆ. ಮೂಲ ಪ್ರಮಾಣಪತ್ರವನ್ನು ಮೊದಲು `SSL_CERT_FILE`ನಿಂದ ಓದಲಾಗುತ್ತದೆ; ಇಲ್ಲದಿದ್ದರೆ, ಸಾಮಾನ್ಯ ಸಿಸ್ಟಮ್ ಬಂಡಲ್‌ಗಳನ್ನು (Debian, RHEL, Alpine ಮತ್ತು ಇತರ ಪಥಗಳು) ಕ್ರಮಾನುಸಾರವಾಗಿ ಪರಿಶೀಲಿಸಲಾಗುತ್ತದೆ, ಕೊನೆಯಲ್ಲಿ `SSL_CERT_DIR` ಡೈರೆಕ್ಟರಿಗೆ ಹಿಮ್ಮೆಟ್ಟಲಾಗುತ್ತದೆ.

## ತಿಳಿದಿರುವ ಮಿತಿಗಳು

- `repl slot-status` ಔಟ್‌ಪುಟ್ `pg_replication_slots`ನಿಂದ ಮೂಲ LSN ಅನ್ನು ನೀಡುತ್ತದೆ; `pgoutput` ಮತ್ತು TiKV `ResolvedTs`ಗಾಗಿ ಅಂತ್ಯ-ದಿ-ಅಂತ್ಯ ಲೇಟೆನ್ಸಿಗೆ TiKV/CDC ರನ್‌ಟೈಮ್‌ಗೆ ನೇರ ಸಂಪರ್ಕ ಅಗತ್ಯವಿದೆ, ಆದರೆ ಈ CLI ಅದನ್ನು ಸ್ಥಾಪಿಸುವುದಿಲ್ಲ.
- `doctor` PD, ಕೀಸ್ಪೇಸ್, ಒಟ್ಟು Region ಸಂಖ್ಯೆ, Store ಆರೋಗ್ಯ (PD ಬಹಿರಂಗಪಡಿಸುವ `slow_score` ಸೇರಿದಂತೆ), ಮತ್ತು PG ಪೋರ್ಟ್ ತಲುಪುವ ಸಾಮರ್ಥ್ಯವನ್ನು ವರದಿ ಮಾಡುತ್ತದೆ; ಪ್ರತಿ-ಟೇಬಲ್ Region ವಿತರಣೆ ಮತ್ತು ಹಾಟ್‌ಸ್ಪಾಟ್ ಪತ್ತೆಗೆ ಹೆಚ್ಚುವರಿ PD ಅಂಕಿಅಂಶ ಇಂಟರ್‌ಫೇಸ್‌ಗಳು ಅಗತ್ಯವಾಗಿವೆ.

## ಪರೀಕ್ಷೆಗಳು

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

ಪರೀಕ್ಷೆ ವ್ಯಾಪ್ತಿ:

- `clap_args` ಪಾರ್ಸಿಂಗ್, `serde_nt` ಸಂರಚನೆ ಆದ್ಯತೆ, `--sslmode` / `--no-tls`, ಮತ್ತು `role@org` ಗುರಿ ರೂಪದಾನ.
- SQL ರಚನೆ, ಅವಧಿ ಪಾರ್ಸಿಂಗ್, JSON/CSV ರೂಪದಾನ, ಮತ್ತು ಹ್ಯಾಷ್ ಚಂಕಿಂಗ್ ತರ್ಕ.
- ಒಂದು `pg/net` ಲಿಸ್ಟನರ್ ಮೇಲೆ ನಿರ್ಮಿಸಲಾದ ಕಡಿಮೆ ತೂಕದ ಮಾಕ್ PG ವೈರ್ ಉತ್ತರದಾತ: ಕ್ಲಿಯರ್‌ಟೆಕ್ಸ್ಟ್ ಮತ್ತು SCRAM-SHA-256 ಪ್ರಮಾಣೀಕರಣ, `shell -c`, `billing current`, `org create` DDL ಪಾಸ್‌ಥ್ರೂ ಪರಿಶೀಲನೆ, ಮತ್ತು `42501` ಪಾಸ್‌ಥ್ರೂ.
- `sslmode=allow` ಮರುಸಂಪರ್ಕ ಸ್ಥಾಪಿಸಿ, ಪ್ಲೇನ್‌ಟೆಕ್ಸ್ಟ್ ಅನ್ನು `28000` ಮೂಲಕ ತಿರಸ್ಕರಿಸಲ್ಪಟ್ಟ ನಂತರ TLS ಗೆ ಅಪ್‌ಗ್ರೇಡ್ ಮಾಡುತ್ತದೆ; `hash_page` ದೋಷದ ನಂತರ ಸಂಪರ್ಕವು ಮರುಬಳಕೆಗೆ ಅನುಕೂಲಕರವಾಗಿ ಉಳಿಯುತ್ತದೆ.
- ಸ್ಟೋರ್ ಆಫ್‌ಲೈನ್‌ನಲ್ಲಿರುವಾಗ ಅಥವಾ ಓವರ್‌ಲೋಡ್ ಆಗಿರುವಾಗ, ಪ್ರದೇಶಗಳ ಸಂಖ್ಯೆ ಕಾಣೆಯಾಗಿರುವಾಗ ಅಥವಾ ಅಗತ್ಯವಾದ TLS ತಿರಸ್ಕರಿಸಲ್ಪಟ್ಟಾಗ, `doctor` ಶೂನ್ಯವಲ್ಲದ ಎಕ್ಸಿಟ್ ಕೋಡ್ ಅನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆಯೇ ಎಂಬುದನ್ನು ಪರಿಶೀಲಿಸಲು PD ಮತ್ತು PG ಎಂಡ್‌ಪಾಯಿಂಟ್‌ಗಳನ್ನು ಅನುಕರಿಸುತ್ತದೆ.
