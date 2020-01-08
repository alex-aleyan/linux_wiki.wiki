### Configuring static networking (for intra-networks only):

1. Disable **NetworkManager** if installed:

    ```
    service NetworkManager stop
    service NetworkManager status
    chkconfig NetworkManager off
    chkconfig NetworkManager --list
    ```
1. Restart the ''network'' service and make sure that the interface came up:

    ```
    chkconfig --level 2345  on
    chkconfig network --list
    service network restart
    ifconfig
    ```
1. Disable IP Tables:

    ```
    service iptables stop
    service iptables status
    chkconfig iptables off
    chkconfig iptables --list
    ```
1. Disable SElinux Tables:

    ```
    vim /etc/sysconfig/selinux
    SELINUX=disabled
    ```
1. Install rpcbind from CD:

    ```
    yum install nfs-utils rpcbind
    chkconfig rpcbind on
    service rpcbind start
    ```

### Tuning network performance for maximum thruput:

#### bwTestEthAllInfRunLog.sh: 
```
[root@localhost bwTestStat]# cat bwTestEthAllInfRunLog.sh
#!/bin/bash

include_dir="$(dirname "$0")/includes/"
source ${include_dir}/include.sh

runTime='1'

window_qperf_statistics Eth3
window_qperf_statistics Eth4


hsNodes=(
hpc_node01
hpc_node02
hpc_node03
hpc_node04
hpc_node05
hpc_node06
hpc_node09
hpc_node10
hpc_node11
hpc_node12
hpc_node13
hpc_node14
)

#export LD_LIBRARY_PATH=""

for node in ${hsNodes[@]}
do
	lsTxInterface=$node #`echo $node|cut -d \- -f 1`	
	ssh $lsTxInterface "killall qperf"
done


exit_on_signal_SIGINT () {
	echo "Script interrupted" 2>&1
	for node in ${hsNodes[@]}
	do
		lsTxInterface=$node #`echo $node|cut -d \- -f 1`	
		ssh $lsTxInterface "killall qperf"
		if [[ $? == 0 ]]; then
			echo "Successfully killed qperf on $lsTxInterface"
		fi
	done
	echo "Exiting with status 4; SIGINT"
	killall window_qperf_statistics
	exit 4;
}

exit_on_signal_SIGTERM () {
	echo "Script terminated" 2>&1
	for node in ${hsNodes[@]}
	do
		lsTxInterface=$node `echo $node|cut -d \- -f 1`	
		ssh $lsTxInterface "killall qperf"
		if [[ $? == 0 ]]; then
			echo "Successfully killed qperf on $lsTxInterface"
		fi
	done
	echo "Exiting with status 5; SIGTERM"
	killall window_qperf_statistics
	exit 5;
}

trap exit_on_signal_SIGINT SIGINT
trap exit_on_signal_SIGTERM SIGTERM

while [[ 1 ]]; do
for rxNode in ${hsNodes[@]}
do
	lsRxInterface=$rxNode #`echo -n $rxNode|cut -d \- -f 1`
	for txNode in ${hsNodes[@]}
	do
		lsTxInterface=$txNode #`echo -n $txNode|cut -d \- -f 1`
		if [ "$txNode" != "$rxNode" ]; then
		
			#RUN ETH3 TEST ON 2 NODES:
			echo "#### #### #### #### #### #### #### #### #### #### #### ===" >> detailedbwTestEth3InfRun.log
			echo "$txNode to $rxNode" >> detailedbwTestEth3InfRun.log
			ssh $lsRxInterface numactl --physcpubind=9,10,11,12 --membind=0 qperf &
			if [[ $? != 0 ]]; then
				echo "exiting 1"
				exit 1;
			fi
			logged_result=$(ssh $lsTxInterface "numactl --physcpubind=9,10,11,12 --membind=0 qperf -t $runTime -ub -m 8972 ${rxNode}-Eth3 udp_bw")
			#echo "$logged_result" | tee -a $detailedLogFile
			echo "$logged_result" >> detailedbwTestEth3InfRun.log
		        echo "$logged_result" | grep "v_bw" >> bwTestEth3InfRun.log
			if [[ $? != 0 ]]; then
				echo "exiting 2"
				exit 2;
			fi
			ssh $lsRxInterface "killall qperf"
			if [[ $? != 0 ]]; then
				echo "exiting 3"
				exit 3;
			fi

			#RUN ETH4 TEST ON THE SAME 2 NODES:
			echo "#### #### #### #### #### #### #### #### #### #### #### ===" >> detailedbwTestEth4InfRun.log
			echo "$txNode to $rxNode" >> detailedbwTestEth4InfRun.log
			ssh $lsRxInterface numactl --physcpubind=24,25,26,27 --membind=0 qperf &
			if [[ $? != 0 ]]; then
				echo "exiting 1"
				exit 1;
			fi
			logged_result=$(ssh $lsTxInterface "numactl --physcpubind=24,25,26,27 --membind=1 qperf -t $runTime -ub -m 8972 ${rxNode}-Eth4 udp_bw")
			#echo "$logged_result" | tee -a $detailedLogFile
			echo "$logged_result" >> detailedbwTestEth4InfRun.log
		        echo "$logged_result" | grep "v_bw" >> bwTestEth4InfRun.log
			if [[ $? != 0 ]]; then
				echo "exiting 2"
				exit 2;
			fi
			ssh $lsRxInterface "killall qperf"
			if [[ $? != 0 ]]; then
				echo "exiting 3"
				exit 3;
			fi
		fi
	done
done
done	

exit 0;
```

#### bwTestEthXInfRunLog.sh: 
```
[root@localhost bwTestStat]# cat bwTestEthXInfRunLog.sh
#!/bin/bash

runTime='1'

if [[ $# -ge 1 ]]; then
	ethX=$1
	echo "**************ITS AN $ethX********************"
	if [[ $1 == "eth3" ]]; then
		pcpus="9,10,11,12"
		logFile="log.bwTest${ethX}InfRun.txt"
		detailedLogFile="detailedLog.bwTest${ethX}InfRun.txt"
		numaBind=0
	fi
	if [[ $1 == "eth4" ]]; then
		pcpus="24,25,26,27"
		logFile="log.bwTest${ethX}InfRun.txt"
		detailedLogFile="detailedLog.bwTest${ethX}InfRun.txt"
		numaBind=1
	fi
else
	echo "Must pass an argument: \"$0 eth3\" or \"$0 eth4\" "
	exit
fi

#Since we use window_qperf_statistics function to watch the content of $logFile file, let's make sure the file exists before we run the function.
ls $logFile 
if [[ $? != 0 ]]; then
	touch $logFile
fi

window_qperf_statistics $ethX


hsNodes=(
hpc_node01-${ethX}
hpc_node02-${ethX}
hpc_node03-${ethX}
hpc_node04-${ethX}
hpc_node05-${ethX}
hpc_node06-${ethX}
hpc_node09-${ethX}
hpc_node10-${ethX}
hpc_node11-${ethX}
hpc_node12-${ethX}
hpc_node13-${ethX}
hpc_node14-${ethX}
)





#export LD_LIBRARY_PATH=""


for node in ${hsNodes[@]}
do
	lsTxInterface=`echo $node|cut -d \- -f 1`	
	ssh $lsTxInterface "killall qperf"
done


exit_on_signal_SIGINT () {
	echo "Script interrupted" 2>&1
	for node in ${hsNodes[@]}
	do
		lsTxInterface=`echo $node|cut -d \- -f 1`	
		ssh $lsTxInterface "killall qperf"
		if [[ $? == 0 ]]; then
			echo "Successfully killed qperf on $lsTxInterface"
		fi
	done
	echo "Exiting with status 4; SIGINT"
	killall window_qperf_statistics
	exit 4;
}

exit_on_signal_SIGTERM () {
	echo "Script terminated" 2>&1
	for node in ${hsNodes[@]}
	do
		lsTxInterface=`echo $node|cut -d \- -f 1`	
		ssh $lsTxInterface "killall qperf"
		if [[ $? == 0 ]]; then
			echo "Successfully killed qperf on $lsTxInterface"
		fi
	done
	echo "Exiting with status 5; SIGTERM"
	killall window_qperf_statistics
	exit 5;
}

trap exit_on_signal_SIGINT SIGINT
trap exit_on_signal_SIGTERM SIGTERM


#	echo ""
#	echo "#### #### #### #### #### #### #### #### #### #### #### ==="
#	echo "Testing all high speed interfaces against $lsRxInterface"

while [[ 1 ]]; do
for rxNode in ${hsNodes[@]}
do
	lsRxInterface=`echo -n $rxNode|cut -d \- -f 1`

#	echo ""
#	echo "#### #### #### #### #### #### #### #### #### #### #### ==="
#	echo "Testing all high speed interfaces against $lsRxInterface"

	for txNode in ${hsNodes[@]}
	do
		lsTxInterface=`echo -n $txNode|cut -d \- -f 1`
		if [ "$txNode" != "$rxNode" ]; then
			#echo "#### #### #### #### #### #### #### #### #### #### #### ==="
			#echo "$txNode to $rxNode" | tee -a $detailedLogFile
			echo "#### #### #### #### #### #### #### #### #### #### #### ===" >> $detailedLogFile
			echo "$txNode to $rxNode" >> $detailedLogFile
			ssh $lsRxInterface numactl --physcpubind=$pcpus --membind=$numaBind qperf &
			if [[ $? != 0 ]]; then
				echo "exiting 1"
				exit 1;
			fi
			logged_result=$(ssh $lsTxInterface "numactl --physcpubind=$pcpus --membind=$numaBind qperf -t $runTime -ub -m 8972 $rxNode udp_bw")
			#echo "$logged_result" | tee -a $detailedLogFile
			echo "$logged_result" >> $detailedLogFile
		        echo "$logged_result" | grep "v_bw" >> $logFile 
			if [[ $? != 0 ]]; then
				echo "exiting 2"
				exit 2;
			fi
			ssh $lsRxInterface "killall qperf"
			if [[ $? != 0 ]]; then
				echo "exiting 3"
				exit 3;
			fi
		fi
	done
done
done	



exit 0;
```

#### bwTestEthXTwoBlades.sh#### 
```
[root@localhost bwTestStat]# cat bwTestEthXTwoBlades.sh
#!/bin/bash

numberOfRepeats='1'
secs="1"

nic=`echo $1 | cut -d \- -f 2`
echo "$nic"

if [[ $# -ge 1 ]]; then
        echo "**************ITS AN $nic********************"
        if [[ $nic == "eth3" ]]; then
                pcpus="9,10,11,12"
  #              logFile="bwTestEth3InfRun.log"
                numaBind=0
        fi
        if [[ $nic == "eth4" ]]; then
                pcpus="24,25,26,27"
   #             logFile="bwTestEth4InfRun.log"
                numaBind=1
        fi
else
        echo "Must pass an argument: \"$0 hpc_node01-eth3 hpc_node02-eth3\" "
        exit
fi




repeatCounter=0

if [[ $# != 2 ]]; then
	echo "PROVIDE 2 NODES!"
	echo "Example: $0 hpc_node01-eth3 hpc_node02-eth3"
	exit 6;
fi

hsNodes=(
$1
$2
)


#export LD_LIBRARY_PATH=""


lsRxInterface=`echo $1 | cut -d \- -f 1`
#echo $lsRxInterface

exit_on_signal_SIGINT () {
	echo "Script interrupted" 2>&1
	for node in ${hsNodes[@]}
	do
		lsTxInterface=`echo $node|cut -d \- -f 1`	
		ssh $lsTxInterface "killall qperf"
		if [[ $? == 0 ]]; then
			echo "Successfully killed qperf on $lsTxInterface"
		fi
	done
	echo "Exiting with status 4; SIGINT"
	exit 4;
}

exit_on_signal_SIGTERM () {
	echo "Script terminated" 2>&1
	for node in ${hsNodes[@]}
	do
		lsTxInterface=`echo $node|cut -d \- -f 1`	
		ssh $lsTxInterface "killall qperf"
		if [[ $? == 0 ]]; then
			echo "Successfully killed qperf on $lsTxInterface"
		fi
	done
	echo "Exiting with status 5; SIGTERM"
	exit 5;
}

trap exit_on_signal_SIGINT SIGINT
trap exit_on_signal_SIGTERM SIGTERM

echo ""
echo "#### #### #### #### #### #### #### #### #### #### #### #### #### #### ="
echo "Testing all high speed interfaces against $lsRxInterface"
echo "#### #### #### #### #### #### #### #### #### #### #### #### #### #### ="
echo "$1 to $2"

while [[ $repeatCounter < $numberOfRepeats ]]; do
for rxNode in ${hsNodes[@]}
do
	lsRxInterface=`echo $rxNode|cut -d \- -f 1`


	for txNode in ${hsNodes[@]}
	do
		lsTxInterface=`echo $txNode|cut -d \- -f 1`
		if [ "$txNode" != "$rxNode" ]; then

			#ssh $lsRxInterface numactl --physcpubind=10,11,12,13 --membind=0 qperf &
			ssh $lsRxInterface numactl --physcpubind=$pcpus --membind=$numaBind qperf &
			if [[ $? != 0 ]]; then
				echo "exiting 1"
				exit 1;
			fi

			#ssh $lsTxInterface "numactl --physcpubind=10,11,12,13 --membind=0 qperf -v -t $secs -ub -m 8972 $rxNode udp_bw"
			ssh $lsTxInterface "numactl --physcpubind=$pcpus --membind=$numaBind qperf -v -t $secs -ub -m 8972 $rxNode udp_bw"
			if [[ $? != 0 ]]; then
				echo "exiting 2"
				exit 2;
			fi

			ssh $lsRxInterface "killall qperf"
			if [[ $? != 0 ]]; then
				echo "exiting 3"
				exit 3;
			fi
		fi
	done
done

repeatCounter=$((repeatCounter + 1))

done


exit 0;

```

#### includes/include.sh#### 
```
[root@localhost bwTestStat]# cat includes/include.sh 
# .bashrc
echo "INCLUDE SCRIPTS"

export CHROOTDIR=/opt/chroots/hpc_os_images/



function show_qperf_statistics ()
{
ethX=$1
logFile="/root/bwTestStat/log.bwTest${ethX}InfRun.txt"

receivedGigaBits=({45..0})

count=0

for receivedResult in ${receivedGigaBits[@]}
do
cat $logFile | grep $receivedResult >> /dev/null;
	if [[ $? == 0 ]]; then
	list=$(cat $logFile | egrep -o " ${receivedResult}[\.]{1,1}| ${receivedResult} " | awk '{for(i=1;i<=NF;i++)printf "%.0f ",$i;print ""}'); 
	for entry in ${list[@]}
	do
		if [[ $entry == $receivedResult ]]; then
		count=$((count + 1))
		fi
	done
	if [[ $entry == $receivedResult ]]; then
		echo "$receivedResult Gb/s: $count"
	fi
	count=0
	fi
done

	return
}

export -f show_qperf_statistics



function show_network_RB_info ()
{
#!/bin/bash

if [[ $# == 2 ]]; then
	ssh $1 ethtool $2 
	ssh $1 ethtool -c $2 
	ssh $1 ethtool -i $2 
	ssh $1 ethtool -g $2 
	ssh $1 ethtool -l $2 
	ssh $1 sysctl net.core
elif [[ $# == 1 ]]; then
	ethtool $1
        ethtool -c $1
        ethtool -i $1
        ethtool -g $1
        ethtool -l $1
        sysctl net.core
else
	echo "provide nodes, example: $0 hpc_node01 eth3"
fi
	return
}

export -f show_network_RB_info



#THIS FUNCTION PRINTS NIC INFORMATION:
function show_ethX_info ()
{
if [[ $# == 2 ]]; then
	ssh $1 ethtool $2 
	ssh $1 ethtool -c $2 
	ssh $1 ethtool -i $2 
	ssh $1 ethtool -g $2 
	ssh $1 ethtool -l $2 
	echo -n "$2 is on NUMA node"
	ssh $1 "cat /sys/class/net/$2/device/numa_node"
	ssh $1 numactl -H
	ssh $1 sysctl net.core
elif [[ $# == 1 ]]; then

	ethtool $1 
	ethtool -c $1 
	ethtool -i $1 
	ethtool -g $1 
	ethtool -l $1 

	if [[ $(cat /sys/class/net/$1/device/numa_node) == "-1" ]]; then
		echo "No numa nodes exist"
	else 
		echo -n "$1 is on NUMA node "
		cat /sys/class/net/$1/device/numa_node
	fi

	numactl -H
	sysctl net.core
else
	echo "provide nodes, example: \" $0 hpc_node01 eth3 \" or interface name \" $0 em1 \" "
	echo "provide nodes, example: \" $0 hpc_node01 eth3 \" or interface name \" $0 em1 \" "
fi
	return
}

export -f show_ethX_info



#THIS FUNCTION PRINTS CPU INFORMATION:
function show_cpu_info ()
{
if [[ $# == 0 ]]; then

	cat /proc/cpuinfo
	lscpu

	# bios, system, baseboard, chassis, processor, memory, cache, connector, slot
	# /dev/mem
	dmidecode -t processor

	#ll /sys/devices/system/cpu/
	#ll /sys/devices/system/cpu/cpu[NUM]/cpufreq/
	# /proc/


	cpupower frequency-info || cpufreq-info
	if [[ $? != 0 ]]; then
		echo "Consider Installing \"cpupower\" or \"cpufreq-utils\""
	fi

	numactl -H

elif [[ $# == 1 ]]; then

	ssh $1 "cat /proc/cpuinfo"
	ssh $1 "lscpu"

	# bios, system, baseboard, chassis, processor, memory, cache, connector, slot
	# /dev/mem
	ssh $1 "dmidecode -t processor"

	#ll /sys/devices/system/cpu/
	#ll /sys/devices/system/cpu/cpu[NUM]/cpufreq/
	# /proc/


	ssh $1 "cpupower frequency-info || cpufreq-info"
	if [[ $? != 0 ]]; then
		echo "Consider Installing \"cpupower\" or \"cpufreq-utils\""
	fi

	ssh $1 "numactl -H"

else
	echo "provide nodes, example: $0 hpc_node01"
fi
	return
}

export -f show_cpu_info



function window_ethtool_stat ()
{
interf="eth3"

if [[ $# == 1 ]]; then
#	watch -d -n 0.1 ssh $1 'ethtool --statistics eth3 | grep -E "tx_packets|tx_bytes|rx_packets|rx_bytes|errors|dropped|collisions|aggregated|flushed|stopped|timeout|fail|filtered|clean"'
#	watch -d -n 0.1 ssh $1 "ethtool --statistics $interf | grep -E \"tx_packets|tx_bytes|rx_packets|rx_bytes|errors|dropped|collisions|aggregated|flushed|stopped|timeout|fail|filtered|clean\""
	gnome-terminal --geometry=28x32+2545+280 --title="$1 ETHTOOL STAT" --window-with-profile="minimized" -x bash -c "watch -d -n 0.1 ssh $1 \"ethtool --statistics $interf | grep -E 'tx_packets|tx_bytes|rx_packets|rx_bytes|errors|dropped|collisions|aggregated|flushed|stopped|timeout|fail|filtered|clean'\""
else
	echo "An argument is required: window_ethtool_stat hpc_node01"
fi
	return
}

export -f window_ethtool_stat 



function window_netstat ()
{
interf=eth3

if [[ $# == 1 ]]; then
#	watch -d -n 0.1 ssh $1 "netstat --interfaces=$interf; netstat --statistics --udp"
	
	gnome-terminal --geometry=85x25+1300+280 --title="$1 NETSTAT" --window-with-profile="minimized" -x bash -c "watch -d -n 0.1 ssh $1 \"netstat --interfaces=eth3; netstat --statistics --udp\""
else
	echo "An argument is required: window_ethtool_stat hpc_node01"
fi
	return
}

export -f window_netstat 



function window_proc_interrupts ()
{
interf=eth3


if [[ $# == 1 ]]; then
	#watch -d -n 0.1 ssh $1 "egrep \"CPU\|$interf\" /proc/interrupts"
	gnome-terminal --geometry=345x5+0+0 --title="$1 PROC IRQS" --profile="minimized" -x bash -c "watch -d -n 0.1 ssh $1 \"egrep 'CPU\|eth3' /proc/interrupts\""
else
	echo "An argument is required: window_proc_interrupts hpc_node01"
fi
	return
}

export -f window_proc_interrupts 



function window_proc_softirqs ()
{
interf="eth3"

if [[ $# == 1 ]]; then
	#watch -d -n 1 ssh $1 "egrep 'CPU\|TX\|RX' /proc/softirqs"
	gnome-terminal --geometry=325x5+2450+0 --title="$1 SOFT IRQS" --window-with-profile="minimized" -x bash -c "watch -d -n 1 ssh $1 \"egrep 'CPU\|TX\|RX' /proc/softirqs\""
	
else
	echo "PROBLEMA in window_ethtool_stat.sh!!!"
fi

return
}

export -f window_proc_softirqs



function window_sensors ()
{
interf=eth3

if [[ $# == 1 ]]; then
	#watch -d -n 0.1 ssh $1 "sensors"
	gnome-terminal --geometry=59x37+2970+280 --title="$1 SENSORS" --window-with-profile="minimized" -x bash -c "watch -d -n 0.1 ssh $1 \"sensors\""
else
	echo "PROBLEMA: need argument to be passed to netstat.sh "
fi

return
}

export -f window_sensors



function window_softnet_stat ()
{
if [[ $# == 1 ]]; then
	#watch -d -n 0.1 ssh $1 cat /proc/net/softnet_stat
	gnome-terminal --geometry=90x30+0+280 --title="$1 SOFTNET STAT" --window-with-profile="minimized" -x bash -c "watch -d -n 0.1 ssh $1 cat /proc/net/softnet_stat"
else
        echo "PROBLEMA window_softnet_stat.sh!!!"
fi

return
}

export -f window_softnet_stat


function window_qperf_statistics ()
{
ethX=$1
#if [[ $# == 1 ]]; then
	gnome-terminal --geometry=64x30+0+280 --title="$1 QPERF STATISTICS" --window-with-profile="minimized" -x bash -c "watch -d -n 0.1 show_qperf_statistics $ethX"
#else
#        echo "PROBLEMA window_softnet_stat.sh!!!"
#fi

return
}

export -f window_qperf_statistics



function open_windows_3_displays ()
{
#window_proc_interrupts hpc_node02

if [[ $# == 2 ]]; then
#	gnome-terminal --geometry=345x5+0+0 --title="$1 PROC IRQS" --profile="minimized" -x bash -c "window_proc_interrupts $1"
#	gnome-terminal --geometry=345x5+0+150 --title="$2 PROC IRQS" --window-with-profile="minimized" -x bash -c "window_proc_interrupts $2"
	window_proc_interrupts $1
	window_proc_interrupts $2
#	gnome-terminal --geometry=325x5+2450+0 --title="$1 SOFT IRQS" --window-with-profile="minimized" -x bash -c "window_proc_softirqs $1"
#	gnome-terminal --geometry=326x5+2450+155 --title="$2 SOFT IRQS" --window-with-profile="minimized" -x bash -c "window_proc_softirqs $2"
	window_proc_softirqs $1
	window_proc_softirqs $2
#	gnome-terminal --geometry=90x30+0+280 --title="$1 SOFTNET STAT" --window-with-profile="minimized" -x bash -c "window_softnet_stat $1"
#	gnome-terminal --geometry=90x30+650+280 --title="$2 SOFTNET STAT" --window-with-profile="minimized" -x bash -c "window_softnet_stat $2"
	window_softnet_stat $1
	window_softnet_stat $2
#	gnome-terminal --geometry=85x25+1300+280 --title="$1 NETSTAT" --window-with-profile="minimized" -x bash -c "window_netstat $1"
#	gnome-terminal --geometry=85x25+1925+280 --title="$2 NETSTAT" --window-with-profile="minimized" -x bash -c "window_netstat $2"
	window_netstat $1
	window_netstat $2	
#	gnome-terminal --geometry=28x32+2545+280 --title="$1 ETHTOOL STAT" --window-with-profile="minimized" -x bash -c "window_ethtool_stat $1"
#	gnome-terminal --geometry=28x32+2750+280 --title="$2 ETHTOOL STAT" --window-with-profile="minimized" -x bash -c "window_ethtool_stat $2"
	window_ethtool_stat $1
	window_ethtool_stat $2

#	gnome-terminal --geometry=59x37+2970+280 --title="$1 SENSORS" --window-with-profile="minimized" -x bash -c "window_sensors $1"	
#	gnome-terminal --geometry=59x37+3400+280 --title="$2 SENSORS" --window-with-profile="minimized" -x bash -c "window_sensors $2"	
	window_sensors $1
	window_sensors $2

else
	echo "provide nodes, example: $0  hpc_node01 hpc_node02 !"
fi

return
}



function set_hpc_network_params ()
{
wwsh ssh hpc_node[$1-$2] "ethtool -L eth3 tx 1 rx 1"
wwsh ssh hpc_node[$1-$2] "ethtool -G eth3 rx 8192 tx 4096"
wwsh ssh hpc_node[$1-$2] "sysctl -w net.core.netdev_budget=600"
return
}

function pingnodes ()
{
nodes=(
c2node{01...06}
c2node{09...14}
)

for anode in ${nodes[@]}
do
ssh $i "exit"
  if [[ $? == 0 ]]; then
    echo "$anode is online"
  else
    echo "!!!$anode is offline!!!"
  fi
done
return
}
```
