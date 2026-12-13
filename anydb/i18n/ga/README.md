# AnyDB

Is éard is AnyDB ann ná bunachar sonraí scáipthe ilphrótacail a scríobhadh go hiomlán i Rust, á thógáil ar stóras eochair-luach [TiKV](https://github.com/tikv/tikv) agus ar sheomráíocht gan-luach in aghaidh an chreasa, le compordacht indigh le ceithre phrótacal: PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) agus Valkey(Redis).

Cúisíonn sé ilphrótacal ar bhunús amháin stórais scáipthe, il-tenantaigh agus méadrú, ag seachamh cothabháil chlaistearacha ar leith d'innill éagsúla; go comhthreomhar, tacaíonn sé le leathnú cothrománach réidh faoi scála deic milliún agus le seirbhís a sholáthar do mhiliún naisc fhalamha.

Ina theannta sin, is féidir le AnyDB oibriú mar phríomhbhunachar neamhspleách, nó is féidir é a chur i bhfeidhm go díreach mar shlabhra don phríomhbhunachar atá ann cheana féin de PostgreSQL(PG), MariaDB(MySQL), Oracle, Valkey(Redis), le haghaidh cúltaca idirmháistir, dí-ionsáint anailíse léamh-amháin agus gluailliú céim-úil.

## Tacaíocht Phrótacal

Tá gach prótacal caitheamhach ar an áireadán go réamhshocraithe, agus is féidir iad a ghearradh de réir gá atá ag togal feidhme Cargo; éisteach gach prótacal ar phort neamhspleách, agus scaradh chuidíochtaí Keyspace le réamhfhocail inshocrúil, mar sin is féidir claistear amháin TiKV iarratas ó shamplaí AnyDB éagsúla gan idirghabháil.

| Prótacal | Port Réamhshocraithe | Togal Feidhme | Raon Comhordachta agus Athchóipeála |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Prótacal PostgreSQL 19 agus athchóipeáil loighciúil dhéthreo `pgoutput` |
| MariaDB(MySQL) | `3306` | `mariadb` | Prótacal MariaDB 11.8 agus athchóipeáil dhéthreo Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Ciall ar mhúnla [IvorySQL](https://github.com/IvorySQL/IvorySQL), prátacal TNS agus sruth athraithe loighciúil |
| Valkey(Redis) | `6379` | `valkey` | Prótacal Valkey 9.2 (RESP2 mar réamhshocruithe, tacaíonn le `HELLO 3` chun RESP3 a uasghrúdú), Lua 5.1/Function (RESP2 mar réamhshocruithe, tacaíonn le `setresp(3)` chun RESP3 a chur i gceatadú) agus athchóipeáil `PSYNC2`/AOF |

Tá an t-aththástáil tosaigh-deireanaigh don ghné chomhordachta den phríomhphróisis, don ghné leabharfóin oscailte agus do uirlisí bainistíochta i [compat](https://atomgit.com/anydb/compat).

## Slabhraí agus Cúltaca Idirmháistir

Trí shreabhanna athchóipeála indigh gach prótacal a chur isteach, is féidir le AnyDB sonraí a shioncronú mar shlabhra gan an phríomhbhunachar gnó nó cód an aip a athrú:

- Cúltaca sábháilteachta idirmháistir: ginearálú athraí ón bpríomhbhunachar arnaithré tras-thionscadal, agus stóráil lúnach ar chlaistear TiKV amháin.
- Dí-ionsáint léamh-amháin agus tuairiscí: glacadh ceist léamh-amháin, easchair staitistiúil agus tarraing cúltaca, ag laghdú an strais ar an bpríomhbhunachar foinsí.
- Cosaint dhéthreo ar fhonn agus aonrú gráide: nochtáil fhoinse trádtaí chun athchóipeáil loighciúil a sheachaint, tacaíocht do chomparáid dáscríbhe agus cleachtadh aonruithe le linn an ghluailliú.

## Il-tenantaigh agus Baineasacht

- Scaradh tenanta agus bunachar: tacaíocht le haimhreit `u64` do theantanna agus le haimhreit `u64` do bhunachar; ní úsáideonn tenanta fhalamha ach thart ar 1 KB meiteashonraí, ní dhíonnar crith néimh neamhspleách ná Réigiún folamh.
- Sceidealú nasc agus diúchtaigh: bunaithe ar [hio](https://crates.io/crates/hio), curfá chomhcheangail in aghaidh an chreasa agus léas cainneamh gan-luach, is féidir staid nasc fhalamh a chur ar fhuinneog chun an talamh cuimhne a rialú.
- Rialú ceithre leibhéil ama: de réir tenanta, bunachar, úsáideoir, seisiún, úsáid an luach is lú neamh-nol mar uachtar ama, chun ceist mall agus trádtaí faide a choinneáil faoi rialú.
- Gníomhú úsáide: staitistic ríomhaire agus stórais i am fíor de réir tenanta, bunachar agus úsáideoir, le haghaidh córas íocaíochta il-tenantaithe a thógáil.

## Coimpléasc Móra agus Roinn Easctha Cínisis

- Stóráil coimpléasc billiúin: faoi Valkey(Redis), roinn Hash, Set, ZSet, List, Stream, Bitmap in eochracha fochuidíocha de réir leagan in TiKV; déantar díol coimpléasc mhóra trí athrú leagáin le glanadh asínchrónach sa chúlra; cait chlaonta ar shreabh athraithe agus ar fhiosrú eatar-ghreasaí.
- Roinn easctha Cínisis agus cuimsiú léiriú: Úsáideann cuimsiú léiriú SQL agus cuimsiú Valkey [mcut](https://crates.io/crates/mcut) do roinnt easctha Cínisis agus [lexf](https://crates.io/crates/lexf) do chomhcheanglaíocht fhocla chun innéacs inbhéartaithe a thógáil.

## Struchtúr Módúil

| Eangaí | Dáil |
| --- | --- |
| `core/` | Cinn neamhspleách ar phrótacal, codáil uimhriúil, sraitheachú tuiple agus ríomh eiphréimí vectach |
| `codec/` | Codáil déanaitheach agus uirlisí giniúna cód |
| `kv/` | Sraith aistrim gRPC TiKV, rialú srutha, láimhseáil chuidíochtaí Keyspace agus comhoiriú trádtaí |
| `engine/` | Meiteashonraí eangach, AutoID, innéacs, stóráil trádtaí, DDL ar-líne, páirteáil agus cuimsiú léiriú |
| `pg/` | Prótacal sreangach PostgreSQL, nasc líonra, SPI, athchóipeáil loighciúil agus an t-áireadán |
| `sql/` | Anailís SQL, optamaitheoir, cruthú plean rith, amaileacht chórais, teanga phróisis agus brúidiú |
| `plugin/` | Leathnú isteach agus comhordú C ABI PostgreSQL |
| `app/` | Runtaim isteach, daonach seirbhíse agus uirlisí línis eoláisteach |
| `tests/` | Tástáil comhordachta bhunúsach agus cásanna dearbhaíochta tosaigh-deireanaigh |

## Tosú tapa le huirlisí

Clónaigh an stór neamhspleách [leaganuithe huirlisí AnyDB](https://github.com/anydb-run/docker) chun clúster léirithe nó timpeallacht forbartha áitiúil le comhéadan ionsuite a thriail le cliceáil amháin:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Clúster léirithe íosta (le sonraí seasta naiscthe ag ./data/pd agus ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Nó tosú le timpeallacht forbartha áitiúil aon-chliceáil le comhéadan pgAdmin gan focal faire
cd dev && ./up.js
```

Ar líonraí sa tSín, féadfar seoladh AtomGit `https://atomgit.com/anydb/docker.git` a úsáid in ionad; féach [docker](https://atomgit.com/anydb/docker) le haghaidh tuilleadh eolais faoi chumraíochtaí agus paraiméadair.

## Tógáil agus Rith

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Úsáideann comhaid socraithe formáid [NestedText](https://nestedtext.org/) (anailísithe ag [serde_nt](https://crates.io/crates/serde_nt)):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspaces`: Ainm chuidíochta Keyspace API v2.
- `auto_create_keyspaces`: An cruthaítear an Keyspace go huathoibríoch trí PD má bhaineann sé.
- `worker_core_cnt`: Líon creasaí oibre, in a le 1 crith néimh bunstruchtúil a dhíol go huathoibríoch le CDC agus GC a chur i gcrích.
- `plain_listen`: Seoladh éisteach do sheirbhís shleasa.
- `admin_listen`: Seoladh éisteach don bhainistíocht agus do mheáchain.
- `default_tenant_timeout`: Teimpléad ama neamhshocraithe do theant nua (milliriúin, `0` = gan sriant).
- `tls_mode`: Múnla sláinte aistrim, tacaíonn le `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: Liosta seoltaí nóid PD roinnte le camáin.

Féach [bench](https://atomgit.com/anydb/bench) le haghaidh torthaí comhparáide agus tástáil feidhm.
