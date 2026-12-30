# ec_simd

Código de borrado Reed–Solomon de tipo sistémico para almacenamento orientado a obxectos. Durante a escritura, consérvanse os fragmentos de datos orixinais e xéranse fragmentos de comprobación. Cando unha solicitude de lectura atopa un disco desconectado, pódese restaurar unicamente o intervalo de bytes necesario. A reparación en segundo plano pode completar todos os fragmentos faltantes dunha soa vez.

## Uso

Transmita os fragmentos na orde dos fragmentos de datos seguidos polos fragmentos de comprobación. No exemplo, os fragmentos de datos `b` e de comprobación `q` non están dispoñibles.

```rust
use ec_simd::{Codec, Result};

fn main() -> Result<()> {
  let codec = Codec::new(3, 2)?;
  let mut a = [0x11; 4096];
  let b = [0x22; 4096];
  let mut c = [0x44; 4096];
  let mut p = [0; 4096];
  let mut q = [0; 4096];
  codec.encode(&[&a, &b, &c], &mut [&mut p, &mut q])?;

  // A lectura degradada restaura só o intervalo solicitado e omite os fragmentos de comprobación ausentes.
  let mut out = [0; 512];
  let present = [true, false, true, true, false];
  codec.reconstruct_data(
    &mut [
      &mut a[512..1024],
      &mut out,
      &mut c[512..1024],
      &mut p[512..1024],
      &mut [],
    ],
    &present,
  )?;
  assert_eq!(out, b[512..1024]);

  // A reparación en segundo plano completa os dous fragmentos.
  let mut data = [0; 4096];
  let mut parity = [0; 4096];
  codec.reconstruct(
    &mut [&mut a, &mut data, &mut c, &mut p, &mut parity],
    &present,
  )?;
  assert_eq!(data, b);
  assert_eq!(parity, q);
  Ok(())
}
```

## Escritura e lectura

- `Codec::new(k, p)` especifica o número de fragmentos de datos e de fragmentos de comprobación; ambos deben ser positivos e a súa suma non pode superar 255. A instancia pode reutilizarse entre faixas.
- `encode` require que todos os fragmentos teñan a mesma lonxitude. Se o final non alcanza unha faixa enteira, a parte chamadora debe completalo e rexistrar a lonxitude orixinal.
- `reconstruct_data` úsase para a lectura degradada. Todos os fragmentos dispoñibles e o búfer de destino deben abranger o mesmo intervalo dentro dos fragmentos. Marque como `false` os fragmentos non lidos ou cuxa comprobación fallou. Para os fragmentos faltantes que non sexa necesario restaurar, transmita un fragmento baleiro; os fragmentos de comprobación permanecen inalterados.
- `reconstruct` úsase para a reparación; para todos os fragmentos faltantes débense proporcionar búferes escribíbeis da mesma lonxitude. Se o número total de fragmentos faltantes supera `p`, ambas as interfaces de recuperación devolven `TooManyMissing`.

O código de borrado non pode identificar fragmentos danados marcados erroneamente como dispoñibles. Durante a lectura, compróbase primeiro a suma de comprobación dos fragmentos; as lecturas por intervalos deben abranger as unidades de comprobación correspondentes.

## Formato de almacenamento

Utilízase GF(2⁸), co polinomio primitivo `0x11d`. A coordenada da columna de datos `j` é `z = p + j`, e o coeficiente da fila de comprobación `i` é `z / (i XOR z)`; a división realízase no corpo finito, e tanto as filas como as columnas comezan en cero.

O primeiro fragmento de comprobación é o OR exclusivo de todos os fragmentos de datos. Este formato non é compatible cos fragmentos de comprobación antigos non normalizados. A metainformación do obxecto debe rexistrar o formato de codificación, a disposición dos fragmentos e o tamaño da faixa. Durante a migración, débense rexenerar os fragmentos de comprobación a partir dos datos completos.

## Sobrecarga computacional

Nin a construción, nin a codificación, nin a recuperación realizan asignacións no montón. A ruta de recuperación xeral emprega un array de pilha de tamaño fixo para gardar coordenadas e pesos, e calcula directamente os coeficientes de recuperación segundo a posición dos fragmentos faltantes.

Cada fragmento procesa `L` bytes; faltan `d` fragmentos de datos e prodúcense `r` fragmentos.

- A codificación consome O(k + p + kpL).
- A recuperación consome O(k + p + kd + krL). Cando só falta un fragmento de datos e o primeiro fragmento de comprobación está dispoñible, para restaurar ese fragmento só se require un OR exclusivo.
- [fearless_simd](https://crates.io/crates/fearless_simd) proporciona operacións vectoriais. As interfaces de baixo nivel `mul_slice`, `mul_add_slice` e `xor_slice` procesan só o prefixo dentro da lonxitude de superposición entre entrada e saída.
