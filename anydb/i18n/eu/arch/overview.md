# Arkitektura gainbegirada

AnyDB-ek protokolo sarbidea, funtzio-runtime-a, datu-base harremanak eta zuztargiri-kodeztatutako objektu biltegiratzea prozesu oinarrizko berean elkartzen ditu, behar bezala zabaldu eta txikitu daitekeen rola-nodoetan zatituz.

```mermaid
flowchart TD
  subgraph app["Funtzio-runtime-a eta zehaztaera zerbitzuak"]
    direction LR
    WEB["DNS / Ziurtagiriak / Postak<br>Beharrean gaituta"]
    WK["Funtzio-runtime-a<br>workerd barnean"]
    CRON["Egutegi-zeregak<br>pg_cron / trigger-ak"]
  end

  subgraph db["Datu-base eta interfaze maila"]
    direction LR
    PG["PostgreSQL protokoloa<br>pgvector / testuinguru-osoko bilaketa"]
    KV["Banatutako gakobalioak eta transakzioak<br>LSM / bi-mailako cache hibridoa"]
    S3["S3 objektu atea<br>9000"]
  end

  subgraph obj["Objektu biltegiratze maila"]
    direction LR
    OBJ[("Zuztargiri-kodeztatutako objektu biltegiratzea<br>Mailakatutako konpresioa / linea-berriko hedapena")]
    CON["QuePaxa kontsentsua<br>MementoHash bidea"]
  end

  subgraph base["Oinarrizko motorra"]
    direction LR
    HIO["hio asinkrono-runtime-a<br>io_uring / nuklo lotura / konektio-loaldia"]
    DISK["Biltegiratze materiala<br>Lokal direktorioa / Linux NVMe gordina"]
  end

  WEB --> WK
  CRON -. Abiaraztea .-> WK
  WK ==>|SQL irakurketa-idazkera| PG
  WK ==>|Objektu irakurketa-idazkera| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Topologia kidea .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Dokumentazio mailakatuko nabigazioa

- [Objektu biltegiratze maila](./storage.md)：S3 protokoloarekin bateragarria, zuztargiri-kodea, mailakatutako konpresioa, hotz hedapena, kontsentsu bidea eta disko gordinetara zuzeneko idazkera.
- [Datu-base harreman maila](./db.md)：PostgreSQL-rekin bateragarria, objektu biltegiratzerako gakobalio motorra, bi-mailako cache-a, egoera gabeko kalkulua eta banatutako transakzioak.
- [Funtzio-runtime-a eta zehaztaera zerbitzuak](./runtime.md)：barneko `workerd` funtzio-runtime-a, banatutako egutegi-zeregak, postak, ziurtagiriak eta domain izen-ebaztea.

## Maila bakoitza nola integratzen den

Mailakatzeak ez du esan nahi mikro-zerbitu anitz bira-bira aurreratzea. AnyDB bi mekanismo bidez gaitasun guztiak osoko osagai gisa integratzen ditu.

- Prozesu bereko zuzeneko konektioa eta nodo arteko transparante txandaketa:

  Makina bakarrean deployatzean, maila guztiak prozesu berean zuzenean deituak dira, sare serializezko kosturik gabe.

  Hainbat makinatan banatutakoan, interfaze berdinak automatikoki nodo arteko QUIC sare deietan bihurtzen dira (sare barnekoan defekuzio gabea + CRC32C balioztapena kostua murrizteko, sare publiko artean bi norabietetako TLS autentifikazioa gaituta), goiko mailako logika aldatu gabe.

- Beharrezkoan ebakita eta direktorio-oinarrizko rola antolamendua:

  Ezarpenak konpilazio-unean beharrezko moduluak ebakitzeko baimentzen du; runtime-ean, konfigurazio direktorian `.nt` fitxategi egokia jartzean makina lokalaren rola zehazten da.

  Irudi berdinarekin, ahalmen osoko nodo bakarra abiarazi daiteke, edo biltegiratze-puruzko nodo, kontsentsu-testiguko nodo, atekoko konbinazio nodo edo egoera gabeko protokolo-atea izatera banatu.

## Aniztako inquilino gobernantza

Aniztako inquilino mekanismo berebak protokolo guztietan zehar doa, erakunde ugariek kluster berberea segurtasunez partekatzeko aukera emanez.

- Araldi isolazioa: erakundearen eta datu-basearen arabera banatuta daude datu espazioa eta baimenak; inaktiboak dauden erakundeek ia ez dute thread residentea edo memoria behar.
- Denbora-muga eta kuota: erakundea, datu-basea, rola eta saioa lau mailako denbora-muga onartzen ditu, PostgreSQL eta S3 biderako baliabide-kuota bateratu gisa.
- Denbora errealeko neurtzea: erakunde bakoitzaren kalkulu-, irakurketa-idazketa- eta biltegiratze-erabileraren estatistika jarraia egiten da, kobratzearekin eta kostu-repartoarekin zuzeneko konektua errazteko.

## Hurrengo urratsak

- [Objektu biltegiratze maila](./storage.md)：irakitasun oinarrizko diseinua sakonki ezagutzeko.
- [Datu-base harreman maila](./db.md)：banatutako transakzioak eta cache mekanismoak sakonki ezagutzeko.
- [Funtzio-runtime-a eta zehaztaera zerbitzuak](./runtime.md)：funtzio-runtime-a eta egutegi-zeregak sakonki ezagutzeko.
- [Garapen ingurunea](../deploy/dev.md)：Docker-rekin makina lokalean nodo bakarreko instantzia azkar hasi.
