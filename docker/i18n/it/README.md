# Orchestrazione dei contenitori AnyDB e ambiente di sviluppo locale

Configurazioni di orchestrazione dei contenitori per avviare rapidamente un cluster demo di AnyDB e un ambiente di sviluppo e debug locale tutto in uno, con mount di volumi di dati persistenti pronti all'uso e accesso alla console di amministrazione integrata.

## Clonazione del repository di deployment

Clona la directory di deployment dal repository pubblico di hosting del codice per iniziare immediatamente: non è necessario scaricare l'intero repository sorgente:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
```

Per le reti in Cina, è possibile clonare anche dal sorgente AtomGit:

```bash
git clone --depth 1 https://atomgit.com/anydb/docker.git anydb-docker
cd anydb-docker
```

## Panoramica della directory

- `.env.example`: File di esempio delle variabili di ambiente per il cluster demo, che include tag immagine predefiniti, porte mappate sull'host loopback e credenziali di esempio
- `docker-compose.yml`: File di orchestrazione del cluster demo leggero che avvia in sequenza lo scheduler dei metadati, i nodi di archiviazione key-value e il servizio principale
- `conf/anydb.nt`: Template di configurazione del servizio principale all'interno del contenitore, configurato per impostazione predefinita per connettersi allo scheduler nello stesso network e esporre le porte dei protocolli di compatibilità
- `conf/pd.toml`: Configurazione dello scheduler dei metadati a replica singola
- `conf/tikv.toml`: Configurazione di archiviazione distribuita con interfacce di seconda generazione e pulizia basata su TTL abilitata
- `conf/pgadmin/servers.json`: Elenco preconfigurato di parametri di connessione senza password; le password di accesso al backend vengono iniettate automaticamente tramite variabili di ambiente
- `dev/docker-compose.yml`: File di orchestrazione per lo sviluppo e il debug locale che aggiunge un servizio di console senza login sopra il cluster demo
- `dev/up.js`: Script per l'avvio con un clic per inizializzare le chiavi e la lingua di sistema, quindi avviare tutti i servizi di sviluppo
- `dev/down.js`: Script per arrestare il cluster di sviluppo; le directory di dati persistenti locali vengono preservate per impostazione predefinita

## Ambiente di sviluppo locale con un clic

Ideale per lo sviluppo locale quotidiano e i test di integrazione; avvia simultaneamente il nodo dei metadati, il motore di archiviazione, il servizio principale e la console di amministrazione integrata:

```bash
cd dev
./up.js
```

Lo script di avvio esegue automaticamente la seguente configurazione:

- Al primo avvio, genera un file di configurazione dell'ambiente locale leggibile solo dall'utente corrente, scrivendo password di connessione al database di backend e alla cache generate casualmente per mantenere le credenziali al di fuori degli argomenti della riga di comando o della cronologia del repository
- Rileva automaticamente la lingua dell'interfaccia utente del sistema operativo host e la scrive nelle preferenze della console, eliminando la necessità di cambiare manualmente lingua o inserire le credenziali di accesso alla console
- Una voce di connessione è preconfigurata nella console, quindi è possibile aprire direttamente l'interfaccia di gestione del database e delle tabelle senza dover inserire manualmente gli indirizzi host o le password del database
- Una volta completato l'avvio, in ambienti desktop viene lanciato automaticamente un browser per aprire la console e vengono stampati tutti i comandi di connessione del protocollo insieme alla password di accesso alla cache

Descrizioni dei parametri comuni:

- `--pull`: Scarica l'immagine più recente dal registro pubblico prima dell'avvio
- `--no-open`: Salta l'avvio automatico di una finestra del browser al termine dell'avvio e della configurazione della lingua
- `--context`: Specifica esplicitamente il nome del contesto del motore container; se omesso, i daemon disponibili vengono rilevati automaticamente
- `--lang`: Sovrascrive manualmente il codice della lingua dell'interfaccia utente; se omesso, viene abbinata automaticamente la lingua del sistema host

Arresta il cluster di sviluppo:

```bash
# Arresta e rimuove solo i container; i dati persistenti e la configurazione locale delle password vengono conservati
./down.js

# Arresta i container e cancella anche la directory dei dati persistenti
./down.js --clean
```

## Avvio del cluster di demo

L'orchestrazione seguente è adatta per verifiche minime o prove su server, montando esplicitamente le directory persistenti nella directory di lavoro dell'host:

1. Crea la directory di montaggio persistente e avvia in background:

```bash
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Le mappature dei volumi dati da host a container sono le seguenti:

- `./data/pd` è montato nella directory del container scheduler `/pd-data`, archiviando in modo persistente la topologia del cluster e lo stato dei timestamp
- `./data/tikv` è montato nella directory del container storage `/tikv-data`, archiviando in modo persistente i dati chiave-valore sottostanti e i log

L'orchestrazione di demo è vincolata di default solo all'indirizzo loopback dell'host e abilita l'accesso locale rapido senza password tramite variabili d'ambiente; per esporla pubblicamente o distribuirla in produzione, consulta il file di esempio dell'ambiente per configurare autonomamente le credenziali di accesso e rimuovere il flag per l'accesso senza password.

3. Controlla lo stato del cluster e sonda gli endpoint:

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. Connettiti a ciascuna porta del protocollo di compatibilità per una prova:

```bash
# Connettiti alla porta del protocollo PostgreSQL
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# Connettersi alla porta del protocollo MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Connettersi alla porta del protocollo Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Verificare le scritture su disco, arrestare o resettare i dati:

```bash
ls -lh data/tikv data/pd
docker compose down
rm -rf data/pd data/tikv
```

## Codice sorgente delle immagini e rilasci pubblici

Le immagini runtime leggere multi-architettura sono pacchettizzate sulla base di un ambiente runtime dinamico Debian minimale e non privilegiato. Gli script di build e i file descrittivi corrispondenti sono mantenuti nella sottodirectory di impacchettamento dei container del repository sorgente principale: [GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) e [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb).
