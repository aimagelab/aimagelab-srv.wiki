Aimagelab-srv automatically builds Pytorch pip wheels from the official Github repository every week.

## How to use this service
Wheels are built and placed, every monday morning, inside:

`/homes/lbaraldi/pytorch_builder/whl`

At present, we build for Python 2, 3.5 e 3.6 and CUDA 8.0.

```
torch-1.0.0-cp27-cp27mu-linux_x86_64.whl   # Python 2
torch-1.0.0-cp35-cp35m-linux_x86_64.whl    # Python 3.5
torch-1.0.0-cp36-cp36m-linux_x86_64.whl    # Python 3.6
```

To install a wheel, just select the one appropriate for your Python version and run:

```
pip uninstall -y torch  # facciamo pulito
pip install --user  /homes/lbaraldi/pytorch_builder/whl/whl_name.whl
```

## How does it work
The code of the builder lives inside `/homes/lbaraldi/pytorch_builder/build_all.sh`.

A crontab owned by `administrator` on `aimagelab-srv-login` creates and submits a SLURM job which calls the script:

```
administrator@aimagelab-srv-login:~$ crontab -l
0 0 * * MON cd /homes/lbaraldi/pytorch_builder; srun -J pytorch_builder -o log.txt build_all.sh
```

## Troubleshooting and support
A log file is written to `/homes/lbaraldi/pytorch_builder/log.txt`, which may be used as a first resource for troubleshooting.

The service is maintained by Lorenzo Baraldi (lorenzo.baraldi@unimore.it). In case anything does not work, drop him a line.