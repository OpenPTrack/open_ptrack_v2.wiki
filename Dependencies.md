To start the OpenPTrack v2 installation process, a few Personal Package Archives (PPA) and dependencies are required. This page will walk you through the process.

## PPA

Begin by installing the following PPAs

     sudo apt-add-repository -y ppa:obsproject/obs-studio
     sudo add-apt-repository -y ppa:danielrichter2007/grub-customizer
     sudo add-apt-repository -y ppa:webupd8team/sublime-text-3
     sudo apt-add-repository -y ppa:obsproject/obs-studio
     sudo apt-add-repository -y ppa:graphics-drivers/ppa
     sudo add-apt-repository -y ppa:yannubuntu/boot-repair
     sudo apt-get update

Now, install the required software and libraries:

      sudo apt-get install -y sublime-text-installer grub-customizer exfat-fuse exfat-utils vim terminator gitg cmake-qt-gui cmake-curses-gui gparted meld cowsay fortune gimp synaptic libgoogle-glog-dev libatlas-base-dev libeigen3-dev libsuitesparse-dev ncdu filezilla nvidia-378 p7zip-full openssh-client openssh-server nautilus-open-terminal boot-repair


 