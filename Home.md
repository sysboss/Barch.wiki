|![Barch](http://i047.radikal.ru/1404/d8/1c7526ebae24.png) | An open source lvm snapshot and backup utility for linux based systems.  Barch conducts automatic and predefined filesystem recognition. Supports full/incremental or hourly,daily,weekly backup formats. Based on dd, rsync, rsnapshot and duplicity. |
| ------ | ----------- |
***
**Contents:**
*    1.  [Installation](#installation)  
*    2.  [Usage and maintenance](#usage-and-maintenance)  
*    3.  [Documentation](#documentation)  
        3.1  [Introduction - How it works?](#introduction---how-it-works)  
        3.2  [Configuration](#configuration)  
        3.3  [Custom definitions](#custom-definitions)  
*    4.  [Initiate and schedule backups](#initiate-and-schedule-backups)  
*    5.  [Monitoring](#monitoring)  
*    6.  [FAQ: Problems resolution](#faq-problems-resolution)  
  
***
# Installation #
Clone files to some temporary folder on target host then run:  
```
git clone git@github.com:sysboss/Barch.git
./INSTALL
```
Follow the installer instructions.  

# Usage and maintenance #
Once configuration complete, check barch.conf syntax with:  
> barch --syntax  

Before the first execution it's highly recommended to create a test volume to verify correct execution
and prevent data corruptions or any other damage!

That could be done by running Barch with _--only_ option, to initiate single specified volume backup and _--discover_ flag to skip actual backup, as shown:  
> barch -i hourly --verbose --discover -o testLVname  

Verbose mode will help you see the full backup flow. --debug flag can be also added to get even more output. In case of any failure or warning, see problems resolution section below.

# Documentation #
## Introduction - How it works? ##
Barch conducts LVM incremental backups by discovering entire hierarchy of each logical volume (such as partitions, filesystems and even another LVM structure).  

Before backup, Barch creates a snapshot of the target LV and mount it to a temporary mount point. This method allows the backup tool to sync changes (increments) between the last backup and the current state.  

Barch is written in Perl and depends on duplicity, rsnapshot, rsync and kpartx. Please make sure this tools installed.

## Configuration ##
In the install process, the config file with default settings can be found at /etc/barch/barch.conf.
The following settings could be adjusted according your needs:

### Section 1: Global Environment ###
```
  [global]
      facility  = deamon
      pidfile   = /var/run/barch.pid
      lockfile  = /var/lock/barch.lock
      work_dir  = /var/cache/barch
      report    = /var/cache/barch/status
```

facility - syslog facility<br />
report   - report file contains information regarding each LV, such as backup status, last backup date etc.
           used be monitoring.pl tool to check backups.

### Section 2: Default backups behavior ###
```
  [default]
      # instance name. hostname is used by default
      #instance  = name
                   instance name used as prefix. hostname will be used by default.


      # Handle DRBD
      # check if LV is a drbd device (true/false)
      check_drbd  = false
      # drbd states to backup Primary/Secondary/any
      #drbd_state  = Primary

      # LV locking
      lvlock_dir  = /var/lock/barch
```

lvlock_dir - will contain lock files for each LV.
           In case you have DRBD cluster, make an OCFS mount of this directory on all machines to prevent parallel backup from more than one machine.
```
      # Handle LVM
      # Backup logical volume if contains LVM structure inside
      backup_lvm  = false
```
***
**Notice** Before setting 'true', verify that there is not VG names conflict between the local LVM and the inner LVM name.
***
```
      # Backup tools
      # enable it to use multiple backup tools (true/false)
      mixed_mode  = false
```
mixed_mode - allowes to overwrite default backup tool using custom.conf
```
      # default backup tool (duplicity/rsnapshot)
      # could be overwritten by custom.conf if mixed_mode = true
      backup_tool = duplicity

      # skip filesystem types
      skip_always = swap|luks
```
### Section 3: LVM snapshots behavior ###
```
  [snapshots]
      # snapshot size
      snap_size = 10G
                  Snapshot size in MB
                  Will be used to store further LV changes. Read lvm snapshot procedure for more reference.
      snap_dir  = /usr/local/backup
                  Destination backup folder
                  ** used for rsnapshot and dd
                  Most likely NFS or ISCI mount from NAS or similar storage server.
```
### Section 4: Backup tools configuration ###
```
  ### -> rsnapshot
  [retain]
      # default rsnapshot config file
      config  = /etc/barch/rsnapshot.conf
      hourly    = 2   Amount of hourly backups to keep
      daily     = 7   Amount of daily backups to keep
      weekly    = 4   Amount of weekly backups to keep
      monthly   = 2   Amount of monthly backups to keep
      yearly    = 1   Amount of yearly backups to keep

  ### -> duplicity
  [duplicity]
      # Perform a full backup every
      full              = 1W
      # Number of retries to make on errors before giving up
      retries           = 6
      # Delete all backup sets older than the given time
      remove_older_than = 2W
      # public GPG key ID
      encrypt_key       = 3***C**6
      encrypt_pass      = ****************************************
```
encrypt_key  - is the gpg key 'sub' taken from gpg --list-keys  
encrypt_pass - password of the gpg key 
```
      # Destination backup folder
      remote_snap_dir   = scp://barch@backupserv.highland.local//usr/local/backup
                          ftp://user[:password]@other.host[:port]/some_dir
                          scp://user[:password]@other.host[:port]/some_dir
                          file:///some_dir
                          ssh://user[:password]@other.host[:port]/some_dir

      # Change the volume size to number Mb. Default is 25Mb.
      volsize           = 250

      # --allow-source-mismatch parameter (allow/deny)
      source_mismatch   = deny
                          Allow this if you VL is drbd member to allow any host to backup it.

      # Do not backup again if less than ___ sec passed
      not_if_less_than  = 43200
```

dd is a default tool to backup NTFS or unsupported filesystems.  
This could be done to a local folder/mount or over SSH.
```
  ### -> dd
  [dd]
      # target storage
      # set false to backup to local directory
      dd_over_ssh      = true

      # remote storage
      remote_server    = barch@backupserv.highland.local
      remote_snap_dir  = /usr/local/backup

      # local storage (if dd_over_ssh is false)
      #local_dd_snapdir = /usr/local/backup

      # NTFS backup cycle (hourly,daily,weekly,monthly)
      bc_ntfs  = weekly
      # unsupported filesystems backup cycle (hourly,daily,weekly,monthly)
      bc_unkwn = weekly

### -> ssh
[ssh]
    # ssh credentials to remote storage
    user     = backup
    server   = x.x.x.x
    path     = /usr/local/backup
```
ssh - used to create sub-folders on backup server.

### Section 5: Advanced settings ###
```
  [advanced]
      # parallel execution
      max_forks = 2
      cpu_nice  = CPU usage priority
                  Can range from -20 to 19, where lower numbers mean higher priority
      io_nice   = IO usage priority
                  Can range from 0 to 7, where lower numbers mean higher priority
      custom    = Custom specifications file location
                  Will be described later
```

## Custom definitions ##
This config file should contain custom specifications for more advanced filesystem types, such as ocfs2.  
Example below, shows how custom.conf file can be used to define OCFS2 (Oracle Cluster File System 2) backup procedure.

Use this config to exclude volumes from backup procedure by setting backup = false under relevant lv name.
```
    [LV-NAME]
        backup     = true/false. False - do not backup.
        fs_type    = Filesystem type (ext4, ntfs, ocfs etc.)
        mount_opt  = Mount options
        pre_mount  = Pre mount script. none - if not required.
        post_mount = Post mount script. none - if not required.
```
backup - flag defines if LV should be backed up. If set to false, Barch will skip this LV.  
         No other flags required in this case.

fs_type   - defines filesystem type (eg. ext4, ntfs, ocfs).  

mount_opt - default Linux mount command parameters.  

pre_mount - pre-mount script file path. Set 'none' if not required.  

# Initiate and schedule backups #
To start the whole backup cycle, run the deamon process - barchd.  
` ./barchd`

If deamon is running, all you left to do it add crontab jobs to schedule the backups.  
Add the following lines to root user's cron:
```
 0 0 * * *       /etc/barch/scheduler daily > /dev/null
 1 2 * * 0       /etc/barch/scheduler weekly > /dev/null
 1 5 1 * *       /etc/barch/scheduler monthly > /dev/null
 1 8 1 1 *       /etc/barch/scheduler yearly > /dev/null
```
# Monitoring #
Backup monitoring script is also included. Found at /etc/barch/monitor.pl  
Usage:
```
./monitoring.pl [OPTIONS ...]

Options:
    -h | --help         shows this help menu
    -v | --verbose      verbose mode
    -u | --unit         set default unit to 1 day (24H)

    -W | --warn         sets warning level since last backup in seconds  (default: 86400)
    -C | --crit         sets critical level since last backup in seconds (default: 108000)
```
By default, will monitor backup jobs status and verify that every LV was backed up in last 24H (86400 sec).

# FAQ: Problems resolution #
Fell free to contact me if you have any questions. Answers will be published here.