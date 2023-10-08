## Setup of MRI4ALL development environment

By going through these instructions, you will create a development environment for the MRI4ALL console software. It will create a new virtual machine (using VirtualBox), install all required dependencies, and checkout the latest version from the MRI4ALL repository. Programming work is best done using Visual Studio Code running on the host computer and connecting into the virtual machine via the "Remote SSH Extension".

**NOTE:** These instructions have been written for systems with Intel/AMD CPUs (e.g., running Windows or Linux). Newer Apple Macintosh systems with M1 or M2 systems are not able to run regular virtual machines. For setting up a dev environment on those machines, Python and the needed packages need to be installed natively (without VM). Look inside the installation script install.sh to see the required packages. It is recommended to setup a separate virtual environment (venv) for Python before installing the packages. 

### General installation 

The virtual machine runs under VirtualBox and is provisioned using the open-source tool Vagrant. Both tools first need to be installed on your host computer.

- Install VirtualBox from https://www.virtualbox.org

- Install Vagrant from https://www.vagrantup.com

- Create folder for MRI4ALL VM, e.g. C:\mri4all

- Download the files "Vagrantfile" and "install.sh" from the MRI4ALL console repository (https://github.com/mri4all/console/tree/hackathon) and copy them into folder 

- Open a command shell and go to the folder (e.g., cd C:\mri4all)

- Create the virtual machine by calling “vagrant up”. This process will take several minutes (~ 5 minutes). You will see the output from the installation process in the command shell. When done, you will see "Installation complete.".

- You can stop the virtual machine with "vagrant halt", restart it with "vagrant up", and get an SSH shell with "vagrant ssh". The VM can be deleted with "vagrant destroy".

### Setup of Visual Studio Code

- Install Visual Studio Code on your host computer (https://code.visualstudio.com)

- Open Visual Studio Code and install the following VS Code extensions (via the tool bar on the left): “Remote – SSH”, “Remote – SSH: Editing Configuration Files”, “Remote Explorer”

- Other (optional) recommended extensions: “Python”, “Pylance”, “Git Graph”, “Code Spell Checker”

- When the VM is running, click on the bottom left icon in VS Code (“Open a Remote Window”) and select “Connect to Host”. Then click “Configure SSH Hosts…”. Add the following section to the configuration file (assuming the VM has been created in C:\mri4all) and save the configuration:

```
Host mri4all
  HostName 127.0.0.1
  User vagrant
  Port 2222
  UserKnownHostsFile /dev/null
  StrictHostKeyChecking no
  PasswordAuthentication no
  IdentityFile C:/mri4all /.vagrant/machines/default/virtualbox/private_key
  IdentitiesOnly yes
  LogLevel FATAL  
```

- Now, click on “Connect to Host” again and select mri4all from the list. During the first run, select “Linux” as Operating system. VS Code will now install the server application inside the VM. Afterwards, click on Open Folder. The mri4all installation folder is at “/opt/mri4all/console”. You can also open a Terminal into the console using Terminal -> New Terminal

### Git Setup




