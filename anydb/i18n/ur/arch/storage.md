# آبجیکٹ اسٹوریج لے

آبجیکٹ اسٹوریج لے پورے سسٹم کی دائرنہادہ بنیاد ہے، پیئر ٹو پیئر نوڈ ڈیزائن پر مبنی ہے، بیرونی سروس کے بغیر کنسنسس قائم کرتی ہے، erasure coding اور hierarchical transparent compression کی بنیاد پر ڈیٹا کا ذخیرہ کرتی ہے، اور بغیر ڈاؤن ٹائم کے آن لائن ہٹ اسکیلینگ کی سہولت دیتی ہے۔

## S3 پروٹوکول کے ساتھ مطابقت

- معیاری انٹرفیس، استعمال کے لیے تیار:

  بیرونی طور پر S3 پروٹوکول کے ساتھ native compatibility، signed authentication، multipart upload، version control، server-side encryption، access policies، cross-origin configuration اور lifecycle auto-expiry cleanup کی سہولت۔

  موجودہ کسی بھی زبان کے S3 clients اور tools کو بغیر کسی تبدیلی کے براہِ راست integrate کیا جا سکتا ہے۔

- چھوٹے اور بڑے آبجیکٹس کا یکجا بہبود:

  چھوٹے آبجیکٹس لکھنے سے پہلے خودکار طور پر pack اور merge ہو جاتے ہیں، تاکہ بے شمار چھوٹی فائلز index کو نہ توڑ دیں؛ بڑے آبجیکٹس کے لیے streaming read/write استعمال ہوتا ہے، پوری فائل memory میں cache نہیں کی جاتی۔

  storage bucket اور object metadata distributed key-value layer سے reused ہوتے ہیں، جبکہ حقیقی ڈیٹا بلاکس براہِ راست آبجیکٹ اسٹوریج لے پر لکھے جاتے ہیں۔

## ایروژر کوڈنگ اسٹوریج

- کلسٹر سائز کے مطابق لچکدار configuration:

  Erasure coding ڈیٹا کو `K` ڈیٹا بلاکس میں تقسیم کرتا ہے، پھر `M` paritī بلاکس کا حساب لگاتا ہے، کل `K+M` shards مختلف نوڈز یا ہارڈ ڈرائیوز پر بکھیر کر محفوظ کیے جاتے ہیں۔

  چاہے خرابی ڈیٹا بلاک میں ہو یا paritī بلاک میں، بشرطیکہ ایک ساتھ `M` سے زائد shards خراب نہ ہوں، باقی بچے ہوئے کوئی بھی `K` shards سے original ڈیٹا مکمل طور پر بحال کیا جا سکتا ہے۔

  مثلاً `2+1` میں کل 3 shards ہوتے ہیں، کوئی بھی 1 خراب ہو تو باقی 2 سے بحال کر لیا جاتا ہے؛ `4+2` میں کل 6 shards ہوتے ہیں، ایک ساتھ کوئی بھی 2 خراب ہو تو بھی مکمل بحالی ممکن ہے۔

  single node پر default direct write (`1+0`)، اضافی redundancy صفر۔

  کلسٹر میں نوڈز جتنے زیادہ ہوں گے، paritī بلاکس اتنے زیادہ ڈیٹا بلاکس پر تقسیم ہوں گے، فی یونٹ مؤثر اسٹوریج لاگت اتنی کم ہو گی۔

  3 نوڈز کے چھوٹے کلسٹر میں `2+1` configure کیا جا سکتا ہے، صرف 1.5 گنا space درکار، تین replica کے مقابلے میں 50% ہارڈ ڈرائیو بچت؛ 6 ڈرائیوز یا زیادہ میں `4+2` configure کیا جا سکتا ہے، وہی 1.5 گنا space میں ایک ساتھ دو ڈرائیوز کی خرابی برداشت کی جا سکتی ہے؛ 10 ڈرائیوز یا زیادہ کے بڑے کلسٹر میں `8+2` یا `16+4` configure کیا جا سکتا ہے، صرف 1.25 گنا space درکار، تین replica کے مقابلے میں 58% یا زیادہ ہارڈ ڈرائیو بچت۔

- slow drive bypass اور concurrent read:

  سسٹم ہر ہارڈ ڈرائیو کی صحت کو real-time monitor کرتا ہے، slow یا faulted ڈرائیو کو خودکار طور پر skip کر دیتا ہے۔

  read کے وقت multiple drives سے concurrent fetch ہوتا ہے، جیسے ہی `K` shards جمع ہو جاتے ہیں، مکمل ڈیٹا فوراً reconstruct کیا جاتا ہے، کوئی ایک slow drive پورے response کو سست نہیں کر پاتی۔

- background self-healing اور automatic priority yielding:

  background میں periodic check اور خراب یا missing ڈیٹا shards کی مرمت کی جاتی ہے۔

  production workload کے busy ہونے پر self-healing tasks خودکار طور پر speed کم کر دیتے ہیں، business bandwidth پر قبضہ نہیں کرتے۔

## تہہ وار شفاف کمپریشن

- گرم/ٹھنڈا تہہ وار کمپریشن:

  base layer میں pure Rust implementation والا `mzstd` (Zstandard) اور LZ4 integrated ہے۔

  hot data کے لیے ultra-fast compression سے latency برقرار رکھا جاتا ہے، warm/cold data کے لیے high ratio `mzstd` اور shared dictionary support؛ database records، JSON، logs اور text جیسی common data کے لیے عام طور پر 50% تا 75% اضافی space بچت ممکن ہے۔

- غیر compressible data کو خودکار skip:

  JPEG، PNG، WebP، MP4، GZIP جیسے compressed formats اور encrypted high-entropy data خودکار طور پر identify کیے جاتے ہیں، compress نہ ہو تو براہِ راست disk پر original شکل میں لکھ دیا جاتا ہے، CPU ضائع نہیں ہوتا؛ compression gain بہت کم ہو تو بھی original data store کیا جاتا ہے۔

- cumulative cost reduction:

  erasure coding اور transparent compression مل کر، روایتی uncompressed three-replica approach کے مقابلے میں، common text اور structured data کا disk usage عام طور پر چوتھائی سے ایک آٹھواں تک گھٹا سکتا ہے۔

## Online Hot Scaling اور Graceful Decommission

- نئے pool کی online upgrade (مثلاً `2+1` سے `8+2` تک):

  موجودہ storage pools کی `K+M` disk پر lock رہتی ہے، scaling کے لیے پرانی drives مڑ کر data دوبارہ compute کرنے کی ضرورت نہیں۔

  کلسٹر کو چھوٹے سے بڑے میں scale کرنے کے بعد، صرف نئے machines کو زیادہ space-efficient wide ratio (مثلاً `8+2`) میں نئے pool کے طور پر add کریں، سسٹم pre-check کر لیتا ہے کہ تمام نئے nodes online ہیں، disk count match ہے اور address conflict نہیں، پھر atomic online ہو جاتا ہے، پوری process میں بغیر downtime کے۔

  ہر node background میں continuously cluster topology changes کو listen کرتا ہے، node add/remove یا address change پر خودکار hot refresh connection، بغیر service restart کے۔

- وزن کے مطابق نئے ڈیٹا کی راہداری:

  ہر pool کی write weight الگ سے adjust کی جا سکتی ہے۔نئے pool online ہونے پر weight بڑھائیں، نیا data خودکار طور پر زیادہ space-efficient نئے pool کی طرف flow کرے گا، پرانا data اپنی جگہ رہ کر read ہوتا رہے گا۔

- rate-limited drain اور safe decommission for old pool:

  پرانی `2+1` pool کو retire یا پرانی machines کو eliminate کرنے کی ضرورت ہو تو، پرانے pool کی weight 0 پر set کر کے drain mode میں ڈالیں۔

  background rate-limited پرانے data کو نئے pool میں migrate کرتا ہے، resume اور content verification support، index switch کے بعد پرانا data delete؛ concurrent writes کے وقت auto-avoid، drain مکمل ہونے پر پرانے pool کو safe decommission یا پرانی machines کو reclaim کیا جا سکتا ہے۔

## Consensus Protocol اور Consistent Hashing Routing

- QuePaxa Witness Consensus:

  custom developed [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) کی بنیاد پر cluster membership، shard ownership اور primary-standby failover کی management، independent metadata cluster کی ضرورت نہیں۔

  معمولی صورتحال میں ایک round-trip میں commit confirm؛ network jitter یا node failure پر خودکار convergence switch، split-brain سے بچاؤ۔

- MementoHash مطابقتی راہداری:

  [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) کی بنیاد پر shards کو nodes پر uniformly map کیا جاتا ہے، بھاری virtual node ring maintain کرنے کی ضرورت نہیں۔

  node add یا remove کرنے پر صرف متاثرہ چھوٹا حصہ data migrate ہوتی ہے، scaling سے پورے network پر data migration کی problem نہیں ہوتی۔

## Local Directory اور Linux Raw Disk Direct Write

development اور lightweight deployment کے لیے local directory کا براہِ راست read/write، تیار استعمال کے لیے۔

Linux production cluster میں direct raw hard disk takeover، file system bypass کر کے additional overhead کم۔

## اگلا قدم

- [رابطہ ڈیٹا بیس لے](./db.md): آبجیکٹ اسٹوریج پر بنایا گیا distributed key-value engine، two-tier caching اور PostgreSQL compatible implementation جانیں۔
- [آبجیکٹ اسٹوریج activation اور deployment](../storage/provision.md): storage pool اور access keys کی configuration۔
- [Read/Write اور client integration](../storage/usage.md): AWS CLI اور SDK کے ذریعے objects کا read/write۔
- [Online scaling اور operations](../storage/ops.md): pre-check، نئے pool mount، weight routing اور پرانے pool drain۔
- [Configuration file reference](../deploy/config.md): `obj.nt` اور `s3.nt` کی مکمل configuration items کی وضاحت دیکھیں۔
