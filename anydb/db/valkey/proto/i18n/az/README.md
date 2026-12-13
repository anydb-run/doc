# anydb_valkey_proto

AnyDB Valkey (Redis) xətt protokolu kodlaşdırma-açma əsas paketi; axınlı sıfır köçürməli RESP2/RESP3 çərçivə təhlili, 451 əmrin meta-məlumat strukturu və çoxversiyalı cavab yazıcısı təqdim edir.

## Protokol razılaşdırması və RESP2 ilə default uyğunluq

- Yeni müştəri bağlantıları və daxili skript çağırışları default olaraq RESP2-ni başlanğıc protokolu kimi istifadə edir və `HELLO 2` / `HELLO 3` ilə `RESET` vasitəsilə bağlantı versiyasını dəyişdirir.
- `ScriptReply` və cavab kodlayıcısı tam RESP2 aşağı salma qaydalarını daxili əhatə edir: RESP3-dəki boş dəyər, bəli/xeyr, ikiqat dəqiqlikli üzən nöqtəli ədəd, xəritə, kolleksiya, push və vubatim string, RESP2 sessiyasında Valkey 9.2 qaydalarına uyğun avtomatik şəkildə `$ -1`, `:1 / :0`, toplu string və yastı massiv kimi yazılır.
- Əmrlər və parametrlərin yükü mütləq ikili təhlükəsiz formatda saxlanılır (ilkin `&[u8]` dilimləri); UTF-8-ə zorla çevrilmə və ya simvol kəsilməsi tətbiq olunmur.
