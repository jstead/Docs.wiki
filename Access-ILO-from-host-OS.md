in /etc/apt/sources.list

following this http://downloads.linux.hp.com/SDR/project/mcp/

deb http://downloads.linux.hp.com/SDR/downloads/MCP/ubuntu 12.04-LTS/current non-free

then apt-get update & apt-get install hponcfg & apt-get hp-health, if there are any dependencies add

deb http://uk.archive.ubuntu.com/ubuntu/ precise main restricted  
deb-src http://uk.archive.ubuntu.com/ubuntu/ precise main restricted

deb http://archive.ubuntu.com/ubuntu precise main restricted  
deb http://archive.ubuntu.com/ubuntu precise-updates main restricted

hponcfg -w /tmp/iLO_ouput.out  - this saves a copy of the ILO config to the file output.out

Local to system  

move packages and sudo dpkg -I *.deb


http://repogen.simplylinux.ch/# - Source/repo list generator

https://rodolfovaraujo.wordpress.com/2012/05/25/reconfigure-ilo-network-settings-using-hponcfg/ - make changes to ILO
 




