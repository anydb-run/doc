# anydb_fts

Ang tatlong pangalawang kakayahan ng anydb: full-text search, row-level security, at cluster event notification.

Ang tatlong subsystem ay magkakahiwalay at lahat ay idinisenyo batay sa single-core ownership: hindi ibinabahagi sa pagitan ng mga thread ang session, plan cache, at storage handle; sa pagitan ng mga core, nagpapadala lamang ng mensahe sa pamamagitan ng `hio_mesh`.

## Full-text search

Iniimbak ng `TsVector` ang mga token, posisyon, at bigat na nakaayos ayon sa diksyonaryo; sinusuportahan ng `TsQuery` ang `&`, `|`, `!`, at mga position phrase na `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Tinatanggal ng English configuration ang mga stopword, ngunit patuloy pa rin ang posisyon counting, kaya ang agwat ng mga phrase na sumasaklaw sa mga stopword ay pareho sa PostgreSQL. Ang tokenization ay nagsasagawa lamang ng ASCII lowercase folding; ang mga multibyte character ay pinapanatili ayon sa orihinal na byte.

Hindi inilalagay ng inverted index ang buong posting list sa iisang key. Lahat ng row ay nagbabahagi ng `t{phys}_i{idx}{scope}` prefix; pinapayagan ng `ShardedGin::with_prefix` ang mga non-SQL engine na palitan ito ng `v{org}{db}V{ver}` logical prefix:

- `\x00 || token || \x01 || u48 shard`: compressed shard, kung saan ang value ay `roaring::RoaringBitmap` at bawat shard ay may hanggang `2^16` na document offset.
- `\x02 || doc_id`: siksik na row mula sa document patungo sa handle; `\x03 || type || handle`: mula sa handle patungo sa document ID.
- `\x04 || token || \x01 || doc_id`: `+1` / `-1` na increment para sa online na pagsusulat.
- `\x06 || doc_id`: kumpletong `tsvector`, binabasa lamang kapag kailangan para sa eksaktong pag-verify ng phrase o pag-sort.
- `\x07 || doc_id`: BM25 statistics row, na nag-e-encode ng haba ng document at term frequency ng bawat token, kaya hindi na kailangang basahin muli ang buong vector para sa pag-sort.

Ang mga document ID ay inilalaan ng `GinDoc` sequence ng `anydb_autoid`; hindi ito bumabalik sa dating estado kahit sa restart, pagbura, o compression.

Unang kino-compile ng boolean evaluation ang query sa isang postfix program at pagkatapos ay isinasagawa ito nang paunti-unti, nang hindi gumagawa ng boxed future para sa bawat node. Ginagamit ng `Not` ang stream-based complement scan sa mga document row, kaya hindi na kailangang i-materialize muna ang lahat ng document; direktang ibinabawas ng `And` ang mga negatibong item mula sa resulta ng naunang item. Ang negasyon ng phrase at weighted negation ay nangangailangan pa rin ng eksaktong pag-verify ayon sa posisyon o bigat, kaya pinapanatili ang buong set ng mga kandidato at pinapakitid ito sa pamamagitan ng back-table verification. Ang back-table verification ay nagbabasa ng mga vector at handle nang pahina ayon sa `SCAN_PAGE`, kaya hindi sabay-sabay mananatili sa memorya ang lahat ng vector para sa malalapad na query.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

Sa production environment, ginagamit ang `TiKvGinStore` para i-bind ang `GinStore` sa kasalukuyang `SqlTxn`; bawat read/write method ay sinusuri at inilalapat muna ang `TimeoutBudget` ng caller, at kung naubos na ang budget, nagbabalik ito ng `Error::Timeout` bago magpadala ng batch request. Ang natitirang implementasyon ng `GinStore` ay maaaring gamitin para sa embedding at testing.

## Row-level security

Ang `RlsPolicy` ay tumutugma sa isang row sa `pg_policy`. Kino-compile ng `RlsPlanner::compile` ang isang `RlsRequest` sa `using`, `check`, security barrier, at plan cache key.

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

Ang pagsasama-sama ng mga rule ay pareho sa PostgreSQL: ang mga `PERMISSIVE` na policy ay unang nagsasagawa ng `OR`, ang mga `RESTRICTIVE` na policy ay nagsasagawa ng `AND`, at ang dalawang grupo ay pinagsasama gamit ang `AND`. Kung walang applicable na permissive policy, awtomatikong tinatanggihan. Ang pagiging blanko ng `role_li` ng isang policy ay nangangahulugang `PUBLIC`.

Sakop ng `WITH CHECK` ang `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE`, at `COPY FROM`. Kung hindi nakasulat ang `WITH CHECK` sa isang update statement, babalik ito sa `USING`. Kapag nabigo ang verification, nagbabalik ito ng `Error::RlsViolation` na may SQLSTATE na `42501`; iniuulat ng error ang unang policy na tunay na nag-ambag sa `WITH CHECK` expression, hindi ang policy na bahag lamang sa `USING` o ginamit lang para sa `SELECT`.

Hinahati ng `LEAKPROOF` barrier ang predicate ng policy sa dalawang bahagi:

- Ang `barrier.pushdown` ay naglalaman lamang ng mga leakproof expression at ligtas na maaaring i-push down sa storage o index;
- Ang `barrier.local` ay naglalaman ng natitirang mga expression at dapat i-evaluate sa itaas ng barrier.

Ang mga non-leakproof condition na ibinigay ng user ay hindi kailanman isasagawa bago ang predicate ng policy; hindi makikita ng `1 / (secret - 10)` ang mga row na nakatago ng policy. Hinahati ang `AND` ayon sa bawat item; hangga't mayroong kahit isang non-leakproof branch sa `OR`, mananatili ang buong `OR` sa local.


Ang plan cache key na `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` ay naglalaman ng valid na role matapos i-resolve ang security context ng view, pati na rin ang scope ng mode A na isinama na sa predicate. Para sa mga `SECURITY DEFINER` view, itinutugma ang policy batay sa owning role at tahasang dinadala ang `bypass_rls`/`is_owner` flags ng may-ari sa pamamagitan ng `SecurityMode::definer`; kaya, kahit ang caller na may `BYPASSRLS` o pagkakakilanlan bilang may-ari ng table ay hindi maaaring mag-escalate ng mga pribilehiyo ng function na ito. Para naman sa `SECURITY INVOKER`, ginagamit ang sariling flags ng caller.

Ang isang `INSERT ... ON CONFLICT DO UPDATE` o `MERGE` statement ay maaaring dumaan sa maraming branch. Pinapanatili ng `RlsPlan::branch_check_li` at `branch_using_li` ang magkahiwalay na predicate para sa bawat aksyon; tinitingnan lamang ng `enforce_branch` at `visible_branch` ang mga branch na aktwal na naisagawa, habang pinapanatili naman ng `enforce` ang konserbatibong `AND` ng lahat ng branch.

Ipinapahiwatig ng `FilterPlan::barrier` kung kailangan pa rin ng barrier matapos pagsamahin ang predicate ng policy at ang user condition; kahit na lahat ng policy ay leakproof, mananatiling totoo ang flag na ito hangga't hindi leakproof ang user condition.

## Cluster notification

Pansamantalang iniimbak ng `NotifyBuffer` ang mga `NOTIFY` sa loob ng transaksyon:

- Hanggang 8000 bytes ang payload at hanggang 63 bytes ang pangalan ng channel;
- Sa loob ng parehong transaksyon, inaalis ang duplicate ng `(channel, payload)`;
- Itinatala ng `SAVEPOINT` ang lalim nito; pinagsasama ng `RELEASE` ang mga notification mula sa mas malalim na layer sa parent layer, habang tinatapon lang ng `ROLLBACK TO` ang mga notification sa mas malalim na layer;
- Kapag `COMMIT` lang ang ginawa ng tumatawag, isusulat ng `commit_buffer` ang abiso ng buhay sa `MutationOverlay` ng parehong transaksyon.

Ang key ng `SYS_NOTIFY_LOG` ay:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Ang lahat ng scan at GC ay nagsisimula sa prefix na `(org_id, database_id)`, at hindi ito nakikita sa pagitan ng mga organisasyon. Ang mga time bucket ay hinahati ayon sa TSO sa bawat 60 segundo ng pisikal na millisecond; binubura lang ng GC ang buong bucket at hindi ginagalaw ang kasalukuyang bucket.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

Tinatanggap ng `NotifyHub` sa pagbuo nito ang panimulang `now_tso`, at mula sa timestamp na iyon nagsisimula ang subscription; hindi nito inuulit ang mas maagang kasaysayan. Sa bawat `poll`, muling ini-scan nito mula sa antas na iyon at inaalis ang mga duplicate gamit ang mga persistent key: nakaayos ang mga key ayon sa `start_ts`, ngunit nakikita ang mga transaksyon ayon sa pagkakasunod-sunod ng commit. Kung gagamitin ang pagkakasunod-sunod ng key bilang antas, mananatiling hindi nababasa nang permanente ang mga huling isinumiteng long-running na transaksyon. Ang set para sa deduplication ang kapalit para sa katumpakang ito; inililipat ng `advance_since_ts` ang antas sa ligtas na commit boundary para sa GC at nililinis ang lahat ng key sa ilalim nito, upang manatiling limitado ang laki ng set sa pangmatagalang subscription.

Inilalagay ng `poll` ang frame na `'A'` sa queue ng target na session, at pagkatapos ay ginigising nito ang kaukulang Worker Core sa pamamagitan ng `CoreWakeGate` ng `WakeMatrix`; ang mga tumatakbong core ay hindi gumagawa ng system call, at sa gilid lang ng pagtulog talaga ito nagigising. Ibinibigay ng `drain_core_frame_li` ang lahat ng nakabinbing frame ng isang core sa Infra Core, na siyang magpapadala nito sa pamamagitan ng mesh; sa huli, ang `SessionNotifyQueue` ay hawak mismo ng Worker Core at pinapakawalan sa pamamagitan ng `ready_for_query`.

Ang mga frame ng bawat session ay ipinapadala lamang sa boundary ng `ReadyForQuery('I')`. Sa boundary ng `T` o `E`, patuloy itong naka-cache, kaya hindi maiinterupt ng mga abiso ang gitna ng maraming `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Mga limitasyon sa paggamit

- Ang isang index at isang set ng channel subscription ay pag-aari ng iisang core; hindi nagbabahagi ng memorya ang mga writer, at ang paghahatid sa pagitan ng mga core ay ginagawa sa pamamagitan ng `hio_mesh`.
- Gumagamit ng `u16` para sa lokasyon ng dokumento; kayang katawanin ng isang dokumento ang 16383 na lokasyon ng token.
- Ang tokenization ay nagfo-fold lang ng ASCII case; hindi nagsasagawa ng stemming ang tokenizer, at ang `english` na configuration ay nagfi-filter lang ng mga stop word.
- Ang operand ng isang location phrase ay dapat na token o isang chain ng phrase; kapag kasama ang isang boolean subexpression sa `<->`, hindi ito makapagbigay ng lokasyon range.
- Nag-subscribe ang `NotifyHub` batay sa antas sa antas ng Hub, at tinitiyak ng deduplication sa key na hindi mawawala ang mga huling isinumiteng transaksyon; ang persistent log mismo ay hindi isang queue ng pagkakasunod-sunod ng commit.
- Ang `drain_core_frame_li` ay ang punto ng paglilipat sa pagitan ng mga core: umaalis ang frame sa mapping ng Hub at dumarating sa Worker na nagmamay-ari ng session sa pamamagitan ng mesh.
- Ang GC ay gumagana sa buong time bucket; hindi nililinis nang maaga ang kasalukuyang bucket.

## Pagsubok

Sakop ng `engine/fts/tests/`:

- Interseksyon at compressed merge ng mga high-frequency word sa pagitan ng mga shard. Nagsisimula ang pagsubok sa pag-allocate ng mga numero ng dokumento bago ang boundary ng shard, at sinusuri nito ang awtomatikong merge, ang manu-manong pag-clear ng increment, at ang pagiging pareho ng mga hit set bago at pagkatapos ng merge;
- Phrase `<->` at distansya `<N>`, tombstone at rebuild;
- Pinagsamang maluwag/istrikto na RLS, default na pagtanggi, `42501` ng `WITH CHECK`, pag-verify sa mga branch ng ON CONFLICT/`MERGE`, `LEAKPROOF` barrier, scope ng pattern A, at plan cache key;
- Deduplication ng abiso, pag-rollback ng `SAVEPOINT`, pagsulat sa log ng commit/rollback, paghihiwalay ng organisasyon at library, hindi pag-uulit ng kasaysayan sa pagsisimula, mga huling isinumiteng transaksyon, paglilipat ng frame sa pagitan ng mga core, paggising ng natutulog na core, at boundary ng frame ng `ReadyForQuery('I')`.
