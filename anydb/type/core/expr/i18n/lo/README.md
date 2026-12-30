# anydb_expr

ໂຄເສແກ່ນສຳລັບນິພົດສະເກລາຄຳນວນແບບບໍລິສຸດຂອງ anydb.

ນິພົດຕ່າງໆຈະຖືກຄອມໄພລ໌ເປັນຊິ້ນຂໍ້ມູນແບບແຜ່ນຂອງ `ExprIr`; IR ດຽວກັນນີ້ແກໜນທັງການປະເມີນແບບໜຶ່ງແຖວທີ່ບໍ່ມີການຈັດສັນໜ່ວຍຄວາມຈຳ ແລະ ການປະເມີນແບບມິໂຄໂຣແບັດຄອລຳທີ່ອີງໃສ່ `fearless_simd`. ຟັງຊັນໃນຕົວລວມຄຸມນິພົດສະເກລາທີ່ໃຊ້ກັນທົ່ວໄປຂອງ PostgreSQL 19, ຈຳນວນພຸດຕະພັນຂະໜາດຂະຫຍາຍ ແລະ JSONB.

ມັນບໍ່ຂຶ້ນກັບຕົວແຍກສ່ວນ, ຄາຕາລັກ ຫຼື ເຄື່ອງຈັກຈັດເກັບຂໍ້ມູນ ແລະ ສາມາດເຮັດວຽກແບບອອບລາຍໄດ້ໂດຍບໍ່ຕ້ອງເຊື່ອມຕໍ່ຖານຂໍ້ມູນ.

## ການນຳໃຊ້

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// ນິພົດຄ່າຄົງທີ່: 2 + 3, ຈັດເກັບໄວ້ໂດຍກົງໃນສ່ວນທີ່ອ່ານໄດ້ຢ່າງດຽວ.
const SUM_NODE_LI: &[ExprNode] = &[
  ExprNode::Int4(2),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
const SUM: ExprIr<'static> = ExprIr::from_node_li(SUM_NODE_LI);

// ການພັບຄ່າຄົງທີ່ຖືກເຮັດສຳເລັດຕອນຄອມໄພລ໌.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// ການປະເມີນແບບໜຶ່ງແຖວ: ຄ່າຂອງຄອລຳຈະຖືກສະໜັບສະໜູນໂດຍບໍລິບົດການປະເມີນ.
const ROW_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let row = [Datum::Int4(7)];
let ctx = EvalCtx::new(&row, &[]);
let row_expr = ExprIr::from_node_li(ROW_NODE_LI);
assert_eq!(eval_row(&row_expr, ExprId(2), &ctx)?, Datum::Int4(10));

// ການປະເມີນແບບຄອລຳ: IR ດຽວກັນຈະກອງມິໂຄໂຣແບັດ ແລະ ອັບເດດເວັກເຕີການເລືອກ.
const FILTER_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(5),
  ExprNode::Binary {
    op: BinaryOp::Gt,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let mut batch = BatchChunk::new(&[SqlType::Int4])?;
batch.push_row(&[Datum::Int4(3)])?;
batch.push_row(&[Datum::Int4(9)])?;
batch.push_row(&[Datum::Null])?;

let filter = ExprIr::from_node_li(FILTER_NODE_LI);
eval_batch(&filter, ExprId(2), &mut batch, &[])?;
assert_eq!(batch.selected().collect::<Vec<_>>(), vec![1]);
# Ok::<(), anydb_expr::Error>(())
```

ເບິ່ງ `examples/expr.rs` ສຳລັບຕົວຢ່າງຄົບຖ້ວນ.

## ຟີເຈີ

ໂດຍຄ່າເລີ່ມຕົ້ນ ຈະບໍ່ມີການເປີດໃຊ້ຟີເຈີຂອງ dialect ໃດໆ; ມີພຽງແກ່ນສະເກລາທີ່ບໍ່ຂຶ້ນກັບ dialect ແລະ ຄວາມໝາຍແບບ PostgreSQL ເທົ່ານັ້ນທີ່ຖືກຄອມໄພລ໌.

- `pg`: ຄວາມໝາຍແບບ PostgreSQL ແລະ ການກຳນົດການດັນລົງ.
- `mariadb`: ການຄຳນວນຂອງ MariaDB, `ENUM`/`SET`, `YEAR`, ການປ່ຽນຮູບຂໍ້ຄວາມແບບເວັກເຕີ, JSON ແລະ ໂມດູນ `MATCH AGAINST`.
- `oracle`: ຟັງຊັນສະເພາະຂອງ Oracle, ລວມທັງ `NVL`, `DECODE`, `TO_CHAR`, ສາຂາວັນທີ ແລະ ນິພົດປົກກະຕິ.

ແຕ່ລະເຄຣດທີ່ຢູ່ດ້ານເທິງຈະເປີດໃຊ້ພຽງແຕ່ໄດແລັກທີ່ມັນປະເມີນແທ້ຈິງເທົ່ານັ້ນ; ດັ່ງນັ້ນ ການສ້າງ Valkey ແລະ control-plane ຈຶ່ງບໍ່ຄອມໄພລນິພົດໄດແລັກ SQL.

## ໜ້າອິນເຕີເຟດ

- `ExprIr`, `ExprId`, `ExprNode`: ເຊິງຕົ້ນໄມ້ນິພົດແບບແຜ່ນທີ່ເກັບໂນດ ແລະ ອາກູເມັນໄວ້ໃນສໄລຊສອງອັນທີ່ແຍກຈາກກັນ, ຮອງຮັບຄ່າຄົງທີ່ `'static const` ແລະ ການພັບຄ່າຕອນຄອມໄພລ.
- `EvalCtx`, `eval_row`: ການປະເມີນແຕ່ລະແຖວທີ່ດຳເນີນເຊິ່ງຕໍ່ເນື່ອງເທິງສະເຕັກຟຣເມທີ່ກຳນົດຄົງທີ່; ການຄຳນວນເລກ ແລະ ການປຽບທຽບບໍ່ມີການຈັດສັນໜ່ວຍຄວາມຈຳ.
- `eval_batch`, `eval_batch_project`: ການປະເມີນແບບໄມໂຄຣແບັດແບບຄລູມນ໌; ການກັ່ນຕອງ ແລະ ການຄຳນວນ `int4` ໃຊ້ SIMD, ປັບປຸງ `SelVec` ແລະ ສ້າງຜົນທີ່ສອດຄ່ອງກັບການປະເມີນແຕ່ລະແຖວ.
- `can_cast`, `type_class`: ແມັດຣິກຊ໌ຕອນຄອມໄພລທີ່ແຍກປະເພດການຄາສ໌ແບບບໍ່ໂດຍກົງ, ແບບກຳນົດ ແລະ ແບບໂດຍກົງ.
- `FuncId`, `FUNC_BY_NAME`: ສຳນັກງານລົງທະບຽນຟັງຊັນໃນຕົວທີ່ໃຊ້ `phf` perfect hashing.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: ການກຳນົດຄວາມໝາຍຂອງ TiKV pushdown, ເຊິ່ງຈື່ຜົນໄວ້ໃນຄ່າຍ່ອຍທີ່ໃຊ້ຮ່ວມກັນໃນ `ExprIr` ດ້ວຍຄວາມຊັບຊ້ອນ `O(V + E)`.
- `SchemaHint`, `ColumnHint`: ປະເພດແບບຄົງທີ່, ຄວາມລະອຽດ `numeric` ແລະ ການຈັດລຽງຕາກຳລະທັດຂອງຂໍ້ຄວາມສຳລັບຄລູມນ໌ ແລະ ພາລາມິເຕີ.

## ຟັງຊັນໃນຕົວ

- ຂໍ້ຄວາມ: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; ການຄົ້ນຫາສະຕຣິງຍ່ອຍໃຊ້ `memchr::memmem` ເປັນພື້ນຖານ.
- ນິພົດປົກກະຕິ: ມີພຽງຕົວດຳເນີນການ regex ທີ່ຜູ້ໃຊ້ກຳນົດ ແລະ ຟັງຊັນ `regexp_*` ເທົ່ານັ້ນທີ່ໃຊ້ `regex` ແລະ `fancy-regex`.
- ເວລາ ແລະ UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, ພ້ອມທັງ `uuidv4` ແລະ `uuidv7`.
- JSONB: ຟັງຊັນທີ່ສອດຄ່ອງກັບ `->`, `->>`, `#>`, `#>>`, `@>`, ແລະ `?`, ເຊິ່ງໃຊ້ `sonic-rs` ເປັນພື້ນຖານ.
- ຄະນິດສາດ ແລະ ການຮາຊ໌: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ແລະ ອື່ນໆ.
- ເວັກເຕີ: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; ໄມໂຄເຄີເນລສອດຄ່ອງກັບ `VectorFloat32` ຂອງ TiKV.
- ການກວດສອບການເກີນຂອບເຂດ ແລະ ການຫານດ້ວຍສູນສຳລັບຈຳນວນເຕັມຂະຫຍາຍ (`i8` ຫາ `u128`) ຖືກສົ່ງຕໍ່ໄປໃຫ້ `anydb_int`.

## TiKV pushdown

- `ExactPushable`: ຕົວດຳເນີນການທີ່ມີຄວາມໝາຍເທົ່າທຽມກັບ TiKV ໂດຍສົມບູນ, ລວມທັງໂລຈິກສາມຄ່າ, `IS NULL`, ການປຽບທຽບຈຳນວນເຕັມ ແລະ ໄບນາຣີຄວາມຍາວຄົງທີ່, `vec_l2_norm` ແລະ `vec_dims`.
- `GuardPushable`: ສາມາດດັນລົງໄປໄດ້ກໍຕໍ່ເມື່ອຊັ້ນການດຳເນີນງານໄດ້ພິສູດເງື່ອນໄຂທີ່ຕ້ອງການແລ້ວ. ຕົວດຳເນີນການຈຳນວນທົດສະນິຍົມຕ້ອງມີອັບເປີແນັດ ແລະ ຜົນລັບທີ່ມີຄ່າຈຳກັດ; ການຫານຈຳນວນເຕັມຕ້ອງມີຕົວຫານທີ່ບໍ່ເປັນສູນ ແລະ ຜົນຫານທີ່ບໍ່ເກີນຂອບເຂດ; ຕົວດຳເນີນການຄວາມໄກເວັກເຕີຕ້ອງບໍ່ໃຫ້ການສະສົມຄ່າ `f32` ເກີນຂອບເຂດ; ຄວາມໄກໂຄໄຊນຍັງຕ້ອງໃຫ້ເວັກເຕີບໍ່ເປັນສູນເພີ່ມເຕີມ; `numeric` ຕ້ອງມີຄວາມລະອຽດບໍ່ເກີນ 38 ຕົວເລກ.
- `LocalOnly`: ຕົວດຳເນີນການທີ່ບໍ່ສາມາດຮັກສາຄວາມສອດຄ່ອງກັບ TiKV ໄດ້, ເຊັ່ນ: ການປ່ຽນຈາກຈຳນວນທົດສະນິຍົມເປັນຈຳນວນເຕັມ, ຄ່າ `numeric` ທີ່ບໍ່ມີຂອບເຂດ ຫຼື ມີຫຼາຍກວ່າ 38 ຕົວເລກ, ຄາຖາປະກອບ `~`/`~*`, ການຈັດລຽງທີ່ບໍ່ແມ່ນ C, `JSONB` ແລະ `INET`, ລວມທັງຄ່າລິເຕີ `Int128`/`Uint128`/`Uuid` ແລະ ພາລາມິເຕີທີ່ຍັງບໍ່ໄດ້ຖືກແທນທີ່ຜູ້ກຳກັບ TiPB ບໍ່ສາມາດສ້າງອອກໄດ້.

## ຄວາມໝາຍ

- ເຫດຜົນສາມຄ່າ: `AND` ແລະ `OR` ຈະຢຸດດຳເນີນການທັນທີເມື່ອຮູ້ຜົນ; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` ແລະ `NULLIF` ເປັນໄປຕາມຄວາມໝາຍຂອງ PostgreSQL.
- ການເກີນຂອບເຂດຈະສົ່ງຄືນ `22003`; ການຫານດ້ວຍສູນຈະສົ່ງຄືນ `22012`.
- ການຄັດເລືອກແບບກຸ່ມຈະເກັບໄວ້ພຽງແຕ່ແຖວທີ່ຜົນລັບເປັນ `TRUE`; ເວັກເຕີການເລືອກທີ່ມີຢູ່ແລ້ວຈະຖືກຕັດກັນແບບບິດ.
