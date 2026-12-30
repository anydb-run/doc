# Wdrożenie i konfiguracja

Moduł automatyzacji certyfikatów w AnyDB oparty jest na tabeli stanów bazy danych + triggerach SQL + okresowym skanowaniu + runtime funkcji, co umożliwia pełną automatyzację wydawania i odnawiania certyfikatów. Certyfikaty są zapisywane w `anydb.tls_cert_store` do wykorzystania przez usługę pocztową i bazę danych w trybie hot-load bez restartu.

Kod źródłowy modułu znajduje się w `proto/cert/`. Stany procesów są w całości utrwalane w tabelach bazy danych — moduł nie polega na przechowywaniu stanu zadań w pamięci, co pozwala na automatyczne odzyskiwanie po restarcie procesu.

## Składniki i zależności

- `pg_cron`: po włączeniu `cron.nt` zadania okresowe regularnie wybudzają pełne skanowanie (`worker:///cert/scan`).
- Runtime funkcji: włącz `worker.nt`, wdroż funkcje automatyzacji certyfikatów i powiąż je z bazą danych.
- Interfejs DNS dla domen: obsługa automatycznego odczytu, zapisu i czyszczenia rekordów `TXT` służących do weryfikacji `DNS-01` ACME za pośrednictwem API chmurowego DNS (Alibaba Cloud, Huawei Cloud, Tencent Cloud).

## Kroki wdrożenia

1. Zaimportuj do docelowej bazy danych skrypty inicjalizacyjne z katalogu `proto/cert/sql/` (tworzenie tabel, funkcje stanów, triggery i zadania okresowego skanowania).
   - Triggery wywołują funkcje za pomocą `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')` — szczegóły w [Wywoływanie funkcji przez trigger](../fn/trigger.md).
   - Skrypt zadania okresowego `50_cron.sql` rejestruje zadanie skanowania co minutę:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Wdroż funkcje automatyzacji certyfikatów (`proto/cert/package/worker/`), upewnij się, że ścieżka używana przez `anydb.invoke` jest zmappowana na ten sam punkt wejścia funkcji, a następnie skonfiguruj klucze funkcji zgodnie z [Wdrożenie i konfiguracja](../fn/provision.md) (poświadczenia chmurowego DNS oraz klucze konta ACME są przechowywane w szyfrowaniu kopertowym, nie w pakiecie kodu).
3. Zarejestruj w tabelach stanu `cert.*` domeny wymagające automatycznego zarządzania certyfikatami oraz odpowiadające im konta DNS.

`proto/cert/deploy.js` zawiera opakowany proces importu SQL i wdrożenia funkcji — może być bezpośrednio użyty jako punkt wejścia do automatycznego wdrożenia.

## Maszyna stanów: wydawanie i czyszczenie

- Wydawanie certyfikatów: kolejno — utworzenie zamówienia, oczekiwanie na wejście w życie wyzwania DNS, opisywanie zamówienia ACME, przesłanie CSR i zapisanie certyfikatu; w przypadku niepowodzenia wchodzi się w wykładnicze opóźnienie, a po wyczerpaniu ponowień zapisuje się wpis do `ops.err_log` i uruchamia funkcję alertu.
- Czyszczenie wyzwania DNS: po wygaśnięciu rekordu weryfikacyjnego automatycznie trafia on do kolejki czyszczenia; przed modyfikacją DNS najpierw weryfikuje się rekord własności, aby uniknąć przypadkowego usunięcia rekordów `TXT` niezakładanych przez ten system.

## Następne kroki

- [Hot-load i push do wielu węzłów](./sync.md): poznanie sposobu hot-load certyfikatów do usługi pocztowej oraz push do chmurowego CDN lub celu TCP.
- [Konfiguracja poczty i weryfikacja domeny](../mail/provision.md): ponowne użycie automatycznie wydanego certyfikatu TLS w usłudze pocztowej.
