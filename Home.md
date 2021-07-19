# DB2 Express Installation
Environment: Ubuntu 18.04

## Download Db2 Express - C:
1. Go to [db2 trial](https://www.ibm.com/analytics/db2/trials) download page
2. Click `Download for free`.
3. After `Sign In`, you will be directed to `IBM Db2 Download Center` page where you can select and download the current version.

## Preparation
Environment: Ubuntu 18.04 (my machine)

Reference: [idds-installing-db2-servers-using-db2-setup-wizard-linux-unix](https://www.ibm.com/docs/en/db2/11.5?topic=idds-installing-db2-servers-using-db2-setup-wizard-linux-unix)

Installation steps:

1. Install 32bit ibm_db to 64bit requirement:
```bash
$ apt install libaio1:i386
$ apt install binutils libaio1
$ dpkg --add-architecture i386
$ apt update
$ apt install libpam0g:i386 libstdc++6:i386
```

2. Root user preparation for installation of a Db2 database server by using either root authority. Skip these steps if you have ever done before.
```bash
$ sudo passwd root
Enter new UNIX password
Retype new UNIX password
passwd: password updated successfully
```
3. Go to root privilege
```bash
$ su - root
Password:
root@joylove-Inspiron-5437:~#
```
4. Create a directory named **ibm** and make the **ibm** directory accessible to everyone:
```bash
:~# mkdir /home/ibm
:~# chmod 777 /home/ibm
```
5. Run the following command to move the downloaded file to the directory:
```bash
:~# mv /home/joylove/Download/*.gz /home/ibm
```
6. Go to the **/home/ibm** directory and get the db2 tar file name:
```bash
:~# cd /home/ibm
:~# ls -lah
```

7. Run the following commands to extract and untar the file
```bash
:~# gunzip *.gz
:~# tar -xvf v11.5.5_linuxx64_server_dec.tar
```
8. Delete the **.tar** file, and make the sub-directory (server_dec) accessible to everyone, then run the following commands to rename the sub-directory to **ibm-db2**:
```bash
:~# rm -f v*.tar
:~# chmod 777 server_dec
:~# mv server_dec ibm-db2
```
9. Go to **ibm-db2/** directory and verify that the server has everything needed to install and run **Db2**
```bash
:~# cd ibm-db2/
:~# ./db2prereqcheck
DBT3533I The db2prereqcheck utility has confirmed that all installation prerequisites were met.
```
10. Run the command **./db2setup** to load and start the **Db2 Setup/Installation program**.
## Installation
1. On the DB2 Setup dialog, click **New Install**.
2. Select **DB2 Version 11.x.x.0** server Editions and click **Next**.
3. Click **Typical** installation type, click I agree to the IBM terms then click **Next**.
4. On **Instance Owner** select Existing User.
5. Select the user that will be the instance owner from **Primary group name** then click **OK**
6. Review the summary then click **Finish** and the **Installing DB2 Server Edition** will displaying the installation progress.
7. Click **Finish** to exit.

## Installation Checking

After installation is completed, exit from the root privilege and checks whether the installation is working properly.
```bash
:~# exit

# Success example
$ db2
(c) Copyright IBM Corporation 1993,2007
Command Line Processor for DB2 Client 11.5.0.0

You can issue database manager commands and SQL statements from the command 
prompt. For example:
    db2 => connect to sample
    db2 => bind sample.bnd

For general help, type: ?.
For command help, type: ? command, where command can be
the first few keywords of a database manager command. For example:
 ? CATALOG DATABASE for help on the CATALOG DATABASE command
 ? CATALOG          for help on all of the CATALOG commands.

To exit db2 interactive mode, type QUIT at the command prompt. Outside 
interactive mode, all commands must be prefixed with 'db2'.
To list the current command option settings, type LIST COMMAND OPTIONS.

For more detailed help, refer to the Online Reference Manual.

db2 =>

# Fail example
$ db2

Command 'db2' not found, did you mean:

  command 'b2' from snap b2 (20200619-234837-69949ae)
  command 'dba' from deb wise
  command 'b2' from deb libboost1.65-tools-dev
  command 'b2' from deb libboost1.62-tools-dev
  command 'dbd' from deb netatalk
  command 'd52' from deb d52

See 'snap info <snapname>' for additional versions.
```
If you found a fail message, it means you have to set your db2 $PATH
1. Go to root privilege, and find the db2 execution path 
```bash
$ sudo -s
$ which db2
/home/joylove/sqllib/bin/db2
```
2. Exit the root privilege and make sure the execution path is not listed in your **$PATH**
```bash
# Example:
$ exit
$ echo $PATH
/home/joylove/.rbenv/shims:/home/joylove/.rbenv/bin:/home/joylove/.nvm/versions/node/v12.22.1/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
```
3. Go to the execution path, register the path into **.bashrc**, and check again
```bash
$ cd /home/joylove/sqllib/bin
$ echo "export PATH=$(pwd):\${PATH}" >> ~/.bashrc
$ cd
$ source ~/.bashrc
$ db2
```
# DB2 Database Creation
If the **db2** have successfully installed, you can create **UTF-8** database by using:
```bash
$ db2
db2 => create database [your database name] using codeset UTF-8 territory US
DB20000I  The CREATE DATABASE command completed successfully.
db2 => 
```
Note: The database creation will take a long time, so don't worry, it is not because there are errors.

Then get the connection information:
```bash
$ db2 connect to LIBTEST

   Database Connection Information

 Database server        = DB2/LINUXX8664 11.5.5.0
 SQL authorization ID   = JOYLOVE
 Local database alias   = LIBTEST
```







