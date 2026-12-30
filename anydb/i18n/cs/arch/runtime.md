# Vykonačné prostředí funkcí a rozšíř

Nad základem tvoreným objektovým úložištěm a relační databází integruje AnyDB v rámci stejného procesu serverless funkční runtime, distribuované plánované úlohy i komunikační a doménovou infrastrukturu běžně používanou v backendu webů.

## Vrstva serverless funkčního runtime

Integruje open-source engine Cloudflare [workerd](https://github.com/cloudflare/workerd) jako serverless funkční runtime; podporuje přímé spouštění kódu JavaScript a WebAssembly, takže agenti i vývojáři mohou business logiku nasadit přímo vedle dat.

- Direct in-process access to databases, object storage and mail:

  Funkce běží v rámci jednotného servisního rámu AnyDB a prostřednictvím vestavěných vazí přímo přistupují k databázím organizace (jen čtení nebo čtení a zápis), bucketům objektového úložiště i k odesílání e-mailů.

  Obchodní kód již nemusí skládat externí spojovací řetězce ani množinu klíčů rozhraní třetích stran, a zároveň se eliminuje zbytečné zpoždění přes vnější síťovou bránu.

  Současně nabízí správu šifrovacích klíčů, standardní požadavky `fetch` i řízení politik outgoing sítě.

- Atomické vydání a transakční spuštění událostí:

  Balíčky kódu se atomicky publikují a přepínají podle seznamu verzí; při nasazení se automaticky synchronizuje konfigurace souvisejících plánovaných úloh.

  Vestavěný mechanismus spouštění událostí založený na odchozí schránce transakcí: při zápisu do databáze se ve stejné transakci eviduje spouštěcí událost, což zajišťuje striktní konzistenci mezi potvrzením dat a spouštěním funkce; při selhání doručení se automaticky opakuje s exponenciálně rostoucími odstupovými intervaly.

- Multi-tenant izolace a ochranné limity zdrojů:

  Běh v izolovaných V8 pískovištěch, řízení počtu současných instancí jádru a limity paměti na jednu instanci (výchozí 64 MB) a časového limitu na jedno provedení (výchozí 30 s), aby chybný skript nevytáhl celý uzel.

## Vrstva plánovaných úloh

Unifikovaná plánovací vrstva postavená na distributivní klíč-hodnotové základně; jeden engine současně pokrývá periodické databázové úlohy i plánované probuzení bezserverových funkcí, bez nutnosti samostatného nasazení externího plánovače.

- Kompatibilita s `pg_cron` a napříč-sluzbowé plánování:

  Nativní kompatibilita s `pg_cron` 1.6 uvnitř databáze – periodické i jednorázové plánované úlohy se spravují standardním SQL a lze si zobrazit historii provedení.

  Tentýž plánovací engine dokáže podle harmonogramu přímo spouštět bezserverové funkce nebo proudy událostí, což vyhovuje pravidelnému čištění dat, plánovaným souhrnným reportům a pravidelnému probuzení agentů.

- Distribuovaná ochrana proti duplicitnímu běhu a samoregenerace při závadě:

  Stav plánování se trvale ukládá do šiků distributivního klíč-hodnotového úložiště; kombinace fencing epochy šiku a úložního pronájmu (výchozí 30 s) určuje, který uzel úlohu převezme.

  Každá splatná úloha je ve stejném časovém bodě převzata pouze legitimním primárním uzlem; pokud prováděcí uzel selže, po vypršení pronájmu ji automaticky převezme jiný uzel – nezanikne žádný běh a žádný se nevykoná dvakrát.

- Probuzení řízené událostmi a kontrola konkurencí:

  Plánovací cyklus přesně usíná podle nejbřezšího splatného času a okamžitě reaguje při zápisu nové úlohy nebo přepnutí šiku, čímž se vyhně nadměrnému prázdnému opakování plýtvajícímu CPU; zároveň se omezuje maximální konkurence na jednom uzlu, aby hromadné spuštění nepřekročilo kapacitu dolních systémů.

## E-mail, certifikáty a doménové resolvování

Pro scénář „web kompletně nasazený jednou větou" lze na požadání doplnit obvyklou síťovou a komunikační infrastrukturu webových backendů; vše sdílí stejné úložiště a systém vícepronajatelských oprávnění:

- E-mailová služba: na požadání lze zapnout přijímání i odesílání zpráv a propojit s bezserverovými funkcemi pro zpracování e-mailu.
- Automatizované žádosti o certifikáty: centrální ověření, uložení a distribuce TLS certifikátů domén, zjednodušení HTTPS správy více domén.
- Autoritativní doménové resolvování: vestavěná UDP/TCP autoritativní DNS služba, která spolu s databází a objektovým úložištěm dokončí kompletní hostování webu na jednom místě.

## Další kroky

- [Přehled architektury](./overview.md): připomenutí vrstvené struktury, správy vícepronajatelského režimu a integračních mechanizmů jednotlivých vrstev.
- [Vývojové prostředí](../deploy/dev.md): pomocí Dockeru rychle spustit jednoúzelové prostředí k vyzkoušení.
- [Referenční dokumentace konfiguračních souborů](../deploy/config.md): popis konfigurace `worker.nt`, `cron.nt`, `mail.nt` a `dns.nt`.
- [Zprovoznění a nasazení funkčního runtime](../fn/provision.md): publikování funkcí, nastavení plánovacích výrazů a správa klíčů.
- [Doménové resolvování](../dns/provision.md): autoritativní zóny, záznamy a dynamicky generované záznamy.
- [Automatizace certifikátů](../cert/provision.md): automatické vystavení i prodloužení certifikátů a horké načtení bez restartu.
- [E-mailová služba](../mail/provision.md): aktivace e-mailové služby, ověření domény a konfigurace routovacích účtů.
