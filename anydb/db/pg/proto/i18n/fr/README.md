# anydb_pg_proto

Codeur Rust pur pour le protocole réseau v3 de PostgreSQL : messages front-end et back-end, poignée de main bidirectionnelle SCRAM-SHA-256, formats texte et binaire interopérant avec `anydb_base::Datum`, et codeurs `CopyBoth` et `pgoutput` v1–v4 pour la réplication logique.

Aucune dépendance à un runtime asynchrone, aucune possession de socket. Les messages empruntent directement les octets reçus ; l'encodage écrit dans un `WireBuf` implémenté par l'appelant, que la couche réseau peut écrire directement dans des tampons d'envoi mutualisés et compléter la longueur de quatre octets sur place. Le tramage et la coalescence sont gérés par la couche réseau ; ce crate ne valide que les décomptes d'octets et de paramètres par trame.

Pour les requêtes étendues, les OIDs de paramètres `Parse`, les valeurs de paramètres `Bind` et les codes de format sont stockés en ligne jusqu'aux tailles courantes (8 paramètres, 2 codes de format) ; aucune allocation en tas n'est effectuée par message pour ces listes. L'allocation en tas n'intervient que lorsque la capacité en ligne est dépassée.

La phase de démarrage prend en charge les versions v3.0 à v3.2 : la longueur de la clé pour `CancelRequest` et `BackendKeyData` est analysée à partir de la longueur sur le fil, et v3.2 peut transporter des clés de 4 à 256 octets. `PG19_PARAMETER_STATUS` énumère les paramètres standard qu'un serveur doit signaler après l'achèvement du démarrage de PG 19.

## Utilisation

### Messages et trames

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Les paramètres de démarrage empruntent au builder ; ils doivent rester vivants jusqu'à l'achèvement de l'encodage
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query et Sync sont deux messages adjacents ; l'analyseur les extrait séquentiellement de la même trame d'octets
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Les entiers étendus utilisent un OID fixe et un format binaire grand-boutiste
  let mut binary = Vec::new();
  encode_datum_binary(Datum::Int128(i128::MIN), &mut binary)?;
  let mut buf = DecodeBuf::new();
  assert_eq!(
    buf.decode_binary(SqlType::Int128, &binary)?,
    Datum::Int128(i128::MIN)
  );

  Ok(())
}
```

Voir `examples/wire_round_trip.rs` pour un exemple complet.

Les résultats décodés empruntent les octets d'entrée, donc le message précédent doit être libéré avant l'analyse suivante.

### Authentification

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // En production, le vérificateur provient de pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Un nonc fixé garantit la reproductibilité ; les serveurs peuvent basculer sur ServerExchange::random
  let mut server = ServerExchange::with_nonce_text(&secret, "server-nonce")?;
  let mut client = ClientExchange::with_nonce_text("alice", "pencil", "client-nonce")?;

  let client_first = client.first();
  let server_first = server.client_first(&client_first)?;
  let client_final = client.final_message(&server_first)?;
  let server_final = server.client_final(&client_final)?;
  client.verify_server_final(&server_final)?;

  Ok(())
}
```

Voir `examples/scram_handshake.rs` pour un exemple complet.

## API

### Démarrage et Front-End

- `FeStartupPacket` : `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest` ; le `secret` dans `CancelRequest` est une tranche empruntée avec une limite de longueur de 4 à 256 octets. Les paramètres de démarrage exposent les accesseurs `user`, `database`, `options` et `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2` : numéros de version de protocole ; `SslRequest { direct }` signale une connexion TLS directe où le premier octet est le ClientHello TLS.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE` : paramètres de négociation au démarrage de PG 19.
- `StartupParamBuilder` : concatène des paires de paramètres `name\0value` ; `StartupParam` emprunte son itérateur d'octets.
- `FeMessage` : `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind` : détermine si le marqueur partagé `p` est interprété comme un mot de passe en clair/MD5 ou comme une réponse SASL.

### Back-End

- `BeMessage` : tous les `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse` : champs complets `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState` : SQLSTATE sur cinq octets ; les conditions courantes sont disponibles sous forme de constantes associées ; inclut le dépassement du délai de transaction `25P04`, le dépassement du délai de transaction inerte `25P03`, le verrou indisponible `55P03`, le dépassement du délai de session inerte `57P05`, la transaction échouée `25P02`, le blocage circulaire `40P01` et l'opération interdite dans une transaction active `25001`.
- `FieldDescription` : nom de colonne, OID de table, numéro d'attribut, OID de type, largeur, modificateur de type et format ; `new_array` produit une colonne de tableau unidimensionnel et renvoie `None` lorsque le type d'élément ne dispose pas d'OID de tableau.

### Encodage et limites

- `WireBuf` : interface de destination d'encodage ; `Vec<u8>` est l'implémentation par défaut ; la couche réseau peut l'implémenter pour des tampons d'envoi mutualisés afin d'écrire les messages directement dans le tampon.
- `MAX_FRAME_LEN` : limite par trame par défaut de 64 Mio ; une longueur déclarée dépassant cette limite est rejetée.
- `MAX_UNAUTH_FRAME_LEN` : limite par trame de 16 Kio avant l'achèvement de l'authentification, empêchant les connexions non authentifiées d'amplifier l'utilisation du tampon.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN` : limites supérieures pour le nombre de paramètres, le nombre de colonnes de résultat et le nombre d'éléments de tableau.
- `MAX_SASL_METHOD` : limite supérieure du nombre de mécanismes SASL annoncés dans une requête d'authentification unique.
- `MAX_STARTUP_PACKET_LEN` : taille maximale du paquet de démarrage, correspondant aux 10000 octets de PostgreSQL.

### OID de types et Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len` : correspondance unifiée entre les OID scalaires et les OID de tableaux, en réutilisant directement `anydb_pg_err::OidMap` et `SqlType` sans maintenir un tableau d'OID de doublons ; `typlen` couvre les types à largeur fixe, `cstring` est `-2` et `vector` est de longueur variable.
- `DynamicOidMap` : apprend les OID dynamiques du publieur sur la base de `Type ('Y')` dans le flux de réplication ; prend en charge la recherche bidirectionnelle par OID ou par nom de type pour `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` et `vector`.
- `encode_datum_text`, `encode_datum_binary` : les entiers sont écrits via `itoa` et les flottants via `zmij` directement dans le tampon de sortie.
- `encode_datum_typed` : distingue le préfixe texte et le drapeau binaire `is_cidr` entre `inet` et `cidr` en fonction du type de colonne ; ajoute un décalage `+00` au texte `timestamptz`.
- `DecodeBuf` : décodage texte et binaire ; les chaînes texte et les chaînes d'octets empruntent à l'entrée, tandis que `numeric`, `bytea` échappé, `vector` et `varbit` binaire empruntent à un tampon interne.
- Couvre `bool`, toutes les largeurs d'entiers, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` et `numeric`.
- `pg_lsn` se décode en `Uint8` et le texte `varbit` se décode en `Text` ; aucun des deux ne dispose d'une variante dédiée dans `Datum`.
- `infinity` pour `timestamp` et les tableaux multidimensionnels dépassent la plage expressible de `Datum` ; une erreur `Unsupported` est renvoyée.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary` : formats texte et binaire pour les tableaux monodimensionnels, encodant chaque élément selon son type déclaré.
- `encode_record_binary`, `decode_record_binary` : séquence de champs binaires pour un `record` composite anonyme (OID 2249) ; les charges utiles des champs sont conservées telles quelles selon leur type respectif, et des tableaux tels que `text[]` peuvent être imbriqués.
- `encode_record_array_binary`, `decode_record_array_binary` : aller-retour binaire pour les tableaux `_record` (OID 2287) ; l'en-tête du tableau et la longueur de chaque élément sont analysés uniformément via une structure de taille fixe.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead` : structures de taille fixe `zerocopy` utilisant `I32`/`U32` en gros octet ; les préfixes de tableau et d'enregistrement composite ne sont plus découpés manuellement par décalage d'octet.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID` : constantes OID standard pour `record`, `_record` et `unknown` ; les paramètres `unknown` sont liés en texte dans les deux formats texte et binaire.

### SCRAM et MD5

- `ServerSecret` : analyser, générer et émettre `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Le client et le serveur appliquent tous deux SASLprep (RFC 4013) au mot de passe avant PBKDF2 ; si la normalisation n'est pas possible, repli sur les octets bruts, conformément à PostgreSQL.
- `ServerExchange` : poignée de main côté serveur en trois étapes ; `client_first` renvoie `server-first-message`, `client_final` vérifie la preuve et renvoie `server-final-message`.
- `ClientExchange` : poignée de main côté client ; `first`, `final_message`, `verify_server_final`.
- `md5_password` : génère la réponse PostgreSQL héritée `md5(md5(password || user) || salt)`.

### Réplication logique

- `ReplMsg` : `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), et `HotStandbyFeedback` (`'h'`) sur un flux `CopyBoth` ; l'encodage omet le marqueur externe `CopyData`, et `parse` accepte de même la charge utile.
- `PgOutputMsg` : `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, plus les transactions streamées v2, `BeginPrepare ('b')`/deux phases en v3, et `StreamAbort` étendu en v4 ; `Prepare` et `StreamPrepare` partagent la même disposition, tous deux commençant par `flag`. À partir de v2, les transactions streamées placent `xid` immédiatement après l'octet de marqueur `Message`/`Type`/`Relation`, et `parse_in_stream` est fourni.
- `PgOutputVersion` : `V1` à `V4` ; `StreamAbort` ne porte que `xid` et `subxid` en v2/v3, la v4 ajoute `abort_lsn` et `abort_time` ; l'encodage et le décodage sélectionnent strictement la disposition selon la version.
- `TupleData`, `TupleValue`, `OldTuple` : emprunt sans copie des octets de trame pour les quatre types de valeurs de colonnes `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn` : affichage et analyse hexadécimaux de `X/YYYYYYYY` ; `PG_EPOCH_UNIX_MICRO` et `PG_EPOCH_UNIX_DAY` fournissent des décalages par rapport à l'époque du 01-01-2000.
