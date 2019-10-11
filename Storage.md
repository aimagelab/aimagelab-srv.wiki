## Filesystem /homes

`/homes` è il filesystem che contiene le home folders di tutti gli utenti. 

** Implementazione ** È implementato in RAID-6, con un disco hot-spare, e connesso a 10Gbps. Viene effettuato, in tempo reale, un backup in MO-27 su una seconda architettura RAID-6 con hot spare.

**Utilizzo:** Questo filesystem va utilizzato per codice e informazioni vitali. Non deve essere utilizzato per lo storage di dataset, checkpoints e informazioni che possano essere riscaricate e/o ricalcolate.

## Filesystem /nas

Si consiglia di 

| Mount point        |  folder | fstype | group      | size             | Utilizzo |
|--------------------|---------|    ---|--------------|----|----------------------|
| `/nas/softechict-nas-0`     | `\\softechict-nas-0\softechict-nas-0` | nfs4 | -- | 17 TB | Datasets, checkpoints. Ad esaurimento.|
| `/nas/softechict-nas-1`     | `\\softechict-nas-1\softechict-nas-1` | nfs4 | -- | 12 TB | Datasets, checkpoints. Ad esaurimento.       |
| `/nas/softechict-nas-2`     | `\\softechict-nas-1\softechict-nas-2` | nfs4 | -- | 11 TB | Datasets, checkpoints       |
| `/nas/softechict-nvidia`     | `softechict-nvidia:/mnt/raid` | nfs4 | -- | 2 TB | Vecchio raid softechict-nvidia       |
| `/nas/backups`     | `\\houston\softechict-nvidia` | cifs | administrators | 17 TB | backups softechict-cluster, appoggio dati di amministrazione       |
| `/nas/houston`     | `\\houston\softechict-nvidia` | cifs | houston-users | 22 TB | dataset, archiviazione. Ad esaurimento.      |
| `/nas/majinbu`     | `\\majinbu\public` | cifs | majinbu-users | 21 TB | dataset, archiviazione. Ad esaurimento.       |
