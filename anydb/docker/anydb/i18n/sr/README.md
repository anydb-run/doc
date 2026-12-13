# Izgradnja kontejnerskih slika za AnyDB i njihovo objavljivanje na javnom repozitorijumu

Obezbeđuje definicije višearhitekturnih kontejnerskih slika za AnyDB, konfiguracije osnovnih usluga i alate za automatizovanu kompilaciju i objavljivanje.

Slika je zasnovana na minimalističkoj dinamičkoj radnoj osnovi; smanjuje veličinu, a zadržava mogućnost dinamičkog učitavanja eksternih modula proširenja. Odmah nakon pokretanja može da se poveže sa distribuiranim ključ-vrednosnim skladištem i obezbedi usluge sa kompatibilnim protokolima.

## Opis direktorijuma

- `.dockerignore`: beležnica dozvoljenih elemenata u kontekstu izgradnje; dozvoljeni su samo rezultati unakrsne kompilacije i direktorijum sa podrazumevanim konfiguracijama
- 'Dockerfile': Definicija lagane runtime imidže za pakovanje artefakata za više arhitektura
- 'Dockerfile.source': Nezavisna definicija višefaznog građenja izvornog koda za sredstva bez krstne kompilacije
- `dist.js`: skripta zasnovana na Bun-u za višearhitekturnu kompilaciju, objavljivanje na javnom repozitorijumu i sinhronizaciju sažetog pregleda
- `conf/anydb.nt`: podrazumevani šablon konfiguracije servera koji se uključuje u sliku

## Brzo pokretanje kontejnerskog klastera

Okruženje za svakodnevno testiranje, demonstracionu orkestraciju i lokalni razvoj jednim klikom, uključujući kontrolnu konzolu, izdvojeno je u zaseban podrepozitorijum. Klonirajte taj repozitorijum za raspoređivanje da biste ga pokrenuli:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Pokrenite laki demonstracioni klaster (automatski montira ./data/pd i ./data/tikv)
mkdir -p data/pd data/tikv
docker compose up -d

# Ili koristite skriptu za razvoj i otklanjanje grešaka jednim klikom da biste pokrenuli kompletno lokalno okruženje sa ugrađenom kontrolnom konzolom
cd dev && ./up.js
```

Ako GitHub nije dostupan, možete klonirati repozitorijum preko AtomGit adrese: `https://atomgit.com/anydb/docker.git`. Više informacija o direktorijumima i opcijama potražite u [repozitorijumu za kontejnersko raspoređivanje](https://github.com/anydb-run/docker).

## Izbor imidža i strategija građenja

- Radna osnova koristi neprivilegovanu varijantu [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless); zadržava samo minimalne dinamičke biblioteke i sertifikate za rad, uklanja interpreter komandi i upravljač paketima, ali zadržava mogućnost dinamičkog učitavanja eksternih proširenja
- U fazi kompilacije uključuje se puno link-time optimizacije, jedan kompilačni unit, direktno prekidanje izuzetaka i rezanje simbola; nakon krstne kompilacije na domaćinskom sistemu dobijaju se izvršne datoteke za dve arhitekture koje se direktno ubacuju u osnovnu imidžu
- Po pitanju baze procesorskih instrukcija, desktop i server platforme zahtevaju podršku za AVX2 i AES instrukcijske sete, dok embedded i visokogustinski server platforme zahtevaju podršku za proširene enkripcijske i vektorske instrukcijske sete

## Kompilacija i objavljivanje na javnu mrežu

### Zahtevi sredstva

- Bun runtime za pokretanje skripti za objavljivanje
- Konfiguracija alatnog lanca koja određuje noćnu verziju Rust kompajlera i izvore standardne biblioteke
- Zig i wrapper builder za krstnu kompilaciju između arhitektura
- Kontejnerski engine sredstvo sa unapred završenom autentifikacijom na ciljni javni imidž repozitorijum

### Proces objavljivanja jednim klikom

Nakon ulaska u direktorijum za pakovanje slike, po potrebi možete izvršiti pregled, zvanično objavljivanje na javnom repozitorijumu, ažuriranje samo sažetog pregleda ili lokalnu proveru za jednu arhitekturu:

```bash
cd anydb/docker/anydb

# Pregled prepoznatog konteksta, naziva repozitorijuma, verzije i niza komandi koji će se izvršiti
./dist.js --dry-run

# Unakrsno kompilirajte rezultate za dve arhitekture, izradite sliku sa mešovitom listom, objavite je na javnom repozitorijumu i sinhronizujte engleski sažeti pregled
./dist.js

# Sinhronizujte samo engleski sažeti pregled repozitorijuma sa Docker Hubom, bez pokretanja kompilacije i objavljivanja slike
./dist.js --readme-only

# Lokalno građenje imidža samo za trenutnu arhitekturu za verifikaciju, bez push-a na javnu mrežu
./dist.js --no-push --platforms linux/arm64
```

Objašnjenje čestih opcija skripti:

- '--image': Prepisivanje naziva ciljnog imidž repozitorijuma; ako nije naveden, prioritet ima environment promenljiva ili default repozitorijum trenutno logovanog nalogu
- '--tag': Dodavanje označene imidž oznake za objavljivanje; podrazumevano se istovremeno objavljuju verzionarska oznaka, oznaka verzije sa commit sažetkom i default najnovija oznaka
- '--platforms': Prepisivanje liste ciljnih build platformi; podrazumevano obuhvata uobičajene arhitekture procesora za personalne računare i cloud hostove
- '--glibc': Prepisivanje sufiksa minimalno kompatibilne verzije target biblioteke
- '--context': Eksplicitno nalaže naziv kontejnerskog engine konteksta; ako nije naveden, automatski se detektuju aktivni nodovi jedan po jedan
- '--builder': Prepisivanje naziva višearhitekturnog build instance-a
- '--skip-build': Preskakanje koraka kompajliranja; direktno se koriste već postojeći release artefakti iz lokalnog ciljnog direktorijuma za ponovno pakovanje
- '--no-push': Isključivanje javnog push-a; kod jednoplatformskog građenja direktno se ubacuje u lokalnu imidž biblioteku
- `--readme`: eksplicitno određuje putanju do dokumentacije koja će se koristiti za ažuriranje sažetog pregleda repozitorijuma na Docker Hubu (podrazumevano se prvenstveno koristi dokumentacija u korenu repozitorijuma za raspoređivanje; kada se prekorači limit, koristi se ugrađeni izvor dokumentacije isključivo na engleskom)
- `--readme-only`: sinhronizuje i ažurira samo sažeti pregled repozitorijuma na Docker Hubu, preskačući kompilaciju i objavljivanje slike
- `--no-readme`: nakon objavljivanja slike preskače sinhronizaciju sažetog pregleda repozitorijuma na Docker Hubu
- '--dry-run': Isključivo štampanje rezultata parsinga i plana komandi, bez pokretanja stvarne kompilacije ili push-a imidža

### Nezavisno višefazno građenje izvornog koda

U okruženjima za kontinuiranu integraciju u kojima unakrsni kompilatori nisu unapred instalirani, u korenu glavnog radnog prostora koda možete pokrenuti standardni opis u više faza da biste završili pakovanje i objavljivanje:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
