# Tùs-lairm an Structair

Tha AnyDB a' cur conaltradh protacail, runtime gnìomha, bun-dàta dàimheach agus stòradh-oidhirp le còd-earràis an comas ann an aon bhun-phròiseas, le sgairt gu nòdan rola a ghabhas leudachadh is caochladh gu neo-eisimeachle a rèir feum.

```mermaid
flowchart TD
  subgraph app["Runtime Gnìomha is Seirbisean Leudachaidh"]
    direction LR
    WEB["DNS / Teisteanasan / Post-d<br>Air an cur an comas a rèir feum"]
    WK["Runtime Gnìomha<br>workerd a-staigh"]
    CRON["Obrachan Sonaichte<br>pg_cron / Tùsairean"]
  end

  subgraph db["Bun-dàta is Balla Eatar-aghaidh"]
    direction LR
    PG["Protacal PostgreSQL<br>pgvector / Lorg Teacsa Slàn"]
    KV["Cinc-caoc is Transaichean Sgaoilte<br>LSM / Cùl-fhiosrachadh Meashtach Dà-ùrlar"]
    S3["Gateach Oidhirp S3<br>9000"]
  end

  subgraph obj["Ùrlar Stòradh-Oidhirp"]
    direction LR
    OBJ[("Stòradh-Oidhirp le Còd-Earràis<br>Comhprìomadachadh Dà-ùrlar / Leudachadh Blastach Air-loidhne")]
    CON["Co-thàthachadh QuePaxa<br>Ruith MementoHash"]
  end

  subgraph base["Inneal-luaidh Bunasach"]
    direction LR
    HIO["Runtime Neo-shonaichte hio<br>io_uring / Ceangal Cridhe / Còrdadh Ceangail"]
    DISK["Meadhan Stòraidh<br>Comharradh Ionadail / NVMe lom Linux"]
  end

  WEB --> WK
  CRON -. A' thògail .-> WK
  WK ==>|Lèigh is Sgrìobh SQL| PG
  WK ==>|Lèigh is Sgrìobh Oidhirp| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Ball Tòpaid-eòlais .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Stiùiridh Fiosrach Dà-ùrlar

- [Ùrlar Stòradh-Oidhirp](./storage.md): Co-chòrdail ri protacal S3, còd-earràis, comhprìomadachadh dà-ùrlar, leudachadh blastach, ruith co-thàthachaidh is sgrìobhadh dìreach gu dhìse lom.
- [Ùrlar Bun-dàta Dàimheach](./db.md): Co-chòrdail ri PostgreSQL, inneal-luaidh cinc-caoc airson stòradh-oidhirp, cùl-fhiosrachadh dà-ùrlar, àireamhachadh gun staid is transaichean sgaoilte.
- [Runtime Gnìomha is Seirbisean Leudachaidh](./runtime.md): Runtime gnìomha `workerd` a-staigh, obrachan sonaichte sgaoilte, post-d, teisteanasan is fuasgladh ainm dachaigh.

## Ciamar a nì gach Ùrlar Ceangal

Chan eil earrachadh gu ùrlaran a' ciallachadh ioma sheata de micro-sheirbisean a' sgaoileadh ri chèile. Aonaidh AnyDB gach comas mar aon fheadhainn le dà mheacanachd.

- Ceangal dìreach aig aon phròiseas is sùbhadh soilleir eadar nòd:

  Nuair a tha e air a shuidheachadh air aon mhaisean, cuiridh gach ùrlar a chur an comas gu dìreach anns an aon phròiseas, gun chosgais shreabhadh-luaisteach an lìonaidh.

  Às deidh sgaradh gu ioma maisean, sùbhadh a' chiad bhalla gu gluasad QUIC eadar nòd gu fèin-ghlèidh (an lìonra-innse gun chriostanachadh le default + sgrùdadh CRC32C airson cosgais a lùghdachadh, criostanachadh TLS dà-thaobhach airson lìonra pubail), chan atharraich an lgogach as àirde.

- Gearradh a rèir feum is eagrachadh rola ann an cruth comharradh:

  Ghabhaidh an searbhach gearradh mòduil a rèir feum aig ùine còdadh; aig ùine ruithe, chan fheum ach faidhle `.nt` a chur san àirnead-rèiteachaidh gus rol na maisean a shealltainn.

  An aon earrach, faodaidh tu aon nòd uile-chomasach a thogail, no a sgaradh gu nòd stòraidh fhalamh, nòd teisteanais co-thàthachaidh, nòd aonaich cùlaing no gateach protacail gun staid.

## Riaghlad Ioma-chòmhraidh

Tha meacanachd ioma-chòmhraidh aonraigeach a' dol tro gach protacal, a' cur comas ri mòran bhuidhnean co-roinn an aon chluich gu tèarainte.

- Sgaradh so-throm: faidhe chunainn is leughadh a rèir buidhinn is bun-dàta; chan ghabh còmhraidh fhalamh ach beagan de shreabhadh bheannta is cuimhne.
- Crìochan-ùine is cuotaichean: gabhail ri crìochan-ùine aig ceithir ùrlaran (còmhraidh, bun-dàta, rol, seisean), a' cur sgrìobh aonraigeach air cuotaichean goireasan PostgreSQL is S3.
- Tomhas beò: a' cunntas gu leantainneach air àireamhachadh, aith-leughadh is stòradh a rèir còmhraidh, gus a bhith a' ceangal gu dìreach ri cìsean is sgaradh cosgais.

## An Ath Cheum

- [Ùrlar Stòradh-Oidhirp](./storage.md): Faigh tuilleadh fiosrachaidh mu dhealbhadh an t-suidheachaidh pearsanta.
- [Ùrlar Bun-dàta Dàimheach](./db.md): Faigh tuilleadh fiosrachaidh mu transaichean sgaoilte is meacanaig cùl-fhiosrachaidh.
- [Runtime Gnìomha is Seirbisean Leudachaidh](./runtime.md): Faigh tuilleadh fiosrachaidh mu runtime gnìomha is obrachan sonaichte.
- [Àrainn Leasachaidh](../deploy/dev.md): Tòisich nòd singilte sa dhachaigh gu luath le Docker.
