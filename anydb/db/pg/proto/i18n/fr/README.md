# anydb_pg_proto

Un encodeur/décodeur en Rust pur pour le protocole de ligne PostgreSQL v3 : paquets côté client et côté serveur, poignée de main mutuelle SCRAM-SHA-256, formats texte et binaire interfaçant `anydb_base::Datum`, ainsi que les encodeurs/décodeurs `CopyBoth` et `pgoutput` v1–v4 requis pour la réplication logique.

Ne dépend d'aucun runtime asynchrone et ne détient aucun socket. Les paquets empruntent directement les octets reçus ; l'encodage s'écrit dans un `WireBuf` implémenté par l'appelant, et la couche réseau peut écrire directement dans des blocs d'envoi mis en pool puis y réinsérer sur place la longueur sur quatre octets. Le fractionnement et le regroupement des paquets relèvent de la couche réseau ; ce crate se contente de vérifier le nombre d'octets par trame et le nombre de paramètres.

Les OID des paramètres `Parse` des requêtes étendues, ainsi que les valeurs et codes de format des paramètres `Bind`, sont stockés en ligne pour les tailles courantes (8 paramètres, 2 codes de format) ; aucun bloc mémoire sur le tas n'est alloué séparément pour ces listes par message. Le recours au tas n'intervient qu'en cas de dépassement de la capacité en ligne.

La phase de démarrage prend en charge les versions v3.0 à v3.2 : la longueur de la clé de `CancelRequest` et `BackendKeyData` est analysée selon la longueur effective transmise ; v3.2 peut transporter des clés de 4 à 256 octets. `PG19_PARAMETER_STATUS` fournit les paramètres standards à renvoyer après l'achèvement du démarrage de PG 19.

## Utilisation

### Paquets et trames

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Les paramètres de démarrage empruntent le builder et doivent rester valides jusqu'à la fin de l'encodage
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query et Sync sont deux paquets consécutifs ; l'analyseur les extrait successivement à partir du même segment d'octets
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

Un exemple complet est disponible dans `examples/wire_round_trip.rs`.

Les résultats du décodage empruntent les octets d'entrée ; il faut donc rejeter le paquet précédent avant la prochaine analyse.

### Authentification

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // En déploiement réel, le verifier provient de pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Un nonce fixe facilite la reproduction ; le serveur peut utiliser ServerExchange::random à la place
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

Un exemple complet est disponible dans `examples/scram_handshake.rs`.

## Interfaces

### Démarrage et côté client

- `FeStartupPacket` : `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest` ; le `secret` de `CancelRequest` est une tranche empruntée, dont la longueur est bornée à 4–256 octets. Les paramètres de démarrage exposent des accesseurs `user`, `database`, `options`, `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2` : numéros de version du protocole ; `SslRequest { direct }` indique une connexion TLS directe dont le premier octet est déjà un TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE` : paramètres de négociation de démarrage pour PG 19.
- `StartupParamBuilder` : assemble des paires de paramètres `name\0value` ; `StartupParam` emprunte leur itération par octets.
- `FeMessage` : `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind` : sélectionne le drapeau `p` partagé pour analyser le champ comme mot de passe en clair/MD5 ou comme réponse SASL.

### Backend

- `BeMessage` : l'ensemble `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse` : champs complets `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState` : SQLSTATE sur cinq octets ; les conditions courantes sont fournies sous forme de constantes associées, notamment délai de transaction `25P04`, délai de transaction inactive `25P03`, verrou indisponible `55P03`, délai de session inactive `57P05`, transaction échouée `25P02`, conflit bloquant `40P01` et opération interdite dans une transaction active `25001`.
- `FieldDescription` : nom de colonne, OID de table, numéro d'attribut, OID de type, largeur, modificateur de type et format ; `new_array` génère une colonne de tableau unidimensionnel et renvoie `None` si le type d'élément n'a pas d'OID de tableau.

### Codage et limites

- `WireBuf` : interface cible de codage, `Vec<u8>` en étant l'implémentation par défaut ; la couche réseau peut l'implémenter sur des blocs d'envoi mis en pool, afin d'écrire directement les messages dans ces blocs.
- `MAX_FRAME_LEN` : limite par trame de 64 MiB par défaut ; toute longueur déclarée dépassant cette borne est rejetée.
- `MAX_UNAUTH_FRAME_LEN` : limite par trame de 16 KiB avant la fin de l'authentification, afin d'éviter l'amplification des tampons sur une connexion non authentifiée.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN` : plafonds respectifs du nombre de paramètres, de colonnes de résultat et d'éléments de tableau.
- `MAX_SASL_METHOD` : nombre maximal de mécanismes SASL annoncés dans une requête d'authentification.
- `MAX_STARTUP_PACKET_LEN` : limite maximale du paquet de démarrage, identique aux 10 000 octets de PostgreSQL.

### Types OID et Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len` : mappage unifié des OID scalaires et des OID de tableau, réutilisant directement `anydb_pg_err::OidMap` et `SqlType` sans maintenir de table redondante des OID de tableau ; `typlen` couvre les types à largeur fixe, `cstring` vaut `-2` et `vector` correspond à un type de longueur variable.
- `DynamicOidMap` : apprend les OID dynamiques du côté publication à partir du `Type ('Y')` dans le flux de réplication, et permet des requêtes bidirectionnelles par OID ou nom de type pour `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` et `vector`.
- `encode_datum_text` et `encode_datum_binary` : les entiers sont écrits directement dans le tampon de sortie via `itoa`, et les flottants via `zmij`.
- `encode_datum_typed` : distingue, selon le type de colonne, les préfixes textuels et le drapeau binaire `is_cidr` pour `inet` et `cidr` ; pour `timestamptz`, le décalage `+00` est ajouté à la représentation textuelle.
- `DecodeBuf` : décodage textuel et binaire ; les chaînes textuelles et les octets empruntent les données d'entrée, tandis que `numeric`, `bytea` échappé, `vector` et `varbit` binaire empruntent un tampon interne.
- Couvre `bool`, toutes les largeurs d'entiers, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` et `numeric`.
- `pg_lsn` est décodé en `Uint8` et `varbit` en texte est décodé en `Text` ; aucun de ces deux types ne dispose de variante propre dans `Datum`.
- `infinity` pour `timestamp` ainsi que les tableaux multidimensionnels ne sont pas dans la portée d'expression de `Datum` et renvoient une erreur `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary` : formats texte et binaire pour les tableaux unidimensionnels, chaque élément étant encodé selon son type déclaré.
- `encode_record_binary`, `decode_record_binary` : séquence binaire des champs d'un `record` composite anonyme (OID 2249) ; la charge utile de chaque champ est conservée telle quelle selon son type, avec possibilité d'imbriquer des tableaux tels que `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary` : aller-retour binaire pour les tableaux `_record` (OID 2287) ; l'en-tête du tableau et la longueur de chaque élément sont uniformément analysés par des structures à longueur fixe.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead` : structures à longueur fixe pour `zerocopy`, utilisant des `I32`/`U32` en big-endian ; les préfixes des tableaux et des enregistrements composites ne sont plus extraits manuellement par découpage selon des décalages d'octets.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID` : constantes OID standard pour `record`, `_record` et `unknown` ; les paramètres `unknown` sont liés en texte aussi bien en format texte qu'en format binaire.

### SCRAM et MD5

- `ServerSecret` : analyse, génération et sortie de `SCRAM-SHA-256$<nb_itérations>:<sel>$<StoredKey>:<ServerKey>`.
- Le client et le serveur appliquent SASLprep (RFC 4013) au mot de passe avant PBKDF2 ; en cas d'échec de normalisation, ils repassent aux octets bruts, conformément à PostgreSQL.
- `ServerExchange` : poignée de main en trois étapes côté serveur ; `client_first` renvoie `server-first-message`, `client_final` vérifie la preuve et renvoie `server-final-message`.
- `ClientExchange` : poignée de main côté client ; `first`, `final_message`, `verify_server_final`.
- `md5_password` : génère la réponse PostgreSQL de l'ancienne forme `md5(md5(password || user) || salt)`.

### Réplication logique

- `ReplMsg` : sur le flux `CopyBoth`, `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) et `HotStandbyFeedback` (`'h'`) ; lors de l'encodage, aucun marqueur `CopyData` externe n'est ajouté, et `parse` reçoit également leur charge utile.
- `PgOutputMsg` : `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ainsi que les transactions en flux v2, `BeginPrepare ('b')`/deux phases v3 et l'extension `StreamAbort` v4 ; `Prepare` et `StreamPrepare` ont une disposition identique, toutes deux commençant par `flag`. À partir de v2, les transactions en flux placent `xid` immédiatement après l'octet de marqueur `Message`/`Type`/`Relation`, et `parse_in_stream` est fourni.
- `PgOutputVersion` : de `V1` à `V4` ; `StreamAbort` ne contient que `xid` et `subxid` en v2/v3, tandis que v4 ajoute `abort_lsn` et `abort_time` ; l'encodage et le décodage choisissent strictement la disposition selon la version.
- `TupleData`, `TupleValue`, `OldTuple` : empruntent par zéro copie les octets de trame pour quatre types de valeurs de colonne, `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn` : affichage et analyse hexadécimal en `X/YYYYYYYY` ; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` donnent le décalage de l'époque du 2000-01-01.
