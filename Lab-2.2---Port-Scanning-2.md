In this lab, we learned about port scanning with nmap

# Notes
I ran several nmap commands for port scanning on a Windows host. These specific flags and examples of commands can be found [HERE.](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/Dedicated-NMAP-commands-and-techniques-page)   

I also learned how to change a local user password for Windows with the command prompt command:   
```net user USERNAME NEWPASS```

I also ALSO learned how to enable Remote Desktop for Windows with the powershell command:
* ```Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0 ```   

And then enable it to go through the firewall with the command:   
* ```Enable-NetFirewallRule -DisplayGroup "Remote Desktop"```

### Reflection:
Nmap is a powerful tool that I am still scraping the surface with. I need to remember that ports can be ranged, with "{lowerport}-{higherport}", and that they should immediately come after the -p.   
I also need to remember to keep updating my dedicated page for nmap commands and flags, found [HERE.](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/Dedicated-NMAP-commands-and-techniques-page) 

### Sources:
* https://blog.techinline.com/2018/12/20/how-to-change-windows-password-using-command-line-or-powershell/
* https://www.helpwire.app/blog/powershell-enable-remote-desktop/