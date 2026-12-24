# anydb_engine_spi

Couche de contrat SPI à dispatching statique pour moteurs multi-protocoles (entièrement `!Send` et RPITIT, zéro table virtuelle `dyn`, zéro verrou inter-threads).

## Découpage du contrat

- Authentification et admission de connexion (`auth`) : `EngineLoginReq` extrait de façon unifiée le SNI TLS, le paramètre de démarrage `org` et `user@org` ; `EngineAuthSpi` et le `ConnLease` linéaire régulent les quotas de connexion sur les trois niveaux organisation / base / rôle.
- Cycle de vie des sessions et mise en veille des connexions (`session`) : `IdleSessionSpi` et `EngineSessionSpi` codifient le stationnement en veille, la reprise, l'interruption par délai à quatre niveaux et l'échantillonnage `UsageSlice` mono-cœur.
- Flux de modifications partagé et prévention des boucles (`cdc`) : `CdcOrigin`, `LogicalMutation`, `LogicalBatch` et `ReplSourceSpi` / `ReplSinkSpi` unifient les frontières entrantes et sortantes de la réplication logique pour les quatre moteurs.
- Convergence de la facturation SaaS (`metering`) : `UsageSinkSpi` regroupe les tranches de facturation incrémentales par moteur, organisation, base et rôle émises par chaque cœur de travail.
- Assemblage des moteurs (`module`) : `EngineModuleSpi` assemble statiquement, via des types liés en phase de compilation, les différents ports de protocole et les vues Keyspace dans la topologie d'exécution.
