# Google Cloud VM
For many years the Rec model server process has run on a Google Cloud VM.

The VM hosts the endless process started by `natcap.invest.recreation.recmodel_server.execute`.  

> [!IMPORTANT]
See `invest/infrastructure/recreation_server/README.md` for details on how the VM was setup
and how to do common maintenance operations.

## Infrastructure History
### 15 December 2026
`recreation-server-3`, which was serving clients on versions 3.15.0 - 3.18.0 is now permanently offline.
No client had used this server since at least November 2nd (that's as far back as the logfile goes).
We decided to shut it down to minimize our attack surface.

### October 2026
We now use ansible to setup and maintain the production VM.  
See `invest/infrastructure/recreation_server/README.md`

`recreation-server-3` ~~is still online~~, but only serving invest clients on versions 3.15.0 - 3.18.0, see below.
If this process dies we may not want to restart it. We were supporting these older versions because in 3.19.0 
we changed something about the data transfer interface, so we needed a compatible server dedicated to these older clients.
At this point, if this server process fails, maybe we just tell people they need to update to a new client.

### March 2025
`recreation-server-3` is running ~~two~~ one `recmodel_server` process:
#### ~~A pre-3.15.0 version~~ This version is no longer running.
* process is started using `/usr/local/recreation-server/launch_recserver.sh`
* uses a `natcap.invest` installation in conda env: /usr/local/recreation-server/invest/env
* logs to `/usr/local/recreation-server/nohup_recmodel_server.txt`
* writes local cache data to `/usr/local/recreation-server/recserver_cache_py36`
* `cron_find_rm_cached_workspaces.sh`: a cron job for deleting week-old workspaces from `recserver_cache_py36`.
#### 3.15.0 - 3.18.0 - all resources are under `/usr/local/recreation-server/invest_3_15_0/`
* `invest/` is a clone of the invest repo. `invest/env` is a mamba environment with invest installed
* `server/` is a workspace for,
  + `volume/`: a `gcs-fuse` mounted GCS bucket (see Data section below)
  + `flickr/`: a local directory containing a build of the global flickr quadtree.
  + `flickr/local`: a local cache workspace for flickr quadtree queries
  + `twitter/`: a local directory containing just the index of the global twitter quadtree.
  + `twitter/local`: a local cache workspace for twitter quadtree queries
  + `pyro.log`: a logfile for the server process
* `invest/scripts/recreation_server/launch_recserver.sh` starts the `recmodel_server` process.
* `server/cron_find_rm_cached_workspaces.sh`: a cron job for deleting week-old workspaces from `flickr/local` and `twitter/local`.
  + This is a local copy of `invest/scripts/recreation_server/cron_find_rm_cached_workspaces.sh`
#### ~~3.19.0 - ?~~ No longer runs, it was replaced by the setup described in `invest/infrastructure/recreation_server/README.md`
* all resources are also under `/usr/local/recreation-server/invest_3_15_0/`
* This process shares all the same resources as the 3.15.0 - 3.18.0 process, except,
  + `natcap.invest` is installed into `invest_3_19_0/env` from source code in `invest_3_19_0`. Currently, this installs `davemfish/bugfix/REC-1950-smaller-data-transfers`.
  + `invest_3_19_0/scripts/recreation_server/launch_recserver.sh` starts the `recmodel_server` process.
  + The server logs to `server/pyro_invest319.log`
* Cache workspaces for this server are the same as for the 3.15.0 - 3.18.0 server, so the same cron job will clear them.


# Data
The recmodel server process depends on two large datasets, geotagged Flickr metadata, and geotagged twitter metadata.  
`recmodel_server.py` is designed to build a filesystem-based quadtree spatial index from each dataset. Whenever the server process starts, it checks for existing quadtrees on the filesystem, and rebuilds from the raw data if needed & available.

**Since version 3.15.0**, we also use the twitter dataset, which is roughly 100 times larger. So large that it is not feasible to have the `recmodel_server` process build the quadtree on the VM described above. Instead, the quadtree was constructed on Sherlock and then copied to a GCS bucket. The VM running the `recmodel_server` mounts this bucket using `gcs-fuse`, and the args_dict passed to `recmodel_server.execute()` points to the quadtree index file (pickle) on the mounted volume.
* GCS Bucket: `natcap-recreation`
* The quadtree index file: `natcap-recreation/twitter_quadtree/global_twitter_qt.pickle`
* indexes ~20 billion points
* `invest/scripts/recreation_server/build_twitter_quadtree.sh` (SLURM script)
* `invest/scripts/recreation_server/build_twitter_quadtree.py` (quadtree construction)
* `invest/scripts/recreation_server/copy_quadtree_to_gcs.sh` (copy files from Sherlock scratch to GCS)
* This bucket now also contains the Flickr CSV file mentioned above and the quadtree for the CSV
* The flickr quadtree index file: `natcap-recreation/flickr/d2162b90872e7a28_fast_hash.pickle`

**Before version 3.15.0**, we only used the Flickr dataset. A copy of this data lives locally on some VMs:
* /usr/local/recreation-server/photos_2005-2017_odlla.csv (and compressed: photos_2005-2017_odlla.tgz)
* 320 million points
* EDIT: none of the active servers use these data. They could be safely removed from any VM because we also store them on GCS (see above).