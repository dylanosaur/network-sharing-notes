(server) <br>
right-click on drive folder <br>
advanced sharing <br>
name the drive, use name <br>
get ip from ipconfig <br>

(option 2) <br>
right click on Drive/Folder <br>
select Properties <br>
get "Network Path" <br>

(client) <br>
(option 1) <br>
on second machine e.g. <br>
```net use Z: \\192.168.1.50\SharedC /persistent:yes```  <br>
enable file sharing on private networks <br>

(option 2) <br>
go to Folders -> This PC <br>
right click -> Add a network location <br>
use network path -> Input path from server <br>
