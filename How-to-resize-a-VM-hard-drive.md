Taken from:
1. <https://askubuntu.com/questions/116351/increase-partition-size-on-which-ubuntu-is-installed>
1. https://ostechnix.com/resize-lvm-partitions-linux/
1. https://packetpushers.net/ubuntu-extend-your-default-lvm-space/ - need to add steps from this!
***

The following describes in short detail how to resize a VM in VMware:

1.  Resize the VM in the VM options

2.  Inside the system, use `cfdisk` to resize the root partition (type should be `Linux filesystem`) to the size desired

    1.  The command `df -h` can be used to find the root aka `/` partition
    2.  MUST THEN REBBOT THE SYSTEM

3.  Then run the command

    ``` Bash
    resize2fs <ROOT PARTITION DEVICE NAME>
    ```

To resize the partition!

***

To resize a lvm parition, make sure the pool has enough space (using `cfdisk` like above) and resize the lvm partition with:
```bash
sudo lvextend -L +<AMOUNT>G /dev/<lvm_partition_path>
```

And then use `resize2fs` to use the space!

***

For a quick and easy version, to add all of the available space to an lvm partition and resize in 1 command (assuming the lvm partition name, replace like above if not an ubuntu host):
```bash
sudo lvextend -r -l +100%FREE /dev/mapper/ubuntu--vg-ubuntu--lv
```

***

Incase you run into the disk not wanting to resize after adding it to cfdisk
<img width="680" height="549" alt="image" src="https://github.com/user-attachments/assets/4fd98066-72ef-42ef-bff8-dada6e20342d" />
