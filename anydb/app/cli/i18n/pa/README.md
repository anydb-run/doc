# anydb_cli

`anydb` ਕਿਸੇ ਵੀ anydb ਲਈ ਇਕੀਕ੍ਰਿਤ ਕਮਾਂਡ-ਲਾਈਨ ਐਂਟਰੀ ਪੁਆਇੰਟ ਹੈ: ਇਹ PostgreSQL v3 ਲਈ ਸ਼ੁੱਧ-Rust ਇੰਟਰਐਕਟਿਵ ਕਲਾਇੰਟ ਵੀ ਹੈ ਅਤੇ ਸੰਸਥਾਵਾਂ, ਡੇਟਾਬੇਸਾਂ, ਰੋਲਾਂ, ਰਿਪਲੀਕੇਸ਼ਨ ਅਤੇ ਬਿਲਿੰਗ ਲਈ ਵਨ-ਸਟਾਪ ਓਪਰੇਸ਼ਨ ਟੂਲ ਵੀ। ਬਾਈਨਰੀ ਦਾ ਨਾਮ `anydb`, ਕ੍ਰੇਟ ਦਾ ਨਾਮ `anydb_cli` ਹੈ, ਅਤੇ ਇਹ ਜਾਣ-ਬੁੱਝ ਕੇ `app/embed` ਉੱਤੇ ਨਿਰਭਰ ਨਹੀਂ ਰਹਿੰਦਾ, ਤਾਂ ਜੋ ਇਸਨੂੰ ਇੰਬੈਡਿਡ ਇੰਜਣ ਨਾਲ ਸਮਾਂਤਰ ਤੌਰ 'ਤੇ ਬਣਾਇਆ ਜਾ ਸਕੇ।

ਪ੍ਰੋਟੋਕੋਲ ਲੇਅਰ [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) ਤੋਂ ਫ੍ਰੇਮਿੰਗ ਅਤੇ TLS ਟ੍ਰਾਂਸਪੋਰਟ ਨੂੰ ਸਿੱਧਾ ਮੁੜ ਵਰਤਦੀ ਹੈ, ਅਤੇ [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) ਤੋਂ ਸਟਾਰਟਅੱਪ ਪੈਕੇਟ, SCRAM-SHA-256, `RowDescription` ਅਤੇ `DataRow` ਦੀ ਇਨਕੋਡਿੰਗ/ਡੀਕੋਡਿੰਗ ਵਰਤਦੀ ਹੈ। Keyspace ਅਤੇ ਹੈਲਥ-ਚੈੱਕ ਕਮਾਂਡਾਂ ਤੱਕ PD HTTP API v2 ਰਾਹੀਂ ਪਹੁੰਚ ਕੀਤੀ ਜਾਂਦੀ ਹੈ ਅਤੇ ਇਨ੍ਹਾਂ ਲਈ TiKV ਕਲਾਇੰਟ ਰਨਟਾਈਮ ਸ਼ੁਰੂ ਕਰਨ ਦੀ ਲੋੜ ਨਹੀਂ ਹੁੰਦੀ।

## ਵਿਸ਼ੇਸ਼ਤਾਵਾਂ

- ਸਿੰਗਲ-ਕੋਰ `hio` ਰਨਟਾਈਮ ਉੱਤੇ ਕਨੈਕਸ਼ਨ, TLS ਅਤੇ PD HTTP ਰਿਕਵੈਸਟ ਸਾਰੇ ਮੌਜੂਦਾ ਕੋਰ ਉੱਤੇ ਹੀ ਸੰਭਾਲੇ ਜਾਂਦੇ ਹਨ, ਅਤੇ ਥ੍ਰੈੱਡਾਂ ਵਿਚਕਾਰ ਕੋਈ ਸਾਂਝੀ ਸਥਿਤੀ ਨਹੀਂ ਹੁੰਦੀ।
- `clap_args` ਕਮਾਂਡ-ਲਾਈਨ ਪਾਰਸਿੰਗ ਸੰਭਾਲਦਾ ਹੈ ਅਤੇ ਆਟੋਮੈਟਿਕ `--version` / `--help` ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਹੈ; ਹਰੇਕ ਸਬਕਮਾਂਡ ਦਾ ਆਪਣਾ ਵੱਖਰਾ ਹੈਲਪ ਪੰਨਾ ਹੁੰਦਾ ਹੈ।
- `serde_nt` NestedText ਕਾਨਫਿਗਰੇਸ਼ਨ ਪੜ੍ਹਦਾ ਹੈ; ਪ੍ਰਾਥਮਿਕਤਾ ਦਾ ਕ੍ਰਮ ਨਿਰਧਾਰਤ ਹੈ: ਕਮਾਂਡ ਲਾਈਨ > ਐਨਵਾਇਰਨਮੈਂਟ ਵੇਰੀਏਬਲ > `.nt` > ਡਿਫਾਲਟ ਮੁੱਲ।
- ਪ੍ਰਮਾਣੀਕਰਨ ਕਲੀਅਰਟੈਕਸਟ, MD5 ਅਤੇ SCRAM-SHA-256 (RFC 5802 / 7677) ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਹੈ।
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ਅਤੇ `--no-tls` ਟ੍ਰਾਂਸਪੋਰਟ ਸੁਰੱਖਿਆ ਨੂੰ ਨਿਯੰਤਰਿਤ ਕਰਦੇ ਹਨ; `--no-tls` ਨੂੰ ਸਭ ਤੋਂ ਉੱਚੀ ਪ੍ਰਾਥਮਿਕਤਾ ਪ੍ਰਾਪਤ ਹੈ।
- ਨਤੀਜੇ ਇਕਸਾਰ ਤੌਰ 'ਤੇ ਸੰਰੇਖਿਤ ਤਾਲਿਕਾਵਾਂ, CSV ਜਾਂ JSON ਵਜੋਂ ਆਉਟਪੁੱਟ ਹੁੰਦੇ ਹਨ; JSON ਵਿੱਚ ਪੂਰਨ ਅੰਕ, ਫਲੋਟਿੰਗ-ਪੁਆਇੰਟ ਸੰਖਿਆਵਾਂ ਅਤੇ ਬੂਲੀਅਨ ਆਪਣੇ ਮੂਲ ਪ੍ਰਕਾਰ ਕਾਇਮ ਰੱਖਦੇ ਹਨ, ਜਦਕਿ ਬਾਕੀ ਸਾਰੇ ਮੁੱਲ ਸਟਰਿੰਗ ਵਜੋਂ ਜਾਰੀ ਕੀਤੇ ਜਾਂਦੇ ਹਨ।
- ਜਦੋਂ ਸਰਵਰ ਵੱਲੋਂ `42501` ਵਾਪਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, ਤਾਂ ਪ੍ਰਕਿਰਿਆ ਗੈਰ-ਸਿਫ਼ਰ ਕੋਡ ਨਾਲ ਸਮਾਪਤ ਹੁੰਦੀ ਹੈ ਅਤੇ ਕਾਰਵਾਈਯੋਗ HINT ਪ੍ਰਿੰਟ ਕਰਦੀ ਹੈ।

## ਬਿਲਡ ਅਤੇ ਚਲਾਓ

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

ਤੁਸੀਂ ਇਸਨੂੰ ਸਿੱਧਾ ਵੀ ਚਲਾ ਸਕਦੇ ਹੋ:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ਗਲੋਬਲ ਵਿਕਲਪ

| ਵਿਕਲਪ | ਵੇਰਵਾ |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ਪਤਾ, ਡਿਫਾਲਟ `127.0.0.1` |
| `--port <PORT>` | ਪੋਰਟ, ਡਿਫਾਲਟ `5432` |
| `--user <USER>` | ਲੌਗਇਨ ਰੋਲ, ਜਿਸਨੂੰ `role@org` ਦੇ ਰੂਪ ਵਿੱਚ ਲਿਖਿਆ ਜਾ ਸਕਦਾ ਹੈ |
| `--password <PASSWORD>` | ਪਾਸਵਰਡ; ਜੇ ਪ੍ਰਦਾਨ ਨਾ ਕੀਤਾ ਜਾਵੇ, ਤਾਂ `PGPASSWORD` ਪੜ੍ਹਦਾ ਹੈ |
| `--database <DATABASE>` | ਲਕਸ਼ਿਤ ਡੇਟਾਬੇਸ |
| `--org <ORG>` | ਸੈਸ਼ਨ org; `role@org` ਵਿੱਚ ਮੌਜੂਦ org ਉੱਤੇ ਪਹਿਲ ਕਰਦਾ ਹੈ |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace ਪ੍ਰੀਫਿਕਸ, ਡਿਫਾਲਟ `anydb` |
| `--pd <PD>` | PD HTTP ਪਤਾ, ਡਿਫਾਲਟ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | ਕਲੀਅਰਟੈਕਸਟ ਲਾਗੂ ਕਰੋ, `sslmode` ਨੂੰ ਅਣਡਿੱਠਾ ਕਰਕੇ |
| `--format <FORMAT>` | `table`, `json`, `csv`; ਡਿਫਾਲਟ `table` |
| `--config <PATH>` | ਇੱਕ `.nt` ਕੌਂਫਿਗਰੇਸ਼ਨ ਫ਼ਾਈਲ ਪੜ੍ਹਦਾ ਹੈ |

ਸਪਸ਼ਟ ਤੌਰ 'ਤੇ ਦਿੱਤਾ ਗਿਆ `--keyspace-prefix` anydbd ਨੂੰ `keyspace` ਸਟਾਰਟਅੱਪ ਪੈਰਾਮੀਟਰ ਵਜੋਂ ਭੇਜਿਆ ਜਾਂਦਾ ਹੈ ਅਤੇ ਇਸੇ ਸਮੇਂ `keyspace` / `doctor` ਸਬਕਮਾਂਡਾਂ ਵੱਲੋਂ PD API v2 ਤੱਕ ਪਹੁੰਚ ਕਰਨ ਲਈ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ।

ਲੌਗਇਨ ਰੂਟਿੰਗ `pg/server` ਨਾਲ ਸੰਰੇਖਿਤ ਹੈ:

1. `--org` ਨੂੰ `org` ਸਟਾਰਟਅੱਪ ਪੈਰਾਮੀਟਰ ਅਤੇ `options=-c org=...` ਰਾਹੀਂ ਪਾਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
2. `--user role@org` ਸੰਯੁਕਤ ਰੋਲ ਨਾਮ ਨੂੰ ਸਿੱਧਾ ਰੈਜ਼ੋਲਿਊਸ਼ਨ ਲਈ ਸਰਵਰ ਨੂੰ ਪਾਸ ਕਰਦਾ ਹੈ।
3. TLS SNI `--host` ਦੀ ਵਰਤੋਂ ਕਰਦਾ ਹੈ; ਜਦੋਂ ਕੋਈ ਸਰਟੀਫਿਕੇਟ `<org>.domain` ਪਰੰਪਰਾ ਨੂੰ ਓਵਰਰਾਈਟ ਕਰਦਾ ਹੈ, ਤਾਂ ਸਰਵਰ ਸਭ ਤੋਂ ਖੱਬੇ ਲੇਬਲ ਤੋਂ org ਨੂੰ ਰੈਜ਼ੋਲਵ ਕਰਦਾ ਹੈ।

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

`default_org_timeout` ਕੇਵਲ ਉਦੋਂ ਹੀ `statement_timeout` ਲਈ ਫਾਲਬੈਕ ਵਜੋਂ ਕੰਮ ਕਰਦਾ ਹੈ ਜਦੋਂ `org create` / `org set-timeout` ਵਿੱਚ ਕੋਈ ਵੀ ਟਾਈਮਆਉਟ ਪੈਰਾਮੀਟਰ ਸਪਸ਼ਟ ਤੌਰ 'ਤੇ ਨਾ ਦਿੱਤਾ ਗਿਆ ਹੋਵੇ। CLI ਕੋਈ ਗਲੋਬਲ ਹਾਰਡ ਕੈਪ ਲਾਗੂ ਨਹੀਂ ਕਰਦਾ; ਪ੍ਰਭਾਵੀ ਸੀਮਾ org, ਡੇਟਾਬੇਸ, ਰੋਲ ਅਤੇ ਸੈਸ਼ਨ ਪਰਤਾਂ ਵਿੱਚੋਂ ਸਭ ਤੋਂ ਛੋਟਾ ਗੈਰ-ਸਿਫ਼ਰ ਮੁੱਲ ਹੁੰਦੀ ਹੈ।

## ਸਬਕਮਾਂਡ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ਨੂੰ ਦੁਹਰਾਇਆ ਜਾ ਸਕਦਾ ਹੈ। ਇੰਟਰਐਕਟਿਵ ਮੋਡ ਵਿੱਚ, ਸਟੇਟਮੈਂਟ `;` 'ਤੇ ਸਮਾਪਤ ਹੁੰਦੇ ਹਨ, ਅਤੇ `\q`, `quit`, ਜਾਂ `exit` ਸੈਸ਼ਨ ਨੂੰ ਸਮਾਪਤ ਕਰਦੇ ਹਨ। `RowDescription` ਅਤੇ `DataRow` ਨੂੰ ਪ੍ਰੋਟੋਕੋਲ ਪਰਤ ਦੁਆਰਾ ਸਿੱਧਾ ਪਾਰਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਟੇਬਲ ਮੋਡ ਕਾਲਮਾਂ ਦੀਆਂ ਚੌੜਾਈਆਂ ਦੀ ਗਣਨਾ ਕਰਨ ਲਈ ਰੋਅਾਂ ਇਕੱਠੀਆਂ ਕਰਦਾ ਹੈ; CSV / JSON ਵੀ ਸਮਰਥਿਤ ਹਨ।

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ਡਿਫਾਲਟ ਤੌਰ 'ਤੇ ਕੇਵਲ ਲੋਡ ਕਰਦਾ ਹੈ; ਜੇ keyspace ਮੌਜੂਦ ਨਹੀਂ ਹੈ, ਤਾਂ `POST /pd/api/v2/keyspaces` ਰਿਕਵੇਸ਼ਨ ਜਾਰੀ ਕਰਨ ਲਈ `--auto-create` ਜੋੜੋ। ਜਦੋਂ ਸਟੇਟ `ENABLED` ਨਹੀਂ ਹੁੰਦਾ, ਤਾਂ `state` ਗੈਰ-ਸਿਫ਼ਰ ਐਗਜ਼ਿਟ ਕੋਡ ਵਾਪਸ ਕਰਦਾ ਹੈ।

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` ਮੌਜੂਦਾ ਸੈਸ਼ਨ ਵਿੱਚ `SET anydb.org` ਨਿਰਧਾਰਤ ਕਰਦਾ ਹੈ ਅਤੇ ਪ੍ਰੋਸੈਸ ਬੰਦ ਹੋਣ ਤੋਂ ਬਾਅਦ ਇਹ ਪਰਿਵਰਤਨ ਕਾਇਮ ਨਹੀਂ ਰਹਿੰਦਾ; ਅਗਲੇ ਕਮਾਂਡਾਂ ਨੂੰ ਸਪਸ਼ਟ ਤੌਰ 'ਤੇ `--org acme` ਪਾਸ ਕਰਨਾ ਚਾਹੀਦਾ ਹੈ।

ਟਾਈਮਆਊਟ ਪੈਰਾਮੀਟਰ `ms`, `s`, `m`, `h`, ਅਤੇ `d` ਸਫਿਕਸਾਂ ਦਾ ਸਮਰਥਨ ਕਰਦੇ ਹਨ, ਜਿਨ੍ਹਾਂ ਨਾਲ `CREATE ORG ... WITH (...)` ਜਾਂ `ALTER ORG ... SET (...)` ਤਿਆਰ ਹੁੰਦਾ ਹੈ।

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

ਜਦੋਂ `SET` ਮੌਜੂਦਾ org ਸੀਮਾ ਤੋਂ ਵੱਧ ਹੋ ਜਾਂਦਾ ਹੈ ਜਾਂ intra-org ਸੀਮਾ ਨੂੰ `0` 'ਤੇ ਸੈੱਟ ਕਰਦਾ ਹੈ, ਤਾਂ ਸਰਵਰ `42501` ਵਾਪਸ ਕਰਦਾ ਹੈ; CLI ਇਸਨੂੰ ਜਿਵੇਂ ਦਾ ਤਿਵੇਂ ਪ੍ਰਦਰਸ਼ਿਤ ਕਰਦਾ ਹੈ ਅਤੇ ਮੁੱਲ ਘਟਾਉਣ ਜਾਂ `OrgAdmin` ਨਾਲ ਸੰਪਰਕ ਕਰਨ ਦਾ ਸੁਝਾਅ ਦਿੰਦਾ ਹੈ। `RESET` ਕਾਰਨ ਚਾਈਲਡ ਲੇਅਰ org ਸੀਮਾ ਮੁੜ ਵਿਰਾਸਤ ਵਿੱਚ ਲੈਂਦਾ ਹੈ।

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ਰੋਲ `SYS_META_ROLE` (ਭੌਤਿਕ ਟੇਬਲ 14) ਵਿੱਚ ਸਟੋਰ ਹੁੰਦੇ ਹਨ ਅਤੇ org ਅਨੁਸਾਰ ਵੱਖਰੇ ਰਹਿੰਦੇ ਹਨ; ਇੱਕੋ ਨਾਂ ਵਾਲਾ ਰੋਲ ਹੋਰ orgs ਵਿੱਚ ਦਿਖਾਈ ਨਹੀਂ ਦਿੰਦਾ। `--conn-limit` ਅਤੇ ਟਾਈਮਆਊਟ ਸੀਮਾਵਾਂ ਵੀ org ਦੀ ਉੱਪਰੀ ਹੱਦ ਦੁਆਰਾ ਸੀਮਿਤ ਹੁੰਦੀਆਂ ਹਨ।

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` ਰਾਹੀਂ ਕੀਸੈੱਟ ਪੇਜਿੰਗ ਕਰਦਾ ਹੈ (`WHERE (pk...) > (last_pk...)`), ਅਤੇ O(1) ਮੈਮੋਰੀ ਨਾਲ ਹਰ ਕਤਾਰ ਨੂੰ ਸਟ੍ਰੀਮਿੰਗ ਢੰਗ ਨਾਲ 256-ਬਿੱਟ ਨਿਰਧਾਰਿਤ XOF ਹੈਸ਼ (`ihash`) ਦੀ ਗਣਨਾ ਕਰਦਾ ਹੈ। ਹਰ ਬਲਾਕ ਕਤਾਰਾਂ ਦੀ ਗਿਣਤੀ ਅਤੇ ਹੈਸ਼ ਦੀ ਤੁਲਨਾ ਕਰਦਾ ਹੈ; ਪਹਿਲੀ ਵਿਸੰਗਤੀ 'ਤੇ ਪੁਸ਼ਟੀ ਕੀਤੀਆਂ ਕਤਾਰਾਂ ਦੀ ਗਿਣਤੀ ਦਰਸਾਈ ਜਾਂਦੀ ਹੈ ਅਤੇ ਗੈਰ-ਸਿਫ਼ਰ ਐਗਜ਼ਿਟ ਕੋਡ ਵਾਪਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ। `--sslmode` / `--no-tls` ਦੋਵਾਂ ਸਿਰਿਆਂ 'ਤੇ ਇੱਕੋ ਸਮੇਂ ਲਾਗੂ ਹੁੰਦੇ ਹਨ।

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, ਅਤੇ `pg_billing_usage_daily` 'ਤੇ ਕੇਵਲ-ਪੜ੍ਹਨਯੋਗ ਕਵੇਰੀਆਂ। ਜਦੋਂ ਗਲੋਬਲ ਫਾਰਮੈਟ `table` ਹੋਵੇ ਤਾਂ `export` ਆਪਣੇ ਆਪ CSV 'ਤੇ ਵਾਪਸ ਆ ਜਾਂਦਾ ਹੈ; JSON ਵਜੋਂ ਐਕਸਪੋਰਟ ਕਰਨ ਲਈ `--format json` ਦੀ ਵਰਤੋਂ ਕਰੋ।

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

ਕ੍ਰਮਵਾਰ PD ਵਰਜ਼ਨ, API v2 ਕੀਸਪੇਸ ਸਥਿਤੀ, ਰੀਜਨਾਂ ਦੀ ਗਿਣਤੀ, ਸਟੋਰ ਸੂਚੀ (ਜੇ PD ਵੱਲੋਂ ਪ੍ਰਦਾਨ ਕੀਤੀ ਗਈ ਹੋਵੇ ਤਾਂ `slow_score` ਸਮੇਤ), ਅਤੇ ਪਲੇਨਟੈਕਸਟ ਕਨੈਕਟਿਵਿਟੀ ਦੇ ਨਾਲ-ਨਾਲ PostgreSQL ਪੋਰਟ ਉੱਤੇ `SSLRequest` ਪ੍ਰਤੀਕਿਰਿਆ ਦੀ ਜਾਂਚ ਕਰਦਾ ਹੈ। ਜਦੋਂ PD, TiKV (ਰੀਜਨਾਂ ਦੀ ਗਿਣਤੀ ਜਾਂ ਸਟੋਰ ਦੀ ਸਥਿਤੀ), ਜਾਂ PostgreSQL ਪ੍ਰੋਬ ਨਾਕਾਮ ਹੋ ਜਾਂਦੇ ਹਨ, ਜਾਂ ਕੋਈ ਕੀਸਪੇਸ ਗਾਇਬ ਜਾਂ ਅਕ੍ਰਿਅ ਹੋਵੇ, ਕੋਈ ਸਟੋਰ ਆਫ਼ਲਾਈਨ ਜਾਂ ਟੌਮਬਸਟੋਨਡ ਹੋਵੇ, ਜਾਂ `slow_score` 1 ਤੋਂ ਵੱਧ ਹੋਵੇ, ਤਾਂ ਗੈਰ-ਸਿਫ਼ਰ ਐਗਜ਼ਿਟ ਕੋਡ ਵਾਪਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਫਿਰ ਵੀ ਪੂਰਾ ਡਾਇਗਨੋਸਟਿਕ ਆਉਟਪੁੱਟ ਤਿਆਰ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।

## TLS ਨੋਟਸ

- `disable`: ਕੇਵਲ ਪਲੇਨਟੈਕਸਟ `StartupMessage` ਭੇਜਦਾ ਹੈ।
- `allow`: ਪਹਿਲਾਂ ਪਲੇਨਟੈਕਸਟ `StartupMessage` ਭੇਜਦਾ ਹੈ; ਜੇ ਸਰਵਰ ਇਸਨੂੰ ਰੱਦ ਕਰ ਦੇਵੇ (ਉਦਾਹਰਨ ਲਈ, `28000`), ਤਾਂ ਮੁੜ ਕਨੈਕਟ ਕਰਕੇ `SSLRequest` ਰਾਹੀਂ TLS ਵਿੱਚ ਅੱਪਗ੍ਰੇਡ ਕਰਦਾ ਹੈ। libpq ਦੇ ਅਨੁਕੂਲ।
- `prefer`: ਪਹਿਲਾਂ `SSLRequest` ਭੇਜਦਾ ਹੈ; ਜੇ ਸਰਵਰ ਸਵੀਕਾਰ ਕਰ ਲਵੇ ਤਾਂ TLS ਵਿੱਚ ਅੱਪਗ੍ਰੇਡ ਕਰਦਾ ਹੈ, ਅਤੇ ਜੇ ਰੱਦ ਕਰ ਦਿੱਤਾ ਜਾਵੇ ਜਾਂ ਹੈਂਡਸ਼ੇਕ ਨਾਕਾਮ ਹੋ ਜਾਵੇ ਤਾਂ ਪਲੇਨਟੈਕਸਟ ਉੱਤੇ ਵਾਪਸ ਆ ਜਾਂਦਾ ਹੈ।
- `require`: TLS ਅੱਪਗ੍ਰੇਡ ਲਾਜ਼ਮੀ ਹੈ, ਪਰ ਸਰਟੀਫਿਕੇਟ ਦੀ ਪੁਸ਼ਟੀ ਨਹੀਂ ਕੀਤੀ ਜਾਂਦੀ (libpq ਸੈਮਾਂਟਿਕਸ ਦੇ ਅਨੁਕੂਲ)।
- `verify-ca`: ਸਰਟੀਫਿਕੇਟ ਚੇਨ ਦੀ ਪੁਸ਼ਟੀ ਕਰਦਾ ਹੈ, ਪਰ ਹੋਸਟਨਾਮ ਦੀ ਨਹੀਂ; `verify-full`: ਚੇਨ ਅਤੇ ਹੋਸਟਨਾਮ ਦੋਵਾਂ ਦੀ ਪੁਸ਼ਟੀ ਕਰਦਾ ਹੈ। ਰੂਟ ਸਰਟੀਫਿਕੇਟ ਪਹਿਲਾਂ `SSL_CERT_FILE` ਤੋਂ ਪੜ੍ਹਿਆ ਜਾਂਦਾ ਹੈ; ਨਹੀਂ ਤਾਂ ਆਮ ਸਿਸਟਮ ਬੰਡਲਾਂ (Debian, RHEL, Alpine ਅਤੇ ਹੋਰ ਪਥਾਂ) ਨੂੰ ਕ੍ਰਮਵਾਰ ਜਾਂਚਿਆ ਜਾਂਦਾ ਹੈ, ਅਤੇ ਅੰਤ ਵਿੱਚ `SSL_CERT_DIR` ਡਾਇਰੈਕਟਰੀ ਉੱਤੇ ਫਾਲਬੈਕ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।

## ਜਾਣੇ-ਪਛਾਣੇ ਸੀਮਾਵਾਂ

- `repl slot-status`, `pg_replication_slots` ਤੋਂ ਕੱਚਾ LSN ਆਉਟਪੁੱਟ ਕਰਦਾ ਹੈ; `pgoutput` ਅਤੇ TiKV `ResolvedTs` ਲਈ ਐਂਡ-ਟੂ-ਐਂਡ ਲੇਟੈਂਸੀ ਨੂੰ TiKV/CDC ਰਨਟਾਈਮ ਨਾਲ ਸਿੱਧਾ ਕਨੈਕਸ਼ਨ ਚਾਹੀਦਾ ਹੈ, ਜੋ ਇਹ CLI ਸਥਾਪਤ ਨਹੀਂ ਕਰਦਾ।
- `doctor`, PD, ਕੀਸਪੇਸ, ਕੁੱਲ ਰੀਜਨ ਗਿਣਤੀ, ਸਟੋਰ ਸਿਹਤ (PD ਵੱਲੋਂ ਉਜਾਗਰ ਕੀਤੇ `slow_score` ਸਮੇਤ), ਅਤੇ PG ਪੋਰਟ ਪਹੁੰਚਯੋਗਤਾ ਬਾਰੇ ਰਿਪੋਰਟ ਕਰਦਾ ਹੈ; ਪ੍ਰਤੀ-ਟੇਬਲ ਰੀਜਨ ਵੰਡ ਅਤੇ ਹੌਟਸਪਾਟ ਪਛਾਣ ਲਈ ਵਾਧੂ PD ਅੰਕੜਾ ਇੰਟਰਫੇਸਾਂ ਦੀ ਲੋੜ ਹੁੰਦੀ ਹੈ।

## ਟੈਸਟ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

ਟੈਸਟ ਕਵਰੇਜ:

- `clap_args` ਪਾਰਸਿੰਗ, `serde_nt` ਕਾਨਫਿਗਰੇਸ਼ਨ ਪ੍ਰਾਥਮਿਕਤਾ, `--sslmode` / `--no-tls`, ਅਤੇ `role@org` ਟਾਰਗੇਟ ਫਾਰਮੈਟਿੰਗ।
- SQL ਜਨਰੇਸ਼ਨ, ਅਵਧੀ ਪਾਰਸਿੰਗ, JSON/CSV ਫਾਰਮੈਟਿੰਗ, ਅਤੇ ਹੈਸ਼ ਚੰਕਿੰਗ ਲੌਜਿਕ।
- `pg/net` ਲਿਸਨਰ ਉੱਤੇ ਨਿਰਮਿਤ ਇੱਕ ਹਲਕਾ-ਫੁਲਕਾ ਮਾਕ PG Wire ਰਿਸਪੌਂਡਰ: ਕਲੀਅਰਟੈਕਸਟ ਅਤੇ SCRAM-SHA-256 ਪ੍ਰਮਾਣੀਕਰਨ, `shell -c`, `billing current`, `org create` DDL ਪਾਸ-ਥਰੂ ਵੈਰੀਫਿਕੇਸ਼ਨ, ਅਤੇ `42501` ਪਾਸ-ਥਰੂ।
- `sslmode=allow`, ਪਲੇਨਟੈਕਸਟ ਨੂੰ `28000` ਨਾਲ ਰੱਦ ਕੀਤੇ ਜਾਣ ਤੋਂ ਬਾਅਦ ਮੁੜ ਕਨੈਕਟ ਕਰਕੇ TLS ਵਿੱਚ ਅੱਪਗ੍ਰੇਡ ਕਰਦਾ ਹੈ; `hash_page` ਤਰੁੱਟੀ ਤੋਂ ਬਾਅਦ ਵੀ ਕਨੈਕਸ਼ਨ ਮੁੜ ਵਰਤੋਂਯੋਗ ਰਹਿੰਦਾ ਹੈ।
- PD ਅਤੇ PG ਐਂਡਪੋਇੰਟਾਂ ਦੀ ਨਕਲ ਕਰਕੇ ਇਹ ਪੁਸ਼ਟੀ ਕੀਤੀ ਜਾਂਦੀ ਹੈ ਕਿ `doctor` ਇੱਕ ਗੈਰ-ਸਿਫ਼ਰ ਐਗਜ਼ਿਟ ਕੋਡ ਵਾਪਸ ਕਰਦਾ ਹੈ ਜਦੋਂ ਕੋਈ Store ਆਫ਼ਲਾਈਨ ਜਾਂ ਓਵਰਲੋਡ ਹੋਵੇ, ਖੇਤਰਾਂ ਦੀ ਗਿਣਤੀ ਗਾਇਬ ਹੋਵੇ, ਜਾਂ ਲੋੜੀਂਦਾ TLS ਰੱਦ ਕਰ ਦਿੱਤਾ ਜਾਵੇ।
