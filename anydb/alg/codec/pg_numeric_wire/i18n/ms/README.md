# Pengekodan dan penyahkodan binari bagi nombor perpuluhan

Menukar antara format nilai binari PostgreSQL dengan pekali perpuluhan. Hanya kandungan medan baca-tulis yang dikendalikan; awalan panjang diuruskan oleh pemanggil. Pekali integer yang biasa digunakan dikumpulkan terus pada tindanan. Penyahkodan menggunakan input sedia ada, dan rentetan perpuluhan hanya dibina apabila nilai melebihi julat integer.

Pakej ini mengendalikan `NUMERIC`. Tarikh, masa, dan selang dikendalikan oleh [pg_temporal_wire](../../../pg_temporal_wire) dalam ruang kerja yang sama. Penukaran jenis pangkalan data dan pemetaan ralat protokol kekal dalam `db/pg/proto`.

## Penggunaan

```rust
use pg_numeric_wire::Numeric;

fn main() {
  let mut buf = Vec::new();
  Numeric::write_i128(&mut buf, -12345, 2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(-12345, 2));
  buf.clear();
  Numeric::write_coefficient(&mut buf, "123", -2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(12300, 0));
}
```

Nilai sebenar diperoleh dengan mendarabkan pekali dengan sepuluh kuasa negatif skala. `write_i128` menerima skala bukan negatif, manakala `write_coefficient` menerima rentetan integer perpuluhan dengan tanda plus atau minus yang pilihan, serta menyokong skala negatif. `Special::write` menulis nilai bukan nombor atau positif/negatif tak terhingga. Penulisan ditambah pada penimbal sedia ada; jika parameter tidak sah, kandungan asal dikekalkan.

`Numeric::decode` mengesahkan keseluruhan data dan mengembalikan pekali integer serta skala, teks perpuluhan yang tepat, atau nilai khas. Skala yang dipaparkan tidak melebihi 16383; pemberatnya ialah integer pendek bertanda, manakala bilangan kumpulan ialah integer pendek tidak bertanda. Bayt berlebihan, kumpulan tidak sah, dan digit bukan sifar yang melebihi kejituan paparan akan menyebabkan ralat.
