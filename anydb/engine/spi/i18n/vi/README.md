# anydb_engine_spi

Lớp hợp đồng SPI phân phát tĩnh dành cho các engine đa giao thức (toàn trình `!Send` và RPITIT, không bảng ảo `dyn`, không khóa liên luồng).

## Phân chia hợp đồng

- Xác thực danh tính và cấp quyền kết nối (`auth`): `EngineLoginReq` trích xuất thống nhất TLS SNI, tham số khởi động `org` và `user@org`; `EngineAuthSpi` cùng `ConnLease` tuyến tính quản lý hạn mức kết nối ba tầng tổ chức/cơ sở dữ liệu/vai.
- Chu kỳ sống phiên và bốc hơi kết nối (`session`): `IdleSessionSpi` và `EngineSessionSpi` chuẩn hóa đỗ trạng thái bốc hơi, khôi phục, ngắt quá hạn bốn cấp và lấy mẫu `UsageSlice` đơn nhân.
- Dòng thay đổi chung và chống lặp vòng (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` cùng `ReplSourceSpi` / `ReplSinkSpi` thống nhất biên nhập và biên xuất sao chép logic của bốn engine.
- Hội tụ đo lường SaaS (`metering`): `UsageSinkSpi` tiếp nhận các miếng cắt hóa đơn tăng phân theo engine, tổ chức, cơ sở dữ liệu, vai do các nhân xử lý phát ra.
- Lắp ráp engine (`module`): `EngineModuleSpi` dùng kiểu liên quan thời gian biên dịch để lắp ráp tĩnh các cổng giao thức khác nhau cùng quan sát Keyspace vào tô pô runtime.
