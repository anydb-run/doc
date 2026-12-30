# Barikiriya germ û şandina ber gelek xalan

Piştî qeydkirin an nûjenkirina sertîfîkayê, AnyDB bi xwe sertîfîkayê ber xizmetên navxweyî û nodeyên perî yên derve belav dike; kopyakirina destan a koda xweyî an restartkirina pêvajoyên serhêl hewce nabe.

## Girêdana bê-restart bi xizmeta e-nameyê re

Xizmeta e-nameya AnyDB (`465` TLS-a nizm û `587` STARTTLS-a zelal) rasterast ji tabloya sîstemê `anydb.tls_cert_store` sertîfîka û koda xweyî ya bi şifre hêşandî dixwîne:

- Piştî pêvajoya xwecî qeydkirin an nûjenkirina sertîfîkayê temam dike, sertîfîka herî nû dibe nav `anydb.tls_cert_store`.
- Piştî xizmeta e-nameyê nûjenkirina versiyona sertîfîkayê dibîne, bi xwe barikiriya germ pêk tîne; girêdanên serhêl hewce nabin qut bibin, restartkirina pêvajoyê jî hewce nabe.
- Heke sertîfîka bi dest an bi pîpelîna derve were nivîsîn, înterfeya portê îdarê `POST /api/v1/tls-cert/upsert` jî dikare were bixwe (versiyonên paşê fonksiyona SQL-a şifredar jî wekhevê dê peyda bikin, ji bo zêdetir xemlîna [Dabeşkirina rûyê kontrolê û tokekan](../deploy/control.md)).

## Girêdana CDN-a rojavanî û şandina TCP

- Girêdana CDN: Dema nûbûn an nûvekirina sertîfîkê, trigere ji bo hemû girêdanên CDN ên çalak karê nifşa nû çêdike; piştgiriya hevsengkirina otomatîk a sertîfîkê û paşdekirina rojana sertîfîkên qedimayî yên cloud ji bo Alibaba Cloud CDN / ESA, Cloudflare SaaS û Tencent Cloud EdgeOne dike.
- Şandina TCP: Destûnê dide sertîfîkê biserkeve ser xalên armancê yên derve yên ceribandin; dema armancê çalak bûn an nûvekirina sertîfîkê, bi trigere `anydb.invoke('/cert/push')` otomatîk pêvajoya şandinê rûdike.

## Alert û Çareserkirina Pirsgirêkan

- Piştî hewldana dubare ya karên dayîn, şandin an paşdekirina rojane dawî biya, di `ops.err_log` de tên nivîsandin û bi trigere `anydb.invoke('/cert/alert')` fonksiyona alertê rûdike da rabûnê bişîne.
- Heke fonksiyon demjimêrî neyê dîtin, karê scan-a demkî ya qeydkirî `cert-scan` piştî vegerîna fonksiyonê, otomatîk karên çavdêrî yên mayî digire serê xwe.
- Qeydên têkçûnê an tepişîna qirikê yên têkildar bi şandina xwe ya trigereyê, bi [Fonksiyonên Xwestina Trigereyê](../fn/trigger.md) dikarin `anydb.trigger_error` kontrol bikin.

## Gava Paşîn

- [Çalakkirin û Dayîn](./provision.md): Gava dayîna tabloya rewşa sertîfîkê, trigere û karên demkî vegerîn.
- [Çalakkirina E-postayê û Ceribandina Navê Navber](../mail/provision.md): Sertîfîka navê navberê ya ku otomatîk amade bûye bikar bînin da ku şandina û wergirtina e-postaya parastî çalak bikin.
