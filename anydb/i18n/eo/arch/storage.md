# Objekta stofspejara slojo

La objekta stofspejara slojo estas la daŭra bazo de la tuta sistemo. Ĝi sekvas samrangan nodan desegnon, establas konsensuson sen dependo de eksteraj servoj, konservas datumojn per elŝira kodo kaj etaga travidebla komprimado, kaj subtenas varman etendon sen serva ĉesigo.

## Kongrueco kun la S3-protokolo

- Norma interfaĉo, preta uzi:

  Laŭnature kongrueca kun la S3-protokolo; subtenas subskriban aŭtentikadon, fragmentan alŝuton, versian kontrolon, servalan ĉifradon, alirajn strategiojn, transdomajnan agordon kaj aŭtomatan ekspiran purigon laŭ vivo-ciklo.

  Ekzistaj S3-klientoj kaj iloj en diversaj programlingvoj konektas rekte sen ajna ŝanĝo.

- Unuiga optimumigo por grandaj kaj malgrandaj objektoj:

  Malgrandaj objektoj aŭtomate pakigas kaj kunfandas antaŭ skribo, evitante ke maso da malgrandaj dosieroj premon la indekson; grandaj objektoj uzas fluan legadon kaj skribadon, ne kenante la tutan dosieron en memoro.

  Stofsakoj kaj metadatumoj de objektoj reuzas la distribuitan ŝluvo-valoran slojon; faktaj datumobloj estas metitaj rektaĵe al la stofspejara slojo.

## Stofspejaro per elŝira kodo

- Fleksebla agordo laŭ grandeco de la aro:

  La elŝira kodo dividas datumon en `K` datumoblojn, kalkulas `M` kontrolblokojn, totalas `K+M` fragmentojn, kaj disdividas ilin per diversaj nodoj aŭ diskoj.

  Indiferente ĉu datas bloko aŭ kontrolbloko deteriĝis, postkiam ne pliaj ol `M` fragmentoj samtempe deteriĝis, la originala datumo povas esti plene rekonstruita el iuj ajn restantaj `K` fragmentoj.

  Ekzemple `2+1` totalas 3 fragmentojn; se ajna 1 deteriĝis, la restaj 2 sufiĉas por restarigi; `4+2` totalas 6 fragmentojn, kaj eĉ se ajnaj 2 samtempe deteriĝis, plena restarigo estas ebla.

  Ununura maŝino defaŭlte skribas rekte (`1+0`), sen aldona redundeco.

  Kiom pli da nodoj en la aro, tiom pli da datumobloj inter kiuj la kontrolblokoj povas dividiĝi, kaj tiom pli malalta estas la kosto per unuo de efika stofspejo.

  Malgranda aro de 3 nodoj povas agordi `2+1`, bezonante nur 1.5× spacon, ŝpareante 50 % da diskoj kompare kun triobla kopio; por 6 aŭ pli da diskoj, eblas agordi `4+2`, tolerante samtempe du diskajn defiktojn en la sama 1.5× spaco; granda aro kun 10 aŭ pli da diskoj povas agordi `8+2` aŭ `16+4`, bezonante nur 1.25× spacon, ŝpareante pli ol 58 % da diskoj kompare kun triobla kopio.

- Saltado de malrapidaj diskoj kaj paralela legado:

  La sistemo sekvas en reala tempo la sanstaton de ĉiu disko kaj aŭtomate saltas malrapidajn aŭ difektitajn diskojn.

  Dum legado, multaj diskoj paralele liveras fragmentojn; kiam `K` fragmentoj estas kunigitaj, la plena datumo estas tuj rekunmetita, sen ke unu malrapida disko malrapidigu la ĝeneralan respondon.

- Fona memguo kaj aŭtomata cedigo:

  Fone okazas regulaj kontroladoj kaj riparoj de detruitaj aŭ mankantaj datumfragmentoj.

  Kiam detektatas, ke la enretra legado-skribo estas okupita, memguaj taskoj aŭtomate malrapidigante kaj cedante ne preas negozan larĝobandaron.

## Etaga travidebla komprimado

- Meztropa-malseka komprimado laŭ niveloj:

  La malsupra fondaĵo integras `mzstd` (Zstandard) kaj LZ4, ambaŭ realigitajn en pura Rust.

  Varma datumo uzas tre rapidan komprimadon por konservi malaltan laton; meztropa-malseka datumo uzas alte kompriman `mzstd` kun subteno de kunparta vortaro; por oftaj datumoj kiel datumbazaj registraroj, JSON, ĵurnaloj kaj teksto, ĝenerale eblas plie ŝpari 50 % ĝis 75 % da spaco.

- Aŭtomata saltado de nekomprimindaj datumoj:

  Aŭtomate agnoskas jam kompresitajn formatojn (JPEG, PNG, WebP, MP4, GZIP ktp.) kaj ciferecajn alta-entropiajn datumojn; se kompresado ne utilas, la datumoj skribeblas rekte sur diskon en sia originala formo, sen vana CPU-uzo; ankaŭ se la kompresa gajno estas tre malforta, la originalo konserviĝas aŭtomate.

- Pliaj kostoreduktoj:

  Korektokodoj kun travega kompresado: kompare al la tradicia ne-komprimita tri-kopia plano, la diska okupado de kutimaj tekstoj kaj strukturiĝintaj datumoj kutime redukeblas al kvarono ĝis okono de la originala grandeco.

## Varma pligrandigo kaj ĝentila retiro

- Varma pligrandigo de nova poŝo (ekz. de `2+1` al `8+2`):

  La `K+M`-schemaĵo sur la disko de ekzistantaj stokpoŝoj estas fiksita; pligrandigo ne postulas detrui malnovajn diskojn kaj rekalkuli datumojn.

  Post pligrandigo de la aro de malgranda skalo, sufiĉas organizi la novajn maŝinojn en novan poŝon kun pli spaca proporcio (ekz. `8+2`); post kiam la sistemo per antaŭkontro konfirmas ke ĉiuj novaj nodoj estas en la reto, la disknombroj kongruas kaj la adresoj ne kolizias, la poŝo atomare iĝas aktiva, sen ia servaĉeso dum la tuta procezo.

  Ĉiu nodo en la fono daŭre observas topologiajn ŝanĝojn de la aro; kiam nodoj aldoniĝas, foriĝas aŭ ŝanĝas adresojn, la konektoj aŭtomate varme reŝargiĝas, sen postuli servan restartigon.

- Direkti novajn datumojn laŭ pezoj:

  Ĉiu poŝo povas sendepende agordi sian skribpezon. Post kiam nova poŝo iĝas aktiva, plialtigi ĝian pezon; novaj datumoj aŭtomate fluos al la pli spaca nova poŝo, dum malnovaj datumoj restas en la originala poŝo kaj restas normale legeblaj.

- Limraporta malplenigo kaj sekura retiro de malnovaj poŝoj:

  Kiam necesas retiri malnovan `2+1` poŝon aŭ forigi malnovajn maŝinojn, meti la pezon de la malnova poŝo al 0 por eniri la malplenigan ŝaton.

  En la fono, la malnovaj datumoj transloĝiĝas al la nova poŝo kun raporteveno; daŭrigo post paŭzo kaj enhava kontrolo estas subtenata; post la indicoŝanĝo, la malnovaj datumoj foriĝas; ĉe samtempa skribo la sistemo aŭtomate forfugas; post plena transloĝo, la malnova poŝo povas sekure retiriĝi aŭ la malnovaj maŝinoj povas reuziĝi.

## Konsensusa protokolo kaj kohera direktado

- QuePaxa-atesta konsenso:

  Baze sur proprigita [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) por administri la aro-membrojn, la fragmentan apartenon kaj la ĉef-servan ŝanĝon, sen dependo de sendependa metadatuma aro.

  Normale, unu rondira reto vojaĝo sufiĉas por konfirmi la transdonon; ĉe retaj trempolvoj aŭ nodaj defikoj, la sistemo aŭtomate konverĝas al nova stato, evitante dividitan cerbon.

- MementoHash-kohera direktado:

  Baze sur [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), fragmentoj egalmeze mapeblas al la nodoj, sen bezono de peza virtuala nodo-ring.

  Kiam nodoj aldoniĝas aŭ retiriĝas, nur la tuŝita malgranda parto de datumoj transloĝiĝas, evitante ke pligrandigo kaŭus totalan datuman transloĝadon tra la tuta aro.

## Loka dosierujo kaj rekskribo al bruta diskaro en Linux

Por evoluo kaj malpeza deplojo, rekta legado kaj skribo al lokaj dosierujoj, pretujzeble.

Produktaj Linux-aroj povas rekte preni brutan diskaron, ĉirkaŭirante la dosiersistemon por reduki aldonajn kostojn.

## Sekvanta paŝo

- [Relacia datumbaza tavolo](./db.md): lernu pri la distribuata klava-valora inĝeno konstruita super objekta stokado, la du-nivela kaŝmemoro kaj la PostgreSQL-kongrua implanto.
- [Aktivigo kaj deplojo de objekta stokado](../storage/provision.md): konfigurado de stokpoŝoj kaj aliraj ŝlosiloj.
- [Legado, skribo kaj klienta aliro](../storage/usage.md): uzi AWS CLI kaj SDK por legi kaj skribi objektojn.
- [Varma pligrandigo kaj administrado](../storage/ops.md): antaŭkontrolo, aligo de nova poŝo, peza direktado de nova datumo kaj malplenigo de malnovaj poŝoj.
- [Agorda dosierreferenco](../deploy/config.md): rigardu la plenan liston de agordoj en `obj.nt` kaj `s3.nt`.
