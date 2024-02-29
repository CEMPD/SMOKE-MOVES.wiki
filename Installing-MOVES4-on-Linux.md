## Tested system config
```
> cat /etc/redhat-release 
Red Hat Enterprise Linux release 8.8 (Ootpa)

> java --version
java 17.0.2 2022-01-18 LTS

> go version
go version go1.19.10 linux/amd64

> sql/mariadbd --version
sql/mariadbd  Ver 10.11.8-MariaDB for Linux on x86_64 (MariaDB Server)
```

## Clone the MOVES Git repository
```
mkdir MOVES4.0.1
cd MOVES4.0.1
git clone https://github.com/USEPA/EPA_MOVES_Model.git .
git checkout MOVES4.0.1
```

## Compile MOVES
```
chmod u+x ant/bin/ant
ant/bin/ant compile
ant/bin/ant go64
```

## Misc. config

Edit MOVESConfiguration.txt to update the path separator for generatorExePath
```
generators/externalgenerator64.exe
```

## Configure MariaDB

Add the MOVES-specific configuration options to MariaDB (mariadb.cnf or my.cnf)
```
[mysqld]
default-storage-engine=MyISAM
secure-file-priv=''
sql_mode=STRICT_TRANS_TABLES,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION
lower_case_table_names=1
character-set-server=utf8
collation-server=utf8_unicode_ci
init-connect='SET NAMES utf8'
```

## Load MOVES database
```
cd database/Setup
unzip movesdb20240104.zip
mariadb --force < CreateMOVESUser.sql
mariadb < movesdb20240104.sql
cd ../..
```

## Run MOVES4

Run the MOVES GUI
```
ant/bin/ant rungui
```

Run a specific runspec file
```
ant/bin/ant run -Drunspec=/path/to/runspec.xml
```

Import data
```
ant/bin/ant dbimporter -Dimport=/path/to/import.xml
```
