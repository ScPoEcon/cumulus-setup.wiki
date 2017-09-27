[TeamViewer](https://www.teamviewer.com/en/) is a secure application to connect to remote computers. You can log in and get an actual screen connection. It is as if you were sitting in front of the remote machine.

If you follow these steps, this should take max 30 minutes.

## Windows

### 1. Set up a Windows-based virtual machine
If you already have a Windows-based VM, you can skip this part and move to the next section.
1. In Florian's [main instructions](https://github.com/floswald/cumulus-setup#getting-an-account) in this repo, follow the steps "Getting an Account" and "Creating new Virtual Machines (VM)". 
2. At step 3 of "Creating new Virtual Machines (VM)", make sure to select a Windows sytem, for instance "Windows 2012 R2 x64 standard english".

Done! If all went well, you should see the VM you just created on the dashboard of your cumulus web interface.

### 2. Set up TeamViewer on your Windows-based virtual machine

1. On the dashboard of your cumulus web interface, click on your Windows-based VM.
2. Click on the little blue screen-button on the top left. This opens a window showing the screen of your remote machine. You can use it as if your laptop ws the remote machine.
3. Follow the instructions on the screen to configure your windows installation. You can't do anything wrong here, but watch out for an annoying bug: the keys you press on your keyboard may not correspond to what is typed on the screen. So when you choose a password, make sure you type the right one. This may require trying a bit around to find the letters you are looking for. Hint: use copy-paste to speed this process up.
4. Once your Windows is configured, go to the [TeamViewer website](https://www.teamviewer.com/en/) and download TeamViewer on the Virtual machine AND on your own computer.
5. Install TeamViewer on both the VM and your own machine by following the installation instructions. On the VM, make sure to chose the installation mode that allows you to "remote access this device".
6. In the process of installation, create a TeamViewer account (this is done more easily on your own computer than on the VM). Log into that account on both the VM and your own machine.

That's it! Once you log into TeamViewer on your own computer, you should see the name of your VM appearing. Double click on it to connect and now you can see the desktop and install further programs without having to go through any web interface anymore. No scrambled keyboard input any longer!

### Final Caveats

TeamViewer is free for non-commercial use. I tried to install it on several VMs but TeamViewer quickly blocked access to those because it thought I was using TeamViewer commercially. My guess is that this is because the IP adresses of the VMs are so similar.

_Jan wrote this page, if you have any questions feel free to send him an e-mail._




## Ubuntu

I just saw that there was some progress on the Ubuntu Unix install of teamviewer (this was broken couple of months back). here instructions: https://community.teamviewer.com/t5/Knowledge-Base/How-do-I-install-TeamViewer-on-my-Linux-distribution/ta-p/4351