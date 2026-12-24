# Talaan ng Organisasyon ng AnyDB

Ang organisasyon ay makini sa iba't ibang engine. Ang sistema ng direktoryo ay nagmamapping ng mga patas na pinagmulan at mga numero ng binding sa loob ng bawat pinagmulan tungo sa numero ng organisasyon. Maaaring gamitin ng iba't ibang pinagmulan ang parehong numero ng binding. Ang mga sistema ng negosyo ay nananatili ng sariling mga miyembro, proyekto, at ugnayan sa babayaran.

## Katayuan ng Organisasyon

Ang `TiKvOrgStore::set_org_suspended` ay inuupdate lamang ang pangunahing tala ng organisasyon. Ang pagsusulat, pagbibigay-daan sa koneksyon, pagkakabit ng user, at pagbukas ng database ay ginagamit muli ang `OrgMeta::check_engine` — umaunang sinusuri ang availability ng organisasyon bago ang karapatan ng engine. Sa pag-restore ng organisasyon, pinapanatili ang mga indibidwal na pinagbabawal na engine at login. Ang pag-uulit ng paglikha ng organisasyon ay hindi nag-a-reset ng katayuan.

Ang pagpapa-pause ng isang organisasyon ay isang tala lamang ang isinulat; ang paulit-ulit na pagtatakda ay hindi isinaisulat. Matapos tignan ng worker ang pangyayaring pause, pinuputol ang lumang koneksyon ayon sa numero ng organisasyon at sa timestamp ng unang pagbibigay-daan. Kapag nabangon ang naka-dormant na koneksyon, ginagamit pa rin ang timestamp na iyon. Ang pagpapa-pause at pag-restore ayhiwalay na pinoproseso kahit nasa iisang batch ng abiso; ang isinabog na abisong pause ay hindi dapat magputol ng koneksyon na na-aksahan muli matapos ang pag-restore. Walang kailangan ang karaniwang query na bumalik sa direktoryo ng organisasyon para dito.

Nang bumalik ang admin command, na-submit na ang katayuan ng organisasyon. Ang pagputol ng koneksyon sa pagitan ng mga node ay nasa abot pa rin ng abiso. Ang mga policy at account ng pamumusan sa independent deployment ay kailangang magsiwalang mabawi.

## Paglikha ng Database

Ang `TiKvOrgStore::create_db` ay dinededupe ayon sa pinagmulan, organisasyon, namespace, at ticket number. Ang display name ay unikado ayon sa organisasyon, space, at engine. Ang engine ay nag-i-install ng mga resource nang idempotent sa pamamagitan ng `DbEngine`, at ang sistema ng direktoryo ang huling nagre-release ng mga dedikadong user at login. Matapos ang disconnection, ginagamit muli ang magkakaparehong parameter at checksum. Ang replay ay hindi nagre-reset ng password ni nagre-restore ng na-withdraw na permiso.

Ang physical database name at default login name ay gumagamit ng `db_<numero ng database>`. Ang logical database number ng Valkey ay nakakaapekto lamang sa saklaw ng key ng database na iyon; ang paglipat ng logical database ay hindi nagbabago sa organisasyon, numero ng database, o billing user. Ang karaniwang query ng negosyo ay hindi nagre-resolve ng resource ayon sa display name.

## Pagkakabit ng Isang User sa Dalawang Login

Ang admin program ay una nang nag-a-authenticate, pinagtibay na ang dalawang login ay naka-attach sa kasalukuyang organisasyon. Ang halimbawa sa ibaba ay nagsasama ng Valkey login sa umiiral na PostgreSQL login bago buksan ang koneksyon. Ang buong halimbawa ay makikita sa `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Kapag nakapas ang `None`, ang hindi naka-bind na login ay makakakuha ng bagong user number. Kapag nakapas ang source login, dapat naka-bind na ang source. Dapat payagan ang dalawang login. Ang paulit-ulit na binding ay binabalik ang orihinal na numero, at ang pagbabago ng kabit sa ibang user ay mag-fail.
- Ipasa ang organization number at `owner.get()` sa management library. Bati lamang ang role number sa loob ng engine; ang pagkakatulad ng pangalan o numero ay hindi sapat na pagpapatunayan na parehong user ang mga ito. Kung hindi pa naka-bind ang lumang login, gamitin lamang ang default group.
- Ang `TiKvOrgStore::bind_user` ay nagbabalik ng user number at opsyonal na commit timestamp. Kung may pagkakasulat, kailangang i-invalidate ang login cache. Kapag ginagawa ang operasyon sa `EngineCtx::bind_user` ng PostgreSQL host, iniaabot ang abiso sa naka-register na login cache. Kailangang mag-re-authenticate ang logged-in session upang makakuha ng bagong identity.
- Ang user number ay nakasama sa login record at itinataglay sa TiKV. Sa kasalukuyang yugto, ang pagbabind ay nangangailangan ng pagtawag sa Rust interface. Ang policy at usage ay ma-access gamit ang `hivk` o `valkey-cli`.
