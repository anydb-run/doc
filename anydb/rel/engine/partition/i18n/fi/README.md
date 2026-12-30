# anydb_partition

anydb:n deklaratiiiva osituskerros.

`RANGE`, `LIST` ja `HASH`-osittajat sekä monikerroksiset alaosiot jaettavat yhden osituskatalogin. Jokaisella osiolla on oma itsenäinen `phys_table_id`, ja `DROP PARTITION` tuhoaa vain yhden fyysisen välin; suorituskesto ei riipu historiallisista rivityksistä.

Osittakarsinta ei riipu TiKV:ssä vielä toteuttamattomasta `TypePartitionTableScan`:sta: suunnittelija karsii ensin predikaaatien perusteella ja laajentaa osuneet osiot rajatun simullisuuden käyttäväksi `Append`-operaatioksi. Välireititys on binäärhaussa jatkuvien rajapintojen yli, listareititys on normalisoidun tuplerin haku ja hash-reititys on moduulolaskun haku.

Osien välinen `UPDATE` kieltää yksivaiheisen sitomisen, kun lähde- ja kohdefyysistaulut poikkeavat toisistaan; kaikki suoritetaan yhden Percolator-transaktion kautta. Materalisoitujen näkymien päivitykset ja CDC-incrementaalinen ylläpito on dokumentoitu `anydb_ddl`-moduulissa.

## Käyttö

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // Jos osuva osio on yksi, lähetetään vain yksi skannaus; jos osuuvia osioita on kymmeniä tuhansia, ikkuna ei ylitä budjettia.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Rajapinnat

### Osituskatalogi

- `SchemeCfg`, `PartitionScheme::new`: määrittää ositusavaimen, -strategian ja juuritaulun identiteetin; rakennettaessa validoidaan rajausten leveys, tyypit ja päällekkäisyydet.
- `PartitionMeta`: osion nimi, looginen taulunumero, fyysinen taulunumero, valinnainen `TierPolicy`-yläröitys ja elinkaaren tila.
- `PartitionDirectory::route`: reitittää jokaisen kerroksen ositusavaimella lehtiosioon, tarkoitettuna `INSERT`/`UPDATE`-operaatioita varten.
- `PartitionDirectory::prune`: karsii `PartPred`:n perusteella ja palauttaa välijärjestyksessä olevan lehtilistan; `Detached`-osiot suljetaan automaattisesti pois.
- `PartitionDirectory::attach`, `create_default`: ennen uuden osion luomista skannataan `DEFAULT`-osion olemassa olevat rivit; jos uusi raja tai eksplisiittinen osio osuu niihin, operaatio hylätään.
- `PartitionDirectory::set_tier_policy`: ylittää taulutasoisen strategian osiokohtaisesti; `Hash`-osiot hylkäävät välipohjaisen automaattisen tasoituksen.
- `begin_detach`, `poll_detach`, `drop_partition`: kaksivaiheinen irrotus; ensin uudet kirjoitukset hylätään ja odotetaan, että kyseisen osion ja sen alipuun jokaisen lehtitaulun vanhat transaktiot puristuvat tyhjiin, sitten nämä fyysiset taulut tuhoutuvat; epäonnistumisen jälkeen kutsua voidaan toistaa.
- `PartitionDirectory::publication_identity`: kun `publish_via_partition_root` on tosi, looginen taulunumero haetaan juuritaulusta, mutta fyysinen taulunumero osoittaa aina lehtiosioon.

### Fanout ja järjestetty ennenaikainen lopetus

- `FanoutBudget`: käärittää `kv/flow`:n sopeutuvan ikkunan; `max_in_flight` määrää yhden ikkunan simullisuusrajaksi.
- `AppendPlan::execute`: lähettää skannaukset ikkunapohjaisesti; isäntä suorittaa skannaukset ikkunan sisällä samanaikaisesti. Ikkunamäärä kasvaa lineaarisesti osioiden määrän mukaan, mutta samanaikaisesti käynnissä olevien skannauksien määrä pysyy rajattuna.
- `AppendPlan::execute_stream`: jokainen valmis sivu luovutetaan välittömästi kutsujalle; historiallisia osiorivejä ei tallenneta. Kun kutsu palauttaa `ControlFlow::Break`, lopetus on välitön, ei skannata myöhäisempiä osioita, ja budjettia tarkistetaan jokaisen ikkunan alussa.
- `OrderedAppendPlan`: kun `ORDER BY` alkaa täydellä välirajapohjaisella ositusavaimella eikä jääviä suodatuspredikaaatteja ole, skannaus etenee osioiden järjestyksessä ja lopetetaan ennenaikaisesti; oletusosiot, ei-välipohjaiset strategiat tai epäsopivat järjestykset palautetaan automaattisesti tavalliseksi `Append`:iksi. Lyhyt sivu, joka ei ole täydellinen, katsotaan isännän rikkomaksi sopimusta.

### Rivejen siirto osiojen välillä

- `MovePlan`: lähde- ja kohdepolut, kahden tason ositusavaimet, vanha ja uusi rivi sekä niiden indeksirivit, uudelleen tarkistettavat yksilöllisyysrajoitteet.
- `move_row`: lukittaa vanhan rivin ja vahvistaa, että sen arvo vastaa suunnitelman vanhaa riviä; poistaa vanhan rivin ja indeksirivit; validoi kohde-rajat ja yksilöllisyysrajoitteet; lisää uuden rivin ja indeksirivit; laukaisee PostgreSQL-järjestyksessä `BEFORE UPDATE`-, `BEFORE/AFTER DELETE`-, `BEFORE/AFTER INSERT`- ja `RETURNING`-laukaisijat; `BEFORE UPDATE`-tapahtuma kantaa sekä OLD- että NEW-arvot. Jos lukittu arvo ei vastaa, palautetaan virhekoodi `40001`, estääkseen siirtämästä jo samanaikaisesti muokattua riviä.
- Kun lähde- ja kohdefyysistaulut poikkeavat toisistaan, `MoveTxnReq::forbid_one_pc` on aina tosi; taustajärjestelmä palauttaa virheen, jos silti pyydetään yksivaiheista sitomista.
- `MoveHost`: transaktion sisällä suoritettava lukitus, rivejen ja indeksejen luku-/kirjoitus, yksilöllisyyden tarkistus ja laukaisijoiden `!Send`-isännän rooli.
