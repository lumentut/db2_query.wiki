## Download Db2 Community Edition:
1. Go to [Db2 Download Center](https://epwt-www.mybluemix.net/software/support/trial/cst/programwebsite.wss?siteId=1120&tabId=2932&p=null&h=null#) page
2. After `Sign In`, you will be directed to `IBM Db2 Download Center` page where you can select and download the current version.
3. You will get a file named `v11.5.8_linuxx64_server_dec.tar.gz` (the v11.5.8 is current version when this wiki created).

## Preparation
Environment: Ubuntu 20.04

Install 32bit ibm_db to 64bit requirement:
```bash
$ apt install libaio1:i386
$ apt install binutils libaio1
$ dpkg --add-architecture i386
$ apt update
$ apt install libpam0g:i386 libstdc++6:i386 ksh ksh93
```

## Installation
1. Untar the file, you will get a folder named `server_dec`
2. Navigate to the directory and dheck the requirement 
```bash
$ cd ./v11.5.8_linuxx64_server_dec/server_dec
$ ./db2prereqcheck -v 11.5.8.0
```
3. If all the required libraries has meet the prerequisites, you will this message
```bash
DBT3533I  The db2prereqcheck utility has confirmed that all installation prerequisites were met.
```
4. Root user preparation for installation of a Db2 database server by using either root authority. Skip these steps if you have ever done before.
```bash
$ sudo passwd root
Enter new UNIX password
Retype new UNIX password
passwd: password updated successfully
```
5. Go to root privilege and install db2
```bash
$ su - root
Password:
root@joylove:/home/joylove/Downloads/v11.5.8_linuxx64_server_dec/server_dec#
root@joylove:/home/joylove/Downloads/v11.5.8_linuxx64_server_dec/server_dec# ./db2_install
```

6. Verify Installation
```bash
root@joylove:/home/joylove/Downloads/v11.5.8_linuxx64_server_dec/server_dec# ./db2ls

Install Path                       Level   Fix Pack   Special Install Number   Install Date                  Installer UID 
---------------------------------------------------------------------------------------------------------------------
/opt/ibm/db2/V11.5               11.5.8.0        0                            Sat Sep 30 20:23:53 2023 WIB             0 

```
## Create db2 instance
1. Add `dba` user group  and create `db2inst1` directory
```bash
root@joylove:~# groupadd dba

``` 
2. Create the `db2inst1` user and assign it to the `dba` group.
```bash
root@joylove:/home/joylove# /usr/sbin/useradd -d /home/db2inst1 -g dba -s /bin/bash db2inst1
```

3. Create `db2inst1` directory
```bash
root@joylove:~# mkdir /home/db2inst1 && chown db2inst1:dba /home/db2inst1
```
3. Navigate to instance directory and execute `db2icrt` to create the instance
```bash
root@joylove:/home/joylove# cd /opt/ibm/db2/V11.5/instance
root@joylove:/home/joylove# ./db2icrt -u db2inst1 db2inst1
```

4. You will see this message:
```bash
DBI1070I  Program db2icrt completed successfully.
```
5. Go to the su root directory
```bash
root@joylove:/home/joylove# cd
root@joylove:~#
```

6. Now, we can su to the Db2 instance user (db2inst1) and execute db2level to see the Db2 version
```bash
root@joylove:~# su - db2inst1
db2inst1@joylove:~$ db2level
DB21085I  This instance or install (instance name, where applicable: 
"db2inst1") uses "64" bits and DB2 code release "SQL11058" with level 
identifier "0609010F".
Informational tokens are "DB2 v11.5.8.0", "s2209201700", "DYN2209201700AMD64", 
and Fix Pack "0".
Product is installed at "/opt/ibm/db2/V11.5".
```
7. Verify the db2 execution path and exit su
```bash
db2inst1@joylove:~$ which db2
/home/db2inst1/sqllib/bin/db2
db2inst1@joylove:~$ exit
logout
root@joylove:~# exit
exit
```
## How to start/stop database
```bash
$ sudo -i
root@joylove:~# su - db2inst1
db2inst1@joylove:~$ db2start
09/30/2023 22:07:26     0   0   SQL1063N  DB2START processing was successful.
SQL1063N  DB2START processing was successful.
db2inst1@joylove:~$ db2stop
09/30/2023 22:07:20     0   0   SQL1064N  DB2STOP processing was successful.
SQL1064N  DB2STOP processing was successful.
```


