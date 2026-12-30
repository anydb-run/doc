# Eyni dərinlikli histogram

`equi_depth` sayısal nümunələri ardıcıllıqla qutulara sıxışdırır; bu, tək nöqtə sıxlığını, interval payını və birləşdirilmiş dilim statistikalarını qiymətləndirmək üçün xidməət edir. Hər qutu yuxarı sərhəd və sayı qeyd edir, histogram isə minimum qiyməti ayrıca saxlayır.

## Dilimlərin birləşdirilməsi

```rust
use core::num::NonZeroUsize;
use equi_depth::{Error, Histogram};

fn main() -> Result<(), Error> {
  let limit = NonZeroUsize::new(4).unwrap();
  let a = Histogram::from_sorted(&[1.0, 2.0, 3.0], limit);
  let b = Histogram::build(vec![4.0, 2.0, 2.0], limit);
  let hist = a.merge(&b, limit)?;
  assert_eq!(hist.total(), 6);
  assert_eq!(hist.lower(), Some(1.0));
  Ok(())
}
```

## Arayüzün seçilməsi

- `build` sıralanmamış nümunələri qəbul edir, sonlu olmayan qiymətləri çıxardıqdan sonra onları yerində sıralayır. `from_sorted` artan sıraya düzülmüş sonlu nümunələrdən istifadə edir. Eyni yuxarı sərhədlər birləşdirilir, buna görə real qutu sayı maksimum həddən az ola bilər.
- `merge` iki imleç vasitəsilə yuxarı sərhədlər üzrə ardıcıl irəliləyir. Qutular daxilində yığılmış say bərabər paylanma əsasında qiymətləndirilir, sonra bitişik qutular arasındakı fərqlər hesablanır. Birləşdirmə müddəti girişdəki qutu sayı ilə xətti şəkildə artır və yalnız nəticə üçün yer ayrılır. Ümumi say dəyişmir; qutuların yenidən bölünməsi dəqiqliyi azalda bilər, birləşdirmə sırası isə paylanmaya təsir göstərə bilər.
- `selectivity_eq` qiymətin hansı qutuya aid olduğunu ikili axtarışla müəyyənləşdirir. Tək nöqtəli qutu yalnız həmin nöqtə ilə uyğunlaşır; qiymət diapazonu aşdıqda kənar qutunun sıxlığından istifadə olunur. `selectivity_range` bağlı intervalın əhatə nisbətini qiymətləndirir; çatışmayan tərəf sərhədsizliyi bildirir.
- Minimum qiyməti və qutuları oxumaq üçün `lower()` və `bucket_li()` istifadə olunur. Boş histogram `Histogram::default()` ilə yaradılır. Boş olmayan histogram bərpa edilərkən `restore` yuxarı sərhədlərin artan olduğunu, sayların müsbət olduğunu və ümumi miqdarın daşmasına yol vermədiyini yoxlayır.
