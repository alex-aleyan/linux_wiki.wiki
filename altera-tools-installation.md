VirtualBox Links: \
https://download.virtualbox.org/virtualbox/5.2.8/ \
https://gist.github.com/larsar/1687725 \
https://www.tutorialspoint.com/virtualization2.0/virtualization2.0_virtualbox.htm \
https://www.virtualbox.org/manual/ \
https://www.makeuseof.com/tag/how-to-use-virtualbox/

Altera Tools Links: \
https://fpgawiki.intel.com/wiki/Quartus_for_Linux \
http://insights.sigasi.com/tech/installing-quartus-64-bit-linux-system.html \
https://www.intel.com/content/www/us/en/programmable/support/support-resources/knowledge-base/solutions/rd05302012_638.html \
http://www.dmi.unict.it/~scollo/slidy/sd-2018/sd_e01/tips/QuartusInstall.txt \
http://www.armadeus.org/wiki/index.php?title=Quartus_installation_on_Linux \
https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/manual/quartus_unix.pdf \
https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/manual/quartus_unix.pdf

1. Set up YUM repos (see [yum & repos](https://github.com/alex-aleyan/linux_wiki/wiki/yum-&-repos))
1. Configure Shared Directory in VM:
    1. On Guest OS (centos running within VirtualBox): 
        1. mount __VBoxGuestAdditions_5.2.8.iso__ as a CD Drive and run the __VBoxLinuxAdditions.run__
        1. create shared directory
    1. On windows side: 
        1. drop altera's __*.run__ files into shared directory.
1. install __32-bit libs__ and utils using the __install_32bit_libs.sh__ before installing altera tools:
    ```
    #!/bin/bash
    
    install_these_libs=(
    libc.i686
    glibc.i686
    libXext.i686
    libX11.i686
    libXau.i686
    libXdmcp.i686
    freetype.i686
    fontconfig.i686
    libpng.i686 
    libSM.i686
    expat.i686
    libXft.i686
    ncurses-libs.i686
    libstdc++*
    libstdc++*686
    libpng12*
    )

    yum install ${install_these_libs[@]}
    ```

    1.  Also install these if RHEL7:
    ```
    unixODBC-libs*i686
    unixODBC*i686
    ncurses*i686
    ncurses-libs*i686
    libzmq3*i686
    libXext*i686
    alsalib*i686
    libXtst*i686
    libXft*i686
    libxml2*i686
    libedit*i686
    libX11*i686
    libXi*i686
    ```

1. Install __Quartus__ and rest of altera tools prior installing the Monitor Program!
    1. Untar the ```Quartus-lite-16.1.2.203-linux.tar``` and run ```setup.sh``` (install to ```/opt/tools/intelFPGA_lite```)
    1. To fix the ```/bin/bash``` error, run this command ```sed -i -e 's/\r$//' /opt/tools/intelFPGA_lite/16.1/quartus/bin/up_hps```
1. Installing Monitor Program:
    1. Download the tar ball ```intel_fpga_upds_setup.tar```
    1. untar it using: ```tar -xvf 'intel_fpga_upds_setup.tar```
    1. Read these files first:
        1. ```intel_fpga_upds_setup/readme.txt```
        1. ```intel_fpga_upds_setup/usb_blaster.txt```
    1. Add these environment variables to your __bashrc__ (or /etc/profile or /etc/environemnt)

          ```
        export ALTERA_DIR="/opt/tools/intelFPGA_lite/16.1"
        export MODELSIM="${ALTERA_DIR}/modelsim_ase/modelsim.ini"
        export QSYS_ROOTDIR="${ALTERA_DIR}/quartus/sopc_builder/bin"
        export SOPC_KIT_NIOS2="${ALTERA_DIR}/nios2eds"
        export QUARTUS_ROOTDIR="${ALTERA_DIR}/quartus"
        export QUARTUS_ROOT_DIR_OVERRIDE="$QUARTUS_ROOTDIR"
        export MONITOR_PROGRAM="$ALTERA_DIR/University_Program/Monitor_Program/bin"
        export EMBEDDED_SHELL="$ALTERA_DIR/embedded"
        export DS5="$ALTERA_DIR/embedded/ds-5/bin"
        
        export PATH="$PATH:\
                    $QUARTUS_ROOT_DIR_OVERRIDE/bin:\
                    $ALTERA_DIR/modelsim_ase/bin:\
                    $SOPC_KIT_NIOS2/bin:\
                    $QSYS_ROOTDIR:\
                    $MONITOR_PROGRAM:\
                    $EMBEDDED_SHELL"
        ```
    1. Run the installer

        ```
        mkdir -p /opt/intel/intel_fpga_upds_setup/upds_installer_data
        cp /media/sf_vm_shared_dir/intel_fpga_upds_setup.tar /opt/intel/intel_fpga_upds_setup/
        cd /opt/intel/intel_fpga_upds_setup/
        tar -xf intel_fpga_upds_setup.tar
        cp /opt/intel/intel_fpga_upds_setup/upds_installer_data.tgz /opt/intel/intel_fpga_upds_setup/upds_installer_data
        cd /opt/intel/intel_fpga_upds_setup/upds_installer_data
        tar -xzf upds_installer_data.tgz
        ```
1. Installing Embedded Development Tools
    1. Download ```SoCEDSSetup-16.1.0.196-linux.run```
    1. Run ```SoCEDSSetup-16.1.0.196-linux.run```
