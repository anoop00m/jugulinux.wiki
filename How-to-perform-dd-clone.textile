Here is the scenario:

Found that drive is having very bad Reallocated Sectors and we need to transfer data to other drive.

**sda:**
**^[[CSerial Number: S12PNEAD407025E**
**Reallocated Sectors - 265**
**Active: 8 years and 192 days**

The client should schedule to replace the disk immediately as the primary disk has a serious risk of failure. Not only is it past our threshold of 50 reallocated sectors, but there are bad blocks and 1% life left of the disk.They should schedule the restore immediately before disk failure. 


1. Here the primary disk size 120 GB and we took 256 GB SSD drive because when we perform dd clone it might require more space than 120 GB. Otherwise you might encountered below error:

===

**root@server [~]# dd if=/dev/sda | pv | dd of=/dev/sdc bs=1M conv=noerror,sync**
**dd: error writing ‘/dev/sdc’: No space left on device                                       <=>                                                               ]**
 **7.9GiB 0:12:05 [11.2MiB/s] [                                                                 <=>                                                             ]**
**41+114433 records in**
**114473+0 records out**
**120034123776 bytes (120 GB) copied, 739.669 s, 162 MB/s**

===

2. We need to place the new drive in slot 3 because slot 1 booked by primary drive and slot 2 booked by 1 TB drive. ( Make sure to shutdown the server if you need insert the drive )

3. Once the server boot we can see the new drive list:

===

**root@server [~]# lsblk**
**NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT**
**sda      8:0    0 119.2G  0 disk**
**├─sda1   8:1    0 476.9M  0 part /boot**
**├─sda2   8:2    0   2.9G  0 part /var/tmp**
**├─sda3   8:3    0   1.9G  0 part [SWAP]**
**├─sda4   8:4    0   114G  0 part /**
**└─sda5   8:5    0     1M  0 part**
**sdb      8:16   0 465.8G  0 disk**
**├─sdb1   8:17   0 465.8G  0 part /backup**
**└─sdb2   8:18   0     1M  0 part**
**sdc      8:32   0 238.5G  0 disk**

===

4. Now we can see the new drive labeled sdc is visible. And we need to clear the data/metadata is present in this drive:

===

**root@server [~]# dd if=/dev/zero of=/dev/sdc bs=1M status=progress**
**255748734976 bytes (256 GB) copied, 478.318128 s, 535 MB/s**
**dd: error writing ‘/dev/sdc’: No space left on device**
**244199+0 records in**
**244198+0 records out**
**256060514304 bytes (256 GB) copied, 483.44 s, 530 MB/s**

===

5. After that please format the disk as posted below:

===

**[root@server1 ~]# mkfs.ext4 /dev/sdc**
**mke2fs 1.45.6 (20-Mar-2020)**
**Found a gpt partition table in /dev/sdc**
**Proceed anyway? (y,N) y**
**Creating filesystem with 244190646 4k blocks and 61054976 inodes**
**Filesystem UUID: f4f6abfc-e0bc-47e3-9dee-e07312cf4488**
**Superblock backups stored on blocks:**
**32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208,**
**4096000, 7962624, 11239424, 20480000, 23887872, 71663616, 78675968,**
**102400000, 214990848**

**Allocating group tables: done**
**Writing inode tables: done**
**Creating journal (262144 blocks): done**
**Writing superblocks and filesystem accounting information: done**

===

6. Now we need to do the main part that is dd clone.

===

**root@server [~]# dd if=/dev/sda of=/dev/sdc bs=1G status=progress**
**128035676160 bytes (128 GB) copied, 387.928155 s, 330 MB/s**
**119+1 records in**
**119+1 records out**
**128035676160 bytes (128 GB) copied, 391.886 s, 327 MB/s**

===

if specifies the input file (source disk).
of specifies the output file (target disk).
bs specifies the block size (64K is a common choice, but you can adjust this, so I have used 1GB which improve the performance of dd clone and will transfer large block size)

7. So dd clone will helps to move all the partitions and data, see the below result:

===

**root@server [~]# lsblk**
**NAME MAJ:MIN RM SIZE RO TYPE MOUNTPOINT**
**sda 8:0 0 119.2G 0 disk**
**├─sda1 8:1 0 476.9M 0 part /boot**
**├─sda2 8:2 0 2.9G 0 part /var/tmp**
**├─sda3 8:3 0 1.9G 0 part [SWAP]**
**├─sda4 8:4 0 114G 0 part /**
**└─sda5 8:5 0 1M 0 part**
**sdb 8:16 0 465.8G 0 disk**
**├─sdb1 8:17 0 465.8G 0 part /backup**
**└─sdb2 8:18 0 1M 0 part**
**sdc 8:32 0 238.5G 0 disk**
**├─sdc1 8:33 0 476.9M 0 part**
**├─sdc2 8:34 0 2.9G 0 part**
**├─sdc3 8:35 0 1.9G 0 part**
**├─sdc4 8:36 0 114G 0 part**
**└─sdc5 8:37 0 1M 0 part**

===

8. Now we need to shutdown this server and remove the new drive and place it on a test server. If everything looks fine, you can place the new drive on the primary drive slot and move the affected drive to inventory.

**Final look:**

**root@server [~]# lsblk**
**NAME MAJ:MIN RM SIZE RO TYPE MOUNTPOINT**
**sda 8:0 0 238.5G 0 disk**
**├─sda1 8:1 0 476.9M 0 part /boot**
**├─sda2 8:2 0 2.9G 0 part /var/tmp**
**├─sda3 8:3 0 1.9G 0 part [SWAP]**
**├─sda4 8:4 0 114G 0 part /**
**└─sda5 8:5 0 1M 0 part**
**sdb 8:16 0 465.8G 0 disk**
**├─sdb1 8:17 0 465.8G 0 part /backup**
**└─sdb2 8:18 0 1M 0 part**

Now verify the data and partitions are available as same as /dev/sda drive.

Note: Before doing we need to take necessary backups and place it on backup drive if available.