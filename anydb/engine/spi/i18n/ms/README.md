# anydb_engine_spi

Lapisan kontrak SPI pengagihan statik untuk enjin multi-protokol (sepenuhnya `!Send` dan RPITIT, sifar jadual maya `dyn` dan kunci antara-benang).

## Pembahagian Kontrak

- Pengesahan identiti dan penerimaan sambungan (`auth`): `EngineLoginReq` mengekstrak secara seragam TLS SNI, parameter permulaan `org` dan `user@org`; `EngineAuthSpi` dan `ConnLease` linear mengawal kuota sambungan tiga lapisan organisasi/pangkalan data/peranan.
- Siklus hayat sesian dan dehidrasi sambungan (`session`): `IdleSessionSpi` dan `EngineSessionSpi` menstandardkan letakan dehidrasi sambungan, pemulihan, pemutusan masa tamat empat tahap dan pengambilan `UsageSlice` teras tunggal.
- Aliran perubahan bersama dan pencegahan gelung (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` dan `ReplSourceSpi` / `ReplSinkSpi` menyatukan sempadan masuk dan keluar replikasi logik empat enjin.
- Penghimpunan meting SaaS (`metering`): `UsageSinkSpi` menerima kepingan bilan inkremental per-enjin, per-organisasi, per-pangkalan data dan per-peranan yang dikeluarkan oleh setiap teras kerja.
- Perakitan enjin (`module`): `EngineModuleSpi` menggunakan jenis berkaitan peringkat kompilasi untuk merakitkan secara statik pelbagai port protokol dan paparan Keyspace ke dalam topologi eksekusi.
