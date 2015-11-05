This page is to aggregate experiences from developing "DataCleaner on Spark". Useful reminders and ways to get rid of nasty issues in the brave new world of Hadoop, Spark etc.

## General setup

TODO: Explain how we use vagrant VMs etc.

## Typical issues

### Hadoop container launch fails with exit code 1
This is typically because your VM has too little memory available! Spark executors run on containers which require quite some memory avialable to them.

### Guru meditation
When you VM runs out of available memory (on the host machine) then it may go into "Guru meditation" mode. In this mode you cannot halt your vagrant image or anything like that. To make VirtualBox stop it, go to the VirtualBox directory and type:

> VBoxManage controlvm bigdatavm poweroff