# anydb_valkey_proto

AnyDB Valkey(Redis) hat protokolü kodlama/çözme çekirdek paketi; akış tabanlı sıfır kopyalı RESP2/RESP3 çerçeve ayrıştırma, 451 komut meta veri yapısı ve çok versiyonlu yanıt yazıcıları sağlar。

## Protokol müzakeresi ve varsayılan RESP2 uyumluluğu

- Yeni istemci bağlantıları ve dahili betik çağrıları, varsayılan başlangıç protokolü olarak RESP2'yi kullanır ve bağlantı versiyonu `HELLO 2` / `HELLO 3` ile `RESET` üzerinden değiştirilir。
- `ScriptReply` ve yanıt kodlayıcısı, yerleşik tam RESP2 geri düşürme kurallarına sahiptir: RESP3'ün boş değerleri, boole değerleri, çift hassasiyetli kayan nokta sayılar, haritalar, kümler, itme mesajları ve harfi dizgiler, RESP2 oturumlarında Valkey 9.2 kurallarına göre otomatik olarak `$ -1`, `:1 / :0`, toplu dizgi ve düz diziler olarak yazılır。
- Komutlar ve parametre yükleri, her zaman ikili güvenli (orijinal `&[u8]` dilim) olarak korunur; UTF-8'e zorla dönüştürülmez veya karakter kırpılmaz。
