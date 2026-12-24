# anydb_engine_spi

Lapisan kontrak SPI penugasan statis untuk mesin multiprotokol (seluruhnya `!Send` dan RPITIT, tanpa tabel virtual `dyn` maupun penguncian antarpita kerja).

## Pembagian kontrak

- Autentikasi dan akses koneksi (`auth`): `EngineLoginReq` secara terpadu mengekstrak TLS SNI, parameter startup `org`, serta `user@org`; `EngineAuthSpi` dan `ConnLease` linear mengelola kuota koneksi tiga lapis—organisasi, basis data, dan peran.
- Siklus hidup sesi dan dehidrasi koneksi (`session`): `IdleSessionSpi` dan `EngineSessionSpi` menstandarkan penempatan dehidrasi koneksi, pemulihan, penghentian karena timeout empat tingkat, serta pengambilan sampel `UsageSlice` pada satu inti.
- Aliran perubahan bersama dan pencegahan lingkaran (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch`, serta `ReplSourceSpi` / `ReplSinkSpi` menyatukan batas masuk dan keluar replikasi logis empat mesin.
- Penggabungan pengukuran SaaS (`metering`): `UsageSinkSpi` menampung irisan tagihan inkremental per mesin, per organisasi, per basis data, dan per peran yang dikirim oleh setiap inti kerja.
- Perakitan mesin (`module`): `EngineModuleSpi` secara statis merakit port protokol dan tampilan Keyspace yang berbeda ke dalam topologi runtime melalui tipe yang diasosiasikan pada saat kompilasi.
