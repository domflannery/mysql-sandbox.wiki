Before you're ready to setup MySQL with ansible, you'll want to make sure you've installed the [required software](https://github.com/domflannery/mysql-sandbox/wiki/Required-Software) and have started the vm's for your given platform, [Linux/Mac](https://github.com/domflannery/mysql-sandbox/wiki/Getting-Started-on-Linux-or-Mac) or [Windows](https://github.com/domflannery/mysql-sandbox/wiki/Getting-Started-on-Windows). This page assumes you have at least one of the db* vm's running as well as the ansible vm and are able to ssh into these.

From the vagrant vm, first cd to the shared ansible directory.

```bash
[vagrant@ansible ~]$ cd ansible
```

Now on the ansible vm, you should be in the ansible directory. Your prompt should now look like the one below where ansible is listed twice. 

```bash
[vagrant@ansible ansible]$
```

With varying ansible options, you can install MySQL or Percona 5.5, 5.6, 5.7 as well as the latest version of MariaDB. The most basic command is to install the default variant (Percona) and default version (5.7) on all vm's.

```bash
[vagrant@ansible ansible]$ ansible-playbook database.yml -i inventory --extra-vars "hosts=dbs"
```

After running the above command, it'll go through and install and configure Percona's 5.7 version of MySQL. This is just a base install with very limited changes to the default configuration. It'll also set up the root user with a password of MyNewPass6^ as the initial password. Since these vm's are meant to be created and destroyed often as proof of concepts and learning, there is no need to change this password. If you chose to use the ansible scripts for non-POC servers, such as production servers, please make sure you remove this logic and set you're own secure password.

### Understanding different variants and versions

To change the variant and/or version, you add the --extra-vars flag and specify what you'd like it to be. As mentioned before, the default mysql_variant = percona and the default mysql_version = 57, notice I've omitted the period between 5 and 7.

#### Changing just the variant to MySQL and leaving the default as 57.

```bash
[vagrant@ansible ansible]$ ansible-playbook database.yml -i inventory --extra-vars "mysql_variant=mysql hosts=dbs"
```

#### Changing the variant to MySQL and the version to be 56.

```bash
[vagrant@ansible ansible]$ ansible-playbook database.yml -i inventory --extra-vars "mysql_variant=mysql mysql_version=56 hosts=dbs"
```

### Installing MySQL 5.6 on db1 and MySQL 5.7 on db2 and db3
As you can see in the above examples, we need to add hosts=dbs to each command. This says to do the same thing on all available hosts that are tagged with dbs in the inventory file. If you want to install different versions, you simply need to list them out like so.

```bash
[vagrant@ansible ansible]$ ansible-playbook database.yml -i inventory --extra-vars "mysql_variant=mysql mysql_version=56 hosts=db1"
```
```bash
[vagrant@ansible ansible]$ ansible-playbook database.yml -i inventory --extra-vars "mysql_variant=mysql mysql_version=57 hosts=db2,db3"
```
#### MariaDB
For MariaDB, the mysql_version has no impact and will only install the latest version of MariaDB at this time. So the command to install MariaDB is like so.

```bash
[vagrant@ansible ansible]$ ansible-playbook database.yml -i inventory --extra-vars "mysql_variant=mariadb hosts=dbs"
```

