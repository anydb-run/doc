# anydb_valkey_proto

Paketi kryesor i kodimit/dekodimit të protokollit të linjës AnyDB Valkey (Redis), i cili ofron analizimin e rrjedhshëm me zero-kopim të kuadrove RESP2/RESP3, strukturat metadatomike për 451 komanda dhe shkruesit e përgjigjeve për shumë versione.

## Pajtimi i protokollit dhe përputhshmëria e parazgjedhur me RESP2

- Lidhjet e reja me klientin dhe thirrjet e skriptëve të brendshëm përdorin në mënyrë të njëtrajtshme RESP2 si protokoll fillestar të parazgjedhur dhe kalojnë midis versioneve të lidhjes përmes `HELLO 2` / `HELLO 3` dhe `RESET`.
- `ScriptReply` dhe koduesi i përgjigjeve kanë të integruara rregulla të plota për rënie në RESP2: vlerat e zbrazëta, booleanët, numrat me saktësi të dyfishtë, hartat, bashkësitë, njoftimet (push) dhe vargjet me prefiks (verbatim) në RESP3 shndërrohen automatikisht në sesionet RESP2 sipas rregullave të Valkey 9.2, duke u shkruar si `$ -1`, `:1 / :0`, vargje në formë batch dhe vektorë të sheshtë.
- Ngarkesat e komandave dhe parametrave ruhen gjithmonë të sigurta për binarët (feta origjinale `&[u8]`), pa konvertim të detyruar në UTF-8 ashtu edhe pa prerje karakteresh.
