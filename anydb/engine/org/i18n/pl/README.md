# AnyDB Katalog organizacji

Organizacje są współdzielone między silnikami. Katalog systemowy mapuje wiarygodne źródła i numery powiązań wewnątrz źródła na numery organizacji. Różne źródła mogą używać tych samych numerów powiązań. Systemy biznesowe zachowują własne relacje członków, projektów i płatności.

## Stan organizacji

`TiKvOrgStore::set_org_suspended` aktualizuje wyłącznie główny rekord organizacji. Logowanie, dostęp do połączeń, powiązanie użytkowników i otwieranie baz danych korzystają z `OrgMeta::check_engine`, najpierw sprawdzając dostępność organizacji, a następnie uprawnienia silnika. Przy przywracaniu organizacji osobno wyłączone silniki i logowania pozostają bez zmian. Ponowna próba utworzenia organizacji nie resetuje stanu.

Zawieszenie organizacji zapisuje wyłącznie jeden wpis; powtarzanie ustawienia nie generuje nowego zapisu. Po zarejestrowaniu przez węzeł roboczy zdarzenia zawieszenia stare połączenia są rozłączane zgodnie z numerem organizacji i znacznikiem czasu pierwszego dostępu. Przy wybudzaniu uśpionych połączeń stosuje się ten sam znacznik czasu. Zawieszenie i przywracanie są przetwarzane osobno nawet w tej samej partii powiadomień; opóźnione powiadomienie o zawieszeniu nie powinno rozłączać połączeń ponownie uwierzytelnionych po przywróceniu. Zwykłe zapytania nie wymagają w tym celu odpytywania katalogu organizacji.

Po zakończeniu komendy administracyjnej stan organizacji został zatwierdzony. Rozłączanie międzywęzłowe nadal zależy od dostarczenia powiadomień. Konta do odczytu polityk i zużycia w niezależnym wdrożeniu wymagają osobnego odwołania.

## Tworzenie bazy danych

`TiKvOrgStore::create_db` eliminuje duplikaty według źródła, organizacji, przestrzeni nazw i numeru biletu. Nazwa wyświetlana jest unikalna w zakresie organizacji, przestrzeni i silnika. Silnik instaluje zasoby idempotentnie za pośrednictwem `DbEngine`; katalog systemowy na końcu publikuje dedykowanego użytkownika i logowanie. Po utracie połączenia ponownie wykorzystuje się te same parametry i łańcuch kontrolny. Ponowne odtworzenie nie resetuje haseł ani nie przywraca odwołanych uprawnień.

Fizyczna nazwa bazy danych i domyślne logowanie mają postać `db_<numer_bazy>`. Logiczny numer bazy w Valkey wpływa wyłącznie na zakres kluczy danej bazy; przełączanie logicznej bazy nie zmienia organizacji, numeru bazy ani użytkownika rozliczeniowego. Zwykłe zapytania biznesowe nie rozwijają zasobów po nazwie wyświetlanej.

## Powiązanie tego samego użytkownika z dwoma logowaniami

Program administracyjny najpierw dokonuje uwierzytelnienia, potwierdzając, że oba logowania należą do bieżącej organizacji. W poniższym przykładzie przed otwarciem połączenia logowanie Valkey zostaje powiązane z istniejącym logowaniem PostgreSQL. Pełny przykład: `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Przekazanie wartości `None` powoduje, że nienawiązane logowanie otrzymuje nowy identyfikator użytkownika. Przekazanie logowania źródłowego wymaga, aby źródło było już powiązane. Obie sesje logowania muszą mieć uprawnienia do logowania. Powtórzenie powiązania zwraca oryginalny numer, a ponowne powiązanie z innym użytkownikiem kończy się błędem.
- Baza administracyjna otrzymuje numer organizacji oraz `owner.get()`. Numer roli jest ważny wyłącznie wewnątrz silnika – identyczna nazwa lub numer nie dowodzi przynależności do tego samego użytkownika. Stare logowania bez powiązania korzystają wyłącznie z domyślnej grupy.
- `TiKvOrgStore::bind_user` zwraca identyfikator użytkownika oraz opcjonalny znacznik czasu commitu. W przypadku operacji zapisu należy unieważnić bufor logowań. Wykonanie operacji przez `EngineCtx::bind_user` hosta PostgreSQL powiadamia zarejestrowane bufory logowań. Sesja zalogowana wymaga ponownego uwierzytelnienia, aby uzyskać nową tożsamość.
- Identyfikator użytkownika jest przechowywany w TiKV wraz z rekordem logowania. Na obecnym etapie nawiązywanie powiązania wymaga wywołania interfejsu Rust. Polityki i zużycie są dostępne za pośrednictwem `hivk` lub `valkey-cli`.
