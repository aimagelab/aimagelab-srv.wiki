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
| Federico Pollastri | fpollastri | dottorandi | aimagelab-srv-00 | 8                    |
| Stefano Pini       | spini      | dottorandi | aimagelab-srv-00 | 9                    |
| Angelo Porrello    | aporrello  | dottorandi | aimagelab-srv-00 | 10                   |
| Matteo Tomei       | mtomei     | dottorandi | aimagelab-srv-00 | 11                   |
| Federico Fulgeri   | ffulgeri   | tesisti    | aimagelab-srv-00 | 12                   |
| Fabio Manganaro    | fmanganaro | tesisti     | aimagelab-srv-00 | 13 |
| Rosario Di Carlo    | rdicarlo | tesisti | aimagelab-srv-00 | 14 |
| Federico Landi    | flandi | dottorandi | aimagelab-srv-00 | 15 |
| --    | -- | -- | softechict-nvidia | 1 |

## Configurazione dei nodi
Gli host contenenti GPU di sviluppo replicano la stessa configurazione di tutti i nodi aimagelab-srv, pur non essendo nodi SLURM. Conseguentemente, vedono il file system `/homes` e `/nas` e utilizzano i module environments (comando `module`) per lo switch tra diverse versioni di CUDA e Anaconda.

## Settare il `CUDA_VISIBLE_DEVICES`
Per evitare di utilizzare GPU assegnate ad altri, consigliamo di settare la variabile d'ambiente `CUDA_VISIBLE_DEVICES`. È importante, però, settarla solo sui nodi di sviluppo (per ora, `aimagelab-srv-00`) per non interferire con SLURM sui nodi di calcolo.

La modalità consigliata (grazie a @berserkrambo) è quella di inserire all'inizio del proprio `~/.bashrc` le seguenti linee:
```
if [ $HOSTNAME = 'aimagelab-srv-00' ]; then
        export CUDA_VISIBLE_DEVICES=<GPU_ID>
fi
```
dove `<GPU_ID>` è l'ID della GPU associata all'utente, come da tabella.

**_N.B._** Va inserito prima del `case` che controlla se la shell attuale è interattiva, cioè:
```
# If not running interactively, don't do anything
case $- in
    *i*) ;;
      *) return;;
esac
```

## Configurazione di PyCharm

### Creazione di un nuovo progetto
Creare un nuovo progetto con una location sul proprio PC.

![](https://github.com/aimagelab/aimagelab-srv/blob/master/assets/development-gpus/1.PNG)

### Configurazione di deployment

Andare in **File->Settings->Build, Execution, Deployment->Deployment**

Cliccare sul simbolo + verde per aggiungere un nuovo server di deployment. Il nome del server è `aimagelab-srv-00.ing.unimore.it`, e il type è `SFTP`.

![](https://github.com/aimagelab/aimagelab-srv/blob/master/assets/development-gpus/2.PNG)

Aggiungere le informazioni di connessione, come segue. Utilizzate il vostro username e la vostra password di Aimagelab-srv. Potete scegliere di salvare la password.

![](https://github.com/aimagelab/aimagelab-srv/blob/master/assets/development-gpus/9.PNG)

Nel tab **Mappings** collegate la path locale del progetto con la path remota (ad es., una folder nella vostra home)

![](https://github.com/aimagelab/aimagelab-srv/blob/master/assets/development-gpus/3.PNG)

Se serve, potete escludere la copia di alcuni file dal tab "**Excluded Paths**".

Nella stessa scheda, selezionate questa configurazione di Deployment come quella di default, utilizzando l'ultimo pulsante della riga in cui è presente il + verde (diventerà in grassetto).

Nella scheda **Options** (sotto **Deployment**), controllate che il valore del campo "Upload changed files automatically to the default server" sia "Always", in modo che i file locali siano sempre sincronizzati con quelli remoti.

![](https://github.com/aimagelab/aimagelab-srv/blob/master/assets/development-gpus/4.PNG)

Cliccate su "Apply".

### Configurazione interprete remoto
Passate poi alla scheda "**Project interpreter**" e aggiungete un nuovo project interpreter cliccando sul simbolo della ruota dentata. Scegliete "SSH Interpreter", "New server configuration", e inserite host e username come prima.

![](https://github.com/aimagelab/aimagelab-srv/blob/master/assets/development-gpus/5.PNG)

Nella schermata successiva, inserite poi la password.

Selezionate l'interprete: utilizzate `/usr/local/anaconda2/bin/python` per Anaconda2, o `/usr/local/anaconda3/bin/python` per Anaconda3 (questi sono gli equivalenti di `module load anaconda2` e `module load anaconda3`). In alternativa, inserite il path di un vostro virtualenv.

Aggiornate anche le sync folders come sopra.

![](https://github.com/aimagelab/aimagelab-srv/blob/master/assets/development-gpus/6.PNG)

Cliccate OK e uscite dai Settings. PyCharm impiegherà qualche minuto per sincronizzarsi con il server.

### Debugging
A questo punto, potete creare un file Python e debuggarlo. Dovreste vedere correttamente le informazioni di debug:

![](https://github.com/aimagelab/aimagelab-srv/blob/master/assets/development-gpus/7.PNG)