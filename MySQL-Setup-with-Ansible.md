Before you're ready to setup MySQL with ansible, you'll want to make sure you've installed the [required software](https://github.com/domflannery/mysql-sandbox/wiki/Required-Software) and have started the vm's for your given platform, [Linux/Mac](https://github.com/domflannery/mysql-sandbox/wiki/Getting-Started-on-Linux-or-Mac) or Windows. This page assumes you have at least one of the db* vm's running as well as the ansible vm and are able to ssh into these.

From the vagrant vm, first cd to the shared ansible directory.

```bash
[vagrant@ansible ~]$ cd ansible
```

Now on the ansible vm, you should be in the ansible directory. Your prompt should now look like the one below where ansible is listed twice. 

```bash
[vagrant@ansible ansible]$
```

With varying ansible options, you can install MySQL or Percona 5.5, 5.6, 5.7 as well as the latest version of MariaDB. The most basic command is to install the default variant (Percona) and default version (5.7)

```bash
[vagrant@ansible ansible]$ ansible-playbook database.yml -i inventory 
```

After running the above command, it'll go through and install and configure Percona's 5.7 version of MySQL. This is just a base install with very limited changes to the default configuration. It'll also set up the root user with a password of MyNewPass6^ as the initial password. Since these vm's are meant to be created and destroyed often as proof of concepts and learning, there is no need to change this password. If you chose to use the ansible scripts for non-POC servers, such as production servers, please make sure you remove this logic and set you're own secure password.

