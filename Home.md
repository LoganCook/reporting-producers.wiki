## Producers

Currently we support the following producers. More will be added.

### Base Linux Producer
* load
* mem
* network
* cpu
* df

### zfs Producer
* io
* kstat
* list

### libvirt Producer
* instance

### Torque log Producer
* accounting
* server
* mom

### xfs Producer
* quota report

### nfs Producer
* client mount stats

### hcp Producer
* hcp chargeback

## Producers Matrix

| Source Group | Producers | Kafka Topic |
| ------------- |-------------|-----|
| Nectar compute node | <ul><li>linux</li><li>zfs</li><li>libvert</li></ul> | nectar |
| HPC | <ul><li>linux</li><li>Torque log</li><li>nfs</li></ul> | hpc |
| Storage/NFS server | <ul><li>linux</li><li>xfs</li><li>hcp</li></ul> | storage(?) |


## Known issues

* if the ip of the server changes, need to restart the producer since the ip may be cached.
* sometimes the producer generates zero-byte files and that will upset the pusher. Nagios will report a CRITICAL state for this. The fix is to delete the zero-byte files. 

    [root@sched shundezh]# find /var/lib/reporting-producer/cache/ -ls
    9572495    4 drwxr-xr-x   4 root     root         4096 Nov 16 15:26 /var/lib/reporting-producer/cache/
    9962035   52 drwxrwxrwx   2 root     root        53248 Nov 26 15:31 /var/lib/reporting-producer/cache/nfs
    9968734    0 -rw-rw-rw-   1 root     root            0 Nov 26 11:54 /var/lib/reporting-producer/cache/nfs/c053efa5-bfac-4e56-93e4-69f9f982313e
* Tizard PBS and XFS producers run on Python 2.6. So any features required by these two should pass Python 2.6 test by Travis.