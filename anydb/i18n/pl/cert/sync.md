# Gorące przeładowanie i push do wielu endpointów

Po zakończeniu wydania lub odnowienia certyfikatu AnyDB automatycznie dystrybuuje go do wewnętrznych usług oraz zewnętrznych węzłów brzegowych, eliminując konieczność ręcznego kopiowania klucza prywatnego czy restartowania procesów produkcyjnych.

## Zero-restartowa integracja z usługą pocztową

Usługa pocztowa AnyDB (niejawny TLS na porcie `465` i jawny STARTTLS na porcie `587`) odczytuje bezpośrednio z tabeli systemowej `anydb.tls_cert_store` zaszyfrowano przechowywane certyfikaty i klucze prywatne:

- Po zakończeniu automatycznego procesu wydawania lub odnawiania certyfikatu najnowszy certyfikat jest zapisywany do `anydb.tls_cert_store`.
- Usługa pocztowa po wykryciu aktualizacji wersji certyfikatu automatycznie go przeładowuje (hot-reload), bez przerywania połączeń produkcyjnych i bez restartu procesu.
- Jeśli certyfikat ma zostać zapisany ręcznie lub przez zewnętrzną linię produkcyjną, można wywołać interfejs portu administracyjnego `POST /api/v1/tls-cert/upsert` (w kolejnych wersjach udostępniona zostanie również zaszyfrowana funkcja SQL, szczegóły w [Podział obowiązków i tokeny warstwy kontrolnej](../deploy/control.md)).

## Powiązanie z chmurnym CDN i push TCP

- Powiązanie CDN: po dodaniu lub zaktualizowaniu certyfikatu wyzwalacz generuje nową generację zadań dla wszystkich aktywowanych powiązań CDN. Obsługiwana jest automatyczna synchronizacja certyfikatów w Aliyun CDN / ESA, Cloudflare SaaS oraz Tencent EdgeOne, a także codzienne czyszczenie wygasłych certyfikatów w chmurze.
- Push TCP: obsługiwany jest push certyfikatu do skonfigurowanych zewnętrznych punktów docelowych; przy aktywacji punktu docelowego lub aktualizacji certyfikatu wyzwalacz `anydb.invoke('/cert/push')` automatycznie uruchamia proces push.

## Alerty i diagnostyka

- Po wyczerpaniu limitu ponowień dla zadań wydawania, push lub codziennego czyszczenia wpis zostaje zapisany do `ops.err_log`, a wyzwalacz `anydb.invoke('/cert/alert')` uruchamia funkcję alertową wysyłającą powiadomienie.
- Jeśli funkcja jest tymczasowo niedostępna, zarejestrowane okresowe zadanie skanowania `cert-scan` automatycznie przejmie oczekujące zadania po przywróceniu funkcji.
- Błędy związane samą dostawą wyzwalacza lub zapisy zabezpieczeń anty-pętlowych można sprawdzić w `anydb.trigger_error` (zgodnie z [Wywoływanie funkcji przez wyzwalacz](../fn/trigger.md)).

## Następne kroki

- [Włączenie i wdrożenie](./provision.md): przyjrzyj się ponownie krokom wdrażania tabeli stanu certyfikatów, wyzwalaczy i zadań okresowych.
- [Włączenie poczty i weryfikacja domeny](../mail/provision.md): wykorzystaj automatycznie przygotowane certyfikaty domenowe, aby włączyć szyfrowaną wysyłkę i odbiór wiadomości.
