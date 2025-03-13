For many years the Rec model server process has run on a Google Cloud VM.

The VM hosts the endless process started by `natcap.invest.recreation.recmodel_server.execute`.  
See `invest/scripts/recreation_server/launch_recserver_twitter.sh` for starting the process.

The VM was setup following the steps detailed in `invest/scripts/recreation_server/setup_vm.sh`.  
It may be best to run the commands in this shell script interactively.

VM Details:
-----------
* GCP Project: NatCap Servers
* Name: recreation-server-3
* CPUs: 2
* Memory: 7.5 GB
* Boot Disk: 20 GB
* Additional Disk: 200 GB
* OS: Debian 12 bookworm

