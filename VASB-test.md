# VASB Upgrade from Oracle 10g R2 32bit to R2 64bit

## Introduction
The purpose of this upgrade is to put into production an Oracle 10gR2 64 bit Server version of VASB.

This newer version of Oracle is an incremental step from the current Oracle Oracle database 10g Release 2 32 bit server, towards the goal of running VASB on Oracle 10gR2 64 bit, and then a consolidation of VASB and VASB2 on Oracle10gR2 64bit.

Once both VASB and VASB2 are consolidated on the same server, then they will be consolidated into the same database, and subsequently upgraded to Oracle 12 (by a procedure to be decided).

## Project Roadmap

At the commencement of this procedure there are 6 databases

*  VASB1r2 ((VASB1r2 192.168.49.24)) - Primary main database for VASB with O10gR2 32bit installed

*  VSB1stb2 ((VASB1stb2 192.168.49.245)) - Standby database for VASB

*  VASB1stb ((VASB1x64 192.168.49.152)) - Standby database for VASB

*  VASB2b ((VASB2b 192.168.49.23)) - Primary additional database for VASB2

*  VSB2stb2 ((VASB2-prod 192.168.49.153))- Standby database for VASB2 

*  VASB2stb ((VASB2-edm 192.168.49.8)) - Standby database for VASB2

After the successful completion of this procedure there are 6 databases 

*  VASB164 ((VASB164 192.168.49.245)) - Primary main production database for VASB
*  VASB1stb - Standby database for VASB, will be created

*  VASB1r2 - Primary main database for VASB 32 bit, waiting for shutdown

*  VASB2p ((VASB2-prod 192.168.49.153)) - Primary additional database for VASB2

*  VASB2stb - Standby additional database for VASB2 will be created. 

*  VASB2b - Primary additional database for VASB2, waiting for shutdown

If the procedure fails there will be 6 databases

*  VASB1r2 - Primary main database for VASB with O10gR2 32bit installed

*  VSB1stb2 - Standby database for VASB, will be created for next upgrading

*  VASB1stb - Standby database for VASB

*  VASB2b  - Primary additional database for VASB2

*  VSB2stb2 - Standby database for VASB2, will be created for next upgrading 

*  VASB2stb - Standby database for VASB2

 | Estimated Completion Date | Task                                                                                                     | Duration | 
 | ------------------------- | ----                                                                                                     | -------- | 
 | July 27 2014              | Shut down Banff                     
  | 5 min    | 
 | July 27 2014              | [#Regression Test](#Regression Test)                                                                     | 1 hour   | 
 | July 27 2014              | [#Upgrade vsb1stb2 from Oracle 10gR2 32bit to 64bit](#Upgrade vsb1stb2 from Oracle 10gR2 32bit to 64bit) | 2 hours  | 
 | July 27 2014              | [#Regression Test](#Regression Test)                                                                     | 2 hour   | 
 | July 27 2014              | if Regression passes then [#Completion](#Completion) otherwise [#Failure](#Failure)                      | 30 min   | 
## Milestones

### Upgrade vasb1stb from Oracle 10gR2 32 bit to Oracle 10gR2 64bit
#### Shut Down Production Database VASB

Monitor alert in vasb1r2 until the new log is applied. 

In VASB1r2:

* Shut down database (this will cause the archive logs to be flushed to both standby databases)
Send the following command to the primary several(8) times until all redo log files archived. 

        :::plSQL
        alter system switch logfile;
        alter system archive log all;


NOTE: if you get an error in the ''alter system'' command then you will need to [manually recover](manualrecoverarchive) the archive log. Otherwise proceed to the next section.

Once you see an Alert on VASB1stb2 that has these messages 'Media Recovery Log /PATH/vasb_SEQUENCE#.arc' and 'Media Recovery Waiting for thread 1 seq# SEQUENCE#+1' (The SEQUENCE# is the latest sequence number in vasb1r2.) then shutdown VASB1r2.

        :::plsql
        alter system set log_archive_dest_3=''; 
        shutdown immediate;

        :::SHELL
        lsnrctl stop

At this point vasb1stb2 is an up to the last second copy of VASB, however it is still a "STANDBY" Database. We need to convert it to a primary database (see procedure below).

#### Shut Down Production Database VASB2

In vasb2b:
Send the following command to the primary several(4) times until all redo log files archived. 

        :::SQL
        alter system switch logfile;
        alter system archive log all;


Monitor the alert log on the vsb2stb2 server until a new log is recovered in vsb2stb2. The messages are similar to those from shutting down VASB, but with different PATH and file names. For vasb2 the archive log file names are like ''1_SEQUENCE#_767461049.dbf''. When you see these alerts execute the following code:

        :::SQL
        alter system set log_archive_dest_3=''; 
        shutdown immediate;
        exit;

        :::SHELL
        agentctl stop
        lsnrctl stop

At this point VSB2stb2 is an up to the last second copy of VASB2b, however it is still a "STANDBY" Database. We need to convert it to a primary database (see procedure below).

#### Renaming the Databases

*  Remark out the name entries for vsb1stb2 and vsb2stb2 in tnsnames.ora on VASB1r2 and VASB2b, so that neither databases will attempt any further communication with their standby -- these standby databases are being converted to full primary database status.

*  On VSB1stb2 and VSB2stb2 change the name entries for VASB and VASB2 to 192.168.49.245 and 192.168.49.153, respectively in tnsnames.ora -- to their own perspective VASB and VASB2 are now renamed to VASB and VASB2.

#### Activating the new VASB2 Database

VASB2 is required by VASB in order for convert VASB164 to 64 bit successfully.

Execute the following on VSB2stb2.

        :::sh
        cd ~/scripts

        :::PLSQL
        @preFailover.sql
        @finishForce.sql
        @failover.sql
        shutdown immediate
        create spfile from pfile='$ORACLE_HOME/dbs/initbilling-p.ora';
        startup


Now the server previously called ''vsb2stb2'' is running as VASB2 and has a unique_name=vasb2p.

#### Convert VSB1stb2 to Oracle 10gR2 64 bit

In vasb1stb2 (i.e. the new VASB):

Now the following scripts can be run one after another if there is no error shows up:

        :::BASH
        cd ~/scripts
        bash preFailover.sh
        bash finishForce.sh
        bash failover.sh


        :::PLSQL
        shutdown immediate

Change the default boot to 0:

        :::SH
        su -
        vi /boot/grub/grub.conf
        reboot;exit


After the machine up the log into the 64 bit OS.

        :::BASH
        cd scripts
        bash startup.sh
        bash preupgrade.sh
        bash upgrade.sh
        bash mig32-64.sh
        bash post-java.sh
        bash post-upgrade.sh

#### Check the Archive Logs

On the new VASB and VASB2 it is necessary to confirm that the redo logs are archived properly.
Execute the following code:

        :::PLSQL
        archive log list;


Execute the following code in order to confirm that the logfile is being archived:

        :::plsql
        alter system switch logfile;


In the alerts a message saying 'advanced to log sequence' should be shown, otherwise this means there is a problem with the logfile configuration and it must be fixed.

Proceed to the Test Protocol.

### Regression Test

Some suite of tests that produce a result before the upgrade procedure which can be compared to the same tests run after the upgrade procedure. The test results should be identical if the upgrade is successful. 

Regression test should consist of an SQL script that can be run before and after the process by Le.

Jesse should provide Le with an SQL script for some BANFF related tests that would convince Jesse that the upgrade process has been successful.  Le will also write some tests that check to ensure the data has been transferred faithfully.

Regression test should also include checking to see if BANFF appears to be working properly according to Jesse's best judgement.
### Completion

Final steps to bring the new fully tested and certified Database into production.

* Put BANFF back into production using the new database IP addresses.

* Make fresh Rman backups level0 for both new VASB(VASB164) and VASB2(VASB2p) databases.

* Create new standby databases for VASB and VASB2. This may be done on the next days.

* Re-establish Backup procedures on new databases. This may be done on the next days.

* Remark out of the line for all rmanbackupL?.sh task in crontab for vasb1r2 and vasb2b.

### Failure

In the case of ANY unforseen error that can't be fixed immediately, the entire procedure must be aborted as follows: 

Regression test should also include checking to see if BANFF appears to be working properly according to Jesse's best judgement.
### Completion

Final steps to bring the new fully tested and certified Database into production.

* Put BANFF back into production using the new database IP addresses.

* Make fresh Rman backups level0 for both new VASB(VASB164) and VASB2(VASB2p) databases.

* Create new standby databases for VASB and VASB2. This may be done on the next days.

* Re-establish Backup procedures on new databases. This may be done on the next days.

* Remark out of the line for all rmanbackupL?.sh task in crontab for vasb1r2 and vasb2b.

### Failure

In the case of ANY unforseen error that can't be fixed immediately, the entire procedure must be aborted as follows: 

* Return Banff to point old VASB (aka vasb1r2) and VASB2(vasb2b).

* Remove the Remark out of the line for rmanbackupL?.sh task in crontab.

* the VSB1stb2 and VSB2bstb2 must be taken offline and used to rebuild standby databases vsb1stb2, vsb2stb2 according to the previous Backup/standby procedures.

Upgrade has failed. VASB will still be using Oracle 10gR2 32 bit.


