After you've installed the software from the [Required Software](https://github.com/domflannery/mysql-sandbox/wiki/Required-Software) page and cloned or downloaded the mysql-sandbox repo, it's pretty easy to use.

The first thing you need to do is open up the cmd prompt and cd to the directory of the mysql-sandbox. You should be in the directory where the Vagrantfile exists. 
![](https://github.com/domflannery/images/blob/master/cmd1.PNG)

### Starting db1, db2 and ansible
Then you would run "vagrant up" to start all the vm's. As a default, this command will start up db1, db2 and ansible vms. There is a db3 that isn't configured to be autostart, so it won't start unless explicitly specified. 
![](https://github.com/domflannery/images/blob/master/cmd_vagrant_up.PNG)

### Starting a single vm
![](https://github.com/domflannery/images/blob/master/vagrant_up_db3.PNG)

### Destroying all vms:
![](https://github.com/domflannery/images/blob/master/vagrant_destroy.PNG)
The above command will destroy all running vms. This means that any work or history you've saved on the machines will be gone forever.

### Destroying only one vm:
![](https://github.com/domflannery/images/blob/master/destroy_db3.PNG)

### Stopping all vm's:
![](https://github.com/domflannery/images/blob/master/halt.PNG)