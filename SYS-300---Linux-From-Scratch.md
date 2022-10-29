In this page I will detail my experience working through [Linux From Scratch](https://www.linuxfromscratch.org/)

***
## Specifications:
Version of the book I am using: [Version 11.2-systemd](https://www.linuxfromscratch.org/lfs/downloads/stable-systemd/LFS-11.2-SYSTEMD-BOOK.pdf)

Host OS: Windows 10

Virtualization software: VMware Workstation 16

I setup a mothership VM, where I would build the Linux system, with the following specifications:  

* VM Name: MOTHERSHIP-SYS300
* OS: Xubuntu 20.04
* RAM: 8GB
* Processor: 1 (2 cores)
* Disks: 2 50GB
* * Second disk labeled "LFS.vmdk"
* BIOS Boot

## Chapter 2. Preparing the Host System

After setting up my mothership OS I ran a ```sudo apt update``` and copied the following code into script [version-check.sh](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SYS300/version-check.sh) (not my own creation, came from book but stored on Github for convenience) on the mothership (checks for right versions/software):
```
#!/bin/bash
# Simple script to list version numbers of critical development tools
export LC_ALL=C
bash --version | head -n1 | cut -d" " -f2-4
MYSH=$(readlink -f /bin/sh)
echo "/bin/sh -> $MYSH"
echo $MYSH | grep -q bash || echo "ERROR: /bin/sh does not point to bash"
unset MYSH

echo -n "Binutils: "; ld --version | head -n1 | cut -d" " -f3-
bison --version | head -n1

if [ -h /usr/bin/yacc ]; then
  echo "/usr/bin/yacc -> `readlink -f /usr/bin/yacc`";
elif [ -x /usr/bin/yacc ]; then
  echo yacc is `/usr/bin/yacc --version | head -n1`
else
  echo "yacc not found"
fi

echo -n "Coreutils: "; chown --version | head -n1 | cut -d")" -f2
diff --version | head -n1
find --version | head -n1
gawk --version | head -n1

if [ -h /usr/bin/awk ]; then
  echo "/usr/bin/awk -> `readlink -f /usr/bin/awk`";
elif [ -x /usr/bin/awk ]; then
  echo awk is `/usr/bin/awk --version | head -n1`
else
  echo "awk not found"
fi

gcc --version | head -n1
g++ --version | head -n1
grep --version | head -n1
gzip --version | head -n1
cat /proc/version
m4 --version | head -n1
make --version | head -n1
patch --version | head -n1
echo Perl `perl -V:version`
python3 --version
sed --version | head -n1
tar --version | head -n1
makeinfo --version | head -n1  # texinfo version
xz --version | head -n1

echo 'int main(){}' > dummy.c && g++ -o dummy dummy.c
if [ -x dummy ]
  then echo "g++ compilation OK";
  else echo "g++ compilation failed"; fi
rm -f dummy.c dummy
```
Which resulted in:  
![Initial_version_check](https://user-images.githubusercontent.com/71083461/195162590-774a162e-0482-4369-a702-11124b531210.PNG)  

So I then had to install the un-acquired software with the command:
* ```sudo sudo apt install binutils bison diffutils findutils gawk gcc g++ make m4 texinfo -y```

And also added a symbolic link between bash and /bin/sh with the command:
* ```sudo ln -sf bash /bin/sh```

With this set I got a clean run of [version-check.sh](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SYS300/version-check.sh):  
![Final_version_check](https://user-images.githubusercontent.com/71083461/195163206-122f2509-ca2b-456f-8623-6cfee32a9441.PNG)  

With that set, I used the following command to check for what my "LFS.vmdk" disk had been called in the mothership:
* ```lsblk```

Which resulted in the disk being labeled the name ```sdb``` (full path ```/dev/sdb```)

I then became root, ```sudo su``` or ```sudo -i```, and partitioned the ```sdb``` disk with the command:
* ```cfdisk /dev/sdb```

In ```cfdisk```, I setup the following partition table (followed highly recommended partitions from the book section 2.4):  
In a spreadsheet:  
![image](https://user-images.githubusercontent.com/71083461/195165410-40aafd57-2b64-4bcc-ba60-ac994a9502c1.png)  

Created in ```cfdisk```:  
![cfdisk_table](https://user-images.githubusercontent.com/71083461/195165497-39e709bc-c1f9-4997-8775-10784b00dd8c.PNG)  

Then, after writing and exiting ``cfdisk``, I used the following commands to create the filesystem (“-L” is for labeling, **MAKE SURE TO SET THE RIGHT PARTITIONS TO THE RIGHT TYPE/LABEL -- reference spreadsheet and ```lsblk```**):
* ```mkfs.ext2 /dev/sdb2 -L BOOTLFS```
* * Sets the type of the partition to ext2, suitable for small infrequently updated partitions, labels it "BOOTLFS"
* ```mkfs.ext4 /dev/sdb3 -L ROOTLFS```
* * Sets the type of the partition to ext4, labels it "ROOTLFS"
* ```mkfs.ext4 /dev/sdb4 -L HOMELFS```
* * Sets the type of the partition to ext4, labels it "HOMELFS"

File system created:  
![file_system_created](https://user-images.githubusercontent.com/71083461/195168312-ecd8d8a5-be97-4b1a-b928-4f40faee8ea1.PNG)  


Then I set the $LFS environment variable for my user (**differs from book so that it does not need to be reset when changing users**):
* ```echo “export LFS=/mnt/lfs” >> ~/.bashrc```
* ```source ~/.bashrc```
* ```echo $LFS ```
* * Checks if the variable is working

I would repeat the above commands for root.  

Then I mounted the LFS partitions/enabled the swap partition with the commands:
* ```mkdir -pv $LFS```
* ```mount -v -t ext4 /dev/sdb3 $LFS```
* ```mkdir -v $LFS/home```
* ```mount -v -t ext4 /dev/sdb4 $LFS/home```
* ```/sbin/swapon -v /dev/sdb5```

After this, I deviated from the book to setup automatic mounting so I could restart the system during the build process.

I used the command ```sudo blkid``` to get the UUID of ```sdb5``` swap partition, I copied this number.
![temp](https://user-images.githubusercontent.com/71083461/195173070-c8d421c5-c715-4823-a270-9d0c6f954f20.PNG)


I then finally set the needed partitions to mount/enable on reboot in the “/etc/fstab” file with the following text added (tabs inbetween items):
```
/dev/sdb3	/mnt/lfs		ext4	defaults	1	1
/dev/sdb4	/mnt/lfs/home	ext4	defaults	1	1
UUID="{UUID of sdb5}"	none	swap	sw	0	0 
```

![image](https://user-images.githubusercontent.com/71083461/195171539-da0cc825-16d3-4b30-b09c-c07ffd183640.png)

With all of this set, the command ```lsblk /dev/sdb -f``` should generate the following
![image](https://user-images.githubusercontent.com/71083461/195194830-934cb79f-bd69-4a1b-9e64-5710585bca20.png)




<!--
## Chapter 3. Packages and Patches
## Chapter 4. Final Preparations
## Chapter 5. Compiling a Cross-Toolchain
## Chapter 6. Cross Compiling Temporary Tools
## Chapter 7. Entering Chroot and Building Additional Temporary Tools
## Chapter 8. Installing Basic System Software
## Chapter 9. System Configuration
## Chapter 10. Making the LFS System Bootable
## Chapter 11. The End
-->

### Sources (Not Linux From Scratch)
* https://linuxize.com/post/how-to-create-symbolic-links-in-linux-using-the-ln-command/
* https://forums.linuxmint.com/viewtopic.php?t=306917