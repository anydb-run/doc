# anydb_expr

ແກນຫຼັກນິພົດສະເກລາແບບຄຳນວນລ້ວນຂອງ anydb.

ນິພົດຖືກຄອມໄພລ໌ເປັນແຜ່ນຂໍ້ມູນແບບແຜ່ນໆ `ExprIr`, ຊຸດ IR ດຽວກັນນີ້ໃຊ້ທັງການຄຳນວນໜຶ່ງແຖວແບບບໍ່ມີການຈັດສັນ ແລະ ການຄຳນວນແບບຄອລຳມິນິບາດອີງໃສ່ `fearless_simd`. ຟັງຊັນໃນຕົວຄອບຄຸມ scalar ທີ່ໃຊ້ທົ່ວຂອງ PostgreSQL 19, ຈຳນວນເຕັມສ່ວນຂະຫຍາຍ ແລະ JSONB.

ບໍ່ຂຶ້ນກັບຕົວແຍກສ່ວນ, ດາຣາເຕັບ ແລະ ເອນຈິນເກັບຂໍ້ມູນ, ສາມາດເຮັດວຽກນອກສາຍໄດ້ໂດຍບໍ່ຕ້ອງເຊື່ອມຕໍ່ຖານຂໍ້ມູນ.

## ການໃຊ້

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// ນິພົດຄ່າຄົງທີ່: 2 + 3, ຖືກເກັບໄວ້ໂດຍກົງໃນພາກສ່ວນອ່ານແລ້ວເທົ່ານັ້ນ.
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

// ການພັບຄ່າຄົງທີ່ (constant folding) ສຳເລັດຕັ້ງແຕ່ຕອນຄອມໄພລ໌.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// ການຄຳນວນໜຶ່ງແຖວ: ຄ່າຄອລຳຖືກສະໜອງໂດຍບໍລິບົດການຄຳນວນ.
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

// ການຄຳນວນແບບຄອລຳ: ຊຸດ IR ດຽວກັນກ່ອງມິນິບາດ ແລະ ອັບເດດເວັກເຕີການເລືອກ.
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

ຕົວຢ່າງຄົບຖ້ວນເບິ່ງໄດ້ທີ່ `examples/expr.rs`.

## ຄຸນສົມບັດ

ໂດຍປົກກະຕິຈະບໍ່ເປີດໃຊ້ຄຸນສົມບັດຂອງ dialect ໃດໆ, ມີພຽງແຕ່ຄອມໄພລ໌ແກນຫຼັກສະເກລາທີ່ບໍ່ຂຶ້ນກັບ dialect ແລະ ເຊີງໂລກຂອງ PostgreSQL.

- `pg`: ເຊີງໂລກຂອງ PostgreSQL ແລະ ການຕັດສິນການດັນລົງ.
- `mariadb`: ການຄະນິດສາດຂອງ MariaDB, `ENUM`/`SET`, `YEAR`, ການປ່ຽນຮູບຂໍ້ຄວາມແບບເວັກເຕີ, JSON ແລະ ໂມດູນ `MATCH AGAINST`.
- `oracle`: ຟັງຊັນສະເພາະຂອງ Oracle, ລວມທັງ `NVL`, `DECODE`, `TO_CHAR`, ວັນທີ ແລະ ສາຂານິພົດປົກກະຕິ.

ແຕ່ລະ crate ຊັ້ນເທິງຈະເປີດໃຊ້ພຽງ dialect ທີ່ຕົນເອງຄຳນວນຕົວຈິງ, ດັ່ງນັ້ນ Valkey ແລະ ການສ້າງ control plane ຈຶ່ງບໍ່ຄອມໄພລ໌ນິພົດ dialect SQL.

## ເວັ້ນໄຊ

- `ExprIr`, `ExprId`, `ExprNode`: ຕົ້ມນິພົດແບບແຜ່ນໆ, ໂหนด ແລະ ພາລາມິເຕີຖືກເກັບແຍກເປັນສອງແຜ່ນຂໍ້ມູນ, ຮອງຮັບຄ່າຄົງທີ່ `'static const` ແລະ ການພັບຕັ້ງແຕ່ຕອນຄອມໄພລ໌.
- `EvalCtx`, `eval_row`: ການຄຳນວນໜຶ່ງແຖວ, ໃຊ້ stack frame ຄົງທີ່ເຮັດວຽກແບບເຊື່ອມຕໍ່, ການຄະນິດສາດ ແລະ ການທຽບບໍ່ມີການຈັດສັນ.
- `eval_batch`, `eval_batch_project`: ການຄຳນວນແບບຄອລຳມິນິບາດ, ການກ່ອງ ແລະ ການໂຄດໂຍງ `int4` ໃຊ້ SIMD, ອັບເດດ `SelVec`, ຜົນລັບຄືກັນກັບການຄຳນວນໜຶ່ງແຖວ.
- `can_cast`, `type_class`: ເມທຣິກການປ່ຽນຮູບຕັ້ງແຕ່ຕອນຄອມໄພລ໌, ແຍກປະເພດໄປເປັນແບບໂດຍນັຍ, ແບບກຳນົດຄ່າ ແລະ ແບບເປີດເຜີຍ.
- `FuncId`, `FUNC_BY_NAME`: ບັນຊີລາຍຟັງຊັນໃນຕົວທີ່ໃຊ້ perfect hash ຂອງ `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: ການຕັດສິນເຊີງໂລກການດັນລົງ TiKV, ໃຊ້ memoization ໂດຍອີງໃສ່ນິພົດຍ່ອຍຮ່ວມຂອງ `ExprIr`, ຄວາມຊັບຊ້ອນ `O(V + E)`.
- `SchemaHint`, `ColumnHint`: ແບບຂໍ້ມູນສະຖຽນຂອງຄອລຳ ແລະ ພາລາມິເຕີ, ຄວາມລະອຽດ `numeric` ແລະ ການຈັດລຽງຕາມຂໍ້ຄວາມ.

## ຟັງຊັນໃນຕົວ

- ຂໍ້ຄວາມ: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`, ການຄົ້ນຫາສາຍຍ່ອຍອີງໃສ່ `memchr::memmem`.
- ນິພົດປົກກະຕິ: ມີພຽງຕົວດຳເນີນການນິພົດປົກກະຕິຂອງຜູ້ໃຊ້ ແລະ ຟັງຊັນ `regexp_*` ເທົ່ານັ້ນທີ່ໃຊ້ `regex` ແລະ `fancy-regex`.
- ເວລາ ແລະ UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, ລວມທັງ `uuidv4`, `uuidv7`.
- JSONB: ຟັງຊັນທີ່ສອດຄ່ອງກັບ `->`, `->>`, `#>`, `#>>`, `@>`, `?`, ອີງໃສ່ `sonic-rs`.
- ຄະນິດສາດ ແລະ hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ແລະ ອື່ນໆ.
- ເວັກເຕີ: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`, ແກນນ້ອຍສອດຄ່ອງກັບ `VectorFloat32` ຂອງ TiKV.
- ການກວດສອບ overflow ແລະ ການຫານດ້ວຍສູນສຳລັບຈຳນວນເຕັມສ່ວນຂະຫຍາຍ `i8` ຫາ `u128` ຖືກໂອນໃຫ້ `anydb_int`.

## ການດັນລົງ TiKV

- `ExactPushable`: ຕົວດຳເນີນການທີ່ມີເຊີງໂລກເທົ່າທຽມກັນຢ່າງສົມບູນ, ເຊັ່ນ ລາກສາມຄ່າ, `IS NULL`, ການທຽບຈຳນວນເຕັມ ແລະ ບາໄນຣີຄວາມຍາວຄົງທີ່, `vec_l2_norm` ແລະ `vec_dims`.
- `GuardPushable`: ຕ້ອງໄດ້ຮັບການພິສູດເງື່ອນໄຂຈາກຊັ້ນດຳເນີນການກ່ອນຈຶ່ງດັນລົງໄດ້. ຕົວດຳເນີນການຈຳນວນທົ່ວໄປຕ້ອງການໃຫ້ operand ແລະ ຜົນລັບເປັນຈຳນວນຈຳກັດ; ການຫານຈຳນວນເຕັມຕ້ອງການໃຫ້ຕົວຫານບໍ່ເປັນສູນ ແລະ ຜົນຫານບໍ່ overflow; ໄລຍະຫ່າງເວັກເຕີຕ້ອງການໃຫ້ການບວກ `f32` ບໍ່ overflow; ໄລຍະຫ່າງຄອສໄນຍັງຕ້ອງການໃຫ້ເວັກເຕີບໍ່ເປັນສູນ; `numeric` ຕ້ອງການໃຫ້ຄວາມລະອຽດບໍ່ເກີນ 38.
- `LocalOnly`: ຕົວດຳເນີນການທີ່ບໍ່ສາມາດຮັກສາຄວາມສອດຄ່ອງກັບ TiKV ໄດ້, ເຊັ່ນ ການປ່ຽນຈຳນວນທົ່ວໄປເປັນຈຳນວນເຕັມ, `numeric` ທີ່ບໍ່ມີຂອບເຂດ ຫຼື ມີຫຼາຍກວ່າ 38 ບິດ, ນິພົດປົກກະຕິ `~`/`~*`, ການຈັດລຽງທີ່ບໍ່ແມ່ນ C, `JSONB` ແລະ `INET`; ລວມທັງ literal `Int128`/`Uint128`/`Uuid` ແລະ ພາລາມິເຕີທີ່ຍັງບໍ່ໄດ້ແທນຄ່າ ເຊິ່ງຕົວຄອມໄພລ໌ TiPB ບໍ່ສາມາດດຳເນີນການໄດ້.

## ເຊີງໂລກ

- ລາກສາມຄ່າ: `AND`, `OR` ມີການ short-circuit; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` ເຮັດວຽກຄືກັນກັບ PostgreSQL.
- ເມື່ອ overflow ຈະສົ່ງຄືນ `22003`, ເມື່ອຫານດ້ວຍສູນຈະສົ່ງຄືນ `22012`.
- ການກ່ອງແບບ batch ຈະເກັບໄວ້ພຽງແຕ່ແຖວທີ່ມີຜົນລັບເປັນ `TRUE`; ເວັກເຕີການເລືອກທີ່ມີຢູ່ແລ້ວຈະໃຊ້ bitwise AND ເພື່ອຫາສ່ວນຕັດກັນ.
