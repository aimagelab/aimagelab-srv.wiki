## Filesystem /homes

`/homes` è il filesystem che contiene le home folders di tutti gli utenti. Ha il più alto grado di protezione disponibile in AImageLab.

**Implementazione:** È implementato in RAID-6, con un disco hot-spare, e connesso a 10Gbps. Viene effettuato, in tempo reale, un backup in MO-27 su una seconda architettura RAID-6 con hot spare.

**Utilizzo:** Questo filesystem va utilizzato per codice e informazioni vitali. Non deve essere utilizzato per lo storage di dataset, checkpoints e informazioni che possano essere riscaricate e/o ricalcolate.

## Filesystem /nas

`/nas` è il filesystem che viene utilizzato per lo storage di dataset e checkpoints. È costituito da una moltitudine di mount point, ciascuno con tipologie di filesystem e dimensioni diverse.

Dal 2019, tutte le nuove posizioni di storage attivate in `/nas` vengono implementate in RAID-6 con disco hot-spare e connesse a 10Gbps. Quelle che non rispettano questi requisiti sono invece in dismissione (vedi sotto).

| Mount point        |  folder | fstype | group      | size             | Note|
|--------------------|---------|    ---|--------------|----|----------------------|
| `/nas/softechict-nas-0`     | `\\softechict-nas-0\softechict-nas-0` | nfs4 | -- | 17 TB | Ad esaurimento.|
| `/nas/softechict-nas-1`     | `\\softechict-nas-1\softechict-nas-1` | nfs4 | -- | 12 TB | Ad esaurimento.       |
| `/nas/softechict-nas-2`     | `\\softechict-nas-1\softechict-nas-2` | nfs4 | -- | 11 TB | :white_check_mark: **Utilizzabile**. |
| `/nas/softechict-nvidia`     | `softechict-nvidia:/mnt/raid` | nfs4 | -- | 2 TB | Vecchio raid softechict-nvidia       |
| `/nas/backups`     | `\\houston\softechict-nvidia` | cifs | administrators | 17 TB | backups softechict-cluster, appoggio dati di amministrazione       |
| `/nas/houston`     | `\\houston\softechict-nvidia` | cifs | houston-users | 22 TB | Ad esaurimento.      |
| `/nas/majinbu`     | `\\majinbu\public` | cifs | majinbu-users | 21 TB | Ad esaurimento.       |
