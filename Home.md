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
2. `docker ps | grep zoo'
3. uptime
4. `cd data/logs`
5. `grep -ir outof*`
