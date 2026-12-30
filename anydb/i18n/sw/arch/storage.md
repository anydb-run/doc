# Tabaka ya Uhifadhi wa Vitu

Tabaka ya uhifadhi wa vitu ndiyo msingi wa kudumu wa mfumo mzima, inatumia muundo wa nodi sawasawa, inaweza kujenga makubaliani bila kutegemea huduma za nje, huhifadhi data kwa kutumia kodimu ya kurekebisha na mgandamizaji wa wazi wa viwango, na inaruhusu kupanda kwa mtanda bila kusitisha huduma.

## Kutulia na Protokoli ya S3

- Kioleso cha kawaida kinakaribisha mara moja:

  Nje inatulia asili na protokoli ya S3, inaruhusu utambuzi kwa mii, upakiaji kwa sehemu, usimamizi wa toleo, usiri wa upandaji, mizinga ya kufikia, mipangilio ya kuzidi mpaka na usafishaji wa kimwamba wa muda wa maisha.

  Wateja na zana za S3 za lugha mbalimbali zilizopo sasa zinaweza kuunganishwa moja kwa moja bila marekebisho yoyote.

- Uboreshaji wa pamoja wa vitu vidogo na vikubwa:

  Vitu vidogo vinapakiwa na kuchanganywa kiotomatiki kabla ya kuandikwa, ili kuepuka faili nyingi vidogo kuvunja index; vitu vikubwa hutumia uandikaji na kusoma la mtiririko, haitoshi faili nzima kwenye kumbukumbu ya mtandao.

  Kikapu cha uhifadhi na metadata ya vitu zinarejea kutumia tabaka la distributed key-value, sehemu halisi za data zinaandikwa moja kwa moja kwenye tabaka ya uhifadhi wa vitu.

## Uhifadhi wa Kodimu ya Kurekebisha

- Mpangilio kwa ukuu wa clkio kwa urahisi:

  Kodimu ya kurekebisha inagawanya data moja kuwa sehemu `K` za data, kisha inahesabu sehemu `M` za uhakiki, jumla ya sehemu `K+M`, zinasambazwa na kuhifadhiwa kwenye nodi tofauti au diski mbalimbali.

  Ikiwa zinazoharibika ni sehemu za data au sehemu za uhakiki, iwapo zinaharibika sawasawa hazipitii `M`, sehemu zoyote `K` zilizobaki zinatosha kukokotoa upya data ya asili kikamilifu.

  Mfano `2+1` jumla ni sehemu 3, ikiharibika 1 yoyote, zilizobaki 2 zinatosha kurejesha; `4+2` jumla ni sehemu 6, ikiharibika sawasawa 2 zoyote bado zinakurejesha kikamilifu.

  Kompyuta moja kwa sasa inaitoa `1+0`, hakuna zaidi.

  Nodi nyingi zaidi kwenye clkio, sehemu za uhakiki zinaweza kusambazwa kwenye sehemu nyingi zaidi za data, gharama ya kimwamba ya uhifadhi inapungua zaidi.

  Clkia dogo ya nodi 3 inaweza kupanga `2+1`, inahitaji nafasi mara 1.5 pekee, inataja 50% diski kuliko mifano mitatu; diski 6 na zaidi zinaweza kupanga `4+2`, kwa nafasi sawa ya mara 1.5 inaweza kupita athari ya diski mbili wakati mmoja; clkio kubwa yenye diski 10 na zaidi inaweza kupanga `8+2` au `16+4`, inahitaji nafasi mara 1.25 pekee, inataja 58% na zaidi diski kuliko mifano mitatu.

- Kupuuza diski tete na kusoma kwa pamoja:

  Mfumo unafuatilia hali ya afya ya kila diski kwa wakati halisi, unakutana na diski tete au yenye tatizo unapuuza kiotomatiki.

  Wakati wa kusoma, diski nyingi huhamisha kwa pamoja, ikikamilisha sehemu `K` zinajikusanya kama data kamili mara moja, diski tete moja haizui matokeo ya jumla.

- Uzalishaji wa ndani na kupigwa nafasi kwa kiotomatiki:

  Kwenye nyuma, inakagua na kurekebisha sehemu za data zilizoharibika au zilizokwisha kwa muda fulani.

  Ikiwa inagepukwa kuandika na kusoma kwa wingi mtanda, kazi ya uzalishaji inapunguza kasi na kupigwa nafasi, haidhani bandwidth ya biashara.

## Mgandamizaji wa Wazi wa Viwango

- Mgandamizaji wa daraja la joto na baridi:

  Tabaka la chini limechanganya `mzstd` (Zstandard) na LZ4 zilizojengwa kwa Rust safi.

  Data ya joto inatumia mgandamizaji wa kasi ili kulinda latency, data ya joto na baridi inatumia uwiano wa mgandamizaji juu wa `mzstd` na kuunga dikisheni; kwa data ya kawaida kama rekodi za hifadhi, JSON, logi na maandishi, kwa kawaida bado inaweza kufuta 50% hadi 75% ya nafasi.

- Kupuuza kiotomatiki data ambayo haiwezi kugandamizwa:

  Inatambua kiotomatiki JPEG, PNG, WebP, MP4, GZIP na mifumo mingine iliyo na mgandamizaji uliofanyika tayari pamoja na data za usiri za entropy juu, ikiwa hazigandamiki zinahifadhiwa kwa asili kwenye diski, haitoshi CPU; ikiwa faida ya mgandamizaji ni ndogo sana pia zinahifadhiwa kwa asili.

- Kupunguza gharama kwa pamoja:

  Kodimu ya kurekebisha ikishirikiana na mgandamizaji wa wazi, ikilinganishwa na mbinu za mifano mitatu isiyo na mgandamizaji, matumizi ya diski kwa data ya maandishi na ya muundo kwa kawaida yanaweza kushuka hadi robo hadi nusu nne ya awali.

## Kupanda kwa Mtanda na Kutoka kwa Utulivu

- Upandaji wa mtanda wa kikapu kipya (kama `2+1` kwenda `8+2`):

  `K+M` ya kikapu cha uhifadhi kilichopo imethibitishwa kwenye diski, kupanda halihitaji kuondoa diski za zamani na kukokotoa upya data.

  Clkia ikipanda kutoka kipimo dogo, kwa daima kuchanganya mashine mpya kwa uwiano wa nafasi ya chini zaidi (kama `8+2`) kama kikapu kipya, mfumo unakadhirisha nodi zote mpya ziko mtanda, idadi ya diski inalingana na hakuna migongano ya anwani kisha inaweza kuingia kwa atomiki, wakati wote bila kusitisha huduma.

  Kila nodi kwenye nyuma inasikiliza kwa endelea mabadiliko ya topolojia ya clkio, nodi zinapoongezwa, kutozwa au kubadilisha anwani zinajengelelewa upya kwa haraka bila kuhitaji kuanzisha upya huduma.

- Kuongoza data mpya kwa uzito:

  Kila kikapu linaweza kubadilishwa kwa uzito wa kuandika kwa kazi. Kikapu kipya likiingia, ongeza uzito, data mpya itaenda kiotomatiki kikapu kipya kinachofaa nafasi zaidi, data ya zamani inabaki kikapu cha awali na kusomwa kawaida.

- Kupunguza kasi na kuondoa salama kikapu cha zamani:

  Kukusanya kikapu cha zamani `2+1` au kutoa mashine za zamani, weka uzito wa kikapu cha zamani kuwa 0 kuingia hali ya kuponya.

  Kwenye nyuma itapunguza kasi kwa kuhamishia data ya zamani kikapu kipya, inaruhusu kuendeleza sehemu na kuhakiki mawazo, kubadilisha index kisha kufuta data ya zamani; ikiwa inakutana na kuandika kwa pamoja inayapa nafasi, ikiondoka inaweza kuondoa salama kikapu cha zamani au kurejesha mashine za zamani.

## Mkataba wa Makubaliani na Mfereji wa Uthabiti

- Makubaliani ya QuePaxa:

  Kwa kutumia [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) iliyotengenezwa na mifumo yenyewe, inasimamia wanachama wa clkio, ukuu wa sehemu na kubadilishana mkuu na msukumo, haitegemi clkio ya metadata ya kujitenga.

  Hali halisi mzunguko mmoja wa mtandao unatosha kuthibitisha tuma; wakati wa harakati za mtandao au tatizo la nodi inabadilika kiotomatiki ili kuokoa mgongano, kuepuka kupata ulinzi.

- Mfereji wa Uthabiti wa MementoHash:

  Kwa kutumia [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) inasambaza sehemu kwa usawa kwenye nodi zote, haihitaji kubeba mzunguko wa nodi shaba.

  Nodi mpya au nodi inayotoka inahamisha sehemu ndogo tu ya data iliyothiriwa, kuepuka kupanda kusababisha kuhamia data kubwa kwenye mtandao mzima.

## Sanuku ya Ndani na Kuandika Moja kwa Moja kwenye Diski Asili ya Linux

Kustawi na kusanisi kwa uwepo vinaweza kuandika na kusoma sanuku ya ndani, vinakaribisha mara moja.

Clkia ya uzalishaji ya Linux inaweza kuchukua diski asili moja kwa moja, ikikabili na mfumo wa faili kupunguza gharama za ziada.

## Hatua Ifuatayo

- [Tabaka ya Hifadhi ya Uhusiano](./db.md): Tafadhali habari juu ya injini ya distributed key-value iliyojengwa juu ya uhifadhi wa vitu, mahifadhi ya viwango viwili na utendaji wa kutulia na PostgreSQL.
- [Uhifadhi wa Vitu na Usanisi](../storage/provision.md): Weka kikapu cha uhifadhi na mvidhi ya kufikia.
- [Kuandika na Kufikia kwa Wateja](../storage/usage.md): Tumia AWS CLI na SDK kuandika na kusoma vitu.
- [Kupanda kwa Mtanda na Utaratibu](../storage/ops.md): Kadhirisha, weka kikapu kipya, ongoza kwa uzito na ponya kikapu cha zamani.
- [Mwongozo wa Fichri za Usanisi](../deploy/config.md): Angalia maelezo kamili ya vitu vya usanisi vya `obj.nt` na `s3.nt`.
