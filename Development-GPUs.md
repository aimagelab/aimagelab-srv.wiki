AImageLab mette a disposizione GPU di sviluppo utilizzabili tramite debugging remoto.

## Assegnamento di una GPU di sviluppo
Per richiedere l'assegnazione di una GPU di sviluppo, aprire una nuova issue in questo repository. Possono fare richiesta personale strutturato, assegnisti, dottorandi e tesisti che non abbiano una GPU di sviluppo sul proprio PC.

| Nome e cognome     | username   | group      | host             | CUDA_VISIBLE_DEVICES |
|--------------------|------------|------------|------------------|----------------------|
| Lorenzo Baraldi    | lbaraldi   | assegnisti | aimagelab-srv-00 | 0                    |
| Marcella Cornia    | mcornia    | dottorandi | aimagelab-srv-00 | 1                    |
| Davide Abati       | dabati     | dottorandi | aimagelab-srv-00 | 2                    |
| Andrea Palazzi     | apalazzi   | dottorandi | aimagelab-srv-00 | 3                    |
| Riccardo Gasparini | rgasparini | assegnisti | aimagelab-srv-00 | 4                    |
| Fabio Lanzi        | flanzi     | assegnisti | aimagelab-srv-00 | 5                    |
| Federico Bolelli   | fbolelli   | dottorandi | aimagelab-srv-00 | 6                    |
| Michele Cancilla   | mcancilla  | assegnisti | aimagelab-srv-00 | 7                    |
| Federico Pollastri | fpollastri | tesisti    | aimagelab-srv-00 | 8                    |
| Stefano Pini       | spini      | tesisti    | aimagelab-srv-00 | 9                    |
| Angelo Porrello    | aporrello  | assegnisti | aimagelab-srv-00 | 10                   |
| Matteo Tomei       | mtomei     | tesisti    | aimagelab-srv-00 | 11                   |

## Configurazione dei nodi
Gli host contenenti GPU di sviluppo replicano la stessa configurazione di tutti i nodi aimagelab-srv, pur non essendo nodi SLURM. Conseguentemente, vedono il file system `/homes` e `/nas` e utilizzano i module environments (comando `module`) per lo switch tra diverse versioni di CUDA e Anaconda.

## Configurazione di PyCharm
[TODO]

È importante non settare il `CUDA_VISIBLE_DEVICES` nel proprio `.bashrc`, poiché interferirebbe con il meccanismo di assegnamento delle GPU di SLURM.