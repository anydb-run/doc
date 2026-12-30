# Qatê anbara qewî

Qatê anbara qewî bingeha domdarbûna hemû pergalê ye; sênavekirina noderên hember-hember bikêr tîne, bêyî xizmetên derveyî konsensûsê dide ava kirin, dadeyan li ser bingeha kodên jêbirina rûxarekî û berhevkirina şefaf a qatî hildigire, û mezinbûna germ a online bê rawestana xizmetê piştgirî dike.

## Lihevhatin bi protokola S3

- Rêzên bingehîn ji destpêkê ve amade ne:

  Bi der ve bi awayekî bingehîn bi protokola S3 re lihevhatî ye; îmtihana îmzayê, barkirina perçeyî, kontrola versiyonan, şîfrekirina aliyê xizmetkêr, polîsên dîtinê, veavakirina deriyên navberî û paqijkirina xwebixwe ya dem-ji-derketinê piştgirî dike.

  Karmendên S3 û amûrên zimanên heyî bê guhertin rasterast veqetiyan dikin.

- Bêhendin a yekgirtî ya qewîyên mezin û biçûk:

  Qewîyên biçûk berî nivîsînê bi xwebixwe têne pakûkirin û hevkirin, ji bo ku îndeksa ji bo gelek pelên biçûk neyêtek nekeve; qewîyên mezin xwîn û nivîsîna herimkî bikêr tînin, ne hemû pel di bîra domdar de tên tomarkirin.

  Perçeyên anbarê û daneyên meta yên qewî qatê key-value ya belavbûyî ji nû ve bikêr tînin; bloka daneyên rastîn rasterast li qatê anbara qewî dikevin.

## Berhevkirina bi kodên jêbirina rûxarekî

- Veavakirina elastîk li gorî mezinahiyê grûpê:

  Kodên jêbirina rûxarekî daneyekê dike `K` bloka daneyê, paşê `M` bloka verîfîkasyona hesab dike; bi giştî `K+M` perçeyên belavbûyî li noderên an qurelên cuda tên hildan.

  Bêyî ku çûnû li ser bloka daneyê an bloka verîfîkasyone be, heke bi heman demê ne zêdetir ji `M` perçeyan bin, bi her `K` perçeyên mayî daneyên eslî bi awayekî tevahî tên hesabkirin.

  Mînak, `2+1` bi giştî 3 perçeyî ne; perçeyekî çûnû bibê, 2 perçeyên mayî kûfîkirinê dikin. `4+2` bi giştî 6 perçeyî ne; 2 perçeyên çûnû bi heman demê jî bi tevahî tên kûfîkirin.

  Rêçikê tena bi awayekî bingehîn rasterast dinivîse (`1+0`), sifir zêdeyî tune.

  Çiqas noderên grûpê zêdetir bin, bloka verîfîkasyonê ji bloka daneyên zêdetir re tên parvekirin; lêçûna anbara karbidest a yekeyî kêmtir dibe.

  Grûpa biçûk a 3 noderan dikare `2+1` ve bi hev bixe; tenê 1.5 caran cih hewce dike, li hember sê nusaxweş 50% qurelê hêj dike. Ji 6 qurelan zêdetir dikare `4+2` ve bi hev bixe; di heman 1.5 caran cih de dikare bi heman demê 2 qurelên xerab tolerans bike. Ji 10 qurelan zêdetir grûpa mezin dikare `8+2` an `16+4` ve bi hev bixe; tenê 1.25 caran cih hewce dike, li hember sê nusaxweş 58% û zêdetir qurelê hêj dike.

- Derbasîbûna qurela hêdî û xwîna parallel:

  Pergal bi dema rastê rewşa afûrîna her qurelê dişopirîne; gava qurela hêdî an xerab dît, bi xwebixwe wê derbasî dike.

  Dema xwînê de gelek qurel bi hev re perçeyan kişin; heke `K` perçeyan kom bibin, daneyên tevahî di awayekî bilez de tên gihandin; qurela hêdî ya tenê bersiva giştî hêdî nake.

- Xweşxwestina paşî û derdanê rê bi xwebixwe:

  Paşî bi navberên domdar kontrolê dike û perçeyên daneyên çûnû an winda dike.

  Gava xwîn û nivîsîna giran di nav xetê de bê dîtin, karê xweşxwestinê bi xwebixwe lezê kêm dike û rê dide; şerê babetê naxwarîne.

## Pêxweşkirina şefaf a qatî

- Pêxweşkirina li gorî astê germ û sar:

  Qata jêrîn `mzstd` (Zstandard) û LZ4 yên bi Rustê pak hatine çêkirin tevlî dike.

  Daneyên germ bi pêxweşkirina lezgirtî re demê gihandinê diparêzin; daneyên nerm û sar `mzstd` ya bi rêjeya bilind bikêr tînin û destpêka destê hevkariyî piştgirî dikin. Li ser dadeyên gelek wekî tomarkirên banga daneyê, JSON, rojname û nivîsar, bi gelemperî 50% heta 75% cihê zêdetir hêj dike.

- Derbasîbûna xwebixwe ya dadeyan ne-pêxweşbar:

  Bi xwebixwe forma JPEG, PNG, WebP, MP4, GZIP yên berê hatine pêxweşkirin û dadeyên şîfr-entropiya bilind naskirî; heke neyê pêxweşkirin, rasterast wekî e wê li ser qurelê dikeve, CPUê zelande nake; heke faîdeya pêxweşkirinê pir kêm be, bi xwebixwe ji bingehê ve tê hildan.

- Kêmkirina lêçûnê bi awayekî komî:

  Kodên jêbirina rûxarekî bi pêxweşkirina şefaf re, li hember plana klasîk a sê nusaxweş ya bê pêxweşkirin, cihê qurelê ji bo nivîsar û dadeyên pîvandî bi gelemperî digihîje çaryekê heta heştineyek berê.

## Mezinbûna germ a online û paşvekêşana nerm

- Nûvekirina online ya komê nû (mînak ji `2+1` ber bi `8+2` ve):

  `K+M` ya komên anbarê yên heyî li ser qurelê qeşandî ye; mezinbûn hewcedariya tunekirina qurelên kevn û hevbirîna nû ya daneyan nake.

  Piştî ku grûp ji pîvaleke biçûk mezin bibe, tenê makîneyên nû bi rêjeya fireh a cih-kêmkir (mînak `8+2`) de komê nû bên dan; pergalê piştî kontrola pêşîn a hemû noderên nû yên online, hejmara qurelên bi hev re û adresên bê nakokî wekî operasyona atomîk dike; di hemû pêvajoyê de xizmetê rawestandî nabe.

  Her noder paşî bi domdarî guh dide guhertinên topolojiya grûpê; dema noderên nû tên zêdekirin an jêbirin an guhertina adresê, girêdanê bi awayekî germ nûjen dike; bûyerdana xizmetê hewce nabe.

- Veburîna dadeyên nû li gorî giraniyê:

  Giraniya nivîsînê ya her komê bi awayekî serbixwe tên veguherandin. Piştî komê nû were çalakirin, giraniyê bilind bikin; dadeyên nû bi xwebixwe ber bi komê nû yê cih-kêmkir ve diçin, dadeyên kevn li komê xwe dimînin û xwîn wekî berê diçe.

- Valakirina bi leza sînorî û emerîtîkaya bingehîn a komê kevn:

  Dema ku komê kevn ê `2+1` an makîneyên kevn emîrî karibin, giraniya komê kevnê bike 0 û bigihîje rewşa valakirinê.

  Paşî bi leza sînorî dadeyên kevn dike komê nû; piştgirîya dewama li qatê jêgirtinê û kontrolkirina nêrîşkê dike, piştî veguherandina îndeksê dadeyên kevn tên tune kirin. Dema nivîsîna parallel heye bi xwebixwe derbasî dibe; piştî valabûnê dikare komê kevnê bi ewlehiyê emîrî bike an makîneyên kevn vegerîne.

## Protokola konsensûsê û rêwîhatina yekgirtî

- Konsensûsa şahîdanê ya QuePaxa:

  Li ser bingeha [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) yê xwe hatî çêkirin, endamên grûpê, têkiliya perçeyan û veguherîna sereke-yedekê birêve dike; bi grûpa daneyên meta ya serbixwe ve girêdayî nabe.

  Di rewşa normal de, yek rêwîya torê carî têkiliyê piştrast dike; dema baskîlîna torê an xerabûna noderê çêdibe, bi xwebixwe veguherîn û komdîbûnê dike; ji du-serî dûr dikeve.

- Rêwîhatina yekgirtî ya MementoHash:

  Li ser bingeha [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), perçeyan bi awayekî wekhev li noderên cuda dike; hewcedariya birêvebirina gogika noderên vîrûel ên giran nake.

  Dema noder nû tên zêdekirin an tên paşvekêşan, tenê wî beşa biçûk a daneyan ku bandorê lê hatiye têkildar dike; ji mezinbûna ku koça mezin a daneyan di hemû torê de bide destpêkirinê dûr dikeve.

## Peyveya cihê xweyî û nivîsîna rasterast li ser qurelê xaw a Linux

Dîsînavbûn û danîna sivik rasterast li ser peyveya cihê xweyî dixwîne û dinivîse; ji destpêkê ve amade ye.

Grûpa çalak a Linux dikare rasterast qurelên xaw bigire; pergala pelan derbasî bibe û lêçûna zêde kêm bike.

## Gava paşîn

- [Qatê banga daneyên têkilîyê](./db.md): Fêrbûna motorê key-value ya belavbûyî yê li ser anbara qewî ve hatiye avakirin, du astên keşê û veguhastina lihevhatî ya PostgreSQLê.
- [Çêkirin û danîna anbara qewî](../storage/provision.md): Veavakirina komên anbarê û kîlîtkanên dîtinê.
- [Xwîn, nivîsîn û veqetandina karmend](../storage/usage.md): Bikaranîna AWS CLI û SDK ji bo xwîn û nivîsîna qewîyan.
- [Mezinbûna online û birêvebirin](../storage/ops.md): Kontrola pêşîn, girandina komê nû, veburîna bi giraniyê û valakirina komê kevn.
- [Referansê pelên veavakirinê](../deploy/config.md): Dîtina agahdariya tevahî ya vebijêrkên veavakirinê yên `obj.nt` û `s3.nt`.
