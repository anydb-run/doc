# anydb_cli

`anydb` ਐ anydb ਦਾ ਸਮੁੱਚਾ ਕਮਾਂਡ-ਲਾਈਨ ਪ੍ਰਵੇਸ਼ ਬਿੰਦੂ: ਇਹ ਨਾ ਸਿਰਫ਼ ਪਿਊਰ Rust ਵਿੱਚ ਲਿਖਿਆ PostgreSQL v3 ਇੰਟਰਐਕਟਿਵ ਕਲਾਇੰਟ ਹੁੰਦਾ ਐ, ਬਲਕਿ ਟੈਨੰਟ, ਡਾਟਾਬੇਸ, ਰੋਲ, ਰਿਪਲੀਕੇਸ਼ਨ ਤੇ ਬਿਲਿੰਗ ਲਈ ਵਨ-ਸਟਾਪ ਓਪਰੇਸ਼ਨਸ ਟੂਲ ਵੀ ਐ। ਬਾਇਨਰੀ ਦਾ ਨਾਮ `anydb` ਐ, crate ਦਾ ਨਾਮ `anydb_cli` ਐ, ਜਾਂਜਿਹਾ ਜਾਣ-ਬੁੱਝ ਕੇ `app/embed` 'ਤੇ ਨਿਰਭਰਤਾ ਨਹੀਂ ਕਰਦਾ, ਇਸ ਕਰਕੇ ਇਹ ਇੰਬੈਡਡ ਇੰਜਣ ਨਾਲ ਸਮਾਨਾਂਤਰੀ ਤੌਰ 'ਤੇ ਬਣਾਇਾ ਜਾ ਸਕਦਾ ਐ।

ਪ੍ਰੋਟੋਕੋਲ ਪਰਤ ਸਿੱਧਾ [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) ਦਾ ਫ੍ਰੇਮਿੰਗ ਤੇ TLS ਟ੍ਰਾਂਸਫ਼ਰ ਤੇ [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) ਦੇ ਸਟਾਰਟਅੱਪ ਪੈਕਟ, SCRAM-SHA-256, `RowDescription` ਤੇ `DataRow` ਇੰਕੋਡਿੰਗ/ਡੀਕੋਡਿੰਗ ਦਾ ਪੁਨਰਉਪਯੋਗ ਕਰਦਾ ਐ। keyspace ਤੇ ਆਡਿਟ ਕਮਾਂਡ PD HTTP API v2 ਰਾਹੀਂ ਐਕਸੈਸ ਕਰਦੇ ਨੂੰ; TiKV ਕਲਾਇੰਟ ਰਨਟਾਈਮ ਸ਼ੁਰੂ ਕਰਨ ਦੀ ਲੋੜ ਨਹੀਂ।

## ਖਾਸ ਗੁਣ

- ਇੱਕ-ਕੋਰ `hio` ਰਨਟਾਈਮ; ਕਨੈਕਸ਼ਨ, TLS ਤੇ PD HTTP ਬੇਨਤੀਆਂ ਮੌਜੂਦਾ ਕੋਰ 'ਤੇ ਹੀ ਪੂਰੀਆਂ ਹੁੰਦੀਆਂ ਨੂੰ, ਕ੍ਰਾਸ-ਥ੍ਰੈਡ ਸ਼ੇਅਰਡ ਸਟੇਟ ਨਹੀਂ।
- `clap_args` ਕਮਾਂਡ-ਲਾਈਨ ਪਾਰਸਿੰਗ ਦੀ ਦੇਖਭਾਲ ਕਰਦਾ ਐ, ਆਟੋਮੇਟਿਕ `--version` / `--help` ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਐ; ਹਰ ਸਬਕਮਾਂਡ ਦਾ ਆਪਣਾ ਵੱਖਰਾ ਮਦਦ ਪੰਨਾ ਐ।
- `serde_nt` NestedText ਕਨਫਿਗਰੇਸ਼ਨ ਪੜ੍ਹਦਾ ਐ; ਪ੍ਰੀਓਰਿਟੀ ਹਮੇਸ਼ਾ: ਕਮਾਂਡ-ਲਾਈਨ > ਐਨਵਾਇਰਨਮੈਂਟ ਵੇਰੀਏਬਲ > `.nt` > ਡਿਫੌਲਟ ਮੁੱਲ।
- ਓਥੰਤਿਕਰਣ cleartext, MD5 ਤੇ SCRAM-SHA-256 (RFC 5802 / 7677) ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਐ।
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ਤੇ `--no-tls` ਟ੍ਰਾਂਸਫ਼ਰ ਸੁਰੱਖਿਆ ਕੰਟਰੋਲ ਕਰਦੇ ਨੂੰ; `--no-tls` ਦੀ ਪ੍ਰੀਓਰਿਟੀ ਸਭ ਤੋਂ ਉੱਪਰ ਏ।
- ਨਤੀਜੇ ਹਮੇਸ਼ਾ ਅਲਾਈਨਡ ਟੇਬਲ, CSV ਜਾਂ JSON ਵਿੱਚ ਆਉਟਪੁੱਟ ਹੁੰਦੇ ਨੂੰ; JSON 'ਤੇ ਇੰਟੀਜ਼ਰ, ਫਲੋਟ ਤੇ ਬੂਲੀਅਨ ਮੁੱਲ ਆਪਣਾ ਮੂਲ ਟਾਈਪ ਰੱਖਦੇ ਨੂੰ, ਬਾਕੀ ਸੰਕੇਤਾਂ ਸਤਰ ਵਜੋਂ ਆਉਟਪੁੱਟ ਹੁੰਦੀਆਂ ਨੂੰ।
- ਜਦੋਂ `42501` ਸਰਵਰ ਵੱਲੋਂ ਮੁਹੱਈਆ ਹੋਵੇ, ਪ੍ਰੋਸੈਸ ਗੈਰ-ਸਿਫ਼ਰ ਕੋਡ ਨਾਲ ਬਾਹਰ ਨਿਕਲਦਾ ਐ ਤੇ ਕਾਰਵਾਈ-ਯੋਗ HINT ਛਾਪਦਾ ਐ।

## ਬਿਲਡ ਤੇ ਚਲਾਉਣਾ

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

ਸਿੱਧਾ ਚਲਾਇਆ ਵੀ ਜਾ ਸਕਦਾ ਐ:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ਗਲੋਬਲ ਚੋਣਾਂ

| ਚੋਣ | ਵੇਰਵਾ |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ਐਡਰੈਸ, ਡਿਫੌਲਟ `127.0.0.1` |
| `--port <PORT>` | ਪੋਰਟ, ਡਿਫੌਲਟ `5432` |
| `--user <USER>` | ਲਾਗਿਨ ਰੋਲ, `role@tenant` ਵਜੋਂ ਲਿਖੀ ਜਾ ਸਕਦੀ ਐ |
| `--password <PASSWORD>` | ਪਾਸਵਰਡ; ਨਾ ਦੇਣ 'ਤੇ `PGPASSWORD` ਪੜ੍ਹਿਆ ਜਾਂਦਾ ਐ |
| `--database <DATABASE>` | ਟਾਰਗਟ ਡਾਟਾਬੇਸ |
| `--tenant <TENANT>` | ਸੈਸ਼ਨ ਟੈਨੰਟ; `role@tenant` ਵਿੱਚ ਟੈਨੰਟ 'ਤੇ ਪਹਿਲਾਂ ਅਹਾਦਾ ਰੱਖਦਾ ਐ |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace ਪ੍ਰੈਫਿਕਸ, ਡਿਫੌਲਟ `anydb` |
| `--pd <PD>` | PD HTTP ਐਡਰੈਸ, ਡਿਫੌਲਟ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | ਮਜਬੂਰੀ ਨਾਲ ਪਲੇਨਟੈਕਸਟ, `sslmode` ਨੂੰ ਨਜ਼ਰਅੰਦਾਜ਼ ਕਰਦਾ ਐ |
| `--format <FORMAT>` | `table`, `json`, `csv`, ਡਿਫੌਲਟ `table` |
| `--config <PATH>` | `.nt` ਕਨਫਿਗ ਫਾਈਲ ਪੜ੍ਹਦਾ ਐ |

ਸਾਫ਼ ਦਿੱਤਾ ਗਿਆ `--keyspace-prefix` anydbd ਨੂੰ ਸਟਾਰਟਅੱਪ ਪੈਰਾਮੀਟਰ `keyspace` ਵਜੋਂ ਭੇਜਿਆ ਜਾਂਦਾ ਐ, ਤੇ ਇੱਕੋ ਵੇਲੇ `keyspace` / `doctor` ਸਬਕਮਾਂਡ PD API v2 'ਤੇ ਐਕਸੈਸ ਕਰਨ ਲਈ ਵੀ ਵਰਤਿਆ ਜਾਂਦਾ ਐ।

ਲਾਗਿਨ ਰਾਊਟਿੰਗ `pg/server` ਨਾਲ ਮੇਲ ਰੱਖਦੀ ਐ:

1. `--tenant` ਸਟਾਰਟਅੱਪ ਪੈਰਾਮੀਟਰ `tenant` ਤੇ `options=-c tenant=...` ਰਾਹੀਂ ਭੇਜਿਆ ਜਾਂਦਾ ਐ।
2. `--user role@tenant` ਮੁੱਖ ਰੋਲ ਨਾਮ ਸਿੱਧਾ ਸਰਵਰ ਨੂੰ ਰਿਜੋਲਿਵ ਕਰਨ ਲਈ ਦਿੰਦਾ ਐ।
3. TLS SNI `--host` ਵਰਤਦਾ ਐ; ਜਦੋਂ ਸਰਟੀਫਿਕੇਟ `<tenant>.domain` ਰਿਐਵੇਨਸ਼ ਦੇ ਅਧਾਰ 'ਤੇ ਢੱਕਦੇ ਨੂੰ, ਸਰਵਰ ਸਭ ਤੋਂ ਆਖ ਵਾਲਾ ਲੇਬਲ ਲੈ ਕੇ ਟੈਨੰਟ ਮਿਲ ਲੈਂਦਾ ਐ।

## ਕਨਫਿਗਰੇਸ਼ਨ ਫਾਈਲ

NestedText ਕਨਫਿਗਰੇਸ਼ਨ ਉਦਾਹਰਨ:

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

`default_tenant_timeout` ਸਿਰਫ਼ ਤਾਂ `statement_timeout` ਦਾ ਫੌਲਬੈਕ ਕੰਮ ਕਰਦਾ ਐ ਜਦੋਂ `tenant create` / `tenant set-timeout` ਵਿੱਚ ਕੋਈ ਟਾਈਮਆਊਟ ਪੈਰਾਮੀਟਰ ਸਾਫ਼ ਨਾ ਦਿੱਤਾ ਗਿਆ ਹੋਵੇ। CLI ਕੋਈ ਗਲੋਬਲ ਹਾਰਡ ਕੈਪ ਨਾ ਲਾਉਂਦਾ, ਅੰਤਿਮ ਸੀਮਾ ਟੈਨੰਟ, ਡਾਟਾਬੇਸ, ਰੋਲ ਤੇ ਸੈਸ਼ਨ — ਇਹਨਾਂ ਚਾਰ ਪਰਤਾਂ ਦੇ ਗੈਰ-ਸਿਫ਼ਰ ਸਭ ਤੋਂ ਛੋਟੇ ਮੁੱਲ ਤੋਂ ਤੈਅ ਹੁੰਦੀ ਐ।

## ਸਬਕਮਾਂਡ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ਦੁਹਰਾਇਆ ਜਾ ਸਕਦਾ ਐ। ਇੰਟਰਐਕਟਿਵ ਮੋਡ `;` ਨਾਲ ਸਟੇਟਮੈਂਟ ਖਤਮ ਕਰਦਾ ਐ, `\q`, `quit`, `exit` ਨਾਲ ਬਾਹਰ ਨਿਕਲਣਾ। `RowDescription` ਤੇ `DataRow` ਪ੍ਰੋਟੋਕੋਲ ਪਰਤ ਵੱਲੋਂ ਸਿੱਧਾ ਪਾਰਸ ਹੁੰਦੇ ਨੂੰ, ਟੇਬਲ ਮੋਡ ਕਲੱਮ ਚੌੜਾਈ ਹਿਸਾਬ ਲਈ ਰੋਅ ਜੋੜਦਾ ਐ; CSV / JSON ਵੀ ਸਮਰਥਿਤ ਨੂੰ।

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ਡਿਫੌਲਟ ਤੌਰ 'ਤੇ ਸਿਰਫ਼ ਲੋਡ ਕਰਦਾ ਐ; ਗ਼ੈਰ-ਮੌਜੂਦਗੀ 'ਤੇ `--auto-create` ਨਾਲ `POST /pd/api/v2/keyspaces` ਰਾਹੀਂ ਜਾਂਦਾ ਐ। `state` ਜਦੋਂ ਸਥਿਤੀ `ENABLED` ਨਾ ਹੋਵੇ ਤਾਂ ਗੈਰ-ਸਿਫ਼ਰ ਐਗਜ਼ਿਟ ਕੋਡ ਮੁਹੱਈਆ ਕਰਦਾ ਐ।

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` ਮੌਜੂਦਾ ਸੈਸ਼ਨ ਵਿੱਚ `SET anydb.tenant` ਚਲਾਉਂਦਾ ਐ, ਪ੍ਰੋਸੈਸ ਬਾਹਰ ਨਿਕਲਣ 'ਤੇ ਨਾ ਰਹਿੰਦਾ; ਅੱਗੋਂ ਕਮਾਂਡਾਂ ਲਈ ਸਾਫ਼ `--tenant acme` ਦੇਣਾ।

ਟਾਈਮਆਊਟ ਪੈਰਾਮੀਟਰਾਂ ਵਿੱਚ `ms`, `s`, `m`, `h`, `d` ਸੱਫਿਕਸ ਦਾ ਸਮਰਥਨ ਐ, ਜੋ `CREATE TENANT ... WITH (...)` ਜਾਂ `ALTER TENANT ... SET (...)` ਪੈਦਾ ਕਰਦੇ ਨੂੰ।

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

ਜਦੋਂ `SET` ਮੌਜੂਦਾ ਟੈਨੰਟ ਕੈਪ ਓਪਰ ਕਰੇ ਜਾਂ ਟੈਨੰਟ-ਅੰਦਰ ਕੈਪ `0` 'ਤੇ ਰੱਖੇ, ਸਰਵਰ `42501` ਮੁਹੱਈਆ ਕਰਦਾ ਐ; CLI ਇਸੇ ਤਰ੍ਹਾਂ ਡਿਸਪਲੇਅ ਕਰਦਾ ਐ ਤੇ ਮੁੱਲ ਘਟਾਣ ਜਾਂ `TenantAdmin` ਨਾਲ ਜੋੜੇ ਦਾ ਸੁਝਾਵਾਂਦਾ। `RESET` ਨਾਲ ਅਧ-ਪਰਤਾਂ ਫਿਰ ਤੋਂ ਟੈਨੰਟ ਕੈਪ ਮਿਲ ਕੇ ਲੈ ਲੈਂਦੀਆਂ ਨੂੰ।

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ਰੋਲ `SYS_META_ROLE` (ਭੌਤਿਕ ਟੇਬਲ 14) ਵਿੱਚ ਰਖੇ ਹੋਵੇ, ਟੈਨੰਟ ਅਨੁਸਾਰ ਆਲੋਚਿਤ; ਸ਼ਾਮਲ ਨਾਮ ਵਾਲੇ ਰੋਲ ਹੋਰ ਟੈਨੰਟਾਂ ਵਿੱਚ ਨਾ ਦਿਖਦੇ। `--conn-limit` ਤੇ ਟਾਈਮਆਊਟ ਕੈਪ ਵੀ ਟੈਨੰਟ ਸੀਲਿੰਗ ਨਾਲ ਬੱਝੇ ਹੋਵੇ।

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` ਅਨੁਸਾਰ keyset ਪੇਜਿੰਗ ਕਰਦਾ ਹੈ (`WHERE (pk...) > (last_pk...)`) ਅਤੇ ਹਰ ਕਤਾਰ ਲਈ 256-ਬਿੱਟ ਨਿਰਧਾਰਤ XOF ਹੈਸ਼ (`ihash`) ਦੀ ਸਟ੍ਰੀਮਿੰਗ ਗਣਨਾ ਕਰਦਾ ਹੈ; ਮੈਮੋਰੀ ਵਰਤੋਂ O(1) ਹੈ। ਹਰ ਬਲਾਕ ਵਿੱਚ ਕਤਾਰਾਂ ਦੀ ਗਿਣਤੀ ਅਤੇ ਹੈਸ਼ ਦੀ ਤੁਲਨਾ ਕੀਤੀ ਜਾਂਦੀ ਹੈ; ਪਹਿਲੇ ਅੰਤਰ ਉੱਤੇ ਜਾਂਚੀਆਂ ਕਤਾਰਾਂ ਦੀ ਗਿਣਤੀ ਦਰਸਾਈ ਜਾਂਦੀ ਹੈ ਅਤੇ ਗੈਰ-ਸਿਫ਼ਰ ਐਗਜ਼ਿਟ ਕੋਡ ਵਾਪਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ। `--sslmode` / `--no-tls` ਦੋਵਾਂ ਸਿਰਿਆਂ ਉੱਤੇ ਇੱਕੋ ਸਮੇਂ ਲਾਗੂ ਹੁੰਦੇ ਹਨ।

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

ਕੇਵਲ-ਪੜ੍ਹਨ ਵਾਲੇ ਕਵੇਰੀ `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ਅਤੇ `pg_billing_usage_daily`। `export` ਗਲੋਬਲ ਫਾਰਮੈਟ `table` ਹੋਣ ਉੱਤੇ ਆਪਣੇ ਆਪ CSV ਵਰਤਦਾ ਹੈ; JSON ਐਕਸਪੋਰਟ ਕਰਨ ਲਈ `--format json` ਵਰਤਿਆ ਜਾ ਸਕਦਾ ਹੈ।

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

ਕ੍ਰਮਵਾਰ PD ਵਰਜਨ, API v2 keyspace ਦੀ ਸਥਿਤੀ, Regionਾਂ ਦੀ ਗਿਣਤੀ, Store ਸੂਚੀ (`slow_score` ਸਮੇਤ, ਜੇ PD ਉਪਲਬਧ ਕਰਵਾਵੇ), ਅਤੇ PostgreSQL ਪੋਰਟ ਉੱਤੇ ਪਲੇਨ-ਟੈਕਸਟ ਕਨੈਕਟਿਵਿਟੀ ਤੇ `SSLRequest` ਪ੍ਰਤੀਕਿਰਿਆ ਦੀ ਜਾਂਚ ਕਰਦਾ ਹੈ। PD, TiKV (Regionਾਂ ਦੀ ਗਿਣਤੀ ਜਾਂ Store ਦੀ ਸਥਿਤੀ) ਜਾਂ PostgreSQL ਡਿਟੈਕਸ਼ਨ ਅਸਫਲ ਹੋਣ, ਜਾਂ keyspace ਗਾਇਬ, ਅਸਕ੍ਰਿਆ, Store ਆਫ਼ਲਾਈਨ, ਟੈਂਬਸਟੋਨ ਹੋਣ ਜਾਂ `slow_score` 1 ਤੋਂ ਵੱਧ ਹੋਣ ਉੱਤੇ ਗੈਰ-ਸਿਫ਼ਰ ਐਗਜ਼ਿਟ ਕੋਡ ਵਾਪਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਡਾਇਗਨੋਸਟਿਕ ਨਤੀਜੇ ਫਿਰ ਵੀ ਪੂਰੇ ਤੌਰ ’ਤੇ ਆਉਟਪੁੱਟ ਹੁੰਦੇ ਹਨ।

## TLS ਵਿਆਖਿਆ

- `disable`: ਕੇਵਲ ਪਲੇਨ-ਟੈਕਸਟ `StartupMessage` ਭੇਜਦਾ ਹੈ।
- `allow`: ਪਹਿਲਾਂ ਪਲੇਨ-ਟੈਕਸਟ `StartupMessage` ਭੇਜਦਾ ਹੈ; ਜੇ ਸਰਵਰ ਨਕਾਰ ਦੇਵੇ (ਜਿਵੇਂ `28000`), ਤਾਂ ਮੁੜ ਕਨੈਕਟ ਕਰਕੇ `SSLRequest` ਰਾਹੀਂ TLS ਵਿੱਚ ਅੱਪਗ੍ਰੇਡ ਕਰਦਾ ਹੈ। libpq ਨਾਲ ਸੰਗਤ।
- `prefer`: ਪਹਿਲਾਂ `SSLRequest` ਭੇਜਦਾ ਹੈ; ਜੇ ਸਰਵਰ ਸਵੀਕਾਰ ਕਰੇ ਤਾਂ TLS ਵਿੱਚ ਅੱਪਗ੍ਰੇਡ ਕਰਦਾ ਹੈ, ਜੇ ਨਕਾਰੇ ਜਾਂ ਹੈਂਡਸ਼ੇਕ ਅਸਫਲ ਹੋਵੇ ਤਾਂ ਪਲੇਨ-ਟੈਕਸਟ ’ਤੇ ਵਾਪਸ ਆ ਜਾਂਦਾ ਹੈ।
- `require`: TLS ਵਿੱਚ ਅੱਪਗ੍ਰੇਡ ਕਰਨਾ ਲਾਜ਼ਮੀ ਹੈ, ਪਰ ਸਰਟੀਫਿਕੇਟਾਂ ਦੀ ਜਾਂਚ ਨਹੀਂ ਕਰਦਾ (libpq ਦੇ ਅਰਥ-ਨਿਯਮਾਂ ਨਾਲ ਸੰਗਤ)।
- `verify-ca`: ਸਰਟੀਫਿਕੇਟ ਚੇਨ ਦੀ ਜਾਂਚ ਕਰਦਾ ਹੈ, ਪਰ ਹੋਸਟਨਾਮ ਦੀ ਨਹੀਂ; `verify-full`: ਸਰਟੀਫਿਕੇਟ ਚੇਨ ਅਤੇ ਹੋਸਟਨਾਮ ਦੋਵਾਂ ਦੀ ਜਾਂਚ ਕਰਦਾ ਹੈ। ਰੂਟ ਸਰਟੀਫਿਕੇਟ ਲਈ ਪਹਿਲਾਂ `SSL_CERT_FILE` ਪੜ੍ਹਿਆ ਜਾਂਦਾ ਹੈ; ਨਹੀਂ ਤਾਂ ਆਮ ਸਿਸਟਮ ਬੰਡਲਾਂ (Debian, RHEL, Alpine ਆਦਿ ਦੇ ਪਥ) ਨੂੰ ਕ੍ਰਮਵਾਰ ਖੋਜਿਆ ਜਾਂਦਾ ਹੈ, ਅਤੇ ਅੰਤ ਵਿੱਚ `SSL_CERT_DIR` ਡਾਇਰੈਕਟਰੀ ’ਤੇ ਵਾਪਸ ਆਇਆ ਜਾਂਦਾ ਹੈ।

## ਜਾਣੇ-ਪਛਾਣੇ ਸੀਮਾ-ਮਾਮਲੇ

- `repl slot-status` `pg_replication_slots` ਦਾ ਮੂਲ LSN ਆਉਟਪੁੱਟ ਕਰਦਾ ਹੈ; `pgoutput` ਦੇ ਐਂਡ-ਟੂ-ਐਂਡ ਲੇਟੈਂਸੀ ਅਤੇ TiKV ਦੇ `ResolvedTs` ਲਈ TiKV/CDC ਰਨਟਾਈਮ ਨਾਲ ਸਿੱਧਾ ਕਨੈਕਸ਼ਨ ਚਾਹੀਦਾ ਹੈ, ਪਰ ਇਹ CLI ਉਹ ਕਨੈਕਸ਼ਨ ਸਥਾਪਤ ਨਹੀਂ ਕਰਦਾ।
- `doctor` PD, keyspace, Regionਾਂ ਦੀ ਕੁੱਲ ਗਿਣਤੀ, Store ਸਿਹਤ (PD ਵੱਲੋਂ ਉਪਲਬਧ ਕਰਵਾਏ `slow_score` ਸਮੇਤ) ਅਤੇ PG ਪੋਰਟ ਦੀ ਪਹੁੰਚਯੋਗਤਾ ਦੱਸਦਾ ਹੈ; ਹਰ ਤਾਲਿਕਾ ਦੀ Region ਵੰਡ ਅਤੇ ਹੌਟਸਪਾਟ ਲਈ ਵਾਧੂ PD ਅੰਕੜਾ ਇੰਟਰਫੇਸ ਚਾਹੀਦੇ ਹਨ।

## ਟੈਸਟਿੰਗ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

ਟੈਸਟ ਕਵਰੇਜ:

- `clap_args` ਪਾਰਸਿੰਗ, `serde_nt` ਕੌਨਫਿਗਰੇਸ਼ਨ ਪ੍ਰਾਥਮਿਕਤਾ, `--sslmode` / `--no-tls` ਅਤੇ `role@tenant` ਟਾਰਗੇਟ ਫਾਰਮੈਟਿੰਗ।
- SQL ਜਨਰੇਸ਼ਨ, ਸਮੇਂ ਦੀ ਮਿਆਦ ਦਾ ਪਾਰਸਿੰਗ, JSON/CSV ਫਾਰਮੈਟਿੰਗ ਅਤੇ ਹੈਸ਼ ਬਲਾਕਿੰਗ ਲੌਜਿਕ।
- `pg/net` ਲਿਸਨਰ ਦੀ ਵਰਤੋਂ ਨਾਲ ਬਣਾਇਆ ਹਲਕਾ mock PG Wire ਰਿਸਪਾਂਡਰ: ਪਲੇਨ-ਟੈਕਸਟ ਅਤੇ SCRAM-SHA-256 ਪ੍ਰਮਾਣੀਕਰਨ, `shell -c`, `billing current`, `tenant create` DDL ਦੀ ਅਕਸਰ-ਜਿਵੇਂ-ਵੈਧਤਾ, ਅਤੇ `42501` ਪਾਰਥਰੂ।
- `sslmode=allow` ਪਲੇਨ-ਟੈਕਸਟ ਦੇ `28000` ਨਾਲ ਨਕਾਰੇ ਜਾਣ ਤੋਂ ਬਾਅਦ ਮੁੜ ਕਨੈਕਟ ਕਰਕੇ TLS ਵਿੱਚ ਅੱਪਗ੍ਰੇਡ ਕਰਦਾ ਹੈ; `hash_page` ਵਿੱਚ ਗਲਤੀ ਤੋਂ ਬਾਅਦ ਵੀ ਕਨੈਕਸ਼ਨ ਮੁੜ ਵਰਤਿਆ ਜਾ ਸਕਦਾ ਹੈ।
- PD ਅਤੇ PG ਐਂਡਪੋਇੰਟਾਂ ਦੀ ਨਕਲ ਕਰਕੇ ਪੁਸ਼ਟੀ ਕਰਦਾ ਹੈ ਕਿ ਆਫ਼ਲਾਈਨ ਜਾਂ ਉੱਚ-ਲੋਡ ਵਾਲੇ Store, ਗਾਇਬ Regionਾਂ ਦੀ ਗਿਣਤੀ, ਜਾਂ ਲਾਜ਼ਮੀ TLS ਦੇ ਨਕਾਰੇ ਜਾਣ ਵੇਲੇ `doctor` ਗੈਰ-ਸਿਫ਼ਰ ਐਗਜ਼ਿਟ ਕੋਡ ਵਾਪਸ ਕਰਦਾ ਹੈ।
