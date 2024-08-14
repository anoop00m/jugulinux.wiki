Perform **SMART** stats check

1. Print all of the SMART data

***
smartctl -a $DEVICE
***


2. If the server is using a RAID card such as LSI you will need to find the device ID and add additional commands to get the full results.

You can use SCAN command to get the numbers

****
smartctl --scan
****

For example:

****
[root@~]# smartctl --scan
/dev/sda -d scsi # /dev/sda, SCSI device
/dev/sdb -d scsi # /dev/sdb, SCSI device
/dev/bus/0 -d megaraid,6 # /dev/bus/0 [megaraid_disk_06], SCSI device
/dev/bus/0 -d megaraid,7 # /dev/bus/0 [megaraid_disk_07], SCSI device
/dev/bus/0 -d megaraid,8 # /dev/bus/0 [megaraid_disk_08], SCSI device
/dev/bus/0 -d megaraid,9 # /dev/bus/0 [megaraid_disk_09], SCSI device
****

3. For SATA based disks

****
smartctl -a -d sat+megaraid,$DevID /dev/$Block
****

4. Storcli Example

a. Run the following:

****
storcli /c0 show
****



b. Find the DID

***
### ------------------------------------------------------------------------
### EID:Slt DID State DG     Size Intf Med SED PI SeSz Model        Sp Type
### ------------------------------------------------------------------------
### 252:0     7 Onln   0 931.0 GB SATA HDD N   N  512B ST1000NX0313 U  -
### 252:1     6 Onln   0 931.0 GB SATA HDD N   N  512B ST1000NX0313 U  -
### 252:2     8 Onln   0 931.0 GB SATA HDD N   N  512B ST1000NX0313 U  -
### 252:3     9 Onln   0 931.0 GB SATA HDD N   N  512B ST1000NX0313 U  -
### ------------------------------------------------------------------------
***

For this example the DID is listed as 7,6,8,9



5. For SAS based disks

***
smartctl -a -d megaraid,$DevID /dev/$Block
***


6. Perform SMART Self Diagnostics Testing

- Perform a short offline SMART test as part of the initial ticket creation and logging

smartctl -t short $DEVICE

- Perform an extended offline SMART test after the initial short offline SMART test completed

smartctl -t long $DEVICE
