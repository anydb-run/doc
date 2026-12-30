# Pêkanîna Giştî

AnyDB girêdana protokolê, dema çalakbûna fonksiyonan, databaza têkilî û berhevkirina objeyên bi koda rûxandî di nav heman bingeha pêvajoyê de yekdikeve û li gorî hewceyê wekî girekên rolê yên ku bi serkeviyî tên mezinkirin/kêmkirin veqetîne.

```mermaid
flowchart TD
  subgraph app["Dema çalakbûna fonksiyonan û xizmetên berfirehkirinê"]
    direction LR
    WEB["DNS / Sertîfîka / E-name<br>Li gorî hewceyê çalak bikin"]
    WK["Dema çalakbûna fonksiyonan<br>workerd di nav de"]
    CRON["Karinên demkî<br>pg_cron / trigger"]
  end

  subgraph db["Qata databaz û rasterastiyê"]
    direction LR
    PG["Protokola PostgreSQL<br>pgvector / lêgerîna tamtekstê"]
    KV["Taybetmendiya belavbûyî û karname<br>LSM / hişbirîya du-qatî ya tevlihev"]
    S3["Derbaza objektayî ya S3<br>9000"]
  end

  subgraph obj["Qata berhevkirina objeyan"]
    direction LR
    OBJ[("Berhevkirina objeyên bi koda rûxandî<br>Pakandina qatî / firehkirina germbûyî ya serhêl")]
    CON["Hevparêzîna QuePaxa<br>Rota MementoHash"]
  end

  subgraph base["Motora binîn"]
    direction LR
    HIO["Dema asînkron a hio<br>io_uring / girêdana ji bo nûkl / vexwarina girêdanê"]
    DISK["Madeya berhevkirinê<br>Peymira herêmî / NVMe ya xalî ya Linux"]
  end

  WEB --> WK
  CRON -. Xebitandin .-> WK
  WK ==>|Xwendin û nivîsîna SQL| PG
  WK ==>|Xwendin û nivîsîna objeyan| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Endamên topologyayî .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Navbenda belgeya qatî

- [Qata berhevkirina objeyan](./storage.md): Protokola S3 bi hev re, koda rûxandî, pakandina qatî, firehkirina germbûyî, rota hevparêziyê û nivîsîna rasterast li ser dîska xalî.
- [Qata databaza têkilî](./db.md): Bi PostgreSQL re bi hev re, motorê taybetmendiyê ya berhevkirina objeyan, hişbirîya du-qatî, hesabkirina bê rewş û karnameyên belavbûyî.
- [Dema çalakbûna fonksiyonan û xizmetên berfirehkirinê](./runtime.md): Dema fonksiyonan a `workerd` di nav de, karînên demkî yên belavbûyî, e-name, sertîfîka û çareserkirina navgira dîmen.

## Çawa qatlar bi hev re tên yekirin

Qatîbûn tê wateya gelek xizmetgerrî yên mîkro ku li gel hev vediguherin. AnyDB bi du mekanîzmayan hemû hêzên xwe wekî yek tevahî yekdike.

- Girêdana rasterast a heman pêvajoyê û guheztina şefaf a di navbera girekan de:

  Dema ser yek girekê were danîn, qatlar di nav heman pêvajoyê de rasterast têne bixwekirin, bêyî xeza serpêhatîbûna torê.

  Piştî ku ser gelek amûran were parçekirin, heman rêzeya rasterastê bi xwe diguhere wekî bixwekirina torê ya QUIC di navbera girekan de (torê hundirîn bi bingehê bê şifre + CRC32C şopa kêmkirina xezê, di navbera torê giştî de şifreya du-aliyî ya TLS çalak dibe), lojîka qata jorîn naguhere.

- Qutkirina li gorî hewceyê û rêzkirina rolan bi awayê peymireyî:

  Alîdankî destekî qutkirina modulan di dema komîlêkirinê de li gorî hewceyê dike; di dema çalakkirinê de tenê tê wateya ku dosyaya `.nt` ya guncawer li peymira ayarîkirinê were danîn da ku rola vê amûrê were diyar kirin.

  Heman wêne, hem wekî gireka yekane ya hemû hêzî tê destpêkirin û hem jî wekî gireka tenê berhevkirinê, gireka şahîda hevparêziyê, gireka yekirinê ya paşîn an derbaza protokolê ya bê rewşê tê parçekirin.

## Bûyerbariya pir-keriyê

Mekanîzma yekgirtî ya pir-keriyê hemû protokolan tê derbas kirin û rê dide rêzeka mezin a rêxistinên ku bi ewlehiyê heman kluwê parve bikin.

- Veqetandina sivik: Feralandina cihê daneyan û destûran li gorî rêxistin û databazan; rêxistinên bêkariyê hema hema tiştek ji xêzên mayîn û bîranînê nagirin.
- Dema dawîbûnê û kûtepa: Destekî sînordana dema dawîbûnê ya çar-qatî ya rêxistin, databaz, rol û sêşonê dike û sînora kûtepayê daneyên PostgreSQL û S3 bi yek awayî dike.
- Pîvana dem-kêr: Ji bo her rêxistînê hejmartina domdar a hesabkirinê, xwendin-nivîsîn û berhevkirînê, da ku rasterast bi hesabkirina pere û parvekirina lêçûnan were girêdan.

## Gava pêş

- [Qata berhevkirina objeyan](./storage.md): Fêmkirina kûr a sênava bingeha mayînbûnê.
- [Qata databaza têkilî](./db.md): Fêmkirina kûr a karnameyên belavbûyî û mekanîzma hişbirînê.
- [Dema çalakbûna fonksiyonan û xizmetên berfirehkirinê](./runtime.md): Fêmkirina kûr a dema fonksiyonan û karînên demkî.
- [Jîngehê pêşxistinê](../deploy/dev.md): Bi Docker ve mezinaniya yek-girekê li ser vê amûrê bi lez destpê bike.
