# Fluxuetako maiztasun-estimazioa

`freq_sketch` espazio finkoan estimatzen du byte-teklaen iturritasuna. Tekla originalak ez ditu gordetzen; errepikaketa-zenbakia behin bakarretan idazteko aukera ematen du, eta konfigurazio bereko atalak elkarrekin konbinatzeko bidea ere badu.

## Erabilera

Adibideak bi atalean agertzen den produktu beraren iturritasuna zenbatzen du.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Parametro-hautaketa

- `Sketch<W, D>` D lerroz osatua dago, lerro bakoitzak W kontagailu seinalerik gabekoekin, eta 4 × W × D bateneko kontu-espazioa hartzen du. Lerro-zabalera bat baino handiagoa den 2-ren berpotza izan behar du, eta lerro-kopurua positiboa. Lerro-gelaketa guztien batura gehienez 64 bit erabiltzen ditu; tamaina konpilazio unean egiaztatzen da.
- `add` eta `estimate` funtzioek tekla bakoitzerakoan behin bakarrik kalkulatzen dute garratza. Lerro bakoitzak elkarrekin ez lortzen dituen bit-segmenduak erabiltzen ditu slotua aukeratzeko; kontsultak lerro guztietako zenbaketarik txikiena hartzen du. Garratza-talkak emaitza gorakoa izatea eragin dezakete. Lerro-kopuru finkoarekin, lerro-zabalera handitzeak talkak murrizten ditu normalki.
- `add_hash` eta `estimate_hash` funtzioek jada dauden garratza uniformea bererabiltzen dute. Zenbaki jarraiek ezin dute zuzenean garratza gisa erabili. Atal, kontsulta eta eguneratze guztiek kodeketa, garratza-algoritmoa eta hazi bera erabili behar dute.
- `merge` funtzioak slotu bakoitzean batzen du; atal batean tekla beraren pisuak elkartzen dira. Bi aldiz konbinatzen badira, kontua bikoizten da. Slotu bakarrak `u32::MAX` baliora iritsi ondoren ez da handitzen; balio hori gaindituz gero, maiztasuna txikiagoa balitz bezala estimatu ahal da. `total` eremuak pisu orokorra independenteki akumulatzen du, eta `u64::MAX` iristean gelditzen da.

Eguneratzeak eta kontsultek D slotu bisitatzen dituzte banaka; konbinaketa-eragiketak kontu-taula osoa ibili behar du.

## Gorde eta berreskuratzea

`write` funtzioak pisu orokorra, kontu-zabalera eta taldeka zenbaketak byte-buferrera gehitzen ditu. Slotu zortziko talde bakoitzeko byte batek balio ez-zeroen posizioak adierazten ditu; balio ez-zerok soilik idazten dira, eta taula osoak balio maximoaren arabera, batetik lau batera bitarteko little-endian kodeketa erabiltzen du.

`read` funtzioak snapshota osoa irakurtzen du eta luzera eta lerro bakoitzaren pisua egiaztatzen ditu. Kontuak saturatuta badira, lerro-batura pisu orokorra baino txikiagoa izan daiteke. Deitzaileak snapshota-mugak markatzen ditu, eta lerro-kopurua, lerro-zabalera, tekla-kodeketa eta garratza-algoritmoa uniformea izan daitezen bermatzen du. Berreskuratze ondoren, eguneratzeak eta konbinaketa-eragiriak jarraitzeko moduan egongo dira.
