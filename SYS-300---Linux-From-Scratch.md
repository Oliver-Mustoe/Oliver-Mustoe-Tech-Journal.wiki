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

## Chapter 3. Packages and Patches
***NOTE:*** All commands run as root

With my partitions set, I used the following command (see note) to make a directory where I will download all of my packages and patches needed in future chapters with the command:
* ```mkdir -v $LFS/sources```

Then I would make the directory writable and sticky with the following command:
* ```chmod -v a+wt $LFS/sources```

(**NOTE:** I originally missed the above ```chmod``` command and did it later, but as it was prescribed in this chapter, I feel it should still go here.)

I then made this [pastebin](https://pastebin.com/raw/XCYCKVip) based on the [wget-list-systemd](https://www.linuxfromscratch.org/lfs/view/stable-systemd/wget-list-systemd) from the book. I made the [pastebin](https://pastebin.com/raw/XCYCKVip) to update the packages expat, Python, and zlib.

I then used ```wget``` to download the pastebin as "wget-list-systemd" with the command:
* ```wget -O wget-list-systemd https://pastebin.com/raw/XCYCKVip```

I then used that to download all of the packages and patches with the command:
* ```wget --input-file=wget-list-systemd --continue --directory-prefix=$LFS/sources```

To double check, I downloaded a "md5sums" file in the ```$LFS/sources``` directory to verify all of the correct packages are downloaded with the following commands:
```bash
wget https://www.linuxfromscratch.org/lfs/view/stable-systemd/md5sums
pushd $LFS/sources
md5sum -c md5sums
popd
```

**NOTE:** The above commands will result in 4 listed files not being able to be read, this is since I upgraded from when the "md5sums" list was made. Below is a screenshot showing that 4 packages are missing, and using ```egrep```, that they are in fact not missing:   
![md5_checksum_m2](https://user-images.githubusercontent.com/71083461/199023872-6208d410-784e-4ea3-8cb7-e451f891c596.PNG)

**NOTE 2:** I would later upgrade Python from 3.10.7 to 3.10.8 with the following commands (included making this [python pastebin](https://pastebin.com/raw/6k4Y6DLC)):
```bash
rm $LFS/sources/python-3.10.7-docs-html.tar.bz2
rm $LFS/sources/Python-3.10.7.tar.xz
wget -O python-update https://pastebin.com/raw/6k4Y6DLC
wget --input-file=python-update --continue --directory-prefix=$LFS/sources
```

## Chapter 4. Final Preparations
**NOTE:** All commands run as root

After getting the needed packages and files, I created the required directory layout with the following commands:
```bash
mkdir -pv $LFS/{etc,var} $LFS/usr/{bin,lib,sbin}

for i in bin lib sbin; do ln -sv usr/$i $LFS/$i; done

case $(uname -m) in x86_64) mkdir -pv $LFS/lib64 ;; esac
```

I then made a separate directory for the cross-complier with the command:
* ```mkdir -pv $LFS/tools```

After this I would create an lfs user who is a member of the lfs group (with a home directory, bash shell, no ```/etc/skel`` directory copying, no password) with the commands:
```bash
groupadd lfs
useradd -s /bin/bash -g lfs -m -k /dev/null lfs
```

I then used the following commands to make the lfs user the directory owner of $LFS, thereby giving full access to everything in $LFS, with the commands:
```bash
chown -v lfs $LFS/{usr{,/*},lib,var,etc,bin,sbin,tools}
case $(uname -m) in x86_64) chown -v lfs $LFS/lib64 ;; esac
```

Below is a screenshot showing the previous commands in this chapter used:  
![LFS_user_creation_with_directory_creation_above_m2](https://user-images.githubusercontent.com/71083461/199027010-4e09b47e-8089-48e5-84b6-4364e44229ae.PNG)

With these commands finished, I could login as lfs with the command:
* ```su - lfs```

While I was logged in as lfs, I created a new ```~/.bash_profile``` with the following commands to ensure no bad environmental variables from the host system go into the build environment (ensuring a clean environment):
```bash
cat > ~/.bash_profile << "EOF"
exec env -i HOME=$HOME TERM=$TERM PS1='\u:\w\$ ' /bin/bash
EOF
```

Screenshot of above commands:  
![lfs_bash_creation_pt1_m2](https://user-images.githubusercontent.com/71083461/199030380-36d3a44d-950c-4a77-8d0c-f5004f603022.PNG)


I then created a .bashrc file with the following commands:
```bash
cat > ~/.bashrc << "EOF"
set +h
umask 022
LFS=/mnt/lfs
LC_ALL=POSIX
LFS_TGT=$(uname -m)-lfs-linux-gnu
PATH=/usr/bin
if [ ! -L /bin ]; then PATH=/bin:$PATH; fi
PATH=$LFS/tools/bin:$PATH
CONFIG_SITE=$LFS/usr/share/config.site
export LFS LC_ALL LFS_TGT PATH CONFIG_SITE
EOF
```
The settings in the new .bashrc explained (descending order, ```set +h``` is 1):
1. Turn off bash's hash function
2. Set newly created files and directories to only be writable by owner, but readable/executable by anyone
3. Set the LFS variable
4. Set the LC_ALL variable (for the chroot environment)
5. Set the LFS_TGT variable (important for building cross compiler and linker in the temporary toolchain)
6. Set the PATH variable (for chapter 5)
7. Add ```/bin``` to the PATH variable if not sym link
8. Put ```$LFS/tools/bin``` ahead of the standard PATH (prioritizes cross-compiler)
9. Set CONFIG_SITE variable (override contamination from host config items)
10. Export the variables for use within any sub-shell

Screenshot of above commands:  
![lfs_bash_creation_pt3_m2](https://user-images.githubusercontent.com/71083461/199030513-7ef8d987-7c30-4613-9abc-ce0d8cc4e9db.PNG)

I also did the following command to check for the presence ```/etc/bash.bashrc``` (and moving if it is) with the command:
* ```[ ! -e /etc/bash.bashrc ] || mv -v /etc/bash.bashrc /etc/bash.bashrc.NOUSE```

I then used the following command to complete the environment with sourcing the user profile using the following command:
* ```source ~/.bash_profile```

Below screenshot shows the completed lfs user:  
![lfs_bash_creation_pt4_m2](https://user-images.githubusercontent.com/71083461/199030261-65d91a21-e161-4260-9d1f-8a0d4816594a.PNG)

## Chapter 5. Compiling a Cross-Toolchain
After completing the environmental setup, I compiled several programs for a cross-toolchain. For each program compiled below is included its name, directory my commands start in, pass (if needed), all commands run during compilation, and a short summary of the commands below.

#### Binutil - Pass 1 (from $LFS/sources, put in time to measure SBU):
```bash
tar -xf binutils-2.39.tar.xz
mv binutils-2.39 binutils
cd binutils
mkdir -v build
cd build
time { ../configure --prefix=$LFS/tools --with-sysroot=$LFS --target=$LFS_TGT --disable-nls --enable-gprofng=no --disable-werror && make && make install; }
```
**Binutil summary:** Extracted and changed the directory name to remove version number from package. Then entered and created a dedicated build directory, where I prepared the package to be compiled (prep install of the Binutil programs in the ```$LFS/tools``` directory, look at $LFS for the target of the system libraries, adjust Binutil build system for building a cross linker, disable internationalization/building gprofn, and finally prevent the build from stopping from warnings). With the packaged configured I compiled/installed the packaged.

**NOTE:** With using the time command, found SBU was about 2 minutes flat (see screenshot below):   
![SBU_m2](https://user-images.githubusercontent.com/71083461/199142496-89898ef7-c8ca-4972-ba2d-fd811ab115ec.PNG)  


#### GCC (from $LFS/sources)
```bash
tar -xf gcc-12.2.0.tar.xz
mv gcc-12.2.0 gcc
cd gcc
tar -xf ../mpfr-4.1.0.tar.xz
mv -v mpfr-4.1.0 mpfr
tar -xf ../gmp-6.2.1.tar.xz
mv -v gmp-6.2.1 gmp
tar -xf ../mpc-1.2.1.tar.gz
mv -v mpc-1.2.1 mpc
case $(uname -m) in x86_64) sed -e '/m64=/s/lib64/lib/' -i.orig gcc/config/i386/t-linux64 ;; esac
mkdir -v build
cd build
../configure --target=$LFS_TGT --prefix=$LFS/tools --with-glibc-version=2.36 --with-sysroot=$LFS --with-newlib --without-headers --disable-nls --disable-shared--disable-multilib--disable-decimal-float --disable-threads --disable-libatomic --disable-libgomp --disable-libquadmath --disable-libssp--disable-libvtv--disable-libstdcxx --enable-languages=c,c++
make
make install
cd ..
cat gcc/limitx.h gcc/glimits.h gcc/limity.h > `dirname $($LFS_TGT-gcc -print-libgcc-file-name)`/install-tools/include/limits.h
```
**GCC summary:** Extracted and changed the directory name to remove version number from package. Then entered, unpacked GMP, MPFR, and MPC packages in the directory (as well as removing their version numbers), set the default directory for 64-bit libraries to "lib" (x86_64 hosts only), and created a dedicated build directory. In the build directory, I prepared the package to be compiled (specify version of gblic, ensure inhibit_libc constant is definied when building libgcc, no headers, use GCC internal libraries statically, disable multilib config, disable other features that will fail to compile, set C and C++ compilers to be built). With the packaged configured I compiled/installed the packaged. Finally, I moved out of the build directory and created a full version of the internal headers (same as what GCC would do in normal circumstances.)

#### Linux-5.19.2 (from $LFS/sources)
```bash
tar -xf linux-5.19.2.tar.xz
cd linux-5.19.2
make mrproper
make headers
find usr/include -type f ! -name '*.h' -delete
cp -rv usr/include $LFS/usr
```
**Linux summary:** Extracted and entered the Linux folder, made sure there was no stale files embedded, and extracted the user-visible kernel headers from the source. 

## Glibc-2.36 (from $LFS/sources)
```bash
tar -xf glibc-2.36.tar.xz
cd glibc-2.36
case $(uname -m) in i?86)   ln -sfv ld-linux.so.2 $LFS/lib/ld-lsb.so.3 ;; x86_64) ln -sfv ../lib/ld-linux-x86-64.so.2 $LFS/lib64; ln -sfv ../lib/ld-linux-x86-64.so.2 $LFS/lib64/ld-lsb-x86-64.so.3 ;; esac
patch -Np1 -i ../glibc-2.36-fhs-1.patch
mkdir -v build
cd build
echo "rootsbindir=/usr/sbin" > configparms
../configure --prefix=/usr --host=$LFS_TGT --build=$(../scripts/config.guess) --enable-kernel=3.2 --with-headers=$LFS/usr/include libc_cv_slibdir=/usr/lib
make
make DESTDIR=$LFS install
sed '/RTLDLIST=/s@/usr@@g' -i $LFS/usr/bin/ldd
echo 'int main(){}' | $LFS_TGT-gcc -xc - 
readelf -l a.out | grep ld-linux
$LFS/tools/libexec/gcc/$LFS_TGT/12.2.0/install-tools/mkheaders
```
**Gblic summary:** Extracted and entered the folder. Then I created a sym link for LSB complaince/created a compatibility sym link for proper operation of dynamic library loader. Afterwards I applied the FHS patch, created and moved into a dedicated build directory, and ensured that the ldconfig and sln utilities were installed. Then I prepared for compilation (configure Glib's build system to itself be cross-compiled with the cross-linker and cross compiler in ```$LFS/tools```, compile the library for 3.2+ Linux kernals, use headers recently installed in ```$LFS/usr/include```, and finally install library in /usr/lib.) Then I compiled/installed the package, as well as fixing the hardcoded path to the exec loader in ldd script. **I THEN DID THE SANITY CHECK (SEE SCREENSHOT BELOW, DIFFERS FROM BOOK ACCORDING TO ERRATA)** and finalized the installation of the limits.h header.

Sanity check screenshot:  
![Sanity_check_m2](https://user-images.githubusercontent.com/71083461/199141379-803a9426-252b-4d27-98f2-29005e02a0e8.PNG)


#### Libstdc++ (from $LFS/sources)
```bash
cd gcc
mkdir -v build2
cd build2
../libstdc++-v3/configure  --host=$LFS_TGT  --build=$(../config.guess)--prefix=/usr --disable-multilib  --disable-nls --disable-libstdcxx-pch--with-gxx-include-dir=/tools/$LFS_TGT/include/c++/12.2.0
make
make DESTDIR=$LFS install
rm -v $LFS/usr/lib/lib{stdc++,stdc++fs,supc++}.la
```
**Libstdc++ summary:** Entered the GCC folder, created a new build folder, prepared for compilation (specified to use newly created cross compiler, prevented installation of precompiled files, installed directory for include files.) With the packaged configured I compiled/installed the packaged. Finally I removed the libtool archive files.

With all of this complete, the following test should work (see screenshot, MUST BE IN THE SAME DIRECTORY, ```milestone2.cpp``` must be filled with that information before running commands!):
![Milestone2_check_m2](https://user-images.githubusercontent.com/71083461/199142650-1a48a2f3-c6c9-45fe-bea3-10e3ac1796ac.PNG)

Later, I would cleanup the extracted directories (**NOT GBLIC**) with the following commands from ```$LFS/sources```:
```
rm -rf binutils
rm -rf gcc
rm -rf linux-5.19.2
```

## Chapter 6. Cross Compiling Temporary Tools
In this chapter, I cross-compiled basic utilities using my the previously built cross-toolchain. All commands for building the basic utilities start in ```$LFS/sources``` unless otherwise specified. Below is the build commands I ran for each utility:

### M4-1.4.19:
```bash
tar -xf m4-1.4.19.tar.xz
cd m4-1.4.19
./configure --prefix=/usr --host=$LFS_TGT --build=$(build-aux/config.guess)
make
make DESTDIR=$LFS install
```

### Ncurses-6.3:
```bash
tar -xf ncurses-6.3.tar.xz
cd ncurses-6.3
sed -i s/mawk// configure
mkdir build
pushd build
../configure
make -C include
make -C progs tic
popd
./configure --prefix=/usr --host=$LFS_TGT --build=$(./config.guess) --mandir=/usr/share/man --with-manpage-format=normal --with-shared --without-normal --with-cxx-shared --without-debug --without-ada --disable-stripping --enable-widec
make
make DESTDIR=$LFS TIC_PATH=$(pwd)/build/progs/tic install
echo "INPUT(-lncursesw)" > $LFS/usr/lib/libncurses.so
```

### Bash-5.1.16:
```bash
tar -xf bash-5.1.16.tar.gz 
cd bash-5.1.16
./configure --prefix=/usr --build=$(support/config.guess) --host=$LFS_TGT --without-bash-malloc
make
make DESTDIR=$LFS install
ln -sv bash $LFS/bin/sh
```

### Coreutils-9.1:
```bash
tar -xf coreutils-9.1.tar.xz 
cd coreutils-9.1
./configure --prefix=/usr --host=$LFS_TGT --build=$(build-aux/config.guess) --enable-install-program=hostname --enable-no-install-program=kill,uptime
make
make DESTDIR=$LFS install
mv -v $LFS/usr/bin/chroot $LFS/usr/sbin
mkdir -pv $LFS/usr/share/man/man8
mv -v $LFS/usr/share/man/man1/chroot. $LFS/usr/share/man/man8/chroot.8
sed -i 's/"1"/"8"/ $LFS/usr/share/man/man8/chroot.8
```

### Diffutils-3.8:
```bash
tar -xf diffutils-3.8.tar.xz 
cd diffutils-3.8
./configure --prefix=/usr --host=$LFS_TGT
make
make DESTDIR=$LFS install
```

### File-5.42:
```bash
tar -xf file-5.42.tar.gz 
cd file-5.42
mkdir build
pushd build
../configure --disable-bzlib --disable-libseccomp --disable-xzlib --disable-zlib
make
popd
./configure --prefix=/usr --host=$LFS_TGT --build=$(./config.guess)
make FILE_COMPILE=$(pwd)/build/src/file
make DESTDIR=$LFS install
rm -v $LFS/usr/lib/libmagic.la
```

### Findutils-4.9.0:
```bash
tar -xf findutils-4.9.0.tar.xz 
cd findutils-4.9.0
./configure --prefix=/usr --localstatedir=/var/lib/locate --host=$LFS_TGT --build=$(build-aux/config.guess)
make
make DESTDIR=$LFS install
```
### Gawk-5.1.1:
```bash
tar -xf gawk-5.1.1.tar.xz 
cd gawk-5.1.1
sed -i 's/extras//' Makefile.in
./configure --prefix=/usr --host=$LFS_TGT --build=$(build-aux/config.guess)
make
make DESTDIR=$LFS install
```

### Grep-3.7:
```bash
tar -xf grep-3.7.tar.xz 
cd grep-3.7
./configure --prefix=/usr --host=$LFS_TGT
make
make DESTDIR=$LFS install
```

### Gzip-1.12:
```bash
tar -xf gzip-1.12.tar.xz 
cd gzip-1.12
./configure --prefix=/usr --host=$LFS_TGT
make
make DESTDIR=$LFS install
```

### Make-4.3:
```bash
tar -xf make-4.3.tar.gz 
cd make-4.3
./configure --prefix=/usr --host=$LFS_TGT --build=$(./config.guess) --mandir=/usr/share/man --with-manpage-format=normal --with-shared --without-normal --with-cxx-shared --without-debug --without-ada --disable-stripping --enable-widec
make
make DESTDIR=$LFS install
```

### Patch-2.7.6:
```bash
tar -xf patch-2.7.6.tar.gz 
cd patch-2.7.6
./configure --prefix=/usr --host=$LFS_TGT --build=$(build-aux/config.guess)
make
make DESTDIR=$LFS install
```
### Sed-4.8:
```bash
tar -xf sed-4.8.tar.gz 
cd sed-4.8
./configure --prefix=/usr --host=$LFS_TGT
make
make DESTDIR=$LFS install
```

### Tar-1.34:
```bash
tar -xf tar-1.34.tar.gz 
cd tar-1.34
./configure --prefix=/usr --host=$LFS_TGT --build=$(build-aux/config.guess)
make
make DESTDIR=$LFS install
```

### Xz-5.2.6:
```bash
tar -xf xz-5.2.6.tar.gz 
cd xz-5.2.6
./configure --prefix=/usr --host=$LFS_TGT --build=$(build-aux/config.guess) --disable-static --docdir=/usr/share/doc/xz-5.2.6
make
make DESTDIR=$LFS install
rm -v $LFS/usr/lib/liblzma.la
```

### Binutils-2.39 - Pass 2:
```bash
tar -xf binutils-2.39.tar.gz 
cd binutils-2.39
sed '6009s/$add_dir//' -i ltmain.sh
mkdir -v build
cd       build
../configure --prefix=/usr --build=$(../config.guess) --host=$LFS_TGT --disable-nls --enable-shared --enable-gprofng=no --disable-werror --enable-64-bit-bfd
make
make DESTDIR=$LFS install
rm -v $LFS/usr/lib/lib{bfd,ctf,ctf-nobfd,opcodes}.{a,la}
```

### GCC-12.2.0 - Pass 2:
```bash
tar -xf gcc-12.2.0.tar.gz 
cd gcc-12.2.0
tar -xf ../mpfr-4.1.0.tar.xz
mv -v mpfr-4.1.0 mpfr
tar -xf ../gmp-6.2.1.tar.xz
mv -v gmp-6.2.1 gmp
tar -xf ../mpc-1.2.1.tar.gz
mv -v mpc-1.2.1 mpc
case $(uname -m) in x86_64) sed -e '/m64=/s/lib64/lib/' -i.orig gcc/config/i386/t-linux64 ;; esac
sed '/thread_header =/s/@.*@/gthr-posix.h/' -i libgcc/Makefile.in libstdc++-v3/include/Makefile.in
mkdir -v build
cd       build
../configure --build=$(../config.guess) --host=$LFS_TGT --target=$LFS_TGT LDFLAGS_FOR_TARGET=-L$PWD/$LFS_TGT/libgcc --prefix=/usr --with-build-sysroot=$LFS --enable-initfini-array --disable-nls --disable-multilib --disable-decimal-float --disable-libatomic --disable-libgomp --disable-libquadmath --disable-libssp --disable-libvtv --enable-languages=c,c++
make
make DESTDIR=$LFS install
ln -sv gcc $LFS/usr/bin/cc
```

(**NOTE:** I originally messed up this step and needed to re-run the ```../configure``` command, the run ```make distclean``` and the run ```make``` and the commands required below.)

## Chapter 7. Entering Chroot and Building Additional Temporary Tools
In this chapter, I built the remaining missing bits of the temp system (tools needed by build machinery.) I also made use of a "chroot" environment for building. Until inside the chroot environment, all commands I run are as root.

First I changed the ownership of ```$LFS/*``` directories to root to prevent possible malicious manipulation with the lfs user with the commands:
```bash
chown -R root:root $LFS/{usr,lib,var,etc,bin,sbin,tools}
case $(uname -m) in x86_64) chown -R root:root $LFS/lib64 ;; esac
```

And then I used the following command to create directories for the file systems to be mounted:
* ```mkdir -pv $LFS/{dev,proc,sys,run}```

With those set, I manually mounted and populated /dev on the new system with bind mounting the MOTHERSHIP's /dev directory with the command.
* ```mount -v --bind /dev $LFS/dev```

I then used the following commands to mount the virtual kernel filesystems not already set:
```bash
mount -v --bind /dev/pts $LFS/dev/pts
mount -vt proc proc $LFS/proc
mount -vt sysfs sysfs $LFS/sys
mount -vt tmpfs tmpfs $LFS/run
```

I also used the following command to create a needed directory if ```/dev/shm``` is a sym link to ```/run/shm```:
* ```if [ -h $LFS/dev/shm ]; then mkdir -pv $LFS/$(readlink $LFS/dev/shm); fi```

I then needed to re-set my sym link for ```$LFS/lib64/ld-linux-x86-64.so.2``` since it had not been made earlier, this is a departure from the book as the link was SUPPOSED to be made earlier, but for some reason had not in my case (misspelling?) I did this with the following command (run from ```$LFS/lib64```):
* ```ln -sfv ../lib/ld-linux-x86-64.so.2 $LFS/lib64```

With my link re-set, I could use the following command to enter the chroot environment!:
```bash
chroot "$LFS" /usr/bin/env -i   \
    HOME=/root                  \
    TERM="$TERM"                \
    PS1='(lfs chroot) \u:\w\$ ' \
    PATH=/usr/bin:/usr/sbin     \
    /bin/bash --login
```

Screenshots showing the link process/chroot working:  
![Successful_chroot_m3](https://user-images.githubusercontent.com/71083461/202002434-885e4663-8f85-4762-9abc-0f1b90cb9740.PNG)  
![Successful_chroot__2m3](https://user-images.githubusercontent.com/71083461/202002451-a5f49166-e80b-473c-9c3b-3bfb11cfca18.PNG)

(**NOTE:** If I wanted to shutdown MOTHERSHIP now, I would need to re-mount the bind mount for /dev and the other unmounted virtual kernel filesystems!!!)

From here, all commands run will be inside the chroot environment!

Then I created some root-level directories needed with the command:
* ```mkdir -pv /{boot,home,mnt,opt,srv}```

Afterwards I created the required subdirectories below root level with the following commands:
```bash
mkdir -pv /etc/{opt,sysconfig}
mkdir -pv /lib/firmware
mkdir -pv /media/{floppy,cdrom}
mkdir -pv /usr/{,local/}{include,src}
mkdir -pv /usr/local/{bin,lib,sbin}
mkdir -pv /usr/{,local/}share/{color,dict,doc,info,locale,man}
mkdir -pv /usr/{,local/}share/{misc,terminfo,zoneinfo}
mkdir -pv /usr/{,local/}share/man/man{1..8}
mkdir -pv /var/{cache,local,log,mail,opt,spool}
mkdir -pv /var/lib/{color,misc,locate}
ln -sfv /run /var/run
ln -sfv /run/lock /var/lock
install -dv -m 0750 /root
install -dv -m 1777 /tmp /var/tmp
```

I then created a sym link to satisify utilities that expect ```/etc/mtab``` to be present:
* ```ln -sv /proc/self/mounts /etc/mtab```

After that, I created a basic ```/etc/hosts``` file with the commands:
```bash
cat > /etc/hosts << EOF
127.0.0.1  localhost $(hostname)
::1        localhost
EOF
```

And I created a ```/etc/passwd``` file and a ```/etc/group``` file for the user "root" to be able to login with the commands:
```bash
# /etc/passwd
cat > /etc/passwd << "EOF"
root:x:0:0:root:/root:/bin/bash
bin:x:1:1:bin:/dev/null:/usr/bin/false
daemon:x:6:6:Daemon User:/dev/null:/usr/bin/false
messagebus:x:18:18:D-Bus Message Daemon User:/run/dbus:/usr/bin/false
systemd-journal-gateway:x:73:73:systemd Journal Gateway:/:/usr/bin/false
systemd-journal-remote:x:74:74:systemd Journal Remote:/:/usr/bin/false
systemd-journal-upload:x:75:75:systemd Journal Upload:/:/usr/bin/false
systemd-network:x:76:76:systemd Network Management:/:/usr/bin/false
systemd-resolve:x:77:77:systemd Resolver:/:/usr/bin/false
systemd-timesync:x:78:78:systemd Time Synchronization:/:/usr/bin/false
systemd-coredump:x:79:79:systemd Core Dumper:/:/usr/bin/false
uuidd:x:80:80:UUID Generation Daemon User:/dev/null:/usr/bin/false
systemd-oom:x:81:81:systemd Out Of Memory Daemon:/:/usr/bin/false
nobody:x:65534:65534:Unprivileged User:/dev/null:/usr/bin/false
EOF

# /etc/group
cat > /etc/group << "EOF"
root:x:0:
bin:x:1:daemon
sys:x:2:
kmem:x:3:
tape:x:4:
tty:x:5:
daemon:x:6:
floppy:x:7:
disk:x:8:
lp:x:9:
dialout:x:10:
audio:x:11:
video:x:12:
utmp:x:13:
usb:x:14:
cdrom:x:15:
adm:x:16:
messagebus:x:18:
systemd-journal:x:23:
input:x:24:
mail:x:34:
kvm:x:61:
systemd-journal-gateway:x:73:
systemd-journal-remote:x:74:
systemd-journal-upload:x:75:
systemd-network:x:76:
systemd-resolve:x:77:
systemd-timesync:x:78:
systemd-coredump:x:79:
uuidd:x:80:
systemd-oom:x:81:
wheel:x:97:
users:x:999:
nogroup:x:65534:
EOF
```

I also added a temporary regular user with the following commands:
```bash
echo "tester:x:101:101::/home/tester:/bin/bash" >> /etc/passwd
echo "tester:x:101:" >> /etc/group
install -o tester -d /home/tester
```

Afterwards I initialized the log files, with proper permissions, with the commands:
```bash
touch /var/log/{btmp,lastlog,faillog,wtmp}
chgrp -v utmp /var/log/lastlog
chmod -v 664  /var/log/lastlog
chmod -v 600  /var/log/btmp
```

Next I built several additional temporary tools (all while in chroot/starting in the ```/sources``` directory). Below is the commands that I ran for each tool:
### Gettext (in chroot enviro: /sources):
```bash
tar -xf gettext-0.21.tar.xz 
cd gettext-0.21
./configure --disable-shared
make
cp -v gettext-tools/src/{msgfmt,msgmerge,xgettext} /usr/bin
```

### Bison (in chroot enviro: /sources):
```bash
tar -xf bison-3.8.2.tar.xz 
cd bison-3.8.2
./configure --prefix=/usr --docdir=/usr/share/doc/bison-3.8.2
make
make install
```

### Perl (in chroot enviro: /sources):
```bash
tar -xf perl-5.36.0.tar.xz 
cd perl-5.36.0
sh Configure -des -Dprefix=/usr -Dvendorprefix=/usr -Dprivlib=/usr/lib/perl5/5.36/core_perl -Darchlib=/usr/lib/perl5/5.36/core_perl -Dsitelib=/usr/lib/perl5/5.36/site_perl -Dsitearch=/usr/lib/perl5/5.36/site_perl -Dvendorlib=/usr/lib/perl5/5.36/vendor_perl -DVendorarch=/usr/lib/perl5/5.36/vendor_perl
make
make install
```

### Python (in chroot enviro: /sources):
```bash
tar -xf Python-3.10.8.tar.xz 
cd Python-3.10.8
./configure --prefix=/usr --enable-shared --without-ensurepip
make
make install
```

### Texinfo (in chroot enviro: /sources):
```bash
tar -xf texinfo-6.8.tar.xz 
cd texinfo-6.8
./configure --prefix=/usr
make
make install
```

### Util-linux (in chroot enviro: /sources):
```bash
tar -xf util-linux-2.38.1.tar.xz 
cd util-linux-2.38.1
mkdir -pv /var/lib/hwclock
./configure ADJTIME_PATH=/var/lib/hwclock/adjtime --libdir=/usr/lib --docdir=/usr/share/doc/util-linux-2.38.1 --disable-chfn-csh --disable-login --disable-nologin --disable-su --disable-setpriv --disable-runuser --disable-pylibmount --disable-static --without-python runstatedir=/run
make
make install
```

Then I cleaned up the system by (commands underneath):
1. Removing the installed documentatoin
* ```rm -rf /usr/share/{info,man,doc}/*```
2. Removing the libtool .la files
* ```find /usr/{lib,libexec} -name \*.la -delete```
3. Removing the ```/tools``` directory
* ```rm -rf /tools```
4. Removing the extracted directories created in chapter 6/7 (book did this as building, decided to go it at the end to prevent accidental deletion)
* ```find /sources/ -maxdepth 1 | egrep '[^z][[:digit:]]$' | xargs rm -r```

I also decided to not backup, but did take a snapshot.  

With this, I can go into my chroot environment (where it will tell me im root) and can see the system size is around 2GB after cleaning (```df -h```) as seen in the screenshot below:  
![image](https://user-images.githubusercontent.com/71083461/202013894-e4856908-87b0-4cca-ab36-8f5062b06bf6.png)


<!--

## Chapter 8. Installing Basic System Software
## Chapter 9. System Configuration
## Chapter 10. Making the LFS System Bootable
## Chapter 11. The End
-->

### Sources (Not Linux From Scratch)
* https://linuxize.com/post/how-to-create-symbolic-links-in-linux-using-the-ln-command/
* https://forums.linuxmint.com/viewtopic.php?t=306917