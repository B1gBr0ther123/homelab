
### Options mentioned in the lesson:
* -a stands for "all"
* -h stands for "human-readable"
### Commands mentioned in the lesson: 

// in the term determinations are the thoughts that appeared first in my head on where the command might be actually usable 

* **uname** -- show all OS information (-a option for more thorough information)
* **uptime** -- show how long the system's been running
* **whoami** -- show current user
* **who** -- show all users currently connected to the server
* **w** -- show what exactly the users connected to the server are doing (last executed command) // check what exactly had been done before some kind of bug/trouble appeared
* **lshw** (stands for list hardware) -- thorough data about the server hardware
* **lscpu** ; **lspci** ; **lsusb** -- data about whatever is mentioned in the command name lol
* **lsblk** -- list of *block* devices. Block devices in linux - are storages that spread into chunks of data - *blocks* , which kernel is able to put into RAM and work with block content from there. All the HDDs, SSDs etc. connected to the PC are considered block devices in linux and are treated as just another file. // data loss => maybe the drive is dead?
* free -- show ram usage stat (-h option to make GiB the used measure unit for a way more readable display). There are *free* and *available* outputs. *free* output shows how much memory is currently actually taken by the system, *including the RAM taken up by disk cache* (linuxatemyram.com). Whereas *availabe* shows how much space the kernel can actually provide to the application, excluding caching. There might be literally almost no *free* RAM, but gigs of RAM *available* 
* **top** and **htop** -- are task managers, where htop provides way friendlier display of the data.
* **df** (stands for disk free) -- show the taken and free space of the drives
* **du** (stands for disk usage) -- estimated size of all folders (-h for readability)
* **ip adress** -- show general info about network interfaces and their ip addresses.
* **netstat** -- static info on data usage (-i to get the data of the interface)
* **ifstat** -- continuous version of the info provided by netstat
* **iftop** -- *nice display* version of the info provided by netstat