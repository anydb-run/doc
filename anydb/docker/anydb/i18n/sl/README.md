# Gradnja kontejnerskih slik AnyDB in objava v javnem repozitoriju

Ponuja definicije večarhitekturnih kontejnerskih slik za AnyDB, konfiguracije osnovnih storitev ter orodja za avtomatizirano kompilacijo in pošiljanje.

Slika temelji na minimalistični osnovi z dinamičnim izvajalnim okoljem; zmanjša prostornino, vendar ohranja možnost dinamičnega nalaganja zunanjih razširitvenih modulov. Takoj po zagonu se lahko poveže z razpršenim ključno-vrednostnim shrambnim klasterjem in zagotavlja storitve z združljivimi protokoli.

## Opis imenikov

- `.dockerignore`: beleznik gradbenega konteksta, ki omogoča le izdelke prečne kompilacije in privzete imenike konfiguracije
- `Dockerfile`: opredelitev lahke izvajalne podobe za pakiranje večarhitekturnih izdelkov
- `Dockerfile.source`: opredelitev neodvisne večfazne gradnje izvorne kode za okolja brez prečne kompilacije
- `dist.js`: skript za večarhitekturno kompilacijo, pošiljanje v javni repozitorij in sinhronizacijo pojasnilne strani na osnovi Bena
- `conf/anydb.nt`: privzeta predloga konfiguracije strežnika, vključena v sliko

## Hitri zagon kontejnerskega klasterja

Repozitorij za poskrbovanje je odgovoren za gradnjo in objavo slik PD in TiKV. Slika AnyDB vsebuje le lastni strežniški in odjemalski del ter privzete nastavitve. Z kloniranjem repozitorija za poskrbovanje lahko zaženete klaster.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Zaženi najpreprostejši demo klaster (podatki se shranijo v ./data/pd in ./data/tikv)
./up.js

# Ali pa zaženi lokalno razvojno okolje z enim klikom, ki vsebuje konzole pgAdmin in phpMyAdmin brez gesla (samodejno prilagojeno sistemskemu jeziku)
./dev.js
```

Če dostopa do GitHuba ni mogoče, lahko namesto tega klonirate z naslovom AtomGit: `https://atomgit.com/anydb/docker.git`. Več informacij o imenikih in možnostih najdete v [repozitoriju za razporeditev kontejnerjev](https://github.com/anydb-run/docker).

## Izbira podobe in strategija gradnje

- Izvajalna osnova uporablja neprivilegirano različico [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), ki ohranja le najmanjši nabor dinamičnih knjižnic in certifikatov, odstrani interpretator ukazov ter upravitelja paketov, vendar ohranja možnost dinamičnega nalaganja zunanjih razširitvenih modulov
- Med kompilacijo se vključijo popolna optimizacija med povezovanjem, ena sama enota kompilacije, strategija neposredne prekinitve izjem in obrezovanje simbolov. Ko so na gostitelju s prečno kompilacijo izdelani izvedljivi datoteki za dve arhitekturi, se neposredno vključita v osnovno podobo.
- Kar zadeva osnovne nabori navodil procesorja, namizne in strežniške platforme morajo podpirati nabori navodil AVX2 in AES, medtem ko morajo vgrajene platforme in strežniki z visoko gostoto podpirati razširjene šifrirne ter vektorske nabori navodil.

## Kompilacija in objava na javnem spletu

### Zahteve okolja

- Izvajalno okolje Bun, potrebno za zagon skripte za objavo
- Konfiguracija orodij z določeno različico nočne različice prevajalnika Rust in sestavnimi deli izvorne kode standardne knjižnice
- Zig in gradbeni ovitek za večarhitekturno prečno kompilacijo
- Okolje kontejnerskega mehanika, v katerem je bila predhodno opravljena avtentikacija in prijava v ciljno javno skladišče podob

### Postopek objave z enim ukazom

Po vstopu v imenik za izdelavo slike lahko po potrebi izvedete predogled, uradno pošiljanje v javni repozitorij, samo posodobitev pojasnilne strani ali lokalno preverjanje za eno arhitekturo:

```bash
cd anydb/docker/anydb

# Predogled prepoznanega konteksta, imena skladišča, različice in zaporedja ukazov, ki jih bo treba izvesti
./dist.js --dry-run

# Prečna kompilacija izdelkov za dve arhitekturi, izdelava slike s kombiniranim seznamom, pošiljanje v javni repozitorij in sinhronizacija angleške pojasnilne strani
./dist.js

# Sinhronizacija samo angleške pojasnilne strani repozitorija z Docker Hubom, brez sprožitve kompilacije in pošiljanja slike
./dist.js --readme-only

# Lokalna gradnja podobe samo za trenutno arhitekturo zaradi preverjanja, brez pošiljanja na javni splet
./dist.js --no-push --platforms linux/arm64
```

Pojasnila običajnih možnosti skripte:

- `--image`: nadomesti ime ciljnega skladišča podobe; če ni podano, se najprej prebere spremenljivka okolja ali privzeto skladišče trenutno prijavljenega uporabnika
- `--tag`: doda določeno oznako za objavo podobe; privzeto se objavijo oznaka različice, oznaka različice s povzetkom oddaje in privzeta oznaka najnovejše različice
- `--platforms`: nadomesti seznam ciljnih platform za gradnjo; privzeto so vključene običajne arhitekture procesorjev za osebne računalnike in strežnike v oblaku
- `--glibc`: nadomesti najnižjo različico ciljne osnovne knjižnice, ki jo je treba podpirati
- `--context`: eksplicitno določi ime konteksta kontejnerskega mehanika; če ni podano, se samodejno preverijo vsa živa vozlišča
- `--builder`: nadomesti ime primernika za večarhitekturno gradnjo
- `--skip-build`: preskoči korak gradnje prevajalnika in ponovno zapakira že obstoječe objavljene izdelke v lokalnem ciljnem imeniku
- `--no-push`: onemogoči pošiljanje na javni splet; pri gradnji za eno platformo se podoba neposredno shrani v lokalno knjižnico podob
- `--readme`: izrecno določi pot do dokumentacije, ki se uporabi za posodobitev pojasnilne strani repozitorija Docker Hub (privzeto ima prednost dokumentacija v korenu razporeditvenega repozitorija, ob prekoračitvi roka pa se uporabi vgrajena izvirna dokumentacija izključno v angleščini)
- `--readme-only`: sinhronizira in posodobi samo pojasnilno stran repozitorija Docker Hub ter preskoči kompilacijo in pošiljanje slike
- `--no-readme`: po pošiljanju slike preskoči sinhronizacijo pojasnilne strani repozitorija Docker Hub
- `--dry-run`: prikaže le razčlenjene rezultate in načrt ukazov, ne da bi sprožila dejansko kompilacijo ali pošiljanje podobe

### Neodvisna večfazna gradnja iz izvorne kode

V okoljih za neprekinjeno integracijo, v katerih prečni prevajalci niso vnaprej nameščeni, lahko v korenu glavnega delovnega prostora kode izvedete standardni večfazni opisnik za izdelavo in pošiljanje slike:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
