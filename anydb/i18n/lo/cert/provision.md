# ເປີດໃຊ້ງານ ແລະ ການຕິດຕັ້ງ

ໂມດູນອັດຕະໂນມັດໃບຢັ້ງຂອງ AnyDB ເອີ້ນຈາກ "ຕາຕະລາງສະຖານະຖ້ານຂໍ້ມູນ + SQL trigger + ການກວດສອບຕາມເວລາກຳນົດ + function runtime" ເພື່ອໃຫ້ການສ້າງ ແລະ ວັດໃໝ່ໃບຢັ້ງໂດຍອັດຕະໂນມັດທັງຂັ້ນຕອນ ແລະ ຂຽນໃບຢັ້ງເຂົ້າໃນ `anydb.tls_cert_store` ເພື່ອໃຫ້ email service ແລະ ຖ້ານຂໍ້ມູນ hot load ໄດ້ໂດຍບໍ່ຕ້ອງເຊື່ອນລະບົບ

ຮອບຮອຍແຜງແຫຼ່ງຂອງໂມດູນຢູ່ທີ່ `proto/cert/` ສະຖານະຂັ້ນຕອນທັງໝົດຖືກບັນທຶກໃນຕາຕະລາງຖ້ານຂໍ້ມູນ ບໍ່ອາໄສ memory ເພື່ອເກັບສະຖານະແຜນການ ຫຼັງຈາກ process restart ຈະສາມາດກູຄືນໄດ້ອັດຕະໂນມັດ

## ສ່ວນປະກອບ ແລະ ເງື່ອນໄຂຂາດ

- `pg_cron`: ເນີ້ນ `cron.nt` ເນີ້ນ ຈະໃຊ້ງານຕຳແໜ່ງເວລາຈັດການຕາມເວລາກຳນົດ ເພື່ອຕີບຕື່ນການກວດສອບທັງໝົດໂດຍລະດັບ (`worker:///cert/scan`)
- Function runtime: ເນີ້ນ `worker.nt` ຕິດຕັ້ງຟັງຊັນອັດຕະໂນມັດໃບຢັ້ງ ແລະ ກວາຍໄປຖ້ານຂໍ້ມູນ
- DNS interface ໃຊ້ງານ: ປະກອບການອັດຕະໂນມັດການອ່ານ-ຂຽນ ແລະ ຕັດໂຕດລາຍ `TXT` ກວດກາ `DNS-01` ຂອງ ACME ຜ່ານ Cloud DNS API ຂອງ Alibaba Cloud, Huawei Cloud, Tencent Cloud

## ຂັ້ນຕອນການຕິດຕັ້ງ

1. ບັນທຶກ script ລ້ວສັກ ຈາກ `proto/cert/sql/` ເຂົ້າໃນຖ້ານຂໍ້ມູນເປົ້າ (create table, status function, trigger ແລະ ແຜນການກວດສອບຕາມເວລາກຳນົດ)
   - Trigger ຈະຕີບຕື່ນຟັງຊັນຜ່ານ `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')` ລາຍລິອື່ນເບິ່ງ [Trigger ກວມຟັງຊັນ](../fn/trigger.md)
   - Script ແຜນການຕາມເວລາກຳນົດ `50_cron.sql` ຈະກົງລາຍການກວດສອບທຸກນາທີ:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. ຕິດຕັ້ງຟັງຊັນອັດຕະໂນມັດໃບຢັ້ງ (`proto/cert/package/worker/`) ເຮັດໃຫ້ path ທີ່ `anydb.invoke` ໃຊ້ງານຕາງໄປສູ່ function entry ເດີມັນ ດຳແນ່ນອນຕາມ [ເປີດໃຊ້ງານ ແລະ ການຕິດຕັ້ງ](../fn/provision.md) ເພື່ອຕັ້ງ function key (cloud DNS credentials ແລະ ACME account key ຖືກບັນທຶກດ້ວຍ envelope encryption ເຊິ່ງບໍ່ໄດ້ຂຽນໃນ code package)
3. ກົງລາຍເດືອມໃຊ້ ແລະ DNS account ທີ່ຕ້ອງການໃບຢັ້ງອັດຕະໂນມັດ ໃນ `cert.*` status table

`proto/cert/deploy.js` ທີ່ໃຊ້ງານ SQL ນຳເຂົ້າ ແລະ ແຜນການຕິດຕັ້ງຟັງຊັນຂ້າງເທິງ ສາມາດນຳໃຊ້ເປັນ entry ສຳລັບການຕິດຕັ້ງອັດຕະໂນມັດໄດ້ໂຍງກົງ

## ເງື່ອນໄຂການສ້າງ ແລະ ຕັດໂຕດລາຍ (state machine)

- **ການສ້າງໃບຢັ້ງ** ຜ່ານຂັ້ນຕອນ: ສ້າງ order ໃໝ່, ຈັງໄຫວ DNS challenge ໃຊ້ງານ, ກວດສອບ ACME order, ເບີກ CSR ແລະ ບັນທຶກໃບຢັ້ງ ເວລາບໍ່ສຳເຮັດ ຈະເຂົ້າ exponential backoff ຫຼັງຈາກເຊື່ອນຄັ້ງສຸດທ້າຍ ຈະຂຽນເຂົ້າ `ops.err_log` ແລະ ຕີບຕື່ນ alert function
- **ການຕັດໂຕດລາຍ DNS challenge**: ຫຼັງຈາກ validation record ສິ້ນສຸດ ຈະເຂົ້າ cleanup queue ໂດຍອັດຕະໂນມັດ ກ່ອນປ່ຽນ DNS ຕ້ອງກວດກາ owner record ກ່ອນ ເພື່ອປ້ອງກັນການຕັດ `TXT` record ທີ່ບໍ່ແມ່ນຂອງລະບົບນີ້

## ຂັ້ນຕອນຕໍ່ໄປ

- [Hot load ແລະ multi-endpoint push](./sync.md) ບອກເຮັດໃຫ້ຮູ້ວ່າໃບຢັ້ງໄດ້ຖືກ hot load ເຂົ້າໃນ email service, push ໄປຫາ Cloud CDN ຫຼື TCP target ແນວໃດ
- [Email provisioning ແລະ domain verification](../mail/provision.md) ໃຊ້ TLS certificate ທີ່ໄດ້ຖືກສ້າງໂດຍອັດຕະໂນມັດໃນ email service
