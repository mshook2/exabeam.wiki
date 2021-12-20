Welcome to the exabeam wiki!

Troubleshooting:

Checking for errors:

1. `data/logs/error.log`
2. `/ERROR`
3. `N` & `n` - end of file.

Checking test fetch query:

1. `/scripts/20200924/`
2. `opt/exabeam/scripts/output/20210630`

Other paths:

1. `/opt/exabeam/data/input/setup`
2. `hfs -ls /opt/.../...`
3. `hfs -text`

View syslog for the past hour:

1. `/opt/exabeam/data/input/rsyslog`
2. `/data/logs/common/eds`
3. `grep -i "error" eds.log`
4. Edit the eds timeout: `tail -f eds.log`
5. `/opt/exabeam/input/2021-07`
6. 'hfs -text`

Check for space issues:

1. `less ../exabeam_installer/`
2. `docker ps | grep zoo`
3. `uptime`
4. `cd data/logs`
5. `grep -ir outof*`

Reload Martini:

1. `martini_config_reloading.py`

Check EDS logs:

1. `vi data/logs/common/eds/eds.log`
2. `vi config/common/eds/custom/eds-overrides.conf`
3. `cd data/context/domains/""`

Grab sample log files::

1. `hdfs -ls /opt/exabeam/data/input/setup/<date>`

Edit User Labels:

1. parser: `s-o365-dlp-alert-1`
2. `/exabeam/config/default/<parser-config-name>`

Custom Parsers:

1. `config/custom`
2. `parsers.conf`
3. new parser = `s-o365-dlp-alert-1`

New Parser List:

* `symantec-app-alert`
* `syslog-symantec-dlp-alert-1`
* `syslog-symantec-dlp-alert-email`
* `syslog-symantec-dlp-alert-cloud`
* `syslog-symantec-dlp-alert-web`
* `windefendera-atpalerts-1`
* `s-o365-dlp-alert-1`

Logs:

* `/opt/exabeam/data/logs`
* `Exabeam-web-commmon-health.log`

Check front-end Health:

1. `docker ps`
2. `systemctl -eu exabeam-web-common`

Check Version:

1. `docker ps`
2. `cd /opt/exabeam/exabeam_installer`
3. `less version.yml`
4. `exabeam-anayltics-status`
5. `tail -f /opt/exabeam/data/log/exabeam.log`
6. `jf Exabeam-anayltics-engine`


Exabeam Support - Connor Sweeney (exabeam engineer)

1. `exabeam-analytics-start`
2. `lime-status`
3. `date; lime-stop; sleep 30; lime-start; date`
4. `lime-status`
5. `less /opt/exabeam/data/logs/exabeam.log`
6. `lime-stop && lime-start`
7. `jf analytics-a`
8. `everything-start`
9. `jf exabeam-analytics-ui`

Pre-check for Upgrade:

1. `opt/exabeam_installer/init/`
2. `./exabeam-multinode-deployment.sh`

Mouton Report:

1. scripts directory: `config.conf`
2. `screen -LS mouton`
3. `./mouton_client_1_4 --config config.conf`
4. CTRL + A - lets go, 'd' - detaches/gets out
5. `screen -r <#>`
6. `tail -f screenlog.0`

Mongo Queries:

1. `cd config/default/`
2. `mongo`
3. `use event_db`
4. `show collections`
5. `db.alias_collection.findOne()`
6. `db.events_20211029_m.find({_id:"<event-id>"}).pretty()`


