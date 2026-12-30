# vacuum_filter

Filtro Vacuum dinâmico, com suporte a alto volume de escrita, consulta e exclusão, voltado para cenários `no_std` e vetorização portátil.

Baseado no endereçamento Alternate Range e no mapeamento involutivo simétrico de Wang & Zhou (VLDB), suporta alta ocupação de slots mantendo a localidade. Em caso de estouro da cadeia de expulsão, todas as substituições são revertidas em ordem inversa, retornando `Error::Full`, garantindo que chaves já gravadas não sejam perdidas.

Disponibiliza `Vf8` e `Vf16` com diferentes larguras de impressão digital, ambos com núcleo de correspondência vetorial de buckets com zero `unsafe`; em ambientes `no_std`, usa automaticamente o backend de baseline da plataforma-alvo.

${ ./bench.md }

## Uso

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Remove uma chave; as demais chaves gravadas permanecem acessíveis.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Consultas em lote reutilizam valores pré-hasher e adotam correspondência vetorial intercalada.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 reduz a taxa de falso positivo; a interface é simétrica à de Vf8.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## Interface

`Vf8` e `Vf16` expõem conjuntos de métodos simétricos:

- `with_capacity(item_n)`: aloca a matriz de buckets conforme a capacidade-alvo, tratando automaticamente os casos-limite de capacidade vazia e capacidade mínima.
- `insert_hash(hash)` / `insert_key(key)`: grava um valor pré-hasher ou a chave original; em caso de estouro de expulsão, executa rollback completo e retorna `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: corresponde em paralelo os slots de impressão digital do bucket principal e do bucket reserva.
- `contains_batch(hash_li, out)`: consulta em lote conforme o prefixo comum entre os slices de entrada e de saída.
- `delete_hash(hash)` / `delete_key(key)`: remove uma cópia correspondente da impressão digital, indicando se a exclusão foi bem-sucedida.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: consulta o estado atual e o custo de armazenamento das impressões digitais.
- `clear()`: limpa todos os slots, preservando a memória alocada.

## Tipos de erro

- `Error::Full`: o limite de expulsão foi atingido e a inserção não pode prosseguir; todo o rollback já foi concluído.
- `Error::CapacityOverflow`: o cálculo da capacidade excede o intervalo endereçável da memória.

## Recursos e dependências

O recurso `std` é habilitado por padrão para ativar o despacho de instruções vetoriais em tempo de execução; com os recursos padrão desativados, depende apenas de `alloc`.

- [ihash](https://crates.io/crates/ihash): cálculo de hash da chave original.
- [fearless_simd](https://crates.io/crates/fearless_simd): correspondência vetorial portátil e segura.
