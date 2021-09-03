In this Lab we configured a system on a Windows server VM that provides an domain name and active directory service for my network
# Prerequisites:
You should have completed "[[SYS255-Entry for: Lab 01   Virtual Firewall and Windows 10 Configuration]]", and WKS01 should be able to ping champlain.edu via the default gateway(fw01) at 10.0.5.2.

# Setup notes
As the setup is quite uniform, it is contained all on 1 page:  

[[Setup Notes]]

# Terms
* Active Directory - Active Directory Domain Services (AD DS) give a way of storying hierarchical structure information about objects on the network, also known as a directory, thereby making this information available to network admins/users. Active Directory is essentially a directory of directories. Some of the terms associated with Active Directory are:   

* The schema - defines the classes of attributes and objects that are contained in the directory, limits instances of the objects, and formats names

* Global catalog - holds information about every object that is in said directory

* Query and index mechanism - mechanism for making sure that properties of objects can be published/found by network users/applications

* Replication service - essentially each domain controller containing a complete copy of directory information which can be used in other domains

**(SOURCE: https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)**

* DNS - 
* A number related tech-Port 22 - 