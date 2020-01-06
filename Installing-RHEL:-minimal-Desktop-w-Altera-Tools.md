### Installing RHEL: minimal Desktop w Altera Tools
1. Allocate __8 GB__ of disk space and install CenOS7 Minimal with all default settings.
    1. Don't worry about space since we will add an LVM Volume and mount it at ```/opt``` where all the tools will be installed and user data will be stored.
1. Setup repos:
    1. Mount the __CentOS7-x86_74-Everything-1908.iso__ but remember to disable CD-DRIVE boot option in the VirtualBox.
    1. Before booting, add more storage to copy the rpms to.
    1. add and mount the __lvm__ at ```/opt``` (see Creating LVM Logical Volumes [here](https://github.com/alex-aleyan/linux_wiki/wiki/disk-partitioning-(pv,-vg,-lv))) and mount it at ```/opt```
    1. Mount the DVD containing the repos: ```mount /dev/cdrom /media```
    1. As a __root__ user, copy the repos to a local directory: ```mkdir /opt/repos; cp -rpv /media/* /opt/repos```
    1. install __createrepo__, __yum-config-manager__ (see __Add Repo__ [here](https://github.com/alex-aleyan/linux_wiki/wiki/yum-&-repos))
    1. make sure to disable all repos except the just added local one.
1. Install __VirtualBox Guest Additions__ in __Guest OS__ (CentOS7).
    1. Mount the __VBoxGuestAdditions\_<Version here must match the VM's Version>.iso__ as __Controller: SATA CDROM__ ```mkdir /media/guestadditions; mount /dev/sr1 /media/guestadditions```
    1. Run the ```VBoxLinuxAdditions.run``` to install the GuestAdditions; it may require these utilities to be installed first:
        1. ```yum install kernel-devel bzip2 gcc make perl```
    1. In ```Oracle VM VirtualBox Manager```, add the shared folders (set the checkmark for auto-mount).
1. Configure Proxy for webaccess by adding these lines to ```/etc/enviroment```:
    1. ```export  http_proxy="http://<your_proxy_here>:80```
    1. ```export https_proxy="https://<your_proxy_here>:80```
1. Configure GIT
1. Install Altera tools using [this](https://github.com/alex-aleyan/linux_wiki/wiki/altera-tools-installation) instructions.
    1. Centos7: Install minimal desktop by running ```install_minimal_desktop.sh``` which preforms:
        1. Installation of this packages:
            1. ```gnome-classic-session```
            1. ```gnome-terminal```
            1. ```nautilus-open-terminal```
            1. ```control-center```
        1. Installation of this groups (you might have to configure yum's groups; see __Work with the Groups__ [here](https://github.com/alex-aleyan/linux_wiki/wiki/yum-&-repos)): 
            1. ```X Window System```
            1. ```fonts``` 
        1. Re-configuring OS to boot gnome visual desktop.
    1. Follow [this](https://github.com/alex-aleyan/linux_wiki/wiki/altera-tools-installation) tutorial to install the Altera tools.


### Old Notes on Nios Terminal:

```
CLI commands:
Create a project in Quartus
In Quartus, open QSYS and add NIOS and other peripherals to the design.
Build the Firmware in Quartus to generate the .sof file.
Create a project in Eclipse.
Create NIOS BSP and NIOS Application.
Generate the BSP.
Build the NIOS BSP and NIOS Application to generate the .elf file.
Program the firmware into the chip using .sof file.
Program the software into the chip using .elf file.

quartus_map --read_settings_files=on --write_settings_files=off lab_4_part_2_b -c lab_4_part_2_b
	#Analysis and Synthesis which creates:
	#	lab_4_part_2_b.flow.rpt, 
	#	lab_4_part_2_b.map.rpt,
	#	lab_4_part_2_b.map.summary 	files in the output folder

quartus_fit --read_settings_files=off --write_settings_files=off lab_4_part_2_b -c lab_4_part_2_b
	#Fitter(Place & Route) which creates:
	#	lab_4_part_2_b.fit.rpt, 
	#	lab_4_part_2_b.fit.smsg, 
	#	lab_4_part_2_b.fit.summary, 
	#	lab_4_part_2_b.pin 	files in the output folder

quartus_asm --read_settings_files=off --write_settings_files=off lab_4_part_2_b -c lab_4_part_2_b
	#Assembler(Generate Programming Files) which creates:
	#	.jdi,
	#	.sof	files in the output folder

quartus_sta lab_4_part_2_b -c lab_4_part_2_b
	:TimeQuest Timing Analysis

jtagconfig –n
	:shows the list of jtag devices
	
nios2-configure-sof --cable --device 2 <output_files/filename.sof>
nios2-configure-sof -d 2 output_files/lab_4_part_2_b.sof
	:programs the FPGA chip using a .sof file

make -C software/nios_1 all
	
nios2-download --cable --device --go <filename.elf>
nios2-download -g nios_1.elf
	:program a nios2 processor using a .elf file

nios2-stackreport 
	:returns a report on the amount of memory still available for stack or heap based on .elf file
	:it does not take into account the stack or heap space the code consumes when it's running!
	
Notes: 
	.sof file is used to program the fpga and is located in the output_files directory inside the project working directory.
	.elf file is used to progr
	am the NIOS processor and is located in the
	
jtagconfig 												// to see the jtag devices available
nios2-configure-sof -d 2 intro_to_qsys_tutorial.sof		// to program the FPGA
nios2-download -g nios_system_1.elf						// to program the NIOS processor

cd Users/e313837/Desktop/WORKING_DIRECTORY_YET_TO_BACKUP/Task_15_Architecture_CTI_Reports_to_SACP


make -C soft/nios_bsp clean && make -C soft/nios_bsp all && make -C soft/nios clean && make -C soft/nios all
nios2-configure-sof -d 2 syn/output_files/Avalon_MM_to_Avalon_ST.sof
nios2-download -g soft/nios/nios.elf


make -C source/ip/CTI_Report/sim/soft/nios clean 1>>log.txt 2>>log.txt && make -C source/ip/CTI_Report/sim/soft/nios all 1>>log.txt 2>>log.txt


c:/altera/14.1/quartus/bin64/quartus DE1_SoC_SDRAM_Nios_Test.qpf &
c:/altera/14.1/quartus/sopc_builder/bin/qsys-edit DE1_SoC_QSYS.qsys &
c:/altera/14.1/quartus/sopc_builder/bin/qsys-edit /cygdrive/z/Z DRIVE/LEARNING/Altera Unviersity/Cyclone_V/CD/Demonstrations/FPGA/DE1_SoC_SDRAM_Nios_Test/DE1_SoC_QSYS.qsys &

make -C soft/nios_bsp clean && make -C soft/nios_bsp all && make -C soft/nios clean && make -C soft/nios all
nios2-configure-sof -d 2 syn/output_files/Avalon_MM_to_Avalon_ST.sof
nios2-download -g soft/nios/nios.elf

quartus column/tac/hw/fpga/syn/column_top.qpf &
qsys-edit column/tac/hw/fpga/source/qsys/ethernet_nic.qsys &
ls -la /opt/users/aaleyan/cti_report_column_0/column/tac/hw/fpga/source/ip/etherSL2_r1t1_subsystem/qsys/ethersl2_r1t1_ss/synthesis/
cp -rv ethersl2_r1t1_ss/ ethersl2_r1t1_ss.sopcinfo /vob/issr/column/tac/hw/fpga/source/ip/etherSL2_r1t1_subsystem/qsys/
ct lsco -r -me | sort
ct unco path_to_file/file

column\tac\build\fpga_sw\latest\@metadata
issr_idd\msgs  

/cygdrive/m/aaleyan_COLUMN_issr_build3.2/issr/column/tac/hw/fpga/source/ip/cti_report
M:\aaleyan_COLUMN_issr_build3.2\issr\column\tac\hw\fpga\source\ip\cti_report\soft

Expanding from 8 Dynamic words to 10 Dynamic words.



hw_cti_report_radartime

Generate the BSP to update the Makefile, and then build again.

To generate from the command line:
 nios2-bsp-generate-files --settings=<settings file> --bsp-dir=<target bsp files directory>

To establish serial connection to the NIOS via JTAG:
jtag-config
nios2-terminal DEVICE_NUMBER
```