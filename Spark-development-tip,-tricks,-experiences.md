This page is to aggregate experiences from developing "DataCleaner on Spark". Useful reminders and ways to get rid of nasty issues in the brave new world of Hadoop, Spark etc.

## General setup

For functional testing of DataCleaner on Hadoop we usually use a VirtualBox image provisioned by Vagrant. Our vagrant build is available in the repo https://github.com/datacleaner/vagrant-vms

We usually use the image called 'bigdatavm'.

## Typical issues

### Hadoop container launch fails with exit code 1
This is typically because your VM has too little memory available! Spark executors run on containers which require quite some memory avialable to them.

### Guru meditation
When you VM runs out of available memory (on the host machine) then it may go into "Guru meditation" mode. In this mode you cannot halt your vagrant image or anything like that. To make VirtualBox stop it, go to the VirtualBox directory and type:

> VBoxManage controlvm bigdatavm poweroff

### Established connection aborted by the software in your host - destination host is: "0.0.0.0":8032
From spark-submit you may get an error like this:

> Exception in thread "main" java.io.IOException: Failed on local exception: java.io.IOException: An established connection was aborted by the software in your host machine; Host Details : local host is: "yourcomputername/192.168.0.118"; destination host is: "0.0.0.0":8032;

This can happen when the HADOOP_CONF_DIR environment variable is somehow wrongly configured. I have seen it when it included quotes (e.g. set HADOOP_CONF_DIR="/path/to/dir" instead of set HADOOP_CONF_DIR=/path/to/dir).