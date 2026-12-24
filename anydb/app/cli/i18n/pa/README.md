# anydb_cli

`anydb` anydb ਦਾ ਇਕਸਾਰ ਕਮਾਂਡ-ਲਾਈਨ ਪ੍ਰਵੇਸ਼-ਬਿੰਦੂ ਹੈ: ਇਹ PostgreSQL v3 ਲਈ ਸ਼ੁੱਧ Rust ਇੰਟਰਐਕਟਿਵ ਕਲਾਇੰਟ ਵੀ ਹੈ ਅਤੇ ਸੰਗਠਨਾਂ, ਡੇਟਾਬੇਸਾਂ, ਰੋਲਾਂ, ਰਿਪਲੀਕੇਸ਼ਨ ਅਤੇ ਬਿਲਿੰਗ ਲਈ ਸੰਪੂਰਨ ਓਪਰੇਸ਼ਨਸ ਟੂਲ ਵੀ। ਇਸ ਬਾਈਨਰੀ ਨੂੰ `anydb` ਅਤੇ crate ਨੂੰ `anydb_cli` ਦਾ ਨਾਮ ਦਿੱਤਾ ਗਿਆ ਹੈ; `app/embed` ਉੱਤੇ ਨਿਰਭਰਤਾ ਜਾਣ-ਬੁੱਝ ਕੇ ਟਾਲੀ ਗਈ ਹੈ ਤਾਂ ਜੋ ਇਸਨੂੰ ਇੰਬੈਡਿਡ ਇੰਜਣ ਨਾਲ ਸਮਾਂਤਰ ਬਿਲਡ ਕੀਤਾ ਜਾ ਸਕੇ।

ਪ੍ਰੋਟੋਕੋਲ ਪਰਤ ਸਿੱਧਾ [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) ਵਿੱਚ ਦਿੱਤੇ ਫ੍ਰੇਮ ਫਾਰਮੈਟ ਅਤੇ TLS ਟ੍ਰਾਂਸਮਿਸ਼ਨ ਨੂੰ, ਅਤੇ [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) ਵਿੱਚ ਦੇ ਸਟਾਰਟਅੱਪ ਪੈਕੇਟ, SCRAM-SHA-256, `RowDescription` ਅਤੇ `DataRow` ਦੇ ਐਨਕੋਡਿੰਗ/ਡੀਕੋਡਿੰਗ ਨੂੰ ਮੁੜ ਵਰਤਦੀ ਹੈ। ਕੀ-ਸਪੇਸ ਅਤੇ ਹੈਲਥ-ਚੈੱਕ ਕਮਾਂਡ PD HTTP API v2 ਰਾਹੀਂ ਐਕਸੈਸ ਕੀਤੇ ਜਾਂਦੇ ਹਨ; TiKV ਕਲਾਇੰਟ ਰਨਟਾਈਮ ਸ਼ੁਰੂ ਕਰਨ ਦੀ ਲੋੜ ਨਹੀਂ।

## ਵਿਸ਼ੇਸ਼ਤਾਵਾਂ

- ਸਿੰਗਲ-ਕੋਰ `hio` ਰਨਟਾਈਮ ਹੇਠ, ਕਨੈਕਸ਼ਨ, TLS ਅਤੇ PD HTTP ਰਿਕਵੈਸਟ ਸਾਰੇ ਮੌਜੂਦਾ ਕੋਰ ਉੱਤੇ ਹੀ ਸੰਭਾਲੇ ਜਾਂਦੇ ਹਨ; ਥ੍ਰੈੱਡਾਂ ਵਿਚਕਾਰ ਕੋਈ ਸਟੇਟ ਸਾਂਝੀ ਨਹੀਂ ਕੀਤੀ ਜਾਂਦੀ।
- `clap_args` ਕਮਾਂਡ-ਲਾਈਨ ਪਾਰਸਿੰਗ ਸੰਭਾਲਦਾ ਹੈ ਅਤੇ `--version` / `--help` ਆਪਣੇ ਆਪ ਪ੍ਰਦਾਨ ਕਰਨ ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਹੈ; ਹਰੇਕ ਸਬਕਮਾਂਡ ਦਾ ਆਪਣਾ ਸਹਾਇਤਾ-ਪੰਨਾ ਹੁੰਦਾ ਹੈ।
- `serde_nt` NestedText ਕੌਂਫਿਗਰੇਸ਼ਨ ਪੜ੍ਹਨ ਲਈ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ; ਪ੍ਰਾਥਮਿਕਤਾ ਦਾ ਕ੍ਰਮ ਨਿਸ਼ਚਿਤ ਹੈ: ਕਮਾਂਡ-ਲਾਈਨ > ਵਾਤਾਵਰਣ ਚਲਾਵੀ > `.nt` ਫਾਈਲ > ਡਿਫਾਲਟ ਮੁੱਲ।
- ਪ੍ਰਮਾਣੀਕਰਨ ਪਲੇਨਟੈਕਸਟ, MD5 ਅਤੇ SCRAM-SHA-256 (RFC 5802 / 7677) ਨੂੰ ਸਮਰਥਨ ਦਿੰਦਾ ਹੈ।
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ਅਤੇ `--no-tls` ਟ੍ਰਾਂਸਮਿਸ਼ਨ ਸੁਰੱਖਿਆ ਨੂੰ ਨਿਯੰਤਰਿਤ ਕਰਦੇ ਹਨ; ਇਨ੍ਹਾਂ ਵਿੱਚੋਂ `--no-tls` ਦੀ ਪ੍ਰਾਥਮਿਕਤਾ ਸਭ ਤੋਂ ਉੱਚੀ ਹੈ।
- ਨਤੀਜੇ ਇਕਸਾਰ ਢੰਗ ਨਾਲ ਅਲਾਈਨ ਕੀਤੀ ਟੇਬਲ, CSV ਜਾਂ JSON ਫਾਰਮੈਟ ਵਿੱਚ ਆਉਟਪੁੱਟ ਹੁੰਦੇ ਹਨ; JSON ਵਿੱਚ ਪੂਰਨ ਅੰਕ, ਫਲੋਟ ਅਤੇ ਬੂਲੀਅਨ ਆਪਣੇ ਮੂਲ ਪ੍ਰਕਾਰ ਵਜੋਂ ਸੰਭਾਲੇ ਜਾਂਦੇ ਹਨ, ਜਦਕਿ ਬਾਕੀ ਸਾਰੇ ਮੁੱਲ ਸਟ੍ਰਿੰਗ ਰੂਪ ਵਿੱਚ ਆਉਟਪੁੱਟ ਹੁੰਦੇ ਹਨ।
- ਜਦੋਂ ਸਰਵਰ `42501` ਵਾਪਸ ਕਰਦਾ ਹੈ, ਤਾਂ ਪ੍ਰੋਸੈਸ ਗੈਰ-ਸਿਫ਼ਰ ਐਗਜ਼ਿਟ ਕੋਡ ਨਾਲ ਸਮਾਪਤ ਹੁੰਦਾ ਹੈ ਅਤੇ ਇੱਕ ਕਾਰਵਾਈਯੋਗ HINT ਸੁਨੇਹਾ ਪ੍ਰਿੰਟ ਕਰਦਾ ਹੈ।

## ਬਿਲਡ ਅਤੇ ਚਲਾਓ

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

ਤੁਸੀਂ ਸਿੱਧਾ ਇਹ ਵੀ ਚਲਾ ਸਕਦੇ ਹੋ:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ਗਲੋਬਲ ਵਿਕਲਪ

| ਵਿਕਲਪ | ਵੇਰਵਾ |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ਪਤਾ, ਡਿਫਾਲਟ `127.0.0.1` |
| `--port <PORT>` | ਪੋਰਟ, ਡਿਫਾਲਟ `5432` |
| `--user <USER>` | ਲੌਗਇਨ ਰੋਲ; ਇਸਨੂੰ `role@org` ਰੂਪ ਵਿੱਚ ਲਿਖਿਆ ਜਾ ਸਕਦਾ ਹੈ |
| `--password <PASSWORD>` | ਪਾਸਵਰਡ; ਜੇ ਪ੍ਰਦਾਨ ਨਾ ਕੀਤਾ ਜਾਵੇ, ਤਾਂ `PGPASSWORD` ਤੋਂ ਪੜ੍ਹਿਆ ਜਾਂਦਾ ਹੈ |
| `--database <DATABASE>` | ਲਕਸ਼ਿਤ ਡੇਟਾਬੇਸ |
| `--org <ORG>` | ਸੈਸ਼ਨ ਸੰਗਠਨ; ਇਸਦੀ ਪ੍ਰਾਥਮਿਕਤਾ `role@org` ਵਿੱਚ ਦਿੱਤੇ ਸੰਗਠਨ ਨਾਲੋਂ ਵੱਧ ਹੈ |
| `--keyspace-prefix <PREFIX>` | API v2 ਕੀ-ਸਪੇਸ ਪ੍ਰੀਫਿਕਸ; ਡਿਫਾਲਟ `anydb` ਹੈ |
| `--pd <PD>` | PD HTTP ਪਤਾ, ਡਿਫਾਲਟ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | ਪਲੇਨਟੈਕਸਟ ਟ੍ਰਾਂਸਮਿਸ਼ਨ ਲਾਗੂ ਕਰਨਾ ਅਤੇ `sslmode` ਨੂੰ ਅਣਡਿੱਠਾ ਕਰਨਾ |
| `--format <FORMAT>` | `table`, `json`, `csv`; ਡਿਫਾਲਟ `table` ਹੈ |
| `--config <PATH>` | ਇੱਕ `.nt` ਕੌਂਫਿਗਰੇਸ਼ਨ ਫ਼ਾਈਲ ਪੜ੍ਹਦਾ ਹੈ |

ਸਪਸ਼ਟ ਤੌਰ ਉੱਤੇ ਦਿੱਤਾ `--keyspace-prefix` anydbd ਨੂੰ `keyspace` ਸਟਾਰਟਅੱਪ ਪੈਰਾਮੀਟਰ ਵਜੋਂ ਪਾਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ ਅਤੇ `keyspace` / `doctor` ਸਬਕਮਾਂਡਾਂ ਵੱਲੋਂ PD API v2 ਐਕਸੈਸ ਕਰਨ ਲਈ ਵੀ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ।

ਲੌਗਇਨ ਰੂਟਿੰਗ `pg/server` ਨਾਲ ਇਕਸਾਰ ਹੈ:

1. `--org` ਨੂੰ `org` ਸਟਾਰਟਅੱਪ ਪੈਰਾਮੀਟਰ ਅਤੇ `options=-c org=...` ਰਾਹੀਂ ਪਾਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
2. `--user role@org` ਰੋਲ ਦੇ ਸੰਯੁਕਤ ਨਾਮ ਨੂੰ ਸਿੱਧਾ ਸਰਵਰ ਨੂੰ ਪਾਰਸ ਕਰਨ ਲਈ ਪਾਸ ਕਰਦਾ ਹੈ।
3. TLS SNI ਲਈ `--host` ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ; ਜਦੋਂ ਸਰਟੀਫਿਕੇਟ `<org>.domain` ਰਵਾਇਤ ਨੂੰ ਕਵਰ ਕਰਦਾ ਹੈ, ਤਾਂ ਸਰਵਰ ਸਭ ਤੋਂ ਖੱਬੇ ਟੈਗ ਤੋਂ org ਪਾਰਸ ਕਰਦਾ ਹੈ।

## ਕੌਂਫਿਗਰੇਸ਼ਨ ਫ਼ਾਈਲਾਂ

NestedText ਕੌਂਫਿਗਰੇਸ਼ਨ ਉਦਾਹਰਨ:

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

`default_org_timeout` ਕੇਵਲ ਉਦੋਂ ਹੀ `statement_timeout` ਲਈ ਬੈਕਅੱਪ ਮੁੱਲ ਵਜੋਂ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ ਜਦੋਂ `org create` / `org set-timeout` ਵਿੱਚ ਟਾਈਮਆਉਟ ਪੈਰਾਮੀਟਰ ਸਪਸ਼ਟ ਤੌਰ ਉੱਤੇ ਨਾ ਦਿੱਤਾ ਗਿਆ ਹੋਵੇ। CLI ਨੇ ਕੋਈ ਗਲੋਬਲ ਕੱਟੜ ਸੀਮਾ ਨਹੀਂ ਰੱਖੀ; ਵਾਸਤਵਿਕ ਤੌਰ ਉੱਤੇ ਲਾਗੂ ਹੋਣ ਵਾਲੀ ਸੀਮਾ org, ਡੇਟਾਬੇਸ, ਰੋਲ ਅਤੇ ਸੈਸ਼ਨ—ਹਰ ਪੱਧਰ ਦੇ ਸਭ ਤੋਂ ਛੋਟੇ ਗੈਰ-ਸਿਫ਼ਰ ਮੁੱਲ ਹੈ।

## ਸਬਕਮਾਂਡ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ਨੂੰ ਵਾਰ-ਵਾਰ ਵਰਤਿਆ ਜਾ ਸਕਦਾ ਹੈ। ਇੰਟਰਐਕਟਿਵ ਮੋਡ ਵਿੱਚ ਸਟੇਟਮੈਂਟ `;` ਨਾਲ ਸਮਾਪਤ ਹੁੰਦੇ ਹਨ, ਅਤੇ `\q`, `quit` ਜਾਂ `exit` ਨਾਲ ਸੈਸ਼ਨ ਸਮਾਪਤ ਕੀਤਾ ਜਾ ਸਕਦਾ ਹੈ। `RowDescription` ਅਤੇ `DataRow` ਨੂੰ ਪ੍ਰੋਟੋਕੋਲ ਪਰਤ ਸਿੱਧੀ ਪਾਰਸ ਕਰਦੀ ਹੈ; ਟੇਬਲ ਮੋਡ ਕਾਲਮ ਚੌੜਾਈ ਦੀ ਗਣਨਾ ਲਈ ਲਾਈਨਾਂ ਇਕੱਠੀਆਂ ਕਰਦਾ ਹੈ; CSV / JSON ਫਾਰਮੈਟ ਵੀ ਸਮਰਥਿਤ ਹਨ।

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ਡਿਫਾਲਟ ਤੌਰ ਉੱਤੇ ਕੇਵਲ ਲੋਡਿੰਗ ਕਾਰਵਾਈ ਕਰਦਾ ਹੈ; ਜੇ keyspace ਮੌਜੂਦ ਨਾ ਹੋਵੇ, ਤਾਂ `--auto-create` ਜੋੜ ਕੇ `POST /pd/api/v2/keyspaces` ਰਿਕਵੈਸਟ ਭੇਜੀ ਜਾ ਸਕਦੀ ਹੈ। ਜਦੋਂ ਸਥਿਤੀ `ENABLED` ਨਾ ਹੋਵੇ, ਤਾਂ `state` ਗੈਰ-ਸਿਫ਼ਰ ਐਗਜ਼ਿਟ ਕੋਡ ਵਾਪਸ ਕਰਦਾ ਹੈ।

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` ਮੌਜੂਦਾ ਸੈਸ਼ਨ ਵਿੱਚ `SET anydb.org` ਨਿਫ਼ਰ ਕਰਦਾ ਹੈ, ਪਰ ਇਹ ਸੈਟਿੰਗ ਪ੍ਰੋਸੈਸ ਸਮਾਪਤ ਹੋਣ ਤੋਂ ਬਾਅਦ ਸੰਭਾਲੀ ਨਹੀਂ ਜਾਂਦੀ; ਅਗਲੀਆਂ ਕਮਾਂਡਾਂ ਨੂੰ `--org acme` ਸਪਸ਼ਟ ਤੌਰ ਉੱਤੇ ਪਾਸ ਕਰਨਾ ਚਾਹੀਦਾ ਹੈ।

ਟਾਈਮਆਉਟ ਪੈਰਾਮੀਟਰ `ms`, `s`, `m`, `h` ਅਤੇ `d` ਸਫਿਕਸਾਂ ਨੂੰ ਸਮਰਥਨ ਦਿੰਦੇ ਹਨ ਅਤੇ `CREATE ORG ... WITH (...)` ਜਾਂ `ALTER ORG ... SET (...)` ਜਨਰੇਟ ਕਰਦੇ ਹਨ।

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

ਜਦੋਂ `SET` ਮੌਜੂਦਾ ਸੰਗਠਨ ਦੀ ਸੀਮਾ

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ਭੂਮਿਕਾਵਾਂ `SYS_META_ROLE` (ਭੌਤਿਕ ਤਾਲਿਕਾ 14) ਵਿੱਚ ਸੰਭਾਲੀਆਂ ਜਾਂਦੀਆਂ ਹਨ ਅਤੇ ਸੰਗਠਨ ਅਨੁਸਾਰ ਵੱਖ ਕੀਤੀਆਂ ਜਾਂਦੀਆਂ ਹਨ; ਇੱਕੋ ਨਾਂ ਵਾਲੀਆਂ ਭੂਮਿਕਾਵਾਂ ਹੋਰ ਸੰਗਠਨਾਂ ਵਿੱਚ ਦਿਖਾਈ ਨਹੀਂ ਦਿੰਦੀਆਂ। `--conn-limit` ਅਤੇ ਟਾਈਮਆਉਟ ਉੱਪਰੀ ਹੱਦ ਵੀ ਸੰਗਠਨ ਦੀ ਉੱਪਰੀ ਹੱਦ ਦੇ ਅਧੀਨ ਹਨ।

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` (ਅਰਥਾਤ `WHERE (pk...) > (last_pk...)`) ਰਾਹੀਂ ਕੀ-ਸੈੱਟ ਪੇਜਿੰਗ ਕਰਦਾ ਹੈ ਅਤੇ O(1) ਮੈਮੋਰੀ ਵਿੱਚ ਲਾਈਨ-ਦਰ-ਲਾਈਨ ਸਟ੍ਰੀਮ ਕਰਕੇ 256-ਬਿੱਟ ਨਿਰਧਾਰਿਤ XOF ਹੈਸ਼ (`ihash`) ਦੀ ਗਣਨਾ ਕਰਦਾ ਹੈ। ਹਰੇਕ ਬਲਾਕ ਵਿੱਚ ਲਾਈਨਾਂ ਦੀ ਗਿਣਤੀ ਅਤੇ ਹੈਸ਼ ਮੁੱਲ ਦੀ ਤੁਲਨਾ ਕੀਤੀ ਜਾਂਦੀ ਹੈ; ਪਹਿਲੀ ਵਾਰ ਕੋਈ ਅੰਤਰ ਮਿਲਦਿਆਂ, ਪੁਸ਼ਟੀ ਕੀਤੀਆਂ ਲਾਈਨਾਂ ਦੀ ਗਿਣਤੀ ਦਰਸਾਈ ਜਾਂਦੀ ਹੈ ਅਤੇ ਗੈਰ-ਸਿਫ਼ਰ ਐਗਜ਼ਿਟ ਕੋਡ ਵਾਪਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ। `--sslmode` / `--no-tls` ਦੋਵਾਂ ਸਿਰਿਆਂ ਉੱਤੇ ਲਾਗੂ ਹੁੰਦੇ ਹਨ।

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ਅਤੇ `pg_billing_usage_daily` ਲਈ ਕੇਵਲ-ਪੜ੍ਹਨਯੋਗ ਕਵੇਰੀਆਂ। ਜਦੋਂ ਗਲੋਬਲ ਫਾਰਮੈਟ `table` ਹੋਵੇ, ਤਾਂ `export` ਆਪਣੇ ਆਪ CSV ਵੱਲ ਵਾਪਸ ਚਲਾ ਜਾਂਦਾ ਹੈ; JSON ਵਿੱਚ ਐਕਸਪੋਰਟ ਕਰਨ ਲਈ `--format json` ਦੀ ਵਰਤੋਂ ਕਰੋ।

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

ਕ੍ਰਮਵਾਰ PD ਵਰਜ਼ਨ, API v2 ਕੀ-ਸਪੇਸ ਦੀ ਸਥਿਤੀ, Regionਾਂ ਦੀ ਗਿਣਤੀ, Store ਸੂਚੀ (ਜੇ PD ਨੇ `slow_score` ਪ੍ਰਦਾਨ ਕੀਤਾ ਹੋਵੇ, ਤਾਂ ਇਸ ਦੀ ਵੀ ਜਾਂਚ ਕਰੋ), ਅਤੇ PostgreSQL ਪੋਰਟ ਉੱਤੇ ਪਲੇਨ-ਟੈਕਸਟ ਕਨੈਕਸ਼ਨ ਤੇ `SSLRequest` ਦੇ ਜਵਾਬ ਦੀ ਜਾਂਚ ਕਰੋ। ਜੇ PD, TiKV (Regionਾਂ ਦੀ ਗਿਣਤੀ ਜਾਂ Store ਦੀ ਸਥਿਤੀ) ਜਾਂ PostgreSQL ਦੀ ਜਾਂਚ ਅਸਫਲ ਹੋਵੇ, ਜਾਂ ਕੀ-ਸਪੇਸ ਗਾਇਬ/ਅਕਰਿਆਸ਼ੀਲ ਹੋਵੇ, Store ਆਫ਼ਲਾਈਨ/ਟੈਂਬਸਟੋਨ ਹੋ ਗਿਆ ਹੋਵੇ, ਜਾਂ `slow_score` 1 ਤੋਂ ਵੱਧ ਹੋਵੇ, ਤਾਂ ਪ੍ਰੋਗਰਾਮ ਗੈਰ-ਸਿਫ਼ਰ ਐਗਜ਼ਿਟ ਕੋਡ ਵਾਪਸ ਕਰੇਗਾ; ਪਰ ਪੂਰਾ ਡਾਇਗਨੋਸਟਿਕ ਆਉਟਪੁੱਟ ਫਿਰ ਵੀ ਤਿਆਰ ਹੋਵੇਗਾ।

## TLS ਨਾਲ ਸੰਬੰਧਿਤ ਨਿਰਦੇਸ਼

- `disable`: ਕੇਵਲ ਪਲੇਨ-ਟੈਕਸਟ `StartupMessage` ਭੇਜੋ।
- `allow`: ਪਹਿਲਾਂ ਪਲੇਨ-ਟੈਕਸਟ `StartupMessage` ਭੇਜੋ; ਜੇ ਸਰਵਰ ਇਸਨੂੰ ਰੱਦ ਕਰੇ (ਉਦਾਹਰਨ ਲਈ `28000` ਵਾਪਸ ਕਰਕੇ), ਤਾਂ ਮੁੜ ਕਨੈਕਟ ਕਰਕੇ `SSLRequest` ਰਾਹੀਂ TLS ਵਿੱਚ ਅੱਪਗ੍ਰੇਡ ਕਰੋ। ਇਹ libpq ਦੇ ਵਿਹਾਰ ਨਾਲ ਮੇਲ ਖਾਂਦਾ ਹੈ।
- `prefer`: ਪਹਿਲਾਂ `SSLRequest` ਭੇਜੋ; ਜੇ ਸਰਵਰ ਇਸਨੂੰ ਸਵੀਕਾਰ ਕਰੇ, ਤਾਂ TLS ਵਿੱਚ ਅੱਪਗ੍ਰੇਡ ਕਰੋ, ਜੇ ਰੱਦ ਕਰੇ ਜਾਂ ਹੈਂਡਸ਼ੇਕ ਅਸਫਲ ਹੋਵੇ, ਤਾਂ ਪਲੇਨ-ਟੈਕਸਟ ਕਨੈਕਸ਼ਨ ਵੱਲ ਵਾਪਸ ਆਓ।
- `require`: TLS ਵਿੱਚ ਅੱਪਗ੍ਰੇਡ ਕਰਨਾ ਲਾਜ਼ਮੀ ਹੈ, ਪਰ ਸਰਟੀਫਿਕੇਟਾਂ ਦੀ ਪੁਸ਼ਟੀ ਨਹੀਂ ਕੀਤੀ ਜਾਂਦੀ (libpq ਦੇ ਅਰਥ-ਨਿਯਮਾਂ ਨਾਲ ਮੇਲ ਖਾਂਦਾ ਹੈ)।
- `verify-ca`: ਸਰਟੀਫਿਕੇਟ ਚੇਨ ਦੀ ਪੁਸ਼ਟੀ ਕਰੋ, ਪਰ ਹੋਸਟਨਾਮ ਦੀ ਨਹੀਂ; `verify-full`: ਸਰਟੀਫਿਕੇਟ ਚੇਨ ਅਤੇ ਹੋਸਟਨਾਮ ਦੋਵਾਂ ਦੀ ਪੁਸ਼ਟੀ ਕਰੋ। ਪਹਿਲਾਂ `SSL_CERT_FILE` ਤੋਂ ਰੂਟ ਸਰਟੀਫਿਕੇਟ ਪੜ੍ਹੋ; ਜੇ ਨਾ ਮਿਲੇ, ਤਾਂ ਕ੍ਰਮਵਾਰ ਆਮ ਸਿਸਟਮ ਸਰਟੀਫਿਕੇਟ ਪੈਕੇਜਾਂ (Debian, RHEL, Alpine ਅਤੇ ਹੋਰ ਪਾਥਾਂ) ਨੂੰ ਅਜ਼ਮਾਓ, ਅਤੇ ਅੰਤ ਵਿੱਚ `SSL_CERT_DIR` ਡਾਇਰੈਕਟਰੀ ਵੱਲ ਵਾਪਸ ਆਓ।

## ਜਾਣੇ-ਪਛਾਣੇ ਸੀਮਾਵਾਂ

- `repl slot-status` ਦਾ ਆਉਟਪੁੱਟ `pg_replication_slots` ਵਿੱਚ ਮੌਜੂਦ ਮੂਲ LSN ਹੈ; `pgoutput` ਅਤੇ TiKV ਦੇ `ResolvedTs` ਦੇ ਐਂਡ-ਟੂ-ਐਂਡ ਲੇਟੈਂਸੀ ਲਈ TiKV/CDC ਰਨਟਾਈਮ ਨਾਲ ਸਿੱਧਾ ਕਨੈਕਸ਼ਨ ਲੋੜੀਂਦਾ ਹੈ, ਜਦਕਿ ਇਹ CLI ਅਜਿਹਾ ਕਨੈਕਸ਼ਨ ਸਥਾਪਤ ਨਹੀਂ ਕਰਦਾ।
- `doctor` PD, ਕੀ-ਸਪੇਸ, Regionਾਂ ਦੀ ਕੁੱਲ ਗਿਣਤੀ, Store ਦੀ ਸਿਹਤ-ਸਥਿਤੀ (PD ਵੱਲੋਂ ਪ੍ਰਦਾਨ ਕੀਤੇ `slow_score` ਸਮੇਤ) ਅਤੇ PG ਪੋਰਟ ਦੀ ਪਹੁੰਚਯੋਗਤਾ ਬਾਰੇ ਰਿਪੋਰਟ ਕਰੇਗਾ; ਟੇਬਲ-ਪੱਧਰੀ Region ਵੰਡ ਅਤੇ ਹੌਟਸਪਾਟ ਜਾਂਚ ਲਈ PD ਦੇ ਵਾਧੂ ਅੰਕੜਾ ਇੰਟਰਫੇਸ ਲੋੜੀਂਦੇ ਹਨ।

## ਟੈਸਟ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

ਟੈਸਟ ਕਵਰੇਜ:

- `clap_args` ਪਾਰਸਿੰਗ, `serde_nt` ਕੌਨਫਿਗਰੇਸ਼ਨ ਪ੍ਰਾਥਮਿਕਤਾ, `--sslmode` / `--no-tls` ਅਤੇ `role@org` ਟਾਰਗੇਟ ਫਾਰਮੈਟ।
- SQL ਜਨਰੇਸ਼ਨ, ਸਮੇਂ ਦੀ ਮਿਆਦ ਦੀ ਪਾਰਸਿੰਗ, JSON/CSV ਫਾਰਮੈਟਿੰਗ ਅਤੇ ਹੈਸ਼-ਚੰਕਿੰਗ ਲੌਜਿਕ।
- `pg/net` ਲਿਸਨਰ ਉੱਤੇ ਆਧਾਰਿਤ ਹਲਕਾ-ਫੁਲਕਾ PG Wire ਸਿਮੂਲੇਟਿਡ ਰਿਸਪਾਂਡਰ: ਪਲੇਨ-ਟੈਕਸਟ ਅਤੇ SCRAM-SHA-256 ਪ੍ਰਮਾਣੀਕਰਨ, `shell -c`, `billing current`, `org create` DDL ਪਾਰਥਰੂ ਪੁਸ਼ਟੀ ਅਤੇ `42501` ਪਾਰਥਰੂ ਟ੍ਰਾਂਸਮਿਸ਼ਨ ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਹੈ।
- `sslmode=allow` ਪਲੇਨ-ਟੈਕਸਟ ਕਨੈਕਸ਼ਨ `28000` ਤਰੁੱਟੀ ਕਾਰਨ ਰੱਦ ਹੋਣ ਮਗਰੋਂ ਮੁੜ ਕਨੈਕਟ ਕਰਕੇ TLS ਵਿੱਚ ਅੱਪਗ੍ਰੇਡ ਕਰਦਾ ਹੈ; `hash_page` ਤਰੁੱਟੀ ਆਉਣ ਦੇ ਬਾਵਜੂਦ ਕਨੈਕਸ਼ਨ ਦੀ ਮੁੜ ਵਰਤੋਂ ਕੀਤੀ ਜਾ ਸਕਦੀ ਹੈ।
- PD ਅਤੇ PG ਐਂਡਪੋਇੰਟਾਂ ਦੀ ਨਕਲ ਕਰਕੇ ਪੁਸ਼ਟੀ ਕਰੋ ਕਿ ਜਦੋਂ Store ਆਫ਼ਲਾਈਨ ਜਾਂ ਓਵਰਲੋਡ ਹੋਵੇ, Regionਾਂ ਦੀ ਗਿਣਤੀ ਗਾਇਬ ਹੋਵੇ, ਜਾਂ ਲੋੜੀਂਦਾ TLS ਰੱਦ ਕਰ ਦਿੱਤਾ ਜਾਵੇ, ਤਾਂ `doctor` ਗੈਰ-ਸਿਫ਼ਰ ਐਗਜ਼ਿਟ ਕੋਡ ਵਾਪਸ ਕਰਦਾ ਹੈ ਜਾਂ ਨਹੀਂ।
