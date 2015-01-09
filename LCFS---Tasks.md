editing and manipulating Files

**Vi Modes**

_I_ = insert mode

_Esc_ = Command mode. Moving around the file and entering vi commands e.g find

_:_ = EX mode, used to manipulate files e.g : then s/^/# / = at the start of the line (^) replace with #

**Commands**

**x** =   Delete the character at the current cursor position  
**dd** = Cut the current line  
**u** = undo the last command  
**n** = next match in a search  
**:%s/orig/new/gc** = :%s = substitute everything from first to last line, GC = (G) substitute on each line, C = Confirm. y=change,a=do all,n=skip this substitute  
**Vi File1.log File2.log** = this opens File1.log initially to move to File2.log use :n in command mode, to move back to File1.log use :N. :buffers shows file being edited, :buffer 1/2 will move to the relevant File.log



**Searching**

**f** = searches the line for characters .e.g fh changes the curser to the next h character  
**/** = searches the file .e.g /error searches the file for the word/phrase error



**Archiving and compressing** - NEED TO ADD BACKUP BITS WITH TAR

tar - bundles a group of files togeather into a single archieve (like .zip but .tar), tar can be used with gzip to create a comparessed tarball/tar file

**tar czf files.tar.gz file[0-9]** =  tar file compressed with gzip  
**tar tvf files.tar.gz** = shows files in tar file  
**gzip files.tar.gz** then **tar --delete --file files.tar file1** then **tar --update --file files.tar file1**, this ungzips the file removes the file called file1 then uploads the new file file1 then **gzip files.tar**

**Searching for files using find command**

**find .** = search in current dir  
*find /** = search everywhere  

options
**-maxdepth x** - is used for how many folder levels down  
**-size +2M** - can be used for files bigger than 2MB  
**-type x** - f=file,d=dir  
**-name '*file1*'** = search for the file called file1
**-mtime -180** = last modified time,  
**-atime -180** =  

**File Permissions and Attributes**

Attributes

When using a ls -l the first character displayed is the file type

- = file 
d = directory
l = symbolic link 
b = block device (storage)
c = character device (terminal)

**Permissions**

Permissions use the next 9 characters to display the permissions for the file’s owner, the file’s group owner, and the rest of the users (commonly referred to as “the world”). Below are the numbers used when calculating the permissions 

R=4
W=2
X=1

For example if we want to Grant read, write, and execute permissions for a file (/tmp/file1) to the owner and group owner, and read and execute permissions for the world then we would calculate it by the following

Owner = 4+2+1 = 7
Group Owner = 4+2+1 = 7
World = 4 + 1 = 5

sudo chmod 775 /tmp/file1

To revoke permissions e.g Grant read, write, and execute permissions for a file (/tmp/file1) to the owner and group owner, and no permissions for the world then we would calculate it by the following

sudo chmod 750 /tmp/file1

**Partitioning **

fdisk = configuring MBR partitions   
fdisk /dev/sdb (or any block device) = command to start fdisk, this will bring up a command. 

M = shows help
p = shows current partition table
l = list partition types that can be managed/configured by fdisk
d = delete partition then w to write the changes
n= used to create a new partition, p = default settings and will use all space on the partition.  

gdisk = configuring  GPT partishions  

gdisk /dev/sbd (or any block device)

**Practise test questions**

Add permisisons to a file
Add permissions to a folder so they propagate down