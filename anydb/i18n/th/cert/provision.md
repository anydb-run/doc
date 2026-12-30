# การเปิดใช้งานและการติดตั้ง

โมดูลอัตโนมัติสำหรับใบรับรองของ AnyDB ใช้โครงสร้าง「ตารางสถานะฐานข้อมูล + SQL trigger + การสแกนตามกำหนดเวลา + function runtime」เพื่อออกและต่ออายุใบรับรองอัตโนมัติตลอดกระบวนการ และเขียนใบรับรองลงใน `anydb.tls_cert_store` เพื่อให้บริการอีเมลและฐานข้อมูลทำ hot load แบบไม่รีสตาร์ท.

ซอร์สโค้ดของโมดูลอยู่ที่ `proto/cert/` สถานะของกระบวนการทั้งหมดถูก persist ในตารางฐานข้อมูล ไม่พึ่งพามemoryเก็บสถานะงาน และจะกู้คืนอัตโนมัติหลัง process restart.

## องค์ประกอบและความเชื่อมโยง

- `pg_cron`: หลังเปิดใช้งาน `cron.nt` ใช้ scheduled task ปลุก full scan เป็นระยะ (`worker:///cert/scan`).
- Function runtime: เปิดใช้งาน `worker.nt` ติดตั้ง function อัตโนมัติสำหรับใบรับรองและผูกกับฐานข้อมูล.
- อินเทอร์เฟซ DNS สำหรับ domain: รองรับอ่าน/เขียนและล้างบันทึก `TXT` สำหรับการยืนยัน ACME `DNS-01` อัตโนมัติผ่าน Cloud DNS API ของ Alibaba Cloud, Huawei Cloud และ Tencent Cloud.

## ขั้นตอนการติดตั้ง

1. นำเข้าสคริปต์เริ่มต้นภายใต้ `proto/cert/sql/` ในฐานข้อมูลที่เลือก (สร้างตาราง, function สถานะ, trigger และ scheduled task สำหรับ scan).
   - Trigger ปลุก function ผ่าน `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')` ดูรายละเอียดใน [trigger เรียก function](../fn/trigger.md).
   - สคริปต์ `50_cron.sql` จะลงทะเบียน task สแกนทุกนาที:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. ติดตั้ง function อัตโนมัติสำหรับใบรับรอง (`proto/cert/package/worker/`) ตรวจสอบว่า path ที่ `anydb.invoke` ใช้ map ไปยัง function entry เดียวกัน และตั้งค่า function key ตาม [การเปิดใช้งานและการติดตั้ง](../fn/provision.md) (credential ของ Cloud DNS และ key บัญชี ACME ถูกเก็บด้วย envelope encryption ไม่เขียนลง code package).
3. ลงทะเบียน domain ที่ต้องจัดการใบรับรองอัตโนมัติและบัญชี DNS ที่เกี่ยวข้องในตารางสถานะ `cert.*`.

`proto/cert/deploy.js` ได้ encapsulate ขั้นตอนนำเข้า SQL และติดตั้ง function ดังกล่าวไว้แล้ว สามารถใช้เป็น entry สำหรับ automatic deployment ได้โดยตรง.

## State machine การออกใบรับรองและการล้าง

- การออกใบรับรอง: ผ่านลำดับขั้นสร้าง order ใหม่, รอ DNS challenge มีผล, poll ACME order, ส่ง CSR และบันทึกใบรับรอง; เมื่อล้มเหลวจะเข้า exponential backoff เมื่อ retry สิ้นสุดจะเขียนลง `ops.err_log` และ trigger function แจ้งเตือน.
- การล้าง DNS challenge: เมื่อครบกำหนดของบันทึกการยืนยันจะเข้าคิวล้างอัตโนมัติ; ก่อนแก้ไข DNS ให้ตรวจสอบว่าบันทึกนั้นเป็นของระบบก่อน เพื่อไม่ลบ `TXT` ที่ระบบไม่ได้จัดการโดยพลั้งพลาด.

## ขั้นตอนถัดไป

- [Hot load และการ push หลายปลายทาง](./sync.md): ทำความเข้าใจว่าใบรับรองถูก hot load เข้าบริการอีเมลและ push ไปยัง Cloud CDN หรือจุดปลายทาง TCP อย่างไร.
- [การเปิดใช้งานอีเมลและการยืนยัน domain](../mail/provision.md): ใช้ใบรับรอง TLS ที่ออกอัตโนมัติแล้วซ้ำในบริการอีเมล.
