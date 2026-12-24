# anydb_usage

Scrie în TiKV, pe loturi, timpul de CPU și variațiile de stocare din organizații diferite. Cererile de prim-plan predau doar incrementele cozii locale. Serviciile PostgreSQL și Valkey folosesc `UsageReceiver::into_metered` și scriu exclusiv detaliile de facturare și progresul de commit. Indicatorii de diagnostic, precum rolurile de autentificare, traficul de rețea și numărul de operații de citire/scriere, se păstrează în vederea de memorie de pe partea de administrare.

## Agregare CPU pe utilizator

Se acumulează nanosecundele de CPU efective ale firului, pe organizare, motor, instanță de bază de date, oră UTC și utilizator de bază de date. Dacă mai multe conexiuni, roluri și noduri folosesc același utilizator, se îmbină. Organizările, motoarele sau instanțele diferite cu același utilizator rămân separate. Cererile fără utilizator legat se listează separat. Cererile de sistem și bazele de date de administrare dedicate nu se facturează.

`TiKvUsageStore::cpu_usage` citește un interval complet de ore pentru o bază de date, în funcție de `UsagePeriod`, inclusiv punctul de pornire, exclusiv punctul final. O paginare pe interval de chei citește nanosecundele acumulate pentru toți utilizatorii; în valoarea de returnare, `None` indică utilizare nealocată. Totalul bazei de date este suma tuturor detaliilor, fără stocare sau facturare suplimentară la nivel de bază. Unitățile se convertește doar la ieșire; două enunțuri de câte 500 de nanosecunde totalizează 1 microsecundă.

`cpu_usage`, `storage_usage` și `database_usage` sunt interfețe de verificare la nivel inferior, care utilizează intervalul furnizat de apelant. Emiterea facturilor folosește `confirmed_usage`, verificând în același timp progresul persistat.

## Concilierea bazei de date

`TiKvUsageStore::database_usage` citește CPU și capacitatea din aceeași instantă TiKV. CPU se citește doar din intervalul specificat. Capacitatea se citește pe pagini, pe deținător și pe oră, din istoricul de schimbări al bazei, iar soldul se reconstruiește din variația netă anterioară începutului perioadei. Între pagini se păstrează doar starea de calcul pentru deținătorul curent și citirile utilizator deja agregate.

De exemplu, dacă luna trecută s-au scris 24 de octeți și în prima zi a lunii curente nu s-a efectuat nicio operație, totuși se menține o ocupație de 24 de octeți·zi pe parcursul întregii zile. La citirea de fundal se calculează retroactiv această perioadă, fără a scrie înregistrări orare pentru o bază inactivă. Schimbările istorice sunt folosite și pentru restaurarea soldului de început; până la introducerea înregistrărilor de report, trebuie să rămână complet păstrate.

Valoarea de returnare distinge `Share` pe utilizator. CPU aparține executorului, capacitatea aparține deținătorului. Elementele nealocate se listează separat. Utilizarea citită nu se scrie în TiKV; cu cât sunt mai multe schimbări istorice, cu atât sunt necesare mai multe citiri pentru recalculare.

## Actualizare

- `UsageCollector::flush_in` returnează timpul până la următorul commit. Când un scriitor înregistrat este în repaus, așteaptă doar următoarea oră exactă UTC, fără a lansa un cronometru separat pentru fiecare organizație. Toate organizațiile aceluiași colector împart un singur termen limită.
- Detaliile și progresul de scriere pentru PostgreSQL se află în `<prefix>_pg`, iar pentru Valkey în `<prefix>_valkey`. Schimbările din fiecare spațiu de chei țintă se sortează după cheie și se trimit pe blocuri. La reîncercarea unui lot deja commit, blocurile finalizate se ocolesc. Intervalul de reîncercare este valoarea mai mică dintre perioada configurată și 5 secunde, fără a aștepta cereri noi.
- Într-o implementare mixtă, PostgreSQL și Valkey agregă fiecare utilizarea tuturor nucleelor de lucru. Ambele partajază vederea de administrare, înregistrând independent progresul de commit. Vederea de administrare este doar pentru observație și nu poate fi contabilizată din nou.

Când coada este plină, PostgreSQL reîncercă înainte de următoarea măsurare. Dacă la reîncercare coada este din nou plină, se refuză enunțurile noi, pentru a evita ca un apelant încorporat să aștepte, în cadrul aceleiași sarcini, ca propria sa coadă să se elibereze. Valkey, la comutarea identității sau a bazei de date, păstrează alocarea anterioară și așteaptă loc în coadă înainte de livrare. Timpul de așteptare nu se include în CPU. Când persistența eșuează și detaliile CPU în așteptare ating pragul, colectorul suspendă prelevarea de date noi din coadă și retrimite lotul inițial. La oprirea PostgreSQL, `finish_input` preia restul datelor din coadă, apoi se commită ultima serie. Reîncercarea lotului poate procesa doar înregistrările recuperabile; nu poate recupera datele din memorie necommitate înaintea ieșirii anormale a procesului.

## Se scrie doar utilizarea de stocare cu schimbări

Fiecare proces acumulează independent variațiile locale de capacitate. CPU se trimite implicit pe loturi la fiecare minut. Când variația netă de stocare atinge 128 MB, se trimite la frontiera de minut. Celelalte variații se așteaptă până la următoarea oră exactă UTC. Bazele de date fără schimbări nu generează înregistrări. Ieșirea normală, actualizarea explicită și presiunea de capacitate pot declanșa o trimitere anticipată.

## Eliminarea duplicatelor pe mai multe noduri

Dedublarea se aplică doar reîncercărilor din același lot. Două noduri care consumă fiecare 5 milisecunde totalizează 10 milisecunde, chiar dacă valorile sunt identice. Două noduri care adaugă fiecare 80 MB le păstrează local și trimit la ora exactă, fără a lansa o interogare între noduri pentru a verifica dacă s-a depășit 128 MB.

Dacă două noduri adaugă câte 128 MB, creșterea totală trebuie să fie 256 MB. TiKV citește într-o singură tranzacție, pe lot, progresul de commit și liniile modificate, apoi scrie atomic după fuziune. La depășirea timpului limită, reîncercarea reutilizează numărul de lot original. Blocurile deja commit se ocolesc; blocurile în conflict se recit. Fiecare scriitor trebuie să aibă un număr de nod unic, iar o modificare de afaceri se încredințează unui singur scriitor.

- Estimarea locală preia variația netă raportată de sesiune, alocată orei corespunzătoare momentului colectării. PostgreSQL contează provizoriu datele de linie; ștergerea de indecsi nu dispune de mărimile complete ale valorilor originale. La Valkey, suprascrierea șirurilor calculează diferența netă după lungimea veche citită de tranzacția de scriere; stabilirea în lot a unei chei identice se contează doar pentru ultima valoare. Capacitatea cu alocare necunoscută se listează separat. Variațiile deja compensate înainte de raportarea sesiunii nu se pot restaura.
- Când se poate obține fiecare modificare, se folosește `StorageBatch::record` pentru a transmite deținătorul, momentul commit-ului și numărul de octeți înainte și după. Se apelează `advance` la minutul confirmat din sursă, apoi `flush` al colectorului. Pentru un lot de modificări se alege o singură sursă.
- `TiKvUsageStore::storage_usage` returnează capacitatea finală și octeții·milisecunde acumulate, pe baza capacității de început și a intervalului de ore întregi confirmate. Interogarea omit perioadele de repaus și calculează direct după sold și interval. O creștere de 100 MB urmată de golire după o oră jumătate, cu ambele modificări raportate, se contează 50 MB·oră.

## Verificarea completitudinii raportării

Fiecare nod al fiecărui motor reutilizează o singură linie de progres de commit. La pornirea serviciului se apelează `register_writer` pentru a înregistra în TiKV marcajul temporal al procesului curent. Nucleul de lucru primește cereri de afaceri doar după finalizarea înregistrării. Numărul de lot crește independent pe fiecare spațiu de chei țintă; la redare nu se depinde de ordinea de procesare a altor motoare. În timpul lansării continue, fiecare scriitor activ simultan trebuie să aibă un număr de nod unic.

La fiecare oră exactă, `flush_metered` procesează mai întâi datele deja în coadă, iar progresul se actualizează doar după commitarea tuturor blocurilor. Chiar dacă nodul nu are utilizare, se actualizează doar această linie. Colectorul confirmă pe baza incrementelor livrate. CPU livrat după închiderea contabilă a unei ore se alocă unei ore neînchise; estimarea de capacitate se contabilizează la momentul colectării. Variațiile necomunicate sau deja compensate nu se pot restaura.

`source_progress` returnează numărul de nod și starea. Ora reprezintă valoarea limită exclusă din intervalul confirmat.

- `Starting` indică faptul că numărul de nod este înregistrat și se verifică momentul de confirmare pentru nodurile motorului respectiv. În acest stadiu nu se poate scrie utilizare. La eșecul verificării, reîncercarea cu același număr de nod este posibilă, fără a genera lacune.
- `Active` indică faptul că scrierea este permisă. După întreruperea unui nod, progresul rămâne la ultima poziție confirmată.
- `Closed` indică finalizarea trimiterii de oprire. Atâta timp cât există încă emițători activi, nu este necesar să se aștepte nodurile deja închise. Când toate sunt închise, se poate citi cel mult ultima oră întregă confirmată.
- `Gap` indică o preluare neașteptată, o oprire neevacuată complet sau pierderea înregistrărilor de capacitate. Colectarea poate continua ulterior, iar repornirea nu elimină automat intervalul lipsă.
- `Unknown` indică prezența unor scrieri neregistrate. În absența oricărei înregistrări sau în caz de sursă necunoscută, confirmarea este respinsă.

`confirmed_usage` citește, din aceeași instantanee TiKV, consumul tuturor nodurilor motorului și al unei singure baze de date. Timpul de confirmare este valoarea minimă dintre nodurile active și cele care nu au raportat. Nodurile în curs de înregistrare pot doar să limiteze acest timp, dar nu pot demonstra separat că consumul este zero. Un interval lipsă la un nod împiedică toate organizațiile din același motor să publice perioadele ulterioare. În timpul depanării, verificați mai întâi numărul nodului, ora și detaliile originale, păstrați progresul trimiterii și suspendați decontarea perioadelor afectate. Repararea intervalului lipsă și reconfirmarea nu sunt încă interconectate.

De data aceasta s-a ajustat formatul binar al progresului de trimitere. Prototipul de testare colaborativă a utilizat un spațiu de chei de testare gol. Citirea formatului vechi va genera o eroare; nu se pot șterge direct rândurile de progres pentru a reexecuta loturile vechi.

Datele din memorie netrimise, colectarea repetată a aceluiași eveniment de către mai multe noduri și reexecutarea cu un număr diferit de lot după repornire necesită toate calibrare din partea sistemului sursă. Datele estimate nu sunt decontate direct.

## Exemplu de citire

`examples/read_cpu.rs` demonstrează citirea unui interval confirmat de către un backend de încredere. Exemplul citește doar spațiul de chei existent și nu creează resurse. Utilizatorii din aval ar trebui să interogheze prin intermediul unei interfețe de facturare autorizate, doar pentru citire, și să nu distribuie datele de autentificare TiKV.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Rezultatul listează mai întâi progresul nodurilor care încep cu `source`, iar pe fiecare rând urmează, în ordine, numărul utilizatorului bazei de date și nanosecunde de CPU. Numărul de utilizator zero indică faptul că este neatribuit. Numărul orei pornește de la epoca Unix; timpul de confirmare din exemplu trebuie înlocuit cu limita de timp reală la care sursa a raportat complet.
