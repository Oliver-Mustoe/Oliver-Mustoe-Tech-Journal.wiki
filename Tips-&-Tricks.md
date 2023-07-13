The following, when entered into a browsers console, will result in all of the links on the page being presented in a table format:  
```
var x = document.querySelectorAll("a");
var myarray = []
for (var i=0; i<x.length; i++){
var nametext = x[i].textContent;
var cleantext = nametext.replace(/\s+/g, ' ').trim();
var cleanlink = x[i].href;
myarray.push([cleantext,cleanlink]);
};
function make_table() {
    var table = '<table><thead><th>Name</th><th>Links</th></thead><tbody>';
   for (var i=0; i<myarray.length; i++) {
            table += '<tr><td>'+ myarray[i][0] + '</td><td>'+myarray[i][1]+'</td></tr>';
    };
 
    var w = window.open("");
w.document.write(table); 
}
make_table()
```
Example (First image is setup last is results):  
![image](https://user-images.githubusercontent.com/71083461/161663306-7133c011-d469-4c2d-b5db-55e224f200c6.png)  

![image](https://user-images.githubusercontent.com/71083461/161663196-6a30533a-d701-434a-a060-0139203ca8b7.png)  


SOURCE: https://towardsdatascience.com/quickly-extract-all-links-from-a-web-page-using-javascript-and-the-browser-console-49bb6f48127b


***
### PFsense setup reminders
1. When installing use BIOS (if it is not, reinstall with the other option and update this)
2. Make sure that the Network adapter connected to WAN is "Bridged" -- and "Bridged" should be set to the right adapter if using VMware Workstation (it often uses the wrong one, so check)
3. Timezones :)
4. If using as a DNS, make sure these options are set in Services/DNS Resolver  
![image](https://user-images.githubusercontent.com/71083461/183487211-9f80279d-d991-405a-9379-5a5744369da7.png)  
![image](https://user-images.githubusercontent.com/71083461/183487312-2245ff2f-d103-4e74-8432-04aa6873b913.png)  
5. Not 100% sure, but make sure that the following setting is ticked when setting up a static host in DHCP  
![image](https://user-images.githubusercontent.com/71083461/183492740-eb3c7366-369c-4905-9f68-99a9f8771f63.png)

***
https://euangoddard.github.io/clipboard2markdown/ -- Good website for copying notes over
https://www.tablesgenerator.com/markdown_tables -- Good website for making markdown tables

***
Indicates comments (```<!---``` is start and ```--->``` is end):
```
<!---

--->
```

***
Instead of `wget` in Powershell, use the following will increase the speed BY A LOT:
```
(New-Object Net.WebClient).DownloadFile("{LINK TO DOWNLOAD}", "{OUTFILE}")
```

Like for example, the following will download and install Wireguard:
```
(New-Object Net.WebClient).DownloadFile("https://download.wireguard.com/windows-client/wireguard-installer.exe", "$env:temp\wireguard-installer.exe") | Start-Process "$env:temp\wireguard-installer.exe"
```
***
Install open-vm-tools with the following (rhel is used below, for deb change `dnf` with `apt`)
```
sudo dnf install open-vm-tools -y
sudo dnf install open-vm-tools-desktop -y
# And if using i3 add the following to "~/.config/i3/config" and restart the vm if copy paste isnt working:
exec --no-startup-id vmware-user-suid-wrapper
``` 
***
A computer fix that I used to fix a Windows laptop that was malfunctioning  
https://www.easeus.com/computer-instruction/windows-stop-code-0xc000021a.html