## Filesystem /nas

| Mount point        |  folder | fstype | group      | size             | Utilizzo |
|--------------------|---------|    ---|--------------|----|----------------------|
| `/nas/houston`     | `\\houston\softechict-nvidia` | cifs | houston-users | 20 TB | dataset, archiviazione       |
| `/nas/majinbu`     | `\\majinbu\public` | cifs | majinbu-users | 20 TB | dataset, archiviazione       |
| `/nas/softechict`     | `\\softechict-nas-0\aimagelab-srv` | cifs | majinbu-users | 20 TB | Temporaneo (per failure majinbu)       |
| `/nas/softechict-nvidia`     | `softechict-nvidia:/mnt/raid` | nfs4 | -- | 2 TB | Vecchio raid softechict-nvidia       |
| `/nas/backups`     | `\\houston\softechict-nvidia` | cifs | administrators | 20 TB | backups softechict-cluster, appoggio dati di amministrazione       |
