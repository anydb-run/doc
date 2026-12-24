# Directory organizzazioni AnyDB

Le organizzazioni sono condivise tra motori. La directory di sistema mappa le origini fidate e gli ID di binding all'interno di ciascuna origine verso l'ID di organizzazione. Origini diverse possono utilizzare lo stesso ID di binding. I sistemi business mantengono le proprie relazioni di membri, progetti e pagamenti.

## Stato organizzazione

`TiKvOrgStore::set_org_suspended` aggiorna solo il record principale dell'organizzazione. L'accesso login, l'ammissione connessione, il binding utente e la creazione database riutilizzano `OrgMeta::check_engine`, verificando prima la disponibilità dell'organizzazione e poi i permessi del motore. Al ripristino dell'organizzazione, i motori e le login disabilitati singolarmente vengono mantenuti. Un nuovo tentativo di creazione organizzazione non azzera lo stato.

La sospensione di un'organizzazione scrive un solo record; la configurazione ripetuta non genera scritture. Quando un worker riceve l'evento di sospensione, disconnette le vecchie connessioni in base all'ID organizzazione e al timestamp della prima ammissione. Al risveglio di connessioni in ibernazione si mantiene lo stesso timestamp. Sospensione e ripristino vengono gestiti separatamente anche all'interno dello stesso lotto di notifiche; una notifica di sospensione in ritardo non deve disconnettere connessioni riaccreditate dopo il ripristino. Le normali query non richiedono un ricontrollo della directory organizzazioni.

Al ritorno dei comandi di amministrazione lo stato dell'organizzazione è già commitato. La disconnessione tra nodi dipende ancora dalla consegna della notifica. I criteri di policy e gli account di lettura usage distribuiti in modo indipendente devono essere revocati separatamente.

## Creazione database

`TiKvOrgStore::create_db` deduplica per origine, organizzazione, namespace e ticket ID. Il nome visualizzato è univoco per organizzazione, spazio e motore. Il motore installa le risorse in modo idempotente tramite `DbEngine`; la directory di sistema pubblica infine l'utente dedicato e la login. Dopo una disconnessione si riusano gli stessi parametri e la stringa di verifica. Il replay non azzera le password né ripristina i permessi revocati.

Il nome fisico del database e il nome di login predefinito adottano il formato `db_<ID_DB>`. L'ID logico del database Valkey influisce solo sull'intervallo di chiavi di quel database; il passaggio a un altro database logico non modifica organizzazione, ID database o utente di fatturazione. Le query business normali non risolvono le risorse tramite il nome visualizzato.

## Binding dello stesso utente a due login

Il programma di amministrazione autenticizza prima, verificando che entrambe le login appartengano all'organizzazione corrente. L'esempio seguente associa la login Valkey a una login PostgreSQL esistente prima di aprire la connessione. Per un esempio completo, vedere `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Quando si passa `None`, la login non ancora associata ottiene un nuovo ID utente. Quando si passa una login di origine, l'origine deve essere già associata. Entrambe le login devono essere consentite per l'accesso. Un binding ripetuto restituisce l'ID originale; il re-binding a un altro utente fallisce.
- Al database di amministrazione si passano l'ID organizzazione e `owner.get()`. L'ID ruolo è valido solo all'interno del motore; il fatto che nome o ID coincidano non dimostra che appartengano allo stesso utente. Se una login precedente non è associata, si usa solo il gruppo predefinito.
- `TiKvOrgStore::bind_user` restituisce l'ID utente e un timestamp di commit facoltativo. In caso di scrittura è necessario invalidare la cache di login. Operando tramite `EngineCtx::bind_user` dell'host PostgreSQL, si notifica la cache di login registrata. Le sessioni già autenticate devono ri-credenciarsi per ottenere la nuova identità.
- L'ID utente viene conservato in TiKV insieme al record di login. Ad oggi il binding richiede una chiamata all'interfaccia Rust. Le policy e l'utilizzo sono accessibili tramite `hivk` o `valkey-cli`.
