# Activació i desplegament

El mòdul d'automatització de certificats d'AnyDB es basa en «taula d'estat de la base de dades + disparadors SQL + escaneig programat + entorn d'execució de funcions» per signar i renovar automàticament tot el flux, i escriu els certificats a `anydb.tls_cert_store` perquè el servei de correu i la base de dades els carreguin en calent sense reiniciar.

El codi font del mòdul es troba a `proto/cert/`; l'estat del flux es persisteix íntegrament a les taules de la base de dades, sense dependre de la memòria per conservar l'estat de les tasques, de manera que després d'un reinici del procés es recupera automàticament.

## Composició i dependències

- `pg_cron`: un cop activat `cron.nt`, s'utilitza una tasca programada per despertar periòdicament l'escaneig complet (`worker:///cert/scan`).
- Entorn d'execució de funcions: s'activa `worker.nt`, es despleguen les funcions d'automatització de certificats i es vinculen a la base de dades.
- Interfície DNS de domini: permet llegir, escriure i netejar automàticament els registres `TXT` de validació ACME `DNS-01` mitjançant l'API DNS en núvol d'Alibaba Cloud, Huawei Cloud i Tencent Cloud.

## Passos de desplegament

1. Importeu els guions d'inicialització de `proto/cert/sql/` a la base de dades objectiu (creació de taules, funcions d'estat, disparadors i tasques d'escaneig programat).
   - Els disparadors desperten les funcions mitjançant `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')` i `anydb.invoke('/cert/alert')`; vegeu [Invocació de funcions pels disparadors](../fn/trigger.md).
   - El guion de tasques programades `50_cron.sql` registra una tasca d'escaneig cada minut:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Desplegueu les funcions d'automatització de certificats (`proto/cert/package/worker/`), assegureu-vos que la ruta utilitzada per `anydb.invoke` s'associ a la mateixa entrada de funció i configureu les claus de la funció segons [Activació i desplegament](../fn/provision.md) (les credencials DNS en núvol i les claus del compte ACME s'emmagatzemen amb xifratge de sobre i no s'incorporen al paquet de codi).
3. Registreu a les taules d'estat `cert.*` els dominis que cal gestionar automàticament amb certificats i els comptes DNS associats.

`proto/cert/deploy.js` ja encapsula el flux d'importació SQL i desplegament de funcions descrit anteriorment i pot utilitzar-se directament com a punt d'entrada del desplegament automatitzat.

## Màquina d'estats de signatura i neteja

- Signatura de certificats: es segueix l'ordre de crear la comanda, esperar que el repte DNS sigui efectiu, sondejar la comanda ACME, presentar el CSR i desar el certificat; en cas d'error s'aplica un temps d'espera exponencial i, esgotats els intents, s'escriu a `ops.err_log` i es dispara la funció d'alerta.
- Neteja dels reptes DNS: un cop caduquen els registres de validació, s'incorporen automàticament a la cua de neteja; abans de modificar el DNS es verifica el registre de propietat per evitar suprimir per error registres `TXT` que no gestioni aquest sistema.

## Passos següents

- [Càrrega en calent i difusió a múltiples punts](./sync.md): com es carrega el certificat en calent al servei de correu i com es difon a un CDN en núvol o a objectius TCP.
- [Activació del correu i validació del domini](../mail/provision.md): reutilització dels certificats TLS signats automàticament al servei de correu.
