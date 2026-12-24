# anydb_pg_proto

Un encodeur/décodeur du protocole ligne PostgreSQL v3 entièrement implémenté en Rust : prise en charge des messages côté client et serveur, poignée de main SCRAM-SHA-256 bidirectionnelle, formats texte et binaire interopérables avec `anydb_base::Datum`, ainsi que des encodeurs/décodeurs `CopyBoth` et `pgoutput` v1–v4 destinés à la réplication logique.

Aucune dépendance à un runtime asynchrone, aucune possession du socket. Les messages empruntent directement les octets reçus ; l'encodage s'effectue dans un `WireBuf` implémenté par l'appelant, que la couche réseau peut écrire directement dans un tampon d'envoi mutualisé et compléter sur place avec le champ de longueur sur quatre octets. Le cadrage et la fusion sont gérés par la couche réseau ; ce crate se contente de vérifier le nombre d'octets et de paramètres de chaque trame.

Pour les requêtes étendues, les OID des paramètres de `Parse` ainsi que les valeurs et codes de format des paramètres de `Bind` sont stockés en inline pour des tailles courantes (8 paramètres, 2 codes de format) ; ces listes ne font pas l'objet d'une allocation sur tas par message. Une allocation sur tas n'est déclenchée qu'en cas de dépassement de la capacité inline.

La phase de démarrage prend en charge les versions v3.0 à v3.2 : la longueur de la clé de `CancelRequest` et `BackendKeyData` est déduite de la longueur lue sur le flux ; v3.2 peut transporter des clés de 4 à 256 octets. `PG19_PARAMETER_STATUS` répertorie les paramètres standard que le serveur doit signaler après l'achèvement du démarrage de PG 19.

## Usage

### Messages and Frames

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Les paramètres de démarrage empruntent le builder ; ils doivent rester valides jusqu'à la fin de l'encodage
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query et Sync sont deux messages consécutifs ; l'analyseur les extrait successivement à partir du même segment d'octets
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Les entiers étendus utilisent un OID fixe et un format binaire big-endian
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

Consultez `examples/wire_round_trip.rs` pour un exemple complet.

Les résultats du décodage empruntent les octets d'entrée ; le message précédent doit être libéré avant la prochaine analyse.

### Authentification

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // En production, le vérificateur provient de pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Un nonce fixe garantit la reproductibilité ; le serveur peut basculer sur ServerExchange::random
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

Consultez `examples/scram_handshake.rs` pour un exemple complet.

## API

### Démarrage et Front-End

- `FeStartupPacket` : `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest` ; le `secret` de `CancelRequest` est un segment emprunté, dont la longueur est limitée à 4–256 octets. Les paramètres de démarrage exposent les accesseurs `user`, `database`, `options` et `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2` : numéros de version du protocole ; `SslRequest { direct }` indique une connexion TLS directe, dont le premier octet est un TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE` : paramètres de négociation au démarrage de PG 19.
- `StartupParamBuilder` : assemble des paires de paramètres `name\0value` ; `StartupParam` emprunte l'itérateur d'octets correspondant.
- `FeMessage` : `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind` : détermine si le marqueur `p` partagé est analysé comme un mot de passe en clair/MD5 ou comme une réponse SASL.

### Back-End

- `BeMessage` : englobe tous les messages `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone` et `CopyFail`.
- `ErrorResponse` : champs complets `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState` : SQLSTATE sur cinq octets ; les conditions courantes sont fournies sous forme de constantes associées, notamment dépassement de délai de transaction `25P04`, délai de transaction inactive `25P03`, verrou indisponible `55P03`, délai de session inactive `57P05`, échec de transaction `25P02`, blocage mutuel `40P01` et opérations interdites dans une transaction active `25001`.
- `FieldDescription` : nom de la colonne, OID de la table, numéro d'attribut, OID du type, largeur, modificateur de type et format ; `new_array` génère une colonne de tableau à une dimension et renvoie `None` lorsque le type d'élément ne dispose pas d'un OID de tableau.

### Encodage et limites

- `WireBuf` : interface cible pour l'encodage ; `Vec<u8>` en constitue l'implémentation par défaut ; la couche réseau peut implémenter cette interface pour un tampon d'envoi mutualisé, écrivant les messages directement dans le tampon.
- `MAX_FRAME_LEN` : limite par défaut de 64 MiB par trame ; les longueurs déclarées dépassant cette limite sont rejetées.
- `MAX_UNAUTH_FRAME_LEN` : limite de 16 KiB par trame avant l'authentification, afin d'éviter l'amplification de l'utilisation des tampons par les connexions non authentifiées.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN` : limites supérieures pour le nombre de paramètres, le nombre de colonnes de résultat et le nombre d'éléments de tableau.
- `MAX_SASL_METHOD` : nombre maximal de mécanismes SASL annoncés dans une seule requête d'authentification.
- `MAX_STARTUP_PACKET_LEN` : taille maximale du paquet de démarrage, identique aux 10 000 octets de PostgreSQL.

### OID de types et Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len` : mappage unifié entre les OID scalaires et les OID de tableau, réutilisant directement `anydb_pg_err::OidMap` et `SqlType` sans nécessité de table redondante pour les OID de tableau ; `typlen` couvre les types de taille fixe, `cstring` vaut `-2` et `vector` indique une taille variable.
- `DynamicOidMap` : apprentissage des OID dynamiques auprès de l'éditeur via `Type ('Y')` du flux de réplication ; prise en charge de la recherche bidirectionnelle par OID ou par nom de type pour `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` et `vector`.
- `encode_datum_text`, `encode_datum_binary` : les entiers sont écrits dans le tampon de sortie via `itoa`, les nombres à virgule flottante via `zmij`.
- `encode_datum_typed` : distinction du préfixe textuel et du drapeau binaire `is_cidr` entre `inet` et `cidr` selon le type de colonne ; ajout du décalage `+00` pour le texte `timestamptz`.
- `DecodeBuf` : décodage textuel et binaire ; les chaînes de caractères et octets sont empruntées à l'entrée, tandis que `numeric`, `bytea` échappé, `vector` et `varbit` binaire sont empruntés depuis un tampon interne.
- Couvre `bool`, toutes les largeurs d'entiers, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` et `numeric`.
- `pg_lsn` est décodé en `Uint8`, `varbit` textuel en `Text` ; les deux n'ont pas de variante dédiée dans `Datum`.
- `infinity` pour `timestamp` ainsi que les tableaux multidimensionnels dépassent la portée expressible de `Datum` ; une erreur `Unsupported` est renvoyée.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary` : formats textuel et binaire des tableaux à une dimension, encodés élément par élément selon le type déclaré de chacun.
- `encode_record_binary`, `decode_record_binary` : séquence de champs binaires du type composé anonyme `record` (OID 2249) ; les charges de chaque champ sont conservées telles quelles selon leur type, les tableaux comme `text[]` pouvant être imbriqués.
- `encode_record_array_binary`, `decode_record_array_binary` : aller-retour binaire des tableaux `_record` (OID 2287) ; l'en-tête du tableau et la longueur de chaque élément sont analysés de manière unifiée via des structures de taille fixe.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead` : structures de taille fixe en `zerocopy` utilisant des `I32`/`U32` en gros bout ; les préfixes des tableaux et des enregistrements composites ne sont plus découpés manuellement par décalage d'octets.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID` : constantes OID standard pour `record`, `_record` et `unknown` ; le paramètre `unknown` est lié en texte dans les deux formats, texte et binaire.

### SCRAM et MD5

- `ServerSecret` : analyse, génération et production de `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Le client et le serveur appliquent tous deux une normalisation SASLprep (RFC 4013) au mot de passe avant d'exécuter PBKDF2 ; en cas d'impossibilité de normalisation, ils repassent aux octets bruts, conformément au comportement de PostgreSQL.
- `ServerExchange` : poignée de main serveur en trois étapes ; `client_first` renvoie `server-first-message`, `client_final` vérifie l'attestation et renvoie `server-final-message`.
- `ClientExchange` : poignée de main côté client ; `first`, `final_message`, `verify_server_final`.
- `md5_password` : génère la réponse `md5(md5(password || user) || salt)` de l'ancienne version de PostgreSQL.

### Réplication logique

- `ReplMsg` : `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) et `HotStandbyFeedback` (`'h'`) sur le flux `CopyBoth` ; l'encodage ommet le marqueur externe `CopyData`, et `parse` accepte également cette charge utile.
- `PgOutputMsg` : `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ainsi que les transactions en flux de la v2, le `BeginPrepare ('b')` / commit en deux phases de la v3 et le `StreamAbort` étendu en v4 ; `Prepare` et `StreamPrepare` partagent le même agencement, tous deux commençant par `flag`. Depuis la v2, les transactions en flux placent `xid` immédiatement après le byte de marqueur `Message`/`Type`/`Relation`, et mettent à disposition `parse_in_stream`.
- `PgOutputVersion` : de `V1` à `V4` ; `StreamAbort` ne porte que `xid` et `subxid` en v2/v3, la v4 ajoute `abort_lsn` et `abort_time` ; l'encodage et le décodage sélectionnent strictement l'agencement selon la version.
- `TupleData`, `TupleValue`, `OldTuple` : emprunt sans copie des octets de trame pour les quatre types de valeur de colonne `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn` : affichage et analyse hexadécimaux au format `X/YYYYYYYY` ; `PG_EPOCH_UNIX_MICRO` et `PG_EPOCH_UNIX_DAY` fournissent des décalages par rapport à l'époque 2000-01-01.
