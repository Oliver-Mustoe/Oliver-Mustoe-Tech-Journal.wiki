Below details the commands that can be run on [Lab 8-1B OSPF PT Activity](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/Lab-8-1B-OSPF-PT-Activity) packet tracer environment after the setup of OSPF to enable MD5 authentication:

**Border router: 1 networks**

```
enable
conf t
router ospf 1
area 0 authentication message-digest
interface GigabitEthernet 0/0
ip ospf message-digest-key 1 md5 password123

```
**Datacenter router: 3 networks**

```
enable
conf t
router ospf 1
area 0 authentication message-digest
interface GigabitEthernet 0/0
ip ospf message-digest-key 1 md5 password123
interface GigabitEthernet 0/2
ip ospf message-digest-key 1 md5 password123
interface GigabitEthernet 0/1
ip ospf message-digest-key 1 md5 password123

```
**West router: 2 networks**

```
enable
conf t
router ospf 1
area 0 authentication message-digest
interface GigabitEthernet 0/0
ip ospf message-digest-key 1 md5 password123
interface GigabitEthernet 0/1
ip ospf message-digest-key 1 md5 password123

```
**East router: 2 networks**

```
enable
conf t
router ospf 1
area 0 authentication message-digest
interface GigabitEthernet 0/0
ip ospf message-digest-key 1 md5 password123
interface GigabitEthernet 0/1
ip ospf message-digest-key 1 md5 password123

```


Can then check that it is working, takes time to set, with the following command (example output screenshot seen below, look for the message digest):
```
enable
show ip ospf interface

```
![image](https://user-images.githubusercontent.com/71083461/198845752-637f859f-1f5f-4206-ac39-e8492fc74a5d.png)

## Sources:
* https://networklessons.com/ospf/how-to-configure-ospf-md5-authentication