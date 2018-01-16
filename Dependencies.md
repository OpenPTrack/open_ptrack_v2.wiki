To start the OpenPTrack V2 installation process, a few Personal Package Archives (PPA) and dependencies are required. This page walks you through the process.

## PPA

Begin by installing the following PPAs:

     sudo apt-add-repository -y ppa:obsproject/obs-studio
     sudo add-apt-repository -y ppa:danielrichter2007/grub-customizer
     sudo add-apt-repository -y ppa:webupd8team/sublime-text-3
     sudo apt-add-repository -y ppa:obsproject/obs-studio
     sudo apt-add-repository -y ppa:graphics-drivers/ppa
     sudo add-apt-repository -y ppa:yannubuntu/boot-repair
     sudo add-apt-repository -y ppa:levi-armstrong/qt-libraries-trusty
     sudo add-apt-repository -y ppa:levi-armstrong/ppa
     sudo apt-add-repository -y ppa:kirillshkrogalev/ffmpeg-next
     sudo apt-get update

Now, install the required software and libraries:

      sudo apt-get install -y sublime-text-installer grub-customizer exfat-fuse exfat-utils vim terminator gitg cmake-qt-gui cmake-curses-gui gparted meld cowsay fortune gimp synaptic libgoogle-glog-dev libatlas-base-dev libeigen3-dev libsuitesparse-dev ncdu filezilla nvidia-378 p7zip-full openssh-client openssh-server nautilus-open-terminal boot-repair

Next, the ROS distribution list needs to be referenced:

      sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

...as does the required key:

      sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116

Now, update Ubuntu to reflect these changes:

      sudo apt-get update

...and install [rosdep](http://wiki.ros.org/rosdep) &  ROS Python:

       sudo apt-get install ros-indigo-desktop-full python-rosinstall -y

Update rosdep:

      rosdep update

Then, BASHRC needs to call RPS Indigo:

      echo "source /opt/ros/indigo/setup.bash" >> ~/.bashrc

      source ~/.bashrc 
          
Finally, the last repository needed for QT:

       sudo apt-get update && sudo apt-get install -y qt57creator-plugin-ros
       echo "source /opt/qt57/bin/qt57-env.sh" >> ~/.bashrc
       
And the last dependency required is FFmpeg:

      sudo apt-get install -y ffmpeg     
 