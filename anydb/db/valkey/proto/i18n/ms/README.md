# anydb_valkey_proto

Pakej teras penyahkodan/pengekodan protokol wayar AnyDB Valkey(Redis), menyediakan penghuraian bingkai RESP2/RESP3 penstriman tanpa salinan, struktur data meta untuk 451 arahan, serta penulis respons berbilang versi.

## Rundingan protokol dan keserasian lalai dengan RESP2

- Sambungan klien baharu dan panggilan skrip dalaman kedua-duanya menggunakan RESP2 sebagai protokol permulaan lalai, dan menukar versi sambungan melalui `HELLO 2` / `HELLO 3` serta `RESET`.
- `ScriptReply` dan pengekod respons mempunyai peraturan penurunan taraf RESP2 yang lengkap secara terbina dalam: nilai kosong, boolean, titik apung kejituan berganda, pemetaan, set, dorongan, dan rentetan verbatim dalam RESP3 akan ditulis secara automatik dalam sesi RESP2 mengikut peraturan Valkey 9.2 sebagai `$ -1`, `:1 / :0`, rentetan buluk, dan tatasusunan rata.
- Muatan arahan dan parameter semuanya dikekalkan selamat secara binari (hirisan `&[u8]` asal), tanpa penukaran paksa kepada UTF-8 atau pemotongan aksara.
