# nt_bench

Parser və serializasiya kitabxanalarını qiymətləndirərkən təkcə vaxtın ölçülməsi heap ayırmalarının yaratdığı yaddaş təzyiqini əks etdirmir.

`nt_bench` — [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) və [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt) üçün müqayisə meyarı təmin edir.

[`nested-text`](https://docs.rs/nested-text) baza olaraq götürülür və orta vaxtla hər əməliyyat üzrə heap ayırmalarının sayı birlikdə ölçülür.

Benchmark bitməzdən əvvəl deserializasiya və serializasiya gediş-dönüş nəticələri çarpaz yoxlanılır və müqayisə olunan tərəflərin semantik cəhətdən uyğun olması təmin edilir.

## İstifadə

```bash
cargo run --profile bench -p nt_bench
```

Nümunələr yaddaşda yaradılır: 200 ədəd iç-içə lüğət; hər birində iki string, üç elementli siyahı və iki açarlı alt lüğət var (`desc` üçsətirli çoxsətirli dəyərdir).

Hər əməliyyat əvvəlcə 10 dəfə qızdırılır, sonra 200 raund ərzində vaxt ölçülür və orta vaxtla hər əməliyyat üzrə ayırma sayı çap edilir.

## Performans müqayisəsi

`aarch64` üzərində ölçülmüş, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Əməliyyat                         | Bu reallaşdırma               | [`nested-text`](https://docs.rs/nested-text) | Yaddaş bölgüsü sayı |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Sintaksis yoxlaması               | 78 µs (`nt_syntax::validate`) | 317 µs (`loads`)                             | 5 vs 13,849         |
| Dəyər ağacına təhlil              | 92 µs (`nt_syntax::parse`)    | 317 µs (`loads`)                             | 812 vs 13,849       |
| Deserializasiya (sahib olunan)    | 130 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 2,438 vs 17,682     |
| Deserializasiya (borc götürülmüş) | 101 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 638 vs 17,682       |
| Serializasiya                     | 40 µs (`serde_nt::to_string`) | 289 µs (`to_string`)                         | 2 vs 10,415         |

Mütləq vaxt aparat və kompilyasiya parametrlərindən asılı olaraq dəyişir; üfüqi müqayisədə qatlar daha çox istinad dəyəri daşıyır.

## İzah

- Baza üçün `nested-text`-in `loads`, `from_str` və `to_string` istifadə olunur və o, bu repodakı ilə eyni optimallaşdırılmış build konfiqurasiyasındadır.
- Ayırma sayı `GlobalAlloc` sarğısı vasitəsilə hesablanır, `alloc` və `realloc` hər biri bir dəfə sayılır.
- Nümunələr yaddaşda yaradılır, diskə oxuma/yazma aparılmır və fayl giriş-çıxışının müdaxiləsi istisna edilir.
- Bitməzdən əvvəl iki tətbiqin deserializasiya nəticələrinin eyni olduğu, borc alınmış və sahiblənmiş versiyaların hər sahə üzrə üst-üstə düşdüyü və serializasiya çıxışının round-trip şəkildə parse edilə bildiyi yoxlanılır.
