Welcome to the MyBookLive-buildroot wiki!

    # Install some dependencies to get started (taken from sample vagrant file)
    sudo apt update
    sudo apt install build-essential libncurses5-dev git libc6:i386 unzip bc
    sudo apt autoremove
    sudo apt clean

    # Clone the master buildroot and MyBookLive-buildroot repos
    git clone https://github.com/buildroot/buildroot.git
    git clone https://github.com/goldstar611/MyBookLive-buildroot.git

    # Copy the MyBookLive defconfig and board package into buildroot directory
    cp -R MyBookLive-buildroot/configs/* buildroot/configs
    cp -R MyBookLive-buildroot/board/* buildroot/board

    # Get additional dependencies for make gconfig
    sudo apt-get install libgtk2.0-dev libglib2.0-dev libglade2-dev

    # Load the default configuration for the MyBookLive (A PowerPC 446 architecture)
    cd buildroot
    make mybooklive_defconfig
    make gconfig

    # If you chose busybox as init then you can configure some "hidden" options
    #make busybox-gconfig

    # If you chose uClibc as toolchain then you can configure some "hidden" options
    #make uclibc-menuconfig

    # If you want to adjust kernel options before compiling
    #make linux-gconfig

    # After adjusting all build options you should make the top level target
    # You should never use make -jN with Buildroot: Instead, configure the BR2_JLEVEL option
    make