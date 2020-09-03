# Clone Project

* #### Clone this project 

```git clone --recursive git@github.com:sayemkcn/Spring-Boot-Featured-Skeleton.git```

If you've already cloned without the ```--recursive``` flag, you need to load the submodules by running

```git submodule update --init --recursive```

This will clone all the submodule repositories to your main git repository.

* #### Extra Information (only use when needed)
Update all submodules to the latest revision

```
git submodule foreach 'git pull'
```
This means you can execute any git command individually for each submodule repo using this ```foreach``` command
Ex, resetting all submodules to HEAD will be like 

```
git submodule foreach 'git reset --hard HEAD'
```


***

# Database Setup
## **Postgres**

(In case if you intend to use postgres database) 

Download and install postgres in your computer. add postgres bin folder to your $PATH if necessary.

* #### Switch to postgres user
```sudo -i -u postgres```

(if you're on windows you won't need to exec above command.)

* #### Login to Postgres shell:
```psql -U postgres```

It will ask you for password for that user. Provide it.

* #### Create Database
```CREATE DATABASE demodb;```

* #### Create User and grant that user access to this database
```CREATE USER demouser WITH ENCRYPTED PASSWORD 'demopass';```

```GRANT ALL PRIVILEGES ON DATABASE demodb TO demouser;```

* #### Initialize schema's

```
CREATE SCHEMA IF NOT EXISTS app;
ALTER schema app OWNER TO "demouser";

CREATE SCHEMA IF NOT EXISTS  acl;
ALTER schema acl OWNER TO "demouser";

CREATE SCHEMA IF NOT EXISTS  auth;
ALTER schema auth OWNER TO "demouser";

CREATE SCHEMA IF NOT EXISTS  vfs;
ALTER schema vfs OWNER TO "demouser";

CREATE SCHEMA IF NOT EXISTS  core_web;
ALTER schema core_web OWNER TO "demouser";

CREATE SCHEMA IF NOT EXISTS  messaging;
ALTER schema messaging OWNER TO "demouser";
```

## MySQL

(In case you intend to use mysql as database)

* #### Login to mysql shell

```mysql -u root -p```

Provide your password if needed.

* #### Create database

```CREATE DATABASE demodb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;```

* #### Create User and Grant Privilege

```CREATE USER 'demouser'@'localhost' IDENTIFIED BY 'demopass';```

```GRANT ALL PRIVILEGES ON * . * TO 'demouser'@'localhost';```

```FLUSH PRIVILEGES;```


***


## Extra (For convenience)

* #### Backup Postgres database
```pg_dump -U demouser demodb>demodb_backup.sql```

* #### Restore Postgres Database
```psql -U demouser demodb < demodb_backup.sql```


