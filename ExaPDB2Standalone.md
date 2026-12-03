# Runbook: Migración de PDBs de Exadata a servidores standalone y decomiso del Exadata
 
**Ámbito:** entornos **no productivos**. El tiempo de parada y el impacto no son relevantes.
**Método elegido:** **remote clone en frío por DB link** (`CREATE PLUGGABLE DATABASE ... FROM pdb@dblink`).
 
## Por qué este método
 
Es el método más simple: un único comando SQL por PDB. Oracle copia los ficheros por SQL*Net, sin XML, sin copiar ficheros a mano desde ASM y sin sincronizaciones. La PDB origen se deja en solo lectura durante la copia, así no hace falta ARCHIVELOG ni local undo y la copia es consistente.
 
Se descarta:
 
- **Unplug/plug:** obliga a sacar los datafiles de ASM y copiarlos al destino. Son más pasos.
- **Refreshable clone o relocate:** solo aportan menos tiempo de parada, que aquí no importa.
- **Data Pump:** solo compensa si la PDB tiene mucho HCC o hay que cambiar el charset (ver punto 5.3).
## Supuestos
 
- Origen: Exadata o ExaCC con Oracle 19c y TDE activo.
- Destino: Linux x86-64, Oracle 19c Enterprise Edition con un RU **igual o superior** al de origen.
- Hay conectividad SQL*Net (puerto 1521) desde el destino hacia el Exadata.
- En el destino hay espacio suficiente para los datos **descomprimidos** (ver HCC).
---
 
## 1. Inventario (en origen)
 
Ejecutar en el CDB$ROOT del Exadata.
 
```sql
-- Versión, RU, charset y COMPATIBLE
SELECT patch_id, action, status, description FROM dba_registry_sqlpatch ORDER BY action_time;
SELECT parameter, value FROM nls_database_parameters
 WHERE parameter IN ('NLS_CHARACTERSET','NLS_NCHAR_CHARACTERSET');
SHOW PARAMETER compatible
 
-- Componentes instalados
SELECT comp_id, version, status FROM dba_registry;
 
-- Tamaño por PDB
SELECT c.name pdb, ROUND(SUM(d.bytes)/1024/1024/1024,1) gb
  FROM cdb_data_files d JOIN v$containers c ON c.con_id = d.con_id
 GROUP BY c.name ORDER BY 2 DESC;
```
 
En cada PDB, buscar segmentos HCC (ver 5.3):
 
```sql
SELECT 'TABLE' tipo, owner, table_name obj, NULL part, compress_for
  FROM dba_tables WHERE compress_for IN ('QUERY LOW','QUERY HIGH','ARCHIVE LOW','ARCHIVE HIGH')
UNION ALL
SELECT 'PARTITION', table_owner, table_name, partition_name, compress_for
  FROM dba_tab_partitions WHERE compress_for IN ('QUERY LOW','QUERY HIGH','ARCHIVE LOW','ARCHIVE HIGH')
UNION ALL
SELECT 'SUBPARTITION', table_owner, table_name, subpartition_name, compress_for
  FROM dba_tab_subpartitions WHERE compress_for IN ('QUERY LOW','QUERY HIGH','ARCHIVE LOW','ARCHIVE HIGH');
```
 
Anotar también por PDB los DB links, directories, servicios y jobs:
 
```sql
SELECT owner, db_link, host FROM dba_db_links;
SELECT owner, directory_name, directory_path FROM dba_directories;
SELECT name, network_name FROM dba_services;
SELECT owner, job_name, instance_id FROM dba_scheduler_jobs WHERE instance_id IS NOT NULL;
```
 
## 2. Preparar el servidor destino
 
1. Instalar Oracle 19c y aplicar el mismo RU que origen o uno superior (`opatch lspatches` en ambos lados).
2. Crear el CDB con DBCA:
    - Charset `AL32UTF8` (o el mismo que origen) y el mismo national charset.
    - `COMPATIBLE` igual o superior al de origen.
    - Los mismos componentes que origen (JVM, Text, Spatial…).
    - OMF activado: `db_create_file_dest` apuntando a ASM o a un filesystem.
3. Configurar TDE en el CDB destino:
```sql
ALTER SYSTEM SET WALLET_ROOT='/u01/app/oracle/admin/CDBDEST/wallet' SCOPE=SPFILE;
SHUTDOWN IMMEDIATE
STARTUP
ALTER SYSTEM SET TDE_CONFIGURATION='KEYSTORE_CONFIGURATION=FILE' SCOPE=BOTH;
ADMINISTER KEY MANAGEMENT CREATE KEYSTORE IDENTIFIED BY "<pwd_wallet>";
ADMINISTER KEY MANAGEMENT SET KEYSTORE OPEN IDENTIFIED BY "<pwd_wallet>" CONTAINER=ALL;
ADMINISTER KEY MANAGEMENT SET KEY IDENTIFIED BY "<pwd_wallet>" WITH BACKUP CONTAINER=CURRENT;
ADMINISTER KEY MANAGEMENT CREATE AUTO_LOGIN KEYSTORE FROM KEYSTORE IDENTIFIED BY "<pwd_wallet>";
```
 
4. Añadir en el `tnsnames.ora` del destino una entrada hacia el CDB del Exadata (`EXA_CDB`).
## 3. Usuario y DB link (una vez por CDB origen)
 
En el **CDB$ROOT del Exadata**:
 
```sql
CREATE USER c##migr IDENTIFIED BY "<pwd>" CONTAINER=ALL;
GRANT CREATE SESSION, CREATE PLUGGABLE DATABASE, SYSOPER TO c##migr CONTAINER=ALL;
```
 
En el **CDB$ROOT del destino**:
 
```sql
CREATE DATABASE LINK lnk_exa CONNECT TO c##migr IDENTIFIED BY "<pwd>" USING 'EXA_CDB';
SELECT * FROM dual@lnk_exa;
```
 
## 4. Clonar cada PDB
 
Repetir este bloque para cada PDB.
 
### 4.1 Dejar la PDB origen en solo lectura (Exadata)
 
```sql
ALTER PLUGGABLE DATABASE PDB1 CLOSE IMMEDIATE INSTANCES=ALL;
ALTER PLUGGABLE DATABASE PDB1 OPEN READ ONLY INSTANCES=ALL;
```
 
### 4.2 Clonar (destino)
 
```sql
CREATE PLUGGABLE DATABASE PDB1 FROM PDB1@lnk_exa
  KEYSTORE IDENTIFIED BY "<pwd_wallet_destino>"
  PARALLEL 8;
```
 
- Sin OMF, añadir `FILE_NAME_CONVERT=('+DATAC1/','/u02/oradata/CDBDEST/')` o `CREATE_FILE_DEST='...'`.
- Seguir el progreso con `SELECT opname, sofar, totalwork FROM v$session_longops WHERE sofar < totalwork;`
### 4.3 Abrir y validar (destino)
 
```sql
ALTER PLUGGABLE DATABASE PDB1 OPEN;
SELECT name, open_mode, restricted FROM v$pdbs WHERE name = 'PDB1';
SELECT type, message, action FROM pdb_plug_in_violations
 WHERE name = 'PDB1' AND status <> 'RESOLVED';
```
 
Si el RU de destino es superior al de origen, o la PDB abre en `RESTRICTED`:
 
```bash
$ORACLE_HOME/OPatch/datapatch -verbose -pdbs PDB1
```
 
```sql
ALTER PLUGGABLE DATABASE PDB1 CLOSE IMMEDIATE;
ALTER PLUGGABLE DATABASE PDB1 OPEN;
ALTER PLUGGABLE DATABASE PDB1 SAVE STATE;
```
 
### 4.4 Verificar la clave TDE y rotarla (destino)
 
```sql
ALTER SESSION SET CONTAINER = PDB1;
SELECT key_id, creation_time FROM v$encryption_keys;
ADMINISTER KEY MANAGEMENT SET KEY IDENTIFIED BY "<pwd_wallet_destino>" WITH BACKUP CONTAINER=CURRENT;
```
 
## 5. Post-migración (destino)
 
### 5.1 Objetos y dependencias
 
```sql
ALTER SESSION SET CONTAINER = PDB1;
@?/rdbms/admin/utlrp.sql
SELECT owner, object_type, COUNT(*) FROM dba_objects WHERE status = 'INVALID' GROUP BY owner, object_type;
```
 
- Comparar conteos de objetos e inválidos con los de origen.
- Recrear o ajustar DB links, directories (rutas nuevas de SO), credenciales y jobs con `INSTANCE_ID`.
### 5.2 Servicios y conexiones
 
```sql
ALTER SESSION SET CONTAINER = PDB1;
EXEC DBMS_SERVICE.CREATE_SERVICE('PDB1_APP','PDB1_APP');
EXEC DBMS_SERVICE.START_SERVICE('PDB1_APP');
ALTER PLUGGABLE DATABASE PDB1 SAVE STATE;
```
 
Si hay Oracle Restart, usar mejor `srvctl add service -db CDBDEST -pdb PDB1 -service PDB1_APP`. Después, actualizar TNS o DNS de las aplicaciones al nuevo servidor.
 
### 5.3 HCC
 
Las tablas con Hybrid Columnar Compression dan **ORA-64307** al consultarlas fuera de Exadata. Para este caso lo más simple es clonar tal cual y descomprimir en destino:
 
```sql
-- Tabla
ALTER TABLE app.tabla MOVE ONLINE NOCOMPRESS;
-- Partición
ALTER TABLE app.tabla MOVE PARTITION p1 ONLINE NOCOMPRESS UPDATE INDEXES;
-- Para que las particiones nuevas no se creen con HCC
ALTER TABLE app.tabla MODIFY DEFAULT ATTRIBUTES NOCOMPRESS;
```
 
Repetir la query de HCC del punto 1 hasta que no devuelva filas. Reconstruir los índices `UNUSABLE` y recoger estadísticas de lo que se ha movido. Si hay mucho volumen HCC y falta espacio, otra opción para esa PDB es Data Pump con `TRANSFORM=SEGMENT_ATTRIBUTES:N`.
 
### 5.4 Estadísticas y backup
 
```sql
EXEC DBMS_STATS.GATHER_DICTIONARY_STATS;
EXEC DBMS_STATS.GATHER_FIXED_OBJECTS_STATS;
```
 
- Backup RMAN completo del CDB destino y backup del wallet TDE.
- Dar de alta en OEM y en la monitorización, y actualizar la CMDB.
## 6. Cerrar la PDB en origen
 
Cuando la aplicación esté validada en destino:
 
```sql
ALTER PLUGGABLE DATABASE PDB1 CLOSE IMMEDIATE INSTANCES=ALL;
```
 
Dejarla cerrada, sin borrar, hasta que todas las PDBs estén migradas. Es el rollback: basta con volver a abrirla en lectura-escritura.
 
## 7. Decomiso del Exadata
 
### 7.1 Comprobaciones previas
 
- [ ] Todas las PDBs migradas y validadas por las aplicaciones.
- [ ] Sin conexiones recientes al Exadata: revisar `listener.log` (SCAN y locales) y la auditoría.
- [ ] Ninguna otra base del parque tiene DB links apuntando al Exadata.
- [ ] OEM, backups, GoldenGate, ETL y jobs externos reapuntados o dados de baja.
- [ ] Requisitos de retención revisados.
### 7.2 Pasos
 
1. Si hay que conservar algo, hacer un backup final RMAN de cada CDB **junto con el wallet TDE**. Sin wallet, el backup no se puede leer.
2. Guardar la configuración: spfiles, `srvctl config`, ficheros de red y crontabs.
3. Borrar las PDBs del Exadata:
```sql
ALTER PLUGGABLE DATABASE PDB1 CLOSE IMMEDIATE INSTANCES=ALL;
DROP PLUGGABLE DATABASE PDB1 INCLUDING DATAFILES;
```
 
4. Quitar el Data Guard del Exadata si existe (broker o asociación en la consola OCI).
5. Dar de baja entradas DNS (SCAN, VIPs), reglas de firewall y el usuario `c##migr`.
6. Eliminar recursos:
    - **ExaCC:** en la consola OCI, en este orden: bases de datos y DB homes → VM clusters → VM cluster network → Exadata Infrastructure. Coordinar con Oracle la retirada del rack y el borrado seguro de datos según contrato.
    - **Exadata on-premises:** borrado seguro de discos de celdas y servidores, con certificado de borrado; después, retirada física.
7. Cancelar soporte y suscripción, y reasignar licencias si son BYOL.
8. Actualizar CMDB, diagramas y documentación de guardia.
## 8. Seguimiento
 
| PDB | Servidor/CDB destino | GB | HCC | Clonada | Validada | Origen cerrada |
|-----|----------------------|----|-----|---------|----------|----------------|
| PDB1 | | | | | | |
| PDB2 | | | | | | |
| PDB3 | | | | | | |
 
---
 
## Fuentes
 
**Multitenant y clonación**
 
- [Oracle Multitenant Administrator's Guide 19c (PDF)](https://docs.oracle.com/cd/F19136_01/multi/multitenant-administrators-guide.pdf)
- [Cloning a PDB or Non-CDB](https://docs.oracle.com/en/database/oracle/oracle-database/18/multi/cloning-a-pdb.html): clonación remota por DB link.
- [DBMS_PDB (19c)](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_PDB.html)
- [PDB_PLUG_IN_VIOLATIONS](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/PDB_PLUG_IN_VIOLATIONS.html)
**TDE**
 
- [Managing Keystores and TDE Master Encryption Keys in United Mode](https://docs.oracle.com/en/database/oracle/oracle-database/18/asoag/managing-keystores-encryption-keys-in-united-mode.html)
- [Making the Oracle Keystore Available to the Destination Host (19c)](https://docs.oracle.com/en/database/oracle/oracle-database/19/spmss/making-the-oracle-Keystore-available-to-the-dest-host.html)
**Hybrid Columnar Compression**
 
- [ORA-64307](https://docs.oracle.com/en/error-help/db/ora-64307)
- [Restoring an Exadata HCC Table](https://docs.oracle.com/en/engineered-systems/exadata-database-machine/sagug/restoring-exadata-hybrid-columnar-compression-table.html): `ALTER TABLE ... MOVE ONLINE NOCOMPRESS` fuera de Exadata.
- [Importing and Exporting HCC Tables](https://docs.oracle.com/en/engineered-systems/exadata-database-machine/sagug/importing-and-exporting-exadata-hybrid-columnar-compression-tables.html)
- MOS [Doc ID 2765402.1](https://support.oracle.com/knowledge/Oracle%20Database%20Products/2765402_1.html): ORA-64307 al consultar tablas HCC.
**Parcheo**
 
- MOS [Doc ID 1635482.1](https://support.oracle.com/knowledge/Oracle%20Database%20Products/1635482_1.html): violations tras datapatch en una PDB clonada o enchufada.
**Decomiso de ExaCC**
 
- [Manage VM Clusters (Exadata Cloud@Customer)](https://docs.oracle.com/iaas/exadata/doc/eccmanagingvmclusters.html)
- [Manage VM Cluster Networks](https://docs.cloud.oracle.com/iaas/exadata/doc/ecc-manage-vm-cluster-network.html)
- [Deleting an Exadata Cloud at Customer Instance](https://docs.oracle.com/en/cloud/cloud-at-customer/exadata-cloud-at-customer/exacc/delete-exadata-service-instance.html)
 
