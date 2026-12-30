# Arkitektura Superrigardo

AnyDB integras protokolan aliron, funkciajn ekzekajn mediojn, rilatan databazon kaj erarkodan objekto-stokadon en sama proceza bazo, kaj laŭ bezono dividas ilin en sendepende etaleblajn rolnodojn.

```mermaid
flowchart TD
  subgraph app["Funkcia Ekzeka Medio kaj Etenda Servo"]
    direction LR
    WEB["DNS / Atestiloj / Poŝto<br>Enŝaltable laŭ bezono"]
    WK["Funkcia Ekzeka Medio<br>Enmetita workerd"]
    CRON["Temigitaj Taskoj<br>pg_cron / provokiloj"]
  end

  subgraph db["Databazo kaj Interfaca Etapo"]
    direction LR
    PG["PostgreSQL-protokolo<br>pgvector / plena-teksta serĉo"]
    KV["Distribuita ŝlosilo-valora kaj transakcio<br>LSM / du-ranga miksita kaŝmemoro"]
    S3["S3-objekta pordo<br>9000"]
  end

  subgraph obj["Objekta Stokada Etapo"]
    direction LR
    OBJ[("Erarkoda objekta stokado<br>Etapega kompresado / retempa varmla etendado")]
    CON["QuePaxa konsento<br>MementoHash vojsendo"]
  end

  subgraph base["Funda Motoro"]
    direction LR
    HIO["hio aŝinkrona ekzeka medio<br>io_uring / nuksla ligo / konekta dormo"]
    DISK["Stokada mezo<br>Lokala katalogo / Linux nuda NVMe"]
  end

  WEB --> WK
  CRON -. vekigo .-> WK
  WK ==>|SQL lego/skribo| PG
  WK ==>|Objekta lego/skribo| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. topologia membro .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Etapa Dokumenta Navigilo

- [Objekta stokada etapo](./storage.md): kongruo al S3-protokolo, erarkodo, etapega kompresado, varmla etendado, konsenta vojsendo kaj rekta skribo al nudaj diskoj.
- [Rilata databaza etapo](./db.md): kongruo al PostgreSQL, objekto-stokada ŝlosilo-valora motoro, du-ranga kaŝmemoro, senstata kalkulo kaj distribuitaj transakcioj.
- [Funkcia ekzeka medio kaj etenda servo](./runtime.md): enmetita `workerd`-ekzeka medio, distribuitaj temigitaj taskoj, poŝto, atestiloj kaj domajna analizo.

## Kiel la Etapo Integriĝas

Etaparo ne signifas plurajn mikroservojn reciproke transdonajn. AnyDB per duaj mekanismoj integras ĉiujn kapablojn en ununuran tuton.

- Sama-procesa rekta konekto kaj travida ŝanjo tra nodoj:

  En unumaŝina etalado, ĉiuj etapoj estas rekta alvokitaj ene de sama procezo, sen reto-serigaj kosto.

  Post dividado en plurajn maŝinojn, la sama interfaro aŭtomate ŝanĝiĝas al inter-noda QUIC-reta alvoko (interna reto defaŭlte sen ĉifrado + CRC32C-kontrolo por malsuprabla kosto, tra publika reto aktiviĝas duvoja TLS-ĉifra atestado), superaj logikoj ne ŝanĝiĝas.

- Laŭ-bezona tranĉado kaj kataloga rola aranĝo:

  La servila flanko subtenas kompila-epokan laŭ-bezoplan modulan tranĉadon; je ekzeka tempo, sufiĉas meti korespondan `.nt`-dosieron en la agordan katalogon por decidi la lokan rolon.

  La sama bildo povas lanĉi ĉiosolvantan ununuran nodon, aŭ dividi en puran stokadan nodon, konsentan atestanto-nodon, fone-merĝan nodon aŭ senstatan protokolan pordon.

## Multulana Gubernado

Unueca multulana mekanismo traire ĉiujn protokolojn, permesante multegajn organizaĵojn sekure dividi saman kluston.

- Legera izoliĝo: datumspacoj kaj permesoj estas izolitaj laŭ organizaĵo kaj databazo; inaktiva organizaĵo preskaŭ ne okupas permanentajn fadenojn kaj memoron.
- Tempolimoj kaj kvotoj: subtenas kvar-nivellimajn tempolimojn laŭ organizaĵo, databazo, rolo kaj sesio, unuece limantajn la PostgreSQL- kaj S3-riزourco-kvotojn.
- Realtempa mezurado: laŭ organizaĵo kontinue kalkulas uzon de kalkulo, lego/skribo kaj stokado, por facila rekta konekto al fakturaro kaj kostodivido.

## Sekva Paŝo

- [Objekta stokada etapo](./storage.md): profunda kompreno de la daŭra fundamenta arkitekturo.
- [Rilata databaza etapo](./db.md): profunda kompreno de distribuitaj transakcioj kaj kaŝmemora mekanismo.
- [Funkcia ekzeka medio kaj etenda servo](./runtime.md): profunda kompreno de la funkcia ekzeka medio kaj temigitaj taskoj.
- [Disvolva medio](../deploy/dev.md): rapide lanĉi ununordan nodon lokale per Docker.
